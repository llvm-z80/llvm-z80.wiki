# FAQ
## Q. Wait, is this project vibe-coded?
It's true that LLVM-Z80 has had a lot of help from AI. It's fair to say the early versions of LLVM-Z80 code were, to some degree, "vibe-coded".

However, we are gradually refactoring that early, unreviewed code, and recent changes are merged only after human review. "AI-assisted" is probably the best term for how this project is developed.

AI is *overwhelmingly* helpful for compiler backend development. LLMs can track down complex codegen bugs and inefficient code remarkably quickly, and they are quite good at writing test cases for bugs and features.

Of course, AI makes plenty of mistakes. But the Z80 code is very easy to test, and we take advantage of that to verify the code carefully and formally. For example, LLVM-Z80’s runtime functions and peephole optimizations are formally proven using [alive2](https://github.com/AliveToolkit/alive2) and a helper tool called [z80-lift](https://github.com/llvm-z80/z80-lift). Although much of the development relies on AI, we are confident that LLVM-Z80 is well verified and well tested (in some cases, even better than in-tree targets!).

This use of AI does not violate the [LLVM AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html), and nearly every actively developed Z80 compiler today (SDCC, 80cc, uc80, ...) takes a fairly permissive stance on AI.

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
As of this writing, (v24.0.0git) the [stdcbench](https://github.com/llvm-z80/stdcbench) comparison with SDCC is as follows:
```
Z80 stdcbench c90base  Os, 1 iteration
======================================
clang:  --target=z80 -Os -c -nostdlib -ffreestanding -std=c99 -DSTDCBENCH_ITERATIONS=1
sdcc:   -mz80 --std-c11 -S --opt-code-size -DSTDCBENCH_ITERATIONS=1
======================================
 Compiler  Size (B)      Cycles  Checks
 clang         5004  69,117,641  ok
 sdcc          5000  93,767,343  ok

  Size: sdcc by 0.1% over clang (smaller)
  Speed: clang by 26.3% over sdcc (faster)

stdcbench OK
```
```
Z80 stdcbench c90base  O2, 1 iteration
======================================
clang:  --target=z80 -O2 -c -nostdlib -ffreestanding -std=c99 -DSTDCBENCH_ITERATIONS=1
sdcc:   -mz80 --std-c11 -S --opt-code-speed -DSTDCBENCH_ITERATIONS=1
======================================
 Compiler  Size (B)       Cycles  Checks
 clang         5266   55,126,230  ok
 sdcc          5373  101,933,926  ok

  Size: clang by 2.0% over sdcc (smaller)
  Speed: clang by 45.9% over sdcc (faster)

stdcbench OK
```

According to current benchmark data, LLVM-Z80 generates code of similar size to SDCC, but performs significantly faster.

However, in use cases outside the benchmarks, it may sometimes compile inefficiently. The project is continuously identifying and fixing these cases.