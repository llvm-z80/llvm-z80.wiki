# FAQ
## Q. Wait, is this project vibe-coded?
Yes, in the sense of how "vibe-coding" is defined. (though not entirely written that way)

Developing a new LLVM backend typically requires a senior compiler engineer well-versed in LLVM to work full-time for at least six months. LLVM-Z80 does not have the luxury of such corporate sponsorship or large-scale community backing. Over the past 15 years, there have been numerous attempts to write an LLVM-Z80 backend, yet none have reached a production-ready state.

In this context, AI is "immensely" helpful. LLMs can navigate the grueling debugging loops of Assembly and MIR (Machine Intermediate Representation) far faster than a human—at least in my experience. Without LLMs, this project would neither have started nor reached its current level of maturity.

To ensure reliability, I leverage the fact that the Z80 is easily emulated on modern systems; the project is reinforced by extensive dynamic testing, a vast suite of test cases, and rigorous manual code reviews. Using AI is not a violation of [LLVM AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html) as long as the author fully understands and takes responsibility for the code.

If you are strictly looking for a "human-exclusive, handcrafted" compiler, you may find [SDCC](https://sdcc.sourceforge.net/), [Z88dk](https://z88dk.org/site/), or [Dynamic C](https://hub.digi.com/support/products/dynamic-c/) more to your liking.

## Q. Are there any plans to upstream this?
As of this writing, LLVM-Z80 consists of approximately +35,000 lines of diff in the Z80 backend itself, +600 lines in the Clang frontend, +800 lines in the LLVM Core, and about +15,000 lines of test code.

The modifications to the Clang frontend are essential for supporting the Z80 backend, including the definition of the ABI, targets, and calling conventions. Most of the LLVM Core patches are derived from the LLVM-MOS project. These include optimizations for architectures with extreme register pressure (while AVR has 32 general-purpose registers, MOS has only 3, and the Z80 has 8, excluding shadow registers) and various bug fixes exposed by operating LLVM in such constrained environments. Our long-term goal is to contribute the more generalized patches back to LLVM and reduce the diff with the upstream.

While the ultimate goal is integration with the LLVM upstream, I am uncertain if this is currently feasible. The Z80 is not a commercially critical target, and it remains to be seen whether the LLVM maintainers will be willing to accept this fork.

## Q. How 'Complete' is LLVM-Z80?
Currently, the backend handles most Generic Opcodes generated from C code without major issues. More importantly, we have successfully compiled the entire Rust Core library.

However, it is not yet "flawless." There are still technical hurdles, such as certain data types (f64) that are not yet supported, and there are likely latent bugs or edge cases we have yet to uncover. That said, even in its current state, LLVM-Z80 demonstrates superior code generation compared to most other "experimental" LLVM backends.

## Q. How 'Stable' is LLVM-Z80?
To be honest, the project is still in an unstable state, and we cannot guarantee flawless operation across all scenarios. At this stage, the only thing we can guarantee is that the C code included in our test suite compiles perfectly and functions as intended.

As the saying goes, "Program testing can be used to show the presence of bugs, but never to show their absence." LLVM-Z80 is still in its early stages, and because we are continuously introducing aggressive optimizations, it should not be expected to work perfectly in every situation.

## Q. How 'Efficient' is LLVM-Z80?
As of this writing, the benchmark comparison with SDCC is as follows:
```
Z80 Compiler Benchmark: Clang vs SDCC
======================================
Target:   z80
Build:    /home/zlfn/Main/llvm-z80/build
SDCC:     mcs51/z80/z180/r2k/r2ka/r3ka/sm83/tlcs90/ez80_z80/z80n/r800/ds390/pic16/pic14/TININative/ds400/hc08/s08/stm8/pdk13/pdk14/pdk15/mos6502/mos65c02/f8 4.5.0 #15242 (Linux)
Opt:      O2

  Benchmark               Opt     Clang    SDCC      Clang     SDCC  Winner
                                (bytes) (bytes)    (T-cyc)  (T-cyc)
  ---------------------------   ------- -------   -------- --------  ----------
  bench_hash_crc          O2    2657 B   996 B    23908 T   37054 T  Size:SDCC Spd:Clang
  bench_i16_arith         O2    1199 B   807 B    12631 T   10595 T  SDCC
  bench_i32_arith         O2    2543 B  1944 B    51851 T   82139 T  Size:SDCC Spd:Clang
  bench_i64_arith         O2    5209 B  4528 B   311788 T 7694897 T  Size:SDCC Spd:Clang
  bench_i8_arith          O2     686 B   598 B     5793 T    8714 T  Size:SDCC Spd:Clang
  bench_large_func        O2    2084 B  1996 B    17311 T   18658 T  Size:SDCC Spd:Clang
  bench_regpressure       O2     684 B   613 B     3642 T    3357 T  SDCC
  bench_rotate            O2     384 B   363 B     2391 T    3247 T  Size:SDCC Spd:Clang
  bench_sort              O2    3148 B  1851 B    16390 T   39662 T  Size:SDCC Spd:Clang
  bench_string            O2    1724 B   992 B    26314 T   24017 T  SDCC

======================================
Total: 10 comparisons (0 errors)

Code size wins:  Clang=0  SDCC=10  Tie=0
Speed wins:      Clang=7  SDCC=3  Tie=0
```

In general, LLVM-Z80 tends to generate faster execution speeds at the cost of a larger binary size compared to SDCC. This is primarily because LLVM's optimization passes are fundamentally tuned for performance (execution speed) rather than code density (binary size)—[a characteristic also observed in the LLVM-MOS project.](https://thred.github.io/c-bench-64/)

However, we are fully aware that binary size is a critical factor in embedded projects. We are committed to continuously refining our optimization strategies to improve code density without sacrificing performance.

## Q. Why this project using SDCC ecosystem?
Currently, this project is designed to utilize ASxxxx's rel/ihx formats instead of ELF, sdasz80 instead of llvm-mc, and sdldz80 instead of lld, ensuring maximum compatibility with SDCC.

The first reason is that SDCC is one of the most mature compilers in the current Z80 ecosystem. Maintaining compatibility with SDCC allows for the seamless leverage of a vast amount of existing Z80 C code. For instance, [GBDK-2020](https://github.com/gbdk-2020), a popular development kit for the Game Boy, is built specifically for SDCC. Since LLVM-Z80 is "mostly" compatible with SDCC's calling conventions (excluding specialized conventions like `_z88dk_callee`), these libraries can be linked and used with binaries built by LLVM-Z80 without significant effort.

The second reason is to avoid reinventing the wheel. SDCC holds a de facto standard status within the Z80 ecosystem. If LLVM-Z80 were to enforce the ELF format and its own custom linker, it would only lead to further fragmentation of the ecosystem. Many next-generation linkers and assemblers targeting the Z80 that I am aware of are already based on SDCC's formats.
