# Architecture — IPUL Intake Dispatch System

> System overview, components, and design principles.

## System Diagram

```
Gmail (2 accounts) → Poller → Classifier → Slack Review → Dispatcher
                                                              ↓
                                              Email Forward → Staff
                                              Slack DM → Staff (capacity alerts)
                                              SQLite DB → Audit trail
                                              #intake-status → Activity modals
```

## Components

| Component | What it does | Code location |
|-----------|-------------|--------------|
| **Gmail Poller** | Monitors 2 inboxes for new messages | `src/gmail/poller.py` |
| **Gmail Actions** | Mark as read, forward emails | `src/gmail/actions.py` |
| **Classifier** | Determines if an email is an intake (rule-based + AI) | `src/classifier/classify.py` |
| **Extractor** | Pulls structured data from intakes | `src/classifier/extract.py` |
| **Voicemail Parser** | Extracts caller/phone/transcript from Intermedia PBX emails | `src/classifier/voicemail.py` |
| **Prompt Templates** | All AI prompts in one auditable file | `src/classifier/prompts.py` |
| **Slack Bot** | Commands, review flow, notifications | `src/slack_bot/app.py` |
| **Slash Commands** | `/intake` command router and handlers | `src/slack_bot/commands.py` |
| **Review Builder** | Constructs Slack Block Kit review cards | `src/slack_bot/review.py` |
| **Capacity Engine** | 5-phase tiered rotation with daily caps | `src/db/queries.py` |
| **Database** | SQLite for state, history, audit | `src/db/models.py`, `src/db/queries.py` |
| **Config** | All env vars loaded in one place | `src/config.py` |
| **Entry Point** | Poll loop, morning batch, daily reset | `src/main.py` |

## Design Principles

1. **Human in the loop (where needed)** — `parents@` emails require explicit Slack approval. `intakes@` emails auto-dispatch (they're known intakes), but replies still go through review
2. **Non-destructive** — Gmail is read-only (mark as read + forward only). Manual fallback always available
3. **Portable** — Docker + .env. Same image runs on dev or production
4. **Auditable** — All SQL in one file, all prompts in one file, all actions stored in the database audit trail and browsable via activity modals on `#intake-status`
5. **Provider-agnostic** — LLM layer works with OpenAI, Anthropic, Google Gemini, or others
6. **Capacity-aware** — Tiered availability with soft/hard caps prevents staff overload

## Email Classification

| Inbox | Method | Notes |
|-------|--------|-------|
| `intakes@` | Rule-based + auto-dispatch | All emails are intakes (no AI needed). Non-replies auto-dispatch; replies go to review |
| `parents@` | AI-classified | Uses LLM to distinguish intakes from general correspondence |
| Both | Bounce filter | mailer-daemon, postmaster, noreply@google auto-skipped |

## Capacity Tiers

| Tier | Role | Cap behavior |
|------|------|-------------|
| Available | Primary rotation | Soft cap (6) → skip; Hard cap (8) → done |
| Overflow | Backup pool | Same caps, only activated when Available staff are full |
| No Bell | Heavier load | Higher caps (soft 8 / hard 10 vs the normal 6 / 8); DMs unchanged |
| Unavailable | Out of rotation | Completely skipped |

## Dispatch Hours

Assignment operates **M-F 8:30 AM – 5 PM Mountain time** (set in v0.11.9; was 7:45 AM previously). Outside those hours, emails are still polled and review cards post to Slack, but approved intakes queue for the **8:30 AM morning batch**.

Note: the *code* function is named `is_business_hours()` for historical reasons. User-facing terminology is "dispatch hours" — IPUL's actual business hours for outbound calls are 9 AM – 5 PM Mountain (a different window, narrower than the dispatch window). If the function is ever renamed, `is_dispatch_hours()` is the preferred name.

## External Dependencies

| Service | Used for | Cost |
|---------|----------|------|
| Gmail API | Reading email, forwarding | Free (service account) |
| Slack API | Bot, commands, notifications, review flow | Free |
| LLM API | Classification + extraction (parents@ inbox) | Per-use pricing |
