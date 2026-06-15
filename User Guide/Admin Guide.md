# Admin Guide — IPUL Intake System

> Complete reference for owners and admins — includes everything from the Staff Guide plus admin-specific operations.

## What This System Does

The intake system monitors IPUL's email inboxes and automatically identifies new intake requests (including voicemails from Intermedia Cloud PBX). When it finds one, it extracts the contact information and posts it to Slack for review. Once approved, it assigns the intake to the next available staff member and forwards the original email.

## How Emails Are Classified

The system monitors two inboxes: `intakes@` and `parents@`. Not every email is an intake — the system uses a combination of rules and AI to sort them.

### Auto-Dispatched (No Review Needed)

| Source | Why | What happens |
|--------|-----|-------------|
| FormAssembly **Type 1 or Type 2** submission to `intakes@` | Type 1 = "Assistance for a child/youth/person with a disability" (main intake). Type 2 = "Have IPUL do something for your group" (training/service). Both are real intake-team work. | Auto-dispatched to the next person in rotation immediately (or queued for morning batch outside dispatch hours). Channel post tag: `[Type 1: assistance request]` or `[Type 2: do for us]`. |
| FormAssembly **Type 3** submission to `intakes@` | Type 3 = "ask a question more general, not related to IPUL's scope of work" — admits commercial pitches, internship asks, spam-with-a-name. Needs admin triage. | Posted to `#intake-review` with a `:warning: REVIEW REQUIRED` line on the *Form Path* field. |
| Unrecognized `intakes@` email (manual forward, unknown form path) | Anything landing in `intakes@` where the form path can't be parsed | Routes to `#intake-review` for human review — safe-default. |
| **Exception: replies** | If someone replies to a previously dispatched email, it needs human review | Posted to `#intake-review` as a normal review card |

Auto-dispatched intakes still appear in `#intake-review` as a notification (`:robot_face: Auto-dispatched — Name`) so the team can see them, but no buttons or approval is needed.

> **v0.11.14 form-type gate:** every FormAssembly submission to `intakes@` carries a `Form Path:` label on its review card or auto-dispatch channel post. Type 1 and Type 2 auto-dispatch; Type 3 and any parse-failure (manual forward, future fourth form path, FormAssembly wording change) route to review. The `:warning: REVIEW REQUIRED` suffix tells admins at-a-glance which cards need decisions.

### Auto-Filtered

These never reach `#intake-review` — the system recognizes them as junk instantly, saving AI processing. Auto-filtered emails appear in the activity modal — click **"Today's Activity"** or **"This Week"** on the daily `#intake-status` board to see what's been filtered, with sender domain, subject, and filter reason on each line. They also surface in the daily End-of-Day wrapup under the "Auto-Filtered" category. _v0.10.6 removed the per-event channel posts that used to land directly in `#intake-status` for each auto-filter; the activity modal and EOD post replaced them so the channel stays focused on right-now rotation state._

| Pattern | Examples |
|---------|----------|
| **Bounces & system senders** | `mailer-daemon@`, `noreply@google.com`, `postmaster@` |
| **Zeffy fundraising platform** | Donation receipts, event confirmations from `*@zeffy.com` |
| **Intermedia announcements** | System notices from `announce@intermedia.net` |
| **Empty voicemails** | Caller hung up without leaving a message ("Transcription is not available") |
| **Out-of-office replies** | "Out of Office:", "Automatic Reply:" |
| **Security alerts** | "A new sign-in on your Google Account", "Security alert" |
| **Website registration notices** | "Someone registered for the website" |
| **Mass mail / newsletters** | Any email with an "unsubscribe" link |
| **Idaho Statesman** | Newsletters and promotions from `*@idahostatesman.com` |
| **User-blocked senders** | Any domain/sender added via the Block Sender button or `/intake blocked add` |
| **Internal replies** | Staff replies from `@ipulidaho.org` addresses |

> **Note:** These filters only apply to the `parents@` inbox. The `intakes@` inbox treats ALL external email as an intake — even from `noreply@` or other system senders — because that inbox only receives intake submissions by design.

### Reclassify: Sending Any Decision Back to Review ("oh snap, whoops")

**v0.10.6 universal undo path** — the system lets you send ANY terminal-state intake back to review, not just auto-filtered ones. This catches the "I clicked the wrong button" mistake, the "the AI was wrong" case, and the "this auto-dispatched to the wrong person" case all with the same mechanism.

**Where to find the button:** Open the activity modal by clicking **"Today's Activity"** (or **"This Week"**) on the daily `#intake-status` board. Click the ℹ️ button next to any intake to open its detail view. If the intake is in a reclassifiable status (auto_rejected, rejected, kept, dispatched) AND within the 67-hour window, you'll see an **↩️ Reclassify (send back to review)** button at the bottom of the detail modal.

**What happens on click:**
1. The intake's status flips from its current terminal state → `pending`. The full action chain is preserved in `review_history` (JSON list, schema v12) so audit trail across multiple reclassifies on the same intake isn't lost.
2. A review card posts to `#intake-review` with a `:warning: *Reclassified*` banner. The card has the full button set (Approve / Edit / Not Intake / Keep / Direct Assign).
3. The Gmail message is marked **UNREAD** again — so it's visible in the inbox as if it had never been classified.
4. **AI classification is deliberately skipped** on the redo path — the human owns the decision from this point.

**Source-status-specific side effects:**

| Source status | What additionally happens on reclassify |
|---|---|
| `auto_rejected` | Base flow only. (Pre-v0.10.6 auto-filter channel posts still in `#intake-status` get struck-through with a reclassified-by footer for backward compat — new auto-rejects don't post to channel so there's nothing to strikethrough.) |
| `rejected` | Base flow only. The email is back in the queue for human re-decision. |
| `kept` | Same as rejected. |
| `dispatched` | **The original assigned staff member gets a strikethrough on their assignment DM AND a fresh "disregard, this was reclassified" DM** noting that the email you forwarded to them earlier is no longer the active assignment. **All admins + owner get a DM** about Salesforce cleanup needed — the Task and Intake_Log__c records the original dispatch created in SF are now stale and need to be cleaned up by hand (the system doesn't programmatically touch SF on reclassify). |

**67-hour window.** The button is visible (and clickable) for 67 hours after the intake's activity timestamp (`assigned_at` for dispatched intakes, `created_at` otherwise). This length covers Friday 5 PM Mountain → Monday 12 PM Mountain so you can correct weekend auto-assigns on Monday morning. Past 67 hours, the button is hidden; if you really need to revisit an older intake, work the original email in Gmail directly.

**Audit trail.** Reclassified intakes carry `review_action = "reclassify_revisit"` (latest single value, for backward-compat) plus the full action chain in `review_history` (JSON list). Multiple reclassifies on the same intake stack into the list — no cap, since if you're reclassifying that many times, it's a bad day already and the system shouldn't make it worse.

**If the email is gone.** If the original email has been archived/deleted from Gmail between the prior decision and your reclassify click, the review card falls back to the snapshot captured at the time of the prior decision. It will still let you make a decision but with fewer details than normal.

### Special Case: ChatGPT Verification Codes

When a ChatGPT verification code arrives at `parents@`, the system detects it, extracts the code, and posts it to `#general` as `:key: CHATGPT CODE` with the code displayed. These are not intakes and are not posted to `#intake-review`. The `SLACK_CHANNEL_GENERAL` environment variable must be set for this to work — if not configured, the code is logged but not posted.

### AI-Classified (parents@ Inbox)

Emails to `parents@` that pass the auto-filters go to the AI classifier (Gemini). The AI looks at the subject, sender, and body to decide if it's a real intake. It's trained to recognize these as **not intakes:**

- Surveys, feedback requests, or questionnaires
- Requests for IPUL to participate in a study or research project
- Solicitations disguised as "opportunities"
- Newsletters, marketing, or promotional content

If the AI is confident it's an intake, it extracts the contact info and posts a review card to `#intake-review`. If it's uncertain, the card still posts but is flagged for closer review.

### Non-English Emails

If the system receives an email in a language other than English (e.g., Spanish), the AI will:
1. Extract all structured data as usual (names, phone, issue summary — all translated to English)
2. Provide a full English translation of the original email body
3. Display the translation on the review card under a `:globe_with_meridians: Translation` section with the detected language noted

This means reviewers always see English summaries and can review the intake without needing to speak the original language.

### What You See in #intake-review

Most `intakes@` emails are auto-dispatched (you'll see a `:robot_face: Auto-dispatched` notification). Emails from `parents@` and replies to previous dispatches appear as review cards with buttons.

**PII Protection:** Review cards do **not** show contact names, phone numbers, email addresses, or child details inline. This keeps sensitive information out of the channel history. Instead, the card shows the confidence score, source type, contact type, issue summary, and urgency indicators — everything you need to make an approve/reject decision. To see the full contact details, click the **"View Contact Details"** button, which opens a private popup visible only to you.

| Button | What it does |
|--------|-------------|
| **View Contact Details** | Opens a private popup with full contact info (name, phone, email, child details, email body) — visible only to you |
| **Approve** | Accept the intake — assigns to next available staff, forwards the email |
| **Edit** | Modify extracted data before approving (fix names, phone numbers, etc.) |
| **Not Intake** | Reject — marks as not an intake, no assignment |
| **Not Intake — Keep** | Not an intake, but important — labels it in Gmail as `intake/not-intake-important` so it doesn't get lost |
| **Direct Assign** | Skip the rotation and assign this intake to a specific person |
| **Test** | Dismiss the card without any side effects — no assignment, no training correction, no log entry. Use when testing the system with sample emails |

After any button is pressed, the full review card **collapses** to a compact one-liner showing the outcome (e.g., `:white_check_mark: DISPATCHED — Intake #42: IEP help → @Allison (by @Bill)`). This keeps `#intake-review` scannable — you can instantly see what still needs attention vs what's been handled.

Each collapsed card has an **ℹ️ Details** button that opens a popup with the full intake summary — contact info, phone, email, issue details, voicemail transcript, assignment, and timestamps. Click it to review what the system captured without cluttering the channel.

### Data Retention

The system automatically purges personal contact information from intake records after **30 days**. This includes names, phone numbers, email addresses, child details, and issue descriptions. The intake record itself (ID, status, timestamps, who reviewed it) is preserved permanently for the audit trail.

This applies only to resolved intakes (dispatched, rejected, kept, test). Pending or approved intakes are never purged regardless of age.

If you click "Details" on a purged intake, the modal will show a notice that the data has been removed. The retention period is configurable via the `DATA_RETENTION_DAYS` environment variable (default: 30).

## How `#intake-status` Works

The `#intake-status` channel is your daily live-status surface. As of **v0.11.0**, its behavior is:

**Each morning at 8:30 AM Mountain (M-F):**
1. The bot **wipes all its own messages** from the channel — yesterday's SOD post, the previous Intake Status board, and any older accumulated noise. User messages (anything you or other admins typed manually) are NOT wiped — the bot only deletes things it posted.
2. Posts a fresh **Start of Day (SOD)** message with overnight content (what queued, what was auto-handled).
3. Runs the morning batch — assigns overnight-queued intakes to the next people in rotation.
4. Posts a fresh **Intake Status** message showing the rotation state with the just-assigned intakes reflected.

After the morning sequence, the channel has exactly two bot messages: SOD on top, Intake Status below. **The Intake Status board's header now shows today's date** in the format `:bar_chart: *Intake Status for (Tuesday, 5/12/26)*` (v0.11.1) — each day's board self-identifies at a glance, with the date updating automatically on each chat_update through the day.

**Throughout the day**, every status-changing event (`/intake in`, `/intake out`, manual dispatch, reclassify, etc.) updates the Intake Status message in place — no new messages get added, nothing to scroll past.

**At 5 PM Mountain (M-F)**, a final in-place refresh locks in today's activity counts on the Intake Status message and the bot scans for any unlabeled emails (DMing admins + owner if any are found).

**Buttons on the daily Intake Status board:**
- 📋 **Today's Activity** — every event today (dispatches, auto-filters, reclassifies, errors)
- 📅 **This Week** — last 7 days, date-grouped
- 📚 **Previous Intakes** — full history beyond the week, capped at 500 rows

The activity modals are the canonical archive — per-event channel posts were retired in v0.10.6 to keep the channel focused on right-now state. If you need to find a specific intake's history, use the modals or Salesforce as the source of truth.

**Weekend behavior:** no wipe and no new SOD on Saturday/Sunday. Friday's last state stays visible across the weekend until Monday's morning wipe.

## Role Hierarchy

| Role | Who | Capabilities |
|------|-----|-------------|
| **Owner** | One person (transferable) | Everything — promote/demote admins, transfer ownership |
| **Admin** | Designated by owner | Recruit/sever staff, direct assign, pause/resume, manage others' shifts/availability |
| **Staff** | Intake team members | Manage own shift and availability, view status |

## Three-Layer Staffing Model

Staff status has three independent layers:

1. **Roster** (is_active) — Managed by admin with `recruit` / `sever`
2. **Shift** (is_logged_in) — `login` / `logout` — staff or admin
3. **Availability** (tier) — `in` / `out` / `overflow` / `nobell` / `lurk` — requires login first

**New recruits start logged out.** They must `/intake login` to start their shift, which auto-sets them to Overflow. Then they can `/intake in` to enter normal rotation.

To receive intakes, a person must be: active (on roster) + logged in + not unavailable or lurking.

You must be **logged in** before you can set your availability tier. Stay logged in by default. For most absences (sick day, appointment, partial-day schedule, single day off, "out tomorrow") use `/intake out` — that's the regular tool, the rotation skips you for the day and you `/intake in` (or your auto-return date fires) when you're back. `/intake logout` is the **nuclear option** — only for extended absences (several days, vacation, multi-day travel, conference trips, training weeks); it clears rotation tracking and sidekick pairings. Either way, set your status before 8:30 AM Mountain (preferably end of the previous shift) — the morning batch fires at 8:30 and assigns to whoever is still set as available.

## Availability Tiers

| Tier | Icon | What it means |
|------|------|--------------|
| **Available** | :large_green_circle: | Normal rotation — you'll receive intakes up to the daily soft cap (6) |
| **Overflow** | :warning: | Backup — joins the rotation once all primary staff hit their soft cap |
| **No Bell** | :no_bell: | Heavier load — caps raised to soft 8 / hard 10 (vs the normal 6 / 8). You still receive intake DMs as normal |
| **Lurker** | :ghost: | Observe mode (admin/owner only) — logged in, not in rotation |
| **Unavailable** | :no_entry: | Out of rotation — you won't receive any intakes |

### Daily Caps

- **Soft cap (6):** When you hit 6 intakes in a day, the system skips you in the primary pool and starts pulling in overflow. You'll get a DM letting you know.
- **Hard cap (8):** At 8 intakes, you're done for the day — fully skipped. Caps reset at midnight (Mountain time).
- **No Bell caps:** No Bell staff have their own higher limits — soft cap at 8, hard cap at 10. Even Rocky eventually stays down.

### Lurk Mode

`/intake lurk` puts an admin or owner into **observe mode** — they remain logged in and can see all activity, but are completely invisible to the rotation. No intakes will be assigned to a lurker.

- **Who can use it:** Admin and Owner only (staff cannot lurk)
- **How to exit:** `/intake in` to rejoin the rotation
- **Status display:** Shows under "Not In Rotation" with a :ghost: icon

## Training Mode (Sidekick)

A **sidekick** is a trainee who shadows a mentor's intakes. When an intake is dispatched to the mentor, the sidekick receives a **training copy** — a DM with the same intake details, clearly marked as a training copy so they know it's not their assignment.

Sidekick is an **overlay**, not a tier — the trainee keeps their current availability. If they're `available` and sidekicking someone, they'll receive their own intakes *and* training copies. If they're `out` and sidekicking, they'll only see the training copies.

### Who Can Pair

- **Any staff in rotation** (available, overflow, or nobell) can attach a sidekick to themselves: `/intake sidekick @trainee`
- **Admin+** can pair anyone to anyone: `/intake sidekick @trainee @mentor`

### Commands

| Command | Who can run it | What it does |
|---------|---------------|-------------|
| `/intake sidekick @trainee` | Self (must be in rotation) | Attach someone as your sidekick |
| `/intake sidekick @trainee @mentor` | Admin+ | Pair a trainee to any mentor |
| `/intake unsidekick` | Self | Remove your own sidekick pairing |
| `/intake unsidekick @trainee` | Mentor or Admin+ | Remove a specific trainee's pairing |

### Auto-Cleanup

- **Logout** clears all sidekick pairings in both directions — if you log out, your sidekick is detached *and* anyone you're sidekicking is detached
- **Sever** does the same — removing someone from the roster clears all their pairings
- The `:mortar_board:` icon appears in `/intake status` showing the pairing

## Slack Commands

All commands use `/intake` in any Slack channel or DM. You can use `@mentions` (select from dropdown) or just type the person's name:

- `/intake promote @Melissa` (dropdown selection)
- `/intake promote melissa` (plain name)

**Tip:** Running `/intake` with no subcommand shows a help menu tailored to your role — staff only see staff commands, admins see admin commands too, and the owner sees everything.

### Shift Commands

| Command | What it does |
|---------|-------------|
| `/intake login` | Log in to the rotation (auto-sets you to Overflow) |
| `/intake logout` | Log out — **nuclear option** for extended absences (several days, vacation, multi-day travel, conference trips, training weeks). Clears rotation tracking + sidekick pairings; you'll `/intake login` again when you return. For single-day / partial-day absences use `/intake out` instead. |

### Availability Commands

| Command | What it does |
|---------|-------------|
| `/intake in` | Mark yourself as Available (normal rotation) |
| `/intake overflow` | Mark yourself as Overflow (backup only) |
| `/intake nobell` | Mark yourself as No Bell (caps raised to 8/10 — DMs still come) |
| `/intake out` | Mark yourself as Unavailable — single-day / partial-day / one-day absences (sick, appointment, partial schedule, etc.) |
| `/intake out until Tuesday` | Unavailable with auto-return date — `until <date>` is optional |
| `/intake lurk` | Observe mode — logged in but not in rotation (admin/owner only) |

### Info Commands

| Command | What it does |
|---------|-------------|
| `/intake status` | View the current rotation board (visible only to you) |
| `/intake history [Nd]` | See your recent intake assignments (e.g., `7d` for last 7 days) |
| `/intake docs` | Get links to documentation (Staff Guide, plus Admin Guide and Troubleshooting for admins) |

### Admin Commands — Staff Management

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake recruit <person>` | Add someone to the intake rotation | Owner, Admin |
| `/intake sever <person>` | Remove someone from rotation | Owner, Admin |
| `/intake promote <person>` | Promote staff → admin | Owner only |
| `/intake demote <person>` | Demote admin → staff | Owner only |

### Admin Commands — Targeting Others

Admins can manage other people's shifts and availability by adding a name:

| Command | What it does |
|---------|-------------|
| `/intake login <person>` | Start someone's shift |
| `/intake logout <person>` | End someone's shift |
| `/intake in <person>` | Set someone to Available |
| `/intake out <person>` | Set someone to Unavailable |
| `/intake overflow <person>` | Set someone to Overflow |
| `/intake nobell <person>` | Set someone to No Bell |

The affected person receives a DM notification when their status is changed by an admin.

### Admin Commands — Training

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake sidekick @trainee @mentor` | Pair a trainee to shadow a mentor | Owner, Admin |
| `/intake unsidekick @trainee` | Remove any trainee's sidekick pairing | Owner, Admin |

### Admin Commands — Salesforce

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake sf-link @person <SF_ID>` | Link a staff member's Salesforce User ID | Owner, Admin |

The SF User ID is the 15- or 18-character ID starting with `005` that identifies the user in Salesforce. This is required for Task ownership and Intake Log attribution. The system will remind you to run this when you recruit someone new.

### Admin Commands — Intake Resolution

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake resolve #ID not-intake` | Mark a stale intake as not an intake | Owner, Admin |
| `/intake resolve #ID keep` | Mark as not an intake but important | Owner, Admin |
| `/intake resolve #ID test` | Dismiss a test intake | Owner, Admin |

Use this when an intake is stuck as `pending` and doesn't have a working review card — e.g., early test intakes, intakes from before the card system was fully deployed, or intakes whose cards were lost. The `reject` alias also works for `not-intake`. Already-resolved intakes (dispatched, rejected, etc.) can't be resolved again.

### Admin Commands — Blocked Sender Management

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake blocked` | List all user-added blocked sender patterns | Owner, Admin |
| `/intake blocked add @domain.com [description]` | Block a sender domain (or prefix/exact pattern) | Owner, Admin |
| `/intake blocked remove @domain.com` | Unblock a sender pattern | Owner, Admin |

Blocked sender patterns use the same matching rules as the built-in filters:
- `@domain.com` — blocks all senders from that domain (including subdomains)
- `newsletter@` — blocks any sender starting with that prefix
- `spam@evil.com` — blocks one exact address

You can also block senders directly from the review card using the **"Not Intake + Ban"** button (danger styled, sits next to "Not an Intake"). Clicking opens a confirmation modal pre-filled with the **exact sender email** — the default scope is narrow (like a spam report), but you can widen it to `@domain.com` in the modal before submitting. On submit, the intake is rejected AND the pattern is added to the block list in one step. Admin-only.

> **Undoing a mistake:**
> - **In-flow unban:** if you reclassify an auto-filtered email (via the "Misclassified? Send to review" button on `#intake-status`), and that sender was caught by one of your user-added block patterns, the resulting review card appends an **"🔓 Unban"** button for each matching pattern — one click to roll the block back. Capped at 3 patterns shown.
> - **Manual unban:** use `/intake blocked` to see the list, then `/intake blocked remove @domain.com` to unblock. All block/unblock actions are recorded in the admin audit trail.

### Admin Commands — Rotation Control

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake reorder kristy melissa allison` | Set rotation order (use names) | Owner, Admin |
| `/intake pause` | Pause all automatic processing (emails queue safely) | Owner, Admin |
| `/intake resume` | Resume automatic processing | Owner, Admin |

### Admin Commands — Ownership

| Command | What it does | Who can run it |
|---------|-------------|---------------|
| `/intake transfer-ownership <person>` | Transfer system ownership | Owner only |

**Transfer-ownership notes:**
- Requires typing CONFIRM in a dialog box
- The old owner becomes an admin (not removed)
- This action is logged and cannot be undone except by the new owner
- Only use this for permanent leadership transitions

## Capacity Management

### How Rotation Works

When an intake is approved, the system assigns it using a two-phase cascade. Within each phase, the person with the fewest assignments today who was assigned longest ago goes first (continuous round-robin).

**Phase 1 — Primary pool (under soft caps):**
- Available (under soft cap 6) + No Bell (under soft cap 8) compete in one round-robin
- This is the normal operating mode for most of the day

**Phase 2 — Merged pool (soft caps exhausted):**
- Once all primary staff hit their soft caps, Overflow staff **merge in** alongside primary staff who are between their soft and hard caps
- Available (under hard cap 8) + No Bell (under hard cap 10) + Overflow (under hard cap 8) all share one combined round-robin
- Staff drop out individually as they hit their hard cap

If nobody is available at any tier, the system alerts admins via DM and the intake remains in "approved" status for manual handling.

### Fairness

The round-robin is continuous across midnight resets — it doesn't restart when daily counts go to zero. If Alice took the last call yesterday, Bob gets the first call today.

When staff log back in after being logged out, they go to the front of the queue. This ensures nobody benefits from being absent while others took calls.

### Position Numbers

`/intake status` shows contextual position numbers that reflect actual dispatch order:

- **Primary Rotation** starts at `#1` and counts up — these staff are assigned first
- **Overflow Pool** continues the numbering from where primary left off — shows they're next after primary is exhausted
- **Not In Rotation** all show `#0` — clearly signals they won't receive intakes

Use `/intake reorder` with names to change the underlying rotation order:

```
/intake reorder kristy melissa allison sarah
```

### Daily Reset

All daily counters reset at **midnight Mountain time**. The 8:30 AM morning batch then dispatches any intakes approved overnight.

## Slack Channels

| Channel | Purpose |
|---------|---------|
| `#intake-review` | Review cards with action buttons. After action, cards collapse to compact one-liners. Sender block confirmations also post here. **This is the only channel that triggers notifications.** |
| `#intake-status` | **Status board + activity browser + auto-filter notifications.** The board shows three count lines: **Today**, **This week (since Mon M/D)** (hard-resets every Monday at midnight Mountain — clear week-over-week boundary), and **Previous 7 days** (rolling 7-day window for smoothed volume). Auto-updates (silently, via edit-in-place) when assignments are made or staff change status. The status board summary breaks out counts separately: dispatched, not-intake, and auto-filtered. Two interactive buttons at the bottom: **"Today's Activity"** (chronological) and **"This Week"** (grouped by category). Click to open a modal showing all intake activity — auto-assigned, auto-filtered, admin assigned, admin declined. Each entry has a detail button for the full record. Auto-filtered emails also post a real-time one-liner here (sender domain, subject, reason) so filtered items are visible without opening the activity modal. Use `/intake status` to check privately. |

> **Note:** `#intake-log` was retired in v0.8.0. The audit trail now lives in the database and is accessible through the activity modals on `#intake-status`. The `SLACK_CHANNEL_LOG` env var is still accepted but no longer required.

## Hours

Two different time windows operate side-by-side. Don't confuse them.

### System Dispatch Hours — M-F 8:30 AM – 5 PM Mountain

The system dispatches intakes **Monday–Friday, 8:30 AM – 5 PM Mountain** (America/Boise).

- Review cards post to `#intake-review` 24/7 (emails are always being monitored)
- Reviewers can approve at any time
- But actual assignment + DM + email forward is deferred until the next dispatch-hour window
- At **8:30 AM each business day**, a morning batch dispatches all approved-but-unassigned intakes from overnight/weekend

### IPUL Business Hours — 9 AM – 5 PM Mountain

The system's dispatch window is **not** the same as IPUL's actual business hours for outbound contact. **Staff should not call families before 9 AM or after 5 PM Mountain.** If an assignment lands at 8:30 from the morning batch, the prep work (read the email, look up the family in Salesforce) can start, but outbound calls wait until 9 AM.

## When You Get an Intake

You'll receive:
1. **A Slack DM** with a summary of the intake — includes contact name, phone number, email address, and issue summary.
2. **A forwarded email** with the original message from the parent/provider

No Bell mode does **not** suppress the DM — that's a common misconception. No Bell only raises your daily caps (8/10 instead of 6/8); notifications are unchanged.

## Notifications

### Staff Notifications

| DM Message | What it means |
|------------|--------------|
| "You've hit the soft cap (6)" | System will try others first, but you may still get more if everyone else is capped too |
| "You've hit the hard cap (8)" | You're done for the day — no more intakes until midnight reset |
| Status change notifications | When an admin changes your status, you'll get a DM letting you know |

### Admin Notifications

| DM Message | What it means |
|------------|--------------|
| "New intake needs review" | A new intake was posted to `#intake-review` — all logged-in admin+ staff get this alert. Once reviewed, this DM updates in-place to show the outcome (e.g., `✅ Intake resolved — Name → @assignee (by @reviewer)`). |
| "Nobody is logged in" | Business hours, no assignable staff — owner gets this every 30 minutes until resolved |

## "Nobody Logged In" Alerts

The system monitors whether any staff are available for intakes:

- **Immediate alert:** When someone runs `/intake out` or `/intake logout`, or an admin severs a staff member — if that was the last assignable person, the owner gets a DM immediately.
- **Business hours check:** During M-F 8:30 AM – 5 PM Mountain, the system checks every poll cycle. If nobody is Available, Overflow, or No Bell, the owner gets a DM **every 30 minutes** until someone logs in.

The alert message includes instructions for quick fixes (`/intake in`, or use the *Direct Assign* button on a review card).

## Recruiting New Staff

When you run `/intake recruit <person>`, the system will:
1. Look up their Slack profile for display name and email
2. Add them to the end of the current rotation
3. Set them as **logged out** (they must `/intake login` to start)
4. Send them a DM notifying them they've been added
5. Record the action in the audit trail
6. Post updated status to `#intake-status`
7. **Remind you** to link their Salesforce User ID with `/intake sf-link`

Previously severed staff can be re-recruited — their history is preserved. If their Salesforce ID was already linked, the reminder is skipped.

### Onboarding Checklist

After recruiting someone new:
1. `/intake recruit @person` — adds them to the roster
2. `/intake sf-link @person <SF_ID>` — links their Salesforce User ID (get this from Salesforce Setup → Users)
3. Have them run `/intake login` and `/intake in` when ready

## Severing Staff

When you run `/intake sever <person>`, the system will:
1. Set them to inactive (removed from rotation)
2. Send them a DM notifying them they've been removed
3. Archive their assignment history (not deleted)
4. Record the action in the audit trail
5. Post updated status to `#intake-status`

## Tips

- Stay logged in by default — don't preemptively log out just because you have something coming up
- `/intake in` when you're ready for intakes; `/intake out` is the regular tool for single-day, partial-day, or next-day single absences (sick, appointment, partial schedule like "only until noon", etc.)
- `/intake out until Tuesday` gives you auto-return on a date — `until <date>` is optional, you can also just `/intake out` and manually `/intake in` when you're back
- `/intake logout` is the **nuclear option** — only for extended absences (several days, vacation, multi-day travel, conference trips, training weeks). Clears rotation tracking + sidekick pairings; you'll `/intake login` again when you return
- If you know in advance you won't be available the next day, set your status (out or logout) before 8:30 AM Mountain — the morning batch fires at 8:30 and assigns to whoever's still set as available
- On light days, `/intake overflow` lets you help without being first in line
- `/intake nobell` when you want to keep absorbing intakes past the normal soft cap — caps go to 8/10 and DMs keep coming (No Bell is *not* silent — see clarification above)
- Check `#intake-status` anytime to see where everyone stands
- Position numbers (#1, #2, #3) flow through Primary → Overflow showing dispatch order; `#0` means not in rotation

## All Admin Actions Are Logged

Every admin action is recorded in the database audit trail with:
- Who performed the action
- What they did
- Who was affected
- Timestamp

All activity is browsable through the **activity modals** on `#intake-status` (click "Today's Activity" or "This Week"). The `#intake-status` board is automatically updated after any state-changing command or dispatch, giving everyone a real-time view of the rotation.

## Reports

The system posts two scheduled bookend reports to `#intake-status` each business day (v0.10.0+ — retired the old daily/weekend reports, which had an accounting drift bug where auto-filtered intakes were excluded from the breakdown):

| Report | When | Window | What it covers |
|--------|------|--------|----------------|
| **Start of Day rollup** | 8:30 AM M-F, before morning batch dispatch | Previous EOD (5 PM prior business day; **Fri 5 PM on Mondays**) → now | Overnight auto-approved queue, auto-filtered intakes, any errors. Empty-state: "Nothing queued overnight." Monday's window absorbs the whole weekend. |
| **End of Day wrapup** | 5:00 PM M-F | Today 8:30 AM → now | Full day's activity grouped by category (Auto-Assigned / Auto-Filtered / Admin Assigned / Admin Declined / Kept / Errors), pending intakes explicitly flagged as "rolling over to tomorrow's queue", staff-on-shift, unlabeled-email scan. |

Both reports use the same grid + icon format as the **Today's Activity** / **This Week** modals on the status board, so the visual language is consistent across surfaces.

**Error handling:** if any intake has `status='error'` in the EOD window, all admins + the owner receive a DM alerting them to check the EOD wrapup in `#intake-status`. Errors indicate pipeline failures that warrant manual investigation.

**Pending rollover:** intakes still in `pending` status at 5 PM are listed in the EOD wrapup and carry forward as "unassigned in the queue" into the next morning's SOD report. No action is required at EOD for them — they resume the normal review flow on the next business day.

**Reports scan Gmail for unlabeled emails** — messages with no `intake/*` label, which may have slipped through processing or been read manually before the system could catch them.

## Gmail Labels

The system applies labels to every email as it moves through the pipeline:

| Label | Meaning |
|-------|---------|
| `intake/processing` | System is currently working on this email |
| `intake/pending-review` | Posted to `#intake-review`, waiting for a button press |
| `intake/dispatched` | Approved and assigned to a staff member |
| `intake/not-intake` | Rejected — not an intake |
| `intake/not-intake-important` | Not an intake, but flagged as important (Keep button) |

If you see an email in the inbox with **no `intake/*` label**, it may have been missed. The daily and Monday reports automatically flag these.

## Reprocessing a Misclassified Email

If the system incorrectly classified an email as NOT_INTAKE, you can trigger reprocessing directly from Gmail:

1. **Open the email** in the `intakes@` or `parents@` inbox
2. **Remove all `intake/*` labels** — clear `intake/not-intake` (or any other intake label)
3. **Mark the email as unread**

On the next poll cycle (within 2 minutes), the system will detect both signals and re-run the full pipeline — re-classifying, extracting data, and posting a new review card to `#intake-review`.

> **Important:** This only works for emails classified as NOT_INTAKE. Emails already dispatched as INTAKE are managed through the Slack review UI.

### How It Works (Technical)

The poller checks every processed email in the 2-day window:
- If it was classified as NOT_INTAKE, the system does a lightweight Gmail API check (`format=minimal`)
- If the email is **UNREAD** and has **no `intake/*` labels**, it's treated as a user-initiated reset
- The system deletes the DB record and re-runs the full pipeline (classification → extraction → review card)
- Both signals are required to prevent false positives from race conditions

## Security & Data Protection

The intake system handles sensitive personal information — names, phone numbers, email addresses, and details about children with disabilities. The following protections are in place:

### PII Protection in Slack

Review cards in `#intake-review` do **not** display contact details (names, phones, emails, child info, email body) inline. This prevents sensitive information from persisting in Slack channel history where any workspace member could scroll back and read it.

- **Review cards** show only operational info: confidence score, source type, contact type, issue summary, and urgency indicators
- **"View Contact Details" button** opens a private modal visible only to the person who clicks — PII is never broadcast to the channel
- **Collapsed cards** (after approve/reject) use "Intake #N" instead of contact names
- **Auto-reject entries** in activity modals show sender domain only (e.g., `@example.com`), not full email addresses
- **Admin notification DMs** reference intake IDs instead of contact names

### Data Retention

Personal information is automatically purged from the database after **30 days**:

| What's purged | When | What's preserved |
|---------------|------|-----------------|
| Contact names, phones, emails | 30 days after intake creation | Intake ID, status, timestamps |
| Child names, ages, school districts | 30 days after intake creation | Who reviewed it, what action was taken |
| Issue details, email body content | 30 days after intake creation | Classification confidence score |
| AI reasoning (may contain content summaries) | 30 days after creation | Classification result (INTAKE/NOT_INTAKE) |

- Only resolved intakes are purged (dispatched, rejected, kept, test)
- **Pending and approved intakes are never purged** regardless of age
- The purge runs automatically once per day
- Configurable via `DATA_RETENTION_DAYS` environment variable (default: 30)

### Credential Security

- All API credentials (Gmail, Slack, Gemini, Salesforce) are stored in a `.env` file with **owner-only permissions** (not readable by other users)
- Gmail service account key is in a dedicated `secrets/` directory mounted **read-only** into the container
- No credentials are committed to version control
- The SQLite database files have restricted permissions (owner + group only)

### Logging

Application logs do **not** contain personally identifiable information. Logs use internal message IDs as correlation keys — email subjects, sender addresses, contact names, and AI response content are excluded from log output.

### Data in Transit

All external API communication uses HTTPS/TLS encryption:

| Connection | Encryption |
|------------|-----------|
| Gmail API | HTTPS (Google endpoints) |
| Slack API | HTTPS (Socket Mode + API calls) |
| Gemini / LLM API | HTTPS (provider endpoints) |
| Salesforce API | HTTPS (Salesforce endpoints) |

The container makes **outbound connections only** — no ports are exposed and no inbound traffic is accepted.

### Container Security

- Runs as a **non-root user** (`appuser`) inside the Docker container
- Secrets mounted **read-only** — the container cannot modify credentials
- Docker log rotation configured (3 files, 10MB max each)
- Container restart policy: `unless-stopped`

### Blocked Sender Management

Admins can block junk sender domains at runtime without code changes:

- **Block Sender button** on reject entries in activity modals and `#intake-review`
- `/intake blocked` commands to list, add, and remove patterns
- All block/unblock actions are audit-logged
- Pattern types: domain (`@domain.com`), prefix (`newsletter@`), or exact match

## Manual Fallback

If the system is down, intakes go back to the manual process — Bill monitors the inboxes directly. Nothing changes about the Gmail accounts or Salesforce. The system is an overlay, not a replacement.
