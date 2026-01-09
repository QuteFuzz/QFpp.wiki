# Quick Start Guide

## Running the Fuzzer

```bash
cd build
./fuzzer
```

Available commands:

```
> grammar_name entry_point     # Select grammar and entry point
> h                            # Show help
> print                        # Print grammar rules
> print_tokens                 # Print lexer tokens
> render_dags                  # Toggle DAG and AST rendering
> swarm_testing                # Toggle swarm testing mode
> <number>                     # Generate N programs
> quit                         # Exit
```

### Basic Usage

Generate 10 Pytket programs:

```bash
> pytket program
> 10
```

Programs appear in `outputs/circuit0/`, `outputs/circuit1/`, etc.

### Available Grammars

- `pytket` - Pytket quantum circuits
- `qiskit` - Qiskit quantum circuits  
- `guppy` - Guppy functional quantum programs
- `cirq` - Cirq quantum circuits

Entry point is typically `program` for all grammars.

## Using the CI Pipeline

The CI pipeline automates generation and testing:

```bash
# Generate 10 programs per grammar and run tests
uv run scripts/ci_pipeline.py --num-tests 10

# Test specific grammars
uv run scripts/ci_pipeline.py --grammars pytket qiskit

# Nightly mode (collects interesting circuits)
uv run scripts/ci_pipeline.py --nightly
```

### CI vs Nightly Mode

**CI Mode** (default):
- Fails fast on syntax errors
- Validates generated programs
- Used in continuous integration

**Nightly Mode** (`--nightly`):
- Collects all interesting circuits
- Continues on errors
- Generates detailed reports
- Saves results to `nightly_results/`

## Output Structure

Each generated circuit has:

```
outputs/circuit0/
├── circuit.py          # Generated program
├── dag.png            # DAG visualization (if enabled)
└── ast.png            # AST visualization (if enabled)
```

## Fuzzer Options

### Swarm Testing Mode

Randomly selects subset of gates for each circuit:

```bash
> swarm_testing    # Toggle on/off
> pytket program
> 10
```

Generates circuits such that each new circuit uses a subset of the gates in the entire supported gateset

### DAG and AST Rendering

Visualize circuit structure:

```bash
> render_dags      # Toggle on/off
> pytket program
> 1
```

Creates `dag.png` and `ast.png` in each circuit directory.

## Running Generated Circuits

Execute a generated circuit:

```bash
python outputs/circuit0/circuit.py
```

## Differential Testing

```bash
uv run scripts/ci_pipeline.py --num-tests 5
```

Outputs might look like:
```
Optimisation level 1 ks-test p-value: 0.234
Optimisation level 2 ks-test p-value: 0.456
Optimisation level 3 ks-test p-value: 0.789
```

## Common Workflows

### Bug Hunting

```bash
# Generate many diverse circuits
uv run scripts/ci_pipeline.py --nightly --num-tests 1000

# Check nightly_results/ for interesting circuits
ls nightly_results/*/pytket/
```

### Testing New Features

```bash
# Generate specific circuit types with swarm testing
./fuzzer
> swarm_testing
> pytket program
> 50
```

### Validating Changes

```bash
# Quick validation
uv run scripts/ci_pipeline.py --num-tests 5 --grammars pytket
```