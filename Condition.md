A high level data structure that represents a condition "if _condition_ then _ifcase_ else _elcase_". Used in measurements

# Constructors
* Condition(List cond, Condition/QCircuit/Function ifcase, Condition/QCircuit/Function elcase, Integer typeif, Integer typeel)
  * name (optional): The name of the gate. Has no effect in computation. Defaults to "UNNAMED". Can be specified later.
  * size (optional): The number of qubits affected by the gate. Defaults to None. If None, the size will be calculated after adding the first list of gates.
# Methods
* Void setName(String name)
  * name: New name of the gate.
* Void addLine(QuantumGate/Tuple gate1, QuantumGate/Tuple gate2, ..., QuantumGate/Tuple gateN)
  * gate1, ..., gateN: The gate to apply to each QuBit of the system AT THE SAME TIME (overlapping gates aren't allowed, if you manage to bypass the checks please report it) IN PARALLEL. Each subsequent call to addLine will add the gates AFTER the previous ones.

The gates can be a String with the name of a Quantum Gate (the ones specified in the [Available gates](https://github.com/Mowstyl/QSimov/wiki/Available-gates) section) or a list/tuple with 3 elements: the name of the gate and two Integers, lists of Integers or None. This integer/List of integers is the id of the qubit to be used as control or anticontrol (the second element is the control list, the third being the anticontrol list).

Example: suppose we want a gate that creates an entangled state. First we need to apply a Hadamard gate to one qubit and then a c-not with that qubit as control. This can be done with addLine("H", "None") and addLine("None", ["X", 0, None]) 
* QGate dagger()
  * return -> The Hermitian Transpose of the gate
* QGate invert()
  * return -> Same as dagger()