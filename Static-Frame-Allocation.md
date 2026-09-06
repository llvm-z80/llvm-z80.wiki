Hand-written Z80 assembly rarely uses stack frames. Locals live at fixed addresses, and a routine reads them with a single absolute load. C compilers instead build a stack frame on every call, and on a CPU without proper SP-relative addressing this is expensive: every local access needs an address computation through HL or IX first.

Static frame allocation closes this gap. When the compiler can prove that a function will never have two activations alive at the same time, its entire frame (locals and register spill slots) is moved out of the stack and placed at a fixed address chosen at link time. The prologue and epilogue disappear, and every slot access becomes a direct absolute load or store, exactly like the hand-written code. The same technique is used by [llvm-mos](https://llvm-mos.org) for the 6502, where it is called the static stack.

This is enabled by default on both Z80 and SM83.

## Example

```c
int counter;
void tick(int delta) {
    volatile int local = delta * 2;
    counter += local;
}
```

With static frames (left) and with `-mllvm -z80-static-frames=false` (right), at `-Os` for z80:

```asm
_tick:                          _tick:
    add  hl, hl                     push ix
    ld   (L_tick.frame), hl         ld   ix, 0
    ld   bc, (L_tick.frame)         add  ix, sp
    ld   hl, _counter               push af
    ld   e, (hl)                    add  hl, hl
    inc  hl                         ld   (ix - 2), l
    ld   d, (hl)                    ld   (ix - 1), h
    ex   de, hl                     ld   c, (ix - 2)
    add  hl, bc                     ld   b, (ix - 1)
    ex   de, hl                     ld   hl, _counter
    ld   hl, _counter               ld   e, (hl)
    ld   (hl), e                    inc  hl
    inc  hl                         ld   d, (hl)
    ld   (hl), d                    ex   de, hl
    ret                             add  hl, bc
                                    ex   de, hl
                                    ld   hl, _counter
                                    ld   (hl), e
                                    inc  hl
                                    ld   (hl), d
                                    ld   sp, ix
                                    pop  ix
                                    ret
```

The frame of `tick` became a two-byte region named `L_tick.frame` inside a single module-wide block, and both the prologue and the IX indexing are gone.

## Which functions qualify

The backend runs a whole-module call graph analysis and marks a function as non-reentrant when both of the following hold:

1. **It never recurses.** No call cycle reaches it, including cycles that pass through external code or through a function pointer. Both are modeled conservatively: an indirect call may reach any address-taken function, and a call into external code may call back into any externally visible one.
2. **At most one execution context reaches it.** The main program is one context and every interrupt handler is another. A function reachable from two contexts can have two activations alive at once (the handler fires while the main program is inside it), so it keeps its stack frame.

Everything that fails the test simply keeps an ordinary stack frame. The analysis is conservative by construction, so recursion through a function pointer, a callback registered with external code, or a helper shared between `main` and an interrupt handler all fall back to the stack automatically.

Since the analysis only sees one module at a time, its reach grows with how much of the program it can see. Without LTO, only call chains that stay inside one translation unit qualify. With `-flto` the analysis runs over the whole program at link time, which is where this optimization does its best work.

## Frame layout

All static frames live in one private block, `__static_frames`, laid out by walking the call graph in topological order. A function's frame is placed after the frames of everything that can call it, so any chain of simultaneously active functions occupies disjoint memory, while functions that can never be active at the same time overlap:

```
        main                 offset       0       4           10  12
       /    \                             |       |           |   |
   update   draw             main   (4B)  [=======]
       \    /                update (6B)          [===========]
       shared                draw   (2B)          [===]
                             shared (2B)                      [===]
```

`update` and `draw` are both called only from `main`, so they are never active at the same time and their frames share the same offsets. `shared` can be reached through either one, so it must sit after the deeper of the two paths. The total is 12 bytes, the cost of the worst-case call chain (`main` > `update` > `shared`), which is exactly what a stack would have needed at its deepest point. Static frames trade no memory for their speed; they only fix the addresses.

Each function's region gets a symbol named after it (`_tick` owns `L_tick.frame`), so the map file shows where every frame landed. Frames of interrupt handlers and their exclusive callees are placed after this region, since a handler can interleave with any point of the layout above.

## Per-target behavior

On **Z80**, every register class has a direct absolute load and store (`ld a,(nn)`, `ld hl,(nn)`, and so on), so all slots go static and the result is smaller and faster across the board.

On **SM83**, only the accumulator has an absolute form. An 8-bit slot is therefore a clean win, but a 16-bit slot must materialize its address with `ld hl, nn` (3 bytes), one byte more per access than the stack's `ldhl sp, e`. The backend decides per slot:

* 8-bit slots always go static.
* 16-bit slots go static in a speed build (`-O1`/`-O2`), where the trade only ever costs bytes, never cycles.
* In a size build (`-Os`/`-Oz`), 16-bit slots stay on the stack once their extra address bytes would outweigh the removed stack pointer adjustment.

So an SM83 function compiled at `-Os` may end up with a mixed frame: its 8-bit slots at fixed addresses and its 16-bit slots still on the stack. This is intentional.

## Opting a function out

The analysis can only see the current module. A function that is entered from somewhere the compiler cannot see, most commonly an interrupt handler written in assembly or built by another toolchain, must be declared:

```c
/* Called from a hand-written assembly VBlank handler. */
__attribute__((target("no-static-frame")))
void vblank_callback(void) {
    ...
}
```

The attribute keeps the function itself and **everything reachable from it** on the stack, since any of that code may run concurrently with the rest of the program. There is no need to annotate the callees.

**This is a correctness contract, not a tuning knob.** If foreign code re-enters a function that received a static frame, the second activation silently overwrites the first one's locals. If any code outside the module (assembly vectors, an SDCC interrupt routine, an RTOS task switcher) can call into your LLVM-compiled functions, the entry points must carry this attribute.

Interrupt handlers compiled in the same module and carrying the `interrupt` attribute need nothing: the analysis models them as separate execution contexts on its own.

### Technical Note

Because the `interrupt` attribute only becomes visible to the analysis when the handler is in the same module, a project that keeps its handlers in a separate translation unit should build with `-flto`. Without it, a handler in `vblank.c` calling a helper in `game.c` is indistinguishable, from `game.c`'s point of view, from any other external caller, and the helper may receive a static frame it must not have. Building with LTO merges the modules before the analysis runs and the contexts are modeled correctly. If LTO is not an option, either keep a handler and its callees in one translation unit, or mark the cross-unit entry points with `no-static-frame`.

## Controls

| | |
|---|---|
| `-mllvm -z80-static-frames=false` | Disable the optimization globally. |
| `__attribute__((target("no-static-frame")))` | Keep one function and its whole call tree on the stack. |

The optimization is also inactive at `-O0`, and a function with a variable-length array, `alloca`, or a taken frame address keeps its stack frame regardless.
