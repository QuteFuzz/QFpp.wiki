# Grammar System

## Overview

QuteFuzz uses BNF-style grammars with extensions for scope and constraints. Grammar files (.qf) define the syntax and structure of target languages.

## File Structure

Grammar files are located in `grammar_definitions/`. Each language has its own `.qf` file:

```
grammar_definitions/
├── meta-grammar.qf    # Common rules for all languages
├── pytket.qf          # Pytket-specific rules
├── qiskit.qf          # Qiskit-specific rules
├── guppy.qf           # Guppy-specific rules
└── cirq.qf            # Cirq-specific rules
```

The meta-grammar contains universal quantum circuit rules. Language-specific files override or extend these rules.

## Basic Syntax

### Rule Definition

```
rule_name = term1 term2 | term3 term4;
```

Rules consist of:
- **Rule name**: Identifier on the left of `=`
- **Branches**: Alternative productions separated by `|`
- **Terms**: Syntax literals (quoted) or other rules
- **Terminator**: Semicolon `;`

Example:
```
gate_op = gate_name "(" gate_op_args ")";
```

### Rule Appending

Add branches to existing rules:

```
gate_name += phased_x | measure | barrier;
```

This extends the `gate_name` rule with additional options.

### Syntax Literals

Quoted strings are literal syntax:

```
cx = "CX";
```

Use special tokens for grammar elements:
```
body = INDENT compound_stmts DEDENT;
```

## Wildcards

Control repetition:

- `*` - Zero or more
- `+` - One or more  
- `?` - Optional

Examples:

```
# Zero or more qubit definitions
qubit_defs = (qubit_def NEWLINE)*;

# One or more compound statements  
compound_stmts = (compound_stmt NEWLINE)+;

# Optional else statement
if_stmt = 'if' expression ':' (else_stmt)?;
```

## Scope System

Scopes control where resources (qubits/bits) are defined and accessed:

- **EXTERNAL**: Defined in function signature
- **INTERNAL**: Defined in function body
- **OWNED**: Guppy-specific owned resources

### Scope Blocks

Define scope-specific rules:

```
EXTERNAL {
    qubit_defs = (qubit_def NEWLINE)+;
    qubit_def = qubit_name ":qubit";
}

INTERNAL {
    qubit_defs = (qubit_def NEWLINE)*;
    qubit_def = qubit_name " = qubit()";
}
```

### Scope References

Reference rules from specific scopes:

```
body = EXTERNAL::qubit_defs INTERNAL::qubit_defs compound_stmts;
```

When no scope is specified, rules inherit the current scope context.

## Constraints

Constraints control branch selection and resource usage.

### Grammar Constraints

Defined inline using `[ ]` and `< >`:

```
gate_name = h | x | y [2<z>];
```

This means: "Include exactly 2 instances of z in the branch y." Note that these rules are inherited to all children branches by default, and therefore all downstream branches of y will also contain the restriction of needing exactly 2 occurences of z.

### Syntax

```
rule = branch1 [n]<rule_to_constrain> | branch2;
```

- `[n]`: Number of occurrences required
- `<rule>`: Which rule to constrain

### Programmatic Constraints

Set constraints in code:

```cpp
// In AST builder
node->add_constraint(QUBIT, num_qubits_needed);
```

Common in nodes like:
- `Qubit_list` - Constrains number of qubits
- `Float_list` - Constrains number of parameters
- `Compound_stmts` - Constrains statement count

## Special Rules

Certain rule names have special meaning in the AST builder:

### Circuit Structure

- `program` - Entry point
- `block` - Circuit definition
- `body` - Circuit body content
- `compound_stmts` - List of statements
- `compound_stmt` - Single statement

### Resource Definitions

- `qubit_defs` - Qubit declarations
- `bit_defs` - Classical bit declarations
- `qubit_def` - Single qubit definition
- `bit_def` - Single bit definition

### Resources

- `qubit` - Qubit reference
- `bit` - Bit reference
- `qubit_list` - Multiple qubits
- `bit_list` - Multiple bits

### Gates

- `gate_name` - Gate identifier
- `gate_op` - Gate application
- `gate_op_args` - Gate arguments
- `subroutine_op` - Subroutine call

### Control Flow

- `if_stmt` - Conditional statement
- `elif_stmt` - Else-if branch
- `else_stmt` - Else branch

### Special Nodes

- `INDENT` - Increase indentation
- `DEDENT` - Decrease indentation
- `NEWLINE` - Line break
- `circuit_name` - Current circuit identifier
- `circuit_id` - Unique circuit ID

## Example Grammar

Complete example for a simple gate:

```
# Gate definition
h = "H";

# Gate in gate_name rule
gate_name = h | x | y | z;

# Gate operation
gate_op = circuit_name "." gate_name "(" qubit ")";

# Qubit usage
qubit = qubit_name | qubit_name "[" qubit_index "]";

# Body includes gate operations
compound_stmt = gate_op;
compound_stmts = (compound_stmt NEWLINE)+;
body = qubit_defs compound_stmts;
```

## Grammar Composition

### Meta-Grammar Inheritance

All grammars inherit from `meta-grammar.qf`:

```cpp
// In Grammar constructor
tokens = append_vectors(meta_grammar_tokens, lexer.get_tokens());
```

This provides common rules for:
- Control flow (if/elif/else)
- Boolean expressions  
- Arithmetic operations
- Resource management

### Language-Specific Overrides

Override meta-grammar rules:

```
# In qiskit.qf, override control flow
if_stmt = 'with ' circuit_name '.if_test((' bit ',' condition '))' ':' 
          NEWLINE INDENT compound_stmts DEDENT;
```

### Import Sections

Define language-specific imports:

```
imports = "from pytket import Circuit, Qubit, Bit" NEWLINE
          "from diff_testing.lib import pytketTesting";
```

## Best Practices

**Start simple**: Begin with basic gates, add complexity gradually.

**Use meta-grammar**: Don't redefine common patterns, extend them.

**Test incrementally**: Generate small programs first.

**Scope carefully**: Match the language's resource model (external vs internal).

**Constrain appropriately**: Use constraints to ensure valid circuits.

**Document overrides**: Comment why you're overriding meta-grammar rules.

## Grammar Debugging

### Print Grammar Rules

```bash
./fuzzer
> pytket program
> print
```

Shows all parsed rules with branches.

### Print Tokens

```bash
./fuzzer  
> pytket program
> print_tokens
```

Shows lexer output for the grammar file.

### Common Issues

**Rule not found**: Check spelling and scope specification.

**Infinite loop**: Ensure recursive rules have base cases.

**Wrong syntax**: Verify literal strings match target language.

**Scope mismatch**: Check EXTERNAL/INTERNAL usage matches language.