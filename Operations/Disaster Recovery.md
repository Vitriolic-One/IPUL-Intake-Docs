# Disaster Recovery — IPUL Intake System

> What to do when things break.

## Priority 1: Nothing Is Lost

**The most important thing to know:** If this system goes down, no intakes are lost. Emails stay in Gmail. You can always fall back to the manual process.

## Scenario: Container Is Down

**Symptoms:** Bot not responding in Slack, no new intakes in `#intake-review`.

**Fix:**
```bash
# SSH to deployment host
cd ipul-intake
docker compose ps          # Check container status
docker compose logs --tail=50  # Check recent logs
docker compose up -d       # Restart
```

**If it won't start:** Check `.env` file and `secrets/` directory are intact.

## Scenario: Slack Bot Is Unresponsive But Container Is Running

**Check:**
```bash
docker compose logs -f | grep -i slack
```

**Common causes:**
- Slack token expired → Regenerate in Slack app settings, update `.env`, restart
- Slack API outage → Wait, system will reconnect automatically

## Scenario: Emails Not Being Detected

**Check:**
```bash
docker compose logs -f | grep -i gmail
```

**Common causes:**
- Gmail service account key expired → Regenerate in GCP console, replace in `secrets/`
- Gmail API quota hit (extremely unlikely at our volume)
- Domain-wide delegation revoked → Re-enable in Workspace Admin

## Scenario: AI Classification Not Working

**Check:** Look for LLM API errors in logs.

**Common causes:**
- API key expired or billing issue → Check provider dashboard
- Model deprecated → Update `LLM_MODEL` in `.env`

**Workaround:** Pause system (`/intake pause`), process manually until fixed.

## Scenario: FormAssembly Submission Failing

**Check:** Intakes show as "approved" but "formassembly_submitted = 0".

**Common causes:**
- FormAssembly API token expired
- Form ID changed
- FormAssembly is down

**Workaround:** The intake data is in the SQLite database and viewable via the activity modals on `#intake-status`. Manually enter it in FormAssembly while the API issue is resolved.

## Scenario: Need to Move to a New Host Urgently

1. Set up Docker on the new host
2. Clone the repo
3. Copy `.env` and `secrets/` from the old host
4. (Optional) Copy the SQLite database volume for history
5. `docker compose up -d`
6. System resumes from where it left off (Gmail dedup handles any overlap)

## Nuclear Option: Full Manual Fallback

1. Run `/intake pause` (if bot is responsive)
2. Open Gmail in browser
3. Process intakes the old way
4. Everything still works — this system is an overlay, not a replacement
