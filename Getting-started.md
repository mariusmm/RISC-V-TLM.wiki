# Getting started

## Build

You need CMake, a C++17 compiler, the Boost headers, spdlog and SystemC (the CI uses SystemC 3.0.3). On Debian or
Ubuntu:

```sh
sudo apt install cmake ninja-build g++ libboost-dev libspdlog-dev
# SystemC, built with CMake and C++17
curl -sSL https://github.com/accellera-official/systemc/archive/refs/tags/3.0.3.tar.gz | tar xz
cmake -S systemc-3.0.3 -B systemc-3.0.3/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=17 \
      -DCMAKE_INSTALL_PREFIX=$HOME/systemc-3.0.3
cmake --build systemc-3.0.3/build && cmake --install systemc-3.0.3/build
export SYSTEMC_HOME=$HOME/systemc-3.0.3
# The simulator
git clone https://github.com/mariusmm/RISC-V-TLM.git && cd RISC-V-TLM
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The simulator is `build/RISCV_TLM`. If the SystemC library is not found at run time, add its `lib` directory to
`LD_LIBRARY_PATH`.

There is also a `Dockerfile` with SystemC, the simulator and a cross-compiler: see the
[README](https://github.com/mariusmm/RISC-V-TLM#docker-container).

## Cross-compiler

The examples and tests use the bare-metal [xPack RISC-V GCC](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases)
(`riscv-none-elf-`, with newlib, for RV32 and RV64). Extract it and add its `bin` directory to `PATH`. It also
contains `riscv-none-elf-gdb`.

## Run a program

```sh
build/RISCV_TLM -c -f program.elf          # RV32, embedded profile
build/RISCV_TLM -c -R 64 -f program.elf    # RV64
```

`-f` takes an ELF or Intel HEX file. `-c` prints the output of the Trace peripheral on the console; without it, the
simulator opens an xterm window when there is a display.

The options used most often:

| Option | Meaning |
| --- | --- |
| `-R 32` / `-R 64` | 32-bit or 64-bit architecture |
| `-P embedded` / `-P linux` | the platform (see [Home](Home)) |
| `-F none` / `-F f` / `-F fd` | floating point: none (default), F, or F and D (see [Compiling a program](Compiling-a-program-for-RISC-V-TLM#floating-point-in-hardware)) |
| `-M ns` | stop after this simulated time (exit code 3) |
| `-H address` | address of `tohost` (riscv-tests convention); not needed for an ELF file with a `tohost` symbol |
| `-D` / `-g port` | wait for GDB on port 1234, or on another port (see [Debugging with GDB](Debugging-with-GDB)) |
| `-L 3` | detailed log |

An unknown option (`build/RISCV_TLM -h`, for example) prints the list of all of them, and the [README](https://github.com/mariusmm/RISC-V-TLM#arguments) explains
each one.

The example programs in `tests/` (C, C++, FreeRTOS) build and run with:

```sh
ci/run-smoke-tests.sh build/RISCV_TLM
```
