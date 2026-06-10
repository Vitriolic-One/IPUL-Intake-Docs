# Data Flow — IPUL Intake System

> Step-by-step journey of an email from arrival to staff assignment.

## End-to-End Flow

| Step | Action | System | Time |
|------|--------|--------|------|
| 1 | Email arrives | Gmail | — |
| 2 | Poller detects new message | Poller thread | 0-2 min |
| 3 | Bounce filter checks sender | Rule-based | ~instant |
| 4 | Email classified (rule-based or AI) | Classifier | ~instant or ~2 sec |
| 5 | Marked as read in Gmail | Gmail API | ~1 sec |
| 6 | If INTAKE/UNCERTAIN: extract structured fields | Extractor / Voicemail parser | ~1-3 sec |
| 7a | **intakes@ non-reply:** Auto-dispatch (skip to step 9) | Pipeline | ~instant |
| 7b | **parents@ or reply:** Summary posted to `#intake-review` | Slack | ~1 sec |
| 8 | Reviewer clicks Approve (or Edit → Approve) | Slack | Variable |
| 9 | **Dispatch hours check** (code: `is_business_hours()` — see note below) | System clock | ~instant |
| 10 | Engine runs 5-phase capacity rotation | SQLite | ~instant |
| 11 | Original email forwarded to assigned staff | Gmail API | ~1 sec |
| 12 | Slack DM sent to assigned staff (No Bell does NOT suppress DMs — DM fires for every tier) | Slack API | ~1 sec |
| 13 | Status board updated on `#intake-status` | Slack API | ~1 sec |
| 14 | Rotation counters updated | SQLite | ~instant |

## What Happens at Each Decision Point

### Bounce Filter (Step 3)
Emails from mailer-daemon, postmaster, or noreply@google.com are auto-classified as NOT_INTAKE and skipped entirely.

### Classification (Step 4)
- **intakes@ inbox:** Rule-based — all emails are intakes (no AI call)
- **parents@ inbox:** AI-classified using LLM
  - **INTAKE (high confidence)** → Proceed to extraction
  - **UNCERTAIN** → Proceed to extraction, flag for careful review
  - **NOT_INTAKE** → Log and skip. No Slack message.

### Auto-Dispatch vs Review (Step 7)
- **intakes@ non-reply emails:** Auto-dispatched — skip the review card entirely, go straight to assignment. A notification (`:robot_face: Auto-dispatched`) posts to `#intake-review` for visibility.
- **intakes@ replies:** Detected via `In-Reply-To` header or `Re:` subject prefix → posted as a review card for manual approval.
- **parents@ emails:** Always posted as a review card (AI-classified, needs human confirmation).

### Voicemail Detection (Step 6)
Intermedia Cloud PBX voicemail emails are detected by subject pattern and parsed with a custom HTML parser that extracts caller name, phone number, and transcript.

### Human Review (Step 8)
- **Approve** → Dispatch (immediately or queued, depending on dispatch hours)
- **Edit** → Open modal to correct extracted fields, then dispatch
- **Not an Intake** → Dismiss + log correction (improves future AI accuracy)
- **Direct Assign** → Pick a specific staff member (bypasses rotation)

Note: This step is skipped for auto-dispatched intakes@ emails (step 7a).

### Dispatch Hours Gate (Step 9)
- **During dispatch hours (M-F 8:30am–5pm MT):** Assignment proceeds immediately
- **Outside dispatch hours:** Intake is marked "approved" but assignment deferred. The 8:30 AM morning batch dispatches all queued intakes on the next business day.
- Note: dispatch hours (8:30–5) are **not** IPUL's business hours for outbound contact (9–5). The code function is named `is_business_hours()` for historical reasons; user-facing docs call it "dispatch hours" to avoid confusion with IPUL's calling policy.

### Capacity Rotation (Step 10)
The system tries 5 phases in order:

1. **Available** staff under soft cap (6)
2. **No Bell** staff under their own soft cap (8) — not "ignores all caps"; No Bell has its own raised caps (soft 8 / hard 10)
3. **Available** staff between soft cap (6) and hard cap (8)
4. **Overflow** staff under soft cap
5. **Overflow** staff between soft and hard cap

If nobody is available at any phase → admins are alerted via DM, intake stays in "approved" status.

### Dispatch Failure (Steps 11-13)
Each dispatch action is independent. If one fails:
- The intake is marked with partial status (e.g., email forwarded but DM failed)
- An error is logged
- The failed action can be retried

## Background Processes

| Process | When | What |
|---------|------|------|
| **Daily counter reset** | Midnight Mountain | All `assignment_count_today` → 0 |
| **Scheduled returns** | Every poll cycle | Staff whose `unavailable_until` has passed → set Available |
| **Morning batch** | 8:30 AM M-F | Dispatch all approved-but-unassigned intakes from overnight |
