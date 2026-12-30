---
title: "Can NOP Instructions Keep a CPU Cooler?"
date: 2026-12-31 00:00:00 +0000
categories: [Hardware]
tags: [cooling system, cpu, cpu isolation]
description: Spreading NOPs between heavy instructions to see how much heat it saves, and what it costs.
---

## Introduction

A processor gets hot while it runs heavy computations. That raised a simple question: if I spread `NOP` instructions between those computations, will the CPU produce less heat? And if it does, what do I give up in return?

## The Usual Ways to Control Heat

Temperature is normally managed by the system, not by changing the program.

**DVFS** (Dynamic Voltage and Frequency Scaling) lowers the clock frequency and voltage. The processor works more slowly and draws less power.

**[Idle injection](https://kernel.org/doc/html/latest/driver-api/thermal/cpu-idle-cooling.html)** forces a core to go idle for short, regular periods so it can enter a C-state. No instructions run during that time. Deeper C-states save more power but take longer to wake up from.

## Where NOP Is Different

`NOP` (No Operation) performs no computation and changes no data. In x86, its one-byte form is encoded as `0x90`.

Running a `NOP` is not the same as sleeping, though. The core stays awake and still has to fetch and decode every one of them. The execution units have nothing to do for a `NOP`, but other parts of the core keep working and consuming energy.

So the idea is not to stop the core, but to lower the density of expensive instructions.

## The Experiment

I wrote a few small assembly loops, each with exactly 1000 instructions (plus the two that control the loop):

- one made only of `NOP`s,
- one made only of heavy instructions (AVX2 FMA, integer multiplication, loads and stores),
- three mixes with 50%, 75% and 90% `NOP`s.

The `NOP`s are spread evenly. This is how the 50% loop begins:

```nasm
nop
vfmadd231ps %ymm14, %ymm15, %ymm0
nop
vfmadd231ps %ymm14, %ymm15, %ymm1
nop
vmovaps     64(%rsi), %ymm12
nop
vfmadd231ps %ymm14, %ymm15, %ymm3
nop
imulq       %r9, %r8
```

In the 75% and 90% versions, each heavy instruction comes after three and nine `NOP`s respectively. An idle run serves as the baseline.

## Isolating the Core

Other processes on the same core would distort the result, so I [isolated](https://kernel.org/doc/html/latest/admin-guide/cpu-isolation.html) one core with the `isolcpus` and `nohz_full` kernel parameters, took its SMT sibling offline, and moved the movable interrupts to other cores. The temperature logger ran on a separate core.

Each workload ran five times for three minutes, in random order, so that leftover heat would not favor any one of them.

## Results

| Workload    | Core temperature | Heavy instruction throughput |
| ----------- | ---------------- | ---------------------------- |
| Heavy only  | 53.4 °C          | 100%                         |
| 50% `NOP`   | 51.9 °C          | 70%                          |
| 75% `NOP`   | 50.3 °C          | 33%                          |
| 90% `NOP`   | 48.3 °C          | 14%                          |
| `NOP` only  | 46.2 °C          | none                         |
| Idle        | 39.0 °C          | none                         |

More `NOP`s did mean a cooler core. But even the pure `NOP` loop stayed about 7 °C above idle, so a `NOP` is far from free.

The mixed workloads show the real cost. With 50% `NOP`s, the temperature dropped by only 1.5 °C, while 30% of the computing speed was lost. With 90%, the core was about 5 °C cooler, but only one seventh of the speed remained.

The reason is that `NOP`s take up room in the processor's front end, which can only handle a limited number of instructions per cycle. They take the place of useful work.

## Conclusion

Yes, `NOP`s can lower the temperature, but it is an expensive way to do it. The program gets slower, and each unit of work ends up costing more energy.

For thermal control, I expect DVFS or idle injection to be better choices. I did not measure either of them here, so a direct comparison would be the natural next step. Keep in mind that these numbers come from one machine and one instruction mix.

![Core temperature for each workload](/assets/img/temperature_nop.png)
