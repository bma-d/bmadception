---
name: 'step-05-yolo-generate'
description: 'Generate workflow files in YOLO mode'
---

# Step 5: YOLO Generation

## STEP GOAL:

Generate the full workflow structure and files based on extracted data.

## MANDATORY EXECUTION RULES (READ FIRST):

- Read this file fully before acting.
- Follow the sequence exactly.
- Use `data/embedded-standards-and-templates.md` for structure and templates.

## MANDATORY SEQUENCE

### 1. Determine Output Location

Create:
`{workflow_output_root}/workflows/{workflow-name}/`

### 2. Create Folder Structure

- Create `workflow.md`
- Create `steps-c/` (create-only) or `steps-c/steps-v/steps-e/` (tri-modal)
- Create `templates/` if doc-producing
- Create `data/` if reference material is needed

### 3. Generate workflow.md

Use **Embedded Template: Workflow Template** and fill placeholders.
Routing:
- If triModal: include mode determination and route to steps-c/v/e
- If create-only: route directly to `steps-c/step-01-init.md` (or `steps-c/step-01-{name}.md`)

### 4. Generate Step Files

Follow **Embedded Step-Type Patterns**:
- Continuable: step-01-init + step-01b-continue + step-02...
- Non-continuable: step-01-{name}...
- If non-doc: ensure lightweight init to create output file

### 5. Apply Frontmatter and Size Rules

- Only include frontmatter variables used in the body
- Use relative paths within workflow folder
- No `{workflow_path}` or unused variables
- Each step file < 250 lines (recommended < 200)

### 6. Output Summary

Return:
- Output location
- Files created
- How to run/validate (if /workflow is available)
- Offer to open `workflow.md` for review
