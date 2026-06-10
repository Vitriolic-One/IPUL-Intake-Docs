# Deployment — IPUL Intake System

> How to deploy, update, and move between environments.

## Prerequisites

- Docker and Docker Compose installed
- Git access to the code repository
- `.env` file configured (see `.env.example`)
- Gmail service account JSON in `secrets/` directory

## First Deployment

```bash
# Clone the repo
git clone <repo-url> ipul-intake
cd ipul-intake

# Configure environment
cp .env.example .env
# Edit .env with real credentials

# Place Gmail service account key
mkdir -p secrets
cp /path/to/gmail-service-account.json secrets/

# Build and start
docker compose up -d
```

## Updating

```bash
# On the deployment host
cd ipul-intake
./scripts/deploy.sh
```

This pulls latest code, rebuilds the container, and restarts.

## Moving to a New Host

The system is fully portable:
1. Clone the repo on the new host
2. Copy your `.env` file and `secrets/` directory
3. Optionally copy the SQLite database from the Docker volume (for history)
4. Run `docker compose up -d`

## Environment Differences

| Setting | Development (NuttyHome) | Production (Office) |
|---------|----------------------|-------------------|
| Host | Dockhost | Office Proxmox |
| `.env` | Dev credentials | Production credentials |
| `LOG_LEVEL` | DEBUG | INFO |
| `GMAIL_POLL_INTERVAL` | 120 | 120 |

The Docker image is identical in both environments. Only the `.env` file differs.

## Container DNS (pinned 2026-06-03)

The `ipul-intake` service in `docker-compose.yml` pins DNS:

```yaml
dns:
  - 8.8.8.8       # Google primary
  - 1.1.1.1       # Cloudflare secondary
```

**Why this exists:** Docker's embedded resolver captures the host's DNS upstreams at container create time. On `ipul-dockhost`, that included Tailscale's stub resolver (`100.100.100.100`) as an upstream. When the Tailscale daemon was later disabled per the post-cutover plan, the container's resolver kept forwarding to the dead Tailscale upstreams and went DNS-blind for ~23 hours (2026-06-02 12:15 → 2026-06-03 11:08), silently missing every Gmail poll and Slack reconnect attempt in that window. The incident was discovered when Bill noticed two unprocessed emails in `parents@`.

**The pin makes the container immune to host resolver shuffles.** Whatever happens to host DNS (Tailscale on/off, office DNS server retirement, dhcpcd reordering), the container uses 8.8.8.8 then 1.1.1.1 directly.

**Watch out if you change network design.** If you ever move to a setup where outbound to 8.8.8.8 / 1.1.1.1 is blocked (locked-down corp network, split-tunnel, etc.), you'll need to override `dns:` in a compose override or a per-environment compose file. The intake container is outbound-only — it doesn't have a fallback DNS path.

## Automated Drive Backups (live since 2026-06-03)

The production host (`ipul-dockhost`) snapshots the live SQLite DB daily and uploads the gzipped file to Google Drive. This is the primary disaster-recovery datasource — older approaches (manual exports, the 2026-06-02 one-shot bundle) are superseded by this rolling backup.

### Where

Google Drive → Shared Drives → "IT stuff" → `intake_system_backups/`:
- `actual-backups/` — daily `intake-YYYY-MM-DD-HHMM.db.gz` files, 7-day retention.
- `documentation/` — `RESTORE.md`, `CLAUDE.md`, `MANIFEST.sha256`, plus the secrets/configs needed to rebuild (`dot-env`, `gmail-service-account.json`, `github_ipul[.pub]`, `claude-remote-control.service`). Refreshed only when secrets rotate or the restore procedure changes.

### How it runs

| Component | Path / unit |
|---|---|
| Backup script | `~/ipul-intake-backup/backup.py` (v1.0.0) |
| Python env | `~/ipul-intake-backup/venv/` (google-api-python-client + google-auth) |
| Service unit | `~/.config/systemd/user/ipul-intake-backup.service` (oneshot) |
| Timer unit | `~/.config/systemd/user/ipul-intake-backup.timer` (`OnCalendar=*-*-* 17:15:00 America/Denver`, `Persistent=true`) |
| Credentials | Reuses `intake-email-reader@ipul-intake-system.iam.gserviceaccount.com` (the existing Gmail SA, granted Content manager on `intake_system_backups/`) |
| User linger | Enabled on `ipul-admin` so the timer fires without an interactive login |

The script: `docker exec`s a `sqlite3 .backup` inside the container (WAL-safe), `docker cp`s the snapshot out, gzips it, uploads to `actual-backups/` via the SA, then prunes anything in that folder older than `RETENTION_DAYS` (7).

### Daily checks (low-touch operating mode)

The intended posture is "turn on and check occasionally." Suggested monthly drive-by:

1. Open `intake_system_backups/actual-backups/` in Drive.
2. Confirm a fresh `intake-*.db.gz` exists from the last day or two.

That's it. There is no failure-notification path yet — if you want one (email/Slack ping on backup failure), it's a small follow-up.

### When to touch the documentation bundle

Re-upload to `intake_system_backups/documentation/` whenever any of these change:
- The restore procedure (`RESTORE.md` / `CLAUDE.md`)
- Any of the bundled secrets (`.env` rotation, new Gmail SA key, new deploy key)
- The `claude-remote-control.service` unit

After re-uploading, regenerate `MANIFEST.sha256` against the bundle so integrity checks pass on a future restore.

### Restoring from these backups

See `Operations/Disaster Recovery.md` for the full procedure. Short version: download `documentation/` + the latest `.db.gz` from `actual-backups/`, follow `RESTORE.md`.
