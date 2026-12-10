# LEAN: the book's moves, checked by Lean's kernel with no axioms

The moves this repo uses (isolate, mix, rate, theta, chain) are proved in Lean 4 with no axioms: no `propext`, no
`Quot.sound`, no `Classical.choice`. Two places hold the proofs:
- `carriers/lean/PropagationLogic.lean` in the **framework** repository: one file, Lean 4.36 core only. Run
  `lean PropagationLogic.lean`; every `#print axioms` line must print "does not depend on any axioms".
- the **PL-LEAN** repository: the full build, with its own arithmetic, the backward sweep, division and a C version.

The kill lines are in `docs/LEAN_KILL_LINES.md`.

| book move | Lean name | what is proved |
|---|---|---|
| reading (value; rate slot) | `PL.Reading` | a pair of integers |
| isolate | `PL.Diary.isolate` | (v; 1) |
| mix | `PL.Reading.mix`, `PL.Diary.mix_matrix_full` | (a;b)(c;d) = (ac; ad + bc); also a 2×2 product in all four entries. The 0 below the diagonal says no route goes back from the rate slot to the value. |
| rate, theta | `PL.Reading.rate`, `PL.Said.rateN` | the top's rate slot over the bottom's; a still bottom is theta, a named refusal that is never a number (`names_kept`) |
| chain | `PL.Diary.chain` | the middle cancels only as a nonzero common factor; with an unanchored middle the route is theta (`chain_middle_theta`) |
| a ratio to zero | `PL.Ratio.no_ratio_to_zero` | a ratio's bottom carries a proof that it is not 0 |
| the bathtub's `when` | `PL.Diary.room_runs_out` | (32; −2) runs out at 16; a still tub is theta |
| x⁵ at 4 | `PL.Diary.rate_of_x5` | mixes to (1024; 1280) |

Beside them, `PL.Junk` shows Lean's own `/`: `1/0 = 2/0` is a theorem there. The ratio slot is answered with a
value, which is what this repo's theta refuses.

## What PL-LEAN adds, and what it means on a chip

- **A backward sweep.** Send a seed against the arrows of a graph of pins, +, × and /, and it gives the same rates as
  isolating each pin and mixing forward. This is proved for every graph. Its outputs agree with reverse-mode
  differentiation's; what each takes as primitive differs (rigor `docs/CONFLATIONS.md` M3). A C tape (int64, no heap, no float) agrees with Lean and Python on 300 graphs.
- **Division by "a ratio is formed only between two readings".** Nodes carry a top and a bottom; a division swaps
  them; the one ratio is read at the end. Theta must still be checked at every division node: in 1/(1/0) the zero
  lands in a top, and a ratio read only at the end prints 0 where there is no value. Proved in Lean and shown in C.
  For sketches: refuse at the division, not only at the mouth.
- **Two refusals are not one.** Leaving the int64 alphabet is "overflow", not theta. Theta means no anchor; overflow
  means a value outside the alphabet.

Not in the Lean files (UNPAID): the mouth, carries, headings, latches, Q16 bottoms, anything on a board.
