# Staff Guide — IPUL Intake System

> How to use the intake system as an intake team member.

## Getting Started — Your First Day

Three things to do before you can take intakes:

1. **Log in for the day** — type `/intake login` in any Slack channel or DM. (Auto-sets you to Overflow as a safe default.)
2. **Set your availability** — type `/intake in` when you're ready to be in the normal rotation. (Other options: `out`, `overflow`, `nobell` — full table below.)
3. **Know where to look** — new intakes appear in `#intake-review` as review cards. You'll also get a Slack DM and a forwarded email when one is assigned to you. The pinned status board in `#intake-status` shows who's on shift and what's pending.

**`/intake out` vs `/intake logout`:** stay logged in by default. **For most absences — sick day, doctor appointment, partial-day schedule (e.g. only working until noon), single day off, any normal "can't take calls today / tomorrow" situation — use `/intake out`.** That's the regular tool: it takes you out of the rotation for the day, and you `/intake in` (or your auto-return date fires) when you're back. `/intake logout` is the **nuclear option** — only for *extended* absences (several days, vacation, multi-day work travel, conference trips, training weeks). Either way, if you know in advance you won't be available the next day, set your status before 8:30 AM Mountain (preferably at the end of the previous shift) — the morning batch fires at 8:30 and assigns to whoever is still set as available.

That's the minimum. Everything below is reference material — you don't need to read it all before starting.

## Slack Commands

All commands use `/intake` in any Slack channel or DM. **Tip:** Running `/intake` with no subcommand shows a help menu with all the commands available to you.

### Shift Commands

| Command | What it does |
|---------|-------------|
| `/intake login` | Log in to the rotation (auto-sets you to Overflow) |
| `/intake logout` | Log out completely — use for vacation, travel, or extended time away |

### Availability Commands

| Command | What it does |
|---------|-------------|
| `/intake in` | Mark yourself as Available (normal rotation) |
| `/intake overflow` | Mark yourself as Overflow (backup only) |
| `/intake nobell` | Mark yourself as No Bell (caps raised to 8/10 — you still get intake DMs) |
| `/intake out` | Mark yourself as Unavailable (skipped entirely) |
| `/intake out until Monday` | Unavailable with auto-return date |

### Training Commands

| Command | What it does |
|---------|-------------|
| `/intake sidekick @mentor` | Shadow this person's intakes (you become the trainee) |
| `/intake unsidekick` | Remove your sidekick pairing |
| `/intake unsidekick @trainee` | Remove your trainee's pairing (if you're their mentor) |

### Info Commands

| Command | What it does |
|---------|-------------|
| `/intake status` | View the current rotation board (visible only to you) |
| `/intake history [Nd]` | See your recent intake assignments (e.g., `7d` for last 7 days) |
| `/intake docs` | Get links to documentation (Staff Guide, plus Admin Guide and Troubleshooting for admins) |

## Availability Tiers

| Tier | Icon | What it means |
|------|------|--------------|
| **Available** | :large_green_circle: | Normal rotation — you'll receive intakes up to the daily soft cap (6) |
| **Overflow** | :warning: | Backup — joins the rotation once all primary staff hit their soft cap |
| **No Bell** | :no_bell: | Heavier load — caps raised to soft 8 / hard 10 (vs the normal 6 / 8). You still receive intake DMs as normal |
| **Lurker** | :ghost: | Observe mode (admin/owner only) — logged in, not in rotation |
| **Unavailable** | :no_entry: | Out of rotation — you won't receive any intakes |

## When You Get an Intake

You'll receive:

1. **A Slack DM** with a summary — contact name, phone number, email address, and issue summary.
2. **A forwarded email** with the original message from the parent or provider.

No Bell mode does **not** suppress the DM — you still get notified on every intake. The only thing No Bell changes is your daily caps (8 soft / 10 hard instead of 6 / 8).

### Daily Caps

- **Soft cap (6):** When you hit 6 intakes in a day, the system skips you in the primary pool and starts pulling in overflow. You'll get a DM letting you know.
- **Hard cap (8):** At 8 intakes, you're done for the day — fully skipped. Caps reset at midnight (Mountain time).
- **No Bell caps:** No Bell staff have their own higher limits — soft cap at 8, hard cap at 10.

## Notifications You May Receive

| DM Message | Who gets it | What it means |
|------------|-------------|--------------|
| "New intake needs review" | Admin+ (logged in) | A new intake was posted to `#intake-review` and needs someone to approve/reject it. This DM updates automatically when the intake is handled — showing what was done and by whom. |
| "You've hit the soft cap (6)" | You | System will try others first, but you may still get more if everyone else is capped too |
| "You've hit the hard cap (8)" | You | You're done for the day — no more intakes until midnight reset |
| Status change notifications | You | When an admin changes your status, you'll get a DM letting you know |

## Slack Channels

| Channel | What it's for |
|---------|--------------|
| `#intake-review` | Where intake review cards appear for admin approval. After a button is pressed, the card collapses to a compact one-liner. Also receives daily (5pm) and Monday morning reports, and sender block confirmations. |
| `#intake-status` | Status board — auto-updates when someone changes their status or an assignment is made. The board shows three count lines: **Today**, **This week (since Mon M/D)** (resets every Monday at midnight Mountain), and **Previous 7 days** (rolling). The two **"Today's Activity"** and **"This Week"** buttons open modals showing all intake activity (assignments, rejections, auto-filters). |

> **Note:** `#intake-log` has been retired as of v0.8.0. All activity is now viewable through the activity modals on the `#intake-status` board.

## Hours

Two different time windows operate side-by-side. Don't confuse them.

### System Dispatch Hours — M-F 8:30 AM – 5 PM Mountain

The system **dispatches intakes** Monday–Friday, **8:30 AM – 5 PM Mountain** (America/Boise).

- **Inside dispatch hours:** approved intakes are assigned immediately.
- **Outside dispatch hours:** emails are still detected and posted to `#intake-review` for approval, but assignment is deferred. Approved intakes queue and dispatch in the **8:30 AM morning batch** the next business day.
- **Weekends and after 5 PM:** same as above — review cards post, but no assignments until Monday 8:30 AM.

### IPUL Business Hours — 9 AM – 5 PM Mountain

The system's dispatch window (starting 8:30) is **not** the same as IPUL's actual business hours for outbound contact. **Don't call families outside 9 AM – 5 PM Mountain.** If you receive an assignment at 8:30 AM from the morning batch, do the prep work (read the email, look up the family in Salesforce) — but wait until **9 AM** to make outbound calls.

## Tips

- Stay logged in by default — don't preemptively log out just because you have something coming up.
- `/intake in` when you're ready for intakes; `/intake out` is the regular tool for any single-day or partial-day absence (sick, appointment, partial schedule, "out tomorrow", etc.).
- `/intake out until Tuesday` if you want auto-return on a known date — `until <date>` is optional; you can also just `/intake out` and manually `/intake in` when you're back.
- `/intake logout` is the **nuclear option** — only for extended absences (several days, vacation, multi-day work travel, conference trips, training weeks). It clears your rotation tracking and sidekick pairings; you'll `/intake login` again when you return.
- If you know in advance you won't be available the next day, set your status (out or logout) before 8:30 AM Mountain — the morning batch fires at 8:30. End-of-previous-shift is the cleanest moment to do it.
- On light days, `/intake overflow` lets you help without being first in line.
- Use `/intake nobell` when you want to keep absorbing intakes past the normal soft cap — caps go to 8/10 and DMs keep coming.
- Check `#intake-status` anytime to see where everyone stands.
- Position numbers (#1, #2, #3) flow through Primary → Overflow showing dispatch order; `#0` means not in rotation.

## Reprocessing a Misclassified Email

If the system incorrectly classified an email as NOT_INTAKE, you can trigger reprocessing directly from Gmail:

1. **Open the email** in the `intakes@` or `parents@` inbox.
2. **Remove all `intake/*` labels** — clear `intake/not-intake` (or any other intake label).
3. **Mark the email as unread.**

On the next poll cycle (within 2 minutes), the system will detect both signals and re-run the full pipeline — re-classifying, extracting data, and posting a new review card to `#intake-review`.

> **Important:** This only works for emails classified as NOT_INTAKE. Emails already dispatched as INTAKE are managed through the Slack review UI.

## Reports

The system posts automated summary reports to `#intake-review`:

| Report | When | What it covers |
|--------|------|----------------|
| **Daily summary** | 5:00 PM M-F | Today's activity (dispatched, pending, rejected, kept), staff on shift, any unlabeled emails in Gmail |
| **Monday morning** | 7:30 AM Monday | Weekend rollup (Friday 5pm through Monday), highlights anything still pending with age |

Both reports also scan Gmail for **unlabeled emails** — messages that don't have any `intake/*` label, which may have slipped through processing or been read manually before the system could catch them.

## Gmail Labels

The system applies labels to every email as it moves through the pipeline:

| Label | Meaning |
|-------|---------|
| `intake/processing` | System is currently working on this email |
| `intake/pending-review` | Posted to `#intake-review`, waiting for a button press |
| `intake/dispatched` | Approved and assigned to a staff member |
| `intake/not-intake` | Rejected — not an intake |
| `intake/not-intake-important` | Not an intake, but flagged as important (Keep button) |

If you see an email in the inbox with **no `intake/*` label**, it may have been missed — check with Bill.

## Training Mode (Sidekick)

A **sidekick** is a trainee who shadows a mentor's intakes. When an intake is dispatched to the mentor, the sidekick receives a **training copy** — a DM with the same intake details, clearly marked as a training copy so they know it's not their assignment.

Sidekick is an **overlay**, not a tier — you keep your current availability. If you're `available` and sidekicking someone, you'll receive your own intakes *and* training copies of your mentor's intakes. If you're `out` and sidekicking, you'll only see the training copies.

### How to Use It

- **Attach yourself as a sidekick:** `/intake sidekick @mentor` — you become the sidekick, the mentioned person is your mentor.
- **Detach yourself:** `/intake unsidekick` — removes your sidekick pairing.
- **Mentor detaches their trainee:** `/intake unsidekick @trainee`.

### What Happens Automatically

- **Logging out** clears all sidekick pairings — both your own (if you're a sidekick) and anyone sidekicked to you (if you're a mentor).
- The `:mortar_board:` icon appears next to your name in `/intake status` showing who you're shadowing.
- Training copy DMs are clearly labeled: `:mortar_board: Training Copy — Shadowing *MentorName*`.

### Requirements

- Both you and your mentor must be in the system (recruited).
- Your mentor must be **logged in**.
- You can't sidekick yourself.
- You can only have one mentor at a time.

---

## Background — How It Works

Everything below is reference material. You don't need to know it to use the system — but it answers "why does it work that way?"

### Three-Layer Model

Your status in the system has three layers:

1. **Roster** — Are you on the intake team? (Admin manages this with recruit/sever.)
2. **Shift** — Are you logged in for the day? (`/intake login` and `/intake logout`.)
3. **Availability** — What tier are you in? (`/intake in`, `/intake out`, `/intake overflow`, `/intake nobell`.)

You must be **logged in** before you can set your availability tier. Most staff stay logged in all the time — you only need to log out if you'll be away for multiple days (vacation, travel, extended leave). Day-to-day, just use your availability tier (`/intake in`, `/intake out`, etc.).

### How Rotation Works

The system assigns intakes in a continuous round-robin — the person with the fewest assignments today who was assigned longest ago goes first.

1. **Primary pool (under soft cap):** Available + No Bell staff compete in one round-robin until they all hit their soft cap.
2. **Merged pool (soft cap reached):** Once primary is exhausted, Overflow staff merge in alongside primary staff (who are now between soft and hard cap). Everyone shares one combined round-robin until they individually hit their hard cap.
3. **All capped:** If everyone hits their hard cap, the intake queues for manual handling.

### Fairness Across Days

The round-robin is continuous — it doesn't restart when daily counts reset at midnight. If Alice took the last call yesterday, Bob gets the first call today even though both start at 0. This uses each person's "last assigned" timestamp as a tiebreaker.

### How Emails Are Classified

The system monitors two inboxes: `intakes@` and `parents@`. Not every email is an intake — the system uses a combination of rules and AI to sort them.

#### Auto-Dispatched (No Review Needed)

| Source | Why | What happens |
|--------|-----|-------------|
| FormAssembly **Type 1 or Type 2** submission to `intakes@` | Type 1 = "Assistance for a child/youth/person with a disability" (main intake). Type 2 = "Have IPUL do something for your group" (training/service). Both are real work for the intake team. | Auto-dispatched to the next person in rotation immediately (or queued for morning batch outside dispatch hours). Channel post includes `[Type 1: assistance request]` or `[Type 2: do for us]`. |
| FormAssembly **Type 3** submission to `intakes@` | Type 3 = "ask a question more general, not related to IPUL's scope of work" — admits commercial pitches, internship asks, spam-with-a-name. Needs admin triage. | Posted to `#intake-review` as a review card with a `:warning: REVIEW REQUIRED` line on the *Form Path* field. |
| Unrecognized `intakes@` email (manual forward, unknown form path) | Anything that lands in `intakes@` where the form path can't be parsed | Posted to `#intake-review` for human review — safe-default routing. |
| **Exception: replies** | If someone replies to a previously dispatched email, it needs human review | Posted to `#intake-review` as a normal review card |

Auto-dispatched intakes still appear in `#intake-review` as a notification (`:robot_face: Auto-dispatched — Name`) so the team can see them, but no buttons or approval is needed.

#### Auto-Filtered (Silently Discarded)

These never reach `#intake-review` — the system recognizes them as junk instantly, saving AI processing:

| Pattern | Examples |
|---------|----------|
| **Bounces & system senders** | `mailer-daemon@`, `noreply@google.com`, `postmaster@` |
| **Zeffy fundraising platform** | Donation receipts, event confirmations from `*@zeffy.com` |
| **Intermedia announcements** | System notices from `announce@intermedia.net` |
| **Empty voicemails** | Caller hung up without leaving a message ("Transcription is not available") |
| **Out-of-office replies** | "Out of Office:", "Automatic Reply:" |
| **Security alerts** | "A new sign-in on your Google Account", "Security alert" |
| **Website registration notices** | "Someone registered for the website" |
| **Mass mail / newsletters** | Any email carrying a `List-Unsubscribe` header (RFC 2369 — the standard signal mass-senders set) |
| **Idaho Statesman** | Newsletters and promotions from `*@idahostatesman.com` |
| **Admin-blocked senders** | Any domain/sender blocked by an admin via the Block Sender button or `/intake blocked add` |
| **Internal replies** | Staff replies from `@ipulidaho.org` addresses |

> **Notes:**
> - These filters only apply to the `parents@` inbox. The `intakes@` inbox treats ALL external email as an intake — even from `noreply@` or other system senders — because that inbox only receives intake submissions by design.
> - The IPUL Primary Intake Line voicemail (`voicemail@intermedia.com`) bypasses the spam/junk filters entirely. The only allowed rule-based rejection on that sender is an empty-transcription voicemail (caller hung up). Anything else falls through to the AI for review, and a fail-safe guardrail downgrades any confident NOT_INTAKE verdict to UNCERTAIN so a human always sees real voicemails.

#### Special Case: ChatGPT Verification Codes

When a ChatGPT verification code arrives at `parents@`, the system detects it, extracts the code, and posts it to `#general` as `:key: CHATGPT CODE` with the code displayed. These are not intakes and are not posted to `#intake-review`.

#### AI-Classified (parents@ Inbox)

Emails to `parents@` that pass the auto-filters go to the AI classifier (Gemini). The AI looks at the subject, sender, and body to decide if it's a real intake. It's trained to recognize these as **not intakes:**

- Surveys, feedback requests, or questionnaires
- Requests for IPUL to participate in a study or research project
- Solicitations disguised as "opportunities"
- Newsletters, marketing, or promotional content

If the AI is confident it's an intake, it extracts the contact info and posts a review card to `#intake-review`. If it's uncertain, the card still posts but is flagged for closer review.

#### Non-English Emails

If the system receives an email in a language other than English (e.g., Spanish), the AI will:

1. Extract all structured data as usual (names, phone, issue summary — all translated to English).
2. Provide a full English translation of the original email body.
3. Display the translation on the review card under a `:globe_with_meridians: Translation` section with the detected language noted.

This means reviewers always see English summaries and can review the intake without needing to speak the original language.

### What You See in #intake-review

Most `intakes@` emails are auto-dispatched (you'll see a `:robot_face: Auto-dispatched` notification). Emails from `parents@` and replies to previous dispatches appear as review cards with buttons.

**PII Protection:** Review cards do **not** show contact names, phone numbers, or email addresses inline — this keeps sensitive information out of the channel history. The card shows the issue summary, urgency, source type, and confidence score. To see the full contact details, click **"View Contact Details"** which opens a private popup visible only to you.

| Button | What it does |
|--------|-------------|
| **View Contact Details** | Opens a private popup with full contact info — visible only to you |
| **Approve** | Accept the intake — assigns to next available staff, forwards the email |
| **Edit** | Modify extracted data before approving (fix names, phone numbers, etc.) |
| **Not Intake** | Reject — marks as not an intake, no assignment |
| **Not Intake — Keep** | Not an intake, but important — labels it in Gmail as `intake/not-intake-important` so it doesn't get lost |
| **Direct Assign** | Skip the rotation and assign this intake to a specific person |
| **Test** | Dismiss the card without any side effects — no assignment, no training correction, no log entry. Use when testing the system with sample emails |

After any button is pressed, the full review card **collapses** to a compact one-liner showing the outcome (e.g., `:white_check_mark: DISPATCHED — Intake #42: IEP help → @Allison (by @Bill)`). This keeps `#intake-review` scannable — you can instantly see what still needs attention vs what's been handled.

Each collapsed card has an **ℹ️ Details** button that opens a popup with the full intake summary — contact info, phone, email, issue details, voicemail transcript, assignment, and timestamps. Click it to review what the system captured without cluttering the channel.

### What This System Does

The intake system monitors IPUL's email inboxes and automatically identifies new intake requests (including voicemails from Intermedia Cloud PBX). When it finds one, it extracts the contact information and posts it to Slack for review. Once approved, it assigns the intake to the next available staff member and forwards the original email.

**Your role:** Log in at the start of your shift and manage your availability so the system knows when you're ready to take intakes.

## Security & Data Protection

The intake system handles sensitive personal information about families and children. Several protections are in place:

- **Review cards don't show personal details inline.** Contact names, phone numbers, email addresses, and child information are hidden behind the "View Contact Details" button, which opens a private popup visible only to you. This keeps sensitive information out of the `#intake-review` channel history.
- **Personal information is automatically purged after 30 days.** Once an intake is resolved, the contact details are removed from the database after 30 days. The intake record (ID, status, who handled it) is preserved for the audit trail, but the personal information is gone.
- **All connections are encrypted.** Communication with Gmail, Slack, Salesforce, and the AI classifier all use HTTPS encryption.
- **Logs don't contain personal information.** Application logs use internal IDs only — no names, phone numbers, or email content appears in log files.

If you notice any security concerns — for example, personal information appearing where it shouldn't — please let Bill know immediately.

## Manual Fallback

If the system is down, intakes go back to the manual process — Bill monitors the inboxes directly. Nothing changes about the Gmail accounts or Salesforce. The system is an overlay, not a replacement.
