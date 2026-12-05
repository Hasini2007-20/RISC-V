# 32-bit Single-Cycle RISC-V Processor on the Basys3 FPGA

A small RISC-V (RV32I subset) processor written in Verilog and run on a Digilent Basys3 board. It runs a short program that adds up the first **n** natural numbers (1 + 2 + 3 + ... + n). You set **n** on the slide switches, and the answer shows up in binary on the LEDs and in decimal on the seven-segment display.

We built this to understand how an instruction set actually turns into hardware, so we kept the design small and easy to read rather than fast or fancy.

**Team:** Rajagiri Moksha Sri Harini (25EC01032) and Pippadipally Hasini (25EC01027)

---

## What it does

- Reads **n** (0 to 255) from switches SW1 to SW8.
- Runs a loop on the processor that computes n(n + 1)/2.
- Shows the sum in binary on LD0 to LD15 and in decimal on the four-digit display.
- Repeats forever, so the output follows the switches. Moving a switch updates the result almost instantly (the worst case, n = 255, takes 770 clock cycles, about 31 microseconds).

| Item | Details |
|---|---|
| Board | Digilent Basys3 (Artix-7 XC7A35T, part `xc7a35tcpg236-1`) |
| Tools | Verilog, Xilinx Vivado |
| Design | 32-bit, single-cycle, RV32I subset |
| Clock | 100 MHz board clock divided by 4 = 25 MHz for the processor |
| Input | SW1 to SW8 for n, SW0 for reset |
| Output | 16 LEDs (binary), 4-digit seven-segment display (decimal) |

---

## Files in this repository

| File | What it does |
|---|---|
| `riscv_top_final.v` | Top level (module `riscv_top`). Wires the clock divider, switch synchronisers, processor, memories and display to the board pins. |
| `clk_divider.v` | Divides the 100 MHz clock down to 25 MHz. |
| `riscv_core.v` | The processor core: program counter, datapath wiring, branch decision and write-back mux. |
| `alu.v` | Add, subtract, AND, OR, plus a zero flag used for branches. |
| `reg_file.v` | 32 x 32-bit register file. x0 always reads as 0. |
| `imm_gen.v` | Builds the sign-extended immediate for I, S, B and U instructions. |
| `control_unit.v` | Turns the opcode and funct fields into control signals. |
| `instr_mem.v` | Read-only memory holding the program. |
| `data_mem.v` | 64-word RAM plus the memory-mapped switches and LEDs. |
| `seven_seg.v` | Drives the seven-segment display and converts the sum to decimal. |
| `tb_riscv__final.v` | Simulation testbench (module `tb_riscv`). Not used for synthesis. |
| `basys3_final.xdc` | Constraints file: pin assignments and the 100 MHz clock. |

---

## How it works

Each instruction is fetched, decoded, executed and written back in a single clock cycle. The program counter moves forward by 4 each cycle, or jumps by an offset when a branch is taken. The ALU subtracts the two registers and checks the zero flag to decide `beq` and `bne`.

### Instructions supported

| Type | Instructions |
|---|---|
| R | `add`, `sub`, `and`, `or` |
| I | `addi`, `andi`, `ori`, `lw` |
| S | `sw` |
| B | `beq`, `bne` |
| U | `lui` |

The sum program itself only needs `lui`, `lw`, `addi`, `add`, `beq`, `bne` and `sw`. The others are there because the hardware supports them.

### Memory map

There are no special input or output instructions. The switches and LEDs sit at fixed addresses and are used with ordinary `lw` and `sw` (memory-mapped I/O).

| Address | Device | Access |
|---|---|---|
| `0x0000` - `0x00FF` | Data RAM (64 words) | Read / write |
| `0x1000` | Slide switches (the value n) | Read only (`lw`) |
| `0x1004` | LEDs and seven-segment display (the sum) | Write only (`sw`) |

### Registers used by the program

| Register | Use |
|---|---|
| x0 | Constant zero |
| x5 | I/O base address (`0x1000`) |
| x10 | n, counts down to 0 |
| x11 | Running sum |

### The program (from `instr_mem.v`)

| Address | Machine code | Instruction |
|---|---|---|
| `0x00` | `0x000012B7` | `lui  x5, 1` |
| `0x04` | `0x0002A503` | `lw   x10, 0(x5)` |
| `0x08` | `0x00000593` | `addi x11, x0, 0` |
| `0x0C` | `0x00050863` | `beq  x10, x0, +16` |
| `0x10` | `0x00A585B3` | `add  x11, x11, x10` |
| `0x14` | `0xFFF50513` | `addi x10, x10, -1` |
| `0x18` | `0xFE051CE3` | `bne  x10, x0, -8` |
| `0x1C` | `0x00B2A223` | `sw   x11, 4(x5)` |
| `0x20` | `0xFE0002E3` | `beq  x0, x0, -28` |

In plain words: set up the I/O address, read n, clear the sum, then keep adding n to the sum and counting n down until it hits zero. Write the sum to the LEDs, then jump back and read the switches again. One pass takes 5 + 3n instructions.

### Switch handling and clock

The switches and reset are not in step with the processor clock, so each one goes through two flip-flops before the processor sees it. This avoids metastability. The divided clock is generated inside the FPGA, so it goes through a `BUFG` global clock buffer.

### Display

The four digits share the same segment lines, so the driver lights one digit at a time and cycles through them fast enough (about 760 times per second per digit) that they all look lit. The 16-bit sum is split into ones, tens, hundreds and thousands, and leading zeros are blanked.

> **Display limit:** four digits only go up to 9999, so the display is correct for n up to 140 (sum 9870). For larger n, the display shows dashes. The LEDs always show the exact binary value, up to 32640 for n = 255.

---

## Running it

### 1. Simulate

1. Create a new RTL project in Vivado for the part `xc7a35tcpg236-1`.
2. Add all the `.v` design files and `basys3_final.xdc`.
3. Add `tb_riscv__final.v` as a **simulation source** only.
4. Set `riscv_top` as the top module and run behavioural simulation.

The testbench tries n = 10, 100, 0 and 255 and prints the LED value for each, with the expected result next to it.

### 2. Put it on the board

1. Run synthesis, implementation and generate the bitstream.
2. Connect the Basys3 and program it.

### 3. Using the board

| Control | What it does |
|---|---|
| SW0 | Reset. Keep it **down** to run. Flip it up and back down to reset. |
| SW1 to SW8 | n in binary. SW1 is the least significant bit. |
| LD0 to LD15 | The sum in binary. |
| Seven-segment display | The sum in decimal. |

### Example inputs

| n | SW8 ... SW1 | Sum | LEDs (LD15 ... LD0) | Display |
|---|---|---|---|---|
| 0 | `00000000` | 0 | `0000 0000 0000 0000` | 0 |
| 1 | `00000001` | 1 | `0000 0000 0000 0001` | 1 |
| 5 | `00000101` | 15 | `0000 0000 0000 1111` | 15 |
| 10 | `00001010` | 55 | `0000 0000 0011 0111` | 55 |
| 100 | `01100100` | 5050 | `0001 0011 1011 1010` | 5050 |
| 255 | `11111111` | 32640 | `0111 1111 1000 0000` | ---- |

---

## Limitations and ideas for later

- Only a small part of RV32I is implemented. Shifts, `slt`, the other loads and stores, and `jal` / `jalr` are missing.
- The program is fixed in `instr_mem.v`. Loading programs from a file or over UART would make it reusable.
- The display cannot show sums above 9999. Scrolling the digits would fix that.
- A pipelined version would allow a much higher clock frequency.

## References

- The RISC-V Instruction Set Manual, Volume I: Unprivileged ISA, RISC-V International
- D. Patterson and J. Hennessy, *Computer Organization and Design: RISC-V Edition*
- S. Harris and D. Harris, *Digital Design and Computer Architecture: RISC-V Edition*
- Digilent, *Basys 3 FPGA Board Reference Manual*
