---
title: "Adding a Custom Assembly Instruction to a Processor"
date: 2026-12-25
categories: [Hardware]
tags: [hardware, assembly]
---

## Introduction

To explore this topic in practice, I designed a custom instruction called `MYMUL` for the RISC-V architecture and added support for it to QEMU. The instruction does one simple thing: it multiplies two numbers.

The multiplication itself isn't the interesting part. What I wanted to understand was everything around it: how an instruction is encoded, how a processor (or in this case, an emulator) recognizes it, and how its behavior can be described in different ways depending on the control unit architecture. I used QEMU 11.2.0 in RISC-V 64-bit Linux user mode as the playground.

## Step 1: Defining the Instruction Structure

Every processor instruction is ultimately a set of bits. By examining them, the processor figures out what operation it has to perform and where to get its data from.

In RISC-V, instructions that take their inputs from registers and write their output to a register use the **R-Type** format. It's a 32-bit pattern that lays out the instruction's information in fixed fields: the destination register (`rd`), two source registers (`rs1` and `rs2`), and fields that identify the operation (`funct7`, `funct3` and the `opcode`).

RISC-V also reserves a region of the opcode space called **Custom-0** for vendor-specific instructions, so it's guaranteed not to collide with any standard extension. That's where I placed `MYMUL`. The pattern I chose looks like this:

```text
funct7   rs2    rs1    funct3  rd     opcode
0000000  .....  .....  000     .....  0001011   (custom-0)
```

Since the assembler has never heard of a `MYMUL` mnemonic, I can't just write `mymul a0, a1, a2` in an assembly file. Instead, I use the `.insn` directive, which tells the assembler to emit a raw instruction word from the fields I give it:

```asm
.insn r 0x0b, 0, 0, a0, a1, a2
```

This produces an R-Type instruction with opcode `0x0b` (Custom-0), `funct3 = 0`, `funct7 = 0`, destination `a0` and sources `a1`, `a2`.

## Step 2: Teaching QEMU What the Instruction Does

Defining the encoding isn't enough. If I run the program now, QEMU has no idea what those bits mean. I needed to tell it what the instruction should do, and that takes three pieces.

**The decoder.** First, I changed QEMU's decoder so it can recognize the encoding. RISC-V instructions in QEMU are described in `target/riscv/insn32.decode`, and adding `MYMUL` is a single line that mirrors the bit pattern above:

```text
mymul  0000000 ..... ..... 000 ..... 0001011 @r
```

**The translator.** Next, in the translator, I specified that once this instruction is recognized, a function called a *helper* should be executed. The translator reads the two source registers, calls the helper, and writes the result into the destination register:

```c
gen_helper_mymul(dest, src1, src2);
```

**The helper.** A helper in QEMU is a plain C function that holds the actual execution logic of an instruction. It's declared in `target/riscv/helper.h` like this:

```c
DEF_HELPER_2(mymul, i64, i64, i64)
```

Two 64-bit inputs, one 64-bit output. The interesting part is what goes *inside* that helper.

## Step 3: A Microprogrammed Approach

In a **microprogrammed** architecture, the execution of every machine instruction is controlled by a set of lower-level instructions called **micro-instructions**. Each micro-instruction specifies what control operation happens in one step, and which step the execution continues with next. The collection of micro-instructions that controls a single machine instruction is called a **microprogram**.

Instead of implementing the multiplication algorithm directly in C inside the helper, I followed this microprogrammed approach. I wrote a small **microcode execution engine** inside the helper. It reads micro-instructions from an external file with a `.mem` extension and executes them one by one.

Each micro-instruction is a 32-bit control word:

```text
31          28 27          20 19          12 11           0
+-------------+--------------+--------------+--------------+
|   OPCODE    |     NEXT     |    BRANCH    |   RESERVED   |
+-------------+--------------+--------------+--------------+
```

The opcode selects the micro-operation (initialize, add, shift left, shift right, decrement the counter, conditional branch on the counter, conditional branch on the lowest bit of the multiplier, jump, end). `NEXT` is the address the microprogram continues at, and `BRANCH` is the alternative address used by the conditional operations.

With these building blocks, the classic **shift-and-add** multiplication algorithm becomes a short microprogram. For every bit of the multiplier: if the lowest bit is 1, add the (shifted) multiplicand to the result; then shift the multiplicand left, shift the multiplier right, decrement the counter, and repeat until the counter reaches zero. The microprogram I used is just nine words:

```text
00101000
10208000
20403000
30404000
40505000
50606000
60707000
70101000
80808000
```

The big advantage of this design is that **changing the logic of the instruction doesn't require rebuilding QEMU**. The helper reads the file every time `MYMUL` executes, so I can just edit the microcode file and run the same binary again. The path of the file is passed through an environment variable:

```bash
QEMU_MYMUL_MICROCODE=./microcode/mymul.mem ./build/qemu-riscv64 ./mul
```

## Result

After the changes were complete, I wrote an assembly program that loads the values 6 and 7 into two registers and feeds them to `MYMUL` through `.insn`. Running it gives the expected result, 42 (the program returns it as its exit code):

```bash
$ QEMU_MYMUL_MICROCODE=./microcode/mymul.mem ./build/qemu-riscv64 ./mul
$ echo $?
42
```

To prove the behavior really comes from the external file, I pointed the same binary to a different microprogram that does nothing except initialize and end. The result changes to 0, with no recompilation of QEMU at all. And if the microcode file isn't available, execution of the instruction stops with an *Illegal Instruction* error.

## Additional Notes: Control Unit Architecture

It's worth putting this experiment in the context of how real processors are built.

In a **hardwired** architecture, the control logic is designed using logic circuits and state machines. To add an instruction like `MYMUL` to such a processor, the decoder and the control logic have to be modified so they can handle the sequence of operations the new instruction requires.

In a **microprogrammed** architecture, the execution of each instruction is managed through a set of micro-instructions, so the same job is closer to writing a new microprogram.

In both approaches, though, the **datapath** must provide the resources the operation needs, for example an ALU, registers, and the paths to move data between them. No amount of clever control logic can multiply two numbers if the hardware underneath can't add and shift.

One limitation of my implementation is worth mentioning: the decoder entry for `MYMUL` still lives in the QEMU source. The `.mem` file can change *how* the instruction behaves, but it can't introduce a brand new opcode without touching the decoder.

![custom-instruction-riscv](/assets/img/custom-instruction-riscv.png)
