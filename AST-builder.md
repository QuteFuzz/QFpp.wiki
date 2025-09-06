All code under `src/ast` and `include/ast` is used to build the AST given an entry point into a grammar. Starting from this entry point, random branches are chosen from the grammar and followed recursively until the entire AST has been built up. There are many rules defined in the grammar that require certain things to happen, for example, when the rule `qubit` is reached, a new `Resource::Qubit` node needs to be added to the AST.

For a lot of these "special" rules, we define specific node types for them, in order to set specific constraints on the children that the node can have, change indentation, set certain parameters, and other reasons. Consider how a list of qubits is built. The rule is defined as: 

```
qubit_list  = qubit (COMMA SPACE qubit)*;
```

And the node that's created for this rule:
```c++
case Common::qubit_list: {
	unsigned int num_qubits = context.get_current_gate_num_qubits();
	return std::make_shared<Qubit_list>(num_qubits);
}
```

We need to know the number of qubits the current gate requires as input, which controls the number of `qubit` nodes that should be created. This is ensured by setting a constraint:
```c++
Qubit_list(unsigned int num_qubits_in_list):
     Node("qubit_list", Common::qubit_list)
     {
         add_constraint(Common::qubit, num_qubits_in_list);
     }
```

This constraint is used to make sure that when a random branch is being chosen within the grammar, the branch has exactly `num_qubits_in_list` occurances of the rule `qubit`. 

Using just this, we are able to make sure the final AST is well-formed. 

Note that although the grammar needs to use specific rule names in order for the builder to work, this constraint is only limited to rules that need to be controlled in some way to make the circuit well-formed. The grammar can define any other rules and syntax it wants, as needed by the language being defined. 

For example, consider the definition of `block` in:
- `guppy.bnf`:
```shell
block = non_comptime_block
        | comptime_block;

# A main block in guppy is a special case, where it cannot contain external qubit defs or any qubits, but could contain regular inputs?
# It also needs to be comptime to apply other subcircuits
main_block = main_block_def NEWLINE INDENT body discard_internal_qubits simple_stmt DEDENT NEWLINE;
main_block_def = "@guppy.comptime" NEWLINE "def " circuit_name LPAREN RPAREN " -> None" COLON;

non_comptime_block = block_def NEWLINE INDENT body discard_internal_qubits simple_stmt DEDENT NEWLINE;
block_def   = "@guppy" NEWLINE "def " circuit_name LPAREN block_args RPAREN " -> None" type COLON;

comptime_block = comptime_block_def NEWLINE INDENT body discard_internal_qubits simple_stmt DEDENT NEWLINE;
comptime_block_def =  "@guppy.comptime" NEWLINE "def " circuit_name LPAREN block_args RPAREN " -> None" type COLON;

body   = qubit_defs_internal compound_stmts;
```
- `pytket.bnf`:
```shell
block     = block_def NEWLINE qubit_defs_external_owned bit_defs_external NEWLINE body NEWLINE;

block_def = circuit_name " = Circuit()";

main_block_def = block_def;

qubit_defs_external_owned = (qubit_def_external NEWLINE)+;

bit_defs_external = (bit_def_external NEWLINE)+;

body = compound_stmts;
```

The semantic definitions of these rules are defined [here]. This is the only thing that needs to be respected when defining any language's grammar.

### AST as DAG

While the AST is being built, an alternate representation of it, in the form of a DAG is prepared. The vertices of the DAG represent gates, while the edges represent qubits. The entire structure essentially shows the qubit-flow through the circuit. This representation lends itself better for graph theoretic metric calculation, which allows us to score the circuit. More on this [here].

There's also a way to convert a DAG into an AST of with the same qubit flow, i.e, the DAG:

<img width="440" height="1000" alt="image" src="https://github.com/user-attachments/assets/dc96fcad-3fbb-41d7-9be2-4aa076974cf2" />

Could be converted into:
```py
@guppy.comptime
def main_circuit() -> None:
	qreg0 = array(qubit() for _ in range(2))	
	qreg1 = array(qubit() for _ in range(1))	
	if 42 == 42  and 42 <= 42   or 42 <= 42  and 42 < 42   :
		cz(qreg0[0], qreg0[1])
		if 42 < 42  and 42 < 42   or 42 == 42  and 42 >= 42   :
			cx(qreg0[1], qreg0[0])
			tdg(qreg0[1])
			toffoli(qreg1[0], qreg0[1], qreg0[0])
			vdg(qreg1[0])
			tdg(qreg0[1])
		else:
			ch(qreg0[0], qreg0[1])
			tdg(qreg0[1])
			toffoli(qreg0[0], qreg0[1], qreg1[0])
			crz(qreg1[0], qreg0[1],angle(1.879181))
			measure_and_reset(qreg0[0])

		sdg(qreg0[0])
		rz(qreg1[0],angle(7.857096))
		cz(qreg0[1], qreg1[0])

	vdg(qreg1[0])
	tdg(qreg0[1])
	vdg(qreg0[0])
	ry(qreg1[0],angle(1.367495))
	result("qreg0",measure_array(qreg0))	
	result("qreg1",measure_array(qreg1))	
	return
```