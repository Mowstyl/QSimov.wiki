# Available connectors

The QSimov library currently supports simulating with its own system, but some connectors may be added in the future.

## local:
* Description: The QSimov simulator
* Arguments:
  * useSystem: Whether to use QSystem or not (QRegistry) when executing a circuit
* Execution result:
  * List of tuples with (QRegistry/QSystem, List<Measurement result>), where the QRegistry/QSystem is the quantum system after applying all the gates/measurements, and the list of measurement results contains the result of all the measurements performed. Each iteration generates one tuple. If only one iteration is performed, only the tuple will be returned instead of a list with one element