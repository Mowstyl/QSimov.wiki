The most basic data structures available in _QSimov_ are _QRegistry_ and _QSystem_. They are only available for simulators following _Doki_'s API.
Both of them inherit from the _QStructure_ abstract class, and they provide access to almost the same functionality.

The main difference between _QRegistry_ and _QSystem_ is that the first considers all qubits to be potentially entangled (exponential memory cost), while the latter considers them unentangled until after using multiple-qubit gates that can potentially entangle them (from linear up to exponential memory cost).

A list of the available constructor and methods when using a _QStructure_ is written here:
# Constructor
* QStructure(Integer num_qubits, Module doki=None, Boolean verbose=False)
  * num_qubits: Number of qubits available in this structure. Can't be changed
  * doki (optional): Python module following _Doki_'s API to use. None -> import doki. Defaults to None
  * verbose (optional): Whether to enable Doki's debug messages or not. Defaults to False

You cannot directly instantiate a QStructure!

Usage samples:
* QRegistry(3)  # This creates a QRegistry with 3 available qubits
* QSystem(1000) # This creates a QSystem with 1000 available qubits


# Common methods
* Integer get_num_qubits()
  * return -> Number of qubits available in the quantum system
* String toString()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * return -> String representation of the state vector
* List<Bit> measure(List<Bit> msk, Boolean remove)  # MODIFIES THE REGISTRY, IRREVERSIBLE
  * msk: List of n bits, with n = number of qubits in the registry, where 0 means do nothing and 1 means measure that qubit
  * remove (optional): Default = false. Whether or not to remove the measured qubits from the QRegistry after measuring it. Useful to save space
  * return -> List with the result of the measurement of the qubits masked with a 1, in order.
* QStructure apply_gate(QuantumGate gate, List<Integer> targets=None, Set<Integer> controls=None, Set<Integer> anticontrols=None, Integer num_threads=-1)
  * gate: can be a String or a QGate. The gate to be applied to the specified qubit
  * targets (optional): The id or a list of ids of the qubits the gate will be applied to (on multiple qubit gates the order in which they appear may alter the results). Defaults to None -> Uses the less significant qubits available
  * controls (optional): The id or a set of ids of the qubits that will be used as controls when applying the gate. Classically speaking, the gate will be applied to the targets iff all the control bits have a value of 1. Defaults to None -> No control qubits
  * anticontrols (optional): The id or a set of ids of the qubits that will be used as anti-controls when applying the gate. Classically speaking, the gate will be applied to the targets iff all the anti-control bits have a value of 0. Defaults to None -> No control qubits
  * num_threads: Number of threads to use (>= 1) or -1 (let OpenMP decide). Defaults to -1
* NumpyArray<Complex> getState()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * return -> List of complex numbers, the state vector of the registry
* Boolean setState(Iterable<Complex> newState, Integer nqubits)  # MODIFIES THE REGISTRY, IRREVERSIBLE. SHOULDN'T BE USED FOR OTHER THAN DEBUG PURPOSES
  * newState: an Iterable (list, set, etc) of 2^nqubits complex numbers. The new state of the registry
  * nqubits: the number of qubits in the new state vector. QSimov doesn't check for size errors, so the user has to be sure that the new state is truly of size 2^nqubits
  * return -> Boolean stating if the state could be set to the one provided
* FunctionalMatrix densityMatrix()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * return -> The density matrix of the CURRENT state vector, in the form of a functional matrix. If you delete or modify the registry in any way after getting the density matrix, it might have corrupted values or even throw an exception
* FunctionalMatrix reducedDensityMatrix(Integer elem)  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * elem: The id of the qubit to trace out from the system
  * return -> The reduce density matrix of the CURRENT state vector after tracing out the specified element, in the form of a functional matrix. If you delete or modify the registry in any way after getting the reduced density matrix, it might have corrupted values or even throw an exception
* Real reducedTrace(Integer elem)  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * elem: The id of the qubit to trace out from the system
  * return -> A real number with the trace of the reduced density matrix of the CURRENT state vector after tracing out the specified element
* Real vnEntropy(Number base)  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * base (optional): Default = 2. The base to use when calculating logarithms. The string "e" can be used to specify that base
  * return -> A real number with the Von Neumann entropy of the system
* Real[2] blochCoords()  # ONLY WITH 1 QUBIT REGISTRIES
  * return -> Two real numbers, the coordinates of this qubit in the Bloch Sphere. If there are more than 1 qubit in this registry, None will be returned
* Real[3] hopfCoords()  # ONLY WITH 1 QUBIT REGISTRIES
  * return -> Three real numbers, the coordinates of this qubit in the Hoph 3-Sphere. If there are more than 1 qubit in this registry, None will be returned
* NumpyArray<Complex> bra()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * return -> A vector with the Bra of the state vector
* NumpyArray<Complex> ket()  # DO NOT USE FOR OTHER THAN DEBUG PURPOSES WITH TINY REGISTRIES
  * return -> A column vector with the Ket of the state vector
* Real prob(Integer x)
  * x: The number we want to get the odds
  * return -> The probability of getting x when measuring all of the qubits in the registry