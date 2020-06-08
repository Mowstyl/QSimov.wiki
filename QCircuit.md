A high level data structure that represents a circuit composed by gates and measurements.

# Constructors
* QGate(String name, Integer size, List ancilla)
  * name (optional): Default = "UNNAMED". The name of the circuit. Has no effect in computation
  * size (optional): Default = None. The number of qubits used in this circuit. If None, the size will be calculated after adding the first list of gates
  * ancilla (optional): Default = []. List containing the value of the ancilla qubits used in this circuit
# Methods
* Void addLine(QuantumGate/Tuple gate1, QuantumGate/Tuple gate2, ..., QuantumGate/Tuple gateN)
  * gate1, ..., gateN: The gate to apply to each QuBit of the system AT THE SAME TIME (overlapping gates aren't allowed, if you manage to bypass the checks please report it) IN PARALLEL. Each subsequent call to addLine will add the gates/measurements AFTER the previous ones
* Void addLine(Measure m)
  * m: The measurement to be performed