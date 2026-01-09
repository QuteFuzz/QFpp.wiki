# AST Builder

## Overview

The AST (Abstract Syntax Tree) builder transforms grammar rules into executable programs. It recursively expands rules, instantiates nodes, and enforces constraints.

## Build Process

### High-Level Flow

```
Grammar → Entry Rule → Expand Branches → Create Nodes → Output Program
```

1. **Entry point**: Start with selected rule (e.g., `program`)
2. **Branch selection**: Pick random branch satisfying constraints
3. **Node creation**: Instantiate appropriate node type
4. **Recursion**: Expand child rules
5. **Generation**: Output final syntax

### Core Algorithm

```cpp
void Ast::write_branch(std::shared_ptr<Node> parent, const Term& term) {
    if (term.is_rule()) {
        Branch branch = term.get_rule()->pick_branch(parent);
        
        for (const Term& child_term : branch) {
            std::shared_ptr<Node> child_node = get_node(parent, child_term);
            parent->add_child(child_node);
            
            write_branch(child_node, child_term);
        }
    }
    
    parent->transition_to_done();
}
```

### Entry Point Selection

```cpp
// In Generator::setup_builder()
builder->set_entry(grammar->get_rule_pointer_if_exists(entry_name, scope));
```

The entry rule (typically `program`) drives the entire generation.

## Node System

### Node Hierarchy

All AST nodes inherit from the `Node` base class:

```cpp
class Node {
    std::string content;           // Display name
    Token_kind kind;              // Node type
    std::vector<std::shared_ptr<Node>> children;
    Node_build_state state;       // BUILDING or DONE
    std::optional<Node_constraint> constraint;
};
```

### Node Types

**Syntax nodes**: Literal text, directly printed.

**Rule nodes**: Represent grammar rules, expand into children.

**Specialized nodes**: Custom behavior for specific constructs.

### Node Creation

The `get_node()` function maps terms to node instances:

```cpp
std::shared_ptr<Node> Ast::get_node(
    const std::shared_ptr<Node> parent, 
    const Term& term
) {
    if (term.is_syntax()) {
        return std::make_shared<Node>(term.get_syntax());
    }
    
    Token_kind kind = term.get_kind();
    
    switch(kind) {
        case BLOCK:
            return context.new_block_node();
        case QUBIT:
            return context.new_qubit();
        case GATE_OP_ARGS:
            return std::make_shared<Gate_op_args>(context.get_current_gate());
        // ... many more cases
    }
}
```

## Context System

The `Context` class maintains state during AST construction:

```cpp
struct Context {
    std::vector<std::shared_ptr<Block>> blocks;
    std::shared_ptr<Block> current_block;
    std::shared_ptr<Gate> current_gate;
    std::shared_ptr<Qubit> current_qubit;
    // ... other state
};
```

### Context Methods

**Resource management**:
```cpp
context.new_qubit();         // Allocate random qubit
context.new_bit();           // Allocate random bit
context.new_gate(...);       // Create gate node
```

**Block management**:
```cpp
context.new_block_node();    // Create circuit block
context.get_current_block(); // Access active block
context.get_random_block();  // Pick subroutine
```

**State tracking**:
```cpp
context.reset(RL_PROGRAM);   // Reset for new program
context.reset(RL_BLOCK);     // Reset for new block
context.reset(RL_QUBIT_OP);  // Reset for new operation
```

## Constraints

Constraints control which branches are selected and how many times rules appear.

### Constraint Types

**Grammar constraints**: Defined in `.qf` files.

**Programmatic constraints**: Set in node constructors.

**Parent constraints**: Inherited from parent nodes.

### Constraint Structure

```cpp
struct Node_constraint {
    std::unordered_map<Token_kind, unsigned int> rule_kinds_and_occurances;
    
    bool passed(const Branch& branch);
    void add(Token_kind rule, unsigned int n_occurances);
};
```

### Constraint Checking

```cpp
Branch Rule::pick_branch(std::shared_ptr<Node> parent) {
    Branch branch = branches[random_int(branches.size() - 1)];
    
    // Retry until branch satisfies parent's constraints
    while (!parent->branch_satisfies_constraint(branch)) {
        branch = branches[random_int(branches.size() - 1)];
    }
    
    return branch;
}
```

### Example: Qubit List

```cpp
class Qubit_list : public Node {
public:
    Qubit_list(unsigned int num_qubits_in_list) :
        Node("qubit_list", QUBIT_LIST)
    {
        // Constrain to exactly num_qubits_in_list qubits
        add_constraint(QUBIT, num_qubits_in_list);
    }
};
```

When the AST builder encounters a `qubit_list` rule, it creates this node. The constraint ensures exactly the right number of qubits are selected.

### Constraint Merging

Constraints can be combined:

```cpp
void Node::add_child(
    const std::shared_ptr<Node> child,
    const std::optional<Node_constraint>& child_grammar_constraint
) {
    // Merge grammar constraint with child's constraints
    if (child_grammar_constraint.has_value() && 
        grammar_added_constraint.has_value()) {
        
        for (auto& [rule, occurances] : grammar_added_constraint->get_constraints()) {
            child->add_grammar_constraint(rule, occurances);
        }
    }
    
    children.push_back(child);
}
```

## Specialized Nodes

### Block Node

Represents a circuit or subroutine:

```cpp
class Block : public Node {
    std::string owner;                    // Circuit name
    Collection<Qubit> qubits;            // Available qubits
    Collection<Qubit_definition> qubit_defs;
    unsigned int target_num_qubits_external;
    unsigned int target_num_qubits_internal;
};
```

**Key methods**:
- `get_random_qubit(scope)` - Select unused qubit
- `make_resource_definitions(scope, kind)` - Generate definitions
- `get_next_qubit_def(scope)` - Iterate through definitions

### Gate Node

Represents gate operations:

```cpp
class Gate : public Node {
    unsigned int num_external_qubits;
    unsigned int num_external_bits;
    unsigned int num_floats;
    Collection<Qubit_definition> external_qubit_defs; // For subroutines
};
```

**Usage**:
```cpp
auto gate = context.new_gate("H", H, 1, 0, 0); // 1 qubit, 0 bits, 0 params
```

### Resource Nodes

Represent qubits and bits:

```cpp
class Qubit : public Resource {
    std::vector<Edge> flow_path;  // Track operations on this qubit
};
```

**Tracking**:
```cpp
void Qubit::extend_flow_path(
    const std::shared_ptr<Qubit_op> qubit_op,
    unsigned int current_port
) {
    Edge edge(prev_port, current_port, qubit_op);
    flow_path.push_back(edge);
}
```

This enables DAG construction and visualization.

## Printing

### Node Printing

Nodes implement the print method:

```cpp
virtual void print(std::ostream& stream) const {
    if (kind == SYNTAX) {
        stream << content;  // Literal text
    } else {
        for (const auto& child : children) {
            stream << indentation_str << *child;
        }
    }
}
```

### Special Formatting

Some nodes override printing for correct output:

```cpp
class Conjunction : public Node {
    void print(std::ostream& stream) const override {
        for (const auto& child : children) {
            stream << *child << " ";  // Add spaces
        }
    }
};
```

### Indentation

Managed via static tracker:

```cpp
static std::string Node::indentation_tracker = "";

// In get_node():
case INDENT:
    Node::indentation_tracker += "\t";
    return dummy;

case DEDENT:
    Node::indentation_tracker.pop_back();
    return dummy;
```

## DAG Generation

Qubits track their operation history, building a DAG:

```cpp
void Qubit::add_path_to_dag(Dag& dag) const {
    for (size_t i = 0; i < flow_path_length - 1; i++) {
        dag.add_edge(flow_path[i], flow_path[i+1].get_node_id(), id);
    }
    dag.add_edge(flow_path[flow_path_length-1], std::nullopt, id);
}
```

The DAG represents:
- Qubit flow through gates
- Gate dependencies
- Circuit structure

Used for:
- Visualization (`render_dags`)
- Genetic algorithm fitness
- Circuit analysis

## Reset Levels

Context resets at different granularities:

```cpp
enum Reset_level {
    RL_PROGRAM,   // New program
    RL_BLOCK,     // New block
    RL_QUBIT_OP,  // New operation
};

void Context::reset(Reset_level l) {
    if (l == RL_PROGRAM) {
        blocks.clear();
        subroutine_counter = 0;
    } else if (l == RL_BLOCK) {
        nested_depth = MAX_NESTED_DEPTH;
    } else if (l == RL_QUBIT_OP) {
        get_current_block()->qubit_flag_reset();
        current_port = 0;
    }
}
```

Ensures clean state at each level of generation.

## Build Example

Complete flow for `gate_op`:

1. **Rule**: `gate_op = gate_name "(" qubit ")";`

2. **Node creation**:
```cpp
case GATE_OP:
    // Parent determines this is a gate operation
    return std::make_shared<Node>("gate_op", GATE_OP);
```

3. **Branch expansion**:
   - Select `gate_name` (e.g., `H`)
   - Add syntax `"("`
   - Create `qubit` node
   - Add syntax `")"`

4. **Qubit allocation**:
```cpp
case QUBIT:
    return context.new_qubit();  // Picks random unused qubit
```

5. **Output**: `circuit.H(q[0])`

## Next Steps

- [[Node System](https://claude.ai/chat/Node-System.md)](Node-System.md) - Deep dive into node types
- [[Grammar System](https://claude.ai/chat/Grammar-System.md)](Grammar-System.md) - How rules are defined
- [[Architecture](https://claude.ai/chat/Architecture.md)](Architecture.md) - Overall system design