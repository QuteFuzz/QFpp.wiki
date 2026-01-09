# Differential Testing

## Overview

QuteFuzz differential testing compares quantum circuit execution across different implementations, optimization levels, and backends to detect compiler bugs.

## Test Types

### Optimization Level Testing

Compares unoptimized circuits against optimized versions:

```python
# Run circuit without optimization
uncompiled_circ = backend.get_compiled_circuit(circuit, optimisation_level=0)
result1 = backend.run(uncompiled_circ, shots=100000)

# Run circuit with optimization
for level in range(1, 4):
    compiled_circ = backend.get_compiled_circuit(circuit, optimisation_level=level)
    result2 = backend.run(compiled_circ, shots=100000)
    
    # Compare distributions
    ks_value = ks_test(result1.get_counts(), result2.get_counts())
```

Low KS test p-values (< 0.05) suggest the optimization changed circuit semantics.

### Cross-Implementation Testing

Compares different implementations of the same circuit:

**Pytket vs Guppy**:
```python
# Run circuit in Pytket
pytket_counts = run_pytket(circuit)

# Convert and run in Guppy
guppy_circuit = guppy.load_pytket("circuit", circuit)
guppy_counts = run_guppy(guppy_circuit)

ks_test(pytket_counts, guppy_counts)
```

**Pytket vs QIR**:
```python
# Run circuit in Pytket
pytket_counts = run_pytket(circuit)

# Convert to QIR and run on emulator
qir = pytket_to_qir(circuit)
qir_counts = run_quantinuum_emulator(qir)

ks_test(pytket_counts, qir_counts)
```

### Statevector Comparison

For small circuits without measurement:

```python
sv1 = backend.get_statevector(uncompiled_circuit)
sv2 = backend.get_statevector(compiled_circuit)

fidelity = abs(np.vdot(sv1, sv2))
# Should be 1.0 for equivalent circuits
```

## Test Framework

### Base Class

All testing inherits from `Base`:

```python
class Base:
    OUTPUT_DIR = Path("outputs")
    TIMEOUT_SECONDS = 30
    
    def __init__(self):
        self.parser = argparse.ArgumentParser()
        self.parser.add_argument('--plot', action='store_true')
        self.args = self.parser.parse_args()
```

### Language-Specific Classes

- `pytketTesting` - Pytket optimization and cross-implementation tests
- `qiskitTesting` - Qiskit optimization tests
- `guppyTesting` - Guppy compilation and QIR tests
- `cirqTesting` - Cirq tests (work in progress)

## KS Test

The Kolmogorov-Smirnov test compares probability distributions:

```python
def ks_test(counts1, counts2, total_shots):
    # Convert counts to samples
    sample1 = []
    for outcome, count in counts1.items():
        sample1 += [outcome] * count
    
    sample2 = []
    for outcome, count in counts2.items():
        sample2 += [outcome] * count
    
    # Run two-sample KS test
    ks_stat, p_value = ks_2samp(sample1, sample2, method='asymp')
    return p_value
```

**Interpretation**:
- p-value > 0.05: Distributions likely equivalent
- p-value < 0.05: Distributions differ significantly
- p-value < 0.02: Strong evidence of difference

## Interesting Circuit Detection

Circuits are saved if they exhibit:

1. **Syntax errors**: Fuzzer bugs
2. **Runtime errors**: Language implementation bugs
3. **Low KS values**: Compiler bugs
4. **Consistent low KS values**: Strong evidence (multiple levels < 0.02)

```python
def is_circuit_interesting(result):
    reasons = []
    
    if result.had_syntax_error:
        reasons.append("Syntax error (fuzzer bug)")
    
    if result.had_runtime_error:
        reasons.append("Runtime error")
    
    if result.ks_values:
        min_ks = min(result.ks_values)
        if min_ks < 0.05:
            reasons.append(f"Low KS: {min_ks:.4f}")
        
        low_count = sum(1 for ks in result.ks_values if ks < 0.02)
        if low_count >= 2:
            reasons.append(f"Consistent low KS: {low_count}")
    
    return len(reasons) > 0, "; ".join(reasons)
```

## Test Execution

### Embedded Tests

Generated circuits include test calls:

```python
# In pytket.qf grammar
compiler_call = "pt = pytketTesting()" NEWLINE testing_method;

testing_method = main_circuit_name ".measure_all()" NEWLINE 
                 "pt.ks_diff_test(" main_circuit_name "," circuit_id ")";
```

Produces:

```python
pt = pytketTesting()
main_circuit.measure_all()
pt.ks_diff_test(main_circuit, 0)
```

### CI Pipeline Tests

The `ci_pipeline.py` script orchestrates testing:

```python
def validate_generated_files_ci():
    for circuit_dir in output_dirs:
        script = circuit_dir / "circuit.py"
        try:
            run_command(f"python {script}")
        except CalledProcessError as e:
            if "SyntaxError" in e.stderr:
                log("MALFORMED CIRCUIT - CI FAILED")
                sys.exit(1)
    
    log("CI PASSED")
```

**CI mode**: Fails on first error
**Nightly mode**: Collects all interesting circuits

## Example Test Session

```python
# Generate test circuits
./fuzzer
> pytket program
> 10

# Run differential tests
for circuit in outputs/circuit*/circuit.py:
    python $circuit
```

Output:
```
Optimisation level 1 ks-test p-value: 0.823
Optimisation level 2 ks-test p-value: 0.654
Optimisation level 3 ks-test p-value: 0.012  # Low p-value!
```

The circuit is automatically saved to `outputs/interesting_circuits/`.

## Test Configuration

### Shot Counts

Higher shots improve statistical power:

```python
# Optimization testing: 100k shots
uncompiled_circ = backend.run(circuit, shots=100000)

# Cross-implementation: 10k shots (faster)
guppy_result = runner.run_shots(Quest(), n_shots=10000)

# QIR testing: 1k shots (slower backend)
qir_result = quantinuum.run(qir, n_shots=1000)
```

### Timeouts

Prevent hanging on malformed circuits:

```python
TIMEOUT_SECONDS = 30

with ThreadPoolExecutor(max_workers=1) as executor:
    future = executor.submit(compile_circuit)
    result = future.result(timeout=TIMEOUT_SECONDS)
```

### Plotting

Enable with `--plot` flag:

```python
if self.plot:
    plot_histogram(counts1, "Uncompiled", level=0)
    plot_histogram(counts2, "Compiled", level=i)
```

Generates PNG histograms in circuit directories.