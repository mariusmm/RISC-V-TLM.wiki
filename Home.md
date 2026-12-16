# RISC-V-TLM

RISC-V-TLM is a RISC-V instruction set simulator written in SystemC and TLM-2.

It simulates RV32IMAC and RV64IMAC (with Zicsr, Zifencei and Zicntr), and optionally the F and D floating-point
extensions (`-F f` or `-F fd`, that is RV32GC and RV64GC), in two profiles:

* `embedded` (default): M-mode only, RAM at 0x0. For bare-metal programs and RTOSes such as FreeRTOS.
* `linux`: M, S and U modes, Sv32/Sv39 virtual memory, CLINT, PLIC, an NS16550A UART and a power-off device, RAM at
  0x80000000. OpenSBI and Linux 6.12 boot on it, up to a Buildroot (busybox) login prompt.

It runs at about 35 to 40 million instructions per second on a laptop (AMD Ryzen 5 7530U).

[![CI](https://github.com/mariusmm/RISC-V-TLM/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/mariusmm/RISC-V-TLM/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-GNU--3.0-green.svg)](https://github.com/mariusmm/RISC-V-TLM/blob/master/LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.7181526.svg)](https://doi.org/10.5281/zenodo.7181526)

## Pages

* [Getting started](Getting-started): build the simulator and run a first program.
* [Compiling a program for RISC-V-TLM](Compiling-a-program-for-RISC-V-TLM): compiler options, printing, ending
  the simulation.
* [Booting Linux](Booting-Linux): OpenSBI, Linux and the Buildroot user space.
* [Debugging with GDB](Debugging-with-GDB): the GDB server.
* [Tests](Tests): the test suites and the continuous integration.

The [README](https://github.com/mariusmm/RISC-V-TLM/blob/master/README.md) is the full reference: every command-line
option, the memory map, the modules and the to-do list. It is kept up to date with the code. If this wiki and the
README disagree, trust the README.

Other documents in the repository:

* [doc/SPEC_COMPLIANCE.md](https://github.com/mariusmm/RISC-V-TLM/blob/master/doc/SPEC_COMPLIANCE.md): what is
  implemented, per profile, and the known deviations from the RISC-V specifications.
* [doc/passed_tests.md](https://github.com/mariusmm/RISC-V-TLM/blob/master/doc/passed_tests.md): current test
  results and how to run every suite.

## Structure

![Modules' hierarchy](https://github.com/mariusmm/RISC-V-TLM/blob/master/doc/Hierarchy.png)

## Contribute

Issues and pull requests are welcome. Every pull request runs the CI described in [Tests](Tests). The planned work is
on the [project board](https://github.com/users/mariusmm/projects/4) and in the
[issues](https://github.com/mariusmm/RISC-V-TLM/issues).

## Citing

The simulator is described in a paper at [CARRV 2020](https://carrv.github.io/2020/)
([pdf](http://mariusmonton.com/wp-uploads/2020/05/CARRV2020_paper_7_Monton.pdf)):

```
@inproceedings{montonriscvtlm2020,
        title = {A {RISC}-{V} {SystemC}-{TLM} simulator},
        booktitle = {Workshop on {Computer} {Architecture} {Research} with {RISC}-{V} ({CARRV 2020})},
        author = {Montón, Màrius},
        year = {2020}
}
```

## License

Copyright (C) Màrius Montón ([\@mariusmonton](https://twitter.com/mariusmonton/)).
GNU General Public License v3.0 or later: see
[LICENSE](https://github.com/mariusmm/RISC-V-TLM/blob/master/LICENSE).
