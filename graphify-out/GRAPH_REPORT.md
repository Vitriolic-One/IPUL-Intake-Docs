# Graph Report - C:\Users\vitri\Projects\IPUL-Intake-Docs  (2026-04-13)

## Corpus Check
- 39 files · ~64,258 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 623 nodes · 1040 edges · 35 communities detected
- Extraction: 78% EXTRACTED · 22% INFERRED · 0% AMBIGUOUS · INFERRED: 224 edges (avg confidence: 0.62)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Gmail + Classification Pipeline|Gmail + Classification Pipeline]]
- [[_COMMUNITY_Operational Documentation|Operational Documentation]]
- [[_COMMUNITY_Slack Command Handlers|Slack Command Handlers]]
- [[_COMMUNITY_Staff Availability Commands|Staff Availability Commands]]
- [[_COMMUNITY_Dispatch Engine + Status Board|Dispatch Engine + Status Board]]
- [[_COMMUNITY_Config + Salesforce|Config + Salesforce]]
- [[_COMMUNITY_Database Schema + Migrations|Database Schema + Migrations]]
- [[_COMMUNITY_Reports + Housekeeping Loop|Reports + Housekeeping Loop]]
- [[_COMMUNITY_Gmail Poller Internals|Gmail Poller Internals]]
- [[_COMMUNITY_Three-Layer Staffing (Docs)|Three-Layer Staffing (Docs)]]
- [[_COMMUNITY_Rotation Fairness Rules|Rotation Fairness Rules]]
- [[_COMMUNITY_Package Init Stubs|Package Init Stubs]]
- [[_COMMUNITY_Staff Onboarding + Cleanup|Staff Onboarding + Cleanup]]
- [[_COMMUNITY_Sidekick Training Mode|Sidekick Training Mode]]
- [[_COMMUNITY_AI Prompt Templates|AI Prompt Templates]]
- [[_COMMUNITY_Resolve Command|Resolve Command]]
- [[_COMMUNITY_Details Modal|Details Modal]]
- [[_COMMUNITY_Classification Logging|Classification Logging]]
- [[_COMMUNITY_System PauseResume|System Pause/Resume]]
- [[_COMMUNITY_Lurker Mode|Lurker Mode]]
- [[_COMMUNITY_Admin DM Updates|Admin DM Updates]]
- [[_COMMUNITY_Salesforce Package Init|Salesforce Package Init]]
- [[_COMMUNITY_Slack Bot Package Init|Slack Bot Package Init]]
- [[_COMMUNITY_Nobell Cap Fix|Nobell Cap Fix]]
- [[_COMMUNITY_Reject Log|Reject Log]]
- [[_COMMUNITY_Status Channel Noise Fix|Status Channel Noise Fix]]
- [[_COMMUNITY_Plain-Name Commands|Plain-Name Commands]]
- [[_COMMUNITY_Project Scaffolding|Project Scaffolding]]
- [[_COMMUNITY_Host Migration|Host Migration]]
- [[_COMMUNITY_System State Table|System State Table]]
- [[_COMMUNITY_Sever Command|Sever Command]]
- [[_COMMUNITY_Promote Command|Promote Command]]
- [[_COMMUNITY_Demote Command|Demote Command]]
- [[_COMMUNITY_Reorder Command|Reorder Command]]
- [[_COMMUNITY_Transfer-Ownership Command|Transfer-Ownership Command]]

## God Nodes (most connected - your core abstractions)
1. `ParsedEmail` - 52 edges
2. `LLMConfig` - 36 edges
3. `AppConfig` - 34 edges
4. `handle_intake_command()` - 28 edges
5. `dispatch_intake()` - 22 edges
6. `_require_role()` - 22 edges
7. `RotationResult` - 20 edges
8. `_process_email()` - 17 edges
9. `classify_email()` - 16 edges
10. `extract_intake_data()` - 15 edges

## Surprising Connections (you probably didn't know these)
- `Run periodic housekeeping: daily reset, returns, morning batch, alerts.      C` --uses--> `AppConfig`  [INFERRED]
  C:\Users\vitri\Projects\ipul-intake\src\main.py → C:\Users\vitri\Projects\ipul-intake\src\config.py
- `Daily and weekly intake reports posted to Slack.  Reports:   - Daily summary` --uses--> `AppConfig`  [INFERRED]
  C:\Users\vitri\Projects\ipul-intake\src\slack_bot\reports.py → C:\Users\vitri\Projects\ipul-intake\src\config.py
- `Build grouped staff status lines: 'Status: Name, Name'.` --uses--> `AppConfig`  [INFERRED]
  C:\Users\vitri\Projects\ipul-intake\src\slack_bot\reports.py → C:\Users\vitri\Projects\ipul-intake\src\config.py
- `Build the 5pm daily summary report text.      Shows what happened today: dispa` --uses--> `AppConfig`  [INFERRED]
  C:\Users\vitri\Projects\ipul-intake\src\slack_bot\reports.py → C:\Users\vitri\Projects\ipul-intake\src\config.py
- `Build the Monday morning weekend rollup report.      Shows everything from Fri` --uses--> `AppConfig`  [INFERRED]
  C:\Users\vitri\Projects\ipul-intake\src\slack_bot\reports.py → C:\Users\vitri\Projects\ipul-intake\src\config.py

## Hyperedges (group relationships)
- **Three-Layer Staffing Model participants** — changelog_v030_three_layer_staffing, staff_guide_three_layer_model, admin_guide_role_hierarchy, schema_table_staff, concept_command_intake_login, concept_command_intake_logout, concept_command_intake_in, concept_command_intake_out [EXTRACTED 0.95]
- **Two-Phase Dispatch Rotation components** — changelog_v039_merged_overflow_rotation, staff_guide_rotation_two_phase, concept_merged_overflow_rotation, concept_cross_day_fairness, concept_login_fairness_filter, schema_capacity_constants, architecture_capacity_tiers [EXTRACTED 0.90]
- **PII Protection Lifecycle** — changelog_v071_pii_protection, concept_pii_protection_cards, concept_view_contact_details_button, data_retention_30day_pii_purge, data_retention_pii_handling_rules [EXTRACTED 0.90]
- **5-phase dispatch capacity cascade (primary soft-cap → merged hard-cap → all-capped)** — queries_get_next_in_rotation_with_capacity, models_soft_hard_caps, app_send_capacity_notifications, app_dispatch_intake [INFERRED 0.85]
- **Three-layer staffing guard chain: is_active (roster) → is_logged_in (shift) → availability tier (filter)** — queries_create_staff, queries_login_staff, queries_set_availability, queries_get_next_in_rotation_with_capacity [INFERRED 0.90]
- **Full intake pipeline: poll → classify → extract → review → dispatch → mark-read** — poller_poll_all_inboxes, classify_classify_email, extract_extract_intake_data, review_build_review_message, app_dispatch_intake, actions_mark_as_read [INFERRED 0.95]

## Communities

### Community 0 - "Gmail + Classification Pipeline"
Cohesion: 0.04
Nodes (104): ActionResult, apply_label(), _build_gmail_service(), fetch_message(), forward_email(), _get_or_create_label(), mark_as_read(), Gmail write operations — forwarding, labeling, and label management.  Separate (+96 more)

### Community 1 - "Operational Documentation"
Cohesion: 0.02
Nodes (104): Auto-Filtered Patterns Table, Gmail Intake Labels, Automated Reports (Daily/Monday), Reprocessing Misclassified Email, Review Card Buttons, Stage 1: Classification (INTAKE/NOT_INTAKE/UNCERTAIN), Confidence Threshold 0.75, Stage 2: Extraction (3 Prompt Variants) (+96 more)

### Community 2 - "Slack Command Handlers"
Cohesion: 0.02
Nodes (96): handle_transfer_confirm (modal), confirm_transfer_ownership(), Execute a confirmed ownership transfer.      Called after the Slack modal conf, AppConfig dataclass, main (entry point), add_blocked_sender(), clear_sidekick(), clear_sidekicks_of_mentor() (+88 more)

### Community 3 - "Staff Availability Commands"
Cohesion: 0.05
Nodes (81): _build_help_text(), _cmd_available(), _cmd_blocked(), _cmd_demote(), _cmd_docs(), _cmd_history(), _cmd_login(), _cmd_logout() (+73 more)

### Community 4 - "Dispatch Engine + Status Board"
Cohesion: 0.05
Nodes (70): _build_status_blocks(), _check_already_actioned(), _check_nobody_available(), create_slack_app(), dispatch_intake(), dispatch_morning_batch(), _extract_action_metadata(), handle_approve (button) (+62 more)

### Community 5 - "Config + Salesforce"
Cohesion: 0.12
Nodes (27): GmailConfig, load_config(), _optional(), Centralized configuration loaded from environment variables.  Every external d, Get a required env var or raise with a clear message., Get an optional env var with a default., Load configuration from environment variables.      Args:         env_path: O, _require() (+19 more)

### Community 6 - "Database Schema + Migrations"
Cohesion: 0.12
Nodes (23): init_database(), _migrate_v1_to_v2(), _migrate_v2_to_v3(), _migrate_v3_to_v4(), _migrate_v4_to_v5(), _migrate_v5_to_v6(), _migrate_v6_to_v7(), _migrate_v7_to_v8() (+15 more)

### Community 7 - "Reports + Housekeeping Loop"
Cohesion: 0.13
Nodes (21): Run periodic housekeeping: daily reset, returns, morning batch, alerts.      C, _run_housekeeping(), count_assignable_staff(), process_scheduled_returns(), purge_old_intake_pii(), Purge PII from intake records older than the retention period.      Nulls out, Count staff who could potentially receive intakes.      Includes logged-in Ava, Check for staff whose unavailable_until has passed and set them available. (+13 more)

### Community 8 - "Gmail Poller Internals"
Cohesion: 0.14
Nodes (19): _build_gmail_service(), _decode_body_part(), _extract_header(), fetch_new_emails(), _get_intake_label_ids(), _is_user_reset(), _parse_message(), _parse_sender() (+11 more)

### Community 9 - "Three-Layer Staffing (Docs)"
Cohesion: 0.14
Nodes (18): Nobody Logged In Alerts, Role Hierarchy (Owner/Admin/Staff), Capacity Tiers (Available/Overflow/NoBell/Unavailable), v0.3.0 Three-Layer Staffing Model, /intake history command, /intake in command, /intake login command, /intake logout command (+10 more)

### Community 10 - "Rotation Fairness Rules"
Cohesion: 0.33
Nodes (6): 5-Phase Tiered Rotation (legacy), v0.3.9 Merged Overflow Rotation + Fairness, Cross-Day Fairness (last_assigned_at tiebreaker), Login Fairness Filter, Two-Phase Merged Overflow Rotation, Two-Phase Rotation Cascade

### Community 11 - "Package Init Stubs"
Cohesion: 0.4
Nodes (1): Slack bot — commands, review flow, and notifications.

### Community 12 - "Staff Onboarding + Cleanup"
Cohesion: 0.4
Nodes (5): Recruiting New Staff (Onboarding Checklist), v0.4.0 Salesforce Simplification + Cleanup, /intake recruit command, /intake sf-link command, Housekeeping Loop (_run_housekeeping)

### Community 13 - "Sidekick Training Mode"
Cohesion: 0.67
Nodes (3): v0.6.0 Sidekick Training Mode, /intake sidekick command, Sidekick Training Overlay

### Community 14 - "AI Prompt Templates"
Cohesion: 1.0
Nodes (1): Prompt templates for AI classification and extraction.  All prompts live here

### Community 15 - "Resolve Command"
Cohesion: 1.0
Nodes (2): v0.5.3 Resolve Command + Smart Fallback Extraction, /intake resolve command

### Community 16 - "Details Modal"
Cohesion: 1.0
Nodes (2): v0.5.1 Details Modal + Slack Scopes, Details Modal (ℹ on collapsed card)

### Community 17 - "Classification Logging"
Cohesion: 1.0
Nodes (2): Prompt Improvement Feedback Loop, classification_log table

### Community 18 - "System Pause/Resume"
Cohesion: 1.0
Nodes (2): /intake pause and /intake resume, System Isn't Processing Emails

### Community 19 - "Lurker Mode"
Cohesion: 1.0
Nodes (2): v0.3.3 Lurker Mode + Grouped Status, /intake lurk command

### Community 20 - "Admin DM Updates"
Cohesion: 1.0
Nodes (2): v0.5.7 Admin DM Updates, Admin DM In-Place Update

### Community 21 - "Salesforce Package Init"
Cohesion: 1.0
Nodes (0): 

### Community 22 - "Slack Bot Package Init"
Cohesion: 1.0
Nodes (0): 

### Community 23 - "Nobell Cap Fix"
Cohesion: 1.0
Nodes (1): v0.7.2 Nobell Cap Messaging Fix

### Community 24 - "Reject Log"
Cohesion: 1.0
Nodes (1): v0.5.6 Reject Log

### Community 25 - "Status Channel Noise Fix"
Cohesion: 1.0
Nodes (1): v0.3.6 Reduce Status Channel Noise

### Community 26 - "Plain-Name Commands"
Cohesion: 1.0
Nodes (1): v0.3.2 Plain-Name Commands + Live Status

### Community 27 - "Project Scaffolding"
Cohesion: 1.0
Nodes (1): v0.1.0 Phase 0: Project Scaffolding

### Community 28 - "Host Migration"
Cohesion: 1.0
Nodes (1): Moving to a New Host

### Community 29 - "System State Table"
Cohesion: 1.0
Nodes (1): system_state table

### Community 30 - "Sever Command"
Cohesion: 1.0
Nodes (1): /intake sever command

### Community 31 - "Promote Command"
Cohesion: 1.0
Nodes (1): /intake promote command

### Community 32 - "Demote Command"
Cohesion: 1.0
Nodes (1): /intake demote command

### Community 33 - "Reorder Command"
Cohesion: 1.0
Nodes (1): /intake reorder command

### Community 34 - "Transfer-Ownership Command"
Cohesion: 1.0
Nodes (1): /intake transfer-ownership command

## Knowledge Gaps
- **206 isolated node(s):** `Centralized configuration loaded from environment variables.  Every external d`, `Get a required env var or raise with a clear message.`, `Get an optional env var with a default.`, `Load configuration from environment variables.      Args:         env_path: O`, `Prompt templates for AI classification and extraction.  All prompts live here` (+201 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `AI Prompt Templates`** (2 nodes): `prompts.py`, `Prompt templates for AI classification and extraction.  All prompts live here`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Resolve Command`** (2 nodes): `v0.5.3 Resolve Command + Smart Fallback Extraction`, `/intake resolve command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Details Modal`** (2 nodes): `v0.5.1 Details Modal + Slack Scopes`, `Details Modal (ℹ on collapsed card)`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Classification Logging`** (2 nodes): `Prompt Improvement Feedback Loop`, `classification_log table`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `System Pause/Resume`** (2 nodes): `/intake pause and /intake resume`, `System Isn't Processing Emails`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Lurker Mode`** (2 nodes): `v0.3.3 Lurker Mode + Grouped Status`, `/intake lurk command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Admin DM Updates`** (2 nodes): `v0.5.7 Admin DM Updates`, `Admin DM In-Place Update`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Salesforce Package Init`** (1 nodes): `__init__.py`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Slack Bot Package Init`** (1 nodes): `__init__.py`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Nobell Cap Fix`** (1 nodes): `v0.7.2 Nobell Cap Messaging Fix`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Reject Log`** (1 nodes): `v0.5.6 Reject Log`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Status Channel Noise Fix`** (1 nodes): `v0.3.6 Reduce Status Channel Noise`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Plain-Name Commands`** (1 nodes): `v0.3.2 Plain-Name Commands + Live Status`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Project Scaffolding`** (1 nodes): `v0.1.0 Phase 0: Project Scaffolding`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Host Migration`** (1 nodes): `Moving to a New Host`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `System State Table`** (1 nodes): `system_state table`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Sever Command`** (1 nodes): `/intake sever command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Promote Command`** (1 nodes): `/intake promote command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Demote Command`** (1 nodes): `/intake demote command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Reorder Command`** (1 nodes): `/intake reorder command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Transfer-Ownership Command`** (1 nodes): `/intake transfer-ownership command`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `main (entry point)` connect `Slack Command Handlers` to `Staff Availability Commands`, `Dispatch Engine + Status Board`, `Config + Salesforce`, `Database Schema + Migrations`?**
  _High betweenness centrality (0.118) - this node is a cross-community bridge._
- **Why does `load_config()` connect `Config + Salesforce` to `Gmail + Classification Pipeline`, `Slack Command Handlers`, `Dispatch Engine + Status Board`?**
  _High betweenness centrality (0.086) - this node is a cross-community bridge._
- **Why does `dispatch_intake()` connect `Dispatch Engine + Status Board` to `Gmail + Classification Pipeline`, `Slack Command Handlers`?**
  _High betweenness centrality (0.068) - this node is a cross-community bridge._
- **Are the 49 inferred relationships involving `ParsedEmail` (e.g. with `ClassificationResult` and `Email classification — determines if a message is an intake request.  Takes ra`) actually correct?**
  _`ParsedEmail` has 49 INFERRED edges - model-reasoned connections that need verification._
- **Are the 34 inferred relationships involving `LLMConfig` (e.g. with `ClassificationResult` and `Email classification — determines if a message is an intake request.  Takes ra`) actually correct?**
  _`LLMConfig` has 34 INFERRED edges - model-reasoned connections that need verification._
- **Are the 32 inferred relationships involving `AppConfig` (e.g. with `_HousekeepingState` and `Entry point for the IPUL Intake Dispatch System.  This module initializes all`) actually correct?**
  _`AppConfig` has 32 INFERRED edges - model-reasoned connections that need verification._
- **Are the 3 inferred relationships involving `dispatch_intake()` (e.g. with `record_assignment()` and `Stage: Dispatch`) actually correct?**
  _`dispatch_intake()` has 3 INFERRED edges - model-reasoned connections that need verification._