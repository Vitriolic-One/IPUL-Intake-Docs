# Change Log — IPUL Intake System

> Version history — what changed and when.

## v0.11.16 — Fix activity-detail button from SOD/EOD channel posts (views_push trigger_id race) (2026-06-15)

**Why:** Bill 2026-06-15: *"the icon + #id list on the Start of day (currently showing #463 to #467) are not working as you click them — it thinks and acts like a popup should be running, but they don't."*

Same shape of bug v0.11.10 → v0.11.11 hit on the auto-event review button, surfacing now on the SOD/EOD activity-grid lines. The `activity_detail_<id>` action handler tried `views_push` first and fell back to `views_open` on exception. That worked when the click originated *inside* an open modal (push had a parent view to push onto), but failed silently from *channel-post* clicks (SOD/EOD activity grid, auto-event posts): `views_push` raised because there was no parent, the fallback `views_open` then lost the race against Slack's short-lived `trigger_id` (typically a few seconds), and the user saw the "thinking" indicator with no modal ever opening.

**Fix:** `_open_or_push_modal` helper in `src/slack_bot/app.py` inspects `body["container"]["type"]` BEFORE making any Slack API call. `"view"` → `views_push` (stack navigation, "Back" button). Anything else (`"message"` for channel-post clicks, or missing/unknown) → `views_open` (fresh modal, "Close" button). The previous try/except `views_push` → `views_open` pattern is gone — every code path makes exactly one Slack call, no wasted trigger_id seconds.

The handler `handle_activity_detail` at `app.py:3043` now calls the helper instead of the in-line try/except, preserving the same modal block content for both branches.

**Tests:** `tests/test_v011_16.py` — 11 new tests. Container type routing (`"view"` → push, `"message"` / missing / unknown → open). Trigger_id passthrough. Title + blocks passthrough. Button-label conventions (Back for push-stack, Close for open-fresh). Sanity check: every code path through the helper makes exactly one Slack call. Full suite: **603/603**.

**Operationally:** intakes #463–#467 (and every future SOD/EOD activity-grid line) now open the intake detail modal correctly when clicked from a channel post. Same modal content as `/intake activity` → row → details; same Reclassify button when applicable (within the 67-hour reclassify window).

## v0.11.15 — Dual week summary line: "This week (since Mon)" + "Previous 7 days" (2026-06-15)

**Why:** Looking at the status board on Monday 6/15 at the start of the week, Bill noticed that "This week" was including last Friday / Saturday / Sunday — confusing for non-technical staff who naturally read "this week" as "this calendar week starting Monday." The single-line rolling-7-day summary was conflating two different operator questions: *"where do we stand in our weekly cadence?"* and *"what's our recent volume?"*

**Fix:** Replace the single `This week: ...` line on the status board / SOD / EOD output with two explicit lines:

```
Today: 3 dispatched · 2 not-intake · 1 auto-filtered
This week (since Mon 6/15): 3 dispatched · 2 not-intake · 1 auto-filtered
Previous 7 days: 18 dispatched · 11 not-intake · 5 auto-filtered
```

The `since Mon M/D` label is in the line every day — concrete dates, no decoding. On Monday morning the two lower lines start similar (this-week begins at zero and grows); by Friday they diverge meaningfully. The Mon-start boundary resets cleanly every Monday at 00:00 Mountain time.

**Implementation:**

- `get_intake_stats(conn)` in `src/db/queries.py` extended with three new count keys (`since_monday_assigned`, `since_monday_rejected`, `since_monday_auto_filtered`) and a `monday_label` formatted as `"M/D"`. Existing keys preserved for backward compatibility.
- Mon-start boundary is computed in Python from `BUSINESS_TZ` (`America/Boise`) — Python's `weekday()` (Mon=0..Sun=6) minus that-many days, midnight-zeroed, converted to UTC for comparison against the DB's UTC-naive stored timestamps. SQLite's `weekday N` modifier is forward-only and would need wrap-around arithmetic to express *"most recent past Monday including today"*, so the Python-side computation is cleaner.
- `_format_rotation_status` in `src/slack_bot/commands.py` (the single shared formatter behind `/intake status`, the `#intake-status` pinned board, AND the SOD/EOD posts per v0.10.1) replaced the single line with three.

**Operator-side principle codified:** every user-facing surface (`#intake-review`, `#intake-status`, SOD/EOD, DMs) is read by non-technical staff. Default to **explicit + plain + concrete dates** over **terse + technical**. Saved as the `feedback-clarity-for-non-technical-staff` memory entry — applies to every future UX call.

**Tests:** `tests/test_v011_15.py` — 15 new tests covering version bump, new `get_intake_stats` keys, `monday_label` format, Mon-start boundary behavior across all weekday cases (Mon morning shows only today, Thursday shows Mon→now, Sunday late shows full Mon-Sun, post-midnight Mon resets), inclusive boundary at Mon 00:00 MT, rejected + auto-filtered count buckets, and end-to-end formatter integration (the three summary lines all render with the correct label). Full suite: **592/592**.

**Docs:** Staff Guide + Admin Guide pick up a one-sentence note about the new two-line format. PDFs regenerated and pushed to Drive.

## v0.11.14 — FormAssembly Type 3 routes to review; Type 1/2 keep auto-dispatching (2026-06-10)

**Why:** Pre-v0.11.14, every non-reply email landing in `intakes@` auto-dispatched. The FormAssembly form has three routing paths under the question *"Would you like:"*

1. *"Assistance for, or on behalf of, a child / youth / person with a disability?"* — Type 1, the main intake.
2. *"To arrange for Idaho Parents Unlimited to do something for you or your group?"* — Type 2, the training/service-request path.
3. *"To ask a question about something more general and not related to IPUL's scope of work."* — Type 3, the catch-all.

Type 3 admits anything: commercial pitches, internship requests, "we'd like to sell you something" disguised as a question, misdirected general inquiries. Intake 449 (2026-06-10) was the precipitating example — an "Animated Explainers" commercial pitch submitted under Type 3, auto-dispatched at 8:30 AM via the morning batch, and handed straight to a staff intake worker before anyone noticed.

**Fix:** Type-aware gate on the intakes@ auto-dispatch path.

### Parser

`src/classifier/extract.py` gains `_parse_form_request_type(body)` — anchors on `Would you like:` and scans the next ~1500 chars for one of three distinctive substrings. Returns `"assistance_request"` / `"do_for_us"` / `"general_question"` or `None`.

Same shape as v0.11.5's `_parse_form_contact_name` — short distinctive substring inside an anchored window. Robust to curly-vs-straight apostrophes, whitespace drift, and the trailing parenthetical clarification FormAssembly adds after each answer. The HTML-strip helper applied here directly so HTML-only FormAssembly bodies don't degrade silently.

Result lands in `extracted_data["form_request_type"]`. Stashed on both the LLM-success path AND the fallback path — same defense-in-depth lesson v0.11.6 taught us about the contact_name override (every overlay applied to the success path also has to apply to the fallback, or it's a back door).

### Gate

`_process_email` in `main.py`:

- Before: `if is_intakes_inbox and not is_reply:` → auto-dispatch.
- After: `if is_intakes_inbox and not is_reply and form_type in ("assistance_request", "do_for_us"):` → auto-dispatch.

Type 3 (`"general_question"`) AND any case where the type field can't be parsed — manual forward to intakes@, a future fourth form path, anything novel — falls through to the review-card path. **Safe-default per the v0.11.12/v0.11.13 rule: bias every fix toward "route to review" over "drop."** A real Type 1 assistance request that ends up in review is a click for an admin; a Type 3 spam pitch that auto-dispatches wastes a staff intake.

New diagnostic log line `auto_dispatch_skipped_intakes` fires when intakes@ skips auto-dispatch — includes the reason (`"type_3_general_question"` vs `"form_type_unparsed"`). If FormAssembly ever changes the routing-question wording, the `"form_type_unparsed"` rate will spike in logs before any real intake gets mis-routed.

### Display

Type label appears on every review card (`src/slack_bot/review.py`) and on the per-event auto-dispatch / auto-approve channel posts in `main.py`:

- **Type 1 / 2 review cards** — `*Form Path:* Type 1: assistance request` (no warning).
- **Type 3 / parse-failure review cards** — `:warning: *Form Path:* Type 3: general question — REVIEW REQUIRED`.
- **Auto-dispatch channel post** — `:robot_face: *#450* Jane Doe — IEP help → @Allison — Auto-dispatched [Type 1: assistance request]`.
- **Off-hours auto-approve post** — same shape with `Auto-approved, queued overnight [Type 2: do for us]`.

Shared display labels live in `extract.py` (`FORM_REQUEST_TYPE_DISPLAY_LABELS` dict + `form_request_type_label()` helper) so tweaking a label is a one-file edit.

### Tests

`tests/test_v011_14.py` — 32 new tests. Parser cases (Type 1/2/3, no-anchor, unknown-answer, empty, curly-apostrophe, whitespace-variance, trailing-parenthetical, window-bounded). Display labels (3 known + None + unknown defensive). Extraction wire-up (LLM-success path stashes, fallback path stashes, HTML-only body strips first, non-website_form source doesn't get the field). Auto-dispatch gate (Type 1/2 dispatch, Type 3 / parse-failure / unknown all route to review). Review-card rendering (Type 1/2 no warning, Type 3 + parse-failure both render `:warning:` + `REVIEW REQUIRED`, non-website_form source has no Form Path line).

`tests/test_pipeline.py` — two existing intakes@ tests updated with `form_request_type` in the mocked extraction so they still exercise the auto-dispatch path. Full suite: **577/577**.

### Intake 449

Already manually handled before v0.11.14 shipped. The Animated Explainers commercial pitch was identified and rejected by the assigned staff member at receipt. v0.11.14 prevents the same class of submission from reaching a staff intake worker in the first place.

## v0.11.13 — Reliability hardening: close silent-intake-loss paths (2026-06-05)

**Why:** v0.11.12 fixed intake 417 (an Intermedia voicemail Gemini confidently rejected). A code-review pass on top found the pipeline still had several ways a VALID intake could be silently lost or rejected. v0.11.13 closes them. Guiding principle: the worst failure is a real intake never reaching a human — bias every fix toward "route to `#intake-review`" over "drop."

### Change 1 — Surfaced-state + reconciler (HIGH)

Schema v12 → v13 adds two columns to `intakes`: `surfaced_at` (TEXT, nullable — ISO timestamp when the review-card `chat_postMessage` actually landed) and `surface_attempts` (INTEGER, default 0).

Pre-v0.11.13, `_process_email` committed `processed_emails` + `mark_as_read` + the *Pending Review* Gmail label BEFORE the review-card `chat_postMessage`, which was wrapped in try/except-log-only. On a Slack outage the intake row existed and was labeled handled, but no card showed up and the email was never re-polled — silent permanent loss. The 5pm leak-scan missed it because the email WAS labeled.

The fix:
- `mark_intake_surfaced(conn, id)` is called ONLY on a successful review-card post — `result["ok"]` is True AND `result["ts"]` non-empty. Raise, `ok=false`, or missing `ts` all leave `surfaced_at` NULL.
- `_reconcile_unsurfaced_intakes` runs from `_run_housekeeping` every poll cycle. It queries pending intakes whose `surfaced_at` is still NULL and `created_at < now − 2 × poll_interval` (gives the first attempt time to actually try), rebuilds each from the stored row (the original `ParsedEmail` is gone by the next cycle), and re-posts.
- At `surface_attempts == 3`, fire a one-time FAILSAFE owner-DM. The reconciler keeps retrying every cycle after that; the first cycle that lands clears the row. No secondary alerts at attempt 4, 5, ... — alert-once-then-retry.

Rebuild-from-row requires fields the LLM extraction doesn't capture — `email.subject`, `email.gmail_account`, `email.message_id`, `classification.classification`, `classification.reasoning`. `_process_email` stashes those into `extracted_data` under underscore-prefixed keys (`_email_subject` etc.) BEFORE `create_intake`. This is runtime operational data already covered by the existing 30-day `purge_old_intake_pii` — not the kind of frozen-archive PII the 2026-06-05 redaction policy targets.

### Change 2 — Discriminate bulk mail by HEADER, not the word (HIGH)

`_is_junk_by_body` was rejecting any parents@ email with the bare word "unsubscribe" anywhere in the body or HTML. That included real parents who mentioned or quoted the word. Replaced by `_has_list_unsubscribe_header`: check the RFC 2369 `List-Unsubscribe` header. Mass-senders set it; humans don't.

`ParsedEmail` gains a `list_unsubscribe` field, populated from the header at parse time. The classify pre-filter checks the header for parents@ mail; if present → NOT_INTAKE. The bare body regex is gone — humans typing the word flow through to AI classification.

### Change 3 — Voicemail pre-filter bypass (MEDIUM)

The v0.11.12 NOT_INTAKE → UNCERTAIN guardrail only applied to AI verdicts. Voicemails could still be rejected by the parents@ pre-filter (`_is_ignored_sender` / `_is_junk_by_subject` / what was `_is_junk_by_body`) BEFORE classification ever ran. Per Bill 2026-06-04: *"Cloud PBX Voicemail — this never gets trashed, worst case is an admin looks at it."*

At the top of the pre-filter block: if `sender == IPUL_VOICEMAIL_SENDER`, skip the ignored-sender / junk-subject / list-unsubscribe filters and fall through to AI classification (the v0.11.12 guardrail catches confident NOT_INTAKE there). `_is_empty_voicemail` (caller hung up — no transcription) remains the ONE allowed rule-based rejection on this sender.

### Change 4 — Per-email isolation + constant collapse (MEDIUM)

- The poll loop now wraps each `_process_email` call in try/except-log-and-continue. A raise on one email no longer aborts the rest of the batch; the surfaced_at reconciler from Change 1 catches anything that gets stuck mid-process.
- `VOICEMAIL_SENDER` and `IPUL_VOICEMAIL_SENDER` were duplicate constants holding the same string. Collapsed to `IPUL_VOICEMAIL_SENDER`; `_is_empty_voicemail` and the L611 AI guardrail now reference the same name.

**Tests:** 27 new in `tests/test_v011_13.py` covering version + schema, List-Unsubscribe helper + integration, voicemail bypass + empty-rejection, constant collapse, migration columns + default state, the three new queries, the rebuild helper (4 cases including missing metadata, purged data, invalid JSON), and the reconciler (success + raise + `ok=false` + missing-`ts` + 3rd-fail-crossover DM + alert-once-then-retry + missing-metadata path). `tests/test_classifier.py::TestBodyJunkDetection` rewritten as `TestListUnsubscribeHeader` to mirror the v0.11.13 behaviour. `tests/test_db.py` + `tests/test_blocked_senders.py` schema-version assertions bumped 12 → 13. Full suite: **545/545**.

**Companion: PII redaction sweep** landed in the same release window (separate commits — see `feedback-redact-contact-pii` memory entry). Contact PII for intake 417 was stripped from `tests/test_v011_12.py`, the v0.11.12 Change Log entry, and the on-box saved-session summary; the raw `.jsonl` saved session was deleted. `git filter-repo` rewrote history scrubbing the same strings from every commit on `main`, and `origin/main` was force-pushed to the rewritten history (`06e1c2d` → `e8f2a3d`). Going forward, contact PII from verified intakes uses bracketed placeholders (`[redacted name]`, `[redacted phone number]`, `[redacted email]`, `[redacted address]`) in permanent artifacts. Runtime pipeline (Gmail bodies, DB `extracted_data` at runtime, Slack DMs, Salesforce, daily backups) is explicitly out of scope — the system's existing retention policies already drop it.

## v0.11.12 — Fail-safe defenses against silent classification rejection (2026-06-04)

**Incident:** Intake 417, 2026-06-04. A real voicemail from a parent seeking help (parental alienation, 1m27s recording) arrived via `voicemail@intermedia.com` to `parents@`. The Intermedia Cloud PBX notification was HTML-only with the full transcript embedded inside `<table>` / `<td>` markup. Gemini saw raw HTML at classification, missed the transcript, and confidently (confidence **1.0**) returned `NOT_INTAKE` with reasoning *"does not provide a transcription."* The intake was silently auto-rejected — no Salesforce, no DM, no forward, no admin visibility. Bill caught it manually and noted: *"the entire point of the system existing, is that this never happens... this is the worst possible failure."*

**Likely upstream cause:** the `google-genai` SDK jumped from 1.x to 2.8.0 during today's container rebuilds (`>=1.0.0` floor in `pyproject.toml` admitted the major-version bump silently). Bill's monitoring corroborates that pre-cutover HTML voicemails were reaching review for manual approval, not being confidently rejected — the behaviour shift lines up with the first `--build` after cutover. Can't be conclusively proven from one data point, but consistent.

**Three layered fixes ship together. Stops the bleed at multiple levels:**

### Change 1 — Strip HTML before LLM classification (parallel to v0.11.7)
`src/classifier/classify.py:530` was passing `body_html` straight to the prompt when `body_text` was empty. Mirrors v0.11.7's extraction-side fix: `body_text` wins, then `_strip_html(body_html)`, then `snippet`. The `_strip_html` helper is duplicated from `extract.py` (extract.py imports private helpers from classify.py — reversing would create a circular import). If a third call site appears, lift to `src/classifier/util.py`.

### Change 2 — IPUL Primary Intake Line voicemail guardrail
Per Bill's policy: *"Cloud PBX Voicemail `<voicemail@intermedia.com>` — this never gets trashed — worst case is an admin looks at it."* Exact-match sender check after classification: if `sender_email == "voicemail@intermedia.com"` and `classification == NOT_INTAKE`, downgrade to `UNCERTAIN`. The email lands in `#intake-review` instead of being silently dropped. Other voicemail-shaped senders (RingCentral, Grasshopper, other carriers' forwards to parents@) are deliberately NOT covered — those are regular emails and classify normally. Constant `IPUL_VOICEMAIL_SENDER` lives at module scope; if IPUL ever changes phone systems, that's the one line to update.

### Change 3 — Pin `google-genai>=1.0.0,<2.0.0` in `pyproject.toml`
Prevents the next major-version SDK bump from silently shifting Gemini Flash decision behaviour the way the 1.x → 2.x bump apparently did this week. Rebuild after merge will pull a 1.x version.

**Manual recovery for intake 417:** Bill reclassified it manually via `/intake activity` → row → Reclassify. The reclassify mechanism sends the email back through extraction (which has been HTML-stripping since v0.11.7) and posts a real review card. Standalone from this code change.

**Tests:** `tests/test_v011_12.py` covers `_strip_html` basics, the classifier prompt HTML-strip end-to-end (intake 417 body shape included), AND the voicemail guardrail across six cases — high-confidence NOT_INTAKE → UNCERTAIN, low-confidence NOT_INTAKE → UNCERTAIN, INTAKE-unchanged, other-carriers-not-protected, case-insensitive sender match, non-voicemail unaffected. Full suite: 518/518.

## v0.11.11 — Hotfix: auto-event button uses `intake_details` handler + "Details" label (2026-06-04)

**Bill 2026-06-04:** *"the review button is not launching anything ... replace 'review' with 'details' as it was previously."*

v0.11.10 wired the channel-post button to action_id `activity_detail_<id>` (regex handler at `app.py:3043`) to inherit the rich modal's Reclassify-when-applicable behaviour. In practice the button visibly did nothing when clicked. Root cause: that handler tries `views_push` first, which requires an open modal as a parent. From a channel post there is no parent modal, the push fails, and the `views_open` fallback in the except block races the trigger_id (which Slack invalidates within a few seconds).

**Fix:** swap to action_id `intake_details` (exact-match handler at `app.py:2164`) — same handler+label combo historically used on collapsed review cards. That handler calls `views_open` directly with no `views_push` race. Button label changes from "Review" to "Details" so staff see the same word they already know.

**Trade-off:** the `intake_details` handler opens a read-only modal — no Reclassify button inside. Reclassify is still reachable through `/intake activity` → click the row → Reclassify (same 67h window, same logic). Direct Reclassify-from-channel-post would need either (a) the `intake_details` modal extended to include the Reclassify button when applicable, or (b) a second button next to Details on the channel post. Not bundling either into this hotfix — Bill's directive was the literal label/handler swap.

**Tests:** v0.11.10's `test_review_button_action_id_uses_activity_detail_pattern` renamed to `test_details_button_action_id_uses_intake_details_handler` with the new assertions (`action_id == "intake_details"`, `text == "Details"`). The value-JSON round-trip test stays — both handlers parse it the same way. Full suite: 505/505.

## v0.11.10 — Review button on every auto-event channel post (2026-06-04)

**Bill 2026-06-04:** *"The intake system did bounce a rejected intake, but it did not come with a review button so that we could take a look at it. Every single thing coming through, whether it's rejected, accepted, auto rejected, auto accepted, still needs to have a review button."*

v0.11.8 restored per-event visibility but only as plain text — to actually inspect / override / reclassify, you still had to open the activity modal and find the row. v0.11.10 puts a Review button right on the post.

**Fix:** `_post_event_to_review` in `src/main.py` now emits a Slack `blocks` payload with a `Review` button as the section accessory. The button reuses the existing `activity_detail_<intake_id>` action handler in `src/slack_bot/app.py` — the same handler the activity modal rows already use — so:

- No new action handler is added. The existing handler's `views_push` → `views_open` fallback already covers the channel-post case (no parent modal to push onto).
- The rich detail modal it opens **already embeds a Reclassify button when the intake's status is in `{auto_rejected, rejected, kept, dispatched}` AND we're inside the 67-hour activity window** (see `app.py:3142-3169` for the conditional Reclassify-button block).
- For status `approved` (off-hours queued), the modal opens read-only — there's nothing actionable on a pre-dispatch intake yet; the morning batch will pick it up at 8:30 AM.

**Implementation choice:** kept the channel-post button minimal and uniform — "Review" everywhere, same action_id pattern. The downstream modal does the status-specific work. No per-event-type forking in the post itself.

**Tests:** `tests/test_v011_10.py` covers blocks-payload presence, action_id pattern, intake_id round-trip through `value` JSON, text-in-section-block, text kwarg preserved for notification previews. v0.11.8's `test_posts_to_configured_review_channel` was loosened from `assert_called_once_with(exact kwargs)` to `assert_called_once + assert channel/text` so adding the `blocks` kwarg didn't break it. Full suite: 505/505.

## v0.11.9 — Shift business-day start from 7:45 AM to 8:30 AM Mountain (2026-06-04)

**Bill's ask:** *"lets change when the intake system fires off the start of day / delivers intakes to 830 AM please."*

**Fix:** one constant in `src/db/queries.py` — `BUSINESS_START = time(7, 45)` → `time(8, 30)`. That value is the single source of truth, controlling four behaviours that now all shift together:

- **SOD rollup post** (channel wipe + Start-of-Day rollup posted to `#intake-status`) now fires at 8:30 AM M-F instead of 7:45.
- **`dispatch_morning_batch`** (assigns out anything queued overnight / over weekend) now fires at 8:30 AM M-F.
- **`is_business_hours()`** — the lower bound shifts from 7:45 to 8:30. Intakes arriving between 7:45 and 8:30 AM will now queue for the morning batch instead of auto-dispatching immediately. Off-hours channel-event posts will fire for these (per v0.11.8) so admins still see them land in real time.
- **Nobody-logged-in alert** window also shifts — alerts begin firing at 8:30 AM instead of 7:45 AM.

End of day (5 PM) is unchanged. Mondays still absorb the whole weekend (Fri 5 PM → Mon 8:30 AM SOD window).

**Docs updated:** Staff Guide, Admin Guide, Troubleshooting (`7:45 AM` → `8:30 AM` throughout the User Guide vault). Change Log historical entries reference 7:45 — those are records of what was true at the time and are left alone.

**Tests:** `tests/test_v011_9.py` covers the constant value, the 8:30 boundary in `is_business_hours()` (8:29 off, 8:30 on, 7:45 explicitly off — regression guard against accidental revert), and confirms EOD boundary is unchanged. Full suite: 499/499.

## v0.11.8 — Restore per-event channel posts ("no black box intakes") (2026-06-03)

**Reverting an intentional v0.10.6 removal.** v0.10.6 stripped the per-event `#intake-review` channel posts for three silent paths — auto-rejected (pre-filter or classifier said NOT_INTAKE), off-hours auto-approved (queued for morning batch), and in-hours auto-dispatched (intakes@ form, not a reply) — and designated the activity modal as the canonical event view. In practice that left admins blind to what the system was silently doing: intake 411 (Bill's 2026-06-03 form test) auto-dispatched to Kristy with zero channel feedback, which is what surfaced the gap. Bill: "I do not remember approving either removal — if I did say to remove that it was, in retrospect, a huge mistake. No black box intakes — every numbered thing visible."

**Fix:** new `_post_event_to_review` helper in `src/main.py`, called from each of the three silent paths after the intake is finalized in the DB. Each path posts one collapsed-style one-liner to `#intake-review` (the same channel the review cards land in), matching the post-action collapsed-card visual identity:

- Auto-rejected: `:no_entry_sign: *#406*  [noreply@formassembly.com]  —  "Auto-reply"  —  Auto-rejected: <reason>`
- Off-hours auto-approved: `:hourglass_flowing_sand: *#412*  Jane Smith  —  IEP/504  —  Auto-approved, queued overnight`
- In-hours auto-dispatched: `:robot_face: *#411*  Bill Nuttycombe  —  IEP/504  →  Kristy Colima  —  Auto-dispatched`

Failures of the post are logged but never raised — the intake is already committed before this call; a Slack outage shouldn't poison the pipeline.

**The `auto_reject_slack_ts` column stays NULL on new auto-rejects.** That column was a pre-v0.10.6 affordance for the reclassify-button-on-the-channel-post flow; the activity modal has owned reclassify since v0.10.6 and continues to. The v0.11.8 post is informational visibility only — no button on it, no ts stored, no behavior change to the reclassify path.

**Volume risk to watch:** bounces and noreply-system-senders to `parents@` flow through the auto-reject path and will now each produce a `:no_entry_sign:` line in `#intake-review`. If that turns out to be noisy, the easy follow-up is to split bounce-class rejections to a side channel (`#intake-status` or a dedicated `#intake-firehose`) while keeping classifier-decision auto-rejects in `#intake-review`. Not done preemptively — Bill wanted to see the actual volume first.

**Tests:** `tests/test_v011_8.py` covers the helper (posts to right channel, logs on success, swallows on failure, passes text verbatim) plus structural checks that the three icon literals and the helper call are still present in `main.py`. `tests/test_pipeline.py` flipped from the prior v0.10.6 "no post" assertions to "post is made" assertions for each silent path. Full suite: 491/491.

## v0.11.7 — Strip HTML before LLM extraction (root cause for v0.11.5/v0.11.6 chain) (2026-06-03)

**The root cause underneath v0.11.5 + v0.11.6.** Both prior releases were responding to symptoms. The actual cause: `_build_extraction_prompt` was feeding raw HTML to Gemini Flash when `body_text` was empty (FormAssembly delivers HTML-only). Gemini reliably returned malformed JSON on these bodies → every form intake hit `extraction_json_parse_failed` → fell through to `_fallback_extraction` → which used `email.sender` ("IPUL Intakes") for `contact_name` until v0.11.6 closed the back door.

**Fix:** mirror what `_fallback_extraction` has been doing all along — when `body_text` is empty, run `body_html` through `_strip_html` before passing it to the prompt. Plain-text bodies still win via the existing `or` chain, so the strip only kicks in for HTML-only emails. The helper, the patterns, and the trade-offs were already battle-tested in the fallback path; we're just applying the same step earlier in the pipeline.

**Side benefit:** with the JSON parse now succeeding, the SUCCESS extraction path runs and **all** fields get accurate values — not just `contact_name`. `child_name`, `child_age`, `school_district`, `contact_phone`, `contact_email`, `intake_reason`, `issue_summary` all benefit. The v0.11.5 success-path name override and the v0.11.6 fallback-path name override both stay as defense in depth — three layers of safety on the symptom most likely to matter operationally.

**Tests:** `tests/test_v011_7.py` covers HTML-strip on HTML-only bodies, text-precedence preserved when both are populated, snippet fallback when both are empty, and the actual intake 410 HTML shape yielding a clean prompt. Full suite: 484/484.

## v0.11.6 — Hotfix: extend the form contact_name override into the fallback path (2026-06-03)

**Why this hotfix:** v0.11.5 shipped a deterministic First-Name + Last-Name parser for `website_form` contact_name but wired it into the LLM-success path only. Bill resubmitted the test form after v0.11.5 deployed and intake 410 STILL landed in Salesforce as "IPUL Intakes". Investigation: Gemini Flash returns malformed JSON on the FormAssembly HTML body → `extract_intake_data` returns early via the `extraction_json_parse_failed` branch → that branch uses `_fallback_extraction(email, source_type)` → and the fallback's website_form-eligible code path sets `contact_name = email.sender or "Unknown"`. For FormAssembly emails `email.sender` IS literally "IPUL Intakes" (the FA mailer's display-name half of `From: IPUL Intakes <no-reply@formassembly.com>`). The v0.11.5 override never saw this path.

So the original diagnosis was wrong on the mechanism: "IPUL Intakes" wasn't an LLM hallucination — it was `email.sender` from FormAssembly's From header, surfaced through the fallback path. The v0.11.5 fix would have worked if the LLM had succeeded; it failed because the LLM consistently fails on the HTML body.

**Fix (commit on top of v0.11.5):** apply `_parse_form_contact_name` inside `_fallback_extraction` for the `website_form` branch, before constructing the fallback dict. The v0.11.5 success-path override stays (defense in depth — if Gemini ever stops failing on these bodies, the override still wins on that path too).

**Deeper fix deferred:** strip HTML before sending FormAssembly bodies to Gemini, which would likely stop the JSON-parse failures in the first place and give the LLM a cleaner extraction job overall. Out of scope for this hotfix — today's goal was closing the symptomatic path Bill is observing.

**Tests:** `tests/test_v011_6.py` covers the fallback path with intake 410's actual body shape, the no-form-fields fallback-to-sender behaviour, and confirms the v0.11.6 change is scoped to `website_form` (other source types unchanged). Full suite: 478/478.

## v0.11.5 — Deterministic contact_name for website_form intakes (2026-06-03)

**Bug:** For website_form intakes (FormAssembly), the LLM (Gemini Flash) was hallucinating names from form-context strings. Intake **408** (2026-06-03 form test) extracted `contact_name = "IPUL Intakes"` — that exact phrase appeared **zero times** in the email body. Gemini synthesised it from "Idaho Parents Unlimited" + "Your form has received the following response..." header text. Salesforce's `Intake_Name__c` then displayed "IPUL Intakes" instead of the actual submitter "Bill Nuttycombe". The same email path (v0.11.4 forwarding fix) correctly populated the From header on email intakes; form intakes hit the bug at a different layer (extraction, not forwarding).

**Fix:** New helper `_parse_form_contact_name` in `src/classifier/extract.py` deterministically reads FormAssembly's `First Name:` and `Last Name:` rows from the body. When both are present, the contact_name is set to `"<First> <Last>"`. When only one is present, that single value is used. When neither matches (or the only matching rows are the Child's name fields), the LLM's extracted contact_name stands — defense in depth, not strict override.

The parser strips HTML and `&nbsp;` entities first, uses a negative lookbehind on `"Child's "` to avoid mis-grabbing the child's name section that appears later in the same form, and has a sanity check that discards "values" that themselves look like field labels (a slid-forward regex match on an empty row).

**Scope is deliberately narrow:** only `contact_name`, only on `website_form` source type. Email + voicemail extraction paths untouched. Phone/email overrides considered but deferred — they haven't caused the same symptom yet.

**Tests:** `tests/test_v011_5.py` covers both-present concat, single-present passthrough, neither-present non-override, HTML strip + `&nbsp;` collapse, Child's-name shadowing, case-insensitive labels, empty-field regex-slide guard, and the actual intake 408 body shape. Full suite: 473/473.

## v0.11.4 — Forwarded email sender shows extracted parent name (2026-06-03)

Staff who receive forwarded intakes previously saw the sender as **"IPUL Intakes"** regardless of who the actual parent was, because `forward_email()` set the `From:` header with no display name and mail clients fell back to the mailbox identity. For voicemails-with-no-spoken-name that's acceptable; for email intakes with a clearly extracted contact name it was a visible UX gap.

**Fix:** `forward_email()` now accepts an optional `from_display_name` parameter. When provided, the `From:` header is built via `email.utils.formataddr` as `"<name> (via IPUL Intakes) <mailbox>"`. When omitted, the bare mailbox is used (backward-compat — existing call sites unchanged). `dispatch_intake()` in `src/slack_bot/app.py` now resolves `contact_name or spoken_name` from the extracted data and passes it.

**Outcomes:**
- Email intake from "Jane Smith" → forward shows `Jane Smith (via IPUL Intakes)` as sender.
- Voicemail with a spoken name → shows that name.
- Voicemail with no spoken name → still bare `IPUL Intakes` (unchanged).

**Security:** the display name is untrusted (LLM-extracted from the email body) and could contain RFC 2822 special characters or a smuggled newline. `formataddr` quotes special chars; Python's email policy refuses to serialize a header still containing a raw newline (raises `HeaderParseError`), so the malicious forward fails closed (no send) rather than smuggling a header.

**Tests:** `tests/test_v011_4.py` covers backward-compat (no display name → bare mailbox), happy path (display name appears with via-line), special-char escaping, and the header-injection fail-closed path. Full suite: 460/460.

## Incident + Infrastructure fix: Container DNS pinned (2026-06-03)

**Incident:** The `ipul-intake` container went DNS-blind for ~23 hours (2026-06-02 12:15 → 2026-06-03 11:08), silently missing every Gmail poll and Slack reconnect attempt. Discovered when Bill noticed two unprocessed emails in `parents@` (one from 04:xx, one from 10:01).

**Root cause:** Docker's embedded DNS at `127.0.0.11` captures the host's upstream resolvers at container create time. On `ipul-dockhost` at cutover (2026-06-02 11:38), those host upstreams included Tailscale's stub (`100.100.100.100`, `fd7a:115c:a1e0::53`). The Tailscale daemon was subsequently disabled per the post-cutover plan (CLAUDE.md flagged it DISABLED + DOWN). The container's embedded resolver kept forwarding to dead Tailscale upstreams; host DNS itself remained healthy via dhcpcd-managed `/etc/resolv.conf` (`192.168.2.5/6`), but the container's view was stale.

**Catch-up:** Recreating the container with pinned DNS drained the Gmail backlog on the first poll cycle (intakes 404 Magellan Health + 405 Intermedia Billing Dept created and posted to `#intake-review`, intake 406 auto-rejected as not-an-intake), and Slack Socket Mode reconnected cleanly.

**Durable fix (commit `8a332fa`):** Pinned `dns: [8.8.8.8, 1.1.1.1]` in `docker-compose.yml`. Container no longer depends on whatever the host resolver state happens to be at create time. See `Operations/Deployment.md` for the rationale and the foot-gun to watch for in future network design.

**Why public resolvers instead of office DNS (`192.168.2.5/6`)?** Bill's preference: the office DNS is a soon-to-be-retired Windows Server 2016, and pinning to outside resolvers de-risks both the current Tailscale gotcha and the upcoming WS2016 retirement.

## Infrastructure: Automated daily Drive backups (2026-06-03)

Stood up an automated daily backup pipeline for the production SQLite DB. The container code is unchanged; this is host-side operational infrastructure on `ipul-dockhost`.

**What's live:**
- `~/ipul-intake-backup/backup.py` v1.0.0 — snapshots the live DB from inside the container (`sqlite3 .backup`, WAL-safe), gzips, uploads to Drive via the existing `intake-email-reader` service account.
- systemd user units `ipul-intake-backup.service` (oneshot) + `ipul-intake-backup.timer` (`OnCalendar=*-*-* 17:15:00 America/Denver`, `Persistent=true`).
- Linger enabled on `ipul-admin` so the timer fires without an interactive login.
- Drive layout: `intake_system_backups/actual-backups/` (rolling 7 days of `intake-*.db.gz`) and `intake_system_backups/documentation/` (restore docs + bundled secrets/configs, refreshed only on procedure or secret changes).

**Restore docs (`RESTORE.md`, `CLAUDE.md`) bumped to v2.0.0** — single-file `.db.gz` scheme replaces the prior split-parts scheme; restorer now downloads `documentation/` + the latest snapshot from `actual-backups/`.

Failure-notification path (email/Slack on backup failure) is deliberately not yet wired — operating posture is "low-touch monthly drive-by." See `Operations/Deployment.md` for full pipeline detail.

## v0.11.3 — Diagnostic logging for rotation decisions (2026-05-19)

Investigation-support release prompted by a 2026-05-19 anomaly: on the morning intake-status board, the `:arrow_right:` indicator pointed at Melissa (overflow pool) while a near-simultaneous dispatch picked Sarah. Both `_format_rotation_status` (board render) and `dispatch_intake` (assignment) call the same function `get_next_in_rotation_with_capacity` — they should always agree on `next_up`. The data we could inspect after-the-fact didn't explain the discrepancy: state changes between the two calls weren't observable, and Sarah was correctly the longest-idle eligible staff at dispatch time (per the documented fairness sort). The dispatch was correct; the board's earlier render reported a different selection.

Without instrumentation on the rotation function we couldn't tell whether the disagreement was (a) a race between the two calls observing different state, (b) a subtle bug in `get_next_in_rotation_with_capacity` itself, or (c) something else entirely. v0.11.3 adds structured INFO-level logging on every call so the next occurrence will be self-explanatory.

### What's logged

Every call to `get_next_in_rotation_with_capacity` (which is also reached via the `get_next_in_rotation` wrapper) now emits:

```
rotation_decision: caller=<X> phase=<P> next_up=<name/slack_id> primary_pool_size=N merged_pool_size=M
rotation_eligible[primary]: <name> avail=<...> logged_in=<...> count_today=<...> last_assigned_at=<...> pos=<...> slack=<...>
rotation_eligible[primary]: ...   (one line per Phase-1 candidate, in SQL sort order)
rotation_eligible[merged]: <name> avail=<...> ...   (only if Phase 2 was reached)
```

The eligible-pool lines record the SAME sort-key fields the SQL ORDER BY uses (`assignment_count_today`, `last_assigned_at`, `rotation_position`), in the same order the sort returns them. The top line is the staff member that gets picked.

Two call sites now pass a `caller` arg:
- `src/slack_bot/commands.py:_format_rotation_status` passes `caller="board_render"` 
- `src/slack_bot/app.py:dispatch_intake` passes `caller=f"dispatch:{review_action}"` (e.g., `dispatch:approve`, `dispatch:morning_batch`, `dispatch:edit`)

Default `caller="unknown"` ensures any future-added call site shows up as `caller=unknown` in logs rather than going unnoticed.

### How to read the logs

Grep recipes for the next time the anomaly fires:

```bash
# All rotation decisions in the last hour
docker logs --since 1h ipul-intake 2>&1 | grep rotation_decision

# Compare board-render decisions vs dispatch decisions
docker logs ipul-intake 2>&1 | grep "caller=board_render"
docker logs ipul-intake 2>&1 | grep "caller=dispatch:"

# Full state at a specific decision (decision line + its eligible pool)
docker logs ipul-intake 2>&1 | grep -A20 "rotation_decision: caller=dispatch:approve"
```

If two adjacent decisions disagree on `next_up`, compare their `rotation_eligible[*]` lines — same eligible pool with same sort keys → genuine bug; different pools or different sort-key values → state change between the calls, not a bug.

### Internal refactor

Previously each phase ran `SELECT ... LIMIT 1`. To capture the full eligible pool for logging without doubling the query count, the LIMITs were removed and the first element of the returned list is selected in Python. Behavior is identical (same SQL ORDER BY, first row picked); only the diagnostic surface changed.

### Files touched

- `src/db/queries.py` — added `logger`, `_log_rotation_decision()` helper, `caller` arg on `get_next_in_rotation` + `get_next_in_rotation_with_capacity`, removed `LIMIT 1` from both phases (replaced with Python `[0]` indexing), call to `_log_rotation_decision` at every return.
- `src/slack_bot/commands.py` — board render passes `caller="board_render"`.
- `src/slack_bot/app.py` — dispatch passes `caller=f"dispatch:{review_action}"`.
- `src/__init__.py` — `__version__ = "0.11.3"`.
- `tests/test_v011_3.py` — NEW. 7 tests: version bump, caller appears in log, eligible pool appears in log with all sort-key fields, phase=merged scenario, phase=none scenario, default caller="unknown", backwards-compatible selection.
- `tests/test_v011_0.py`, `tests/test_v011_2.py` — version-bump assertion updated from 0.11.2 → 0.11.3 (same pattern as prior same-session bumps).
- `IPUL-Intake-Docs/Technical/Rotation Logic.md` — v0.11.3 diagnostic logging documented; the 2026-05-19 anomaly is now OPEN-pending-recurrence (next time it fires, the logs will reveal the cause).
- `IPUL-Intake-Docs/Development/Change Log.md` — this entry.

Tests: 454 passing.

### Doc reconciliation

Per CLAUDE-rules-ipul:
- No user-facing change → no Staff Guide / Admin Guide edit, no PDF regen, no Google Drive copy.
- Change Log entry (this one) is the mandated update.
- Internal diagnostic added; staff workflow unchanged.

### Commits

(Pending deploy)

## v0.11.2 — Fix Today/Week dispatched counter wrong-column query (2026-05-13)

Bug fix surfaced by Bill the morning after v0.11.0/v0.11.1 ship. The 7:45 AM SOD report dispatched intake #307 (admin-assigned by Bill at 8:35 PM the prior evening, queued overnight for morning batch). The SOD content correctly showed *"1 intake(s) queued for morning batch — about to be dispatched"* — but the status board's bottom-line summary printed **"Today: 0 dispatched · 1 auto-filtered"** when it should have read **"1 dispatched · 1 auto-filtered"**. Bill: *"notice that the Today: line shows '0 dispatched' when it dispatched 1."*

### Root cause

`get_intake_stats` in `src/db/queries.py:1141` keyed the `today_assigned` count on `date(created_at, 'localtime')`. For #307, `created_at` was yesterday (when the email arrived in the inbox), while `assigned_at` was today (set to `datetime('now')` by `dispatch_intake` → `update_intake_status` during the morning batch's actual dispatch). The today-window filter missed the row entirely.

The asymmetric symptom in Bill's screenshot — auto-filter correctly counted, dispatch not — was diagnostic: auto-filters happen at email-arrival time so `created_at` IS today, while a queued-overnight dispatch has yesterday's `created_at`. The auto-filter is unaffected by the bug; the dispatch isn't.

Identical bug pattern was previously fixed in `get_activity_summary` during v0.10.6 — see that function's docstring:

> *Filter (v0.10.6): COALESCE(assigned_at, created_at) instead of updated_at (PII-purge resilience) + 'localtime' for Boise-today rollover.*

v0.11.2 applies the parallel fix in `get_intake_stats`. The activity modals (Today's Activity / This Week / Previous Intakes) were already correct because they went through `get_recent_activity` and `get_activity_summary`; only the in-line "Today: N · ..." summary on the status board was wrong.

### Fix

`src/db/queries.py:1141` (today_assigned):

```python
# Before:
"SELECT COUNT(*) FROM intakes WHERE date(created_at, 'localtime') = ? AND status IN ('approved', 'dispatched')"

# After:
"SELECT COUNT(*) FROM intakes WHERE date(COALESCE(assigned_at, created_at), 'localtime') = ? AND status IN ('approved', 'dispatched')"
```

`src/db/queries.py:1158` (week_assigned): same `COALESCE(assigned_at, created_at)` substitution. Lower-impact than today_assigned because the 7-day window absorbs same-week timing drift, but applied for consistency and to catch the edge case of "created >7d ago but dispatched within last 7 days."

Auto-filter and rejected counters (`today_auto_filtered`, `today_rejected`, `week_auto_filtered`, `week_rejected`) are unaffected: `auto_rejected` and `rejected` statuses never set `assigned_to_staff_id`, so `assigned_at` stays NULL for those rows, and `COALESCE` would fall through to `created_at` anyway. No behavior change for those counters; left keyed on `created_at` for now (clean follow-up: bring those to COALESCE for stylistic consistency).

### Verification

Deploy-time verification ran `get_intake_stats()` against the live `/app/data/intake.db` immediately after container restart:

```
{
  "today_assigned": 1,        # Was 0 before the fix
  "today_rejected": 0,
  "today_auto_filtered": 1,   # Unchanged — correctly counted both before and after
  "week_assigned": 24,        # Matches Bill's 07:45 screenshot
  "week_rejected": 6,
  "week_auto_filtered": 12
}
```

The visible status board in `#intake-status` retains its 07:45 AM render (with the buggy "0 dispatched") until the next refresh — natural next refresh is 5 PM Mountain EOD trigger (in-place `chat_update` of the pinned message per v0.10.8 design), at which point the board will show "Today: 1 dispatched · 1 auto-filtered". Any earlier dispatch or `STATUS_CHANGING_COMMAND` will also force a refresh.

### Files touched

- `src/db/queries.py` — two SQL substitutions on the `today_assigned` and `week_assigned` queries inside `get_intake_stats`. Added v0.11.2 comment markers explaining why.
- `src/__init__.py` — `__version__ = "0.11.2"`.
- `tests/test_v011_2.py` — new file, 7 tests: `TestVersionBumped` (1), `TestTodayAssignedUsesAssignedAtCoalesce` (4: morning-batch dispatch counts today, same-day approve counts, full-yesterday doesn't count, auto-filter still correct without bleeding into dispatched), `TestWeekAssignedUsesAssignedAtCoalesce` (2: dispatch-within-week counts even when created >7d ago, old-full-dispatch doesn't count).
- `tests/test_v011_0.py` — version-bump assertion updated from `"0.11.1"` to `"0.11.2"` (same pattern as yesterday's v0.11.1 same-session bump).
- `IPUL-Intake-Docs/Development/Change Log.md` — this entry.

Tests: 447 passing.

### Doc reconciliation

This is an internal counter fix — no Staff Guide or Admin Guide change needed (the "Today: N dispatched" line description hasn't changed; only its value is now correct). Therefore no PDF regen and no Google Drive copy. Per CLAUDE-rules-ipul.md DOCS UPDATE rule: Change Log entry is the only mandated doc update.

### Commits

- `1277e7f` — `v0.11.2 — Fix Today/Week dispatched counter wrong-column query`

## v0.11.1 — Dated header on the Intake Status board (2026-05-12)

Small follow-up patch on the same day as v0.11.0 deploy. Bill's request: *"lets add the days date to the top of the intake status section - intake status for (Tuesday, 5/12/26)"*.

The status board's leading `:bar_chart: *Intake Status*` line is now `:bar_chart: *Intake Status for (Weekday, M/D/YY)*` — Boise-local date rendered via cross-platform-safe `today.month/today.day/today.strftime('%y')` (avoids the `%-d`/`%#d` zero-padding pitfall that bit us in v0.10.5). Each day's status board now self-identifies at a glance.

### Files touched

- `src/slack_bot/commands.py` — `_format_rotation_status` line 298 area: static `*Intake Status*` replaced with dated format using `BOISE_TZ` (already imported).
- `src/__init__.py` — `__version__ = "0.11.1"`.
- `tests/test_v011_0.py` — 2 new tests (`TestStatusBoardDatedHeader::test_format_rotation_status_includes_dated_header` and `test_format_rotation_status_starts_with_dated_header`) + version-bump test updated to 0.11.1.
- `IPUL-Intake-Docs/User Guide/Admin Guide.md` — brief mention added to the "How `#intake-status` Works" section.
- `IPUL-Intake-Docs/Development/Change Log.md` — this entry.

Tests: 440 passing (438 pre-v0.11.1 + 2 new).

## v0.11.0 — Daily channel wipe + fresh-post-each-morning pattern for `#intake-status` (2026-05-12)

Behavior pivot for `#intake-status`. Bill's framing (verbatim): *"the idea of the intake status channel is to show the live status of intakes... I need it to show me today's information - the overnight dispatches and the intake status - updated during the day. I don't need previous day stuff in here, we have the buttons to review it. Can we completely clear the channel in the morning, then paste in a new copy of the overnight update / Start of day report, then put a new copy of the Intake Status below that - then when the next morning runs wipe the channel and reload the next day's information?"*

### Root cause that motivated the redesign

Diagnosed this morning that v0.10.6's "single pinned status board, `chat_update`d through the day" design was working correctly at the API level (today's morning sequence fired `sod_rollup_posted` → 2 dispatches → `status_refresh_edited`, and the May 11 10:35 AM pinned message was successfully edited with today's post-batch state showing Kristy at [2/8]). **But the message had `pinned_to=[]`** — it was never actually pinned. Bot scopes confirmed missing `pins:write` and `pins:read`; v0.10.6's `pins_add` fallback call failed silently (caught in try/except). With no pin, the chat_update'd message was buried 21 hours deep in the channel feed where Bill never saw it. The visible symptom looked like "the status didn't refresh" when really "the status DID refresh, on a message you can't easily find."

Could have been fixed by adding `pins:write`+`pins:read` scopes (Option A in the design discussion). Bill chose Option B (wipe pattern) instead: *"I'm not thinking we need the historical context - that is getting mostly tracked in salesforce, and I think from the point of view of being glancable and easily understandable, B is the way to go."*

### New behavior

At 7:45 AM Mountain M-F, the morning sequence now does:

1. **Wipe `#intake-status`** — delete all bot-owned messages. New `wipe_intake_status_channel` helper in `src/slack_bot/app.py`:
   - `auth_test()` once to get bot's user_id
   - Paginate `conversations_history(limit=200)` up to 20 pages (4000-message ceiling, defensive cap)
   - For each message where `m["user"] == bot_user_id`: `chat_delete` it
   - User messages (`m["user"] != bot_user_id`) get skipped — bot lacks scope to delete other users' messages anyway, and by principle of least privilege we don't want it
   - Partial delete failures (rate-limit, race condition) log and continue; one bad delete doesn't abort the wipe
   - At end: clear cached `_status_message_ts` global AND `system_state.status_message_ts` so the next `post_status_to_channel` call takes the fresh-post fallback path naturally
2. **Post fresh SOD rollup** — overnight content (unchanged from v0.10.6).
3. **Run `dispatch_morning_batch`** — dispatches all overnight queue (unchanged). The consolidated `post_status_to_channel()` call at the end takes the fresh-post path (since wipe cleared the ts), creating today's brand-new Intake Status message AT THE BOTTOM of the just-cleaned channel.

Channel ends each morning with exactly two messages: SOD on top, Intake Status below. Throughout the day, every status-changing event (`STATUS_CHANGING_COMMANDS` allowlist, dispatch_intake calls outside the morning batch, 5 PM in-place refresh) `chat_update`s the same Intake Status message in place. No pinning needed — there's nothing else in the channel to scroll past.

### What's NOT changed

- `post_status_to_channel`'s fresh-post fallback path (line 196+ of `app.py`) is unchanged — it already does `pins_add` on a new post, which still fails silently for now (bot lacks `pins:write`). Pin is a no-op cosmetic. Not removing it because if scopes are ever added, pinning would just start working.
- Through-the-day in-place `chat_update` is unchanged.
- 5 PM trigger continues with its in-place `chat_update` on today's morning-created message (no second wipe at 5 PM).
- Weekend mornings (Sat/Sun) don't wipe — matches existing M-F SOD/EOD cadence. Friday's last state stays visible over the weekend.
- Per-event channel posts (auto-filter / auto-approved / auto-dispatched) stay retired per v0.10.6.

### Bot scope dependency

The wipe relies on `chat:write` (which the bot has — confirmed by `chat_delete` working on bot-owned messages). No new scopes required. Verified by checking the bot's current scope list during this morning's diagnosis: `users:read.email, chat:write, commands, im:write, users:read, channels:history, groups:history`. `chat:write` covers `chat.delete` on the bot's own messages; `channels:history` covers `conversations.history`.

### Files touched

- `src/slack_bot/app.py` — new `wipe_intake_status_channel(client, conn, config) -> int` function (paginated history → chat_delete on bot-owned messages → clear status_message_ts at end). Inserted just before `post_status_to_channel`.
- `src/main.py` — import `wipe_intake_status_channel`; morning SOD branch calls it before `post_sod_rollup`.
- `src/__init__.py` — `__version__ = "0.11.0"`.
- `tests/test_v011_0.py` — new file: 7 tests covering bot-owned filter, status_message_ts clearing, auth_test failure handling, pagination, partial-delete resilience, ts-missing-defense, version bump.
- `IPUL-Intake-Docs/Development/Change Log.md` — this entry.
- `IPUL-Intake-Docs/User Guide/Admin Guide.md` — "pinned `#intake-status` board" wording updated to "daily `#intake-status` board" (×2); new section explaining the daily-wipe behavior.

### Design decisions logged for retrospective

Approval-track file at `C:\Users\vitri\Projects\v0.11.0-approval-track.md` captures D1-D9 (deletion scope, wipe timing, status_message_ts clearing, M-F-only gating, 5 PM unchanged, ALL-bot-messages regardless of pin status, no manual /intake wipe command, no synchronization with concurrent /intake commands, manual smoke test today vs natural trigger tomorrow).

## v0.10.8 — Housekeeping flag persistence + EOD retirement + date-grouped modal + Previous Intakes button (2026-05-11)

Same-day follow-up to v0.10.6/v0.10.7. Four changes — first two address visible v0.10.6 fallout, latter two are UX expansions per Bill's spec.

### 1. Daily housekeeping flags persisted to `system_state`

Today's two back-to-back deploys (v0.10.6 at 10:35 AM Mountain, v0.10.7 hotfix at 10:41 AM Mountain) each refired the morning SOD post because the `_HousekeepingState` class attributes that gated the "have we run SOD today?" check lived in-process Python memory — every container restart reset them to False, and the housekeeping loop re-fired SOD on the next poll cycle. Fixed by moving `sod_done_date` / `morning_batch_done_date` / `eod_done_date` markers to `system_state` keyed by Mountain-day. Same-day restarts no longer re-fire any of them. Only `last_nobody_alert_time` stays in-memory (it's a 30-min throttle, not a daily gate).

### 2. EOD wrapup post retired entirely

The EOD wrapup channel post (`build_eod_wrapup` / `post_eod_wrapup`) was retired in favor of Bill's "kill the EOD completely, but have a final update of the intake status at 5 PM that locks in today's activity" framing. The 5 PM Mountain M-F trigger in `_run_housekeeping` now does exactly two jobs:

1. **In-place `chat_update` refresh of the pinned status board** — captures the day's final activity counts + rotation snapshot. Since nothing changes after-hours M-F, the post-5 PM pinned-board state effectively "locks in" the day's numbers until tomorrow morning.
2. **Unlabeled-email Gmail scan** — if any emails leaked through processing without an `intake/*` label, DM the admins + owner. New helper `_dm_unlabeled_to_admins` in main.py.

Dropped: pending-rollover summary (pending intakes are visible in `#intake-review` as review cards anyway), staff-on-shift snapshot (visible on pinned status board), and the categorized activity grid (Today's Activity modal is the canonical event view per v0.10.6).

Files deleted in `reports.py`: `build_eod_wrapup`, `post_eod_wrapup`, `_dm_admins_on_errors`, `_today_start_dt`, `_build_staff_section`, `_AVAIL_DISPLAY`.

### 3. This Week modal — date-grouped pivot

Per Bill's spec, the This Week modal's `grouped=True` rendering pivoted from category-as-rows (Auto-Assigned section, Auto-Filtered section, etc.) to date-as-rows. Each day gets a `MONDAY, MAY 11, 2026`-style header with that day's intakes chronologically below, oldest first within the day (matching Today's Activity within-day ordering). Days appear newest-first across the modal ("human-natural" scroll direction). Empty days surface with `_(no activity)_` placeholder headers — the 7-day calendar stays visible even if a weekend had no activity.

New helpers in `activity_blocks.py`:
- `_intake_boise_date(intake)` — extracts the Boise calendar date from an intake's activity timestamp.
- `_format_date_header(d)` — produces the `MONDAY, MAY 11, 2026` upper-case style.
- `compute_summary_from_intakes(intakes)` — derives the footer category-counts from an already-loaded list (used by Previous Intakes which already has all rows in memory).
- New `fill_empty_dates` parameter on `build_activity_modal_blocks` — caller-controlled empty-day fill list.

### 4. Previous Intakes button + handler

Third button added to the pinned status board: **📚 Previous Intakes** (alongside Today's Activity / This Week). Opens a modal using the same date-grouped layout as This Week but stretching back to the oldest non-pending intake in the DB. Doesn't fill empty days (the depth would make placeholders dominate).

- New `queries.get_all_activity(conn, limit=500)` — newest-first, capped at 500 rows.
- New `handle_activity_previous` action handler in `app.py`.
- Render-side cap of ~95 blocks per Slack modal limit; existing truncation footer kicks in for deep history (Option A from the design discussion — pagination deferred to "future-todo list" per Bill).

PII note in the rendered modal: rows older than the 30-day PII retention show as sparse shells (intake_id + status + timestamps + reviewer/assignee but no contact name or issue summary). The activity-line builder gracefully degrades for purged rows.

### Real-time error DM deferred

Bill's Option C v0.10.6 plan included "real-time error DM when intake hits status='error'." During v0.10.8 implementation, grep confirmed no code path currently writes `status='error'` to the intakes table — the error status is referenced in filtering/display only. Per CLAUDE.md "Don't design for hypothetical future requirements," the DM-helper infrastructure is deferred until an actual error-write path lands. Tracked in v0.10.6 approval-track Decision #11.

### Files touched
- `src/__init__.py` — `__version__ = "0.10.8"`
- `src/main.py` — `_HousekeepingState` slimmed to just `last_nobody_alert_time`; daily flags moved to `system_state`; EOD branch replaced with 5 PM trigger (`post_status_to_channel` + unlabeled-scan + admin DM); new `_dm_unlabeled_to_admins` helper; imports updated
- `src/slack_bot/reports.py` — removed `build_eod_wrapup`, `post_eod_wrapup`, `_dm_admins_on_errors`, `_today_start_dt`, `_build_staff_section`, `_AVAIL_DISPLAY`; docstring updated; unused imports cleaned (`json`, `_build_status_blocks`, `_format_rotation_status`)
- `src/slack_bot/activity_blocks.py` — `grouped=True` branch rewritten for date-pivot; new helpers `_intake_boise_date` / `_format_date_header` / `compute_summary_from_intakes`; `fill_empty_dates` parameter added to `build_activity_modal_blocks`
- `src/slack_bot/app.py` — third "Previous Intakes" button in `_build_status_blocks`; `handle_activity_week` updated to pass 7-day `fill_empty_dates`; new `handle_activity_previous` handler
- `src/db/queries.py` — new `get_all_activity(conn, limit=500)` function
- `IPUL-Intake-Docs/Development/Change Log.md` — this entry
- `tests/test_reports.py` — `TestEODWrapup` class removed (functions deleted); `test_today_start_dt_is_0745` removed; `test_old_intake_with_bumped_updated_at_excluded_from_eod` removed (SOD-twin still covers PII-purge resilience); import list trimmed

Tests: 431 passing. No new v0.10.8-specific tests added — the changes are either refactor (persist flags), removal (EOD), or shallow new functions (Previous Intakes, date pivot) where the existing test fixtures + visual smoke-test post-deploy cover the surface.

## v0.10.7 — Hotfix: activity-modal detail view crashed on non-auto_rejected intakes (2026-05-11)

Same-day hotfix on v0.10.6. Bill clicked ℹ️ on a `dispatched` intake in the Today's Activity modal and Slack showed an error triangle. Container logs showed `AttributeError: 'sqlite3.Row' object has no attribute 'get'` at `app.py:2967`.

Root cause: pre-existing dead code in `handle_activity_detail` used `intake.get("source_type", "email")`, `intake.get("reviewed_by")`, and `intake.get("assigned_to_staff_id")` on a `sqlite3.Row` (returned by `queries.get_intake`). Row supports `[]` indexing and `.keys()` but NOT dict-style `.get()`. The bug had been latent — pre-v0.10.6 the activity modal was a secondary surface and nobody clicked ℹ️ on a non-auto_rejected intake (auto_rejected uses a different branch that doesn't hit these lines). v0.10.6's channel-UX restructure made the modal the canonical event view, so the latent bug got exercised on first real interaction.

Fix: replace the three `.get()` calls with `[]` indexing. `source_type` is NOT NULL in schema so just `intake["source_type"] or "email"`. The other two columns can be NULL — direct indexing returns None which falsy-checks correctly in the existing `if intake[...]:` guards.

**Files touched:**
- `src/slack_bot/app.py` — 3 lines in `handle_activity_detail` (line numbers shifted, but same function)
- `src/__init__.py` — `__version__ = "0.10.7"`

**Tests:** 440 passing (no test added — this is a "click a button and see what crashes" UI bug that's hard to unit-test cleanly without mocking the full Slack views_push pipeline. The class of bug would be caught by a future integration test of the activity modal end-to-end if added). The other two `intake.get()` style lines in the codebase (`activity_blocks.py:43, 53`) are safe — those functions receive dicts because `get_recent_activity` does `[dict(r) for r in rows]` before returning.

## v0.10.6 — Timezone correctness + morning sequence restructure + channel UX consolidation + universal reclassify (2026-05-11)

Comprehensive update bundling four interrelated improvements. Origin: Bill caught a SOD-window bug on 2026-05-11 morning (intakes from 11:54 AM Mountain Friday appearing in a Monday SOD window supposed to start 5 PM Mountain Friday). Investigation surfaced a class of TZ-mishandling bugs plus the v0.10.4 PII-purge fix being incomplete on two activity-modal query paths; bundled with morning-sequence restructure + reclassify UX expansion requested in the same session.

### 1. Timezone correctness pass

Mountain → strftime → SQL filter bug fixed across the codebase. The pattern: build a tz-aware Mountain datetime, strftime it (stripping tzinfo), compare against UTC-naive DB values — the resulting strings represent different absolute moments. Surfaces fixed:

- **`reports.py` SOD/EOD `since_iso`** — the bug Bill caught. Now `since_dt.astimezone(timezone.utc).strftime(...)` so the filter actually compares UTC against UTC.
- **`commands._parse_until_date`** — was hardcoding `'T09:00:00'` with no TZ info, interpreted downstream as 9 AM UTC = 3 AM Mountain. Staff who set `/intake out until tomorrow` auto-returned at 3 AM Mountain instead of 9 AM Mountain. Now computes 9 AM Boise and converts to UTC space-format.
- **`commands._format_assignment_history` `since=`** — was using `isoformat()` (T-separator + +00:00 suffix); the DB stores space-separator no-tz. String-prefix mismatch excluded same-moment boundary rows from `/intake history Nd`. Now space-format.
- **`queries.get_intake_stats` today counters** — UTC-today rolled the status board's "Today: N" over at 6 PM Mountain. Now Boise-today via `date(.., 'localtime')`.
- **`queries.get_recent_activity` + `get_activity_summary`** — same Boise-today fix; ALSO switched filter from `updated_at` to `COALESCE(assigned_at, created_at)`. This closes the v0.10.4 PII-purge fix gap (which only covered the two SOD/EOD-specific functions and missed these two consumers, leaving the Today's Activity modal vulnerable to the daily purge bumping `updated_at` and pulling month-old purged rows into "today").
- **`activity_blocks._fmt_when` fallback** — display fallback `assigned_at → updated_at` changed to `assigned_at → created_at` for consistency (created_at is never mutated; updated_at is bumped by PII purge).
- **`salesforce/submit.py`** — SF Task due_date now `datetime.now(BOISE_TZ).date() + timedelta(days=1)` (was system-local `date.today()`; evening Mountain → UTC-tomorrow = due date one day too late).
- **`app.py` reclassify timestamp display + activity_today / activity_week modal titles** — explicit `BOISE_TZ` instead of bare `astimezone()`; cross-platform date format (replaces Linux-only `%-d` that broke Windows test runs).
- **`docker-compose.yml`** — `TZ: America/Boise` env so SQLite's `'localtime'` modifier and any remaining implicit-local time calls resolve to Boise.

### 2. Morning sequence restructure

Bill's directive: the morning sequence should be three discrete actions, each with one job. Prior to v0.10.6 the SOD post embedded a status-board view that fired BEFORE the morning batch — readers saw "Today: 0 dispatched" right before intakes got assigned, and there was no post-batch refresh.

Now:
1. **SOD rollup** at 7:45 AM M-F — overnight content only ("what queued overnight"). No embedded status board.
2. **Morning batch dispatch** — `dispatch_intake` now accepts `skip_status_refresh=True` so the pinned status board isn't rebuilt N times during the loop. `dispatch_morning_batch` passes True per loop iteration.
3. **Consolidated status-board refresh** — single `post_status_to_channel()` call after the batch completes. The pinned board flips from pre-batch to post-batch state in ONE in-place `chat_update`, correctly showing the just-assigned intakes.

EOD wrapup also lost its embedded status board for symmetry — EOD is now content-only ("here's what happened today").

### 3. Channel UX consolidation

Per-event `#intake-status` channel posts removed for: auto-filtered emails, auto-approved (off-hours), auto-dispatched (in-hours). These were creating channel noise that competed with the pinned status board. The activity modal — opened via Today's Activity / This Week buttons on the pinned board — is now the canonical event view; the EOD wrapup is the daily archive.

KEPT: error-event admin DMs at EOD (status='error' intakes still ping admins+owner; not adding new real-time error-post infrastructure in v0.10.6).

Status-board persistence improved: `_status_message_ts` is now persisted to `system_state` for container-restart survival; `pins_add` is called on the fallback fresh-post path so the at-a-glance summary stays in the channel header.

### 4. Universal reclassify

The Reclassify capability is now available for ALL terminal-state intakes (auto_rejected, rejected, kept, dispatched), not just auto_rejected. Bill's framing: "oh snap, whoops" — the system lets you send a mis-clicked or mis-routed decision back to review.

**Button placement:** intake detail modal (opened via ℹ️ on any activity-modal row). Shown only for reclassifiable statuses AND within the 67-hour window.

**67-hour window** (was 72h for auto-filter only): covers Friday 5 PM Mountain → Monday 12 PM Mountain for weekend auto-assign corrections. Reverse-engineered from the use case rather than picked arbitrarily — future-future could extend to 89h if Monday holidays become common.

**Schema v12** adds two columns to `intakes`:
- `review_history` (JSON list) — preserves the full action chain across reclassify cycles. Backward-compat: `review_action` stays as the latest single value for existing readers (commands.py history display, app.py action_label lookup, activity_blocks.py status-vs-action checks).
- `assignment_dm_ts` — captured on dispatch; used by the dispatched-source side-effect helper to strikethrough the original assignment DM. NULL for pre-v0.10.6 legacy dispatched rows; helper gracefully skips the strikethrough when NULL.

**Dispatched-source reclassify** triggers three additional side effects (spec D1+D2+D3):
- D1: Strikethrough original assignment DM (chat_update on the captured ts) + fresh "disregard, reclassified" DM to the assignee (chat_update doesn't notify; the fresh DM does — both needed).
- D2: DM to all admins + owner: "Intake #N reclassified — needs Salesforce cleanup." The Task and Intake_Log__c records the original dispatch created are stale; humans clean them up in SF (no programmatic touch).
- D3: The fresh DM explicitly notes the email forwarded to the assignee earlier is no longer the active assignment.

Chained reclassifies allowed without cap — schema v12's review_history list keeps the full audit trail.

### Files touched
- `src/db/models.py` — `SCHEMA_VERSION = 12` (was `10` — pre-existing drift fixed); new `_migrate_v11_to_v12` adding `review_history` + `assignment_dm_ts` columns
- `src/db/queries.py` — `update_intake_status` + `reclassify_from_auto_reject` append to review_history; `update_intake_dispatch_flags` accepts `assignment_dm_ts`; `process_scheduled_returns` space-format; `get_intake_stats` Boise-today; `get_recent_activity` + `get_activity_summary` Boise-today + COALESCE filter
- `src/slack_bot/reports.py` — SOD/EOD `since_iso` UTC convert; status board strip from both rollups
- `src/slack_bot/commands.py` — `_parse_until_date` Boise 9 AM UTC space-format; history since= space-format
- `src/slack_bot/app.py` — `_RECLASSIFIABLE_STATUSES` + `RECLASSIFY_WINDOW_HOURS = 67` + module-level `BOISE_TZ`; new `_dispatched_reclassify_side_effects` helper; reclassify handler generalized (universal sources + 67h check + side-effects branch); new `handle_reclassify_from_modal` for activity-modal Reclassify button (action_id regex `reclassify_intake_\d+`); `dispatch_intake` `skip_status_refresh` param + assignment DM ts capture; `dispatch_morning_batch` consolidated post-batch refresh; `post_status_to_channel` persists ts to system_state + pins_add on fallback; explicit BOISE_TZ on display timestamps; activity-modal Reclassify button added in `handle_activity_detail`
- `src/slack_bot/activity_blocks.py` — display fallback timestamp `assigned_at → created_at`
- `src/salesforce/submit.py` — Boise tomorrow for SF Task due_date
- `src/main.py` — three per-event channel-post blocks removed (auto-filter, auto-approved, auto-dispatched)
- `src/__init__.py` — `__version__ = "0.10.6"`
- `docker-compose.yml` — `TZ: America/Boise` env
- `IPUL-Intake-Docs/User Guide/Admin Guide.md` — Reclassify section rewritten for the universal flow + 67h window + dispatched-source side effects
- `tests/test_reports.py` — `test_sod_appends_status_board` → `test_sod_excludes_status_board` (inverted assertion); same for EOD; new `TestSODWindowTimezoneBoundary` regression
- `tests/test_v010_6.py` — new file: schema v12 + review_history chain tests, `_parse_until_date` Boise 9 AM UTC space-format tests, dispatched-reclassify side-effects tests, reclassify window constant + statuses-set tests, `dispatch_intake` signature test

Test count: TBD post-deploy run.

## v0.10.5 — SOD/EOD reorder + activity-line datestamps in Mountain TZ (2026-05-07)

Two adjustments to the morning/evening rollup format per Bill's feedback:

**1. Order reversed:** SOD and EOD posts now lead with the **rollup section first** (header + window + activity grid), then a divider, then the status board at the bottom. Previously the status board prepended (v0.10.1 design), but reading "what's NEW today" first and dropping into "current rotation state" second is the more natural read order. The status board is still the same content — just appended rather than prepended.

**2. Activity lines now show date + time, in Mountain time:**
- Each line in the activity grid prefixes with `Mon D H:MM AM/PM` (e.g., `May 6 5:19 PM`) instead of just `H:MM AM/PM`. Critical for SOD which spans 23+ hours since previous EOD — without dates, the same `12:02 AM` in two consecutive lines is ambiguous between the two days.
- Times are now rendered in **Mountain time** (`America/Boise`) instead of UTC. The DB stores `datetime('now')` which is naive UTC; the previous `_fmt_when` printed those raw values, so a `22:13:22` UTC dispatch displayed as `10:13 PM` (correct hour by accident, wrong absolute moment). Now: `parsed.replace(tzinfo=timezone.utc).astimezone(BOISE_TZ)` → correctly shows `4:13 PM` Mountain.
- Also updated the timestamp source: line uses `assigned_at` for dispatched intakes (when the actual assignment happened), falls back to `updated_at` otherwise. Matches the v0.10.4 `COALESCE(assigned_at, created_at)` window-query semantics.

**Files touched:**
- `src/slack_bot/activity_blocks.py` — new `_fmt_when` helper, `BOISE_TZ` import, `assigned_at` preferred over `updated_at` for line timestamp source.
- `src/slack_bot/reports.py` — `build_sod_rollup` and `build_eod_wrapup` reordered so blocks list is built rollup-first then status-board appended.
- `tests/test_reports.py` — `test_sod_prepends_status_board` / `test_eod_prepends_status_board` renamed to `*_appends_*` and now assert that the SOD/EOD header block index < status-board section index (the actual ordering invariant).

429 tests passing (1 unrelated pre-existing Salesforce mock failure).

## v0.10.4 — Fix SOD/EOD pulling PII-purged old intakes into "today" (2026-05-07)

**Bug:** Every morning the SOD activity grid was pulling in month-old intakes that had nothing to do with today, displaying them at "6:00 AM" with empty subjects and weird ID numbers. The 2026-05-07 morning post showed 9 entries assigned to Kristy Colima at 6:00 AM (intake IDs #95-#103), but `/intake status` simultaneously reported `Today: 0 dispatched` and Kristy's daily count at `[0/8]`. Both surfaces were correct from their own perspectives — the bug was the activity grid pulling stale records.

**Root cause:** `get_activity_in_window` and `get_activity_summary_in_window` in `src/db/queries.py` filtered on `i.updated_at >= start_iso`. Every day at midnight Mountain (06:00:03 UTC), the daily PII purge (`purge_old_intake_pii` in `main.py`) scrubs `extracted_data` from old intakes past the retention window — and as a side effect bumps their `updated_at` to the purge timestamp. The SOD's "since previous EOD" window (e.g. yesterday 5 PM Mountain → now) then catches every record the PII purge just touched, presenting them as if they were activity from today. The empty subjects in those entries were exactly because the PII just got nulled out.

**Fix:** Changed both window queries to filter on `COALESCE(i.assigned_at, i.created_at) >= ?` instead of `i.updated_at`. These columns reflect when the activity actually happened (assignment time for dispatched intakes, arrival time for rejected/error intakes) and are NOT mutated by the daily PII purge. `updated_at` keeps its semantics as "when was this row last touched," which is the correct field for things like cache invalidation but the wrong field for activity windowing.

**Why activity-grid-design rethink is still on the table:** Bill flagged that even with this fix, the SOD's "lead with status board, then activity grid" structure isn't the optimal way to communicate "what happened overnight." Followup discussion deferred to next session.

**New regression tests** in `tests/test_reports.py::TestActivityWindowFiltersOnAssignedNotUpdated`:
- `test_old_intake_with_bumped_updated_at_excluded_from_sod` — explicitly inserts a 30-day-old intake with `updated_at = now`, asserts it does NOT appear in SOD output
- `test_old_intake_with_bumped_updated_at_excluded_from_eod` — same regression check for EOD
- `test_recent_intake_appears_in_window` — sanity check that real fresh intakes still appear

429 tests passing (1 unrelated pre-existing Salesforce mock failure).

## v0.10.3 — Review card button relabeling + reorder (2026-04-25)

Bill's preferred priority-visible row in the review card, with Slack overflow handling the rest.

**Label changes:**
- "👤 View Contact Details" → "👤 View Details" (shorter, same emoji)
- "Not an Intake" → "Not Intake"
- "Not Intake + Ban" → "Not Intake + Ban Sender" (clearer scope)
- "Not Intake — Keep" → "Not Intake - Important" (matches the actual Gmail label intent — `intake/not-intake-important`)

**Order changes:**
- Test button moved to dead last (was conditionally in slot 2 or 3 depending on `is_test`). Primary styling on Test preserved when `is_test=True` so the visual cue still surfaces even at the tail.
- New row order: View Details · Approve · Not Intake · Direct Assign · …

## v0.10.2 — Render sunrise/sunset emoji in SOD/EOD headers (2026-04-25)

Slack `header` blocks only accept `plain_text` and don't render `:emoji:` shortcodes — the SOD/EOD headers were displaying the literal text `":sunrise:"` / `":sunset:"` instead of the rendered glyphs. Swapped to Unicode characters (`\U0001F305` sunrise / `\U0001F307` sunset) which render correctly in plain_text headers, with `emoji: True` set explicitly.

## v0.10.1 — SOD/EOD posts lead with the status board (2026-04-24)

Per Bill's feedback on v0.10.0: the new rollup posts were standalone — header + activity grid + staff — and didn't include the rotation + Today/This Week summary line that the pinned `#intake-status` board shows. The natural read of "what happened today" benefits from seeing the current rotation state alongside it.

Both rollups (SOD and EOD) now **prepend the full status board content** (same as `/intake status` output: rotation, overflow pool, "Not In Rotation", "Today: X dispatched · Y not-intake · Z auto-filtered · This week: …", `/intake` footer, activity modal buttons), then append a divider, then the SOD or EOD section below.

Effectively: one post = full `/intake status` board + its SOD/EOD window extension.

`_format_rotation_status` (from `commands.py`) and `_build_status_blocks` (from `app.py`) imported into `reports.py` to keep the status board content single-sourced.

414 tests passing.

## v0.10.0 — SOD + EOD rollups replace daily/weekend reports (2026-04-24)

**Consolidates two overlapping summary surfaces into one richer format posted as SOD/EOD bookends.**

Retires `post_daily_report` (5 PM M-F) and `post_weekend_report` (Mon 7:30 AM) — both suffered an accounting drift bug where the "X emails processed" counter included auto-filtered intakes but the breakdown rows ("Dispatched / Not intake / Kept") did not. A day with 8 processed + 4 dispatched + 3 not-intake + 0 kept would silently omit the 1 auto-filtered entry, leaving operators asking "where's the 8th?"

**New scheduled reports, both posted to `#intake-status`:**

- **SOD rollup** — fires 7:45 AM M-F, BEFORE `dispatch_morning_batch`. Window: previous EOD (5 PM prior business day; Fri 5 PM on Mondays) → now. Shows overnight auto-approved queue ("about to be dispatched"), auto-filtered intakes, and any errors. Empty-state message: "Nothing queued overnight since [prev EOD timestamp]."
- **EOD wrapup** — fires 5 PM M-F. Window: today 7:45 AM → now. Grouped activity grid by category (Auto-Assigned / Auto-Filtered / Admin Assigned / Admin Declined / Kept / Errors), pending intakes listed as "rolling over to tomorrow's queue", staff-on-shift, unlabeled-email scan. **DMs all admins + owner if any status='error' intakes** in the window.

**Monday's SOD absorbs the retired weekend report** — its window naturally spans Fri 5 PM → Mon 7:45 AM (62+ hours), covering the whole weekend bridge in one unified trigger.

**Shared activity-grid builder** — `_build_activity_one_liner` and `_build_activity_modal_blocks` hoisted from `app.py` (where they were nested inside `register_handlers`) to a new `src/slack_bot/activity_blocks.py` so `reports.py` can import them. The interactive activity modals ("Today's Activity" / "This Week" buttons) use the same format as the SOD/EOD posts now — visual consistency across surfaces.

**New window-based DB queries:**
- `get_activity_in_window(conn, start_iso)` — arbitrary time-window activity fetch. Includes error status; excludes pending and test.
- `get_activity_summary_in_window(conn, start_iso)` — categorized counts including a new `error` bucket.

**What the new view surfaces that the old reports didn't:**
- Auto-filtered intakes (the accounting drift bug)
- Error intakes (with admin-DM ping)
- Pending intakes explicitly flagged as "rolling over" rather than just listed
- Per-intake detail buttons (reusing the activity modal's ℹ️ buttons)

**Retired:** `build_daily_report`, `post_daily_report`, `build_weekend_report`, `post_weekend_report`, `daily_report_done_today` flag, `weekend_report_done_today` flag, Monday 7:30 AM weekend-report schedule block. Test exclusions (`status='test'`) and pending-rollover semantics preserved.

**Cross-platform strftime helpers** (`_fmt_day`, `_fmt_time`) — replace Linux-only `%-I` / `%-d` format specifiers so the test suite passes on Windows dev boxes too.

412 tests passing.

## v0.9.1 — Reject + Ban button + Reclassify unban option (2026-04-22)

**Restores the sender-block UI path that was lost in v0.8.0's channel consolidation:**

- New **"Not Intake + Ban"** button on every review card, sitting next to "Not an Intake" (danger styled). Admin-only. Clicking opens a confirmation modal pre-filled with the **exact sender email** (spam-report scope — user can widen to `@domain.com` in the modal before submitting). On submit: rejects the intake AND adds the pattern to `blocked_senders` in one atomic step. The review card collapses to a compact one-liner, admin DMs update, and a `:no_entry_sign:` confirmation posts to `#intake-review`.
- **Unban option on reclassify cards** — when a reviewer clicks "Misclassified? Send to review" on an auto-filtered `#intake-status` entry, and the sender matches one or more user-added blocked patterns, the resulting review card now appends a context block + per-pattern **"🔓 Unban"** buttons. Clicking unban removes the pattern from `blocked_senders` and posts an ephemeral confirmation to the clicker. Capped at 3 matching patterns shown (UI sanity). Admin-only, audit-logged.
- **Why this was needed:** v0.7.0 introduced the Block Sender button on reject-log entries posted to `#intake-log`. v0.8.0 retired `#intake-log` but didn't re-attach the button to the surviving channels, leaving `build_reject_log_entry` as dead code. User-added blocks still worked via `/intake blocked add` slash commands, but one-click UX from the offending email was lost. This release restores and expands that UX.

**No schema change.** `blocked_senders` table + matching logic unchanged.

414 tests passing.

## v0.9.0 — Reclassify from Auto-Reject (2026-04-17)

**Human escape hatch for false-positive auto-rejects:**
- Each `#intake-status` auto-filter notification now includes a **"Misclassified? Send to review"** button. Available for **72 hours** after the auto-filter post. Staff-accessible (any channel member can use it — see-an-error-fix-it ergonomics).
- Clicking the button pulls the intake back into human review: status flips from `auto_rejected` → `pending`, the email is re-fetched from Gmail, a fresh extraction runs (AI classification is deliberately skipped — the system does not get a second chance to auto-reject the same email), and a review card is posted to `#intake-review` with the full Approve / Edit / Not Intake / Keep / Direct Assign button set. The card gets a `:warning: *Reclassified from auto-reject*` banner at the top citing the original filter reason.
- The Gmail message is marked **UNREAD** again, returning it to pre-classification state in the inbox.
- The original `#intake-status` post is edited in place: auto-filter text gets struck through and a `:pencil2: *Reclassified by @user at HH:MM — see #intake-review*` footer is appended. Button is removed so no double-clicks.
- If the email is no longer in Gmail (archived/deleted), the review card falls back to the stored auto-reject snapshot with a confidence note flagging the limitation.

**Schema v11:** adds `intakes.auto_reject_slack_ts` — stores the Slack ts of the `#intake-status` auto-filter post so the handler can edit the right message later.

**New audit trail:** reclassified intakes carry `review_action = "reclassify_revisit"` and the reviewer's Slack user ID in `reviewed_by`.

411 tests passing.

## v0.8.1 — Auto-Reject Transparency (2026-04-16)

**Auto-filtered emails are now visible in the status board and `#intake-status`:**
- Status board summary line now breaks out **dispatched**, **not-intake**, and **auto-filtered** as separate counts — previously auto-rejects were lumped into "rejected," causing number mismatches (e.g., 10 processed but only 9 visible outcomes).
- Each auto-filtered email now posts a **real-time one-liner to `#intake-status`** with the sender domain, subject, and filter reason. No more silent discards.
- `get_intake_stats()` returns 6 counts instead of 4 (`today_auto_filtered`, `week_auto_filtered` added).

404 tests passing. No schema change.

## v0.8.0 — Channel Consolidation (2026-04-08)

**Slack channel architecture overhauled — three channels consolidated to two:**
- `#intake-review` — Remains the decision channel. Review cards with action buttons. Sender block confirmations now post here (moved from `#intake-log`). Only channel that triggers notifications.
- `#intake-status` — Rotation board (unchanged behavior) + **new interactive activity modal buttons**. "Today's Activity" shows chronological one-liners; "This Week" shows entries grouped by category (auto-assigned, auto-filtered, admin assigned, admin declined). Detail buttons use `views_push` for stacked modal navigation.
- `#intake-log` — **Retired.** No longer receives posts. All 9 posting paths removed. `SLACK_CHANNEL_LOG` env var is now optional (backward compatible with existing `.env` files).

**Auto-rejected emails now stored in database:**
- Previously, auto-rejected emails (NOT_INTAKE classification) were only posted to `#intake-log` with no database record. They now create an intake record with status `auto_rejected`.
- This enables the activity modals to show the complete picture of what's flowing through the system.
- Schema v10: table-rebuild migration adds `auto_rejected` to intakes status CHECK constraint.

**Status board converted to Block Kit:**
- `#intake-status` pinned message now uses Slack Block Kit blocks instead of plain text.
- Two interactive buttons at the bottom: "Today's Activity" and "This Week".
- Clicking opens a read-only modal querying SQLite — no overhead at rest, instant on click.
- Detail buttons inside modals use `views_push` to stack intake details on top (Slack's built-in "Back" button returns to the list).

**Status board refreshes after every dispatch:**
- Dashboard counts now update immediately after any assignment, not just after `/intake` commands.

**Removed unused import:** `build_reject_log_entry` no longer imported in `app.py` or `main.py` (no longer posting reject entries to any channel).

Schema version: **10** (was 9). 405 tests passing (was 400).

## v0.7.2 — Nobell Cap Messaging Fix (2026-04-06)

**Fixed misleading nobell mode messages:**
- All nobell mode messages previously said "all caps ignored" — this was inaccurate
- Nobell mode raises caps to soft=8 / hard=10 (vs normal soft=6 / hard=8), not infinite
- Updated four messages: self-activate, admin view, DM to target, admin notification
- Messages now show actual cap values: "caps raised to 8 (soft) / 10 (hard)"

## v0.7.1 — Security Hardening + PII Protection (2026-03-31)

**PII protection on Slack review cards:**
- Review cards in `#intake-review` no longer display contact names, phone numbers, email addresses, child details, or email body content inline
- New **"View Contact Details"** button opens a private modal (visible only to the person who clicks) with full contact information
- Cards still show: confidence score, source type, contact type, issue summary, urgency indicators — everything needed for the approve/reject decision
- Collapsed one-liners after review use "Intake #N" instead of contact names
- Reject log entries show sender domain only (e.g., `@example.com`), not full email addresses
- Admin DM notifications use intake ID instead of contact name

**Data retention (30-day PII purge):**
- Extracted data (names, phones, emails, child info, issue details) is automatically purged from resolved intakes after 30 days
- AI reasoning in classification_log is also purged after 30 days
- Intake shell (id, status, timestamps, reviewer) is preserved permanently for audit trail
- Pending/approved/error intakes are never purged regardless of age
- Configurable via `DATA_RETENTION_DAYS` env var (default 30, set 0 to disable)
- Runs daily via housekeeping loop
- Details modal gracefully handles purged records with an explanation message

**Log sanitization:**
- Email subjects, sender addresses, contact names, raw LLM responses, and forwarded sender info removed from application logs
- Logs use `message_id` as correlation key — no PII in log files
- Fixed structlog JSON renderer to actually render tracebacks (was silently dropping them)

**File permission hardening:**
- `.env` file: `600` (owner only)
- `secrets/` directory: `711` (traversable, not listable)
- SQLite database files: `640` (owner + group)

**Schema:** v9 (no schema change — uses existing `system_state` table for purge tracking)

**Tests:** 386 passing (25 new: PII protection assertions, data retention, purge edge cases)

## v0.7.0 — Blocked Sender Management (2026-03-31)

**Runtime-managed sender blocking — no code changes or redeployment needed:**
- New **Block Sender** button on every reject log entry in `#intake-log` — click to block the sender's domain with a confirmation modal
- `/intake blocked` — list all user-added blocked sender patterns (admin+ only)
- `/intake blocked add @domain.com [description]` — manually block a sender pattern
- `/intake blocked remove @domain.com` — unblock a pattern (undo mistakes)
- Pattern types: domain suffix (`@domain.com`), prefix (`newsletter@`), or exact match (`spam@evil.com`)
- All block/unblock actions are audit-logged and posted to `#intake-log`
- Block button opens a confirmation modal with optional description field
- After blocking, the original reject log message updates to show "Sender blocked" status
- Added `@idahostatesman.com` to the built-in block list

**Forwarded email extraction (previously uncommitted):**
- Staff-forwarded emails (Fwd:/FW:) now extract the original sender's info from the forwarded message body
- Review cards show original sender details instead of the forwarder's info
- Test email detection and tagging

**Schema:** v9 — new `blocked_senders` table (pattern, description, added_by, created_at)

**Tests:** 360 passing (33 new: migration, CRUD, pattern matching, _is_ignored_sender integration, /intake blocked commands)

## v0.6.0 — Sidekick Training Mode (2026-03-19)

**New sidekick overlay for training:**
- `/intake sidekick @trainee` — attach a trainee to shadow your intakes (must be in rotation)
- `/intake sidekick @trainee @mentor` — admin+ can pair anyone to anyone
- `/intake unsidekick [@trainee]` — remove pairing (self, mentor, or admin+)
- Sidekick is an **overlay**, not a tier — trainee keeps their availability and receives training copies of the mentor's dispatches
- Training copy DMs are clearly marked: `:mortar_board: Training Copy — Shadowing *MentorName*`
- Status display shows `:mortar_board:MentorName` badge next to sidekicked staff

**Auto-cleanup:**
- Logging out clears all sidekick pairings in both directions (own pairing + anyone sidekicked to you)
- Severing a staff member does the same
- Can't sidekick yourself, mentor must be logged in, one mentor at a time

**Report improvements (v0.5.8):**
- Daily/weekend reports use date-neutral "Activity" label instead of "Today's activity"
- Staff display refactored from `Name (status)` to grouped `Status: Name, Name` format

**Schema:** v8 — adds `sidekick_of` column to staff table

**Tests:** 327 passing (19 new: sidekick commands, permissions, auto-cleanup, dispatch copies, status display)

## v0.5.7 — Admin DM Updates (2026-03-18)

**Admin notification DMs now update with review outcome:**
- When an intake is reviewed (approve, reject, keep, direct assign, etc.), the original "New intake needs review" DM sent to admins is updated in-place to show what happened
- Approved/dispatched: `✅ Intake resolved — Name: Issue → @assignee (by @reviewer)`
- Approved but deferred: `🕘 Intake approved — Name: Issue — queued for 9AM (by @reviewer)`
- Edited & approved: `✅ Intake edited & resolved — Name: Issue → @assignee (by @reviewer)`
- Not an intake: `🚫 Not an intake — Name: Issue (by @reviewer)`
- Kept (important): `🔖 Kept (not intake) — Name: Issue (by @reviewer)`
- Direct assigned: `✅ Intake assigned — Name: Issue → @assignee (by @reviewer)`
- Test dismissed: `🧪 Test dismissed (by @reviewer)`
- No more stale "needs review" DMs sitting in your messages after an intake has been handled

**Schema:** v7 — adds `admin_dm_refs` column to intakes table for tracking notification DM timestamps

**Tests:** 308 passing (1 new: admin DM refs storage and retrieval)

## v0.5.6 — Reject Log (2026-03-17)

**Reject log in #intake-log:**
- All NOT_INTAKE classifications (both auto-filtered and manually rejected) now post a compact entry to `#intake-log` with a Details button
- Auto-filtered entries show: `:broom: Auto-filtered — sender: "subject" (reason)` with an ℹ️ Details button
- Manually rejected entries show: `:no_entry_sign: Intake #N Rejected — sender: subject (by @reviewer)` with an ℹ️ Details button
- Auto-reject Details modal shows: sender, subject, date, inbox, rejection reason, and email snippet/preview
- Manual reject Details modal uses the existing intake details handler (full extracted data)

**Tests:** 307 passing

## v0.5.5 — Pre-filter Fix + Gmail Reprocessing (2026-03-17)

**Pre-filter scoping fix (intakes@ inbox):**
- Auto-filters (bounces, `noreply@`, Zeffy, empty voicemails, junk subject/body patterns) now only run against the `parents@` inbox
- The `intakes@` inbox auto-classifies ALL external email as INTAKE by design — broad pre-filters were incorrectly blocking legitimate intake submissions (e.g., `noreply@formassembly.com` web form submissions)
- Internal reply filter (`@ipulidaho.org` staff) still applies to both inboxes

**Gmail-based reprocessing:**
- Emails classified as NOT_INTAKE can now be reprocessed by clearing their `intake/*` Gmail labels and marking the email as unread
- On the next poll cycle, the system detects both signals (unread + no intake labels) and re-runs the full pipeline
- Only NOT_INTAKE emails are eligible — INTAKE emails are managed through Slack review
- Uses Gmail `format=minimal` API calls for efficient reset detection
- Intake label IDs are cached once per poll cycle

**Tests:** 307 passing (24 new: pre-filter scoping, reset detection unit + integration)

## v0.5.4 — Zeffy Filter + ChatGPT Code Forwarding (2026-03-17)

**Zeffy domain filter:**
- All emails from `*@zeffy.com` (and subdomains like `mail.zeffy.com`) are now auto-filtered as NOT_INTAKE
- Zeffy is a fundraising platform — donation receipts, event confirmations, etc. are never intakes
- Uses domain suffix matching: any sender ending in `@zeffy.com` is blocked

**ChatGPT verification code forwarding:**
- ChatGPT verification codes arriving at `parents@` are detected before classification
- The code is extracted from the subject line and posted to `#general` as `:key: CHATGPT CODE`
- Email is marked as read and labeled `intake/not-intake` — never reaches `#intake-review`
- Requires `SLACK_CHANNEL_GENERAL` environment variable (optional — if not set, code is logged but not posted)

**IGNORED_SENDERS pattern matching upgraded:**
- Three match types: exact (`user@domain.com`), prefix (`noreply@`), and domain suffix (`@zeffy.com`)
- Domain suffix naturally handles subdomains (e.g., `@zeffy.com` matches `info@zeffy.com` and `noreply@mail.zeffy.com`)

**Tests:** 291 passing (8 new: Zeffy domain filtering, ChatGPT code detection)

## v0.5.3 — Resolve Command + Smart Fallback Extraction (2026-03-16)

**`/intake resolve` command (admin+):**
- Manually resolve stale or stuck intakes from the command line: `/intake resolve #12 not-intake`
- Actions: `not-intake` (or `reject`), `keep`, `test`
- Guards against double-resolution — already-resolved intakes can't be changed
- Logs to `#intake-log`
- Useful for intakes whose review cards are gone, were never created, or were handled outside the system

**Smart fallback extraction for voicemails:**
- Spoken name extraction from voicemail transcripts — regex patterns for "my name is", "this is", "I'm" etc.
- When caller ID is generic (WIRELESS CALLER, UNKNOWN, etc.), the spoken name replaces it as `contact_name`
- Handles capitalized, all-caps, and lowercase names (speech-to-text doesn't always capitalize)
- Falls back gracefully to caller ID when no name can be extracted
- Issue summary now comes from the transcript content instead of the email subject line ("Voicemail message from WIRELESS CALLER" was not helpful)
- Keyword-based `intake_reason` classification against the Salesforce picklist (IEP/504, Insurance/Medicaid, School Related, etc.) instead of always defaulting to "Needs Information/Resources"
- Freeform email fallback also gets `intake_reason` classification

**Tests:** 283 total (51 new)

## v0.5.1 — Details Modal + Slack Scopes (2026-03-16)

**Details modal on collapsed cards:**
- Every collapsed review card now has an **ℹ️ Details** button
- Opens a read-only modal with full intake summary: contact info, phone, email, issue details, voicemail transcript/email body, child info, assignment, reviewer, timestamps
- Translations and voicemail-specific fields shown when applicable
- Channel stays clean — modal is a peek, not an in-place expansion

**Slack bot scopes expanded:**
- Added `channels:history` and `groups:history` to enable channel history reading
- Enables retroactive card management and future audit features

**Retroactive collapse utility (`scripts/collapse_old_cards.py`):**
- One-time script to collapse old review cards and add Details buttons
- Scans `#intake-review` for bot messages, matches to DB intakes, collapses via `chat_update`
- Supports `--dry-run` mode

## v0.5.0 — Visibility & Reporting System (2026-03-16)

**Critical bug fix:**
- Fixed `staff_email` NameError in `dispatch_intake()` — all email forwards have been silently failing since deployment. The `try/except` caught the error but the `email_forwarded` flag was never set. Now correctly uses `assignee["email"]`.

**Gmail label system (5 new labels):**
- Every email is labeled at each pipeline stage: `intake/processing` → `intake/pending-review` → `intake/dispatched` (or `intake/not-intake` / `intake/not-intake-important`)
- Labels transition properly — `processing` is removed when moving to the next stage
- `scan_inbox_for_unlabeled()` finds inbox emails missing all `intake/*` labels (slipped through processing)
- Legacy labels (`intake disbursed`, `not an intake`) tracked for backwards-compat scanning

**Poller resilience:**
- Gmail query changed from `is:unread in:inbox` to `in:inbox newer_than:2d`
- Previously, reading an email in Gmail before the poller cycle made it permanently invisible to the system
- Now catches all emails from the last 2 days; existing `processed_emails` dedup table prevents double-processing

**Review card collapse:**
- After any button press, the full Block Kit card collapses to a compact one-liner
- Format: `:emoji: STATUS — Contact: Issue → @Assignee (by @Reviewer)`
- `#intake-review` is now instantly scannable — pending cards are full-size, handled cards are one line

**"Not Intake — Keep" button:**
- New button on review cards for important non-intake emails
- Labels the email `intake/not-intake-important` in Gmail so it doesn't get lost
- Records `status="kept"` in the database
- AI classification correction logged for feedback loop

**Enriched staff DM:**
- Assignment notification now includes contact phone number and email address
- Extracts from form fields and voicemail caller ID

**Reports module (new `src/slack_bot/reports.py`):**
- **Daily summary (5pm M-F):** Today's activity counts, pending items needing attention, staff on shift, unlabeled emails
- **Monday morning (7:30am):** Weekend rollup from Friday 5pm, pending items with age, staff status
- Both include Gmail inbox scan for unlabeled emails
- Triggered from housekeeping loop, flags reset at midnight

**Database schema v6:**
- Intakes status CHECK expanded: added `'kept'` and `'test'`
- SQLite table-rebuild migration (same pattern as v4)
- Stale test records from development cleaned up

**Tests:** 244 passing (12 new: schema v6, pending/since queries, compact review builder, Keep button, reports)

## v0.4.0 — Salesforce Simplification + Codebase Cleanup (2026-03-13)

**Salesforce User ID management:**
- New `/intake sf-link @person <SF_ID>` command — links a staff member's Salesforce User ID in the database
- Eliminates hardcoded Salesforce lookup dicts — all SF User IDs now come from the database
- Schema v5 migration auto-populates existing staff SF User IDs
- Recruit command now shows an onboarding reminder to run `sf-link` for new staff

**Role-aware help text:**
- `/intake` with no subcommand (or an unknown one) now shows only the commands you can actually use
- Staff see shift + availability + info commands
- Admins also see roster management, targeting, and rotation control
- Owners also see promote/demote/transfer-ownership
- Previously all users saw all commands, including ones they couldn't run

**Codebase cleanup (no user-facing changes):**
- Extracted `_reject_by_rule()` helper — deduplicates 4 identical pre-filter blocks in the classifier
- Extracted `_run_housekeeping()` from the poll loop — daily reset, scheduled returns, morning batch, and nobody-logged-in alerts now live in their own function with a dedicated state class
- Deleted stub modules that never had real code: `dispatcher/`, `poller/`, `slack_bot/notifications.py`
- Deleted FormAssembly module and config — superseded by direct Salesforce integration months ago

**Tests:** 232 passing (16 new: sf-link command, SF payload builders, display name formatting, role-aware help, schema v5)

## v0.3.9 — Merged Overflow Rotation + Fairness (2026-03-13)

**Rotation cascade rewrite — overflow merges at soft cap:**
- Previously, overflow staff only received intakes after primary staff hit their **hard cap** (8). Now, once all primary staff (Available + No Bell) hit their **soft cap**, overflow merges into one combined round-robin alongside primary staff who are between soft and hard cap
- Two-phase cascade replaces the old five-phase cascade:
  - **Phase 1 (Primary):** Available (under soft cap 6) + No Bell (under soft cap 8) compete in one pool
  - **Phase 2 (Merged):** Available (under hard cap 8) + No Bell (under hard cap 10) + Overflow (under hard cap 8) all share one round-robin
- This means overflow staff start getting intakes much sooner — at call #7 instead of call #9

**Cross-day fairness:**
- Round-robin order now persists across midnight daily count resets
- Sort tiebreaker uses `last_assigned_at` timestamp — whoever was assigned longest ago goes first
- Example: if Alice took 3 calls and Bob took 2 yesterday, Bob gets the first call today even though both start at 0

**Login fairness filter:**
- When staff log back in, they go to the front of the rotation queue
- Ensures nobody benefits from being absent while others took calls
- Implementation: `last_assigned_at` is cleared on login, which sorts them first in the round-robin

**Tests:** 235 passing (+4 new: merged pool, cross-day fairness, login filter, nobell primary)

## v0.3.8 — Non-English Translation + Test Button (2026-03-13)

**Email forwarding — attachments preserved:**
- Forwarded emails now include all original attachments (MP3 voicemails, PDFs, images, etc.)
- Previously the system constructed a text-only copy, dropping all attachments
- Now fetches the complete raw RFC 2822 message from Gmail and re-wraps it
- Critical fix for voicemail intakes where the MP3 audio is more reliable than the transcription

**Non-English email support:**
- AI extraction prompts now detect non-English emails and provide a full English translation
- Review cards display a `:globe_with_meridians: Translation` section when the email was written in another language
- All extracted fields (issue summary, issue detail) are always in English regardless of original language
- Conditional fields: `detected_language` and `english_translation` only present when email is non-English

**Test button on review cards:**
- New "Test" button alongside Approve/Edit/Not Intake/Direct Assign
- Dismisses the review card without any side effects — no training correction, no Gmail label, no `#intake-log` post
- Records `status="test"` in the database for audit purposes
- Banner: :test_tube: **TEST — DISMISSED**
- Use when sending test emails through the system

**Stats display (v0.3.7):**
- `/intake status` now shows "X assigned · Y rejected" instead of "X intakes processed"
- Rejections (Not an Intake) no longer inflate the processed count

**Tests:** 231 passing

## v0.3.6 — Reduce Status Channel Noise (2026-03-12)

**`#intake-status` spam reduction:**
- Removed boot status post (was posting every container restart)
- Removed daily 7:30 AM scheduled status post
- `/intake status` reverted to **ephemeral** (private to the caller, not broadcast to channel)
- `#intake-status` now **only** updates when someone actually changes their status (login, logout, in, out, overflow, nobell, lurk, recruit, sever, reorder, promote, demote)

**Tests:** 231 passing (no test changes)

## v0.3.5 — Auto-Dispatch for intakes@ Inbox (2026-03-12)

**Auto-dispatch (no manual review needed):**
- Emails landing in the `intakes@` inbox are now **auto-dispatched** — they skip the review card and go straight to assignment + email forward + Salesforce + DM
- During business hours: dispatched immediately to the next person in rotation
- Outside business hours: auto-approved and queued for the 7:45 AM morning batch
- A notification still posts to `#intake-review` (`:robot_face: Auto-dispatched — Name`) so admins can see the flow
- `#intake-log` shows "auto-dispatched" instead of a reviewer name
- Staff DM says "Auto-dispatched from intakes@ inbox" instead of "Approved by @person"

**Reply detection:**
- Replies to previous dispatches are **not** auto-dispatched — they go through the normal review card flow
- Detection uses two signals: `In-Reply-To` email header and `Re:` subject prefix
- This prevents follow-up conversations from being blindly re-dispatched

**Internal changes:**
- `ParsedEmail` now includes `in_reply_to` field (extracted from email headers)
- `_dispatch_intake()` → `dispatch_intake()` — now a public function, callable from the poller pipeline
- Reviewer identity `"auto"` handled cleanly in DMs, log posts, and review messages

**Tests:** 231 passing (+4 new: auto-dispatch, reply→review, off-hours queue, Re: subject detection)

## v0.3.4 — Pre-filters, Admin Alerts, No Bell Caps, Status Scheduling (2026-03-12)

**Email pre-filters (no AI cost):**
- Emails with "unsubscribe" links → auto-NOT_INTAKE (mass mail / newsletters)
- Empty voicemails from Intermedia ("Transcription is not available") → auto-NOT_INTAKE
- Out-of-office and automatic replies → auto-NOT_INTAKE
- Google security alerts ("A new sign-in on...") → auto-NOT_INTAKE
- Website registration notifications → auto-NOT_INTAKE
- `announce@intermedia.net` added to ignored senders

**AI classification prompt v1.1:**
- Added explicit NOT_INTAKE signals: surveys, feedback requests, study/research solicitations, "opportunity" pitches
- AI now has clear guidance on mass mail, bounces, and OOO patterns

**Admin intake alerts:**
- When a new intake is posted to `#intake-review`, all logged-in admin+ staff receive a DM alert
- Uses `is_logged_in` check so off-shift admins don't get pinged

**Status channel scheduling:**
- `#intake-status` now posts automatically on **bot startup** and at **7:30 AM daily** (M-F)
- `/intake status` now posts to `#intake-status` for everyone (was ephemeral/private)

**No Bell caps:**
- No Bell staff now have their own caps: **soft 8, hard 10** (was unlimited)
- New rotation phase 2b (nobell_over_soft) — 7-phase cascade instead of 6

**Direct Assign (replaces Reassign + Override):**
- Review card button renamed "Reassign" → "Direct Assign" with staff picker modal
- Opens a dropdown listing all staff: assignable first (by rotation order), then lurkers/logged-out
- Submitting dispatches the intake directly to the selected person, bypassing rotation
- `/intake override` command retired — Direct Assign on the review card is the canonical workflow
- Dead code removed: `set_manual_override()`, `get_and_clear_override()`, `_cmd_override()`

**Tests:** 228 passing (removed 4 override tests, updated review button test)

## v0.3.3 — Lurker Mode + Grouped Status + Review Feedback (2026-03-12)

**Lurker mode (`/intake lurk`):**
- New availability tier for admin/owner observation — logged in but completely excluded from rotation
- Shows as :ghost: Lurker in status display under "Not In Rotation"
- Exit with `/intake in` to rejoin rotation
- Admin+ only — regular staff cannot use this command

**Grouped status display:**
- `/intake status` and `#intake-status` now show three sections instead of a flat list:
  - **Primary Rotation** _(assigned first)_ — Available + No Bell staff
  - **Overflow Pool** _(only when primary is at capacity)_ — Overflow staff
  - **Not In Rotation** — Lurker, Unavailable, Logged Out
- Makes it immediately obvious that overflow staff only get intakes after primary is exhausted

**Prominent review feedback:**
- When a review button is pressed in `#intake-review`, the buttons are replaced with a bold status banner between dividers
- Distinct labels for each action:
  - ✅ **APPROVED — INTAKE** ✅ (with assignee name)
  - ✏️ **EDITED AND APPROVED — INTAKE** ✏️
  - 🚫 **NOT AN INTAKE — DENIED** 🚫
  - 🎯 **INTAKE APPROVED — DIRECT ASSIGNED** 🎯
- Reviewer attribution shown below the banner

**Database schema v4:**
- Rebuilt staff table to expand availability CHECK constraint to include `lurker`
- Migration uses SQLite table-rebuild pattern (CREATE → INSERT → DROP → RENAME)
- Idempotent — safe to run on databases already at v4

**`/intake docs` and `/intake help` commands:**
- Role-based documentation links — staff see Staff Guide, admins/owners also get Admin Guide and Troubleshooting
- Links to shared Google Drive folder (universal URL, works for all team members)

**Status display overhaul:**
- Each line now leads with the status icon and cap count, followed by the person's name and role badge
- Format: `#pos [icon] [status] [cap] — Name [role]` — makes visual scanning faster
- Position numbers are now contextual: `#1, #2, #3...` flow sequentially through Primary → Overflow (reflecting actual dispatch order)
- Not In Rotation staff show `#0` — clearly signals they won't receive intakes

**Tests:** 216 passing (10 new — 7 lurker, 3 docs)

## v0.3.2 — Plain-Name Commands + Live Status Channel (2026-03-11)

**Plain-name support for all commands:**
- Every command that takes a person target now accepts plain names (e.g., `/intake promote melissa`) in addition to `@mentions`
- Implemented via `_lookup_user_by_name()` — searches Slack workspace by display name, real name, username, or first name
- Works when Slack autocomplete dropdown isn't available (e.g., remote desktop sessions, broken keyboard input)

**Live `#intake-status` channel:**
- Any state-changing command (login, logout, in, out, overflow, nobell, recruit, sever, reorder, promote, demote, override) automatically posts the full rotation status to `#intake-status`
- Acts as a real-time dashboard — no need to run `/intake status` to check

**Numbered rotation positions:**
- `/intake status` now shows `#1`, `#2`, `#3` position indicators showing rotation priority
- `/intake reorder` accepts plain names: `/intake reorder kristy melissa allison`

## v0.3.1 — UX Improvements (2026-03-11)

**Better command feedback:**
- All state-changing commands now post confirmations to `#intake-log`
- Admin actions that affect other staff send DM notifications to the affected person
- Improved error messages when user lookup fails

**Name resolution:**
- Added `_lookup_user_by_name()` fallback for when Slack doesn't encode `@mentions`
- Slash command inputs only encode mentions when the user selects from the autocomplete dropdown; typed `@name` arrives as plain text
- Name lookup searches real_name, display_name, username, and first_name (case-insensitive partial match)

**Version display:**
- `/intake status` now shows the bot version number at the bottom

**Alert frequency:**
- "Nobody logged in" alerts now fire every 30 minutes during business hours (was once per day)

**Staff ID fix:**
- Fixed staff records that had Slack DM channel IDs (D-prefix) instead of user IDs (U-prefix)

## v0.3.0 — Three-Layer Staffing Model (2026-03-10)

**Three-layer staffing model:**
1. **Roster** (is_active) — Admin+: `recruit` / `sever`
2. **Shift** (is_logged_in) — Self or Admin+: `login` / `logout`
3. **Availability** (availability tier) — Self or Admin+: `in` / `out` / `overflow` / `nobell`

**New commands:**
- `/intake login [@person]` — start shift (auto-sets overflow)
- `/intake logout [@person]` — end shift

**Database schema v3:**
- Added `is_logged_in` INTEGER column
- New recruits start logged out

**Behavior changes:**
- Must be logged in before setting availability
- Login auto-sets availability to Overflow (not Available)
- Dispatch requires: `is_active=1 AND is_logged_in=1 AND availability != 'unavailable'`

## v0.2.1 — Gemini API Fix + Model Upgrade (2026-03-11)

**AI classification restored:**
- Replaced AI Studio API key (permanently free tier) with GCP Console API key (paid tier)
- Upgraded model from `gemini-2.0-flash` (retired) to `gemini-2.5-flash`
- Consolidated all GCP resources under `ipul-intake-system` project (Gmail + Gemini)
- AI classification now live on `parents@` inbox

**Database fix:**
- Fixed SCHEMA_SQL crash on v1 databases: `availability` column in `CREATE TABLE IF NOT EXISTS` caused `no such column` error when existing table lacked the column. Column now added exclusively via migration.

**Key lesson:** AI Studio API keys are permanently locked to free tier quotas regardless of billing. Production keys must be created in GCP Console (APIs & Services → Credentials).

## v0.2.0 — Phase 1: Live System + Capacity Management (2026-03-10)

**Full pipeline deployed and running on Dockhost:**
- Gmail poller monitoring `intakes@` and `parents@` inboxes every 120 seconds
- Rule-based classification for `intakes@` (all intakes), AI classification for `parents@`
- Voicemail parser for Intermedia Cloud PBX emails (HTML extraction of caller/phone/transcript)
- HTML stripping for emails with no text/plain body
- Bounce filter for mailer-daemon, postmaster, noreply@google
- Slack review cards in `#intake-review` with Approve, Edit, Not Intake, Reassign buttons
- Email forwarding on dispatch
- Slack DM notifications to assigned staff
- Audit logging to `#intake-log`

**Capacity management system:**
- 4-tier availability: Available, Overflow, No Bell, Unavailable
- Daily soft cap (6) and hard cap (8) per person with automatic notifications
- 5-phase tiered rotation cascade (Available → No Bell → Available over soft → Overflow → Overflow over soft)
- Business hours gating (M-F 9-5 Mountain) — review cards post 24/7 but assignment deferred outside hours
- 7:45 AM morning batch dispatches overnight approved intakes
- Midnight daily counter reset
- Scheduled returns processing (auto-return from `/intake out until ...`)
- New commands: `/intake overflow`, `/intake nobell`

**Database schema v2:**
- Added `availability` TEXT column with CHECK constraint (4 tiers)
- Migration from v1 `is_available` flag with data preservation
- Legacy `is_available` column kept and synced for backwards compatibility

**Infrastructure:**
- Docker container on Dockhost (192.168.0.40) with `--restart unless-stopped`
- Docker daemon enabled for auto-start on boot (`systemctl enable docker`)
- GCP service account for Gmail API access
- Slack Socket Mode (no public URL required)

## v0.1.0 — Phase 0: Project Scaffolding (2026-03-09)

**Initial project setup:**
- Created project structure with module boundaries matching architecture diagram
- Scaffolded all source modules with docstrings and TODO markers
- Database schema v1 with all 5 tables + indexes
- Configuration system loading all settings from environment variables
- Docker + Docker Compose setup
- Test framework with pytest, fixtures, mock data, and initial DB tests
- Documentation vault created with user guides, technical docs, and operations procedures
- `.env.example` with all required secrets documented
- Deploy script for container updates

**No functional code yet** — this release establishes the foundation for Phase 1 development.
