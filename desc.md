# Digital Design Repository Structure & Detailed File Guide

This document describes the folder hierarchy and provides a detailed technical reference for every file in the **Digital Design** repository. All circuit files (`.circ`) target **Logisim Evolution v4.1.0** (`<project source="4.1.0" version="1.0">`).

---

## 1. Folder Structure

```text
Digital Design/
├── README.md                                       Repository overview, requirements, and circuit index
├── desc.md                                         Detailed folder structure and file-by-file reference (this file)
├── combinational/                                  17 combinational logic `.circ` projects
│   ├── 2_addition_of_2_number_with_overflow.circ   Signed two's-complement addition overflow detector
│   ├── 3_prime_number.circ                         4-bit Gray-code-to-binary prime-number detector
│   ├── 4_gt_lt_eq_problem.circ                     2-bit magnitude comparator (GT, LT, EQ)
│   ├── 5_mux.circ                                  2-bit × 2-bit binary array multiplier (misnamed as mux)
│   ├── 6_divisible_by_BCD.circ                     4-bit BCD divisible-by-3 detector
│   ├── 8_3_number_comparition.circ                 Three-input 4-bit unsigned maximum selector
│   ├── 9_parity.circ                               4-bit even-parity generator and error checker
│   ├── 10_MUX_ADEDER.circ                          4-bit mux-controlled adder / incrementer / decrementer
│   ├── 11_16mux_with_2.circ                        16-to-1 multiplexer tree built from 2-to-1 multiplexers
│   ├── 12_min_max.circ                             8-bit minimum / maximum selector
│   ├── 13_alu.circ                                 4-bit, 4-operation ALU with Zero flag
│   ├── 14_DECODER.circ                             3-bit instruction opcode decoder (LOAD, STORE, ADD, JUMP)
│   ├── 15_MULTI_TASK.circ                          4-bit, 8-operation ALU with Zero and Carry flags
│   ├── 4x6_multiplier.circ                         6-bit × 4-bit partial-product array multiplier
│   ├── auto_light_system.circ                      Darkness + motion automatic light controller
│   ├── carry_look_ahead_adder_3_bit.circ           3-bit adder with partial lookahead carry logic
│   └── traffic_light.circ                          Combinational warning-light logic (`L = E + MD`)
├── sequencial/                                     16 `.circ` projects and 1 ROM hex image
│   ├── 1_sr_and_gated_D_latch.circ                 NOR-based SR latch and gated D latch
│   ├── 2_masterSlave_D.circ                        Gate-level master-slave D flip-flop vs. built-in D flip-flop
│   ├── 3_SIPO.circ                                 4-bit Serial-In Parallel-Out (SIPO) shift register
│   ├── 4_mod_10_register_counter.circ              Programmable 4-bit modulo counter with hex display
│   ├── 5_btn_to_pulse.circ                         3-stage button-to-single-clock-pulse edge detector (`clk_enter`)
│   ├── 6_sequence_detecteor_101.circ               Dual Mealy and Moore `101` overlapping sequence detectors
│   ├── 7_Single_traffic_light.circ                 Single-road 3-state traffic-light controller (4-tick phases)
│   ├── 8_traffic_system.circ                       Two-way NS/EW traffic-light controller (initial 3-register design)
│   ├── 8_traffic_system - Copy.circ                Two-way NS/EW traffic-light controller (12-cycle master-timer revision)
│   ├── 9_wending_machine.circ                      10-cent coin vending-machine FSM (nickel/dime + change)
│   ├── 10_door_lock.circ                           3-digit (`2-3-1`) combination door-lock FSM
│   ├── 11_RAM_4X8.circ                             4 × 8-bit register-file RAM (`ram_circ`)
│   ├── 12_program_counter.circ                     4-bit Program Counter + 4×8 instruction ROM (`Program_counter`)
│   ├── 13_calculating_part.circ                    8-bit accumulator datapath with add/sub/load/zero-flag (`accumulator`)
│   ├── 14_cpu_part.circ                            2-bit Fetch/Execute/Halt CPU control FSM (`fsm`)
│   ├── 15_cpu.circ                                 Complete 8-bit accumulator CPU (`acc`, `fsm_circut`, `pc`, `main`)
│   └── test                                        Logisim `v3.0 hex words addressed` ROM program image
└── .git/                                           Git repository metadata (unexpanded here)
```

> **Directory Notes:**
> - The folder name `sequencial/` is spelled as-is in the repository.
> - Counting non-`.git` files: **2** documentation files at the root (`README.md`, `desc.md`), **17** files in `combinational/`, and **17** files in `sequencial/` (**36** files total).
> - Files currently in the workspace that are not listed in `README.md` (or renamed since): `combinational/15_MULTI_TASK.circ` (listed as `15_MULTI_TAASK.circ` in `README.md`), `combinational/4x6_multiplier.circ`, `combinational/carry_look_ahead_adder_3_bit.circ`, and `sequencial/test`.

---

## 2. Root-Level Files

### `README.md`
- **Role:** Primary repository landing page and quick-start guide.
- **Contents:**
  - Lists tool prerequisites (Logisim Evolution 4.1.0+, Java 21+) and simulation instructions (`File > Open`, `Poke` tool, **Simulate > Tick Enabled**).
  - Provides summary tables indexing `.circ` files in `combinational/` and `sequencial/`, along with an ASCII tree diagram and a note explaining the preserved `sequencial` folder name.

### `desc.md`
- **Role:** Comprehensive technical documentation (this file) detailing the directory layout, circuit interfaces, internal logic, state transitions, memory contents, and observed implementation quirks for every file.

---

## 3. Combinational Circuits (`combinational/`)

All 17 files in `combinational/` define a single circuit named `main` (set as `<main name="main"/>`).

### `combinational/2_addition_of_2_number_with_overflow.circ`
- **Purpose:** Detects signed two's-complement arithmetic overflow using only the sign bits (MSBs) of the two operands and the result.
- **Inputs & Outputs:**
  - **Inputs:** Three 1-bit `Button` components labeled in canvas text as `A` (`A= MST OF 1ST NUMBER`), `B` (`B=MSB OF 2ND NUMBER`), and `S` (`S=MSB OF SUM OUTPUT`).
  - **Output:** One 1-bit `LED`.
- **Internal Architecture & Logic:**
  - Three `NOT Gate`s generate `A'`, `B'`, and `S'`.
  - Two 3-input `AND Gate`s compute `A'·B'·S` (two non-negative numbers yielding a negative result) and `A·B·S'` (two negative numbers yielding a non-negative result).
  - A 2-input `OR Gate` combines them: `overflow = A·B·S' + A'·B'·S`.

### `combinational/3_prime_number.circ`
- **Purpose:** Detects whether a 4-bit **Gray-code** input represents a prime number (`2, 3, 5, 7, 11, 13`).
- **Inputs & Outputs:**
  - **Inputs:** Four 1-bit `Button` components labeled via text as `G3`, `G2`, `G1`, `G0` (4-bit Gray code, `G3` = MSB).
  - **Output:** One 1-bit `LED`.
- **Internal Architecture & Logic:**
  - **Gray-to-Binary Conversion:** Three `XOR Gate`s decode binary bits `B3..B0`: `B3 = G3`, `B2 = B3 ⊕ G2`, `B1 = B2 ⊕ G1`, `B0 = B1 ⊕ G0`.
  - **Prime Detection SOP:** Three `NOT Gate`s (`B3'`, `B2'`, `B1'`), four 3-input `AND Gate`s, and one 4-input `OR Gate` implement:
    `O = B3'·B2'·B1 + B3'·B1·B0 + B2'·B1·B0 + B2·B1'·B0`.
  - **Note on Canvas Text:** The on-canvas annotation reads `O=B1B2'B3 + B0B1B2' +B0B1B3' +B0B1'B2` (missing the prime mark on `B3`), whereas the actual wired gate uses `B3'` (`NOT` output), correctly lighting the LED exclusively for binary values `{2, 3, 5, 7, 11, 13}`.

### `combinational/4_gt_lt_eq_problem.circ`
- **Purpose:** Gate-level 2-bit unsigned magnitude comparator computing `A == B`, `A > B`, and `A < B`.
- **Inputs & Outputs:**
  - **Inputs:** Four 1-bit `Button` components labeled via text as `A0`, `A1`, `B0`, `B1`.
  - **Outputs:** Three 1-bit `LED`s corresponding to `EQ`, `GT`, and `LT`.
- **Internal Architecture & Logic:**
  - Four `NOT Gate`s invert `A0, A1, B0, B1`, and four `XNOR Gate`s compute bit equality terms `(A0 ⊙ B0)` and `(A1 ⊙ B1)`.
  - **Equality (`EQ`):** `EQ = (A0 ⊙ B0) · (A1 ⊙ B1)` via an `AND Gate`.
  - **Greater Than (`GT`):** `GT = A1·B1' + (A1 ⊙ B1)·(A0·B0')` via `AND` and `OR` gates.
  - **Less Than (`LT`):** `LT = A1'·B1 + (A1 ⊙ B1)·(A0'·B0)` via `AND` and `OR` gates.

### `combinational/5_mux.circ`
- **Purpose:** Gate-level **2-bit × 2-bit binary multiplier** (`A[1:0] × B[1:0] → P[3:0]`). *(Despite the filename and `README.md` label, it contains no multiplexers.)*
- **Inputs & Outputs:**
  - **Inputs:** Four 1-bit `Button` components labeled via text as `A0`, `A1`, `B0`, `B1`.
  - **Outputs:** Four 1-bit `LED`s labeled via text as `P0`, `P1`, `P2`, `P3`.
- **Internal Architecture & Logic:**
  - Four `AND Gate`s generate the partial products `A0B0`, `A1B0`, `A0B1`, and `A1B1`.
  - Half-adder 1 (`XOR` + `AND` labeled `C1`) adds `A1B0` and `A0B1` to produce `P1` and carry `C1`.
  - Half-adder 2 (`XOR` + `AND` labeled `C2`) adds `C1` and `A1B1` to produce `P2` and `P3` (`C2`).
  - `P0 = A0B0`.

### `combinational/6_divisible_by_BCD.circ`
- **Purpose:** Detects 4-bit BCD digits (`0`–`9`) that are divisible by 3 (`0, 3, 6, 9`).
- **Inputs & Outputs:**
  - **Inputs:** Four 1-bit `Button` components labeled via text as `A`, `B`, `C`, `D` (`A` = MSB, `D` = LSB).
  - **Output:** One 1-bit `LED`.
- **Internal Architecture & Logic:**
  - Uses four `NOT Gate`s (`A'`, `B'`, `C'`, `D'`), one `XNOR Gate` (`C ⊙ D`), one 3-input `AND Gate`, two 4-input `AND Gate`s, and one 3-input `OR Gate`.
  - Implements `O = A'·B'·(C ⊙ D) + A'·B·C·D' + A·B'·C'·D`, which evaluates to `1` exclusively for binary inputs `0000` (0), `0011` (3), `0110` (6), and `1001` (9).

### `combinational/8_3_number_comparition.circ`
- **Purpose:** Computes the maximum of three 4-bit unsigned numbers.
- **Inputs & Outputs:**
  - **Inputs:** Three unlabeled 4-bit input `Pin`s (`in0`, `in1`, `in2`).
  - **Output:** One unlabeled 4-bit output `Pin` (`max(in0, in1, in2)`).
- **Internal Architecture & Logic:**
  - Stage 1: A 4-bit unsigned `Comparator` compares `in0` (`A`) and `in1` (`B`). Its `LT` (`A < B`) output selects between `in0` (`sel=0`) and `in1` (`sel=1`) on a 4-bit 2:1 `Multiplexer`, outputting `max(in0, in1)`.
  - Stage 2: A second 4-bit unsigned `Comparator` and 4-bit 2:1 `Multiplexer` compare `max(in0, in1)` with `in2`, outputting the overall 4-bit maximum.

### `combinational/9_parity.circ`
- **Purpose:** 4-bit even-parity generator and received-parity error detector.
- **Inputs & Outputs:**
  - **Inputs:** Five 1-bit input `Pin`s labeled `A`, `B`, `C`, `D`, and `recieved_parity`.
  - **Outputs:** Two 1-bit `LED`s labeled `parity` and `error`.
- **Internal Architecture & Logic:**
  - Three `XOR Gate`s arranged as a balanced tree compute `parity = (A ⊕ B) ⊕ (C ⊕ D)`, driving the `parity` LED.
  - A fourth `XOR Gate` compares `parity` with `recieved_parity`, lighting `error` whenever the two disagree.

### `combinational/10_MUX_ADEDER.circ`
- **Purpose:** 4-bit arithmetic adder circuit whose second operand (`Y`) is chosen per bit by four 4:1 multiplexers, supporting pass-through, increment, decrement, and addition.
- **Inputs & Outputs:**
  - **Inputs:**
    - `A3, A2, A1, A0`: four 1-bit input `Pin`s (top, facing south).
    - `B3, B1, B2, B0`: four 1-bit input `Pin`s on the left (note that the canvas labels `B1` and `B2` are swapped relative to the bit-2 and bit-1 muxes: `(150,350)` labeled `B1` feeds bit-2's mux, and `(150,370)` labeled `B2` feeds bit-1's mux).
    - `S1S0`: 2-bit select `Pin`.
    - Two 1-bit control `Pin`s labeled `1` (`Pin#4`) and `0` (`Pin#5`) used to supply constant `1` and `0` levels to the multiplexers and carry-in.
  - **Outputs:** Five 1-bit output `Pin`s labeled `F4` (carry-out) and `F3..F0` (sum bits).
- **Internal Architecture & Logic:**
  - Four 4:1 `Multiplexer`s (`select="2"`) select `Y3..Y0` using `S1S0`, feeding a 4-bit ripple-carry chain built from four 1-bit `Adder`s (with `Adder0.Cin` wired to the `0` pin).
  - When `Pin(1)=1` and `Pin(0)=0`:
    - `S1S0 = 00`: `Y = 0000` → `F = A` (transfer `A`)
    - `S1S0 = 01`: `Y = 0001` → `F = A + 1` (increment `A`)
    - `S1S0 = 10`: `Y = 1111` → `F = A + 15` (two's-complement `A - 1` with carry-out `F4`)
    - `S1S0 = 11`: `Y = B` → `F = A + B` (add `A` and `B`)

### `combinational/11_16mux_with_2.circ`
- **Purpose:** Structural implementation of a 16-to-1 multiplexer constructed solely from 2-to-1 multiplexers.
- **Inputs & Outputs:**
  - **Inputs:** Sixteen 1-bit data `Pin`s (`I0`–`I15`) and four 1-bit select `Pin`s (`S3, S2, S1, S0`, with `S3` MSB and `S0` LSB).
  - **Output:** One 1-bit output `Pin` labeled `Y`.
- **Internal Architecture & Logic:**
  - Fifteen 1-bit 2:1 `Multiplexer`s arranged in a 4-level binary tree:
    - Level 1: 8 muxes controlled by `S0` selecting pairs `(I0,I1)` through `(I14,I15)`.
    - Level 2: 4 muxes controlled by `S1`.
    - Level 3: 2 muxes controlled by `S2`.
    - Level 4: 1 final mux controlled by `S3` driving `Y`.

### `combinational/12_min_max.circ`
- **Purpose:** Selects either the minimum or maximum of two 8-bit numbers under a 1-bit mode control.
- **Inputs & Outputs:**
  - **Inputs:** Two 8-bit input `Pin`s labeled via text as `A` and `B`, plus one 1-bit input `Pin` facing west at `(600,350)` labeled `CONROLLER` (note spelling on canvas).
  - **Output:** One 8-bit output `Pin` labeled `OUTPUT`.
- **Internal Architecture & Logic:**
  - An 8-bit `Comparator` compares `A` and `B` (default signed/two's-complement comparison in Logisim).
  - Its `LT` (`A < B`) output is XORed with `CONROLLER` (`XOR Gate` facing north) to drive the select line of an 8-bit 2:1 `Multiplexer` (`in0 = A`, `in1 = B`):
    - `CONROLLER = 0`: `sel = LT` → outputs **maximum** (`B` if `A < B`, else `A`).
    - `CONROLLER = 1`: `sel = ~LT` → outputs **minimum** (`A` if `A < B`, else `B`).

### `combinational/13_alu.circ`
- **Purpose:** Compact 4-bit Arithmetic Logic Unit supporting four operations and a Zero status flag.
- **Inputs & Outputs:**
  - **Inputs:** Two 4-bit input `Pin`s (`A`, `B`), one unlabeled 1-bit carry-in `Pin` at `(310,410)`, and one 2-bit select `Pin` (`CONTROLLER`).
  - **Outputs:** One 4-bit output `Pin` (`OUTPUT`) and one 1-bit `LED` (`ZERO FLAG`).
- **Internal Architecture & Logic:**
  - Four parallel 4-bit functional units feed a 4-bit 4:1 `Multiplexer` selected by `CONTROLLER`:
    - `00`: `A & B` (`AND Gate`, 4-bit)
    - `01`: `A | B` (`OR Gate`, 4-bit)
    - `10`: `A ^ B` (`XOR Gate`, 4-bit)
    - `11`: `A + B + Cin` (`Adder`, 4-bit; `Cout` unused)
  - A south-facing 4-way `Splitter` fans out the 4 result bits into a 4-input `NOR Gate` driving the `ZERO FLAG` LED (`1` when `OUTPUT == 0000`).

### `combinational/14_DECODER.circ`
- **Purpose:** Instruction opcode decoder mapping 3-bit opcodes `000`–`011` to four CPU control signals.
- **Inputs & Outputs:**
  - **Inputs:** Three 1-bit input `Pin`s labeled via text as `A` (MSB), `B`, and `C` (LSB).
  - **Outputs:** Four 1-bit output `Pin`s labeled via text as `LOAD`, `STORE`, `ADD`, and `JUMP`.
- **Internal Architecture & Logic:**
  - Three `NOT Gate`s invert `A, B, C`; four 3-input `AND Gate`s decode:
    - `000`: `LOAD = A'·B'·C'`
    - `001`: `STORE = A'·B'·C`
    - `010`: `ADD = A'·B·C'`
    - `011`: `JUMP = A'·B·C`
  - Opcodes `100`–`111` (`A = 1`) leave all four outputs `0`.

### `combinational/15_MULTI_TASK.circ`
- **Purpose:** Expanded 4-bit, 8-operation ALU with both Zero and gated Carry/Borrow flag LEDs.
- **Inputs & Outputs:**
  - **Inputs:** Two 4-bit `Pin`s (`A`, `B`) and one 3-bit `Pin` (`CONTROLLER`).
  - **Outputs:** One 4-bit output `Pin` (`RESULT`) and two `LED`s labeled `ZERO_FLAG` and `CARRY_FLAG`.
- **Internal Architecture & Logic:**
  - Eight 4-bit data paths feed an 8:1 `Multiplexer` (`select="3"`) controlled by `CONTROLLER` (`C2 C1 C0`):
    - `000`: `A` (pass-through)
    - `001`: `B` (pass-through)
    - `010`: `~A` (`NOT Gate`, 4-bit)
    - `011`: `~B` (`NOT Gate`, 4-bit)
    - `100`: `A + B` (`Adder`, 4-bit, `Cin = Ground`)
    - `101`: `A - B` (`Subtractor`, 4-bit, `Cin/Bin = Ground`)
    - `110`: `A & B` (`AND Gate`, 4-bit)
    - `111`: `A | B` (`OR Gate`, 4-bit)
  - **`ZERO_FLAG`:** A 4-way `Splitter` feeds `RESULT[3:0]` into a 4-input `NOR Gate` driving `ZERO_FLAG`.
  - **`CARRY_FLAG`:** A 3-way `Splitter` splits `CONTROLLER` (`C2, C1, C0`) into two 3-input `AND Gate`s with inverted bubbles that detect opcode `100` (`ADD`) and opcode `101` (`SUB`). Two 2-input `AND Gate`s and an `OR Gate` gate `Adder.Cout` for `100` and `Subtractor.Cout` for `101` onto `CARRY_FLAG`, ensuring the flag stays `0` during non-arithmetic operations.

### `combinational/4x6_multiplier.circ`
- **Purpose:** 6-bit × 4-bit partial-product array multiplier (`A[5:0] × B[3:0]`).
- **Inputs & Outputs:**
  - **Inputs:** Six 1-bit `Pin`s (`A0`–`A5`) and four 1-bit `Pin`s (`B0`–`B3`).
  - **Outputs:** Nine 1-bit output `Pin`s labeled `P0`–`P8`.
- **Internal Architecture & Implementation Details:**
  - A 6×4 matrix of 24 `AND Gate`s computes all partial products `Ai · Bj`.
  - `P0 = A0·B0` directly; sixteen 1-bit `Adder`s arranged in columns sum the remaining partial products onto `P1`–`P8`.
  - **Wiring Note:** Several carry-out (`Cout`) connections feed adders in the same bit column instead of advancing to the next bit weight (and `Adder48.Cout` / `Adder50.Cout` are unconnected, omitting `P9` of a full 10-bit product), so outputs match `A × B` only when those carries do not propagate (432 out of 1,024 input pairs differ in `P[8:0]`).

### `combinational/auto_light_system.circ`
- **Purpose:** Combinational automatic lighting controller that turns on a light only when it is dark and motion is detected.
- **Inputs & Outputs:**
  - **Inputs:** Two 1-bit `DipSwitch` components labeled `LIGHT_SENSOR` and `MOTION_SENSOR`.
  - **Output:** One 1-bit `LED` labeled `LED_OUTPUT`.
- **Internal Architecture & Logic:**
  - Inverts `LIGHT_SENSOR` with a `NOT Gate` and combines it with `MOTION_SENSOR` via an `AND Gate`:
    `LED_OUTPUT = (~LIGHT_SENSOR) · MOTION_SENSOR`.

### `combinational/carry_look_ahead_adder_3_bit.circ`
- **Purpose:** 3-bit binary adder (`A2 A1 A0 + B2 B1 B0`) combining 1-bit `Adder` blocks with lookahead carry gates.
- **Inputs & Outputs:**
  - **Inputs:** Six 1-bit `Pin`s labeled `A2, A1, A0` and `B2, B1, B0`.
  - **Outputs:** Four 1-bit output `Pin`s labeled `S2, S1, S0` and `Co`.
- **Internal Architecture & Implementation Details:**
  - Uses three 1-bit `Adder`s (`Adder0` at `(400,320)`, `Adder1` at `(510,320)`, `Adder2` at `(620,320)`), plus a 30px `AND Gate`, `XOR Gate`, `AND Gate`, and `OR Gate` at the bottom.
  - `Adder0` computes `S0` and ripple carry `C1 = A0·B0`, feeding `Adder1.Cin` (`S1 = A1 ⊕ B1 ⊕ C1`).
  - **Wiring Note:** `Adder1.Cout` is left unconnected, and the lookahead `AND`/`XOR` gates are wired to `(A0, B0)` (producing `G0 = A0·B0`, `P0 = A0 ⊕ B0`, and `C2 = G0 + P0·C1`) rather than `(A1, B1)`. Consequently, `Adder2.Cin` does not receive the true carry from bit 1 (`G1 + P1·C1`), causing mismatches in 16 of the 64 possible 3-bit addition pairs.

### `combinational/traffic_light.circ`
- **Purpose:** Basic combinational street/warning light control logic (`L = E + M·D`).
- **Inputs & Outputs:**
  - **Inputs:** Three 1-bit `Button`s labeled `M`, `D`, and `E`.
  - **Output:** One 1-bit `LED`.
- **Internal Architecture & Logic:**
  - One `AND Gate` computes `M·D`, and one `OR Gate` combines that with `E` to drive the `LED` (`L = E + MD`, annotated on canvas).

---

## 4. Sequential Circuits (`sequencial/`)

### `sequencial/1_sr_and_gated_D_latch.circ`
- **Main Circuit:** `main`
- **Purpose:** Demonstrates both a basic active-high NOR SR latch and a level-sensitive gated D latch side by side.
- **Inputs & Outputs:**
  - **SR Latch:** 1-bit `Pin`s `S`, `R` → `LED`s `Q`, `notQ`.
  - **Gated D Latch:** 1-bit `Pin`s `D`, `Enable` → `LED`s `Q2`, `notQ2`.
- **Internal Architecture & Logic:**
  - **Top circuit (SR Latch):** Two cross-coupled `NOR Gate`s (`S` drives the `notQ` NOR gate; `R` drives the `Q` NOR gate). `S=1, R=0` sets `Q=1`; `S=0, R=1` resets `Q=0`; `S=0, R=0` holds state.
  - **Bottom circuit (Gated D Latch):** `D` and `~D` (`NOT Gate`) are gated with `Enable` using two `AND Gate`s (`S' = D·Enable`, `R' = ~D·Enable`) that feed a second cross-coupled `NOR` latch (`Q2`, `notQ2`).

### `sequencial/2_masterSlave_D.circ`
- **Main Circuit:** `main`
- **Purpose:** Compares a gate-level master-slave D flip-flop against Logisim's built-in `D Flip-Flop` component.
- **Inputs & Outputs:**
  - **Inputs:** 1-bit `Pin` `D` and `Clock` `clk`.
  - **Outputs:** Two pairs of `LED`s: `Q_masterSlave` / `notQ_masterSlave` and `Q_direct_d` / `notQ_direct_d`.
- **Internal Architecture & Logic:**
  - **Master-Slave Circuit:** Two cascaded gated D latches built from `NOT`, `AND`, and cross-coupled `NOR` gates. The master latch is transparent when `clk = 1` and passes its stored value to the slave latch when `~clk = 1` (`clk = 0`), making `Q_masterSlave` **falling-edge triggered**.
  - **Direct Built-in DFF:** Logisim's `D Flip-Flop` uses its default **rising-edge** trigger, allowing direct observation of the half-cycle phase difference between falling-edge master-slave behavior and rising-edge sampling.

### `sequencial/3_SIPO.circ`
- **Main Circuit:** `main`
- **Purpose:** 4-bit Serial-In, Parallel-Out (SIPO) shift register.
- **Inputs & Outputs:**
  - **Inputs:** 1-bit `Pin` `SIN` (serial data), 1-bit `Pin` `RESET`, and `Clock` `CLK`.
  - **Outputs:** Four 1-bit `LED`s labeled `Q3`, `Q2`, `Q1`, `Q0`.
- **Internal Architecture & Logic:**
  - Four `D Flip-Flop`s chained in series (`SIN → D0`, `Q3 → D1`, `Q2 → D2`, `Q1 → D3`).
  - All flip-flops share `CLK` and asynchronous `RESET`, shifting data from `Q3` toward `Q0` on each rising clock edge.

### `sequencial/4_mod_10_register_counter.circ`
- **Main Circuit:** `main`
- **Purpose:** Configurable 4-bit modulo counter built with a register, adder, comparator, and multiplexers, displayed on a hex digit readout.
- **Inputs & Outputs:**
  - **Inputs:** Five unlabeled `Pin`s and one `Clock`:
    - `(100,300)` (1-bit): `Register.WE` (count enable)
    - `(190,360)` (`Clock`): `Register.Clk`
    - `(430,260)` (4-bit): Increment step (`Adder.B`, e.g., `1`)
    - `(340,390)` (4-bit): Upper limit / modulus (`Comparator.B`, e.g., `10` for mod-10)
    - `(740,220)` (4-bit): Preset / reset reload value (e.g., `0`)
    - `(90,430)` (1-bit): Synchronous preset override (`1` forces reload from `(740,220)`)
  - **Output:** One `Hex Digit Display` driven by `Register.Q`.
- **Internal Architecture & Logic:**
  - Computes `next_raw = Q + step` (`4-bit Adder`).
  - Unsigned `4-bit Comparator` checks `next_raw < limit` (`LT`).
  - First `Multiplexer` selects `next_raw` if `LT == 1`, otherwise wraps to the preset value; second `Multiplexer` allows synchronous override via `(90,430)` before feeding `Register.D`.

### `sequencial/5_btn_to_pulse.circ`
- **Main Circuit:** `clk_enter`
- **Purpose:** Synchronizes a `Button` press to the clock and outputs a clean **single-clock-cycle pulse** on a rising button transition.
- **Inputs & Outputs:**
  - **Inputs:** `Button` `btn` and `Clock` `clk`.
  - **Output:** `LED` `Result`.
- **Internal Architecture & Logic:**
  - Three `D Flip-Flop`s (`FF1 → FF2 → FF3`) share `clk`, forming a 3-stage shift chain from `btn`.
  - A `NOT Gate` and `AND Gate` compute `Result = FF2.Q · (~FF3.Q)`, producing a 1-clock-wide pulse two clock edges after `btn` goes high regardless of how long the button remains held.

### `sequencial/6_sequence_detecteor_101.circ`
- **Main Circuit:** `main`
- **Purpose:** Compares **Mealy** and **Moore** FSM implementations of an overlapping `101` serial sequence detector on the same input stream.
- **Inputs & Outputs:**
  - **Inputs:** `Button` `btn` and `Clock`.
  - **Outputs:** Two `LED`s labeled `mealy` and `moore`.
- **Internal Architecture & Logic:**
  - **Mealy FSM (top, 2 `D Flip-Flop`s `q1, q0`):**
    - `q0_next = btn`, `q1_next = q0 · ~btn`, `mealy = btn · q1`.
    - `mealy` asserts immediately while `btn = 1` in state `10` (overlapping `10101` asserts on each `1`).
  - **Moore FSM (bottom, 2 `D Flip-Flop`s `M1, M0`):**
    - `M0_next = btn`, `M1_next = (btn · M1 · ~M0) + (M0 · ~btn)`, `moore = M1 · M0`.
    - Transitions `00 --1--> 01 --0--> 10 --1--> 11` (output `moore = 1` only in state `11`, supporting overlapping `10101` via `11 --0--> 10 --1--> 11`).

### `sequencial/7_Single_traffic_light.circ`
- **Main Circuit:** `main`
- **Purpose:** Single-direction 3-phase traffic-light controller cycling Green → Yellow → Red, holding each phase for 4 clock ticks.
- **Inputs & Outputs:**
  - **Inputs:** `Clock`, 1-bit unlabeled enable `Pin` (`Register.WE`, must be `1` to run), and `Button` (asynchronous reset).
  - **Outputs:** Three `LED`s: Green (`#00ff00`), Yellow (`#f0a900`), and Red (default red).
- **Internal Architecture & Logic:**
  - **Timer (`Register#19`, 2-bit):** `WE` tied to Constant `1`, increments by `1` every cycle (`0 → 1 → 2 → 3 → 0`); `Adder.Cout` pulses high once every 4 ticks when wrapping from `3` to `0`.
  - **State (`Register#18`, 2-bit):** Advances on `Adder.Cout` (`Multiplexer#13`) and wraps back to `00` when `state + 1 == 3` (`Comparator#17` with Constant `0x3` + `Multiplexer#14`).
  - **Output Decoder:** `Splitter#3` swaps bit indices (`bit0="1", bit1="0"`) so `NOT`/`AND` gates light Green (`00`), Yellow (`01`), and Red (`10`).

### `sequencial/8_traffic_system.circ`
- **Main Circuit:** `main`
- **Purpose:** Initial 2-way North-South / East-West intersection traffic-light controller using two timer/limit registers and one state register.
- **Inputs & Outputs:**
  - **Inputs:** `Clock` and `Button` `reset`.
  - **Outputs:** Six unlabeled `LED`s arranged as two groups of Green (`#00f004`), Yellow (`#f0b900`), and Red (default red).
- **Internal Architecture & Implementation Details:**
  - 2-bit state register cycles `00` (NS Green, EW Red) → `01` (NS Yellow, EW Red) → `10` (NS Red, EW Green) → `11` (NS Red, EW Yellow) using `Splitter`, `NOT`, and `AND` gates.
  - Timing uses a 2-bit `timer` register (`+1`), a 2-bit `limit` register (`+2`), and a `Comparator` checking `(timer + 1) == limit`. Because `Adder16.Cout` (`limit + 2 >= 4`) directly drives the state-advance mux while `limit = 2` spans cycles 4 and 5, states `00` and `10` stay active for 5 cycles while yellow states `01` and `11` stay active for 1 cycle (12-cycle period: `5 + 1 + 5 + 1`; corrected in `8_traffic_system - Copy.circ`).

### `sequencial/8_traffic_system - Copy.circ`
- **Main Circuit:** `main`
- **Purpose:** Revised, clean 2-way NS/EW traffic-light controller replacing the two 2-bit timing registers with a single 4-bit master counter.
- **Inputs & Outputs:**
  - **Inputs:** `Clock` `clk` and `Button` `reset`.
  - **Outputs:** Six labeled `LED`s: `NS_GREEN`, `NS_YELLOW`, `NS_RED`, `EW_GREEN`, `EW_YELLOW`, `EW_RED`.
- **Internal Architecture & Logic:**
  - **4-bit Master Timer (`Register#26`):** Increments `0..11` (`0x0..0xb`) and resets to `0` when `timer == 11` (`0xb`).
  - **Phase Threshold Comparators:** Four 4-bit `Comparator`s check `timer == 3`, `5`, `9`, and `11` (`0x3, 0x5, 0x9, 0xb`); a 4-input `OR Gate` triggers the 2-bit `state` register (`Register#25`) to increment:
    - `00` (`NS_GREEN`, `EW_RED`): ticks `0–3` (**4 cycles**)
    - `01` (`NS_YELLOW`, `EW_RED`): ticks `4–5` (**2 cycles**)
    - `10` (`NS_RED`, `EW_GREEN`): ticks `6–9` (**4 cycles**)
    - `11` (`NS_RED`, `EW_YELLOW`): ticks `10–11` (**2 cycles**)

### `sequencial/9_wending_machine.circ`
- **Main Circuit:** `main`
- **Purpose:** Finite State Machine for a 10¢ vending machine accepting nickels (5¢) and dimes (10¢) with change return.
- **Inputs & Outputs:**
  - **Inputs:** 1-bit `Pin`s `D` (dime, 10¢) and `N` (nickel, 5¢), `Clock`, and `Button` `RESET`.
  - **Outputs:** Two `LED`s labeled `DISPENSE` and `CHANGE` (5¢ change).
- **Internal Architecture & State Table:**
  - Uses one `D Flip-Flop` (`Q = 0` for 0¢ stored, `Q = 1` for 5¢ stored):
    - `Q_next = Q·(~D)·(~N) + (~Q)·N`
    - `DISPENSE = D + N·Q`
    - `CHANGE = Q·D`
  - **Behavior:**
    - `Q = 0` (0¢): `N=1,D=0` → `Q=1` (0¢→5¢); `D=1,N=0` → `DISPENSE=1, CHANGE=0, Q=0`.
    - `Q = 1` (5¢): `N=1,D=0` → `DISPENSE=1, CHANGE=0, Q=0`; `D=1,N=0` → `DISPENSE=1, CHANGE=1, Q=0`.

### `sequencial/10_door_lock.circ`
- **Main Circuit:** `main` (includes subcircuit `clock_enter`)
- **Purpose:** 3-digit (`2 → 3 → 1`) sequential combination door-lock controller.
- **Subcircuits:**
  - `clock_enter`: Local subcircuit implementing the same 3-DFF rising-edge button-to-pulse detector as `5_btn_to_pulse.circ` (`enter`, `clock` → `O`). *(The project also references `file#5_btn_to_pulse.circ` in its library list, though it instantiates the local `clock_enter` subcircuit.)*
- **Inputs & Outputs:**
  - **Inputs:** 2-bit `Pin` `digits` (`0`–`3`), 1-bit `Pin` `enter`, 1-bit `Pin` `reset`, and `Clock`.
  - **Output:** `LED` `open_gate` (green `#0af000`).
- **Internal Architecture & State Machine:**
  - Two `D Flip-Flop`s store 2-bit state `S = {Q1, Q0}` (`00`, `01`, `10`, `11`).
  - A 2-bit 4:1 `Multiplexer` selects the expected digit per state (`00 → 2`, `01 → 3`, `10 → 1`, `11 → 0`) and compares it with `digits` via a 2-bit `Comparator` (`EQ`).
  - On each `enter` pulse (`clock_enter.O == 1`): matching `digits` advances `00 → 01 → 10 → 11`; any mismatch returns to `00`.
  - Reaching state `11` lights `open_gate` (`Q1 · Q0`); another `enter` pulse returns to `00` (locked), and `reset` asynchronously clears both flip-flops.

### `sequencial/11_RAM_4X8.circ`
- **Main Circuit:** `ram_circ`
- **Purpose:** Structural 4 × 8-bit dual-address (separate read/write port) RAM built from registers, a decoder, and a multiplexer.
- **Inputs & Outputs:**
  - **Inputs:** 1-bit `WE` (write enable), 2-bit `WA` (write address), 8-bit `WD` (write data), 2-bit `RA` (read address), and `Clock` `CLK`.
  - **Output:** 8-bit `RD` (read data).
- **Internal Architecture & Logic:**
  - Four 8-bit `Register`s (`R0`, `R1`, `R2`, `R3`) share `WD` and `CLK`.
  - Write path: A 2-to-4 `Decoder` (`sel = WA`) gated with `WE` through four 30px `AND Gate`s drives `R0.WE`–`R3.WE`.
  - Read path: An 8-bit 4:1 `Multiplexer` (`sel = RA`) selects `R0.Q`–`R3.Q` onto `RD` asynchronously/combinationally.

### `sequencial/12_program_counter.circ`
- **Main Circuit:** `Program_counter`
- **Purpose:** Standalone 4-bit Program Counter paired with a 4×8 instruction ROM (building block for `15_cpu.circ`).
- **Inputs & Outputs:**
  - **Inputs:** `Clock` `clk`, 1-bit `reset`, 1-bit `INC`, 1-bit `Load`, and 4-bit `Target`.
  - **Outputs:** 4-bit `PC` and 8-bit `INSRT`.
- **Internal Architecture & Logic:**
  - A 4-bit `Register` (write enable tied to Constant `1`, async `reset`) holds `PC`.
  - A 4-bit `Adder` adds Constant `1` to `PC`. Two cascaded 4-bit 2:1 `Multiplexer`s enforce priority `Load > INC > Hold` (`Load=1 → Target`, `Load=0 & INC=1 → PC+1`, `Load=0 & INC=0 → PC`).
  - `PC` addresses a `4×8` `ROM` (initialized to all `0` in this standalone file) driving `INSRT`.

### `sequencial/13_calculating_part.circ`
- **Main Circuit:** `accumulator`
- **Purpose:** Standalone 8-bit accumulator datapath with add, subtract, immediate load, synchronous clear, and zero-flag comparison (building block for `15_cpu.circ`).
- **Inputs & Outputs:**
  - **Inputs:** 1-bit `enable`, `Clock` `CLK`, 1-bit `sub`, 1-bit `Load`, 1-bit `reset`, 8-bit `IMM`, and an unlabeled 8-bit reference/reset-value `Pin` at `(830,360)`.
  - **Outputs:** 8-bit `ACC` and `LED` `Z`.
- **Internal Architecture & Logic:**
  - An 8-bit `Register` stores `ACC` (controlled by `enable`, `CLK`, and async `reset`).
  - An 8-bit `Adder` (`ACC + IMM`) and 8-bit `Subtractor` (`ACC - IMM`) feed `Mux0` (`sel = sub`).
  - `Mux1` (`sel = Load`) overrides the arithmetic result with `IMM`; `Mux2` (`sel = reset`) overrides with the 8-bit value on pin `(830,360)` (intended to be `0`).
  - An 8-bit `Comparator` compares `ACC` against pin `(830,360)` and drives the `Z` LED (`EQ`).

### `sequencial/14_cpu_part.circ`
- **Main Circuit:** `fsm`
- **Purpose:** Standalone 2-bit control-unit Finite State Machine for the Fetch–Execute–Halt cycle (building block for `15_cpu.circ`).
- **Inputs & Outputs:**
  - **Inputs:** 2-bit `IR` (instruction opcode), `Clock` `CLK`, and 1-bit `RESET`.
  - **Outputs:** Seven `LED`s: `PC_INC`, `IR_LD`, `HALT`, `LOAD_IMM`, `ACC_LD`, `PC_LD`, and `HOLD`.
- **Internal Architecture & State Transitions:**
  - Two `D Flip-Flop`s hold state `{Q1, Q0}` decoded by a 2-to-4 `Decoder`:
    - **State `00` (Fetch):** Asserts `PC_INC = 1` and `IR_LD = 1`; transitions to `01`.
    - **State `01` (Execute):** Enables a 1-to-4 `Demultiplexer` controlled by `IR[1:0]`:
      - `IR = 00`: asserts `LOAD_IMM` and `ACC_LD`; next state = `00`.
      - `IR = 01`: asserts `ACC_LD` (add/accumulate); next state = `00`.
      - `IR = 10`: asserts `PC_LD` (jump); next state = `00`.
      - `IR = 11`: asserts `HOLD`; next state = `10` (Halt).
    - **State `10` (Halt):** Asserts `HALT = 1`; loops in `10` until `RESET`.

### `sequencial/15_cpu.circ`
- **Main Circuit:** `main` (with subcircuits `acc`, `fsm_circut`, `pc`)
- **Purpose:** Integrates the Program Counter + ROM (`pc`), Instruction Register (`IR`), Control Unit (`fsm_circut`), and Accumulator (`acc`) into a complete 8-bit CPU.
- **Subcircuits:**
  - `pc`: Identical structure to `12_program_counter.circ` (output `PC_op`, `INSRT`), with its `4×8` `ROM` loaded with the 5-byte program `00 43 43 43 c0`:
    - Addr `0`: `0x00` (`opcode 00`, `imm 0`) → Load `0` into `ACC`
    - Addr `1–3`: `0x43` (`opcode 01`, `imm 3`) → Add `3` to `ACC` three times (`ACC = 9`)
    - Addr `4`: `0xc0` (`opcode 11`, `imm 0`) → Halt (`HLDA = 1`)
  - `fsm_circut`: Matches `14_cpu_part.circ` (`fsm`), replacing output LEDs with output `Pin`s (`PC_INC`, `IR_LD`, `ACC_LD`, `LOAD_IMM`, `HLDA`, `PC_LD`, `STATE`).
  - `acc`: Matches `13_calculating_part.circ` (`accumulator`) with Constant `0x0` hardwired for the zero/reset reference and an explicit `<appear>` block (`enable`, `IMM`, `sub`, `Load`, `reset`, `clk` → `ACC`, `z`).
- **Top-Level (`main`) Wiring & Observed Issue:**
  - Instantiates `pc`, `fsm_circut`, `acc`, an 8-bit `Register` (Instruction Register, enabled by `IR_LD`), `Splitters` extracting `IR[7:6]` (2-bit opcode to `fsm_circut.IR`) and `IR[3:0]` (4-bit `Target` to `pc` and zero-extended 8-bit immediate to `acc`), two `Hex Digit Display`s (`PROGRAM_COUNTER` and 2-bit `STATE`), `HOLD` and `ZERO_FLAG` LEDs, and 8-bit `INSTRUCTION` / `ACCUMULATOR` output pins.
  - **Important `<appear>` Port Alignment Note:** In `acc`'s `<appear>` block, the left-side ports were positioned at `y = 60, 80, 90, 100, 110, 120` (10px spacing on the lower pins) instead of uniform 20px spacing (`60, 80, 100, 120, 140, 160`). Because `main`'s wires connect on a 20px grid (`y = 250, 270, 290, 310, 330, 350`), `Clock` connects to `acc.IMM`, the 8-bit immediate connects to `acc.Load`, `Constant 0x0` connects to `acc.clk`, `LOAD_IMM` and `reset` miss `acc`'s ports, and `acc.sub`/`acc.reset` remain unconnected in the current saved state.

### `sequencial/test`
- **Format:** Plain-text Logisim memory image (`v3.0 hex words addressed`, 76 bytes).
- **Contents:**
  ```text
  v3.0 hex words addressed
  0: 00 43 43 43 c0 00 00 00 00 00 00 00 00 00 00 00
  ```
- **Role:** Stores the 16-byte machine-code program (`LOAD 0`, `ADD 3` × 3, `HALT`, zero-padded) matching the ROM image embedded inside `15_cpu.circ`'s `pc` subcircuit.
