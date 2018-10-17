# Tests performed

Here I summarize the test performed to the simulator.

## Toolchain
I'm using [riscv-gnu-toolchain](https://github.com/riscv/riscv-gnu-toolchain) compiled with the following config options:
```
./configure --prefix=/opt/riscv --with-arch=rv32i --with-abi=ilp32
```

## Basic ASM code test
Basic ASM code to test some of the basic instructions. Very basic code with few instructions.

To compile the code, the following instructions do the job:
```
$ riscv32-unknown-linux-gnu-as  EternalLoop.asm -o EternalLoop.o
$ riscv32-unknown-linux-gnu-ld -T ../my_linker_script.ld EternalLoop.o -o EternalLoop.elf
$ objcopy -O ihex EternalLoop.elf EternalLoop.hex
```

## Basic C code test
Few tiny projects to test more complex code running in the simulator.


Each project is compiled without std libraries and with some tricks:

```
CFLAGS = -Wall -I. -O0 -nostdlib -march=rv32i -mabi=ilp32 --entry main
```

## riscv-tests

[riscv-tests](https://github.com/riscv/riscv-tests) passed isa tests passed. 
Need to change linker script (riscv-tests/env/p/link.ld) to move the text address to 0x2000:

```OUTPUT_ARCH( "riscv" )
ENTRY(_start)

SECTIONS
{
  . = 0x00002000;
  .text.init : { *(.text.init) }
  . = ALIGN(0x1000);
  .tohost : { *(.tohost) }
  . = ALIGN(0x1000);
  .text : { *(.text) }
  . = ALIGN(0x1000);
  .data : { *(.data) }
  .bss : { *(.bss) }
  _end = .;
}
```

