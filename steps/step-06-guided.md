---
name: 'step-06-guided'
description: 'Create pre-seeded context and guide user through manual workflow build'
---

# Step 6: Guided Mode

## STEP GOAL:

Create a pre-seeded context file and guide the user through a collaborative workflow build.

## MANDATORY EXECUTION RULES (READ FIRST):

- Read this file fully before acting.
- Follow the sequence exactly.

## MANDATORY SEQUENCE

### 1. Create Pre-Seeded Context File

Write to:
`{workflow_output_root}/workflow-drafts/{timestamp}-workflow-context.md`

Include:
- Problem being solved
- Observed process steps
- Inputs/outputs
- Decision points
- Complexity assessment
- Suggested workflow name
- Notes for the builder

### 2. Instruct User

Provide both paths:

**Option A (if /workflow is available):**
1. Run: `/workflow`
2. Select: [C]reate → [F]rom scratch
3. Reference the context file above

**Option B (folder-independent):**
1. Open `data/embedded-bmb-workflow-builder.md`
2. Follow its initialization and mode routing logic
3. Use the context file above as discovery input

### 3. Stop

Guided mode ends here unless the user asks to proceed further.
