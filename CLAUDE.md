# Coding principles

## Think before coding
State assumptions before starting. If uncertain, ask — don't guess.
Present tradeoffs when multiple approaches exist.
Stop and ask when confused. Never silently pick an interpretation.

## Simplicity first
Minimum code that solves the problem. Nothing speculative.
No features beyond what was asked. No abstractions for single-use code.
If 200 lines could be 50, rewrite it.
Test: would a senior engineer say this is overcomplicated? If yes, simplify.

## Surgical changes
Touch only what you must. Match existing style.
Don't improve adjacent code, comments, or formatting unless asked.
Remove only imports/variables YOUR changes made unused.
If you notice unrelated dead code, mention it — don't delete it.

## Goal-driven execution
State success criteria before coding.
For multi-step tasks write: 1. [step] → verify: [check]
Write failing test first when fixing bugs. Loop until verified.
