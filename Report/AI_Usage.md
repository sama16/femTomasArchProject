# AI Usage

We used **Claude (Anthropic)** as a programming and explanation assistant. It helped us
write a first version of the simulator from the project description, and later to extend,
simplify and explain the code. Every part was reviewed, run and tested by the team, and
much of it was rewritten at our request until we understood every line. The design
decisions (language, GUI style, bonuses, timing assumptions, simplifications) were made by
the team.

## AI assistance per file

| File / part | How AI was used | What the team did |
|---|---|---|
| `tomasulo.h` / `tomasulo.cpp` (Tomasulo + ROB core) | AI-assisted first version based on the project description, then refined at our request to cover every requirement and to be simpler and more readable. | Reviewed every stage (issue, execute, write, commit), traced Test 1 cycle by cycle by hand, decided what to simplify, and checked that every version gave the same results. |
| `isa.h` / `isa.cpp` (instruction set) | AI-assisted. | Reviewed and completed by Sherifa Badra; checked that the three tests give the same output. |
| `parser.h` / `parser.cpp` (assembler with labels, bonus #5) | AI-assisted first version; AI also checked our rewrite. | Rewritten by the team in a simpler style (Sherifa Badra). Our version also reports a line with only punctuation as an error. |
| `config.h` / `config.cpp` (hardware configuration, bonus #3) | AI-assisted, then simplified at our request. | Tested with `sample.cfg` (same results as the defaults) and with `MUL cycles=6` (Test 1 drops from 34 to 28 cycles). |
| `main.cpp` (console program) | AI-assisted, then rewritten step by step at our request. | Ran all three tests on Windows and compared the output with the expected results. |
| `gui/gui_main.cpp` (desktop GUI, bonuses #1 and #2) | AI-assisted, using SDL2, a library we had already used in a previous course project (the ZX16 simulator), together with Dear ImGui. Simplified twice at our request. | Chose the libraries and the final design (one pink screen with buttons and one table at a time), and tested every button and table on Windows. |
| `build.ps1` / `Makefile`, test programs | AI-assisted. | Built the project on Windows (Sama) and Mac (Sherifa); checked the expected test results by hand (for example the loop sum 10+20+30+40+50 = 150). |

## Main prompts

1. *"Based on the attached project description, help us set up the project structure and
   implement a first version of the Tomasulo simulator in C++, together with test
   programs."*
2. *"Help us add the bonus features: a simple educational desktop GUI using Dear ImGui and
   SDL2, and an option to configure the hardware from a file."*
3. *"Help us simplify and explain the code so it is easy to read and understand, without
   changing its behaviour, and check the parser we rewrote."*

## How we verified the work

- **Expected results by hand:** Test 1: M[3]=29, M[4]=-7, R7=6; Test 2: sum = 150;
  Test 3: M[2]=45, M[3]=-46. All match the simulator's output.
- **Cycle timing by hand:** we traced Test 1 cycle by cycle (34 cycles, IPC 0.324). For
  example, MUL can only start in cycle 8 because R2 is written in cycle 7, and ADD R4
  commits in cycle 22, after MUL, because commit is in order.
- **Regression testing:** after every simplification, the old and new versions were run on
  the three tests and on 300 automatically generated programs (with different start
  addresses and hardware settings); the outputs had to be identical.
- **Error handling:** wrong programs and wrong configuration files give clear error
  messages.
- **Platforms:** built and run on Windows and macOS; the GUI tables were checked against
  the console output.

## Decisions we made

- The description says "non-speculative" but also requires a ROB, a commit stage and branch
  prediction, so we kept the speculative version (always "not taken", flush at commit).
- Where details were not specified (when a STORE writes memory, how RET is handled), we
  chose a rule and listed it in `readme.txt`.
- We asked for the core and the GUI to be simplified until we could explain every line.

## What we learned

AI let us reach a working simulator quickly, so we could spend our time understanding the
algorithm, testing it and making the code readable. Generated code was only useful once we
had checked it, traced it by hand and could explain it ourselves.
