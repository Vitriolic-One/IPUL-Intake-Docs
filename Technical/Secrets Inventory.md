# Secrets Inventory — IPUL Intake System

> Every credential the system needs, where to get it, and how to rotate it.

## All Secrets

| Secret | Env Variable | Source | Rotation |
|--------|-------------|--------|----------|
| Gmail service account JSON | `GMAIL_CREDENTIALS_PATH` | GCP Console → IAM → Service Accounts (ipul-intake-system project) | Regenerate key in GCP console |
| Gemini API key | `LLM_API_KEY` | GCP Console → APIs & Services → Credentials (ipul-intake-system project, "API key 1") | Regenerate in GCP Console (NOT AI Studio) |
| LLM provider name | `LLM_PROVIDER` | Not a secret — set to `google`, `anthropic`, or `openai` | N/A |
| LLM model name | `LLM_MODEL` | Not a secret — e.g. `gemini-2.5-flash`, `claude-sonnet-4-6` | N/A |
| Slack Bot token | `SLACK_BOT_TOKEN` | Slack API → Your Apps → OAuth | Regenerate in Slack app settings |
| Slack App token | `SLACK_APP_TOKEN` | Slack API → Your Apps → Basic Info | Regenerate in Slack app settings |

## Unused / Blocked Secrets

| Secret | Env Variable | Status |
|--------|-------------|--------|
| FormAssembly API token | `FORMASSEMBLY_API_TOKEN` | BLOCKED — Premier plan has no API access |
| Salesforce client ID | `SF_CLIENT_ID` | Not yet set up — direct SF integration tabled |
| Salesforce client secret | `SF_CLIENT_SECRET` | Not yet set up |

## Storage

- **Development:** `.env` file in project root (git-ignored)
- **Production:** `.env` file at `/home/mcpuser/ipul-intake/.env` + `secrets/` directory for JSON files
- **Local reference:** `secrets/admin-credentials.md` (git-ignored)
- **Never in:** Git repo, Docker image, logs, Slack messages

## Setup Checklist

- [x] Gmail: Create GCP project → enable Gmail API → create service account → download JSON → set up domain-wide delegation in Workspace Admin
- [x] Slack: Create Slack app → enable Socket Mode → add bot scopes → install to workspace → copy tokens
- [x] LLM: GCP Console API key on ipul-intake-system project, restricted to Generative Language API
- [x] LLM billing: Billing linked to ipul-intake-system project, paid tier active
- [ ] FormAssembly: BLOCKED — no API access on current plan
- [ ] Salesforce: TABLED — need Connected App OAuth credentials

## GCP Projects

| Project | Purpose | Account | Status |
|---------|---------|---------|--------|
| ipul-intake-system | Gmail service account + Gemini API (consolidated) | bill@ipulidaho.org (Workspace) | Active — all services here |
| gen-lang-client-0304668277 | AI Studio auto-created (old, abandoned) | bill@ipulidaho.org (Workspace) | Abandoned — AI Studio keys are permanently free tier |

> **Lesson (Mar 11):** AI Studio API keys are permanently locked to free tier quotas. Always create production API keys in GCP Console (APIs & Services → Credentials), not AI Studio.

## If a Secret Is Compromised

1. Immediately rotate the credential at its source
2. Update the `.env` file on the deployment host (`/home/mcpuser/ipul-intake/.env`)
3. Restart the container: `docker compose restart`
4. Check the activity modals on `#intake-status` and Docker logs for any unauthorized activity during the exposure window
