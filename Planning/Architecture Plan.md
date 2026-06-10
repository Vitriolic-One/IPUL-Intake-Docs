# Architecture Plan — Original Document

> The planning document that started the IPUL Intake Dispatch System project.
> Version 1.0, March 2026.

For the full original planning document, see the source file:
`claude/intake-planning/IPUL_Intake_System_Architecture.md`

## Key Decisions Made During Planning

1. **Human-in-the-loop** — AI classifies and extracts, but a human approves every dispatch
2. **FormAssembly preserved** — Keeps existing Salesforce flow intact, avoidable later
3. **LLM-agnostic** — Prompts work with any provider
4. **Docker on Proxmox** — Portable, isolated, easy to back up
5. **SQLite** — Zero-maintenance database, appropriate for the volume
6. **Slack as the interface** — Where the team already works
7. **Non-destructive** — Read-only Gmail access, manual fallback always available
8. **Transferable ownership** — System can outlive any single administrator
