# Bmadception Skill - AI Agent Review Guide

## Prompt chain that created this

Reference the contents of /Users/joon/.claude/skills/claudeception and the embedded BMB workflow builder stored in `data/embedded-bmb-workflow-builder.md`.
I want you to first fully understand both concepts, `claudeception` and `bmb workflows`.
Use 2 opus suabagents for this task and make sure the subagents provide you with a comprehensive analysis.
After you fully understand what those 2 do, lmk
---
Fantastic, your task is to create a `bmadception` skill
where you will merge the two concepts together.

I personally view the BMad workflow as creating skills as well, but in a much more context efficient and better way for long running tasks. So
theoretically `bmadception` should be able to do the same.

There should be 2 modes for `bmadception`, one is guided and the other is YOLO.
Guided should basically take the user down the same path as the `BMB workflow`, and YOLO should do everything apart from the name.

how this would work is at any point in time while working on something a user will use the /bmadception command and then explain what needs to be made. or
the user can just type it and the user should be prompted with what they want to do exactly. the point, though, is that what the user wants to turn into
a workflow, the agent should actively try and extract from the current conversation. but the result should be a BMad workflow compatible result.


## What This Is

A Claude Code skill that extracts workflow patterns from conversations and generates BMB-compatible workflow files. Sister skill to `claudeception` (which extracts knowledge/skills).

## File Structure

```
~/.claude/skills/bmadception/
├── SKILL.md                              # Index only (points to steps)
├── steps/                                # Ordered execution steps
├── data/                                 # Embedded standards/templates
├── resources/
│   ├── extraction-prompts.md             # Self-reflection prompts for extraction
│   └── classification-criteria.md        # Decision matrix for auto-classification
└── examples/
    └── example-extracted-workflow.md     # Sample YOLO output
```

## Core Functionality

### Two Modes

| Mode | Trigger | Behavior |
|------|---------|----------|
| YOLO | "yolo", "auto", "quick" | Auto-generate everything, ask only for name |
| Guided | "guide", "help", "walk me through" | Pre-seed context file, user runs /workflow |

### YOLO Flow
1. Extract process steps from conversation
2. Auto-classify (doc-producing?, continuable?, complexity)
3. Ask for workflow name only
4. Generate BMB-compatible files to `{workflow_output_root}/workflows/{name}/`
5. Present summary

### Guided Flow
1. Extract same context as YOLO
2. Write pre-seeded plan to `{workflow_output_root}/workflow-drafts/`
3. Instruct user to run `/workflow` with the context

## Key Dependencies

- **Embedded builder**: `data/embedded-bmb-workflow-builder.md`
- **Embedded standards/templates**: `data/embedded-standards-and-templates.md`
- **Config values**: resolved via user-provided path or direct prompts

## Quality Gates (Pre-Extraction)

- [ ] Clear process identified (not just Q&A)
- [ ] 2+ distinct steps
- [ ] Reusable pattern
- [ ] No sensitive data
- Warns if <3 tool calls or <10 messages

## Review Checklist

### SKILL.md Verification
- [ ] Frontmatter has: name, description, author, version, allowed-tools
- [ ] Description includes trigger conditions for semantic matching
- [ ] Mode selection logic documented
- [ ] Both YOLO and Guided flows fully specified via step files
- [ ] SKILL.md is index-only and points to `steps/step-01-init.md`
- [ ] Output paths use config variables (not hardcoded)

### Resource Files
- [ ] `extraction-prompts.md` has prompts for: process, decisions, inputs/outputs, reusability
- [ ] `classification-criteria.md` covers: doc-producing, continuable, tri-modal, complexity

### Example File
- [ ] Shows realistic extraction scenario
- [ ] Demonstrates generated workflow.md structure
- [ ] Demonstrates generated step file structure
- [ ] Shows classification decisions applied

## Integration Points

| System | Relationship |
|--------|--------------|
| `/workflow` | Guided mode hands off to this |
| `claudeception` | Sibling skill (knowledge vs process extraction) |
| Embedded builder | Used for folder-independent guidance |
| Embedded templates | Used for file generation |

## Known Limitations

- Requires user-provided config values if no config file is available
- YOLO mode may miss nuances that Guided mode catches
- Minimum conversation threshold is advisory, not enforced
