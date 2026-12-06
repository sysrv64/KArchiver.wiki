# Building & Testing from Source

## Prerequisites
- JDK 17
- Android SDK (`compileSdk 37.2`, `build-tools 37.0.0`, NDK `28.2+`)
- Rust toolchain matching `rust/rust-toolchain.toml` with targets `aarch64-linux-android` and `x86_64-linux-android`
- `cargo-ndk` (`cargo install cargo-ndk --locked`)
- Python 3 (standard library only)

## Build Native Rust Libraries
```bash
cd rust
cargo ndk -t arm64-v8a -t x86_64 --platform 26 -o ../app/src/main/jniLibs build --release --lib
```

## Build APK
```bash
./gradlew :app:assembleDebug -x cargoBuild
```

## Run All CI Test Suites
```bash
# 1. Python CI checks (icon fonts, EN/RU/ZH localization parity, manifest & hygiene)
python3 tests/test_icons.py
python3 -m unittest discover -s tests -p "test_*.py" -v

# 2. Rust unit & integration tests (roundtrip, security, passwords, RAR, edge cases)
cd rust && cargo test --locked -- --skip benchmark_all_core_formats

# 3. Android JVM unit tests
./gradlew :app:testDebugUnitTest -x cargoBuild
```

Run the optional Rust throughput benchmark in release mode:
```bash
cd rust && cargo test --release --test perf_bench -- --nocapture
```
