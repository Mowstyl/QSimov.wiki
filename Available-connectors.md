The QSimov library currently supports simulating with its own system, but some connectors may be added in the future.

## doki:
* Description: The [Doki](https://github.com/Mowstyl/Doki) simulator, written for QSimov
* Arguments:
  * random_generator: Function that returns a random number in [0.0, 1.0) to use when measuring. Defaults to numpy.random.rand
  * num_threads: Number of threads to use. Defaults to -1 (all threads available to OpenMP)
  * use_system: Whether to use QSystem or not (QRegistry) when executing a circuit. Defaults to True
  * return_struct: Whether to return the resultant QStructure after applying the circuit or not. Defaults to False
  * core: Which Doki version to use ("CPU", "GPU" or "MPI"). Defaults to "CPU" (the only one available in Doki 1.3.2)
