# Moments of Friction — IPUL Intake System

> Presentation prep: deeper dives on the incidents the system met along the way. Each entry is a slide-shaped story arc: **what happened → why it happened → what we did → what we learned**. Six incidents in chronological order.

---

## 1. The AI Studio "permanently free tier" trap

**Version:** v0.2.1 (2026-03-11) — one day after Phase 1 ship

**What happened:** First production deploy. AI classification on `parents@` was either rate-limited or returning quota errors. Email triage worked for `intakes@` (rule-based, no AI), but the AI half of the pipeline was dead on arrival.

**Why it happened:** The Gemini API key had been created in Google's AI Studio web UI. AI Studio keys *look* like normal production credentials — same format, same dashboard, same SDK call. They aren't. They're permanently locked to free-tier quotas regardless of which Google Cloud billing project they're attached to. Linking billing doesn't unlock them. You have to throw them away and make new ones in the actual GCP Console (APIs & Services → Credentials).

**What we did:** Created a fresh GCP project (`ipul-intake-system`), generated a real Console API key against it, swapped the env var. Also upgraded from the retired `gemini-2.0-flash` to `gemini-2.5-flash` while we were in there. Consolidated all GCP resources (Gmail SA + Gemini key) under one project so future credential work doesn't have to span surfaces.

**Lesson:** AI Studio keys are deceptively branded — they read like real credentials, including the cost. The rule we wrote down: *production keys always come from GCP Console, never from AI Studio, no exceptions.* This still lives in the project CLAUDE.md as a permanent note for future-Claude.

---

## 2. The silent forwarding bug that ran for days

**Version:** v0.5.0 (2026-03-16) — caught two weeks after going live

**What happened:** Every email forward to assigned staff had been silently failing since deployment. Assignments would happen — Slack DM fires, Salesforce Task gets created, intake row marked dispatched — but the *forwarded email* with the original content never landed in staff inboxes.

**Why it happened:** `dispatch_intake()` had a `NameError` — used the variable `staff_email` (didn't exist) instead of `assignee["email"]`. That alone would have crashed visibly. But the call was wrapped in `try/except: log.exception(...)` because of a separate concern about Gmail API hiccups. The exception got logged, the function returned cleanly, no one noticed. *Also:* the `email_forwarded` boolean flag in the DB row was never set, so even an after-the-fact audit query wouldn't show it as failed — it would show as "never attempted."

**What we did:** Fixed the variable name. More importantly, started looking for the systemic version of this problem. The principle the bug surfaced: **try/except + log is not enough**. The success path has to leave an observable artifact (a DB flag, a Slack post, *something* that can be checked later). Where it doesn't, silent failure is the default.

**Lesson:** This pattern keeps recurring throughout the project. The v0.11.13 reconciler is the same lesson at scale: every state-changing path has to have a way to detect "did this actually land?" — and a retry loop when it didn't. Every silent-loss path we've fixed since v0.5.0 traces its lineage back to this bug.

---

## 3. The "all caps ignored" wording bug — same fix, twice, two months apart

**Versions:** v0.7.2 (2026-04-06) and the 2026-06-05 doc sweep

**What happened:** In April, every "you're in No Bell mode" message — DMs, status displays, admin notifications — said "all caps ignored." That was inaccurate (No Bell raises caps to 8/10, doesn't eliminate them). v0.7.2 patched the four code-side messages.

**Then on 2026-06-05** — two months later — Bill was reviewing the freshly regenerated Staff Guide PDF for the v2 restructure. The tier table said *"No Bell — silent mode, intakes assigned without DM notification, higher caps (8/10)"*. Identical bug, surviving in five different doc files plus the in-Slack `/intake nobell` help text.

**Why it happened:** Code edits and docs live in different repos with different review cadences. The April fix touched `app.py` / `commands.py` — staff saw the right message in Slack. But the *docs* describing the feature drifted independently. Nobody had read the Staff Guide end-to-end since v0.7.0 introduced No Bell, so the original wrong description survived through v0.7.2's code fix and every release after.

**What we did:** Swept seven files (Staff Guide v2, Staff Quick Start, Admin Guide, Troubleshooting, Architecture.md, Data Flow.md, commands.py:533) in one pass. Wrote a unified replacement: *"Heavier load — caps raised to soft 8 / hard 10. You still receive intake DMs as normal."*

**Lesson:** Code and docs have to be audited together, on the same cadence. The v0.11.13 work added a forcing function: a code change that touches user-facing behavior also has to grep the vault for stale descriptions. *(Side effect: the same sweep also caught the v0.11.9 "8:30 AM" change had never been reflected in `Architecture.md`, which still said "7:45 AM" — another stale doc surfaced by a related grep.)*

---

## 4. The FormAssembly LLM hallucination chain — three releases to root-cause

**Versions:** v0.11.5 → v0.11.6 → v0.11.7 (2026-06-03, same day)

**What happened:** A test FormAssembly submission landed in Salesforce as `Intake_Name__c = "IPUL Intakes"` — the *system's own outbound display name*, not the actual submitter's name. The phrase appears zero times in the email body. Gemini had synthesized it from "Idaho Parents Unlimited" + form-system header text.

**The chain:**
- **v0.11.5:** Diagnosis was "LLM is hallucinating from form headers." Fix: added a deterministic `First Name + Last Name` regex parser for FormAssembly bodies, wired into the LLM-success path as an override. Bill resubmitted to verify.
- **v0.11.5 didn't fix it.** Intake 410 still landed as "IPUL Intakes." Looked again. Found that Gemini was *failing JSON parse* on the FormAssembly body (HTML markup tripped it), the call was falling through to `_fallback_extraction`, which used `email.sender` ("IPUL Intakes" — the FormAssembly mailer's display name in the From header). The v0.11.5 override never saw this path.
- **v0.11.6:** Hotfix — apply the override in the fallback path too.
- **Still felt wrong.** The actual problem was that Gemini was failing JSON parse at all. v0.11.7 root cause: when `body_text` is empty (FormAssembly is HTML-only), strip the HTML *before* sending to the LLM. Now Gemini parses successfully and *every* extracted field is accurate, not just `contact_name`.

**Lesson:** v0.11.5 and v0.11.6 were defense-in-depth on the symptom. v0.11.7 was the actual root cause. Worth keeping all three layers — defense-in-depth on a symptom that affects user-facing identity (the name on a Salesforce Task) is cheap and useful even after root cause is fixed. *This pattern of "fix the symptom, then chase upstream until the same class of bug becomes impossible" became the template for v0.11.12 and v0.11.13.*

---

## 5. The 23-hour DNS-blind incident

**Date:** 2026-06-02 12:15 → 2026-06-03 11:08 (no version bump — infra fix)

**What happened:** Right after the office cutover (moving the container from the home Dockhost to the office machine), the container went DNS-blind. No Gmail polls landed. No Slack reconnects succeeded. The container was running, the Slack bot was *connected* (existing session), but every outbound network call was failing DNS resolution. Discovered when Bill noticed two unprocessed emails in `parents@` — one from 4 AM and one from 10 AM.

**Why it happened:** When the office host first booted, Tailscale was up — it had installed a stub resolver at `127.0.0.53` pointing to its own DNS server (`100.100.100.100`). Docker captured the host's resolver settings *at container create time* and baked them into `/etc/resolv.conf` inside the container. Then Tailscale was disabled (we didn't need it on the office network), which killed the stub resolver. The container kept pointing at the dead stub. **Container restart wouldn't have fixed it** — `restart` preserves config. Only a full recreate would re-read the host's (now-corrected) resolver.

**What we did:** Pinned DNS explicitly in `docker-compose.yml`:

```yaml
dns:
  - 8.8.8.8       # Google primary
  - 1.1.1.1       # Cloudflare secondary
```

Now the container ignores whatever the host has and goes straight to public resolvers. Recreated the container (not restarted) to pick it up. Wrote down the rule: **DNS config changes require recreate, not restart.**

**Lesson:** Cutover incidents tend to surface what was implicitly load-bearing. Tailscale was "installed but dormant," which felt safe — but Docker had snapshotted its DNS config during the brief window when Tailscale *was* up. The fix is to never let the container inherit anything mutable from the host: pin everything you care about in config. *That same "pin it explicitly" instinct shows up in v0.11.12's `google-genai<2.0.0` pin: don't let dependencies drift past tested bounds.*

---

## 6. Intake 417 — the defining incident

**Version:** v0.11.12 (2026-06-04) and v0.11.13 (2026-06-05)

**What happened:** 2026-06-04, 17:18 MDT. A real parent called the IPUL phone line seeking help with a serious family situation. Intermedia Cloud PBX took the voicemail, transcribed it, and forwarded the transcript email to `parents@`. The system received it, classified it `NOT_INTAKE` at confidence **1.0**, and silently auto-rejected it.

The reasoning Gemini logged: *"does not provide a transcription."* The transcript was right there in the email body. Gemini hadn't seen it.

Bill caught it manually three hours later when he was reviewing the day's activity board and noticed the auto-reject count was off by one.

**Why it happened:** Two compounding issues.

First, the email arrived as HTML-only with no `text/plain` fallback (Intermedia's default for voicemail notifications). The classifier's prompt builder had been feeding raw HTML to Gemini when `body_text` was empty. The full transcript was embedded inside `<table>` / `<td>` cruft. To a human eye reading it, the transcript was obvious. To Gemini reading raw markup, the actual words were drowned in tags.

Second, the day's container rebuilds had been silently upgrading `google-genai` from 1.x to 2.8.0 (the `>=1.0.0` floor in `pyproject.toml` admitted the major-version bump). Bill's monitoring history corroborated: pre-cutover, similar HTML voicemails had reached him for manual review, not been confidently rejected. The behavior shift correlated exactly with the first `--build` after cutover.

**What we did:** Three layered fixes shipped together in v0.11.12:
- **Strip HTML before LLM classification** — same fix v0.11.7 had applied to extraction, now applied to the earlier classification step too.
- **IPUL voicemail guardrail** — exact-sender match on `voicemail@intermedia.com`. If Gemini returns NOT_INTAKE on this specific sender, downgrade to UNCERTAIN. Forces every IPUL voicemail to a human's eyes, no exceptions.
- **Pin `google-genai>=1.0.0,<2.0.0`** in pyproject.toml. The 1.x → 2.x major-version surprise can't recur.

Recovery for the specific intake: Bill used the v0.10.6 universal-reclassify path. `/intake activity` → row → Reclassify pulled intake 417 from `auto_rejected` back to `pending`. Gemini re-ran extraction (with the HTML-strip fix this time), extracted contact info successfully, posted a real review card. The system had been *wrong*, the *human override loop pulled the intake back*, and the *fix shipped within hours* so the same class of error couldn't recur.

**v0.11.13** then went deeper. A code review on top of v0.11.12 found three more silent-loss paths and closed them: schema v13 added `surfaced_at` + `surface_attempts` columns, a reconciler in the housekeeping loop retries any pending intake whose review card never landed in Slack, and an owner FAILSAFE DM fires at the third retry attempt.

**Lesson — the rule the system now runs on:**

> *"The worst failure is a real intake never reaching a human. Bias every fix toward 'route to review' over 'drop.'"*

That sentence is now in the v0.11.13 Change Log entry as the governing principle. Every subsequent design choice has to pass it: if a check could possibly auto-drop a real request, the check has to fail toward UNCERTAIN, not toward NOT_INTAKE.

Intake 417 also surfaced the meta-lesson about LLM-based systems: **you can't trust confidence values.** Gemini said 1.0. It was 100% confidently wrong. The right defenses aren't *better calibration* (you can't control upstream model behavior); they're *belt-and-suspenders fall-throughs* that don't depend on confidence at all. That's what the voicemail guardrail is — a sender-pattern check that bypasses the AI verdict entirely.

---

## Cross-cutting pattern

If a single arc runs through all six: **the system gets safer every time it meets reality.** Each incident left behind not just a fix but a permanent rule:

1. AI Studio key trap → *"production keys come from GCP Console"*
2. Silent forwarding bug → *"try/except + log is not enough; success has to leave an observable artifact"*
3. Nobell wording → *"code and docs audit together, on the same cadence"*
4. FormAssembly chain → *"fix the symptom for safety, chase the root cause for prevention"*
5. DNS-blind → *"never inherit mutable state from the host; pin everything you care about"*
6. Intake 417 → *"bias every fix toward 'route to review' over 'drop.'"*

Those six lines, in that order, are arguably the most condensed version of *what this system is.* Could function as a single slide.
