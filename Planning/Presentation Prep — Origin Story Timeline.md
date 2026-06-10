# Origin Story Timeline — IPUL Intake System

> Presentation prep: chronological evolution of the intake system, framed as four eras. Each entry tags the integration(s) it touched so the system-landscape narrative threads through the timeline.
>
> Compiled from `Development/Change Log.md`. Used as framing material for the presentation.

## Integration legend (used in tags below)

`[Gmail]` `[Slack]` `[Salesforce]` `[Gemini]` `[Drive]` `[GitHub]` `[Docker]` `[Schema]` — pre-existing systems Bill brought to the table OR the system tier the release touched. Most releases touch Slack (that's where the UI lives); the more interesting tag is the *other* integration that release pulled in or hardened.

---

## Era 1 — Foundation (Mar 9–13, 2026)

> **What was on the desk:** Two Gmail inboxes (`intakes@`, `parents@`), a Slack workspace, a Salesforce org with a Tasks API, an Intermedia Cloud PBX phone system that already emailed voicemail transcripts to `parents@`, and a FormAssembly web form that submitted to `intakes@`. Everything else got built around those givens.

| Date | Release | What changed | Touched |
|---|---|---|---|
| Mar 9 | **v0.1.0** Phase 0 Scaffolding | Project skeleton, DB schema v1, Docker setup, docs vault, configuration loader. No functional code yet — establishes the foundation. | `[Docker][Schema v1]` |
| Mar 10 | **v0.2.0** Live System + Capacity | Full pipeline live: Gmail poller every 120s, Intermedia voicemail parser, bounce filter, Slack review cards, email forwarding, DM notifications. 4-tier availability (Available / Overflow / No Bell / Unavailable), soft/hard caps (6/8), 7:45 AM morning batch. | `[Gmail][Slack][Schema v2]` |
| Mar 10 | **v0.3.0** Three-Layer Staffing | Roster + Shift + Availability separated. New `/intake login`/`logout`. Must log in before setting availability. | `[Slack][Schema v3]` |
| Mar 11 | **v0.2.1** Gemini API Fix | Swapped AI Studio key (permanent free tier!) for GCP Console key on a paid project. Upgraded to gemini-2.5-flash. AI classification on `parents@` finally live. **Key lesson: AI Studio keys never escape free-tier quotas — production needs GCP Console keys.** | `[Gemini][Gmail]` |
| Mar 11 | **v0.3.1** UX Improvements | First polish pass: `#intake-log` confirmations, admin DMs on state changes, name-lookup fallback for typed `@mentions`. | `[Slack]` |
| Mar 11 | **v0.3.2** Plain-Name Commands + Live Status | Every targeted command accepts plain names. `#intake-status` becomes a live rotation dashboard (auto-updates on state changes). | `[Slack]` |
| Mar 12 | **v0.3.3** Lurker Mode + Grouped Status | Admin/owner observation tier. Status display gets three sections (Primary / Overflow / Not In Rotation) so the rotation order is obvious. | `[Slack][Schema v4]` |
| Mar 12 | **v0.3.4** Pre-filters + No Bell Caps | First wave of auto-NOT_INTAKE patterns (unsubscribe links, OOO replies, security alerts, empty voicemails). Admin alerts on new review cards. No Bell gets its own caps (8/10). Reassign → Direct Assign. | `[Slack][Gmail]` |
| Mar 12 | **v0.3.5** Auto-Dispatch for `intakes@` | FormAssembly submissions to `intakes@` now skip review and go straight to assignment + forward + Salesforce + DM. Replies still go through review. | `[Gmail][Salesforce][Slack]` |
| Mar 12 | **v0.3.6** Status Channel Noise Reduction | `/intake status` reverts to ephemeral. `#intake-status` updates only on actual state changes. | `[Slack]` |
| Mar 13 | **v0.3.8** Non-English Translation + Test Button | Gemini gets a translation step for non-English email. Test button on review cards (dismiss with no side effects). Forwarded emails now preserve attachments (the MP3 voicemail is often more reliable than the transcript). | `[Gemini][Gmail][Slack]` |
| Mar 13 | **v0.3.9** Merged Overflow Rotation + Fairness | Overflow now joins the round-robin at soft cap (call #7) instead of hard cap (call #9). Cross-day fairness — last-assigned timestamp tiebreaker survives midnight. Login fairness — returning staff go to front of queue. | `[Schema][Slack]` |
| Mar 13 | **v0.4.0** Salesforce Simplification | SF User IDs move into DB. `/intake sf-link` command. Role-aware `/intake help` text. Codebase cleanup — kills the dead FormAssembly module (superseded by direct Salesforce integration). | `[Salesforce][Slack][Schema v5]` |

**Era 1 takeaway:** The bones of the system go in. The integrations Bill brought (Gmail, Salesforce, Slack, Intermedia voicemail, FormAssembly) all get wired up. By Mar 13, the system is processing real intakes with capacity management, AI classification, and a proper staffing model.

---

## Era 2 — Visibility & Daily Operations (Mar 16–Apr 8, 2026)

> **The shift:** Once it's running, the daily-ops gaps become obvious. Where did emails go? Who got that intake? What did the AI think? The answer to all three is "we need more visibility." This era is about Bill's team being able to *see* what the system is doing.

| Date | Release | What changed | Touched |
|---|---|---|---|
| Mar 16 | **v0.5.0** Visibility & Reporting | Critical fix: every email forward had been *silently failing* since deployment (NameError caught by try/except, but `email_forwarded` flag never set). Gmail label system (5 stages: processing → pending-review → dispatched / not-intake / kept). Review card collapse after action. "Not Intake — Keep" button. Daily 5 PM + Monday 7:30 AM reports. | `[Gmail][Slack][Schema v6]` |
| Mar 16 | **v0.5.1** Details Modal + Slack Scopes | Every collapsed card gets ℹ️ Details. Added `channels:history` + `groups:history` scopes. | `[Slack]` |
| Mar 16 | **v0.5.3** Resolve Command + Smart Voicemail Fallback | `/intake resolve` for stuck/stale intakes. Voicemail transcript extraction: spoken name (regex for "my name is", "this is"), issue summary from transcript content (not subject), keyword-based `intake_reason` against SF picklist. | `[Slack][Salesforce]` |
| Mar 17 | **v0.5.4** Zeffy Filter + ChatGPT Code Forwarding | Zeffy donation receipts auto-filtered (`@zeffy.com` suffix). ChatGPT verification codes detected, forwarded to `#general`, never reach review. New three-mode pattern matching: exact / prefix / domain-suffix. | `[Gmail][Slack]` |
| Mar 17 | **v0.5.5** Pre-filter Fix + Gmail Reprocessing | Pre-filters were rejecting `noreply@formassembly.com` — a real intake source. Pre-filters now only run against `parents@`. Gmail-based reprocessing: clear `intake/*` labels + mark unread → re-runs full pipeline on next poll. | `[Gmail]` |
| Mar 17 | **v0.5.6** Reject Log | `#intake-log` gets compact entries for every NOT_INTAKE (auto-filtered and manually rejected) with Details button. | `[Slack]` |
| Mar 18 | **v0.5.7** Admin DM Updates | The "New intake needs review" DM to admins now updates in-place to show the outcome. No more stale needs-review DMs sitting in your inbox. | `[Slack][Schema v7]` |
| Mar 19 | **v0.6.0** Sidekick Training Mode | Trainee overlay: receive a training-copy DM of mentor's dispatches. Independent of availability tier. Auto-cleanup on logout/sever. | `[Slack][Schema v8]` |
| Mar 31 | **v0.7.0** Blocked Sender Management | Runtime-managed sender blocking — no code change to add. New Block Sender button on every reject log entry. `/intake blocked` commands. Three pattern types (`@domain` / `prefix@` / exact). Pulls `@idahostatesman.com` into the built-in list. Also adds forwarded-email extraction so staff-forwarded intakes show the *original* sender. | `[Slack][Schema v9][Gmail]` |
| Mar 31 | **v0.7.1** Security Hardening + PII Protection | Review cards stop showing names/phones/emails inline — everything moves behind the View Contact Details button. **30-day PII purge** of resolved intakes. Log sanitization (no PII in logs ever). File permission hardening (.env 600, secrets/ 711). | `[Slack][Gmail][Schema]` |
| Apr 6 | **v0.7.2** Nobell Cap Messaging Fix | Discovered: every nobell message said "all caps ignored" — wrong. Fixed messaging to show actual caps (8/10). *(Note: the same wording error survived in other docs until 2026-06-05 — this fix was code-side only.)* | `[Slack]` |
| Apr 8 | **v0.8.0** Channel Consolidation | Three channels → two. `#intake-log` retired. `#intake-status` gets interactive Today's Activity / This Week modals. Status board converts to Block Kit with buttons. Auto-rejected emails now stored in DB (previously only logged). | `[Slack][Schema v10]` |

**Era 2 takeaway:** The first big lesson is "what isn't visible doesn't get caught" — and the second is "PII visible by default is a liability." The system goes from black-box pipeline to glass-box dashboard, with intentional PII reveal behind a button.

---

## Era 3 — Reclassify + Refinement (Apr 16–May 12, 2026)

> **The shift:** Now that the system is visible, false positives become the next problem. The AI auto-rejects something the team thinks was a real intake — and there's no way to pull it back. This era adds the human-override loop.

| Date | Release | What changed | Touched |
|---|---|---|---|
| Apr 16 | **v0.8.1** Auto-Reject Transparency | Status board breaks out dispatched / not-intake / **auto-filtered** as separate counts (the old "9 of 10" mystery). Every auto-filter posts a real-time one-liner to `#intake-status`. *No more silent discards.* | `[Slack]` |
| Apr 17 | **v0.9.0** Reclassify from Auto-Reject | The escape hatch: "Misclassified? Send to review" button on every auto-filter post. Pulls intake from `auto_rejected` back to `pending`, re-fetches the email from Gmail, runs fresh extraction (no second AI classification), posts a review card with a warning banner. 72-hour window. **The system can now be wrong AND fixed.** | `[Slack][Gmail][Schema v11]` |
| Apr 22 | **v0.9.1** Reject + Ban Button + Unban Option | "Not Intake + Ban" button on every review card with sender-picker modal. Reclassify cards now show 🔓 Unban buttons if the sender matches a blocked pattern. Restores the block-sender UX that v0.8.0 lost when `#intake-log` retired. | `[Slack]` |
| Apr 24 | **v0.10.0** SOD + EOD Rollups | Replaces daily/weekend reports with SOD (7:45 AM) and EOD (5 PM) bookends. Fixes the accounting drift where auto-filtered intakes vanished from breakdown rows. Monday's SOD absorbs the whole weekend in one trigger. | `[Slack][Gmail]` |
| Apr 24–25 | **v0.10.1–v0.10.3** SOD/EOD Polish | Rollups now lead with the full status board content (`/intake status` style). Sunrise/sunset Unicode glyphs. Review card buttons relabeled + reordered. | `[Slack]` |
| May 7 | **v0.10.4–v0.10.5** TZ + PII-Purge Robustness | Fix: SOD/EOD pulling old PII-purged intakes into "today" via stale `updated_at`. Switch to `COALESCE(assigned_at, created_at)`. Datestamps in Mountain TZ. | `[Schema][Slack]` |
| May 11 | **v0.10.6** TZ + UX Consolidation + Universal Reclassify | Big consolidation. Container TZ → America/Boise. Morning sequence restructured (SOD before morning batch, not after). Activity modal now shows Reclassify for *any* terminal status (dispatched / rejected / kept / auto_rejected) within a 67h window, not just auto-reject. **The reclassify loop becomes universal.** | `[Slack][Schema v12]` |
| May 11 | **v0.10.7** Activity-Modal Hotfix | Detail view was crashing on non-auto-rejected intakes — fixed. | `[Slack]` |
| May 11 | **v0.10.8** Housekeeping Flag Persistence | SOD / morning-batch / EOD flags move from in-memory to `system_state` table — container restarts during business hours no longer re-fire them. EOD retirement: 5pm trigger becomes a final status-board refresh + unlabeled-email DM (no more channel post). | `[Schema][Slack]` |
| May 12 | **v0.11.0** Daily Channel Wipe Pattern | `#intake-status` wiped clean each morning before the SOD post → guaranteed clean start every day. | `[Slack]` |
| May 12 | **v0.11.1** Dated Header on Status Board | Tiny one — status board grows a dated header so you can tell at a glance which day's data you're looking at. | `[Slack]` |

**Era 3 takeaway:** The reclassify loop is the human-AI partnership story. The AI is allowed to be wrong because a human can pull anything back. Combined with PII protection and 30-day purge from Era 2, this is when the system becomes operationally trustworthy.

---

## Era 4 — Reliability & Forensics (May 13–Jun 5, 2026)

> **The shift:** Now the system gets stressed — by real incidents, by surprise SDK upgrades, by silent failure modes that only surface when someone happens to look. This era is hardening.

| Date | Release | What changed | Touched |
|---|---|---|---|
| May 13 | **v0.11.2** Today/Week Counter Bugfix | Fixed: morning-batch dispatches of overnight-queued intakes were counting for the day the email *arrived*, not the day they *dispatched*. Switch to `COALESCE(assigned_at, created_at)`. | `[Schema][Slack]` |
| May 19 | **v0.11.3** Diagnostic Rotation Logging | Status-board render and dispatch path both call `get_next_in_rotation_with_capacity` — they should agree. Now both log structured "rotation_decision" lines so any disagreement can be diagnosed after the fact. | `[Slack]` |
| Jun 3 | **v0.11.4** Forwarded Email Sender Name | Email forwards to staff were showing the bot's account name. Now use the extracted parent name via `formataddr()` (header-injection safe). | `[Gmail]` |
| Jun 3 | **v0.11.5–v0.11.6–v0.11.7** FormAssembly Name Chain | Intake 408 (form submission) was extracting `contact_name = "IPUL Intakes"` — the LLM was hallucinating from form header text. **Three-release chain**: v0.11.5 added deterministic First+Last regex on form bodies. v0.11.6 hotfix when the override was wired into LLM-success only and Gemini was failing on HTML. v0.11.7 root cause — strip HTML *before* the LLM extraction, fixing all fields not just contact_name. | `[Gemini][Gmail]` |
| Jun 3 | **v0.11.8** "No Black Box Intakes" Reversal | v0.10.6 had stripped per-event channel posts for the three silent paths (auto-rejected, off-hours queued, in-hours auto-dispatched) in favor of the activity modal. Bill caught a Kristy auto-dispatch with zero channel feedback and reversed the call: **every numbered intake must be visible in `#intake-review`**. | `[Slack]` |
| Jun 3 | DNS Pin (no version bump) | Container went DNS-blind for ~23 hours after the office cutover — inherited Tailscale stub DNS at create time. Fix: pin `dns: [8.8.8.8, 1.1.1.1]` in compose. Recreate-not-restart rule documented. | `[Docker]` |
| Jun 4 | **v0.11.9** Business Day Start → 8:30 AM | Single constant change. `BUSINESS_START = time(7, 45)` → `time(8, 30)`. Four behaviors shift together: SOD post, morning batch, business-hours gate, nobody-logged-in alert window. | `[Slack][Gmail]` |
| Jun 4 | **v0.11.10–v0.11.11** Review Button on Auto-Events | Per-event channel posts (v0.11.8) had been plain text. Now every one gets a Review button. v0.11.10 wired to the rich activity-detail handler — but `views_push` raced trigger_ids when fired from a channel post. v0.11.11 hotfix swaps to `intake_details` (label "Details" — what staff already recognize). | `[Slack]` |
| Jun 4 | **v0.11.12** Fail-Safe Defenses (Intake 417) | **The system's worst-failure-mode moment.** A real parent's voicemail seeking help with parental alienation arrived as HTML-only via Intermedia Cloud PBX. The `google-genai` SDK had silently jumped 1.x → 2.8.0 during the cutover rebuilds, and Gemini Flash *confidently* (confidence 1.0) returned NOT_INTAKE with reasoning "does not provide a transcription." Silent auto-reject — no Salesforce, no DM, no admin visibility. Bill caught it manually. Three layered fixes: (1) strip HTML before LLM classification, (2) IPUL voicemail guardrail (NOT_INTAKE → UNCERTAIN for `voicemail@intermedia.com`), (3) pin `google-genai<2.0.0`. **The 30-day PII purge plus the reclassify loop meant intake 417 could be recovered.** | `[Gemini][Gmail][Slack]` |
| Jun 5 | **v0.11.13** Reliability Hardening | Code review on top of v0.11.12 surfaced three more silent-loss paths. Schema v12→v13 adds `surfaced_at` + `surface_attempts`. New reconciler in housekeeping retries any pending intake whose review-card post never landed (Slack outage). List-Unsubscribe header check replaces the bare `unsubscribe` body regex (humans typing the word stop hard-rejecting). Voicemail pre-filter bypass. Per-email try/except in poll loop. Owner DM at 3rd failure crossover. | `[Schema v13][Slack][Gmail][Gemini]` |

**Era 4 takeaway:** This is the era of *finding what you didn't know you didn't know.* The intake 417 incident is the system's defining "what does success look like?" moment — the rule that came out of it is "the worst failure is a real intake never reaching a human. Bias every fix toward route-to-review over drop." Everything since 417 is built on that principle.

---

## Cross-cutting threads

A few storytelling beats that span eras and might land well in the presentation:

**The "permanent free tier" trap** (v0.2.1). AI Studio keys read like real production credentials but are quota-locked forever. Took moving everything under one GCP project to fix. *Lesson Bill verbalized: "AI Studio keys are permanently free tier — always create production keys in GCP Console."*

**The silent forwarding bug that ran for days** (v0.5.0). Every email forward had been silently failing — try/except caught the NameError but the `email_forwarded` flag was never set, so no one knew. Found only because the next round of feature work started exercising that path. *Lesson: try/except + log isn't enough; the success flag needs to be observable.*

**The "all caps ignored" wording bug that lived for two months** (v0.7.2 → v0.11.13). v0.7.2 fixed the in-Slack messaging in April. The same wrong wording survived in five places (Staff Guide, Admin Guide, Troubleshooting, Architecture.md, Data Flow.md, `commands.py` help text) until Bill caught it again on 2026-06-05 reading the regenerated docs. *Lesson: code and docs drift independently; docs need their own audit cadence.*

**The reclassify ratchet** (v0.9.0 → v0.10.6 → v0.11.12). Started as auto-reject only (v0.9.0). Generalized to *any* terminal status (v0.10.6). Combined with the voicemail guardrail (v0.11.12), gave the system its central operating principle: the AI is allowed to be wrong because the human override is always one click away.

**The cutover-and-discover cascade** (early June). Move to the office machine, container immediately goes DNS-blind for 23 hours (Tailscale stub DNS), then a real parent's voicemail gets auto-rejected (SDK major-version surprise), then code review on top of that finds three more silent-loss paths. **Three weeks of accumulated friction in five days.** Net effect: the system came out the other side of the cutover materially harder to fail silently than it was going in.

---

## Suggested narrative arc for the deck

1. **Where it started** (one slide) — what Bill brought to the table: Gmail × 2, Salesforce, Slack, Intermedia, FormAssembly. Plus the "Claude on the box" maintenance loop. No glue between any of it.
2. **The build** (Era 1) — 4 days of foundation work, then live.
3. **The visibility lesson** (Era 2) — silent forwarding bug as the case study. "If we can't see it, we can't trust it."
4. **The reclassify loop** (Era 3) — the AI is allowed to be wrong because a human can pull anything back. Combined with PII purge, this is when ops trust formed.
5. **Intake 417** (Era 4) — the moment that defined the rule. *"The worst failure is a real intake never reaching a human."* All subsequent fixes ride that rail.
6. **What's there today** — the inventory list. ~6 active integrations + 3 supporting surfaces, 545 tests, ~3 months from scaffolding to a system handling real production traffic.
