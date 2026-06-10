# API Integrations — IPUL Intake System

> Details on each external API the system connects to.

## Gmail API

- **Purpose:** Read emails from 2 Workspace accounts, forward emails to staff
- **Auth:** Service account with domain-wide delegation
- **GCP Project:** ipul-intake-system
- **Service account:** `intake-email-reader@ipul-intake-system.iam.gserviceaccount.com`
- **Scopes:** `gmail.readonly`, `gmail.modify`, `gmail.send`
- **Rate limits:** 1 billion quota units/day — effectively unlimited at our volume
- **Cost:** Free

## Slack API

- **Purpose:** Bot commands, interactive messages, notifications
- **Auth:** Bot token (xoxb) + App token (xapp) for Socket Mode
- **Socket Mode:** No public URL needed — bot connects outbound to Slack
- **Bot scopes needed:** `commands`, `chat:write`, `users:read`, `im:write`, `files:write` (for GIF delivery)
- **Cost:** Free (bot in existing workspace)

## LLM API (Google Gemini — Live)

- **Purpose:** Email classification (Stage 1) and data extraction (Stage 2)
- **Deployed provider:** Google Gemini via GCP Console API key
- **Model:** `gemini-2.5-flash`
- **GCP Project:** `ipul-intake-system` (same project as Gmail service account)
- **API key:** GCP Console key ("API key 1"), restricted to Generative Language API only
- **SDK:** `google-genai>=1.0.0` (the newer `google.genai.Client`, NOT `google-generativeai`)
- **Usage:** ~2 API calls per email (classify + extract), ~10-30 per day
- **Cost:** Pay-per-use (pennies/day at current volume)
- **Status (Mar 11):** Live and working. AI classification active on `parents@` inbox.

### Supported Providers

The system supports three providers, switchable via `LLM_PROVIDER` env var:

| Provider | Env Value | SDK Package | Recommended Model |
|----------|-----------|-------------|-------------------|
| Google Gemini | `google` | `google-genai>=1.0.0` | `gemini-2.5-flash` |
| Anthropic | `anthropic` | `anthropic>=0.18.0` | `claude-sonnet-4-6` |
| OpenAI | `openai` | `openai>=1.10.0` | `gpt-4o` |

### Two-Stage Pipeline

1. **Classification** — Is this email an intake request? Returns INTAKE / NOT_INTAKE / UNCERTAIN with confidence score.
2. **Extraction** — Pull structured data (name, phone, email, intake reason). Three prompt variants for website forms, voicemails, and freeform emails.

Both stages degrade gracefully: if the API fails, classification returns UNCERTAIN (goes to manual review) and extraction falls back to regex parsing.

### Workspace Gemini App vs Gemini API

These are **two different things** in Google Workspace:

- **Gemini App** (Admin Console → Generative AI → Gemini) — controls who can use the Gemini chatbot in the browser. The `intake_processing` user group has this enabled.
- **Gemini API** (AI Studio / GCP) — the programmatic API the bot calls. Uses an API key with separate quota/billing.

Adding users to the Workspace Gemini group does NOT affect API quota.

> **Lesson (Mar 11):** AI Studio API keys are permanently locked to free tier quotas. GCP Console API keys use paid tier. Always create production keys in GCP Console (APIs & Services → Credentials), not AI Studio.

## FormAssembly API

- **Status: BLOCKED** — Premier (grandfathered) plan has no API access
- **Form field IDs:** tfa_4 (Source), tfa_18 (Routed To), tfa_17 (Intake Reason), tfa_75 (Sent By), tfa_11 (Name), tfa_13 (Phone), tfa_50 (Email)
- **Code exists** but is non-functional without API access
- **Alternative:** Direct Salesforce API integration (tabled for now)

## Salesforce (Indirect)

- **Not directly accessed** — FormAssembly handles the Salesforce interaction (when staff fill forms manually)
- **Salesforce User IDs** stored in staff table for task assignment mapping
- **Future:** Direct Salesforce REST API integration is architecturally possible (eliminates FA dependency)
