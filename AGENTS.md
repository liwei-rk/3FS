# 3FS (Fire-Flyer File System) — Agent Instructions

## Build Order (all steps required)

```
git submodule update --init --recursive
./patches/apply.sh                    # patches rocksdb + folly; idempotent but mandatory
cargo build --release                  # must run BEFORE cmake (add_crate macro needs cargo output)
cmake -S . -B build \
  -DCMAKE_CXX_COMPILER=clang++-14 \
  -DCMAKE_C_COMPILER=clang-14 \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
  -DSHUFFLE_METHOD=g++11              # REQUIRED — omitting causes FATAL_ERROR
cmake --build build -j$(nproc)
```

`SHUFFLE_METHOD` values: `g++10`, `g++11`, `stdshuffle`. New clusters pick any; existing clusters must match what was previously deployed (different methods produce different shuffle orderings).

## Tests

```bash
cd build && ctest                      # all C++ tests
cd build && ctest -R test_meta         # single C++ test by regex
./build/tests/test_common              # run test binary directly
cargo test                             # all Rust tests
cargo test -p chunk_engine             # single Rust crate
```

CI does **not** run tests — only verifies the build succeeds.

## Format & Lint

```bash
cmake --build build --target format        # clang-format-14 in-place (hardcoded path /usr/bin/clang-format-14)
cmake --build build --target check-format  # dry-run with --Werror
cmake --build build --target clang-tidy    # requires -DENABLE_CLANG_TIDY=ON in cmake configure
cmake --build build --target clang-tidy-fix
cargo fmt                                  # Rust formatting (no rustfmt.toml — defaults)
cargo clippy                               # Rust linting (no clippy.toml — defaults)
```

## Key Quirks

- **`-Werror` enforced globally** on project code; `store_compile_flags()/restore_compile_flags()` macro wraps each `add_subdirectory(third_party/...)` to exempt third_party code
- **FlatBuffers codegen** uses a custom `--hf3fs` flag on `flatc`; generated `_generated.h` files are excluded from clang-format and clang-tidy
- **Config TOML files** in `configs/` are generated from binaries via `--dump_default_cfg`, not hand-written; use `cmake --build build --target dump-config` to regenerate
- **FoundationDB**: CMake pins `FDB_VERSION 7.1.5-ibe` (custom build tag); CI installs client `7.1.61`
- **Rust MSRV**: 1.85.0 (set in Cargo.toml `workspace.package.rust-version`; README claims 1.75.0 minimum but Cargo.toml is authoritative)
- **C++ standard**: C++20 with `-fcoroutines-ts` (Clang) / `-fcoroutines` (GCC)
- **clang-tidy excludes** `*.actor.cpp` files
- **Sanitizer builds**: `-DSANITIZER=ASAN|MSAN|UBSAN|TSAN`; UBSAN has known incompatibility with coroutines on clang++ 14.0.6
- **USRBIO shared lib** symlinked into `src/lib/rs/hf3fs-usrbio-sys/lib/` during build so bindgen crate can find it

## Architecture

Four services: **mgmtd** (cluster manager), **meta** (metadata), **storage** (data), **client** (FUSE + USRBIO native API).
Binaries land in `build/bin/`: `mgmtd_main`, `meta_main`, `storage_main`, `hf3fs_fuse_main`, `admin_cli`.

Rust workspace crates: `chunk_engine` (storage, cxx bridge to C++), `trash_cleaner` (client cleanup CLI), `hf3fs-usrbio-sys` (FFI bindings via bindgen).

New service creation pattern: copy `src/simple_example/` and `src/fbs/simple_example/`, rename, add to CMakeLists.txt.

## No CI Enforcement

CI (`build.yml`) only checks build success. No format check, no lint check, no test run is enforced in CI.
