After the grammar has been parsed, an AST is built. The logic that does this written [here](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/src/ast.cpp). In order to make the AST well-formed, constraints are activated to force generation down certain paths in the grammar depending on context. As an example, each time a control gate is reached in the AST, a constraint on the rule `qubit_list` is activated, which will make it return a branch with 2 `qubits`. 

## Constraint types
Each of these can be activated to take effect on any rule in the grammar.

- `NUM_GIVEN_RULE_MINIMUM`: The number of instances of a given rule in the branch must be `>=` some value.
- `NUM_GIVEN_RULE_MAXIMUM`: The number of instances of a given rule in the branch must be `<=` some value.
- `NUM_GIVEN_RULE_EQUALS` : The number of instances of a given rule in the branch must `=` some value.
- `BRANCH_IS_NON_RECURSIVE`: The branch chosen from this rule must not contain a reference to the 
- `BRANCH_EQUALS`: The branch chosen from the rule must match the given branch.
- `BRANCH_IN`: The branch chosen from the rule must be one of the given rules. 

When we want to write a parameterized gate like `Ry`, the constraint below will be activated:
```C++
Constraint(Common::gate_application_kind, BRANCH_EQUALS, {Common::float_literals, Common::qubit_list})
```

given the rule is defined as:
```
gate_application_kind = 
    LPAREN qubit_list RPAREN 
    | LPAREN float_literals COMMA qubit_list RPAREN
    ;
```