# AI Prompts — IPUL Intake System

> Classification and extraction prompt templates with explanations.

## Overview

The AI pipeline has two stages:
1. **Classification** — Is this email an intake request?
2. **Extraction** — What structured data can we pull from it?

All prompts live in `src/classifier/prompts.py`. They are provider-agnostic (work with any LLM API).

## Stage 1: Classification

The classifier sees the email subject, sender, date, and body. It returns:
- `INTAKE` / `NOT_INTAKE` / `UNCERTAIN`
- A confidence score (0.0 to 1.0)
- Brief reasoning

**Threshold:** Emails below the confidence threshold (default 0.75) are always sent to human review, regardless of classification.

## Stage 2: Extraction

Three different prompts handle three source types:

### Website Form Submissions
- Most structured, highest reliability
- Fields are usually clearly labeled
- Prompt focuses on accurate field mapping

### Voicemail Transcriptions
- Least reliable — speech-to-text errors are common
- Prompt specifically watches for: caller ID vs. spoken name mismatches, phonetic name misspellings, unclear phone numbers
- Includes a `transcription_quality` assessment

### Freeform Emails
- Variable structure, many fields may be missing
- Prompt is permissive — extracts what it can, notes what's missing
- Uses sender address as fallback for contact email

## Prompt Improvement

When a reviewer clicks "Not an Intake" on something the AI classified as an intake (or vice versa), the correction is logged in the `classification_log` database table. These corrections can be reviewed periodically to refine prompts.

See `src/classifier/prompts.py` for the full prompt text.
