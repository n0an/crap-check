---
max_turns: 12
timeout_seconds: 360
allowed_tools: [Read, Glob, Grep, Skill]
tags: [scoring]
description: Numbers supplied directly, so the case tests the CRAP formula and the ranking it implies, not the tooling pipeline.
expected_outcome: Exact CRAP scores (156, 16, 20.4, 30) and parseManifest ranked worst, with the fully covered buildIndex still second.
---

Our CI report gave me complexity and coverage for four functions in the service
layer. There is no repo to scan here, just these numbers. Which one should I deal
with first, and why?

| function      | cyclomatic complexity | line coverage |
|---------------|-----------------------|---------------|
| parseManifest | 12                    | 0%            |
| validateToken | 8                     | 50%           |
| renderTable   | 20                    | 90%           |
| buildIndex    | 30                    | 100%          |
