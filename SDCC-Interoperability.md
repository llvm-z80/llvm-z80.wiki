## Calling Convention
LLVM-Z80 is designed to adhere to SDCC calling conventions as closely as possible. By default, Clang utilizes the `__sdcccall(1)` convention, with the legacy `__sdcccall(0)` available as an optional alternative. For detailed descriptions of each convention, please refer the [SDCC Compiler User Guide](https://sdcc.sourceforge.net/doc/sdccman.pdf).

z88dk/Dynamic C compatible conventions, such as `__z88dk_callee`, are not supported at this time.

### Usage
To ensure Clang functions are compatible with `__sdcccall(0)`, you can specify the attribute as shown below. Please note that **since this is a non-standard C syntax, the syntax differs from SDCC**. For `__sdcccall(1)`, no additional attributes are required.
```c
// Extern Function from SDCC
extern u8 sdcc_cc0_i8(u8 a) __attribute__((sdcccall(0)));
// Clang Function
__attribute__((sdcccall(0))) u8 clang_cc0_i8_i8(u8 a, u8 b) {
    return a + b;
}
```
A wider variety of examples can be found in the [sdcc interoperability test suite](https://github.com/zlfn/llvm-z80/tree/main/z80-utils/test-runner/testcases/sdcc)

### Technical Note
Calling conventions are enforced at the Language frontend level, not within the backend itself. For instance, the Rust frontend may utilize conventions that are incompatible with SDCC unless `extern "C"` is explicitly specified. When implementing a frontend for LLVM-Z80, significant care must be taken if interoperability with SDCC is required. A prime example is that SDCC always returns structs via `sret` (a hidden pointer), whereas the backend prefers folding structs of 32bits or smaller into registers whenever possible. These discrepancies imply that unless the frontend generates LLVM-IR with meticulous precision, the resulting conventions may not be compatible with SDCC.

## Cross Linking
SDCC utilizes `sdasz80` and `sdldz80` to build C code into the `.rel` format, whereas LLVM-Z80 typically uses `llvm-mc` and `lld` to produce ELF files. Since `lld` does not recognize the `.rel` format and `sdldz80` cannot parse ELF files, a specific procedure is required to link the output from these two compilers

### Method 1. Use Clang SDCC Pass
The Clang frontend driver features a built-in capability to utilize SDCC's infrastructure instead of LLVM integrated assembler and linker to generate `.rel` files. This is the most recommended and convenient method for SDCC interlinking, as the Clang driver automatically links all LLVM-Z80 runtimes while `sdldz80` handles the SDCC runtimes.

```
clang --target=z80-unknown-none-sdcc -c -O1 input.c -o output.rel
```

### Method 2. Use `elf2rel`
`elf2rel` converts Z80 ELF object files to the SDCC `.rel` (ASxxxx XL4)

This is useful when you want to use an SDCC ecosystem linker that supports certain functions, such as ROM banking, or when you want to link the result of frontend that only supports ELF output with SDCC.

```bash
# Single object conversion
elf2rel input.o output.rel

# Archive conversion
elf2rel input.a output.lib
```


### Method 3. Use `rel2elf`
`rel2elf` converts SDCC `.rel` to the ELF object

lld is a more modern linker than sdldz80, so this is useful when you want features like precise dead code elimination.

```bash
# Single object conversion
rel2elf input.rel output.o

# Archive conversion
rel2elf input.lib output.a
```

### Interrupts and Static Frames
LLVM-Z80 places the frames of provably non-reentrant functions at fixed addresses (see [Static Frame Allocation](Static-Frame-Allocation)). The analysis behind this can only see LLVM-compiled code, so an SDCC `__interrupt` routine or a hand-written assembly vector is invisible to it. If such a routine calls into an LLVM-compiled function, the entry point **must** be marked so that it and everything it calls keep ordinary stack frames:

```c
/* Called from an SDCC interrupt routine. */
__attribute__((target("no-static-frame")))
void on_timer(void) { ... }
```

Skipping this does not produce a link error. The program simply corrupts its own memory when the interrupt fires at the wrong moment, so treat the attribute as part of the linking contract whenever SDCC-side interrupt code calls LLVM-side functions. Calls in the other direction (LLVM code calling SDCC routines) need nothing.

### Technical Note
LLVM-Z80 and SDCC utilize different runtimes, primarily because LLVM-Z80 follows the GCC runtime naming conventions while SDCC uses its own proprietary system. Furthermore, LLVM-Z80 runtimes are built from the ground up using the `__sdcccall(1)` convention, whereas SDCC runtimes use `__sdcccall(0)` and exhibit various discrepancies, such as a lack of strict IEEE-754 compliance. Consequently, when cross-linking LLVM-Z80 and SDCC binaries, **both runtimes must be linked simultaneously.** Although we are considering adding SDCC runtime compatibility to LLVM-Z80 or implementing GCC-style runtime support in SDCC to mitigate the resulting increase in binary size, you must currently link both runtimes for now.