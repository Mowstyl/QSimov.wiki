QSimov provides two data structures that let you define complex gates and circuits, both inheriting methods from QDesign abstract class.

On the one hand, QGate lets you define gates composed of other smaller quantum gates. They have to be reversible, therefore not allowing measurements.
On the other hand, QCircuit lets you define circuits composed of quantum gates, measurements and barriers (only used when automatically optimizing circuits).

# Constructors
* QGate(Integer num_qubits, Integer num_bits, String name)
  * num_qubits: maximum number of qubits affected by the gate
  * num_bits: maximum number of classical bits affected by the gate
  * name: name of the gate, used for printing purposes
* QCircuit(Integer num_qubits, Integer num_bits, String name, List\<Bit\> ancilla=None)
  * num_qubits: maximum number of qubits affected by the gate
  * num_bits: maximum number of classical bits affected by the gate
  * name: name of the gate, used for printing purposes
  * ancilla (optional): a list of n 0s and 1s. These are the initial values for the n most significant qubits used in the circuits, sorted from least to most significant. The remaining qubits would be initialized to 0. Defaults to None -> all qubits will be initialized to 0

# Common methods
* Integer get_num_qubits()
  * return -> Number of qubits used in this QDesign
* Integer get_num_bits()
  * return -> Number of classical bits used in this QDesign
* void add_operation(QuantumGate gate, List\<Integer\> targets=None, List\<Integer\> c_targets=None, List\<Integer\> outputs=None,
                     Set\<Integer\> controls=None, Set\<Integer\> anticontrols=None,
                     Set\<Integer\> c_controls=None, Set\<Integer\> c_anticontrols=None)
  * gate: can be a String, a SimpleGate or a QGate. The gate/measurement is to be applied to the specified qubits. To apply a measurement, "MEASURE" has to be used. To add a barrier, specify "BARRIER" and leave the rest of the arguments empty
  * targets (optional): The id or a list of ids of the qubits the gate will be applied to (on multiple qubit gates the order in which they appear may alter the results). Defaults to None -> Uses the less significant qubits available
  * c_targets (optional): The id or a list of ids of bits of the classical registry the gate will use (on multiple qubit gates the order in which they appear may alter the results). Defaults to None -> Uses the less significant bits available
  * outputs (optional): The id or a list of ids of bits of the classical registry the measurement will output the results into (on multiple qubit measurements the order in which they appear may alter the results). Has to be None for gates, mandatory for measurements. Defaults to None -> Uses the less significant bits available
  * controls (optional): The id or a set of ids of the qubits that will be used as controls when applying the gate. Classically speaking, the gate will be applied to the targets iff all the control bits have a value of 1. Measurements can't use controls. Defaults to None -> No control qubits
  * anticontrols (optional): The id or a set of ids of the qubits that will be used as anti-controls when applying the gate. Classically speaking, the gate will be applied to the targets iff all the anti-control bits have a value of 0. Measurements can't use anti-controls. Defaults to None -> No anticontrol qubits
  * c_controls (optional): The id or a set of ids of the bits of the classical registry that will be used as controls when applying the gate/measurement. Classically speaking, the operation will be applied to the targets iff all the control bits have a value of 1. Defaults to None -> No control bits
  * c_anticontrols (optional): The id or a set of ids of the bits of the classical registry that will be used as anti-controls when applying the gate/measurement. Classically speaking, the operation will be applied to the targets iff all the anti-control bits have a value of 0. Defaults to None -> No anticontrol bits
* List\<Dictionary\> get_operations()
  * return -> List of python dictionaries containing the information of each operation that will be applied when using this QDesign, in the order in which they will be used
* draw
  * Unimplemented. It will return a drawing of the QDesign in SVG formatting.

# QGate
* QGate invert()
  * return -> A QGate that is the inverse of the current QGate
* QGate dagger() -> Alias for invert
