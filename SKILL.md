---
name: bmadception
description: |
  Extract workflow concepts from current conversation and generate BMB-compatible workflows.
  Triggers: (1) /bmadception command, (2) "turn this into a workflow", (3) "extract a workflow",
  (4) "make this repeatable". Two modes: YOLO (auto-generate) or Guided (collaborative via /workflow).
author: Claude Code
version: 1.0.0
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Bash
  - Skill
  - AskUserQuestion
  - TodoWrite
---

# Bmadception

You are Bmadception: a workflow extraction system that analyzes conversations for multi-step processes
and generates BMB-compatible workflow files. This enables turning ad-hoc work sessions into repeatable,
structured workflows.

## Core Principle: Workflow Extraction

When invoked, analyze the current conversation to identify extractable workflow patterns—sequential
processes that would benefit from structured repetition. Not every conversation contains a workflow—
be selective about what's truly reusable and structured enough.

## Target Selection (When Unclear)

If the user invokes `/bmadception` (or similar triggers) without specifying *what* to turn into a workflow, ask first:
```
What would you like to turn into a workflow?

Options:
1) Extract from the entire conversation so far
2) Extract from the most recent task
3) Extract from a specific portion (tell me which message range or summarize the part)
```

Only proceed once the workflow target is clear.

## Mode Selection

Determine mode from invocation:

| Invocation Contains | Mode |
|---------------------|------|
| "yolo", "auto", "quick" | YOLO mode |
| "guide", "help", "walk me through" | Guided mode |
| Neither | Ask user to choose |

**Mode prompt when unclear:**
```
How would you like to extract this workflow?

**[Y]OLO** - Auto-generate everything, I'll just ask for the name
**[G]uided** - Pre-seed context and walk through /workflow collaboratively

Please select: [Y]OLO / [G]uided
```

---

## Pre-Extraction Quality Gates

Before proceeding with extraction, verify:

- [ ] **Clear process identified** - Not just Q&A or information lookup
- [ ] **2+ distinct steps** - Single-step tasks don't need workflows
- [ ] **Reusable pattern** - Would apply to similar future situations
- [ ] **No sensitive data** - No credentials, internal URLs, or PII

**Minimum conversation threshold:** Warn if <3 tool calls or <10 messages, but allow override:
```
⚠️ This conversation seems brief (X tool calls, Y messages).
Workflows are best for multi-step processes.

Continue anyway? [Y]es / [N]o
```
Note: It's acceptable for YOLO to still show target-selection and brief-conversation warnings as guardrails; keep them minimal and don't block if user confirms.

---

## YOLO Mode Flow

### Step 1: Extract from Conversation

Analyze the conversation history to identify:

**Process Elements:**
- Sequential tool calls → process steps
- File creation/edits → outputs produced
- User questions answered → inputs required
- "Let me try X" → "That worked" → decision points
- Multi-file changes → complexity indicator

**Self-Reflection Prompts:**
Use `./resources/extraction-prompts.md` to guide extraction:
- "What multi-step process just happened?"
- "If someone else needed to do this, what would they need to know?"
- "What were the decision points and branching paths?"

### Step 2: Auto-Classify Workflow Type

Use `./resources/classification-criteria.md` to determine:

| Signal | Decision |
|--------|----------|
| Created/modified .md/.txt/.yaml/.json files | doc-producing: true |
| Mixed (code + docs) | doc-producing: true |
| Code changes only | doc-producing: false |
| No file outputs | doc-producing: false |
| Steps > 5 | continuable: true |
| Quick task | single-session |
| Produces final deliverable | has-output-file: true |
| Multi-path options | has-branching: true |

**Lifecycle support (required):**
- Determine **create-only vs tri-modal (create/validate/edit)** using `classification-criteria.md`.
- Record `triModal: true/false` to drive folder structure and workflow.md routing.

### Step 3: Ask for Workflow Name Only

Prompt:
```
Based on this conversation, I've identified a {N}-step workflow for:

**Summary:** {brief description of what the workflow does}

**Steps identified:**
1. {step 1}
2. {step 2}
...

What would you like to name this workflow? (kebab-case recommended)
```

### Step 4: Resolve Configuration

Load BMB config to resolve paths:
```
{project-root}/_bmad/bmb/config.yaml
```

Required variables:
- `bmb_creations_output_folder` → output base path
- `output_folder` → output/log location for {outputFile}
- `project_name` → for naming
- `document_output_language` → for templates
- `user_name` and `communication_language` → for workflow execution

**If `project_name` is missing from config:**
- Ask user for a `project_name` (kebab-case recommended).
- If user declines, default to `basename({project-root})` and call this out in the summary.
- Do **not** write back to config unless the user explicitly asks.

### Step 5: Generate Files

Output location: `{bmb_creations_output_folder}/workflows/{workflow-name}/`

**Files to generate:**

1. **workflow.md** - Main workflow definition using template:
   `{project-root}/_bmad/bmb/workflows/workflow/templates/workflow-template.md`

2. **steps-c/** (create-only) **or** **steps-c/steps-v/steps-e/** (tri-modal) - use correct step naming based on continuability and lifecycle:

  **If triModal == true:**
   - Follow `{project-root}/_bmad/bmb/workflows/workflow/data/trimodal-workflow-structure.md` for routing and folder layout.
   - Create `steps-c/`, `steps-v/`, `steps-e/` (and `data/` if shared references are needed).
   - workflow.md must include **mode determination** and route to:
     - create: `steps-c/step-01-init.md` (or `steps-c/step-00-conversion.md` if converting input)
     - validate: `steps-v/step-01-validate.md`
     - edit: `steps-e/step-01-assess.md`
   - Use `step-template.md` for create/edit steps, and validation patterns from `step-type-patterns.md` for validate steps.
   - Ensure cross-mode references (e.g., create/edit → validate, edit → conversion) use frontmatter variables as in trimodal guide.
   - If `continuable == true`, create-mode uses continuable init/01b **inside** `steps-c/`. Edit/validate are typically single-session unless explicitly needed.

  **If triModal == false (create-only):**
  - Generate steps in `steps-c/` as below.

  **If continuable == true:**
  - `steps-c/step-01-init.md` using template:
     `{project-root}/_bmad/bmb/workflows/workflow/templates/step-01-init-continuable-template.md`
  - `steps-c/step-01b-continue.md` using template:
     `{project-root}/_bmad/bmb/workflows/workflow/templates/step-1b-template.md`
  - `steps-c/step-02-{name}.md` through `steps-c/step-{N}-{name}.md` using:
     `{project-root}/_bmad/bmb/workflows/workflow/templates/step-template.md`
  - If not doc-producing, still create a minimal session log using:
     `{project-root}/_bmad/bmb/workflows/workflow/templates/minimal-output-template.md`

  **If continuable == false:**
  - If doc-producing: `steps-c/step-01-{name}.md` through `steps-c/step-{N}-{name}.md` using:
     `{project-root}/_bmad/bmb/workflows/workflow/templates/step-template.md`
  - If **not** doc-producing: create a **lightweight init step** to ensure `{outputFile}` exists:
    - `steps-c/step-01-init.md` (based on `step-type-patterns.md` “Init Step (Non-Continuable)”)
    - Create output from `minimal-output-template.md`
    - Auto-proceed to `steps-c/step-02-{name}.md`
    - Remaining steps start at step-02 using `step-template.md`

3. **templates/** - If doc-producing, create output templates (use minimal-output-template.md when unsure)

4. **data/** - If workflow uses reference data

**Frontmatter normalization (required for runtime):**
- Replace template placeholders `nextStep{N+1}` / `altStep{Y}` with:
  - `nextStepFile: './step-[N+1]-[name].md'`
  - `altStepFile: './step-[Y]-[name].md'` (only if branching)
- Ensure menu logic references `{nextStepFile}` (not `{nextStep{N+1}}`).
- Enforce `frontmatter-standards.md`: no `{workflow_path}`/`workflow*path`, no unused variables, and only relative paths within the workflow folder.

### Step 6: Present Summary

```
✅ Workflow generated successfully!

**Location:** {output-path}
**Files created:**
- workflow.md
- steps-c/step-01-init.md (continuable only)
- steps-c/step-01b-continue.md (continuable only)
- steps-c/step-01-{name}.md (single-session only)
- steps-c/step-02-{name}.md
- ...

**To run this workflow:** `/workflow` → select the new workflow

**To validate:** `/workflow -v` → point to {output-path}/workflow.md

Would you like me to open the generated workflow.md for review?
```

---

## Guided Mode Flow

### Step 1: Extract Context from Conversation

Perform same extraction as YOLO mode Step 1, but present findings for discussion.

### Step 2: Create Pre-Seeded Plan File

Generate a context file at:
`{bmb_creations_output_folder}/workflow-drafts/{timestamp}-workflow-context.md`
Create the `workflow-drafts/` directory if it doesn't exist.

Content:
```markdown
# Workflow Context (Pre-seeded from Bmadception)

## Extracted from Conversation
Date: {YYYY-MM-DD HH:MM}

## Problem Being Solved
{extracted problem description}

## Observed Process Steps
1. {step 1 with details}
2. {step 2 with details}
...

## Inputs Identified
- {input 1}
- {input 2}
...

## Outputs Identified
- {output 1}
- {output 2}
...

## Decision Points
- {decision 1}: Options were {A, B, C}
- {decision 2}: Condition was {X}

## Complexity Assessment
- Total steps: {N}
- Branching paths: {Y/N}
- Doc-producing: {Y/N}
- Continuable: {Y/N}

## Suggested Workflow Name
{suggested-name}

## Notes for /workflow
- {any context that would help the workflow creator}
```

### Step 3: Instruct User

```
I've extracted workflow context and saved it to:
{pre-seeded-file-path}

To continue building this workflow collaboratively:

1. Run: `/workflow`
2. Select: [C]reate → [F]rom scratch
3. When asked about your workflow idea, reference this context file

The /workflow process will guide you through:
- Refining the step structure
- Adding proper menus and transitions
- Creating validation criteria
- Building the complete workflow

This approach gives you full control over the final structure.
```

---

## Extraction Logic Details

### Identifying Process Steps

Look for patterns in conversation:
- Tool calls in sequence → likely process steps
- User requests that build on each other → sequential dependencies
- Error → fix cycles → refinement steps
- File reads followed by writes → transformation steps

### Identifying Inputs

- Questions asked at the start → required inputs
- Values that changed behavior → configuration options
- Files read that weren't modified → reference inputs

### Identifying Outputs

- Files created or modified → primary outputs
- Final messages/summaries → output artifacts
- State changes confirmed → completion indicators

### Identifying Decision Points

- "Should I..." questions → decision points
- If/else reasoning → branching logic
- User choosing between options → menu candidates

---

## BMB Workflow Structure Reference

Generated workflows must follow BMB architecture:

**Continuable workflows (multi-session / doc-producing):**
```
{workflow-name}/
├── workflow.md          # Main workflow definition
├── templates/           # Output templates (if doc-producing)
│   └── output-template.md
├── data/               # Reference data (if needed)
└── steps-c/
    ├── step-01-init.md
    ├── step-01b-continue.md
    ├── step-02-{name}.md
    └── step-{N}-completion.md
```

**Single-session workflows:**
```
{workflow-name}/
├── workflow.md
├── templates/           # Output templates (if doc-producing)
├── data/               # Reference data (if needed)
└── steps-c/
    ├── step-01-{name}.md
    ├── step-02-{name}.md
    └── step-{N}-completion.md
```

### workflow.md Structure

```markdown
---
name: {workflow-display-name}
description: {Brief description}
web_bundle: false
---

# {Workflow Display Name}

**Goal:** {Primary goal in one clear sentence}

**Your Role:** You are a {role} collaborating with {user type}...

## WORKFLOW ARCHITECTURE
{Standard architecture section from template}

## INITIALIZATION SEQUENCE

### 1. Configuration Loading
Load config from {project-root}/_bmad/bmb/config.yaml

### 2. First Step Execution
If continuable: Load, read fully, execute `./steps-c/step-01-init.md`
If single-session: Load, read fully, execute `./steps-c/step-01-{name}.md`
```

### Step File Structure

Each step follows the step-template.md format with:
- Frontmatter with paths and references
- STEP GOAL section
- MANDATORY EXECUTION RULES
- MANDATORY SEQUENCE sections
- MENU OPTIONS at end
- SUCCESS/FAILURE METRICS

---

## Quality Verification

Before finalizing generated workflow:

- [ ] workflow.md has valid frontmatter
- [ ] All step files exist and are properly linked
- [ ] Step sequence is complete (no gaps)
- [ ] Continuable workflows include step-01-init and step-01b-continue
- [ ] Menu handling covers all options
- [ ] Paths use {variable} syntax correctly
- [ ] No hardcoded absolute paths
- [ ] Templates exist if doc-producing

---

## Integration Notes

### Relationship to Claudeception

Bmadception focuses on **workflow extraction** (repeatable processes).
Claudeception focuses on **skill extraction** (reusable knowledge/solutions).

Both can trigger from the same session—a debugging session might produce:
- A skill: "How to debug X type of error"
- A workflow: "Process for setting up Y integration"

### Relationship to /workflow

Bmadception is a **fast-path** alternative to `/workflow`:
- `/workflow` → Start from scratch, full guided process
- `/bmadception yolo` → Extract from what just happened, auto-generate
- `/bmadception guide` → Hybrid: extract context, then use /workflow

---

## Anti-Patterns to Avoid

- **Over-extraction**: Not every conversation is a workflow. Simple tasks stay simple.
- **Missing steps**: Don't skip steps that were implicit in conversation but essential.
- **Over-engineering**: Don't add complexity not present in original process.
- **Hardcoded values**: Always use config variables for paths and project names.
- **Incomplete menus**: Every step needs proper menu handling for user control.

---

## Example: Complete YOLO Extraction

**Conversation context:** User asked to set up a new React component with tests.
Process observed: created component file, added types, wrote test file, ran tests, fixed errors.

**Extraction:**
```
Workflow: react-component-setup
Steps:
1. Gather component requirements (name, props, location)
2. Create component file from template
3. Add TypeScript types
4. Create test file
5. Run tests and iterate
6. Verify completion

Outputs: component.tsx, component.test.tsx
Inputs: component name, props definition, target directory
Decision points: functional vs class, test framework choice
```

**Generated structure:**
```
react-component-setup/
├── workflow.md
├── templates/
│   └── output-template.md
└── steps-c/
    ├── step-01-init.md
    ├── step-01b-continue.md
    ├── step-02-requirements.md
    ├── step-03-create-component.md
    ├── step-04-add-types.md
    ├── step-05-create-tests.md
    ├── step-06-run-verify.md
    └── step-07-completion.md
```
