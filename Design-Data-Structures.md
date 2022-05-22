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
* void add_operation(QuantumGate gate, List\<Integer\> targets=None, List\<Integer\> c_targets=None, List\<Integer\> outputs=None,
                     Set\<Integer\> controls=None, Set\<Integer\> anticontrols=None,
                     Set\<Integer\> c_controls=None, Set\<Integer\> c_anticontrols=None)
  * Adada