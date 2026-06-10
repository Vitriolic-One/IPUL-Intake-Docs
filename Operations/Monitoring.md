# Monitoring — IPUL Intake System

> Logs, alerts, and health checks.

## Log Locations

| Log | Location | Purpose |
|-----|----------|---------|
| Application log | `/app/logs/intake.log` (in container) | Structured JSON log of all operations |
| Docker logs | `docker compose logs -f` | Container stdout/stderr |
| `#intake-status` activity modals | Slack | Browsable audit trail (click "Today's Activity" or "This Week") |

## Alerts

The system sends Slack alerts for:
- **Container down** — No poll activity for 10+ minutes
- **API errors** — Gmail, Slack, FormAssembly, or LLM failures
- **Dispatch failures** — Any step of the dispatch pipeline fails
- **Classification anomalies** — Unusual patterns (e.g., 0 intakes in a day when normally there are 5+)

Alerts go to the owner via Slack DM.

## Health Check

Run `/intake status` in Slack to verify the system is responsive.

## What to Watch For

- **Classification accuracy dropping** — Review corrections in the activity modals on `#intake-status`
- **Dispatch partial failures** — FormAssembly submitted but email not forwarded (or vice versa)
- **Staff forgetting to check in** — Daily reminder helps, but watch for gaps
- **Database growth** — SQLite file size (should be minimal at this volume)
