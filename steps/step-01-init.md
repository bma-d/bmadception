---
name: 'step-01-init'
description: 'Select target and mode; run quality gates'
nextStepFile: './step-02-extract.md'
---

# Step 1: Init and Scope

## STEP GOAL:

Identify the extraction target, choose mode, and ensure the conversation is suitable for workflow extraction.

## MANDATORY EXECUTION RULES (READ FIRST):

- Read this file fully before acting.
- Follow the sequence exactly.
- If the user declines to proceed, stop and wait.

## MANDATORY SEQUENCE

### 1. Target Selection (when unclear)

If the user invoked `/bmadception` without specifying *what* to turn into a workflow, ask:

"What would you like to turn into a workflow?

Options:
1) Extract from the entire conversation so far
2) Extract from the most recent task
3) Extract from a specific portion (tell me which message range or summarize the part)"

Proceed only once the target is clear.

### 2. Mode Selection

Determine mode from invocation:

- "yolo", "auto", "quick" → **YOLO**
- "guide", "help", "walk me through" → **Guided**
- Otherwise ask:

"How would you like to extract this workflow?

[Y]OLO - Auto-generate everything, I'll just ask for the name
[G]uided - Pre-seed context and walk through /workflow collaboratively

Please select: [Y]OLO / [G]uided"

### 3. Pre-Extraction Quality Gates

Verify:
- Clear process (not just Q&A)
- 2+ distinct steps
- Reusable pattern
- No sensitive data

If the conversation is brief (<3 tool calls or <10 messages), warn:

"This conversation seems brief. Workflows are best for multi-step processes. Continue anyway? [Y]es / [N]o"

If the user says **No**, stop.

### 4. Route to Next Step

If approved, load and execute {nextStepFile}.
