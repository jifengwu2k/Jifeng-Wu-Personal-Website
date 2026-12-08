---
title: "Schedules in Machine Learning Computation: What They Are and Who Needs to Know About Them"
date: 2026-05-03
updated: 2026-12-07
categories:
  - "AI and Machine Learning"
tags:
  - "machine-learning"
  - "reference"
  - "systems"
  - "computer-architecture"
excerpt: "A schedule is the plan for how a computation is executed efficiently on hardware. This post maps out the schedule-specification spectrum across ML frameworks, explains who needs to care about scheduling, and why ML sometimes goes lower-level than mainstream software."
---

## What is a schedule

A **schedule** is the plan for **how** a computation is executed efficiently on hardware, as opposed to **what** it means mathematically: loop order, tiling, fusion, vectorization, parallelization, memory placement, and GPU thread/block mapping. The same mathematics can be implemented in many ways with very different performance, and the schedule picks which one runs.

## Who specifies the schedule

The answer varies across the ML stack. Below is a practical spectrum, from the least to the most schedule burden on the programmer.

### High-level tensor frameworks

The programmer writes tensor ops, module definitions, and training/inference logic, while scheduling is left to the framework, backend compilers, and optimized libraries like cuBLAS and cuDNN. **Burden: very low.**

### ML compilers (JAX+XLA, TensorFlow+XLA, PyTorch compile paths)

The programmer still does not write the schedule, but must write code that compiles well: fusion-friendly expressions, shapes and layouts that avoid recompilation, and no graph breaks. **Burden: low to moderate, mostly indirect.**

### Halide / TVM style systems

Scheduling becomes an explicit API: the programmer specifies or tunes tiling, loop order, placement of intermediates, vectorization, parallelization, and GPU mapping. **Burden: moderate to high, depending on use.**

### Triton

Triton does not use the word "schedule," but kernel authors make those decisions directly: tile and block sizes, memory access patterns, reduction structure, work mapping, and the autotuning search space. **Burden: high — but only for custom-kernel authors.**

### CUDA C++

CUDA gives the most explicit control: blocks and threads, shared memory, synchronization, access strategy, and occupancy/register-pressure tradeoffs. **Burden: very high.**

## How much schedule knowledge do you need

It depends on what kind of ML programmer you are.

- **Ordinary ML users and researchers: low.** Learn the framework, express computations in compiler-friendly ways, rely on optimized kernels, and profile bottlenecks. Like most CPU programmers, you care about compiler flags and style, not assembly.
- **Performance-conscious engineers: moderate, mainly conceptual.** Knowing that fusion reduces memory traffic, layouts affect performance, materializing intermediates is expensive, and memory bandwidth often dominates pays off even if you never write a schedule — the ML analog of cache locality and vectorization.
- **Compiler, kernel, and Triton authors: essential.** Loop transformations, tiling, the memory hierarchy, register pressure, occupancy, autotuning, and code generation tradeoffs are the working tools of the trade.

## Why ML sometimes goes lower-level than mainstream software

Most software developers never write assembly because workloads are relatively stable, compilers are mature, and bottlenecks spread across I/O, networking, databases, and application logic — with low-level optimization hidden inside mature libraries like BLAS, compression, crypto, codecs, and database engines. Portability and maintainability usually beat squeezing the last bit out of a single loop.

ML looks different. A small number of numeric kernels often dominate total runtime, while model architectures, hardware features, and compiler support are still evolving quickly, so optimized libraries do not yet cover every new model variant. That pushes developers off the standard-library happy path and toward custom kernels.

The important clarification: this does **not** mean most ML practitioners write Triton or CUDA — most do not. The usual analogy holds:

- ordinary software engineer ↔ ordinary ML practitioner
- compiler/runtime/library engineer ↔ ML compiler/kernel systems engineer

The ecosystems are not fundamentally different. The difference is that ML currently puts more visible pressure on its performance-critical substrate, because the hot loops are more dominant, the workloads are more algebraic and hardware-sensitive, and the abstractions are less settled.

The practical consequence: high-level use is the norm, but low-level optimization still delivers unusually large gains in important cases, so escape hatches like Triton matter more in ML than assembly does in ordinary software.