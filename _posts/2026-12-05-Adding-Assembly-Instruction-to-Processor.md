---
title: "Adding a Custom Assembly Instruction to a Processor"
date: 2026-12-25
categories: [Hardware]
tags: [hardware, assembly]
---

## Introduction

To explore this topic in practice, I designed a custom instruction called `MYMUL` for the RISC-V architecture and added support for it to QEMU. The instruction does one simple thing: it multiplies two numbers.

The multiplication itself isn't the interesting part. What I wanted to understand was everything around it: how an instruction is encoded, how a processor (or in this case, an emulator) recognizes it, and how its behavior can be described in different ways depending on the control unit architecture. I used QEMU 11.2.0 in RISC-V 64-bit Linux user mode as the playground.

The post follows the same order I worked in: first the instruction structure, then teaching QEMU to recognize and execute it, and finally the part I found most interesting, implementing its behavior as a microprogram that lives in an external file.

## Step 1: Defining the Instruction Structure

Every processor instruction is ultimately converted into a set of bits. By examining those bits, the processor figures out which operation it has to perform and where to fetch the data it needs from.

In RISC-V, instructions whose inputs and outputs are registers use a format called **R-Type**. It's a 32-bit pattern that defines how the information of the instruction is laid out: fields for the destination register (`rd`), two source registers (`rs1` and `rs2`), and fields that identify the operation itself (`funct7`, `funct3` and the `opcode`).

RISC-V also reserves a region of the opcode space called **Custom-0** for vendor-specific instructions, so a custom instruction placed there never collides with a standard extension. That's where I defined the encoding of `MYMUL`:

```text
funct7   rs2    rs1    funct3  rd     opcode
0000000  .....  .....  000     .....  0001011   (custom-0)
```

There's a practical problem, though: the assembler doesn't know a `MYMUL` mnemonic, so I can't simply write `mymul a0, a1, a2` in an assembly file. To generate the encoding from assembly, I used the `.insn` directive, which makes the assembler emit a raw instruction word built from the fields I specify:

```asm
.insn r 0x0b, 0, 0, a0, a1, a2
```

This emits an R-Type instruction with opcode `0x0b` (Custom-0), `funct3 = 0`, `funct7 = 0`, destination register `a0` and source registers `a1` and `a2`.

## Step 2: Teaching QEMU What the Instruction Does

Defining the encoding alone isn't enough. If I ran the program now, QEMU would reach those 32 bits and have no idea what they mean. I also had to tell it what the instruction should *do*. In QEMU's RISC-V target this takes three cooperating pieces: the decoder, the translator, and a helper function.

**The decoder.** First, I modified the decoder so it can recognize the new encoding. QEMU describes RISC-V instructions in `target/riscv/insn32.decode`, and adding `MYMUL` is one line that mirrors the bit pattern from the previous step:

```text
mymul  0000000 ..... ..... 000 ..... 0001011 @r
```

The dots are the don't-care bits (the register numbers), and `@r` tells the decoder to use the R-Type field layout. From now on, whenever QEMU fetches a word matching this pattern, it knows it's looking at a `mymul` instruction and extracts `rd`, `rs1` and `rs2` for us.

**The translator.** Next, the translator specifies what happens once the instruction has been recognized. QEMU doesn't interpret instructions one by one; it translates them into its own intermediate operations. For `MYMUL`, the translator does very little: it reads the two source registers, calls a *helper* function with them, and writes the returned value into the destination register. The heart of it is a single call:

```c
gen_helper_mymul(dest, src1, src2);
```

**The helper.** A helper in QEMU is a plain C function that carries the actual execution logic of an instruction. Before the translator can call it, it has to be declared in `target/riscv/helper.h`:

```c
DEF_HELPER_2(mymul, i64, i64, i64)
```

This says the helper is called `mymul`, takes two 64-bit inputs and returns a 64-bit output, exactly the shape of a multiplication. The body of the function lives in `target/riscv/tcg/op_helper.c`, and that's where the interesting design decision comes in.

## Step 3: Inside the Helper, a Microprogrammed Approach

The obvious way to write the helper would be a single line: `return a * b;`. That would work, but it wouldn't teach me anything about how a control unit executes an instruction. So instead, I took the **microprogrammed** approach.

In a microprogrammed architecture, the execution of every machine instruction is controlled by a set of lower-level instructions called **micro-instructions**. Each micro-instruction specifies what control operation happens in one step, and which step the execution should continue with next. The collection of micro-instructions that controls the execution of one machine instruction is called a **microprogram**.

To follow this model, I wrote a small **microcode execution engine** inside the helper. It doesn't contain the multiplication algorithm. It only knows how to read micro-instructions from an external file with a `.mem` extension and execute them. The helper keeps a micro-program counter, fetches the micro-instruction it points to, performs its operation, and moves on to the next address, much like a real control unit would.

### The micro-instruction format

Each line of the `.mem` file is a hexadecimal 32-bit control word:

```text
31          28 27          20 19          12 11           0
+-------------+--------------+--------------+--------------+
|   OPCODE    |     NEXT     |    BRANCH    |   RESERVED   |
+-------------+--------------+--------------+--------------+
```

The opcode selects the micro-operation, `NEXT` is the address where the microprogram continues, and `BRANCH` is the alternative address used by the two conditional operations. The available micro-operations are: initialize the working registers, branch on the loop counter, branch on the lowest bit of the multiplier, add, shift left, shift right, decrement the counter, unconditional jump, and end. While loading the file, the helper slices each word into these fields:

```c
rom[count].op     = (word >> 28) & 0xF;
rom[count].next   = (word >> 20) & 0xFF;
rom[count].branch = (word >> 12) & 0xFF;
```

### The execution loop

Once the microcode is in a small ROM array, executing `MYMUL` is a loop around a `switch` on the opcode. The working registers are `M` (the multiplicand), `Q` (the multiplier), `RESULT` and a `COUNT`. Two cases are enough to show the idea:

```c
case UOP_BRANCH_Q0:
    micro_pc = (Q & 1) ? u->branch : u->next;
    break;
case UOP_ADD:
    RESULT += M;
    micro_pc = u->next;
    break;
```

Every case performs one small control step and then chooses the next address. The loop itself knows nothing about multiplication; the algorithm only emerges from how the micro-instructions in the file are chained together. (The real code also bounds the number of steps and validates every address in the file, so a broken microprogram can't hang QEMU.)

### The microprogram: shift-and-add

The algorithm I encoded is the classic **shift-and-add** multiplication. For each of the 64 bits of the multiplier: if the lowest bit is 1, add the current multiplicand to the result; then shift the multiplicand left, shift the multiplier right, decrement the counter and repeat until the counter reaches zero. As a microprogram, it takes nine words:

| Address | Word | Operation | Continues at |
|---|---|---|---|
| 0 | `00101000` | INIT | 1 |
| 1 | `10208000` | BRANCH_COUNT | 8 if `COUNT == 0`, otherwise 2 |
| 2 | `20403000` | BRANCH_Q0 | 3 if lowest bit of `Q` is 1, otherwise 4 |
| 3 | `30404000` | ADD | 4 |
| 4 | `40505000` | SHIFT_LEFT | 5 |
| 5 | `50606000` | SHIFT_RIGHT | 6 |
| 6 | `60707000` | DEC | 7 |
| 7 | `70101000` | JUMP | 1 |
| 8 | `80808000` | END | returns `RESULT` |

Addresses 1 through 7 form the loop body, and address 8 is the exit. That's the entire multiplier, and it's exactly what goes into the `.mem` file, one word per line.

### Why this is useful

Because the helper reads the microcode file every time `MYMUL` executes, and not when QEMU is built, **changing the logic of the instruction doesn't require rebuilding QEMU**. I only have to edit the microcode file and run the same binary again. The file path is passed through an environment variable:

```bash
QEMU_MYMUL_MICROCODE=./microcode/mymul.mem ./build/qemu-riscv64 ./mul
```

## Result

After finishing the changes, I wrote an assembly program that loads the values 6 and 7 into two registers and passes them to `MYMUL` through the `.insn` line from Step 1. Running it produced the expected result, 42 (the program returns it as its exit code).

To make sure the behavior really comes from the external file, I pointed the same binary at a different microprogram containing just two words: an INIT followed immediately by an END, so no multiplication ever happens. The result became 0, without recompiling QEMU. Switching back to the original file brought back 42. Also, if the microcode file isn't available, execution of the instruction stops with an *Illegal Instruction* error.

## Additional Notes: Control Unit Architecture

It's worth placing this experiment in the context of how real processors are built.

In a **hardwired** architecture, the control logic is designed with logic circuits and state machines. To add an instruction like `MYMUL` to such a processor, the decoder and the control logic have to be modified so they can manage the sequence of operations the new instruction needs. The behavior is frozen into the circuitry.

In a **microprogrammed** architecture, the execution of each instruction is managed through a set of micro-instructions, which is what the helper in this post emulates. Supporting new or different behavior becomes closer to writing a new microprogram than redesigning logic.

In both approaches, however, the **datapath** must provide the resources the operation needs, for example an ALU, registers, and the paths to move data between them. Control logic can only orchestrate hardware that exists: a microprogram can't multiply numbers if the datapath underneath can't add and shift.

One limitation of my implementation is worth mentioning: the decoder entry for `MYMUL` still lives in the QEMU source. The `.mem` file can change *how* the instruction behaves, but it can't introduce a brand new opcode without touching the decoder.

![custom-instruction-riscv](/assets/img/custom-instruction-riscv.png)
