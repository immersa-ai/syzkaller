# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a coverage-guided kernel fuzzer (see the project README for details). The codebase is primarily Go (manager, tools, dashboard) with a C++ executor. See `docs/contributing.md` for general contribution guidelines.

### Go version

The project requires Go 1.24.4 (see `go.mod`). The system Go at `/usr/local/go/bin/go` is 1.24.4. Ensure `/usr/local/go/bin` is on `PATH` before `/usr/bin` — this is set in `~/.bashrc`.

### Building

- `make host` — builds host binaries (syz-manager, syz-repro, syz-mutate, syz-prog2c, syz-db, syz-upgrade)
- `make target` — builds target binaries (syz-execprog, syz-executor)
- `make` or `make all` — builds both
- See `Makefile` for all targets.

### Testing

- `CGO_ENABLED=1 go test -short ./...` — runs all tests in short mode (the standard `make test` target).
- Some packages under `tools/clang/`, `pkg/codesearch`, and `tools/syz-aflow` require LLVM 19+ dev headers (`libclang-dev`) and will fail to build without them. These are optional clang-based tools and can be safely ignored for most development work.
- Dashboard tests that depend on `dev_appserver.py` (App Engine SDK) can be skipped with `SYZ_SKIP_DEV_APPSERVER_TESTS=1`.

### Linting

- `make lint` — runs `golangci-lint` with the project's custom `syz-linter` plugin.
- The custom linter plugin (`syz-linter.so`) must be built with the same Go version as `golangci-lint`. If you see a "plugin was built with a different version" error, ensure `GOTOOLCHAIN=local` or that the system Go matches `go.mod`.

### Formatting

- `make format` — formats Go, C++, and syscall description files.
- Requires `clang-format` for C++ formatting.

### Key gotchas

- The Makefile warns about using `tools/syz-env` for best compatibility. For CI-equivalent testing, use the syz-env Docker container. For everyday development, direct `make` invocations work fine with the installed system dependencies.
- `syz-manager` cannot be run standalone without a kernel VM configuration — it is a kernel fuzzer orchestrator. To verify the build, use `syz-prog2c`, `syz-db`, or run the test suite.
- Cross-compiler packages (gcc-aarch64-linux-gnu, etc.) are needed for `make target` with non-native architectures and for `make presubmit_arch_*` targets.
