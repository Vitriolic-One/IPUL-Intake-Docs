# Rotation Logic — IPUL Intake System

> How the dispatcher picks the next staff member, the two-phase capacity cascade, status-board "arrow" semantics, and the denormalized fields that drive it all. Last-verified 2026-05-19.

## TL;DR

When the dispatcher needs to assign an intake, it calls `get_next_in_rotation()` in `src/db/queries.py`. That function returns the single staff row most-eligible right now, using a **fairness-preserving sort key** across a **two-phase capacity cascade**.

```
Sort key (ascending — first match wins):
  1. assignment_count_today      (fewest assignments today first)
  2. last_assigned_at            (longest-idle first, NULLs treated as empty string = first)
  3. rotation_position           (tiebreak by admin-set order)
```

The status board (`#intake-status`) renders an `:arrow_right:` next to whichever staff row `get_next_in_rotation()` returns AT BOARD RENDER TIME. Board re-renders on any `STATUS_CHANGING_COMMAND`.

## Eligibility — Four-Layer Staffing Model

A staff row is eligible for dispatch when ALL four dimensions allow:

1. **Roster** (`is_active = 1`) — admin manages via `/intake recruit` / `/intake sever`
2. **Shift** (`is_logged_in = 1`) — self via `/intake login` / `/intake logout`
3. **Availability tier** (`availability` NOT IN `('unavailable', 'lurker')`) — self via `/intake in/out/overflow/nobell`, admin via `/intake lurk @other`
4. **Sidekick overlay** — orthogonal; sidekicks receive shadow-copies but aren't part of dispatch eligibility per se

The minimal eligible state is `is_active=1 AND is_logged_in=1 AND availability IN ('available', 'nobell', 'overflow')`.

## Two-Phase Cascade

`get_next_in_rotation_with_capacity()` in `src/db/queries.py` runs in two phases.

### Phase 1 — Primary Pool

Pool: `availability IN ('available', 'nobell')` AND under their respective **soft caps**.

```sql
SELECT * FROM staff
WHERE is_active = 1 AND is_logged_in = 1
      AND availability IN ('available', 'nobell')
      AND assignment_count_today < CASE
          WHEN availability = 'nobell' THEN NOBELL_SOFT_CAP
          ELSE SOFT_CAP
      END
ORDER BY (the sort key above)
LIMIT 1
```

If a row is returned, dispatch goes to that person. Phase 2 doesn't run.

**Caps (from `src/db/models.py`):**
- `SOFT_CAP` = 6 (Available tier)
- `HARD_CAP` = 8 (Available tier)
- `NOBELL_SOFT_CAP`, `NOBELL_HARD_CAP` — separate constants, check current values

### Phase 2 — Merged Pool

Only reached when Phase 1 returns nothing (primary pool empty or all over soft caps).

Pool: `availability IN ('available', 'nobell', 'overflow')` AND under their respective **hard caps**. All three tiers compete in one round-robin sort:

```sql
SELECT * FROM staff
WHERE is_active = 1 AND is_logged_in = 1
      AND availability IN ('available', 'nobell', 'overflow')
      AND assignment_count_today < CASE
          WHEN availability = 'nobell' THEN NOBELL_HARD_CAP
          WHEN availability = 'overflow' THEN HARD_CAP
          ELSE HARD_CAP
      END
ORDER BY (the sort key above)
LIMIT 1
```

**Key property:** Overflow tier is NOT used until primary is at soft-cap capacity. But once activated, ALL three tiers compete equally by the fairness sort. There's no "primary first then overflow" tier-respect in Phase 2 — everyone left under hard cap is in the merged pool.

### Phase 3 — All Capped

No assignable staff. The intake stays in queue.

## The Fairness Sort Key

```python
_ROTATION_ORDER = """ORDER BY assignment_count_today ASC,
       CASE WHEN last_assigned_at IS NULL THEN '' ELSE last_assigned_at END ASC,
       rotation_position ASC"""
```

**Read the key as priority order:**

1. **Fewest assignments today first.** Resets at midnight Mountain (per the `'localtime'` cast). Someone with 0 today beats someone with 3.
2. **Longest-idle first** (using `last_assigned_at`). NULL is treated as empty string = sorts first (so a never-assigned new hire goes first within their count_today bracket).
3. **Lowest rotation_position first.** Admin-set tiebreak; rarely matters because count + last_assigned diverge fast.

**Why this preserves fairness across days:**

Without the `last_assigned_at` secondary sort, every day's rotation would always start over at `rotation_position` 1. With it, the day's first assignment goes to whoever has been idle LONGEST since their last assignment — so someone who got 8 yesterday and is at 0 today doesn't immediately get the first assignment; they're at the back of the queue until the people who didn't get any yesterday have gotten one today.

## Status Board Arrow

`src/slack_bot/commands.py:_format_staff_line` line 214:

```python
pointer = ":arrow_right: " if (next_up and s["slack_user_id"] == next_up["slack_user_id"]) else "    "
```

- `next_up = queries.get_next_in_rotation(conn)` — fetched ONCE at board render time
- The arrow appears next to whichever single staff row matches `next_up.slack_user_id`
- One arrow per board; can land in either Primary Rotation section or Overflow Pool section depending on which phase produced the pick
- NULL `next_up` (Phase 3 — all capped) → no arrow on any line

**Critical:** The arrow is a SNAPSHOT at board render time, not a live indicator. Subsequent state changes do NOT update the arrow until the board re-renders (which happens on `STATUS_CHANGING_COMMAND` execution or daily SOD repost).

## STATUS_CHANGING_COMMANDS — Triggers a board refresh

Defined as a set in `src/slack_bot/app.py`. Per the CLAUDE-rules-ipul allowlist rule, any new `/intake` subcommand that changes staffing state (availability, shift, roster, sidekick) MUST be added to this set so the board refresh fires after the command runs.

When a `STATUS_CHANGING_COMMAND` executes:
1. The state change writes to the DB
2. The board re-renders via `_format_rotation_status()` and chat_updates the pinned message (pre-v0.11.0) OR posts a fresh dated post if first-of-day (v0.11.0+)

## Denormalized Fields on `staff`

These are the fields the rotation sort reads. They're maintained by the dispatcher on each assignment:

| Field | Updated by | Reset by |
|---|---|---|
| `assignment_count_today` | Incremented on dispatch | Midnight Mountain rollover |
| `assignment_count_total` | Incremented on dispatch | Never (lifetime counter) |
| `last_assigned_at` | Set to `datetime('now')` UTC on dispatch | Never (always reflects most recent) |
| `rotation_position` | Admin-set; rarely changes | Admin-set |

**Important:** If an intake is rolled back (`reclassify_revisit` action) AFTER being dispatched, the staff fields are NOT decremented. The original "you got this intake" event still counted, and the rollback is a separate action that creates a NEW dispatch downstream. So a staff member who got an intake then had it rolled back will still show `count_today=1` even though they no longer have that intake in their queue.

**See also:** [[Database Schema]] — full column list + UTC timestamp convention.

## Diagnostic Logging (v0.11.3+)

Every call to `get_next_in_rotation_with_capacity` (and its `get_next_in_rotation` wrapper) emits a structured INFO log of its decision and the eligible pool that produced it. Use this to verify that the board's arrow and the dispatcher's selection saw the same input state.

### Log format

```
rotation_decision: caller=<X> phase=<primary|merged|none> next_up=<name/slack_id> primary_pool_size=N merged_pool_size=M
rotation_eligible[primary]: <name> avail=<...> logged_in=<...> count_today=<...> last_assigned_at=<...> pos=<...> slack=<...>
rotation_eligible[primary]: ...   (one per Phase-1 candidate, in sort order)
rotation_eligible[merged]: <name> avail=<...> ...   (only when Phase 2 reached)
```

The eligible-pool lines list every staff member in the same order the SQL ORDER BY returned them. The top eligible line is the row that gets selected.

### Known callers (the `caller=` value)

| caller | Where it's emitted from |
|---|---|
| `board_render` | `_format_rotation_status` in `src/slack_bot/commands.py` — runs on every `STATUS_CHANGING_COMMAND` (login, logout, in, out, overflow, nobell, lurk, sidekick, unsidekick, recruit, sever, reorder, promote, demote, transfer-ownership) and on the daily SOD board post |
| `dispatch:approve` | `dispatch_intake` invoked from the Slack approve handler |
| `dispatch:edit` | `dispatch_intake` invoked from the Slack edit-approve handler |
| `dispatch:direct_assign` | `dispatch_intake` invoked from admin's direct-assign action |
| `dispatch:morning_batch` | `dispatch_intake` invoked from the SOD morning batch flow |
| `unknown` | A call site that forgot to pass `caller=` — surfaces as an unidentified source so it can be fixed |

### Grep recipes

```bash
# All rotation decisions in the last hour
docker logs --since 1h ipul-intake 2>&1 | grep rotation_decision

# Compare board-render vs dispatch decisions  
docker logs ipul-intake 2>&1 | grep "caller=board_render"
docker logs ipul-intake 2>&1 | grep "caller=dispatch:"

# Full state at a specific decision (decision line + ~20 lines of context)
docker logs ipul-intake 2>&1 | grep -A20 "rotation_decision: caller=dispatch:approve"

# Find decisions where next_up was a specific person
docker logs ipul-intake 2>&1 | grep "rotation_decision:" | grep "next_up=Sarah"
```

### Interpreting two-call disagreement

When the board's arrow disagrees with the dispatcher's selection (the 2026-05-19 pattern):

1. **Find both `rotation_decision:` lines** — one with `caller=board_render`, one with `caller=dispatch:<action>`. Note their timestamps (close in time = suspicious for state change).
2. **Compare their `rotation_eligible[*]` lines.**
   - **Same staff in pool with same sort-key values** → same input state, different output. This is a real bug — either in `get_next_in_rotation_with_capacity` or in how the result is consumed. File it.
   - **Different staff in pool, or different sort-key values** → state changed between the two calls. Identify what changed (login/logout/availability/dispatch) by walking the staff `updated_at` deltas or the audit log around that window. Not a bug; just snapshot staleness.
3. **Confirm via the `next_up=` value on each decision line.** If they're the same, the disagreement was downstream (in card rendering or in the dispatch handler's logic AFTER getting next_up). If different, the function itself returned different rows.

## Anomalies & Open Questions

### OPEN (2026-05-19): Morning board "arrow on Melissa" when dispatch went to Sarah

**Symptom:** On 2026-05-19 at ~09:00 MDT, the morning `#intake-status` board showed `:arrow_right:` next to Melissa in the Overflow Pool section. Shortly after, at 09:07 MDT, Bill rolled intake #330 back to the queue and re-approved it — the dispatcher assigned it to Sarah, not Melissa.

**State at the moment of viewing the board (post `/intake out @kristy`):**
- Bill: lurker (excluded)
- Kristy: unavailable, count_today=1 (excluded)
- Melissa: overflow, count_today=0, last_assigned_at=2026-04-15 UTC
- Allison: overflow, count_today=0, last_assigned_at=2026-05-12 UTC
- **Sarah: overflow, count_today=0, last_assigned_at=2026-03-30 UTC**

**Expected per the sort key:** Phase 1 empty (no one in available/nobell). Phase 2 picks longest-idle overflow → Sarah (2026-03-30 oldest). Arrow should be on Sarah.

**Actually observed by Bill on the board:** Arrow on Melissa.
**Actually dispatched at 09:07:** Sarah (matches expected).

So the dispatcher and the board disagreed. The dispatcher was correct. The board displayed an arrow that didn't match what the algorithm would have picked at that moment.

**Hypotheses (untested):**
1. Board was rendered with stale `staff` row data (transaction isolation or cache issue between `get_all_active_staff()` and `get_next_in_rotation()` within `_format_rotation_status`).
2. `STATUS_CHANGING_COMMANDS` doesn't include `/intake out @other` (only `/intake out` for self), so the board didn't refresh after Bill's command. The board Bill saw was an EARLIER render (e.g., SOD post at 07:45 MDT) showing pre-state.
3. Subtle bug in `_format_staff_line` arrow logic that doesn't match the documentation here.

**Reproduce attempt:** Reconstruct staff state as it was at ~07:45 MDT (SOD render time) — BEFORE morning batch, BEFORE Bill's `/intake out @kristy`. At that moment Kristy was nobell+count=0; primary pool was just Kristy; `get_next_in_rotation()` would return Kristy. Arrow should have been on Kristy. NOT Melissa either.

So neither "stale snapshot" nor "current state" explains arrow on Melissa. Genuine open question.

**Next investigation steps:**
- Check if `STATUS_CHANGING_COMMANDS` includes admin-target variants of `/intake out @other`
- Trace `_format_staff_line` end-to-end with a synthetic state matching the 09:00 MDT moment
- Check Slack message history for the actual morning-board post timing
- Consider that Bill may have misread Melissa for Sarah (possible but unlikely given his clear assertion)

### Lesson learned 2026-05-19: Denormalization correctness

A diagnostic session on this anomaly invented a false bug — "Kristy's `last_assigned_at` is desynced from her assignments table" — because raw timestamps were read as local time when they're actually UTC. After interpreting correctly:
- Kristy `last_assigned_at = 2026-05-19 13:46:44 UTC` = **07:46:44 MDT** (matches morning batch time)
- Sarah `assigned_at = 2026-05-19 15:07:08 UTC` = **09:07:08 MDT** (matches reassignment time)

Denormalization was correct all along. The lesson: when investigating dispatch anomalies, always cast timestamps via `'localtime'` before reasoning from them. See [[Database Schema]] Timestamp Convention.

## Related

- [[Database Schema]] — full schema with UTC timestamp convention
- [[Architecture]] — module boundaries
- [[Data Flow]] — pipeline-level view
- `src/db/queries.py` — `get_next_in_rotation`, `get_next_in_rotation_with_capacity`, `_ROTATION_ORDER`
- `src/slack_bot/commands.py` — `_format_rotation_status`, `_format_staff_line`
- `src/slack_bot/app.py` — `STATUS_CHANGING_COMMANDS` set
- `Operations/Deployment.md` — `scripts/deploy.sh` flow
