# FAQ
## Q. Wait, is this project vibe-coded?
It's true that LLVM-Z80 has had a lot of help from AI. It's fair to say the early versions of LLVM-Z80 code were, to some degree, "vibe-coded".

However, we are gradually refactoring that early, unreviewed code, and recent changes are merged only after human review. "AI-assisted" is probably the best term for how this project is developed.

AI is *overwhelmingly* helpful for compiler backend development. LLMs can track down complex codegen bugs and inefficient code remarkably quickly, and they are quite good at writing test cases for bugs and features.

Of course, AI makes plenty of mistakes. But the Z80 code is very easy to test, and we take advantage of that to verify the code carefully and formally. For example, LLVM-Z80’s runtime functions and peephole optimizations are formally proven using [alive2](https://github.com/AliveToolkit/alive2) and a helper tool called [z80-lift](https://github.com/llvm-z80/z80-lift). Although much of the development relies on AI, we are confident that LLVM-Z80 is well verified and well tested (in some cases, even better than in-tree targets!).

This use of AI does not violate the [LLVM AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html), and nearly every actively developed Z80 compiler today (SDCC, 80cc, uc80, ...) takes a fairly permissive stance on AI.

## Q. Are there any plans to upstream this?
As of this writing, LLVM-Z80 differs from upstream LLVM as follows:
| Component | Path | Lines added |
|-----------|------|-------------|
| Z80 backend | `llvm/lib/Target/Z80` | ~29,800 |
| Runtime library | `compiler-rt/lib/builtins/{z80,sm83}` | ~16,500 |
| Clang frontend | `clang/` | ~1,300 |
| LLVM Core | `llvm/` (outside the backend) | ~570 |
| lld | `lld/ELF` | ~250 |
| Regression tests | `llvm/test`, `clang/test`, `lld/test` | ~12,600 |
| End-to-end tests | `z80-test/e2e`, `z80-test/torture` | ~15,000 |

We are very much in favor of upstreaming the Z80 backend in the long run. We are deliberately conservative about modifying upstream code, and whenever possible we keep sending target-independent changes, such as bug fixes, upstream to keep the gap with upstream LLVM as small as possible.

For now, however, we are not pursuing upstreaming, for two reasons. First, the Z80 backend changes very often, and it's hard to follow the upstream release cycle (twice a year). Second, there are not yet enough reviewers to review and maintain the Z80 backend.

Once the Z80 backend has stabilized and gained a large enough community, we may be able to submit an RFC to add Z80 to upstream LLVM... someday!

## Q. How 'Complete' is LLVM-Z80?
LLVM-Z80 reliably compiles almost any C code for the Z80, and it is stable enough to be used from other frontends such as Rust and Zig. It is not perfect yet, though. There may be bugs we have not found, and some features that Z80 development usually needs are not finished yet.

If you run into a bug or need a feature, feel free to ask in [Issues](https://github.com/llvm-z80/llvm-z80/issues) or [Discussions](https://github.com/llvm-z80/llvm-z80/discussions)!

## Q. How 'Stable' is LLVM-Z80?
To be honest, the project is still in an unstable state, and we cannot guarantee flawless operation across all scenarios. At this stage, the only thing we can guarantee is that the C code included in our test suite compiles perfectly and functions as intended.

As the saying goes, "Program testing can be used to show the presence of bugs, but never to show their absence." LLVM-Z80 is still in its early stages, and because we are continuously introducing aggressive optimizations, it should not be expected to work perfectly in every situation.

## Q. How 'Efficient' is LLVM-Z80?
As of this writing, (v24.0.0git) the [stdcbench](https://github.com/llvm-z80/stdcbench) comparison with SDCC is as follows:

| Target | Optimized for | Size: SDCC | Size: LLVM-Z80 | Δ | Cycles: SDCC | Cycles: LLVM-Z80 | Δ |
|--------|---------------|-----------:|---------------:|--:|-------------:|-----------------:|--:|
| Z80  | Size (`-Os`)  | 4,746 | 5,018 | +5.7%  | 87,727,448  | 69,007,826 | -21.3% |
|      | Speed (`-O2`) | 4,774 | 5,301 | +11.0% | 85,960,468  | 55,052,341 | -36.0% |
| SM83 | Size (`-Os`)  | 5,193 | 5,157 | -0.7%  | 104,307,816 | 85,178,716 | -18.3% |
|      | Speed (`-O2`) | 5,187 | 5,618 | +8.3%  | 101,055,368 | 65,243,172 | -35.4% |


According to the benchmark results, LLVM-Z80 generally produces code that is larger than SDCC's but considerably faster. Thanks to LLVM's optimizer, LLVM-Z80 does far better global optimization than other Z80 compilers. Local optimizations and size optimization, however, still have room for improvement.

We are working to fix these inefficiencies across a wide range of benchmarks. If there is code you would like to see optimized better, feel free to report it in [Issues](https://github.com/llvm-z80/llvm-z80/issues).