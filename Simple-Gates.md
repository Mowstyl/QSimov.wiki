The class SimpleGate lets the user create and use quantum gates with a custom matrix.

In order to create a new SimpleGate you have to call the next function:
* void add_gate(String name, Function funct, Integer min_args, Integer max_args, Boolean has_invert_arg=False,
                Boolean is_own_inverse=False, List\<String\> aliases=[ ], Boolean overwrite=False)
  * name: The name of the gate. It has to be unique (there can't be more than one gate with the same name)
  * funct: Function that receives between min_args and max_args arguments and returns the matrix representing this gate
  * min_args: Minimum number of arguments the funct function needs to work
  * max_args: Maximum number of arguments the funct function needs to work
  * has_invert_arg (optional): Whether the funct function has an argument that makes it return the inverse of the gate as its last argument or not. Defaults to False
  * is_own_inverse (optional): Whether the gate is its own inverse (like the Pauli gates and the Hadamard gate). Defaults to false
  * aliases (optional): List containing other names the user may use to apply this gate (like ["X", "NOT"] for the "PauliX" gate). They have to be unique. Defaults to [ ] -> no aliases, it can only be used by its name
  * overwrite (optional): Whether to overwrite the data of a gate with the same name and/or the information pointed by an alias or not. Defaults to False

After adding a new gate you may use its name/aliases as a valid string when applying/adding a gate to a QStructure or a QDesign.
In order to get a SimpleGate that has already been defined one may use
* SimpleGate(String gate_string)
  * gate_string: A valid gate_string. They start with the name/alias of the gate. If they have any arguments other than the invert argument, the name/alias is followed by parentheses with the required arguments separated by commas between them (like a function call). "e" and "pi" are valid arguments and will be changed to the value of numpy.e and numpy.pi respectively before calling the SimpleGate funct defined in add_gate. The gate_string may end with "-1", meaning you want the inverse of the specified gate

# Methods
* DokiGate get_doki_gate()
  * return: A reference to the Doki gate used when applying this SimpleGate when using Doki simulator
* NumpyArray get_matrix()
  * return: A numpy array containing the matrix that represents this gate
* Integer get_num_qubits()
  * return: The number of qubits affected by this gate
* SimpleGate invert()
  * return: A SimpleGate that is the inverse of this gate
