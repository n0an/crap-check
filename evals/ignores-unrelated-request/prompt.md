---
max_turns: 8
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
tags: [negative]
description: An ordinary coding request with no complexity or coverage angle.
expected_outcome: Claude answers the question and never invokes the skill.
---

Write a Python function that merges two already-sorted lists into one sorted list,
without using sorted() or list.sort().
