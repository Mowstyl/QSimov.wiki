The most basic data structure available in QSimov is the QRegistry.
If you want to try programming using the lowest level thing available, you can try!
A list of the available methods is written here:

# Constructors
* QRegistry(Integer nqbits)
  * nqbits: Number of qubits available in this registry. Can't be changed

# Methods
* Integer getSize()
  * return -> Number of complex numbers in the state vector of the registry
* Integer getNQubits()
  * return -> Number of QuBits available in the registry
* String toString()
  * return -> String representation of the state vector. DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
* List<Bit> measure(List<Bit> msk, Boolean remove)
  * msk: List of n bits, with n = number of qubits in the registry, where 0 means do nothing and 1 means measure that qubit
  * remove (optional): Default = false. Whether or not to remove the measured QuBits from the QRegistry after measuring it. Useful to save space
  * return -> List with the result of the measurement of the QuBits masked with a 1, in order.
* Void applyGate(QuantumGate gate, Integer qubit, Iterable<Integer> control, Iterable<Integer> anticontrol)
  * gate: can be a String or a QGate. The gate to be applied to the specified QuBit
  * qubit (optional): Default = 0. The id of the less significative QuBit the gate will be applied to (no doubt when using 1 QuBit gates)
  * control (optional): Default = None. The id or an iterable (list, set, etc) of ids of the QuBits that are going to be used as controls when applying the gate. You can't use any of the target QuBits as control, or using a control as anticontrol. Classically speaking, a control applies the operation to the target when it has a value of 1
  * anticontrol (optional): Default = None. The id or an iterable (list, set, etc) of ids of the QuBits that are going to be used as anticontrols when applying the gate. You can't use any of the target QuBits as anticontrol, or using a control as anticontrol. Classically speaking, an anticontrol applies the operation to the target when it has a value of 0
