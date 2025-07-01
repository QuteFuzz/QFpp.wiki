We define a QIG to represent qubit interactions in the circiuts generated in a graph, where nodes are qubits and weighted edges are entanglements between qubits. 

When writing a gate or a subroutine that uses more than 1 qubit, QuteFuzz will go through all possible combinations of entanglements, add each one to the QIG, and pick the one with the highest score. The score is based off of graph theoretic heuristics, which we think are a proxy for interesting circuits. 

```C++

/// @brief Average shortest path of the graph
/// @return 
int Graph::ASP(){

    int sum = 0;

    for(int i = 0; i < vertices; i++){
        sum += vector_sum(shortest_distances[i]);
    }

    return sum / num_pairs;
}

/// @brief Longest shortest path in the graph
/// @return 
int Graph::diameter(){

    int longest_path = 0;

    for(int i = 0; i < vertices; i++){
        longest_path = std::max(longest_path, vector_max(shortest_distances[i]));
    }

    return longest_path;
}


int Graph::score(){
    shortest_distance_between_all_pairs();
    return ASP() / diameter();
}
```

The snippet above shows a simple scoring function, which maximizes `ASP` while minimizing `diameter`. We plan to improve upon this by adding more heuristics, after which we will think about creating a feedback loop to the compiler, telling the fuzzer how well the generated circuits tested it, and using that information to learn scoring function.

When you run the tool, it outputs QIGs for the main circuit, as well as for any generated subroutines.

Given a circuit like
```py
main_circ = Circuit()
qreg0 = main_circ.add_q_register("qreg0",2)
qreg1 = main_circ.add_q_register("qreg1",1)
qreg2 = main_circ.add_q_register("qreg2",1)

main_circ.add_gate(sub0,[qreg0[0], qreg0[1], qreg1[0]])
main_circ.X(qreg1[0])
main_circ.U1(0.270360,qreg1[0])
main_circ.add_gate(sub0,[qreg0[0], qreg0[1], qreg2[0]])
main_circ.Y(qreg0[1])
main_circ.Z(qreg0[0])
main_circ.Rx(0.407604,qreg1[0])
main_circ.X(qreg1[0])
main_circ.add_gate(sub0,[qreg0[0], qreg0[1], qreg1[0]])
main_circ.add_gate(sub0,[qreg0[0], qreg0[1], qreg1[0]])
```

The QIG looks like

![image](https://github.com/user-attachments/assets/fc033d80-c772-4008-ae21-0eb0faeab918)


