## Welcome to the QuteFuzz wiki!

These are docs written to aid development, as well as to give users an insight into how the tool works. We hope that in the long run, users can add support for their front-ends by reading the docs.

### Overview

This repo is a re-write of the [first version](https://github.com/QuteFuzz/QuteFuzz) which was built in 10 weeks as by [Ilan](https://ilaniwumbwe.github.io/Portfolio/) and [Benny](https://github.com/Bennybenassius), under the supervision of [Dr John Wickerson](https://johnwickerson.github.io/). We found various bugs in quantum compilers and simulators provided by Qiskit, Cirq and Pytket, and presented our work at [PlanQC 2025](https://popl25.sigplan.org/details/planqc-2025-papers/12/QuteFuzz-Fuzzing-quantum-compilers-using-randomly-generated-circuits-with-control-fl). 

We wanted to improve upon that work, focusing on scalability and better circuit generation techniques. We tackle these problems by making it possible to define the structure of the circuit in a BNF-style grammar, which is parsed, then used to build an AST. Gate applications in the AST are guided by a Qubit Interaction Graph (QIG), from which heuristics are calculated and used as a proxy for generating circuits that stress-test the compiler.