# bmadception

A Claude Code skill that extracts reusable workflows from conversations and generates BMB-compatible workflow files.

## What It Does

Bmadception watches your work sessions and captures multi-step processes you perform. Instead of repeating complex tasks manually, it turns them into structured, repeatable workflows.

**The problem:** You just spent 20 minutes setting up an API endpoint, configuring tests, and wiring everything together. Next time you need to do this, you'll have to remember all those steps again.

**The solution:** Run `/bmadception` and get a complete workflow file you can reuse forever.

## How It Works

### Two Modes

**YOLO Mode** (default) — Fully automatic generation:
1. Analyzes your conversation for process patterns
2. Auto-classifies the workflow type
3. Asks only for a workflow name
4. Generates complete BMB-compatible files

**Guided Mode** — Collaborative refinement:
1. Extracts context into a draft file
2. Hands off to `/workflow` for interactive editing

### Triggers

- `/bmadception` command
- "Turn this into a workflow"
- "Extract a workflow from this"
- "Make this repeatable"

## Quality Gates

Bmadception validates that extracted workflows meet minimum criteria:
- Clear process identified (not just Q&A)
- 2+ distinct steps
- Reusable pattern (not one-off)
- No sensitive data exposure

Advisory thresholds warn (but don't block) if conversation has <3 tool calls or <10 messages.

## Classification

Workflows are auto-classified by:
- **Doc-producing** — Creates documentation alongside code
- **Continuable** — Supports multi-session execution
- **Tri-modal** — Supports create/validate/edit modes
- **Complexity** — Simple, medium, or complex based on steps and branching

## File Structure

```
bmadception/
├── SKILL.md                 # Main skill definition
├── REVIEW.md                # Quality criteria and review notes
├── examples/
│   └── example-extracted-workflow.md
└── resources/
    ├── extraction-prompts.md      # Self-reflection prompts
    └── classification-criteria.md # Auto-classification matrix
```

## Requirements

- Claude Code
- BMB workflow system (for output compatibility)
- `config.yaml` with workflow paths configured

## Related

- **claudeception** — Extracts reusable knowledge/skills from sessions
- **/workflow** — Interactive workflow creation (used by Guided mode)

## License

MIT
