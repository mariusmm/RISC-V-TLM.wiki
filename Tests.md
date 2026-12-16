# Tests

The current results, per profile and architecture, and the commands to run every suite are in
[doc/passed_tests.md](https://github.com/mariusmm/RISC-V-TLM/blob/master/doc/passed_tests.md). The known deviations
from the specifications, and the tests that show them, are in
[doc/SPEC_COMPLIANCE.md](https://github.com/mariusmm/RISC-V-TLM/blob/master/doc/SPEC_COMPLIANCE.md).

## Test suites

* [riscv-tests](https://github.com/riscv-software-src/riscv-tests): RV32 and RV64 `ui`, `um`, `ua`, `uc`, `mi`, `uf`,
  `ud`, with both profiles; with the `linux` profile also `si` and the user tests with virtual memory on (`v`
  environment). The FP suites run with `-F fd`, and `uf` also with `-F f`.
* ACT4, the RISC-V architectural certification tests (riscv-arch-test, branch `act4`), with the results checked
  against the Sail reference model, for both profiles, RV32 and RV64, with F and D (`-F fd`). All pass except two
  per configuration.
* The example programs in `tests/`: C, C++ and FreeRTOS.
* Loader and device tree tests, UART tests, GDB server tests.
* Linux: OpenSBI and Linux boot to `/init`, with and without the FPU, and a Buildroot `rv64gc` user space boots to
  `login:` (see [Booting Linux](Booting-Linux)).

## Continuous integration

Every pull request runs `.github/workflows/ci.yml`:

| Job | What it checks |
| --- | --- |
| Build | GCC and Clang, warnings are errors |
| riscv-tests | `ci/run-riscv-tests.sh` |
| ACT4 | `ci/run-act4.sh`, configurations in `ci/act4` |
| Example programs | `ci/run-smoke-tests.sh`, and the GDB server (`ci/run-gdb-tests.sh`) |
| Sanitizers | the tests above on an ASan + UBSan build |
| Linux boot | OpenSBI and Linux boot, and commands typed at the shell (`ci/linux/`) |
| Docker image | the image builds |

Every night, `.github/workflows/nightly.yml` measures the performance (Dhrystone, FreeRTOS and the Linux boot time,
with a warning on a drop of more than 10 %) and runs cppcheck and clang-tidy. `.github/workflows/linux-userspace.yml`
boots the Buildroot user space and logs in.

Tests that fail today are listed in `ci/riscv-tests/xfail-*.txt` and `ci/act4/*/xfail.txt`. A job fails on a new
failure, and also when a listed test starts to pass: remove it from the list in the same pull request.

## Running the tests locally

The scripts use the `riscv-none-elf-` toolchain by default; set `RISCV_PREFIX` for another one, and `PROFILE=linux`
for the `linux` profile. For example:

```sh
git clone https://github.com/riscv-software-src/riscv-tests.git && git -C riscv-tests submodule update --init env
ci/run-riscv-tests.sh build/RISCV_TLM riscv-tests 64              # ui um ua uc mi uf ud
FP=f ci/run-riscv-tests.sh build/RISCV_TLM riscv-tests 64 uf      # the F suite without D
ci/run-smoke-tests.sh build/RISCV_TLM
ci/run-gdb-tests.sh build/RISCV_TLM
```

The pinned commits of riscv-tests and ACT4, and the Sail release, are in the workflow file.
