# Overview

Differential testing in QuteFuzz's testing is performed by a single python library file called `lib.py`. This file contains all the testing procedures needed to perform on the generated quantum circuits/programs. There are a few conventions to adhere to if new testing functions need to be added, and built-in methods in a base class help to streamline some repeated processes like KS-tests, shot count formatting and plotting.

## Testing Classes

All quantum software stacks need a respsective class in `lib.py` that contains member functions that carry out differential testing on the random programs generated. QuteFuzz relies on the generated programs to have the testing library imported, the testing class instantiated and a specific testing method called.

In the grammar, a rule that is used by convention will be the `compiler call` rule. An example is shown below from the Guppy grammar file:

```
# Invoke guppyTesting class
compiler_call = "gt = guppyTesting()" NEWLINE testing_method;

# Call specific testing method and give the function call the required arguments
testing_method = "gt.ks_diff_test(main_circuit" COMMA circuit_id RPAREN NEWLINE;
```

In `lib.py`, the different tests can then be defined as member functions of a child class to the `Base` class:

```python
class guppyTesting(Base):
    def __init__(self):
        super().__init__()

    def ks_diff_test(self, circuit : Any, circuit_number : int) -> None:
        ...
        ...
        # Define test procedures
```

Typically, there should at least be one testing method defined, which is usually named `ks_diff_test()`. These tests would be applicable to Quantum Software Stacks whereby there is an optimisation stage that contains multiple optimisation levels, for which differential testing can then be easily done by comparing the uncompiled and therefore unoptimised circuit with every other optimisation level using KS-test. 

Alternative tests can also be done if conversion methods are available on the circuit object, for example pyTket can be converted to Qiskit and be run on AerBackend, or be run on PHIR directly.

## Base Class and helper functions

There are a variety of base class functionalities that should be leveraged if new language testing functions are added:

### `preprocess_counts`

Input: `Counter[Tuple[str, ...], int]`

Output: `Counter[int, int]`

This is a cruicial method that helps to convert typical shot-based output into a consistent format that can be converted to histograms. It does this by converting typical shot output result tags that are in bitstrings like `1111` to its decimal counterpart `16`. This is made based on typical shot output results found in Cirq, Qiskit and pyTket but alternative conversion methods can be created if the input format is different for a new language.

### `ks-test`

Input: `counts1: Counter[int, int], counts2: Counter[int, int], total_shots: int`

Output: `float`

This is the main testing functionality that enables differential testing. It takes in two counters consistent with the output type of `preprocess_counts()` and a specific number of shots that is expected from both counters, which should **always be the same**. The function then performs ks-test using scipy library and gives a `float` results that ranges from `0` to `1`, with `1` being that the two counters are identical, and `0` being that they are completely different.

Values usually range between `1.0` to `0.05`, with lower values being rarer. Testing fuctions are set to take `0.05` as the threshold value to flag a particular circuit as interesting.

### `compare_statevectors`

Input: `sv1 : NDArray[np.complex128], sv2 : NDArray[np.complex128], precision: int = 6`

Output: `float`

This is a function that compares the statevector outputs of any statevector simulator of the compiled circuit. This is the alternative to ks-test if it is available, and it works by checking if the dot product of the statevectors give a value of 1, indicating equivalence up to a global phase of the circuit unitary.

### `save_interesting_circuit`

Input: `circuit_number: int, interesting_dir: pathlib.Path`

Output: `None`

This is a function that simply saves a circuit marked as interesting into a separate directory `interesting_dir` where the file will be named `circuit_XXX.py` where XXX is the circuit number. 

### `plot_histogram`

Input: `res : Counter[int, int], title : str, compilation_level : int, circuit_number : int = 0`

Output: `None`

This is the plotting function, whereby shot-based simulations can be saved to the same directory as the tested quantum program under a `plots` directory. The histogram can have a unique title, stating its compilation level (if it has one). This is usually for looking at interesting circuits and comparing the difference in the shot-based output to find discrepancies.