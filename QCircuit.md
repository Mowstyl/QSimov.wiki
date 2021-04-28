A high level data structure that represents a circuit composed by gates and measurements.

# Constructors
* QCircuit(String name, Integer size, List ancilla)
  * name (optional): Default = "UNNAMED". The name of the circuit. Has no effect in computation
  * size (optional): Default = None. The number of qubits used in this circuit. If None, the size will be calculated after adding the first list of gates
  * ancilla (optional): Default = []. List containing the value of the ancilla qubits used in this circuit
# Methods
* Void addLine(QuantumGate/Tuple gate1, QuantumGate/Tuple gate2, ..., QuantumGate/Tuple gateN)
  * gate1, ..., gateN: The gate to apply to each QuBit of the system AT THE SAME TIME (overlapping gates aren't allowed, if you manage to bypass the checks please report it) IN PARALLEL. Each subsequent call to addLine will add the gates/measurements AFTER the previous ones
* Void addLine(Measure m)
  * m: The measurement to be performed
* ExecResult execute(Integer/Iterable/QRegistry/QSystem qubits, Integer iterations, String qmachine, Dictionary args)
  * qubits: The number of qubits, an iterable containing the value of each qubit (only 0 or 1) or a QRegistry/QSystem
  * iterations: Default = 1. How many times the circuit has to be executed. Can only be used when qubits is a number or an iterable
  * qmachine: Default = None. The name of the connector to use when executing. If None or "local" specified, QSimov will be used to execute the circuit
  * args: Default = {"useSystem": True}. The args to be sent to the connector
  * return -> Whatever the specified connector returns, read the connector documentation to know the details