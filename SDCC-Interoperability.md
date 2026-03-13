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