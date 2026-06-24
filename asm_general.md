# x86 Assembly Style & General Guide

**NOTE**: *All code examples use NASM assembly syntax, 64-bit (Linux).*

Written by Braeden H. 2026 (For personal reference)

## Overview

This is a general reference guide for assembly basics. Sometimes I forget stupid shit, like calling convention or what is a free register, and I felt it was necissary to create a local, personal reference, as most x86 documentation is... Pretty indigestible.

## CPU Registers

1. **General Purpose:** `RAX`, `RBX`, `RCX`, `RDX`, `RSI`, `RDI`.

    These registers (if not reserved by a calling convention) are free, general-purpose registers with a maximum size of 64 bits. They can also be accessed through their smaller 32, 16, and 8 bit counterparts which write the low N bits of the full 64-bit register. 
    
    For example, the low 32-bits of `RAX` is `EAX`, the low 16-bits of `EAX` is `AX`, and the low and high 8-bits of `AX` are `AL` and `AH`, respectively. All of these registers follow the same naming convention. (Except `RSI` and `RDI`, which only have `SI` and `DI` as low registers).

2. **General Purpose Extended (x64)**: `R0` to `R15`

    These registers were added much later to 64-bit platforms as CPU extensions to give the developer and compiler more scratch registers. They are 64-bits with lower-size split registers like `RAX` to `RBX`, except they are *zero-extended*. This means when written to, these registers clear the full registers higher bits. For example: low 32-bits of `R0` is `R0d`, low 16-bits of `R0d` is `R0w`, low 8 bits of `R0b` (no high 8-bits). All of these registers follow the same naming convention.
    ```x86asm
    MOV R0b,0 ; this clears ALL 64-bits of R0
    ``` 

3. **Stack Registers**: `RSP`, `RBP`

    `RSP` points to the current position on the stack, called a 'stack pointer'. `RBP` holds the 'base' or end of the stack. A stack is initialized with `RSP` and `RBP` at the same address, and they diverge as you `push`. A `push` instruction just subtracts (stack grows down) 8 bytes from `RSP` and then writes whatever 64-bit value you `push`ed to the address pointed to by `RSP`. 

    These registers have low 32 bit equivelents, `ESP` and `EBP`, but since we're dealing with 64-bit addressing, there is no real need for these registers except that they are encoded in a smaller instruction size than their 64-bit equivelent (which can be slightly faster).

## Calling Conventions

Calling conventions are the standards used by compilers to pass arguments, and also define which registers are reserved and for what. I kept this section light intentionally, as most of the information about calling conventions is not relevant as an *Assembly Developer*, it is more relevant as a *Compiler Developer*.

**Note**: *Any registers that are not explicitly safe, you should save before using and restore before returning. They are reserved.*

### System V AMD64 ABI:

- **Platform**: Linux (x86_64)
- **Arguments**: `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`, then stack (reverse order).
- **Float Arguments**: `XMM0` to `XMM7`
- **Return**: value in `RAX`.
- **Safe Registers**: `RAX`, `RDX`, `RCX`, `RSI`, `RDI`, `R8`, `R9`, `R10`, `R11`, `XMM0` to `XMM15`, `YMM0` to `YMM15`, and `ZMM0` to `ZMM31`.

This is the default calling convention for Linux 64-bit platforms. It is fast, almost entirely uses registers for argument passing, and is light on the stack. This is my preferred calling convention. Arguments are passed exactly as written, with no funny business. 

`R10` and `R11` are 'technically safe', but only under certain circumstances. `R10` is reserved when using nested functions (Holds the... static chain pointer? Whatever that is) and `R11` is periodically destroyed by the dynamic linker, so use at your own risk.

### Linux x86_64 Syscall ABI 

- **Platform**: Linux (x86_64)
- **Arguments**: `RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9`. `RAX` holds `syscall` operationID.
- **Float Arguments**: Illegal.
- **Return**: value in `RAX` (negative on error).
- **Safe Registers**: All, except for `RCX` and `R11`.

This is the calling convention used to interface with the linux kernel through the `syscall` instruction. Very similar to Linux System V ABI, except saves more registers. 

### Microsoft x64 Calling Convention (fastcall):

- **Platform**: Windows (x86_64)
- **Arguments**: `RCX`, `RDX`, `R8`, `R9`, then stack (in order).
- **Float Arguments**: `XMM0` to `XMM3`
- **Return**: value in `RAX`.
- **Safe Registers**: `RBX`, `RBP`, `RDI`, `RSI`, `R12` to `R15`, and `XMM0` to `XMM5`.

This is the default calling convention for Windows 64-bit. The argument registers are a little strange. The registers are tied to their position in the list. Say for example we have:

```c
int func(int x, float y, int z)
```
`x` would end up in `RCX`, as expected, but then `y` ends up in `XMM1`, not `XMM0` because `XMM1` is "Arg 1 AS A float" as opposed to being the *second* float argument like in the System V x64 ABI. Then `z` ends up in `R8`, not `RDX`, because again, positionally tethered.