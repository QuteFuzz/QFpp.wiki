Currently, there's support for Qiskit and Pytket circuit generation without loops. The enum `Rule_hash` defined [here](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/include/utils.h) shows the grammar rules that the AST builder uses. These rules must be used to define constructs in the front-end. For instance, defining types of gate applications must be done with the rule `gate_application`, where differences in syntax and structure are defined in the grammar:

From [`qiskit.bnf`](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/examples/qiskit.bnf)
```
gate_application = 
    circuit_name DOT gate_name gate_application_kind
    | circuit_name ".append(" subroutine ",[" qubit_list "])" 
    ;
```

From [`pytket.bnf`](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/examples/pytket.bnf)
```
gate_application = 
    circuit_name DOT gate_name gate_application_kind
    | circuit_name ".add_gate(" subroutine ",[" qubit_list "])"  
    ;
```

These grammars do not define all the features supported by each language, but we have plans to gradually add support for generation of new features. 

Commonly used tokens are defined in [`tokens.bnf`](https://github.com/QuteFuzz/QuteFuzz2.0/blob/main/examples/tokens.bnf) which is parsed first, and appended to all other grammar definitions.