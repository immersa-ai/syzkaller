# AGENTS.md

## Cursor Cloud specific instructions

This is an unsupervised coverage-guided kernel fuzzer. The codebase is primarily Go + C++ (executor).

### Build & Run

- **Prerequisite**: `make descriptions` must run before any builds or tests. It generates syscall description code (`sys/*/gen/*.go`, `executor/defs.h`, `executor/syscalls.h`).
- Full build: `make` (builds host tools + target executor/execprog for the native arch).
- Host-only: `make host` (builds `syz-manager`, `syz-prog2c`, `syz-mutate`, `syz-repro`, `syz-db`, `syz-upgrade`).
- Target-only: `make target` (builds `syz-executor` and `syz-execprog`).
- See `Makefile` for all build targets and cross-compilation options.

### Testing

- Core tests: `CGO_ENABLED=1 SYZ_SKIP_DEV_APPSERVER_TESTS=1 go test -short ./...`
- The `SYZ_SKIP_DEV_APPSERVER_TESTS=1` flag skips App Engine dashboard tests that require `dev_appserver.py`.
- Clang-related packages (`tools/clang/*`, `pkg/aflow/*`, `pkg/codesearch`, `syz-agent`) require LLVM 19 or 21 dev headers (hardcoded in `tools/clang/build.go`). LLVM 18 is insufficient. These are optional tools and their build failures do not affect core fuzzer functionality.

### Linting

- Run: `GOTOOLCHAIN=go1.24.4 make lint`
- **Important**: The lint target builds a Go plugin (`syz-linter.so`) that must be compiled with the exact same Go version as `golangci-lint`. If you see "plugin was built with a different version" errors, set `GOTOOLCHAIN=go1.24.4` to prevent Go auto-toolchain switching.

### Key tools for development validation

- `syz-prog2c`: Converts syscall programs to C source. Example: `./bin/syz-prog2c -prog prog.txt -enable=none`
- `syz-mutate`: Generates random/mutated syscall programs. Example: `./bin/syz-mutate -seed 42 -len 5`
- `syz-manager`: The main fuzzing orchestrator (requires a kernel VM to actually fuzz, not needed for development).

### System dependencies

- Go 1.24.4, gcc/g++, clang, `clang-format` (needed for `pkg/csource` tests).
- `clang-format` must be installed or `TestGenerateSyscalls` in `pkg/csource` will fail.
