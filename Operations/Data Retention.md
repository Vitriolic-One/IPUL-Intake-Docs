# Data Retention — IPUL Intake System

> PII handling, retention periods, and cleanup procedures.

## What Data We Store

The SQLite database contains:
- **Contact PII:** Names, phone numbers, email addresses, issue descriptions
- **Staff data:** Names, Slack IDs, email addresses, assignment history
- **Audit logs:** Who did what and when

## Retention Policy

| Data type | Retention | Rationale |
|-----------|-----------|-----------|
| Intake records (with PII) | 3 years | Aligns with IRS 501(c)(3) program record minimum |
| Classification logs | 1 year | Needed for prompt improvement, not PII-heavy |
| Admin audit log | 7 years | Accountability — matches IRS recommended retention |
| Processed email IDs | Indefinite | Just message IDs, no content, needed for dedup |
| Staff records | Duration of employment + 3 years | Standard HR practice |

## Cleanup Procedure

> **Cleanup is never automatic.** Records are flagged for review, not deleted.

1. Periodically run the retention check (scheduled or manual)
2. Records past their retention period are flagged in the database
3. An admin reviews flagged records before any deletion
4. Deletions are logged in the audit trail

## PII Handling Rules

- PII is stored only in the SQLite database and Slack messages
- Database is on an encrypted volume (Docker host responsibility)
- No PII in application logs (log entries reference intake IDs, not names)
- No PII in the code repository
- Align with whatever data policy Salesforce/NPSP already enforces

## Important

This document describes our system's retention. IPUL may have broader organizational data policies that supersede these defaults. Check with organizational leadership.
