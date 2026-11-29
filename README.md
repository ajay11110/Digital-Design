# Digital Logic Design with Logisim Evolution

This repository contains my learning exercises and small projects in digital design,
created using [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) 4.1.0.
It includes combinational and sequential circuits covering topics such as logic gates,
arithmetic, multiplexers, counters, memory, and CPU components.

## Requirements

- Logisim Evolution 4.1.0 or a compatible later version
- Java 21 or newer

## Getting Started

1. Install Logisim Evolution and ensure Java is available.
2. Clone or download this repository.
3. Open the project in Logisim Evolution:
   ```text
   File > Open
   ```
4. Select any `.circ` file from the `combinational` or `sequencial` directory.
5. Use the simulation controls and the `Poke` tool to change input values and observe outputs.

The top-level design in each file is available in the circuit window and can be opened with
**Simulate > Tick Enabled** for clock-driven circuits.

## Combinational Circuits

| File | Project |
|---|---|
| `2_addition_of_2_number_with_overflow.circ` | Two-number adder with overflow |
| `3_prime_number.circ` | Prime-number detector |
| `4_gt_lt_eq_problem.circ` | Greater-than, less-than, and equal comparator |
| `5_mux.circ` | Multiplexer |
| `6_divisible_by_BCD.circ` | BCD divisibility circuit |
| `8_3_number_comparition.circ` | Three-number comparison |
| `9_parity.circ` | Parity checker |
| `10_MUX_ADEDER.circ` | Multiplexer-based adder |
| `11_16mux_with_2.circ` | 16-input multiplexer using 2-input multiplexers |
| `12_min_max.circ` | Minimum and maximum selector |
| `13_alu.circ` | Arithmetic logic unit |
| `14_DECODER.circ` | Decoder |
| `15_MULTI_TAASK.circ` | Multi-task combinational circuit |
| `auto_light_system.circ` | Automatic light system |
| `traffic_light.circ` | Traffic-light controller |
| `xor_gate.circ` | XOR gate implementation |
| `logism.circ` | General Logisim experiment |
| `ok.circ` | Small test circuit |
| `test.circ` | General test circuit |

## Sequential Circuits

| File | Project |
|---|---|
| `1_sr_and_gated_D_latch.circ` | SR latch and gated D latch |
| `2_masterSlave_D.circ` | Master-slave D flip-flop |
| `3_SIPO.circ` | Serial-in, parallel-out register |
| `4_mod_10_register_counter.circ` | Mod-10 counter |
| `5_btn_to_pulse.circ` | Button-to-pulse converter |
| `6_sequence_detecteor_101.circ` | 101 sequence detector |
| `7_Single_traffic_light.circ` | Single-road traffic-light controller |
| `8_traffic_system.circ` | Traffic-system controller |
| `8_traffic_system - Copy.circ` | Alternate traffic-system design |
| `9_wending_machine.circ` | Vending-machine controller |
| `10_door_lock.circ` | Door-lock controller |
| `11_RAM_4X8.circ` | 4 x 8 RAM |
| `12_program_counter.circ` | Program counter |
| `13_calculating_part.circ` | CPU calculation unit |
| `14_cpu_part.circ` | CPU component |
| `15_cpu.circ` | Complete CPU circuit |

## Repository Structure

```text
Digital Design/
├── combinational/       Combinational logic projects
├── sequencial/          Sequential logic projects
└── README.md
```

> **Note:** `sequencial` is the existing folder name and is preserved as-is.
