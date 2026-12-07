# Kill lines for docs/LEAN.md (sealed before the run they govern)

The claim: `carriers/lean/PropagationLogic.lean` (framework repository, Lean 4.36 core, no Mathlib)
proves the book's moves listed in docs/LEAN.md with no axioms.

It is false if any of these happens on `lean PropagationLogic.lean`:
1. The file does not compile.
2. Any of the 14 `#print axioms` lines prints an axiom (propext, Quot.sound, Classical.choice, sorryAx or any other)
   in place of "does not depend on any axioms".
3. Fewer than 14 such lines are printed.

What the check cannot see:
- whether the Lean statements say what the book means; that is read by a person, not by the kernel;
- anything on a board;
- the mouth, carries, headings and latches, which are not in the file (UNPAID).
