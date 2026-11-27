---
max_turns: 12
timeout_seconds: 360
allowed_tools: [Read, Glob, Grep, Skill]
tags: [scoring]
description: The case where more tests cannot help, because at full coverage CRAP collapses to complexity.
expected_outcome: Explains that the score is now entirely complexity and the fix is to split the function, not to add tests.
---

Our threshold is 6, and the checker still flags `buildIndex` in the indexer even
though that function is at 100% test coverage. Its cyclomatic complexity is 30.
What do I actually do about it?
