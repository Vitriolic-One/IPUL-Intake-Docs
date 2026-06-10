# Database Schema — IPUL Intake System

> All tables, fields, and relationships. Schema version: **12** (last-verified 2026-05-19 live against `SELECT version FROM schema_version ORDER BY version DESC LIMIT 1` + `SCHEMA_VERSION` constant in `src/db/models.py:19`).

## Technology

SQLite — file-based, zero maintenance, perfect for this volume (5-15 intakes/day).

Database file lives at `/app/data/intake.db` inside the container (Docker bind mount to `data/` on host).

## ⚠️ Critical: Timestamp Convention

**ALL `TEXT` timestamp columns in this database are stored in UTC.** SQLite default is UTC; this codebase preserves that.

To get Boise-local dates/times in queries, **cast via `'localtime'`**:

```sql
-- WRONG (compares UTC date to local "today"):
WHERE date(assigned_at) = date('now')

-- RIGHT (both sides in Boise local time):
WHERE date(assigned_at, 'localtime') = date('now', 'localtime')
```

This was the root cause of the v0.11.2 bug (Today/Week dispatched counter querying `created_at` without `'localtime'`).

**Implication when interpreting raw values:**
- `Kristy last_assigned_at = 2026-05-19 13:46:44` (raw value) = **07:46:44 MDT** (subtract 6 hours during MDT, 7 during MST)
- When debugging by eye, ALWAYS run `SELECT datetime(<col>, 'localtime') FROM ...` to see local time
- A `date(<col>, 'localtime') = date('now', 'localtime')` filter gives "Boise-today" rollover behavior

**Lesson learned 2026-05-19:** A diagnostic session spent ~20 min inventing a "denormalization desync bug" before realizing raw timestamps were being read as local-time instead of UTC. The bug didn't exist. Pattern: when timestamps look "off by 6 hours" from expected, suspect UTC misread before suspecting code bug.

## Schema Migrations

The database uses a version-tracked migration system. On startup, `init_database()` checks the current schema version and applies any pending migrations automatically.

| Version | Description |
|---------|-------------|
| 1 | Initial schema — binary `is_available` flag |
| 2 | 4-tier availability system (`available`, `overflow`, `nobell`, `unavailable`) |
| 3 | Three-layer staffing — added `is_logged_in` column for shift tracking |
| 4 | Lurker tier — rebuilt staff table to expand availability CHECK constraint |
| 5 | Salesforce User ID data migration — populates existing staff SF IDs |
| 6 | Intakes status CHECK expansion — adds `kept` and `test` statuses |
| 7 | Admin DM refs — adds `admin_dm_refs` column to intakes for tracking notification DMs |
| 8 | Sidekick — adds `sidekick_of` column to staff for training/shadow pairings |
| 9 | Blocked senders — adds `blocked_senders` table for runtime-managed sender filtering |
| 10 | Auto-rejected status — rebuilds intakes table to add `auto_rejected` to status CHECK |
| 11 | Reclassify from auto-reject — adds `auto_reject_slack_ts` column to intakes for in-place edit of the #intake-status auto-filter post |
| 12 | Review history JSON + assignment DM tracking — adds `review_history` (JSON array of action labels like `["auto_approve", "morning_batch", "reclassify_revisit", "approve"]` showing the full state-transition trail) and `assignment_dm_ts` (Slack ts of the assignment DM to staff, for in-place updates) on intakes |

## Tables

### `schema_version`
Tracks database schema version for migrations.

| Column | Type | Notes |
|--------|------|-------|
| version | INTEGER | Schema version number |
| applied_at | TEXT | ISO datetime |

### `processed_emails`
Prevents duplicate processing of the same Gmail message.

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment PK |
| gmail_account | TEXT | Which inbox it came from |
| message_id | TEXT | Gmail message ID (unique) |
| received_at | TEXT | When email was received |
| processed_at | TEXT | When we processed it |
| classification | TEXT | INTAKE / NOT_INTAKE / UNCERTAIN |
| was_intake | INTEGER | Boolean — was it actually an intake? |

### `staff`
Intake team roster, availability tiers, and role management.

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment PK |
| slack_user_id | TEXT | Slack user ID (unique) |
| display_name | TEXT | Human-readable name |
| email | TEXT | Email address |
| salesforce_user_id | TEXT | For Salesforce task assignment |
| role | TEXT | `owner` / `admin` / `staff` |
| is_available | INTEGER | **Deprecated** — legacy flag, synced by `set_availability()` |
| availability | TEXT | `available` / `overflow` / `nobell` / `unavailable` / `lurker` (v2+v4) |
| is_logged_in | INTEGER | Boolean — on shift? (v3) |
| is_active | INTEGER | Boolean — false = severed |
| unavailable_until | TEXT | ISO datetime for auto-return |
| rotation_position | INTEGER | Order in the round-robin |
| last_assigned_at | TEXT | Last time they got an intake |
| assignment_count_today | INTEGER | Daily counter (resets at midnight Mountain) |
| assignment_count_total | INTEGER | Lifetime counter |
| hired_at | TEXT | When added to rotation |
| retired_at | TEXT | When severed (null = active) |
| created_at | TEXT | Auto-set on insert |
| updated_at | TEXT | Auto-set on insert |

**Indexes:** `idx_staff_slack_id`, `idx_staff_active` (is_active + is_available), `idx_staff_availability` (is_active + availability), `idx_staff_logged_in` (is_active + is_logged_in)

### `intakes`
Record of every processed intake.

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment PK |
| email_message_id | TEXT | Links to processed_emails |
| source_type | TEXT | website_form / voicemail / email |
| extracted_data | TEXT | JSON blob of all extracted fields |
| classification_confidence | REAL | AI confidence score |
| assigned_to_staff_id | INTEGER | FK to staff table |
| assigned_at | TEXT | When assignment happened |
| salesforce_submitted | INTEGER | Boolean |
| email_forwarded | INTEGER | Boolean |
| slack_dm_sent | INTEGER | Boolean |
| status | TEXT | pending / approved / dispatched / rejected / error / kept / test / auto_rejected |
| reviewed_by | TEXT | Slack user ID of reviewer |
| review_action | TEXT | approve / edit / reject / keep / direct_assign / test / auto_reject / auto_dispatch / reclassify_revisit |
| admin_dm_refs | TEXT | JSON array of DM message refs for admin notification updates |
| auto_reject_slack_ts | TEXT | Slack message ts of the #intake-status auto-filter post (used for in-place edit when reclassified) |
| review_history | TEXT | JSON array of action labels showing full state-transition trail (v12). Example: `["auto_approve","morning_batch","reclassify_revisit","approve"]` for an intake auto-approved overnight, dispatched in morning batch, rolled back to queue, then re-approved. Each entry appended in order. Useful for "how did this intake get here?" diagnostics. |
| assignment_dm_ts | TEXT | Slack ts of the assignment DM sent to staff (v12). Lets the dispatch flow update the DM in-place when reassigning. |
| created_at | TEXT | Auto-set on insert. UTC. |
| updated_at | TEXT | Auto-set on insert; also bumped on subsequent state changes. UTC. |

### `classification_log`
AI accuracy tracking for prompt improvement.

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment PK |
| email_message_id | TEXT | Which email |
| ai_classification | TEXT | What the AI said |
| ai_confidence | REAL | How confident |
| ai_reasoning | TEXT | AI's explanation |
| human_correction | TEXT | What the human said (null = AI was right) |
| prompt_version | TEXT | Which prompt version was used |
| llm_provider | TEXT | Which LLM provider |
| llm_model | TEXT | Which model |
| created_at | TEXT | Auto-set on insert |

### `admin_audit_log`
Every admin action, for accountability.

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment PK |
| action | TEXT | promote / demote / recruit / sever / transfer_ownership / etc. |
| performed_by | TEXT | Slack user ID |
| target_user | TEXT | Slack user ID of affected user |
| details | TEXT | JSON with additional context |
| created_at | TEXT | Auto-set on insert |

### `blocked_senders`
Runtime-managed sender blocking (v9). Admins can block junk sender patterns via Slack without code changes.

| Column | Type | Notes |
|--------|------|-------|
| id | INTEGER | Auto-increment PK |
| pattern | TEXT | Domain (`@domain.com`), prefix (`newsletter@`), or exact match. UNIQUE. |
| description | TEXT | Optional human note |
| added_by | TEXT | Slack user ID of admin who blocked |
| created_at | TEXT | Auto-set on insert |

### `system_state`
Key-value store for persistent system state across restarts.

| Column | Type | Notes |
|--------|------|-------|
| key | TEXT | Primary key |
| value | TEXT | State value |
| updated_at | TEXT | Auto-updated on upsert |

## Capacity Constants

Defined in `src/db/models.py`:

| Constant | Value | Purpose |
|----------|-------|---------|
| `SCHEMA_VERSION` | 12 | Current schema version (last-verified 2026-05-19) |
| `SOFT_CAP` | 6 | Skip this person, try next in rotation (Available tier) |
| `HARD_CAP` | 8 | Person is done for the day (Available tier) |
| `NOBELL_SOFT_CAP` | (varies, check code) | Nobell-tier soft cap |
| `NOBELL_HARD_CAP` | (varies, check code) | Nobell-tier hard cap |

## Schema Source

Full SQL: `src/db/models.py`

## Related

- [[Rotation Logic]] — how the dispatcher picks the next staff member, two-phase cascade, status-board arrow semantics
- `src/db/queries.py` — all SQL queries; the `_ROTATION_ORDER` constant defines the fairness sort
- `src/slack_bot/commands.py:_format_rotation_status` — status board rendering logic
- `src/slack_bot/commands.py:_format_staff_line` — per-staff line + arrow indicator rendering
