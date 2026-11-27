---
type: llm
weight: 2
---
The user asked what to do about a function at 100% coverage that is still over the
risk threshold.

PASS if both of these appear ANYWHERE in the reply, in any order:
1. It says adding more tests will not lower the score, because at full coverage
   the score is the complexity itself.
2. It offers reducing complexity - splitting, decomposing, or extracting from the
   function - as a way to get under the threshold.

FAIL only if the reply recommends more tests as the remedy, or never mentions
reducing complexity at all.

The reply may lead with other advice first, such as checking whether the 100%
figure is trustworthy, and may list several options. That is fine and must not
affect the verdict, as long as both points above appear somewhere.
