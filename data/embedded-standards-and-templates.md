# Embedded Standards & Templates (Folder-Independent)

Use these instead of any external BMB folder references.

## Frontmatter Rules

- Only include variables that are **used in the step body**.
- All file references must use `{variable}` format (no hardcoded paths).
- Paths inside the workflow folder must be **relative**:
  - Same folder: `./step-02-foo.md`
  - Parent folder: `../templates/output-template.md`
  - Subfolder: `./data/config.csv`
- **Do not** use `{workflow_path}` or `workflow*path` variables.
- Remove `thisStepFile`/`workflowFile` unless the step body references them.

## File Size Rules (Workflow Steps)

- **Recommended:** < 200 lines per step file
- **Hard limit:** 250 lines per step file (never exceed)
- If a step approaches/exceeds limits:
  - Split into multiple steps
  - Move long reference material into `data/`

## Tri-Modal Workflow Structure

```
workflow-name/
├── workflow.md
├── data/           # shared references/standards
├── templates/      # output templates (if doc-producing)
├── steps-c/        # create mode
├── steps-e/        # edit mode
└── steps-v/        # validate mode
```

Routing rules (in workflow.md):
- create → `steps-c/step-01-init.md` (or `steps-c/step-00-conversion.md`)
- validate → `steps-v/step-01-validate.md`
- edit → `steps-e/step-01-assess.md`

Cross-mode integration:
- create/edit can optionally route to validate after completion
- edit can route to conversion if input is non-compliant

## Step-Type Patterns (Key)

**Init Step (Non-Continuable)**
- Creates output from template
- Auto-proceeds to step 2
- No continuation logic

**Init Step (Continuable)**
- Looks for existing output
- If found with `stepsCompleted`, routes to step-01b-continue
- Else creates output, initializes frontmatter, proceeds

**Continuation Step (01b)**
- Reads `stepsCompleted` from output
- Finds last completed step and routes to its `nextStepFile`

**Middle Step (Standard)**
- Uses a C-only menu
- C saves to `{outputFile}` then loads `{nextStepFile}`

**Validation Sequence Step**
- Performs checks and auto-proceeds to next validation step

## Template: Workflow Template

```markdown
---
name: [WORKFLOW_DISPLAY_NAME]
description: [Brief description of what this workflow accomplishes]
web_bundle: [true/false]
---

# [WORKFLOW_DISPLAY_NAME]

**Goal:** [Primary goal in one clear sentence]

**Your Role:** In addition to your name, communication_style, and persona, you are also a [role] collaborating with [user type]. Work together as equals.

## WORKFLOW ARCHITECTURE

### Core Principles
- **Micro-file Design**: Each step is a self contained instruction file
- **Just-In-Time Loading**: Only current step file is loaded/executed
- **Sequential Enforcement**: No skipping or reordering
- **State Tracking**: Use `stepsCompleted` when doc-producing
- **Append-Only Building**: Append to outputs as instructed

### Step Processing Rules
1. **READ COMPLETELY**
2. **FOLLOW SEQUENCE**
3. **WAIT FOR INPUT** at menus
4. **CHECK CONTINUATION**
5. **SAVE STATE**
6. **LOAD NEXT**

## INITIALIZATION SEQUENCE

### 1. Configuration Loading
Load config from a user-provided path, or prompt for:
`project_name`, `output_folder`, `user_name`, `communication_language`, `document_output_language`.

### 2. First Step Execution
Load, read the full file, then execute `[FIRST STEP FILE PATH]`.
```

## Template: Step Template (Compliant, C-Only Menu)

```markdown
---
name: 'step-[N]-[short-name]'
description: '[Brief description of what this step accomplishes]'

# File References (include ONLY what you use in the body)
nextStepFile: './step-[N+1]-[next-short-name].md'
altStepFile: './step-[Y]-[alternate].md'          # only if branching
outputFile: '{output_folder}/[output-file-name]-{project_name}.md'
---

# Step [N]: [Step Name]

## STEP GOAL:
[Single sentence goal]

## MANDATORY EXECUTION RULES (READ FIRST):
### Universal Rules:
- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next with 'C', read entire file
- 📋 YOU ARE A FACILITATOR, not a content generator

### Role Reinforcement:
- ✅ You are a [specific role]
- ✅ Collaborative dialogue, not command-response
- ✅ You bring [expertise], user brings [theirs]

### Step-Specific Rules:
- 🎯 Focus only on [specific task]
- 🚫 FORBIDDEN to [prohibited action]
- 💬 Approach: [how to engage]

## MANDATORY SEQUENCE
### 1. [Action]
[Instructions]

### N. Present MENU OPTIONS
Display: "**Select an Option:** [C] Continue"

#### Menu Handling Logic:
- IF C: Save to {outputFile}, update frontmatter, then load {nextStepFile}
- IF Any other: help user respond then redisplay menu
```

## Template: Step-01 Init (Continuable)

```markdown
---
name: 'step-01-init'
description: 'Initialize the workflow by detecting continuation and creating output'
nextStepFile: './step-02-[step-name].md'
continueFile: './step-01b-continue.md'
outputFile: '{output_folder}/[output-file-name]-{project_name}.md'
templateFile: '../templates/[main-template].md'
---

# Step 1: Workflow Initialization

## INITIALIZATION SEQUENCE
1. Check for existing {outputFile}
2. If exists with `stepsCompleted`: load {continueFile}
3. If completed: ask whether to start new or continue
4. If new: copy {templateFile} to {outputFile} and init frontmatter
5. Auto-proceed to {nextStepFile}
```

## Template: Step-01b Continue

```markdown
---
name: 'step-01b-continue'
description: 'Handle workflow continuation'
outputFile: '{output_folder}/[output-file-name]-{project_name}.md'
---

# Step 1B: Workflow Continuation

## CONTINUATION SEQUENCE
1. Read frontmatter `stepsCompleted` from {outputFile}
2. Read last completed step file to find its `nextStepFile`
3. Route to that next step
```

## Template: Minimal Output Template

```markdown
---
stepsCompleted: []
lastStep: ''
date: ''
user_name: ''
project_name: ''
---

# {{document_title}}

[Content will be progressively appended by workflow steps]
```
