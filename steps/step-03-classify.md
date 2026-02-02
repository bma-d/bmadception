---
name: 'step-03-classify'
description: 'Classify workflow type and ask for workflow name'
nextStepFile: './step-04-config.md'
---

# Step 3: Classify and Name

## STEP GOAL:

Classify the workflow (doc-producing, continuable, tri-modal) and obtain the workflow name.

## MANDATORY EXECUTION RULES (READ FIRST):

- Read this file fully before acting.
- Follow the sequence exactly.
- Use `resources/classification-criteria.md` for decisions.

## MANDATORY SEQUENCE

### 1. Classify Workflow Type

Determine:
- doc-producing: true/false
- continuable: true/false
- triModal: true/false
- branching: true/false

### 2. Ask for Workflow Name

Prompt:

"Based on this conversation, I've identified a {N}-step workflow for:

Summary: {brief description}

Steps identified:
1. {step 1}
2. {step 2}
...

What would you like to name this workflow? (kebab-case recommended)"

### 3. Route to Next Step

Load and execute {nextStepFile}.
