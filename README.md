# Simple Processor in SystemVerilog

A small processor that works with 4-bit numbers and 12-bit instructions, designed for a Basys 3 board (Artix-7 FPGA). It loads, stores, adds and subtracts. Individual project for the digital design course at Bilkent University, December 2022.

## How it works

An instruction comes from a stored program or from the switches on the board. The controller decodes it and sends the control signals for the data memory, the register file and the ALU.

- **Left button:** runs the next line of the stored program, with the switch enable off
- **Right button:** runs the instruction set on the switches, with the switch enable on
- **Display:** shows the two register values being read and the ALU result

| Part | Size |
| --- | --- |
| Register file | 8 registers of 4 bits |
| Data memory | 16 slots of 4 bits |
| Instruction memory | 8 instructions of 12 bits |

## Instructions

`x` marks a bit that is not used.

| Instruction | Bits | What it does |
| --- | --- | --- |
| Load | `000 xx rrr aaaa` | register r = memory[a] |
| Store | `001 xx rrr aaaa` | memory[a] = register r |
| Add | `101 ddd bbb aaa` | register d = register a + register b |
| Subtract | `110 ddd bbb aaa` | register d = register a - register b |

## Design notes

- **Subtraction reuses addition.** It inverts the second number and sets the first carry to 1, on the same kind of full adder.
- **One press counts once.** After a press, the debouncer ignores the button for 25 million clock cycles, a quarter of a second at 100 MHz.

## Files

- [simple_processor.sv](simple_processor.sv): the whole design and its testbenches, as submitted. The top module is `SPTestBasys`.

## Limits

- The brief asked for seven instructions. The two sorting instructions were designed on paper only, and display was not implemented.
- The testbenches still use names from an earlier version of the design, so they need updating before they run.
- The pin constraints file for the board is not included.
