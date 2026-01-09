# Architecture Overview

## System Design

QuteFuzz consists of three main components:

1. **Grammar System** - Parses and represents language rules
2. **AST Builder** - Generates programs from grammar
3. **Differential Testing** - Validates generated programs

```
.qf files → Lexer → Parser → Grammar
                                ↓
                         Branch Selection
                                ↓
                          Node Creation
                                ↓
                           AST Builder
                                ↓
                      Generated Programs
                                ↓
                     Differential Testing
```

## Component Interaction

### Grammar to AST

```
Grammar File (.qf)
    ↓ (Lexer)
Token Stream
    ↓ (Parser)
Grammar Object (Rules, Branches, Terms)
    ↓ (Generator)
AST Object (Nodes)
    ↓ (Printer)
Output Program (.py)
```

### Build Flow

```cpp
// High-level build flow
Generator generator(grammar);
generator.set_grammar_entry("program", NO_SCOPE);

Ast builder = generator.setup_builder();
Result<Node> root = builder.build();

std::ofstream output("circuit.py");
output << *root;  // Triggers recursive printing
```

## Directory Structure

```
QuteFuzz/
├── grammar_definitions/     # Language grammars (.qf)
│   ├── meta-grammar.qf     # Common rules
│   ├── pytket.qf           # Pytket-specific
│   ├── qiskit.qf           # Qiskit-specific
│   └── guppy.qf            # Guppy-specific
│
├── include/                # C++ headers
│   ├── ast/
│   │   ├── ast.h           # AST builder
│   │   ├── context.h       # Build context
│   │   └── node/           # Node definitions
│   │       ├── node.h      # Base node class
│   │       ├── block.h     # Circuit blocks
│   │       ├── gate.h      # Gate operations
│   │       └── resource.h  # Qubits/bits
│   │
│   ├── grammar/
│   │   ├── grammar.h       # Grammar parser
│   │   ├── rule.h          # Grammar rules
│   │   ├── branch.h        # Rule branches
│   │   ├── term.h          # Rule terms
│   │   └── lex.h           # Lexer
│   │
│   ├── dag/
│   │   ├── dag.h           # DAG construction
│   │   └── genome.h        # Genetic algorithm
│   │
│   ├── generator/
│   │   ├── generator.h     # High-level API
│   │   └── mutate.h        # Mutation rules (WIP)
│   │
│   └── utils/
│       ├── utils.h         # Utilities
│       ├── collection.h    # Resource collections
│       └── result.h        # Result type
│
├── src/                    # C++ implementation
│   ├── ast/
│   │   ├── ast.cpp
│   │   ├── context.cpp
│   │   └── node/           # Node implementations
│   │
│   ├── grammar/
│   │   ├── grammar.cpp
│   │   ├── rule.cpp
│   │   ├── branch.cpp
│   │   ├── term.cpp
│   │   └── lex.cpp
│   │
│   ├── dag/
│   │   └── dag.cpp
│   │
│   ├── generator/
│   │   ├── generator.cpp
│   │   └── mutate.cpp
│   │
│   ├── utils/
│   │   └── utils.cpp
│   │
│   ├── run.cpp             # Interactive CLI
│   └── main.cpp            # Entry point
│
├── diff_testing/           # Python testing
│   ├── __init__.py
│   └── lib.py              # Test implementations
│
├── scripts/
│   ├── setup/              # Setup scripts
│   └── ci_pipeline.py      # CI/testing pipeline
│
└── outputs/                # Generated programs
```

## Core Classes

### Grammar System

#### Lexer

```cpp
class Lexer {
    void lex();                     // Tokenize input
    std::vector<Token> get_tokens();
    
private:
    std::string filename;
    Result<std::vector<Token>> result;
};
```

Converts grammar file to token stream.

#### Grammar

```cpp
class Grammar {
public:
    Grammar(fs::path filename, std::vector<Token>& meta_tokens);
    
    void build_grammar();
    std::shared_ptr<Rule> get_rule_pointer_if_exists(std::string name, U8 scope);
    
private:
    std::vector<Token> tokens;
    std::vector<std::shared_ptr<Rule>> rule_pointers;
    std::vector<Branch> current_branches;
    std::shared_ptr<Rule> current_rule;
};
```

Parses tokens into rules and branches.

#### Rule

```cpp
class Rule {
public:
    void add(const Branch& branch);
    void add_constraint(Token_kind rule_kind, unsigned int n_occurances);
    Branch pick_branch(std::shared_ptr<Node> parent);
    
private:
    Token token;
    U8 scope;
    std::vector<Branch> branches;
    std::optional<Node_constraint> constraint;
};
```

Represents a grammar rule with alternatives.

#### Branch

```cpp
class Branch {
public:
    void add(const Term& term);
    void setup_basis(Branch_multiply& basis, unsigned int nesting_depth);
    unsigned int count_rule_occurances(Token_kind kind) const;
    
private:
    std::vector<Term> terms;
    bool recursive;
};
```

One alternative in a rule.

#### Term

```cpp
class Term {
public:
    Term(std::shared_ptr<Rule> rule, Token_kind kind);
    Term(std::string syntax, Token_kind kind);
    
    bool is_syntax() const;
    bool is_rule() const;
    
private:
    std::variant<std::shared_ptr<Rule>, std::string> value;
    Token_kind kind;
};
```

One element in a branch (rule or syntax).

### AST System

#### AST

```cpp
class Ast {
public:
    void set_entry(std::shared_ptr<Rule> entry);
    Result<Node> build(std::optional<Genome> genome);
    
private:
    void write_branch(std::shared_ptr<Node> parent, const Term& term);
    std::shared_ptr<Node> get_node(std::shared_ptr<Node> parent, const Term& term);
    
    std::shared_ptr<Rule> entry;
    std::shared_ptr<Node> root;
    Context context;
};
```

Builds AST from grammar rules.

#### Context

```cpp
struct Context {
    void reset(Reset_level level);
    
    std::shared_ptr<Block> new_block_node();
    std::shared_ptr<Qubit> new_qubit();
    std::shared_ptr<Gate> new_gate(...);
    
private:
    std::vector<std::shared_ptr<Block>> blocks;
    std::shared_ptr<Block> current_block;
    std::shared_ptr<Gate> current_gate;
    std::shared_ptr<Qubit> current_qubit;
};
```

Maintains state during AST construction.

#### Node

```cpp
class Node {
public:
    Node(std::string content, Token_kind kind);
    
    void add_child(std::shared_ptr<Node> child);
    void add_constraint(Token_kind rule, unsigned int occurances);
    bool branch_satisfies_constraint(const Branch& branch);
    
    virtual void print(std::ostream& stream) const;
    
protected:
    std::string content;
    Token_kind kind;
    std::vector<std::shared_ptr<Node>> children;
    std::optional<Node_constraint> constraint;
};
```

Base class for AST nodes.

### Generator

```cpp
struct Generator {
    Generator(Grammar& grammar);
    
    void set_grammar_entry(std::string& entry_name, U8& scope);
    std::shared_ptr<Ast> setup_builder();
    void ast_to_program(fs::path output_dir, std::optional<Genome> genome);
    
private:
    std::shared_ptr<Grammar> grammar;
    std::string entry_name;
    U8 scope;
};
```

High-level API for program generation.

## Data Flow

### Token Processing

```
Grammar File
    ↓
"gate_op = gate_name "(" qubit ")";"
    ↓ (Lexer)
[
    Token{value: "gate_op", kind: RULE},
    Token{value: "=", kind: RULE_START},
    Token{value: "gate_name", kind: RULE},
    Token{value: "(", kind: SYNTAX},
    Token{value: "qubit", kind: RULE},
    Token{value: ")", kind: SYNTAX},
    Token{value: ";", kind: RULE_END}
]
    ↓ (Parser)
Rule{
    token: "gate_op",
    branches: [
        Branch{
            terms: [
                Term{rule: "gate_name"},
                Term{syntax: "("},
                Term{rule: "qubit"},
                Term{syntax: ")"}
            ]
        }
    ]
}
```

### AST Construction

```
Entry Rule: "program"
    ↓
Pick Branch
    ↓
For Each Term in Branch:
    Create Node
    ↓
    If Term is Rule:
        Recursively Expand
    ↓
    Add as Child
    ↓
Output Complete Tree
```

### Node Instantiation

```
Term{rule: "qubit", kind: QUBIT}
    ↓
Ast::get_node(parent, term)
    ↓
switch(QUBIT):
    return context.new_qubit()
    ↓
Block::get_random_qubit(scope)
    ↓
Select unused qubit
    ↓
Mark used, extend flow path
    ↓
Return Qubit node
```

## Execution Flow

### Interactive Mode

```
User: pytket program
    ↓
Load pytket grammar
Parse grammar file
    ↓
User: 10
    ↓
For i in 0..10:
    Create Generator
    Build AST
    Generate program
    Write to outputs/circuit{i}/
```

### CI Pipeline Mode

```
ci_pipeline.py --num-tests 10
    ↓
For each grammar:
    ./fuzzer
    > grammar program
    > 10
    ↓
    For each circuit:
        python circuit.py
        ↓
        If syntax error:
            Exit 1 (CI fails)
        ↓
        Run differential tests
        Check KS values
```

### Nightly Mode

```
ci_pipeline.py --nightly
    ↓
Generate 1000+ circuits per grammar
    ↓
For each circuit:
    Run differential tests
    Collect results
    ↓
    If interesting:
        Save to nightly_results/
    ↓
Generate report
```

## Memory Management

All nodes use `std::shared_ptr`:

```cpp
std::shared_ptr<Node> parent = std::make_shared<Node>(...);
std::shared_ptr<Node> child = get_node(parent, term);
parent->add_child(child);
```

Automatic reference counting prevents memory leaks.

## Concurrency

Single-threaded generation with timeout protection:

```python
# In differential testing
with ThreadPoolExecutor(max_workers=1) as executor:
    future = executor.submit(compile_circuit)
    result = future.result(timeout=30)  # 30s timeout
```

Prevents hanging on malformed circuits.

## Extension Points

### Add Grammar

1. Create `grammar_definitions/name.qf`
2. Automatic loading in fuzzer

### Add Node Type

1. Create `include/ast/node/new_node.h`
2. Implement `src/ast/node/new_node.cpp`
3. Register in `Ast::get_node()`

### Add Test Type

1. Extend `diff_testing/lib.py`
2. Add test class inheriting from `Base`
3. Reference in grammar `compiler_call`

### Add Mutation Rule

1. Extend `include/generator/mutate.h`
2. Implement in `src/generator/mutate.cpp`
3. Add to `Generator::mut_rules`

## Performance Characteristics

**Grammar parsing**: O(n) where n = file size. One-time cost.

**AST construction**: O(m) where m = output size. Varies by grammar.

**Constraint checking**: O(b × c) where b = branches, c = constraints. Can be slow for complex constraints.

**Printing**: O(n) where n = nodes. Linear traversal.

## Error Handling

**Grammar errors**: Caught during parsing, program exits.

**AST errors**: Exceptions thrown, caught in generator.

**Runtime errors**: Caught by CI pipeline, program marked interesting.

**Syntax errors**: Caught by Python interpreter, pipeline fails (CI) or collects (nightly).