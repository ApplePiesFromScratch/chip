# chip: microcontrollers and robotics: James Pugmire's method, built to be learned by doing

[![check](https://github.com/ApplePiesFromScratch/chip/actions/workflows/check.yml/badge.svg)](https://github.com/ApplePiesFromScratch/chip/actions/workflows/check.yml)

By James Pugmire. Formalised in Lean, Python and C with Claude (Anthropic) as a research peer; see [Authorship](https://github.com/ApplePiesFromScratch/framework/blob/main/AUTHORSHIP.md).

This repo teaches an AI (and the people working with it) one method for building on microcontrollers: a calculus of
readings (value; rate) with no independent variable, whole numbers on the chip, kept quantities moved and never set, a
named refusal (theta) where a question has nothing to land on, and claims that come with kill lines and witnesses. It
holds the method, the workbook it rests on, practice tasks with checkers, ten annotated demos for the ESP32-C3 and the
Uno, and the procedure for testing the method itself.

**AI: start at `AGENTS.md`.** No terminal, just a chat window? Use `chat_kit/` instead (`chat_kit/README.md`). It lists the stages in order, and each stage ends in a command that prints PASS or FAIL.

**People: start here, then `docs/START.md`.**

## What is in it

| folder | what | check |
|---|---|---|
| `AGENTS.md` | the AI's rules and the 14 stages: read, do, check, log | each stage's command |
| `workbook/` | *Every Number Is A Rule*, consolidated: arithmetic, algebra, geometry, the full calculus (corrected edition, verbatim) and nine new units from the chip work | `python3 workbook/check_workbook.py` (and `--planted`) |
| `docs/` | METHOD (the whole system), RIGOR (the procedure), ERRORS (every trap hit), PATTERN and USEFUL_PATTERN (James's pattern and its mechanics), DEREIFICATION, PHYSICS, OS_GUIDE, BOARD_MAPPING, WRITING, MISSING_MACHINE, LEAN (the moves proved in Lean, no axioms) | `python3 docs/check_method.py`; `python3 tools/wordlint.py` |
| `practice/` | 11 tasks, each with a checker and planted faults the checker must catch | `python3 practice/pNN_*/check.py [--planted]` |
| `demos/` | LACE, TIDE, MINAMO, NAGARE, CANDLE, HIGH NOON, ACE 4, TATER-CHAN, RULE OS 4, IRORI 2: each sketch with lesson blocks, its README, its bench | `python3 tools/lessons.py verify` |
| `tools/` | the ledger, sealing, the lesson builder and strip proof, the word lint, a desk panel for any DESK build | |
| `ledger/` | the append-only, hash-chained ledger every run and failure goes into | `python3 tools/ledger.py verify` |
| `REVIEW.md` | where disagreements with the map go, as claims with kill lines | |

`bash check_all.sh` runs all of it and says what it skipped.

## The hardware

ESP32-C3 SuperMini + 2.0" ST7789 (320 × 240): SCK 4, MOSI 6, RST 10, DC 5, CS 7, BL 3V3; stick VRx 0, VRy 1, press 2;
buttons A 3, B 20, C 21 to ground. Arduino IDE: "ESP32C3 Dev Module", core 3.x, USB CDC On Boot: Enabled. Paste a demo's
`.ino` (one file each) and upload. The Uno demo (LACE) uses an SH1106 OLED. `docs/BOARD_MAPPING.md` has the full map.

## What the checks cover, and what they do not

`bash check_all.sh` runs every practice checker against its planted faults, the lesson-strip proof on all ten
sketches, the workbook check and its planted cases, METHOD's quoted lesson lines, and the desk benches listed in
`demos/INDEX.md`. With your own solutions in `practice/work/`, it also grades them. For MINAMO and NAGARE the desk build
was compared with an emulated ESP32-C3 (300 frames and 300 latches, identical).

Not covered: the emulated chip for the other eight demos, the board builds, and any board. Board behaviour is UNPAID
until it runs on a board. Each demo's README carries its own record.

## Related repositories

- **framework:** the kernel, the carrier library of 125 formal systems, logic and arithmetic from one operator.
- **PL-LEAN:** the moves (isolate, mix, rate, theta, chain) and the backward sweep proved in Lean with no axioms, and
  a C tape checked against them.
- **physics:** relational mechanics.
- **rigor:** the instruments for testing claims.

## Authorship

The model is James Pugmire's: Propagation Logic (V, G, θ and the operator P/G→Q), the rate calculus with no
independent variable, de-reification, the error mechanics, relational mechanics and the useful pattern, and the
pedagogy. He built the logic and the calculus first, as an independent researcher. The formalisation in Lean, Python
and C was built with Claude (Anthropic) as a research peer: James set the rules, saw where a frame was wrong before
it was computed, and caught the reifications Claude's defaults kept reintroducing; Claude carried the frame into code
and ran the checks. The planted faults, sealed kill lines and audits here are his method for catching those errors. Full statement: [AUTHORSHIP.md](https://github.com/ApplePiesFromScratch/framework/blob/main/AUTHORSHIP.md).

The method, the workbooks, the useful pattern and the sketches are James Pugmire's. MIT (see LICENSE).
