# Debugging with GDB

With `-D` the simulator starts a GDB server on TCP port 1234 (`-g <port>` for another port). It waits for GDB
before it runs the first instruction.

```sh
build/RISCV_TLM -D -f program.elf               # or: -g 3333
riscv-none-elf-gdb program.elf
(gdb) target remote :1234
(gdb) break main
(gdb) continue
```

Any RISC-V GDB works, for example the `riscv-none-elf-gdb` of the xPack toolchain. Build the program with `-g` to
debug at source level.

## What works

* Breakpoints, `continue` (Ctrl-C stops it), `step`, `stepi`, `next`.
* Watchpoints on loads and stores: `watch`, `rwatch`, `awatch`.
* Registers: x0-x31 and pc, and the CSRs by name (`info registers mstatus`, `p $satp`, `set $mscratch = 1`), read
  and write. The server sends GDB a target description with the CSRs of the configuration (`info all-registers`).
* With `-F f` or `-F fd`, the floating-point registers by their ABI names (`p $fa0`, `info registers ft0`,
  `set $ft1 = 2.5`) and `fflags`, `frm` and `fcsr`. With D, an f register shows both as `float` and as `double`.
* Memory, read and write (`x`, `print`, `set var`), at the addresses the program sees. With the `linux` profile and
  paging on, the MMU translates them in the current privilege mode, without the permission checks.
* Device registers (UART, CLINT, PLIC, legacy timer) can be read. Reading one has no side effects: the UART receive
  buffer and the PLIC claim are not consumed.
* RV32 and RV64, `embedded` and `linux` profiles. `ci/run-gdb-tests.sh` tests them in CI.

The simulation ends when GDB detaches (`detach`), kills the program (`kill`) or closes the connection.

## Known limits

These are tracked in [#98](https://github.com/mariusmm/RISC-V-TLM/issues/98):

* SystemC time does not advance while GDB controls the CPU, so timers and interrupts do not work in a debug session,
  and `WFI` does not wait.
* Device registers are read-only from GDB.
* With `-D` there is no temporal decoupling, so the simulation is slower.

## Eclipse

An Eclipse "C/C++ Remote Application" debug configuration (TCP, port 1234) should also work; it has not been checked
with the current server.

![Debug configuration](https://github.com/mariusmm/RISC-V-TLM/blob/master/doc/DebugConfiguration.png)
