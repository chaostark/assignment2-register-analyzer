# Assignment 2: Register and Memory Operations Analyzer

## A. Project Overview

This assignment shows how the processor stores data in registers, reads it from memory, reports the outcome of arithmetic with flags and changes bits.

The program:
- loads variables of different sizes;
- reads an array using register-indirect, indexed and displacement addressing;
- uses ZF, CF, SF and OF with three arithmetic operations;
- uses AND, OR, XOR and NOT.

## B. Register Organization

There is 16 general-purpose registers: RAX, RBX, RCX, RDX, RSI, RDI, RBP, RSP and R8–R15.


Register sizes:

| 64-bit | 32-bit | 16-bit | High byte (bits 8–15) | Low byte (bits 0–7) |
| --- | --- | --- | --- | --- |
| RAX | EAX | AX | AH | AL |
| RBX | EBX | BX | BH | BL |
| RCX | ECX | CX | CH | CL |
| RDX | EDX | DX | DH | DL |

Special-purpose registers

| Register | Purpose |
| --- | --- |
| RIP | Instruction Pointer |
| RFLAGS | Processor Flags |
| RSP | Stack Pointer |
| RBP | Base Pointer |
| CS | Code Segment |
| DS | Data segment |
| SS | Stack segment |
| ES | Extra segment |


### Screenshots

!(docs/screenshots/1-first.png)
!(docs/screenshots/2-al-dx.png)
!(docs/screenshots/3-rax-first.png)
!(docs/screenshots/4-after-al.png)
!(docs/screenshots/5-after-ax.png)
!(docs/screenshots/6-after-eax.png)

## C. Addressing Modes

Memory operands.

General formula: base + index * scale + displacement

- **Base**: a register holding the starting address (RBX here).
- **Index**: a register holding the element number (RCX here).
- **Scale**: 1, 2, 4 or 8. It is 8 here because each `dq` element takes 8 bytes.
- **Displacement**: a constant number of bytes added to the address.

| Mode | Operand | Value | Stored in |
|---|---|---|---|
| Direct | `[numbers]` | 10 | `direct` |
| Register indirect | `[rbx]` | 10 | `indirect` |
| Based-indexed | `[rbx + rcx*8]`, RCX = 3 | 40 | `forth_element` |
| Base + displacement | `[rbx + 8]` | 20 | `second_element` |
| Base + index + displacement | `[rbx + rcx*8 + 8]`, RCX = 1 | 30 | `third_element` |
| Base + index + displacement | `[rbx + rcx*8 + 16]`, RCX = 2 | 50 | `fifth_element` |

`lea rbx, [numbers]` puts the address of the array into RBX. `mov rax, [numbers]` reads the value stored there.

### Screenshots

![Register and immediate operands](docs/screenshots/7-register-immediate.png)
![Values read from the array, shown in memory](docs/screenshots/8-memory.png)

## D. Processor Flags

- **ZF** is 1 if result is zero.
- **CF** is 1 if the result doesn't fit in the register for unsigned numbers (too big on add, or too low on subtract).
- **SF** is 1 if the result is negative.
- **OF** is 1 if the result doesn't fit in the register for signed numbers.

| Operation | Result | ZF | CF | SF | OF |
|---|---|---|---|---|---|
| 25 − 25 (64-bit) | `0` | 1 | 0 | 0 | 0 |
| 3 − 5 (16-bit) | `0xFFFE` | 0 | 1 | 1 | 0 |
| 127 + 1 (8-bit) | `0x80` | 0 | 0 | 1 | 1 |


### Screenshots

!(docs/screenshots/9-zero-flag.png)
!(docs/screenshots/10-carry-flag.png)
!(docs/screenshots/11-overflow-flag.png)

## E. Bitwise Operations

- **AND**: result bit is 1 only if both bits are 1. Otherwise, 0.
- **OR**: result bit is 1 if either or both bits are 1. Only 0 | 0 gives 0.
- **XOR**: result bit is 1 only if the bits are different. If they match, it's 0.
- **NOT**: takes only one number and inverts every bit (1 becomes 0, 0 becomes 1).

**Flags.** AND, OR and XOR clear CF and OF and set ZF and SF according to the result. NOT changes no flags: the instruction set defines it as a plain inversion of bits, with no carry or overflow to report. In the debugger, the flags after `not al` are the same as those left by the earlier `xor`.

### Screenshots

!(docs/screenshots/12-and.png)
!(docs/screenshots/13-or.png)
!(docs/screenshots/14-xor.png)
!(docs/screenshots/15-not.png)

## F. Instructions to Compile and Run

**Environment:** SASM with NASM as the assembler.

1. In SASM in settings pick NASM x64.
2. Choose File → Open and select `src/register_analyzer.asm`.
3. Then press Build and Run.
4. To debug, click on the right side of code row number. Red circle will appera.
5. Press debug and turn on registers and memory.

**Source file:** `src/register_analyzer.asm`

## G. Reflection

In this assignment i learned about registers. Writing to AL or AX changes only low bit and does not change rest of RAX. Also i learned about special purposed registers and memory operands. Also, how to create array, access a certain element, and writing adress directly with lea. Also processor flags and bitwise operations and how they work.