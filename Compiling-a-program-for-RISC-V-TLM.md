# Compiling a program for RISC-V-TLM

This page is about bare-metal programs for the `embedded` profile (the default). For Linux, see
[Booting Linux](Booting-Linux).

## Compiler options

With the xPack toolchain (`riscv-none-elf-`, see [Getting started](Getting-started)):

```sh
# RV32
riscv-none-elf-gcc -O2 -static -march=rv32imac -mabi=ilp32 --specs=nosys.specs main.c -o main.elf
build/RISCV_TLM -c -f main.elf
# RV64
riscv-none-elf-gcc -O2 -static -march=rv64imac -mabi=lp64 --specs=nosys.specs main.c -o main.elf
build/RISCV_TLM -c -R 64 -f main.elf
```

* `-static`: link all libraries into the binary.
* `-march=rv32imac` / `rv64imac`: the simulator implements I, M, A and C, with Zicsr and Zifencei. Floating point
  is done in software, so this runs without the FPU.
* `-mabi=ilp32` / `lp64`: soft-float ABIs for RV32 and RV64.
* `--specs=nosys.specs`: newlib with empty system calls. The linker warns that `_close`, `_read` and others "are not
  implemented"; that is expected.

You can add your usual flags (`-Wall`, `-O2`, `-Os`, ...).

## Floating point in hardware

The F (single precision) and D (double precision) extensions are optional: enable them with `-F f` or `-F fd`.
Build the program for them, with a hard-float ABI:

```sh
# RV32 with F and D
riscv-none-elf-gcc -O2 -static -march=rv32imafdc -mabi=ilp32d --specs=nosys.specs main.c -o main.elf -lm
build/RISCV_TLM -c -F fd -f main.elf
# RV64 with F only
riscv-none-elf-gcc -O2 -static -march=rv64imafc -mabi=lp64f --specs=nosys.specs main.c -o main.elf -lm
build/RISCV_TLM -c -R 64 -F f -f main.elf
```

In the `embedded` profile `mstatus.FS` starts as Initial, so the program can use the FPU at once, with no start-up
code. Without `-F`, the first FP instruction stops the simulation with the message "Floating-point instruction:
enable the FPU with -F f or -F fd" (or traps as an illegal instruction, once the program has a trap handler).

## Memory and linker scripts

The simulator loads each ELF segment at its physical address, and starts at the ELF entry point. With the
`embedded` profile the RAM starts at 0x0 and has 16 MiB (`-m` and `-b` change that). The default linker script of
the toolchain places the program at 0x10000, which fits, so no linker script is needed.

A program that needs another layout can use its own linker script; `tests/C/link.ld` is an example.

## Printing

The Trace peripheral at 0x40000000 prints every byte written to it. To make `printf` use it, define `_write`:

```c
#define TRACE (*(volatile unsigned char *)0x40000000)

int _write(int fd, const char *p, int n)
{
    (void)fd;
    for (int i = 0; i < n; i++) {
        TRACE = p[i];
    }
    return n;
}
```

`tests/C/long_test1/Helper_functions.c` has the same function and the other system calls.

## Ending the simulation

After `main` returns, newlib's `_exit` loops forever. To end the simulation, define your own `_exit`:

```c
void _exit(int code)
{
    (void)code;
    __asm__ volatile("ebreak");   /* ends the simulation while mtvec is 0 */
    for (;;) {
    }
}
```

In the `embedded` profile, while no trap handler is installed (`mtvec` = 0), an `EBREAK` stops the simulation. Other
ways:

* a write to `tohost` (riscv-tests convention): the value 1 means pass and gives exit code 0; any other value gives
  exit code 1. An ELF file with a `tohost` symbol needs no option; otherwise pass its address with `-H`;
* any access at 0x90000000 or above (legacy end of test);
* `-M ns`, a timeout (exit code 3).

## Interrupts

The `embedded` profile has a simple timer at 0x40004000 (a 64-bit counter in nanoseconds and a comparator) that
raises the machine timer interrupt. `tests/C/timer` and the FreeRTOS port in `tests/FreeRTOS` use it. The `linux`
profile has a standard CLINT and PLIC instead (see the
[memory map](https://github.com/mariusmm/RISC-V-TLM#memory-map)).
