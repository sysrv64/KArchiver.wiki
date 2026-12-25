# Building & Testing from Source

## Prerequisites
- **JDK 21** (required by Nightzuku SDK `13.2.5`, compiled with Java 21 / class major version `65`)
- Android SDK (`compileSdk 37.2`, `build-tools 37.0.0`, NDK `28.2+`)
- Rust toolchain matching `rust/rust-toolchain.toml` (`1.100.1`) with targets `aarch64-linux-android` and `x86_64-linux-android`
- `cargo-ndk` (`cargo install cargo-ndk --locked`)
- `cargo-deny` (optional locally, enforced in CI)
- `7z` (`7zip`, optional locally to run the `7z l -slt` `7zAES:19` verification test)
- Python 3 (standard library only)
- Sibling repository [sysrv64/karchiver-tools](https://github.com/sysrv64/karchiver-tools) checked out at `../karchiver-tools` (or `karchiver-tools/` inside the repo root) for the `:karchiver-text` module

## Build Native Rust Libraries
```bash
cd rust
cargo ndk -t arm64-v8a -t x86_64 --platform 26 -o ../app/src/main/jniLibs build --release --lib
```

## Build APKs & Lint
```bash
./gradlew :app:assembleDebug -x cargoBuild
./gradlew :app:assembleDebugAndroidTest -x cargoBuild
./gradlew :app:lintDebug -x cargoBuild
```

## Run Local Test Suites
```bash
# 1. Python CI checks (icon fonts, EN/RU/ZH localization parity, manifest, hygiene, DevOps configs)
python3 tests/test_icons.py
python3 -m unittest discover -s tests -p "test_*.py" -v

# 2. Rust lint, security audit, and unit/integration tests
cd rust
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked -- --skip benchmark_all_core_formats

# 3. Android JVM unit tests (app + karchiver-text)
./gradlew :app:testDebugUnitTest :karchiver-text:testDebugUnitTest -x cargoBuild
```

Run the optional Rust throughput benchmark in release mode:
```bash
cd rust && cargo test --release --test perf_bench -- --nocapture
```

## Android Instrumented Tests & Emulator Workflow
- Every push to `main` and `dev` compiles `:app:assembleDebugAndroidTest` and runs the functional `AndroidTest` suite on an API 34 `aosp_atd` emulator in `.github/workflows/build.yml`.
- `.github/workflows/emulator.yml` supports manual runs in two modes:
  - `static` — lightweight cached `aosp_atd` snapshot for fast full-suite verification.
  - `real` — full `google_apis` Pixel 6 emulator for end-to-end verification and UI screenshot capture (**8 distinct lossless WebP screens**: `01_browser`, `02_settings`, `03_drawer`, `04_compress_dialog`, `05_browser_grid`, `06_extract_dialog`, `07_home`, `08_recents`; brand blue `#147EF9`, System UI Demo Mode). All 8 are uploaded in the `karchiver-screenshots-*` artifact zip; the 4 primary screens (`01`–`04`) are embedded in `README.md`.
