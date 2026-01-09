# Installation and Setup

## Prerequisites

- Ubuntu 24.04 (or compatible Linux distribution)
- Python 3.12+
- CMake 3.10+
- C++20 compatible compiler

## Automated Setup (Recommended)

The setup script installs all dependencies including Rust, LLVM, uv, and Python packages:

```bash
chmod +x scripts/setup/setup_deps.sh
./scripts/setup/setup_deps.sh
```

This script installs:
- System packages (clang, cmake, graphviz, llvm-14)
- Rust toolchain
- uv (Python package manager)
- Python quantum libraries (pytket, qiskit, guppy, cirq)
- QIR runner (built from source)

## Manual Setup

If you prefer manual installation:

### 1. System Dependencies

```bash
sudo apt-get update
sudo apt-get install -y \
    clang cmake graphviz git curl build-essential \
    python3 python3-venv gdb \
    llvm-14 llvm-14-dev libllvm14 libpolly-14-dev \
    zlib1g-dev libxml2-dev libncurses-dev libffi-dev
```

### 2. Rust Toolchain

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
```

### 3. Python Package Manager (uv)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 4. Python Dependencies

```bash
# Initialize uv project
uv init --no-workspace
uv venv

# Build qir-runner from source
git clone https://github.com/CQCL/qir-runner.git libs/qir-runner
cd libs/qir-runner
cargo build --release
cd pip
uv pip install -e .
cd ../..

# Install quantum libraries
uv pip install pytket qiskit pytket-qiskit matplotlib sympy z3-solver \
    cirq tket2 pytket-qir qnexus tket selene-sim guppylang

# Install Git dependencies
uv pip install git+https://github.com/CQCL/hugr-qir.git

# Install QuteFuzz
uv pip install -e .
```

## Building QuteFuzz

### Method 1: Using Setup Script

```bash
chmod +x scripts/setup/setup_build.sh
./scripts/setup/setup_build.sh
```

### Method 2: Manual Build

```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)
```

The executable will be at `build/fuzzer`.

## Verification

Test the installation:

```bash
# Run fuzzer
cd build
./fuzzer

# Should see grammar selection prompt
> pytket program
> 5
> quit
```

Check that 5 circuits were generated in `outputs/`.

## Running with Differential Testing

Use the CI pipeline script:

```bash
uv run scripts/ci_pipeline.py --num-tests 10
```

This generates programs and runs differential tests automatically.

## Troubleshooting

**LLVM linking errors**: Ensure `LLVM_SYS_140_PREFIX` is set:
```bash
export LLVM_SYS_140_PREFIX="/usr/lib/llvm-14"
```

**qir-runner build failures**: Verify Rust is installed and LLVM 14 is available:
```bash
cargo --version
llvm-config-14 --version
```

**Python import errors**: Activate the virtual environment:
```bash
source .venv/bin/activate
```