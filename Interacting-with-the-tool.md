See `README.md` for build instructions. This takes you through the commands provided to use the tool.

`<grammar> <entry_point>`
- sets the grammar and an entry-point into the grammar. If the rule has been defined with scope, you can use comma-separated letters `E`, `I`, `O` to denote external, internal or owned scope.n r
- Certain rules require other rules to have been reached in order for their nodes to be generated with meaningful values. For example, `qubit_def` requires `qubit_defs` to have been seen in order for a set of definitions to be created. Nonetheless, you can still use `qubit_def` as an entry point, it will just return a dummy node. 

```sh
> pytket qubit_def,E
> 
[INFO] Picking branch for qubit_def [scope flag (OWD INT EXT): 001] while satisfying constraint no constraint
[INFO] Picking branch for singular_qubit_def [scope flag (OWD INT EXT): 001] while satisfying constraint no constraint
[INFO] qubit_def_name [scope flag (OWD INT EXT): 001] is an empty rule
[INFO] qubit_def_name [scope flag (OWD INT EXT): 001] is an empty rule
[INFO] circuit_name [scope flag (OWD INT EXT): 001] is an empty rule
[INFO] qubit_def_name [scope flag (OWD INT EXT): 001] is an empty rule
=========================================
                DAG INFO                 
=========================================
N_NODES (all nodes are Qubit_ops): 0
N_SUBROUTINES: 0

[INFO] Dag score: 0
[INFO] Program written to ../outputs/circuit0/circuit.py
> quit
```
*Notice the `,E`* because pytket defines `qubit_defs` under `EXTERNAL` scope

The `.py` file has
```py
dummy = Qubit("dummy",0)
.add_qubit(dummy)
```
- Pressing enter generates the AST and renders the python file. You can generate n programs like so
```
> pytket program
> 2
```
then pressing enter

- `run_tests` runs differential testing on programs
- `plot` shows plots probability distribution of results in output folder
- `print` prints the grammar data structure
- `print_tokens` prints the tokens of the `.qf` file
- `verbose` shows the python commands being run when testing
- `quit` quits the program