---
max_turns: 12
timeout_seconds: 360
allowed_tools: [Read, Glob, Grep, Skill]
tags: [troubleshooting]
description: A trap documented only in this skill - SwiftLint reports a declaration line, not a span, so line-based coverage reads every function as 0%.
expected_outcome: Names the declaration-line cause and the correct pairing.
---

I ran this on our iOS app:

```
python3 scripts/crap.py --lint .crap/lint.json --lcov .crap/coverage.info --threshold 6
```

Every single function came back at 0% coverage, including ones I know for a fact
are covered by tests. What is going on?
