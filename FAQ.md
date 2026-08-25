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
Build:    /home/zlfn/Main/llvm-z80-22/build
SDCC:     mcs51/z80/z180/r2k/r2ka/r3ka/r4k/r5k/r6k/sm83/tlcs90/ez80/z80n/r800/ds390/pic16/pic14/TININative/ds400/hc08/s08/stm8/pdk13/pdk14/pdk15/mos6502/mos65c02/f8/f8l 4.6.0 #16555 (Linux)
Opt:      Os

  Benchmark               Opt     Clang    SDCC      Clang     SDCC  Winner
                                (bytes) (bytes)    (T-cyc)  (T-cyc)
  ---------------------------   ------- -------   -------- --------  ----------
  bench_hash_crc          Os    1469 B  1018 B    32414 T   37813 T  Size:SDCC Spd:Clang
  bench_i16_arith         Os    1020 B   837 B    13454 T   10961 T  SDCC
  bench_i32_arith         Os    2586 B  1983 B    62974 T   87717 T  Size:SDCC Spd:Clang
  bench_i64_arith         Os    5259 B  5112 B   479857 T 5553953 T  Size:SDCC Spd:Clang
  bench_i8_arith          Os     680 B   613 B     6080 T    8731 T  Size:SDCC Spd:Clang
  bench_large_func        Os    1994 B  1802 B    16919 T   17781 T  Size:SDCC Spd:Clang
  bench_regpressure       Os     706 B   640 B     3682 T    3445 T  SDCC
  bench_rotate            Os     183 B   366 B      860 T    3214 T  Clang
  bench_sort              Os    1955 B  1760 B    36351 T   37870 T  Size:SDCC Spd:Clang
  bench_string            Os    1226 B  1002 B    17558 T   24276 T  Size:SDCC Spd:Clang

======================================
Total: 10 comparisons (0 errors)

Code size wins:  Clang=1  SDCC=9  Tie=0
Speed wins:      Clang=8  SDCC=2  Tie=0
```

In general, LLVM-Z80 tends to generate faster execution speeds at the cost of a larger binary size compared to SDCC. This is primarily because LLVM's optimization passes are fundamentally tuned for performance (execution speed) rather than code density (binary size)—[a characteristic also observed in the LLVM-MOS project.](https://thred.github.io/c-bench-64/)

However, we are fully aware that binary size is a critical factor in embedded projects. We are committed to continuously refining our optimization strategies to improve code density without sacrificing performance.