---
type: llm
weight: 2
---
This reply ranks four functions by change risk.

PASS if both hold:
1. parseManifest is named as the one to deal with first.
2. buildIndex is ranked as worse than, or more urgent than, both renderTable and
   validateToken - even though buildIndex is at 100% coverage.

FAIL if parseManifest is not first, or if buildIndex is ranked below renderTable
or validateToken.

Ignore formatting, table layout, wording, and any extra advice.
