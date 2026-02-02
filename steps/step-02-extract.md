---
name: 'step-02-extract'
description: 'Extract process steps, inputs, outputs, and decision points'
nextStepFile: './step-03-classify.md'
---

# Step 2: Extract the Process

## STEP GOAL:

Extract the workflow’s steps, inputs, outputs, and decision points from the target conversation.

## MANDATORY EXECUTION RULES (READ FIRST):

- Read this file fully before acting.
- Follow the sequence exactly.
- Use `resources/extraction-prompts.md` as needed.

## MANDATORY SEQUENCE

### 1. Identify Process Steps

Extract a sequential list of steps from the conversation.
Look for:
- Tool call sequences
- File creation/edits
- Error → fix cycles
- User choices that change direction

### 2. Identify Inputs and Outputs

- Inputs: questions asked, config values, files read
- Outputs: files created/modified, final summaries

### 3. Identify Decision Points

- "Should I…" decisions
- Branching logic (if/else)
- User selections

### 4. Summarize Extraction

Produce a concise summary:
- Problem being solved
- Step list (ordered)
- Inputs/outputs
- Decision points

### 5. Route to Next Step

Load and execute {nextStepFile}.
