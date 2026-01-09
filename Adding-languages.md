# Adding New Languages

## Overview

Adding support for a new quantum programming language involves creating a grammar file and potentially adding specialized nodes.

## Step-by-Step Process

### 1. Create Grammar File

Create `grammar_definitions/language_name.qf`:

```
# language_name

# Gate definitions
h = "H";
x = "X";
cx = "CX";

# Add gates to gate_name rule
gate_name += h | x | cx;

# Override/define language-specific rules
program = imports NEWLINE block NEWLINE compiler_call;
```

### 2. Define Core Structure

Every language needs these components:

#### Program Entry

```
program = imports NEWLINE subroutine_defs NEWLINE block NEWLINE compiler_call;
```

#### Circuit Definition

```
block = circuit_def_header NEWLINE body NEWLINE;
circuit_def_header = # Language-specific circuit creation
body = # Resource definitions and operations
```

#### Resource Definitions

Use scopes to match language semantics:

```
EXTERNAL {
    # Resources passed as parameters
    qubit_defs = (qubit_def NEWLINE)+;
    qubit_def = # External syntax
}

INTERNAL {
    # Resources defined in body
    qubit_defs = (qubit_def NEWLINE)*;
    qubit_def = # Internal syntax
}
```

### 3. Define Language Specifics

#### Imports

```
imports = 
    "from language import Circuit" NEWLINE
    "from diff_testing.lib import languageTesting";
```

#### Resource Syntax

Match the language's resource model:

**Example 1 - Pytket** (register-based):
```
EXTERNAL {
    singular_qubit_def = 
        qubit_def_name ' = Qubit("' qubit_def_name '",0)' NEWLINE
        circuit_name ".add_qubit(" qubit_def_name ")";
    
    register_qubit_def = 
        qubit_def_name " = " circuit_name 
        '.add_q_register("' qubit_def_name '",' qubit_def_size ")";
}
```

**Example 2 - Guppy** (functional):
```
INTERNAL {
    singular_qubit_def = qubit_def_name " = qubit()";
    register_qubit_def = 
        qubit_def_name " = array(qubit() for _ in range(" qubit_def_size "))";
}
```

#### Gate Operations

```
gate_op = # Language-specific gate application syntax
```

Examples:
- Pytket: `circuit_name "." gate_name "(" gate_op_args ")"`
- Qiskit: `circuit_name "." gate_name "(" gate_op_args ")"`
- Guppy: `gate_name "(" gate_op_args ")"`

#### Gate Arguments

```
gate_op_args = qubit_list
    | qubit_list ", " bit_list
    | float_list ", " qubit_list
    ;
```

Adjust based on language's gate call syntax.

### 4. Handle Control Flow

If the language supports control flow, override meta-grammar rules:

```
if_stmt = # Language-specific if syntax
elif_stmt = # Language-specific elif syntax  
else_stmt = # Language-specific else syntax
```

**Example - Qiskit**:
```
if_stmt = 
    'with ' circuit_name '.if_test((' bit ',' condition '))' ':' 
    NEWLINE INDENT compound_stmts DEDENT;

else_stmt = 
    'with else_' indentation_depth ':' 
    NEWLINE INDENT compound_stmts DEDENT;
```

### 5. Add Testing Method

Create test class in `diff_testing/lib.py`:

```python
class languageTesting(Base):
    def __init__(self):
        super().__init__()
    
    def ks_diff_test(self, circuit, circuit_number):
        # Run circuit at different optimization levels
        backend = # Language-specific backend
        
        uncompiled = run_circuit(circuit, optimization_level=0)
        
        for level in range(1, 4):
            compiled = run_circuit(circuit, optimization_level=level)
            ks_value = self.ks_test(
                uncompiled.get_counts(),
                compiled.get_counts(),
                n_shots
            )
            print(f"Level {level} KS: {ks_value}")
            
            if ks_value < 0.05:
                self.save_interesting_circuit(circuit_number, ...)
```

### 6. Define Compiler Call

Grammar rule for invoking tests:

```
compiler_call = "lt = languageTesting()" NEWLINE testing_method;

testing_method = "lt.ks_diff_test(" circuit_name "," circuit_id ")";
```

### 7. Add Specialized Nodes (Optional)

If language needs special handling:

```cpp
// In include/ast/node/
class Language_special_node : public Node {
public:
    Language_special_node() : Node("special", SPECIAL_KIND) {
        // Language-specific constraints
    }
    
    void print(std::ostream& stream) const override {
        // Custom printing logic
    }
};
```

Register in `Ast::get_node()`:

```cpp
case SPECIAL_KIND:
    return std::make_shared<Language_special_node>();
```

### 8. Register Grammar

Add to fuzzer in `src/run.cpp`:

```cpp
// Grammar is automatically loaded from grammar_definitions/
// No code changes needed - just ensure .qf file exists
```

Test:
```bash
./fuzzer
> language_name program
> 1
```

## Example: Complete Language

### Minimal Grammar

```
# minimal

# Gates
h = "h";
x = "x";
gate_name += h | x;

# Structure
program = imports block;
block = "circuit = Circuit()" NEWLINE body;
body = (gate_op NEWLINE)+;

# Operations
gate_op = "circuit." gate_name "(0)";

# No control flow, no resources, fixed qubit 0
imports = "from minimal import Circuit";
compiler_call = ;  # Empty, no testing
```

This generates:
```python
from minimal import Circuit
circuit = Circuit()
circuit.h(0)
circuit.x(0)
```

### Adding Resources

```
# Add qubit definitions
INTERNAL {
    qubit_defs = (qubit_def NEWLINE)*;
    singular_qubit_def = qubit_def_name " = Qubit()";
}

body = qubit_defs (gate_op NEWLINE)+;

# Use defined qubits
gate_op = "circuit." gate_name "(" qubit_name ")";

qubit = qubit_name;
```

### Adding Parameters

```
# Parameterized gates
rx = "rx";
gate_name += rx;

# Gate with parameter
gate_op = circuit_name "." gate_name "(" gate_op_args ")";

gate_op_args = qubit_list | float_list "," qubit_list;

float_list = float_literal;
```

## Testing New Language

### Unit Test

```bash
./fuzzer
> language_name program
> 1
> quit

python outputs/circuit0/circuit.py
```

### Integration Test

Add to CI:

```bash
# In scripts/ci_pipeline.py
GRAMMARS = ["pytket", "qiskit", "language_name"]
```

Run:
```bash
uv run scripts/ci_pipeline.py --grammars language_name --num-tests 10
```

### Differential Test

Ensure testing method works:

```python
def test_language_differential():
    from diff_testing.lib import languageTesting
    
    lt = languageTesting()
    # Create test circuit
    circuit = create_test_circuit()
    lt.ks_diff_test(circuit, 0)
```

## Common Patterns

### Register vs Singular

Languages may have both:

```
INTERNAL {
    qubit_def = singular_qubit_def | register_qubit_def;
    
    singular_qubit_def = name " = Qubit()";
    register_qubit_def = name " = [Qubit() for _ in range(" size ")]";
}

qubit = singular_qubit | register_qubit;
singular_qubit = qubit_name;
register_qubit = qubit_name "[" qubit_index "]";
```

### Measurement

```
measure = "measure";
gate_name += measure;

# Measure produces classical bit
gate_op_args = qubit_list "," bit_list;
```

### Subroutines

If language supports subroutines:

```
subroutine_defs = (subroutine_block NEWLINE)*;
subroutine_block = # Define subroutine

# Call subroutine
subroutine_op = subroutine_name "(" subroutine_op_args ")";
```

## Debugging

### Print Grammar

```bash
./fuzzer
> language_name program
> print
```

Check that rules loaded correctly.

### Print Tokens

```bash
> print_tokens
```

Verify lexer parsed the `.qf` file.

### Visualize AST

```bash
> render_dags
> 1
```

Check `outputs/circuit0/ast.png` for structure.

### Common Issues

**Scope mismatch**: Ensure EXTERNAL/INTERNAL match language semantics.

**Missing constraints**: Add constraints if generation hangs or produces invalid counts.

**Syntax errors**: Check quoted strings match target language exactly.

**Wrong rule names**: Special rules must use exact names (e.g., `program`, `block`, `body`).

## Best Practices

**Start minimal**: Get basic generation working first.

**Use meta-grammar**: Inherit control flow, expressions, etc.

**Document differences**: Comment why you override meta-grammar rules.

**Add constraints**: Ensure valid circuit structure.

**Test thoroughly**: Generate hundreds of circuits, check for syntax errors. Run CI script in normal mode to try compiling the generated circuit to ensure it is well-formed