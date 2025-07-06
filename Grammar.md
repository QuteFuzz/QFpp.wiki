With enough abstraction, we think it's possible to define programs for multiple quantum software stacks. However, we would require them to use some of the same grammar rules, which the tool uses to build the AST using abstractions of those rules.

This is still a work-in-progress. We will continuously add to it as we see fit in order to facilitate support for generation of more complex programs. In its current state, it is able to generate programs in qiskit and pytket without control-flow.

For examples of usage, see [`examples`](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/examples).

## Currently supported rules

### Gates
```
h, x, y, u2, u3, swap, cswap ....
```

These are the gates that are written in the program. Write it the same way it appears in the program, there's no need to define a string for the gate. So writing `H` or `h` in the grammar works, and prints as expected. This is because the tool lower-cases all grammar rules, but stores their literal string versions.

All *Required!* nodes must be used as defined in the grammar definition i.e you cannot name the rule something else even if it adheres to the definition.

### Block
A `block` is defined as the generation unit encapsulating the circuit definition and all it's statements.

**Required!**
Because the AST needs to setup various bits of context at each new block, such as the number of `statements` the `body` should have, the number of `qubit_defs` to generate etc. See [`context.h`](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/include/ast_builder/context.h) for details.

### Block def
A `block_def` is defined as the syntax to define the block. 

### Qubit defs
`qubit_defs` are all the different ways of defining a qubit.


**Required!** 
Because the AST needs to setup different kinds of qubit definitions and use that to generate `qubit_def`

### Qubit def
`qubit_def` is either a name with a size, or just a name. 

**Required!**
Because the AST needs to know whether to add a name and size node, or just a name node.

### Qubit_def_singular
Qubit definition with just a name

**Required!**
AST looks to pick this rule if the qubit definition uses just a name

### Qubit_def_register
Qubit definition with name and size

**Required!**
AST looks to pick this rule if the qubit definition uses a name and size

### Qubit
A qubit application. Could be from a register, or a singleton

**Required!**
AST uses this node to pick branch from grammar that uses qubit index and / or qubit name depending on kind

### Singular qubit apply
Qubit application that uses just qubit name

**Required!**
AST looks to pick this rule if qubit uses just qubit name

### Register qubit apply
Qubit application that uses qubit name and index

**Required!**
AST looks to pick this rule if qubit uses qubit name and index

### Gate application kind
Applying gate with floats followed by qubits, or just qubits

**Required!**
This rule is used to force the AST to pick either branch depending on the gate being applied

### Gate application
Apply primitive gate, or subroutine

**Required!**
This is used to force the AST to pick either depending on whether or not it can apply subroutines in current `block`.

### Float literals 
One or more float literals

**Required!**
This is used to force the AST to pick a certain number of float literals

### Float literal ###
A float

**Required!**
AST uses this rule to add a float to the AST

### Qubit name ###
Qubit name

**Required!**
AST uses this to add a qubit name to the AST for the qubit it is currently using

### Qubit index ###
Qubit index

**Required!**
AST uses this to add a qubit index to the AST for the qubit it is currently using

### Qreg name ###
Qubit register name

**Required!**
AST uses this to add qubit register name to the AST

### Qreg size ###
Qubit register size

**Required!**
AST uses this to add qubit register size to the AST

### Main circuit name ###
Name of top-level circuit

**Required!**
AST uses this to add top-level circuit name to the AST, usually `main`
