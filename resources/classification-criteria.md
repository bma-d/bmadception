# Workflow Classification Criteria

Decision matrix for auto-classifying extracted workflows.

## Doc-Producing Classification

| Signal | Result |
|--------|--------|
| Created/modified .md, .txt, .yaml, .json files | doc-producing: true |
| Only code changes (.ts, .js, .py, etc.) | doc-producing: false |
| Mixed (code + docs) | doc-producing: true |
| No file outputs | doc-producing: false |

## Continuable (Multi-Session) Classification

| Signal | Result |
|--------|--------|
| Total steps > 5 | continuable: true |
| Contains "wait for X" or async operations | continuable: true |
| Natural break points identified | continuable: true |
| Quick task (< 3 steps) | single-session |
| Linear, no breaks | single-session |

## Tri-Modal Assessment

| Signal | Modes Needed |
|--------|--------------|
| Creates new outputs | Create mode |
| Validates existing work | Validate mode |
| Modifies existing structure | Edit mode |
| All above patterns | Full tri-modal |

## Complexity Indicators

| Signal | Complexity |
|--------|------------|
| 1-3 steps | Simple |
| 4-7 steps | Medium |
| 8+ steps | Complex |
| Branching paths | +1 complexity |
| External dependencies | +1 complexity |
| User decisions required | +1 complexity |

## Output Type

| Pattern | Output Type |
|---------|-------------|
| Single deliverable file | Single output |
| Multiple related files | Multi-output |
| State change only | No artifact |
| Report/summary | Report output |
