---
name: bmadception
description: |
  Extract workflow concepts from current conversation and generate BMB-compatible workflows.
  Triggers: (1) /bmadception command, (2) "turn this into a workflow", (3) "extract a workflow",
  (4) "make this repeatable". Two modes: YOLO (auto-generate) or Guided (collaborative via /workflow).
author: Claude Code
version: 1.1.0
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

## Execution Model (Strict)

- **SKILL.md is the index**. It must remain short and point to ordered step files.
- **Execute step files in order**. Do not skip steps unless the step explicitly routes you.
- **Read the entire step file** before taking action.
- **No parallel execution** of steps.

## File Size Rules (Skill Steps)

- **Recommended:** < 200 lines per step file
- **Hard limit:** 250 lines per step file (never exceed)
- If a step approaches/exceeds limits:
  - Split into multiple steps
  - Move long reference material into `data/`

## Folder Layout

```
~/.claude/skills/bmadception/
├── SKILL.md                  # Index only
├── steps/                    # Ordered execution steps
├── data/                     # Embedded standards/templates
├── resources/                # Extraction prompts + classification criteria
└── examples/                 # Example outputs
```

## Start Here

Load and execute: `./steps/step-01-init.md`

## Key References

- Embedded builder: `./data/embedded-bmb-workflow-builder.md`
- Embedded standards/templates: `./data/embedded-standards-and-templates.md`
- Extraction prompts: `./resources/extraction-prompts.md`
- Classification criteria: `./resources/classification-criteria.md`
- Example output: `./examples/example-extracted-workflow.md`
