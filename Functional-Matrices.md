The class FunctionalMatrix encapsulates a C Data Type from Doki that represents a matrix. Functional Matrices can be accessed like a numpy array ([row,column] notation).

# Operators
Uppercase letters denote Functional Matrices, while lowercase operands denote scalars.
* A + B, matrix addition
* A - B, matrix substraction
* A \* B, entity-wise product
* A \* s or s \* A, scalar product
* A / s, division by scalar
* A @ B, matrix product
* A ^ B, kronecker product

# Attributes
* shape: Read-only. Tuple (number of rows, number of columns)

# Methods
* FunctionalMatrix transpose()
  * return -> A new functional matrix, the transpose of the original
* FunctionalMatrix dagger()
  * return -> A new functional matrix, the conjugate transpose (hermitian transpose) of the original
* Complex trace()
  * return -> sum of the elements of the main diagonal of the matrix. Only works with square matrices
* FunctionalMatrix partial_trace(Integer elem)
  * return -> A new functional matrix, the partial trace of the original matrix after tracing out the element with id _elem_ from the system it represents
