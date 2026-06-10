# Decision Log — IPUL Intake System

> Why we chose X over Y. Updated as decisions are made.

## DEC-001: Develop at Home, Deploy to Office Later (2026-03-09)

**Decision:** Build and test on Bill's home network (Dockhost), with the option to transplant to office Proxmox hardware later.

**Why:** Docker containers are fully portable. Developing at home allows unrestricted access and iteration speed. The same Docker image + a different `.env` file = office deployment.

**Trade-off:** Dev environment uses personal infrastructure, but no organizational data is stored until production deployment.

## DEC-002: Separate Code Repo and Documentation Vault (2026-03-09)

**Decision:** Code lives in a git repo (`ipul-intake/`), documentation lives in a separate Obsidian vault (`IPUL-Intake-Docs/`).

**Why:** Different audiences — code repo is for developers and auditors, docs vault is for operators and future maintainers. Docs can be shared with non-technical staff without exposing source code.

## DEC-003: Three-Tier Role Hierarchy (2026-03-09)

**Decision:** Owner → Admin → Staff, with full lifecycle management (promote, demote, recruit, sever, transfer-ownership).

**Why:** System must outlive any single person. Owner is transferable. Admin delegation ensures continuity when the owner is unavailable. All role changes logged for accountability.

## DEC-004: SQLite Over PostgreSQL (2026-03-09)

**Decision:** Use SQLite instead of a full database server.

**Why:** At 5-15 intakes/day, SQLite handles the load trivially. Zero maintenance, file-based (easy to back up and move), no additional Docker service needed. If volume grows 100x, migration to PostgreSQL is straightforward — all SQL is in one file.

## DEC-005: Explicit Authorization for All Actions (2026-03-09)

**Decision:** Nothing runs, deploys, or connects to a live service without explicit human authorization.

**Why:** This is a system that handles PII for vulnerable populations (parents of children with disabilities). Conservative approach is the only appropriate one.

## DEC-006: Code Audit Readiness (2026-03-09)

**Decision:** Structure the codebase for easy AI or human code audit — type hints, single-file SQL, single-file prompts, clean module boundaries.

**Why:** The system will be reviewed by external parties. Making audit easy is a first-class design goal, not an afterthought.
