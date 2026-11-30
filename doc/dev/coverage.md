# Code coverage

## Setup

Install the coverage tools:

```shell
rustup component add llvm-tools
cargo install grcov
```

From the [core workspace](../../rust/core), configure instrumentation using
your shell. All coverage output goes under `target/core/coverage`, where
`target` is a sibling of `rust` at the repository root. Use an absolute profile
path because Cargo runs tests from each package's directory:

```cmd
if not exist ..\..\target\core\coverage mkdir ..\..\target\core\coverage
set "RUSTFLAGS=-Cinstrument-coverage"
set "LLVM_PROFILE_FILE=%CD%\..\..\target\core\coverage\sbolt-%p-%m.profraw"
```

```powershell
New-Item -ItemType Directory -Force ..\..\target\core\coverage | Out-Null
$env:RUSTFLAGS = "-Cinstrument-coverage"
$env:LLVM_PROFILE_FILE = Join-Path (Resolve-Path ..\..) "target\core\coverage\sbolt-%p-%m.profraw"
```

```sh
mkdir -p ../../target/core/coverage
export RUSTFLAGS="-Cinstrument-coverage"
export LLVM_PROFILE_FILE="$(cd ../.. && pwd)/target/core/coverage/sbolt-%p-%m.profraw"
```

## Generate the report

Run the same commands in any shell:

```shell
cargo test --workspace
grcov ../../target/core/coverage -s . --binary-path ../../target/core/debug -t html --branch --ignore-not-existing -o ../../target/core/coverage/html --ignore "*tests*" --ignore "*test*.rs"
```

Open `target/core/coverage/html/index.html` relative to the repository root.
Remove old `.profraw` files from the coverage directory before a fresh run.
Unset `RUSTFLAGS` and `LLVM_PROFILE_FILE` afterward to restore normal builds.

![Example coverage report](./images/cc_report.png)

For toolchain requirements and function-coverage limitations, see
[grcov](https://github.com/mozilla/grcov).