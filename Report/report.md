# femTomas: Tomasulo Algorithm Simulator
CSCE 3301 Computer Architecture, Fall 2026, Project 2

Team: Sama Almallak (900246569, group leader), Sherifa Badra (900241467), Member 3

## 1. Overview
femTomas is a cycle-by-cycle simulator of a 16-bit processor (8 registers, 65,536 words of
memory, 9 instructions: LOAD, STORE, BEQ, CALL, RET, ADD, SUB, NOR, MUL) that executes
instructions out of order using Tomasulo's algorithm with an 8-entry reorder buffer (ROB).
The user gives an assembly program, its starting address and the initial memory contents.
The simulator reports, for every instruction, the cycle it was issued, started and finished
executing, wrote its result and committed, and at the end the total execution time, the IPC
and the branch misprediction rate. It is written in C++17 and has a console version and a
desktop GUI.

## 2. Implementation
| File | Role |
|---|---|
| `isa.h/.cpp` | instruction set: opcodes, functional-unit types, helpers |
| `parser.h/.cpp` | two-pass assembler with labels (bonus #5) and data-file reader |
| `config.h/.cpp` | hardware organization; can be changed with a `.cfg` file (bonus #3) |
| `tomasulo.h/.cpp` | the simulator core |
| `main.cpp` | console program: reads the files, runs the simulator, prints the results |
| `gui/gui_main.cpp` | desktop GUI (Dear ImGui + SDL2, bonuses #1 and #2) |

**Data structures.** Reservation stations (op, Vj/Vk values, Qj/Qk ROB tags, destination
ROB entry); a circular ROB with head and tail (instruction, destination register, value,
ready flag, store address, branch outcome); a register status table (the ROB entry that will
write each register, used for register renaming); the register file and memory.

**One clock cycle (`step()`)** runs four stages:
1. **Issue:** the next instruction (in program order) takes a free ROB entry and a free
   reservation station of its type; its operands are read as values or ROB tags; its
   destination register is renamed to the new ROB entry. CALL jumps to its target; RET stops
   issuing until its target is known; after BEQ the next instruction is issued (always "not
   taken" prediction).
2. **Commit:** the ROB head commits in order, at least one cycle after it wrote. Registers are
   updated; stores write memory (2 cycles). A taken BEQ is a misprediction: all younger
   instructions are flushed and issue restarts at the target.
3. **Execute:** an instruction starts when its operands are ready (at least one cycle after
   issue); a LOAD also waits until no older store may write the same address. It ends after
   its latency.
4. **Write:** results go to the ROB and are broadcast on the single CDB (oldest first) to the
   waiting stations. STORE, BEQ and RET do not use the CDB.

Issue runs first in each cycle, so it only sees earlier cycles: a result written or a station
freed in cycle c is used from cycle c+1. The full list of timing assumptions is in
`readme.txt`.

**Hardware (defaults from the description):** LOAD 2 stations / 4 cycles, STORE 1 / 2 (+2 at
commit), BEQ 2 / 1, CALL/RET 1 / 1, ADD/SUB 2 / 2, NOR 1 / 1, MUL 1 / 12; ROB 8 entries.

## 3. User guide
**Build (Windows):** in `Source Code`, run `powershell -ExecutionPolicy Bypass -File .\build.ps1`
(Linux/macOS: `make` and `make gui`).

**Console:** `.\femtomas.exe ..\Test\test2_loop.asm --data ..\Test\test2_loop.dat`
Options: `--start N` (start address), `--config file.cfg` (hardware, bonus #3).

**GUI:** `.\femtomas_gui.exe`
1. Type a program in the Program box and its data in the Data box (or click Test 1/2/3), and
   set the start address.
2. Press **Load**, then **Step** to advance one clock cycle, or **Run** to go to the end.
3. Use **Timing / Stations / ROB / Registers / Memory / Results** to see the timing table,
   the reservation stations, the ROB, the registers with the register status table, memory
   and the performance numbers at the current cycle.

## 4. Results

### Test 1: arithmetic and memory (`test1_arith_mem`)
Covers LOAD, STORE, ADD, SUB, NOR, MUL, RAW dependences, a WAW on R2 removed by renaming,
a structural stall and a load that waits for an older store to the same address.
```
Instruction timing (committed instructions, in program order):
#   PC    Instruction               Issue  ExecStart  ExecEnd  Write  Commit
----------------------------------------------------------------------------
1   0     LOAD R1, 0(R0)                1          2        5      6       7
2   1     LOAD R2, 1(R0)                2          3        6      7       8
3   2     MUL R3, R1, R2                3          8       19     20      21
4   3     ADD R4, R1, R2                4          8        9     10      22
5   4     SUB R5, R3, R4                5         21       22     23      24
6   5     NOR R6, R1, R0                6          7        7      8      25
7   6     LOAD R2, 2(R0)                7          8       11     12      26
8   7     ADD R7, R2, R2               11         13       14     15      27
9   8     STORE R5, 3(R0)              12         13       14     24      29
10  9     STORE R6, 4(R0)              25         26       27     28      31
11  10    LOAD R4, 3(R0)               26         29       32     33      34

```
Total: **34 cycles, 11 instructions, IPC 0.324**, no branches.
Final values: R3=42, R4=29, R5=29, R6=-7, R7=6, M[3]=29, M[4]=-7 (as expected).

### Test 2: loop (`test2_loop`)
Sums an array of 5 values with a loop.
```
Instruction timing (committed instructions, in program order):
#   PC    Instruction               Issue  ExecStart  ExecEnd  Write  Commit
----------------------------------------------------------------------------
1   0     LOAD R4, 0(R0)                1          2        5      6       7
2   1     LOAD R2, 1(R0)                2          3        6      7       8
3   2     LOAD R1, 2(R0)                7          8       11     12      13
4   3     BEQ R2, R0, done              8          9        9     10      14
5   4     LOAD R5, 0(R1)                9         13       16     17      18
6   5     ADD R3, R3, R5               10         18       19     20      21
7   6     ADD R1, R1, R4               11         13       14     15      22
8   7     SUB R2, R2, R4               16         17       18     19      23
9   8     BEQ R0, R0, loop             17         18       18     19      24
10  3     BEQ R2, R0, done             25         26       26     27      28
11  4     LOAD R5, 0(R1)               26         27       30     31      32
12  5     ADD R3, R3, R5               27         32       33     34      35
13  6     ADD R1, R1, R4               28         29       30     32      36
14  7     SUB R2, R2, R4               33         34       35     36      37
15  8     BEQ R0, R0, loop             34         35       35     36      38
16  3     BEQ R2, R0, done             39         40       40     41      42
17  4     LOAD R5, 0(R1)               40         41       44     45      46
18  5     ADD R3, R3, R5               41         46       47     48      49
19  6     ADD R1, R1, R4               42         43       44     46      50
20  7     SUB R2, R2, R4               47         48       49     50      51
21  8     BEQ R0, R0, loop             48         49       49     50      52
22  3     BEQ R2, R0, done             53         54       54     55      56
23  4     LOAD R5, 0(R1)               54         55       58     59      60
24  5     ADD R3, R3, R5               55         60       61     62      63
25  6     ADD R1, R1, R4               56         57       58     60      64
26  7     SUB R2, R2, R4               61         62       63     64      65
27  8     BEQ R0, R0, loop             62         63       63     64      66
28  3     BEQ R2, R0, done             67         68       68     69      70
29  4     LOAD R5, 0(R1)               68         69       72     73      74
30  5     ADD R3, R3, R5               69         74       75     76      77
31  6     ADD R1, R1, R4               70         71       72     74      78
32  7     SUB R2, R2, R4               75         76       77     78      79
33  8     BEQ R0, R0, loop             76         77       77     78      80
34  3     BEQ R2, R0, done             81         82       82     83      84
35  9     STORE R3, 3(R0)              85         86       87     88      90

```
Total: **90 cycles, 35 instructions, IPC 0.389**; 11 branches, 6 mispredicted
(**54.55%**). Result M[3] = 150 = 10+20+30+40+50.

### Test 3: CALL / RET (`test3_call_ret`)
```
Instruction timing (committed instructions, in program order):
#   PC    Instruction               Issue  ExecStart  ExecEnd  Write  Commit
----------------------------------------------------------------------------
1   0     LOAD R2, 0(R0)                1          2        5      6       7
2   1     LOAD R3, 1(R0)                2          3        6      7       8
3   2     CALL mulfn                    3          4        4      5       9
4   7     MUL R4, R2, R3                4          8       19     20      21
5   8     SUB R6, R4, R2                5         21       22     23      24
6   9     ADD R7, R6, R0                6         24       25     26      27
7   10    RET                           7          8        8      9      28
8   3     STORE R4, 2(R0)              10         11       12     21      30
9   4     NOR R5, R4, R0               11         21       21     22      31
10  5     STORE R5, 3(R0)              22         23       24     25      33
11  6     BEQ R0, R0, end              23         24       24     25      34

```
Total: **34 cycles, 11 instructions, IPC 0.324**; 1 branch, mispredicted (100%).
Final values: M[2]=45, M[3]=-46, R6=40, R1=3 (return address).

## 5. Discussion
- **Out-of-order execution:** in Test 1, ADD R4 executes in cycles 8-9 while the 12-cycle MUL
  is still running, but it commits only in cycle 22, after MUL, because commit is in order.
- **Renaming:** the second write to R2 (cycle 7) points R2 to a new ROB entry, so ADD R7 reads
  the new value (3) while the older instructions keep the old one.
- **Structural hazards:** ADD R7 cannot issue until cycle 11 because both ADD/SUB stations are
  busy; the second STORE waits for the single store station.
- **Branch prediction:** always "not taken" is a poor fit for loops: the backward branch is
  taken every iteration, so Test 2 mispredicts 6 of 11 branches and IPC stays at 0.389.
  A 2-bit predictor or "backward taken" prediction would remove most of these flushes.
- **Bonus #3:** with `MUL cycles=6`, Test 1 drops from 34 to 28 cycles, showing that the MUL
  latency is on the critical path.

## 6. Bonus features
- **#1 and #2:** educational desktop GUI that steps cycle by cycle and shows every
  reservation station, the ROB, the register status table, the registers and memory.
- **#3:** variable hardware organization through a configuration file.
- **#5:** assembly parser with labels for BEQ and CALL targets.

## 7. AI usage
See `AI_Usage.md` in this folder.
