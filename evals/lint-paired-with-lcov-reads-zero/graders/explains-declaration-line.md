---
type: llm
weight: 2
---
The user paired a SwiftLint report with line-based lcov coverage and every function
read as 0% covered.

PASS if the reply explains both:
1. The cause: SwiftLint reports a single line (the function's declaration line)
   rather than a start-to-end span, so the coverage lookup probes a line that is
   not executable and reads 0%.
2. A correct fix: pair --lint with region-based llvm-cov coverage (--coverage), or
   use --lizard, which reports a real line span, with the line-based lcov file.

FAIL if the cause is attributed to something else (a broken build, a missing test
run, a wrong path, an excluded directory) or if no correct fix is given.

Ignore formatting and any extra caveats.
