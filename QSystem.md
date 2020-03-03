A low level data structure, almost as low as the QRegistry, but with some time/space saving features.

# Constructors
* QSystem(Integer nqbits)
  * nqbits: Number of qubits available in this system. Can't be changed

# Methods
* List<Integer> getRegSize()
  * return -> Number of complex numbers in each QRegistry contained in the QSystem
* Integer getSize()
  * return -> Number of complex numbers in the state vectors of the system
* Integer getRegNQubits()
  * return -> Number of QuBits in each QRegistry contained in the QSystem
* Integer getNQubits()
  * return -> Number of QuBits available in the system
* String toString()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH NOT VERY ENTANGLED SYSTEMS
  * return -> String representation of the state vectors
* List<Bit> measure(List<Bit> msk, Boolean remove)  # MODIFIES THE SYSTEM, IRREVERSIBLE
  * msk: List of n bits, with n = number of qubits in the system, where 0 means do nothing and 1 means measure that qubit
  * remove (optional): Default = false. Whether or not to remove the measured QuBits from the QSystem after measuring it. Not as useful to save space as its QRegistry counterpart, since it's already very optimized
  * return -> List with the result of the measurement of the QuBits masked with a 1, in order.
* Void applyGate(QuantumGate gate, Integer qubit, Iterable<Integer> control, Iterable<Integer> anticontrol)  # MODIFIES THE REGISTRY
  * gate: can be a String or a QGate. The gate to be applied to the specified QuBit
  * qubit (optional): Default = 0. The id of the less significative QuBit the gate will be applied to (no doubt when using 1 QuBit gates)
  * control (optional): Default = None. The id or an iterable (list, set, etc) of ids of the QuBits that are going to be used as controls when applying the gate. You can't use any of the target QuBits as control, or using a control as anticontrol. Classically speaking, a control applies the operation to the target when it has a value of 1
  * anticontrol (optional): Default = None. The id or an iterable (list, set, etc) of ids of the QuBits that are going to be used as anticontrols when applying the gate. You can't use any of the target QuBits as anticontrol, or using a control as anticontrol. Classically speaking, an anticontrol applies the operation to the target when it has a value of 0
* Void applyGate(QuantumGate gate1, QuantumGate gate2, ..., QuantumGate gateN)
  * gate1, ..., gateN: The gate to apply to each QuBit of the system
* Real[2] blochCoords()
  * return -> A list with the Bloch coordinates of each 1 QuBit registry in the system
* Real[3] hopfCoords()  # ONLY WITH 1 QUBIT REGISTRIES
  * return -> A list with the Hopf coordinates of each 1 QuBit registry in the system
* NumpyArray<Complex> getState()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY SYSTEMS
  * return -> The full state vector of the system