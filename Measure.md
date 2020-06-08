A high level data structure that represents a measurement.

# Constructors
* Condition(List msk, List<Condition> conds, Boolean remove)
  * msk: List of n bits, with n = number of qubits in the registry, where 0 means do nothing and 1 means measure that qubit
  * conds (optional): Defaults = []. List of conditions to be applied after the measurement
  * remove (optional): Default = false. Whether or not to remove the measured QuBits from the QRegistry after measuring it. Useful to save space