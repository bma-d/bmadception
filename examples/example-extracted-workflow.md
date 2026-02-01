# Example YOLO Extraction Output

This shows what bmadception generates from a conversation about setting up a new API endpoint.

## Conversation Summary (Input)

User asked to add a new `/api/users` endpoint. Process observed:
1. Created route file
2. Added handler function
3. Added validation
4. Created tests
5. Ran tests, fixed issues
6. Documented endpoint

## Generated workflow.md

```markdown
---
name: api-endpoint-setup
description: "Create a new API endpoint with validation, tests, and documentation"
web_bundle: false
---

# API Endpoint Setup

**Goal:** Create a fully tested and documented API endpoint following project conventions.

**Your Role:** You are an API architect collaborating with a developer to build robust endpoints.

## WORKFLOW ARCHITECTURE

### Core Principles
- Micro-file Design: Each step is self-contained
- Just-In-Time Loading: Only current step in memory
- Sequential Enforcement: Follow order exactly

## INITIALIZATION SEQUENCE

### 1. Configuration Loading
Load config from {project-root}/_bmad/bmb/config.yaml

### 2. First Step Execution
Load, read fully, execute `./steps/step-01-init.md`
```

## Generated Step File Example

```markdown
---
name: 'step-02-requirements'
description: 'Gather endpoint requirements'

thisStepFile: './step-02-requirements.md'
nextStepFile: './step-03-create-route.md'
workflow*path: '{bmb_creations_output_folder}/workflows/api-endpoint-setup'
workflowFile: '{workflow_path}/workflow.md'
outputFile: '{output_folder}/endpoint-spec-{project_name}.md'
advancedElicitationTask: '{project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml'
partyModeWorkflow: '{project-root}/_bmad/core/workflows/party-mode/workflow.md'
---

# Step 2: Requirements

## STEP GOAL:
Gather all requirements for the new API endpoint.

## MANDATORY SEQUENCE

### 1. Endpoint Basics
Ask: "What's the endpoint path? (e.g., /api/users)"

### 2. HTTP Methods
Ask: "Which HTTP methods? [G]ET / [P]OST / [PUT] / [D]ELETE"

### 3. Present MENU OPTIONS
Display: "**Select an Option:** [C] Continue"

- IF C: Save to {outputFile}, update frontmatter, then load {nextStepFile}
```

## Classification Applied

- **doc-producing:** true (code + docs)
- **continuable:** true (6 steps)
- **tri-modal:** create only
- **complexity:** medium
