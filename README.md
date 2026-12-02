# Digital Logic Design with Logisim Evolution

This repository contains learning exercises and small projects in digital design,
created using [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) 4.1.0.
It includes combinational and sequential circuits covering logic gates, arithmetic,
multiplexers, counters, memory, and CPU components.

## Requirements

- Logisim Evolution 4.1.0 or a compatible later version
- Java 21 or newer

## Getting Started

1. Install Logisim Evolution and ensure Java is available.
2. Clone or download this repository.
3. Open a `.circ` file in Logisim Evolution using **File > Open**.
4. Choose a circuit from `combinational/` or `sequential/`.
5. Use the simulation controls and the `Poke` tool to change inputs and observe outputs.

Enable **Simulate > Tick Enabled** for clock-driven circuits.

## Combinational Circuits

| File | Project |
|---|---|
| `2_addition_of_2_number_with_overflow.circ` | Two-number adder overflow detector |
| `3_prime_number.circ` | Gray-code prime-number detector |
| `4_gt_lt_eq_problem.circ` | Greater-than, less-than, and equal comparator |
| `4x6_multiplier.circ` | 6-bit by 4-bit multiplier |
| `5_mux.circ` | 2-bit by 2-bit multiplier |
| `6_divisible_by_BCD.circ` | BCD divisibility-by-3 detector |
| `8_3_number_comparition.circ` | Three-number maximum selector |
| `9_parity.circ` | Parity generator and checker |
| `10_MUX_ADEDER.circ` | Multiplexer-based adder |
| `11_16mux_with_2.circ` | 16-input multiplexer built from 2-input multiplexers |
| `12_min_max.circ` | Minimum and maximum selector |
| `13_alu.circ` | 4-bit arithmetic logic unit |
| `14_DECODER.circ` | Instruction decoder |
| `15_MULTI_TASK.circ` | 4-bit, 8-operation ALU |
| `auto_light_system.circ` | Automatic light controller |
| `carry_look_ahead_adder_3_bit.circ` | 3-bit adder with lookahead carry logic |
| `traffic_light.circ` | Combinational traffic-light logic |

## Sequential Circuits

| File | Project |
|---|---|
| `1_sr_and_gated_D_latch.circ` | SR latch and gated D latch |
| `2_masterSlave_D.circ` | Master-slave D flip-flop |
| `3_SIPO.circ` | Serial-in, parallel-out register |
| `4_mod_10_register_counter.circ` | Modulo counter |
| `5_btn_to_pulse.circ` | Button-to-pulse converter |
| `6_sequence_detecteor_101.circ` | 101 sequence detector |
| `7_Single_traffic_light.circ` | Single-road traffic-light controller |
| `8_traffic_system.circ` | Two-way traffic controller (initial design) |
| `8_traffic_system - Copy.circ` | Two-way traffic controller (revised design) |
| `9_wending_machine.circ` | Vending-machine controller |
| `10_door_lock.circ` | Door-lock controller |
| `11_RAM_4X8.circ` | 4 x 8 RAM |
| `12_program_counter.circ` | Program counter and instruction ROM |
| `13_calculating_part.circ` | CPU accumulator datapath |
| `14_cpu_part.circ` | CPU control-unit FSM |
| `15_cpu.circ` | Complete CPU circuit |
| `test` | Logisim ROM program image used by the CPU project |

See [desc.md](desc.md) for detailed circuit descriptions and implementation notes.

## Repository Structure

```text
Digital Design/
├── combinational/  Combinational logic projects
├── sequential/     Sequential logic projects and ROM image
├── README.md       Repository overview and circuit index
└── desc.md         Detailed circuit reference
```
