# LLVM-Z80 Backend
Welcome to the LLVM-Z80 Wiki!

## Project Goals
The primary goal of this project is to provide a production-grade LLVM backend for the Z80 family, capable of generating commercially viable binaries that excel in both execution speed and code size.

## What is LLVM?
LLVM is collection of modular and reusable compiler and toolchain technologies. Unlike traditional compilers that are often tied to a specific language or architecture, LLVM provides a **universal intermediate representation (IR)**. This allows a single compiler frontend (like Clang for C/C++ or Rust) to support many different hardware backends by translating code into this common format first.

For developers coming from the Z80 world, think of LLVM as a powerful, modern bridge, While other Z80 compilers often struggled with advanced optimizations, LLVM brings industrial-grade code transformation and optimization passes to 8-bit targets, By building an LLVM-Z80 backend, we enable modern languages, including Rust, Zig, and Swift, to generate efficient machine code for the Z80-related CPUs, leveraging decades of progress in compiler theory.

## What is Z80?
The Zilog Z80 is an iconic 8-bit microprocessor introduced in 1976. It powered legendary systems like the ZX Spectrum, MSX, and the original Nintendo Game Boy (in its Sharp SM83 variant). Despite being nearly 50 years old, the Z80 architecture remains relevant in several key sectors. While Zilog officially moved the Z80 to End-of-Life (EOL) status in 2024, its legacy continues through compatible successors and a massive, active ecosystem.