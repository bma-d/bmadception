---
name: 'step-04-config'
description: 'Resolve configuration values and output locations'
nextStepFile: './step-05-yolo-generate.md'
altStepFile: './step-06-guided.md'
---

# Step 4: Resolve Configuration

## STEP GOAL:

Resolve required config values without assuming any repository layout.

## MANDATORY EXECUTION RULES (READ FIRST):

- Read this file fully before acting.
- Follow the sequence exactly.
- Do not assume a BMB folder exists.

## MANDATORY SEQUENCE

### 1. Resolve Required Values

Resolve (prompt if missing):
- `workflow_output_root` (base path for workflows/drafts)
  - Alias accepted: `bmb_creations_output_folder`
- `output_folder`
- `project_name`
- `document_output_language`
- `user_name`
- `communication_language`

If `project_name` is missing:
- Ask user for a value (kebab-case recommended)
- If user declines, default to `basename({project-root})` and note it in summary

### 2. Route Based on Mode

- If **Guided** mode → load {altStepFile}
- If **YOLO** mode → load {nextStepFile}
