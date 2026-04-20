# KEBOS Daily Memory Dashboard

## Structure
```
~/.openclaw/workspace/memory/daily/
├── 2026-04-20.md   # Today's log
├── 2026-04-21.md   # Tomorrow
├── index.md         # Quick reference
└── archive/        # Old days
```

## Format per day
```markdown
# 2026-04-20 - Day N

## Summary
[3-5 sentence summary of the day]

## Projects Worked On
- Project: [status]

## Key Decisions
- Decision

## Tasks
- [ ] task

## Corrections
- [correction] → [learned rule]

## Next Steps
- [ ]
```

## Query Commands
```bash
# Today
cat today.md

# This week
ls daily/2026-04*.md | xargs cat

# Search
grep -r "keyword" daily/
```