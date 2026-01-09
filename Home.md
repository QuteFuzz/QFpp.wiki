# QuteFuzz Documentation

QuteFuzz is a grammar-based fuzzer for quantum circuit programming languages. It generates syntactically valid programs by interpreting BNF-style grammar definitions and building abstract syntax trees (ASTs).

## Documentation Structure

### Getting Started
- Installation and Setup - Dependencies, compilation, and running the fuzzer
- Quick Start Guide - Generate your first programs

### Core Concepts
- Grammar System - How to define and extend language grammars
- AST Builder - How the abstract syntax tree is constructed
- Differential Testing - Testing quantum compilers for correctness

### Developer Guide
- Architecture Overview - High-level system design
- Adding New Languages - Step-by-step guide for language support
- Node System - Working with AST nodes and constraints

## Key Features

**Grammar-Based Generation**: Define languages using BNF-style rules with scoping and constraints.

**Multiple Language Support**: Currently supports Pytket, Qiskit, Guppy, and Cirq.

**Differential Testing**: Compares circuit outputs across optimization levels and implementations.

**DAG-Based Evolution**: Generates circuits from directed acyclic graphs representing qubit operations.

## Project Structure

```
QuteFuzz/
├── grammar_definitions/    # Language grammar files (.qf)
├── include/               # C++ headers
│   ├── ast/              # AST node definitions
│   ├── grammar/          # Grammar parsing
│   └── utils/            # Utilities and collections
├── src/                  # C++ implementation
├── diff_testing/         # Python differential testing
└── scripts/              # Build and CI scripts
```

## Quick Example

Generate 10 Pytket programs:

```bash
cd build
./fuzzer
> pytket program
> 10
```

This creates 10 syntactically valid Pytket circuits in the `outputs/` directory.

*This wiki was written with the help of Claude*