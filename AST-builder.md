## Overview

All code under `src/ast` and `include/ast` is used to build the AST given an entry point into a grammar. Starting from this entry point, random branches are chosen from the grammar and followed recursively until the entire AST has been built up. 

Some of the rules used in the grammar have special semantics, as described below. You will notice that these special rules have corresponding nodes in the generation engine. This is because we often need to apply constraints on the number of children a certain node must generate in order for the final circuit to be well-formed. For example, a special `qubit_defs` node is needed such that it contains a constraint that allows the branch picker to pick a child branch which contains a certain number of `qubit_def` children.

## Special Rule semantics

| Rule | Description | Example (chosen sporadically from all grammars) |
|------|-------------|---------|
|`subroutine_defs` | A set of subroutine definitions | `subroutine_defs = (block NEWLINE subroutine_def_footer)*;`
|`block` | The simplest compilation unit. At the moment, it represents all circuit definitions. Maybe it'll mean something more in the future. | `block = circuit_def_header NEWLINE INDENT body "    return" DEDENT NEWLINE;` | 
| `body` | A set of statements that make up the inner portion of the block or control flow | From guppy: `body  = INTERNAL::qubit_defs NEWLINE compound_stmts;` From pytket: `body = EXTERNAL::qubit_defs EXTERNAL::bit_defs NEWLINE compound_stmts;` |
| `qubit_defs` | A set of qubit definitions | `qubit_defs = qubit_def (COMMA qubit_def)*;` |
| `bit_defs` | A set of bit definitions | `bit_defs = (bit_def NEWLINE)+;` |

We also allow resource definitions to be scoped, using `INTERNAL`, `EXTERNAL`, `OWNED` keywords. 

```
INTERNAL OWNED {

qubit_defs = (qubit_def NEWLINE)*;

singular_qubit_def = qubit_def_name "= qubit()";

register_qubit_def = qubit_def_name "=array(qubit() for _ in range(" qubit_def_size "))";

}

EXTERNAL {

qubit_defs = qubit_def (COMMA qubit_def)*;

singular_qubit_def = qubit_def_name COLON "qubit";

register_qubit_def = qubit_def_name ":array[qubit, " qubit_def_size "]";

}
```

And declare like so
`body  = INTERNAL::qubit_defs NEWLINE compound_stmts;`

Note that one does not need to declare the exact scope, it works like a bitmask, not checked for exact equality. This can technically be done for any rule you define, but it wouldn't make a difference in the generator i.e, the generator only expects resource definitions to use the scopes, all other rules have `NO_SCOPE = 0` by default.

### Example
Consider this snippet:

```
EXTERNAL {

qubit_defs = (qubit_def NEWLINE)+;

bit_defs = (bit_def NEWLINE)+;

singular_qubit_def = 
    qubit_def_name ' = Qubit("'  qubit_def_name '",0)' NEWLINE circuit_name ".add_qubit(" qubit_def_name ")";

register_qubit_def = 
    qubit_def_name "=" circuit_name '.add_q_register("' qubit_def_name '",' qubit_def_size ")";

singular_bit_def = 
    bit_def_name '= Bit("' bit_def_name '", 0)' NEWLINE circuit_name ".add_bit(" bit_def_name ")";

register_bit_def = 
    bit_def_name "=" circuit_name '.add_c_register("' bit_def_name '",' bit_def_size ")";
}

body = EXTERNAL::qubit_defs EXTERNAL::bit_defs NEWLINE compound_stmts;

compound_stmts = (compound_stmt NEWLINE)+;

compound_stmt = qubit_op;

qubit_op = gate_op | subroutine_op;

gate_op = gate_name "(" gate_op_args ")";

subroutine_op = subroutine "(" subroutine_op_args ")";
```

Given an entry point of `body`, there's only one branch to pick, so that's used to add nodes to the AST node `*body*` (Nodes corresponding to terms in the grammar will be surrounded by ** in the wiki). The term `EXTERNAL::qubit_defs`, implies the builder should go to the rule called `qubit_defs`, specifically the one in `EXTERNAL` scope. The builder will create a set of qubit definitions with the given scope, and return a `*qubit_defs*` node, which knows the number of qubit definitions that have been created. This number is used to set a constraint on the number of `qubit_def` terms that should be in the branch chosen for the rule `qubit_defs`. 

```C++
class Qubit_defs : public Node {

    public:

        Qubit_defs(unsigned int num_defs):
            Node("qubit_defs", Token::QUBIT_DEFS, indentation_tracker)
        {
            add_constraint(Token::QUBIT_DEF, num_defs);
        }

    private:

};
```

The constraint information is used within the branch picker, where it randomly picks a branch until it finds one that satisfies the constraint:
```C++
Branch branch = branches[random_int(size - 1)];

#ifdef DEBUG
INFO("Picking branch for " + token.value + STR_SCOPE(scope) + " while satisfying constraint " + parent->get_debug_constraint_string());
#endif

while(!parent->branch_satisfies_constraint(branch)){
    branch = branches[random_int(size - 1)];
}

return branch;
```

Following the creation of the `*qubit_defs*` node, say 2 definitions were created, then the next branch that would be followed is:

```
qubit_def NEWLINE qubit_def NEWLINE;
``` 

Note that `NEWLINE` doesn't affect the constraint. This is because it looks for a specific token kind. Also, the version of the rule chosen follows the scope given in the rule declaration.

The same idea is used when choosing the size of `gate_op_args` depending on the gate chosen at `gate_name` Each gate type stores the number of inputs it expects, and this information is used to create the constraint

```C++
class Gate_op_args : public Node {

    public:

        Gate_op_args(const std::shared_ptr<Gate> current_gate):
            Node("gate_op_args", Token::GATE_OP_ARGS)
        {

            if(*current_gate == Token::SUBROUTINE){
                ERROR("Gate op args cannot be used on subroutine!");
            
            } else {
                add_constraint(Token::FLOAT_LIST, current_gate->get_num_floats() > 0);
                add_constraint(Token::BIT_LIST, current_gate->get_num_external_bits() > 0);
            }

        }

    private:

};
```

## AST as DAG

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