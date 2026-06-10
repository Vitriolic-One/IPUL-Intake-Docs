# System Landscape — IPUL Intake System

> Presentation prep: visual map of what the system touches. Pairs with the Origin Story Timeline.

## The diagram

The Mermaid source below renders as a flowchart with the intake system at the center, arrows out to each integration, and data direction labeled. **To render it into a slide image:**

- **Mermaid Live** (https://mermaid.live) — paste the code block into the left pane, copy the SVG/PNG out of the right.
- **GitHub / GitLab / Notion** — paste the markdown file directly; the Mermaid block renders inline.
- **VS Code** — install the *Mermaid Preview* extension, open this file.

```mermaid
flowchart LR
    %% ============================================
    %% IPUL Intake System — Landscape
    %% ============================================

    SYS["<b>IPUL Intake System</b><br/>(container on ipul-dockhost)<br/>SQLite · Python 3.11"]

    %% --- Active outbound integrations (system speaks to these directly) ---
    GMAIL["<b>Gmail</b><br/>intakes@ · parents@<br/>read · label · forward"]
    SLACK["<b>Slack</b><br/>Socket Mode bot<br/>posts · DMs · modals · commands"]
    SF["<b>Salesforce</b><br/>Tasks API<br/>create Intake_Log__c"]
    GEMINI["<b>Google Gemini</b><br/>2.5 Flash<br/>classify · extract"]
    DRIVE["<b>Google Drive</b><br/>daily backups + docs publish"]

    %% --- Inbound data sources (talk to system via Gmail, not direct) ---
    PBX["Intermedia<br/>Cloud PBX"]
    FA["FormAssembly<br/>(web form)"]
    PARENTS["Direct parent<br/>email"]
    OTHERS["Spam, bulk mail,<br/>auto-filtered senders"]

    %% --- Supporting / auth umbrella ---
    GH["<b>GitHub</b><br/>Vitriolic-One/ipul-intake<br/>source · deploys"]
    GCP["<b>GCP Service Account</b><br/>intake-email-reader<br/>auth for Gmail · Drive · Gemini"]

    %% --- Inbound email flow into Gmail ---
    PBX -.voicemail<br/>transcript email.-> GMAIL
    FA -.form submission<br/>email.-> GMAIL
    PARENTS -.parent email.-> GMAIL
    OTHERS -.filtered email.-> GMAIL

    %% --- Active outbound from intake system ---
    GMAIL <-->|"read · label · forward"| SYS
    SYS <-->|"post · DM · modals<br/>· slash commands"| SLACK
    SYS -->|"create Task<br/>records on dispatch"| SF
    SYS <-->|"classify NOT_INTAKE/UNCERTAIN/INTAKE<br/>· extract structured data"| GEMINI
    SYS -->|".db.gz daily · publish-docs.py"| DRIVE

    %% --- Auth / source dependencies (dotted = depends on, not active call) ---
    GCP -.SA credentials.-> GMAIL
    GCP -.SA credentials.-> DRIVE
    GCP -.API key.-> GEMINI
    GH -.git pull<br/>on deploy.-> SYS

    %% --- Styling ---
    classDef central fill:#cfe8ff,stroke:#0277bd,stroke-width:3px,color:#000
    classDef active fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px,color:#000
    classDef inbound fill:#ffe0b2,stroke:#ef6c00,stroke-width:1px,color:#000
    classDef support fill:#e1bee7,stroke:#6a1b9a,stroke-width:1px,color:#000

    class SYS central
    class GMAIL,SLACK,SF,GEMINI,DRIVE active
    class PBX,FA,PARENTS,OTHERS inbound
    class GH,GCP support
```

## Legend (color coding)

| Color | Meaning |
|---|---|
| Blue (center) | The intake system itself — the thing we built |
| Green | **Active outbound integrations** — the system speaks the API directly. These are the four "Bill brought it, we wired it in" relationships |
| Orange | **Inbound data sources** — these systems email *into* Gmail; we never call them directly. Worth showing because they're how real-world events (a parent calls, a parent fills out a form) become intakes |
| Purple | **Supporting surfaces** — auth + source code. The system *depends on* but doesn't actively call these |

## What the diagram is saying

Three concentric truths to point at during the talk:

1. **The system itself is small.** One container, one SQLite DB, ~3,500 lines of Python. The intelligence is in the connections, not the box.
2. **One service account does a lot.** `intake-email-reader` is the same SA for Gmail read, Drive write, *and* Gemini API access. Single credential → three services. (Slack and Salesforce use their own tokens.)
3. **Gmail is the universal pickup point.** Everything inbound — voicemails, forms, direct parent email, even spam — funnels through one of two Gmail inboxes. We never built a separate webhook or phone integration. The whole "phone system" relationship is *Intermedia sends a transcript email to `parents@`.* The cleanest possible reuse of what was already in place.

## Companion slide phrasing (suggested)

> "Here's the entire system landscape. The intake system in the middle is the thing Claude and I built. Everything green — Gmail, Slack, Salesforce, Gemini, Drive — was already in our environment when we started. Everything orange is a *non*-integration: it sends us email, we read email, we never call back. And everything purple is what holds the credentials together so all of that talks. The whole system is a deliberate exercise in 'use what's already there,' patched together with one container and a couple thousand lines of Python."
