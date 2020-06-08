A high level data structure that represents a condition "if _condition_ then _ifcase_ else _elcase_". Used in measurements.

# Constructors
* Condition(List cond, Condition/QCircuit/QGate ifcase, Condition/QCircuit/QGate elcase, Integer typeif, Integer typeel)
  * cond: The list of expected measurements. If all of them matches the real measurements, the ifcase will be executed. If the condition is not met, the elcase will be executed. The list is composed by 0s, 1s and Nones, where a 0 in position i means that you expect the qubit i to be a 0, a 1 means that you expect a 1 and a None means the condition will ignore that qubit.
  * ifcase: The thing to execute when the condition is met. It can be another Condition, a QCircuit that works with the quantum system of the current one or a QGate to apply to the quantum system. Can also be None.
  * elcase: The thing to execute when the condition is not met. Can be None.
  * typeif: an integer specifying the type of input the program should expect when working with ifcase.
    * -1 -> ifcase would be treated as if it is None. Nothing will be done.
    * 0 -> ifcase is another condition
    * 1 -> ifcase is a Quantum Gate
    * 2 -> ifcase is a QCircuit
  * typeel: an integer specifying the type of input the program should expect when working with elcase. Same codes as in typeif.