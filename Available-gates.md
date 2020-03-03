# Available gates

The QSimov library lets you use a wide set of quantum gates, with aliases to let you use the same gate with different names. This helps people that may have learned quantum computing from other sources.

## X Gate:
* Description: The Pauli X gate, rotates 𝜋 radians around the X axis. Bit-flip
* Aliases:
  * X
  * Not
* No parameters
* Matrix

| 0 | 1 |
|:-:|:-:|
| 1 | 0 |

## Y Gate:
* Description: The Pauli Y gate, rotates 𝜋 radians around the Y axis
* Aliases:
  * Y
* No parameters
* Matrix

| 0 | -i |
|:-:|:--:|
| i |  0 |

## Z Gate:
* Description: The Pauli Z gate, rotates 𝜋 radians around the Z axis
* Aliases:
  * Z
* No parameters
* Matrix

| 1 |  0 |
|:-:|:--:|
| 0 | -1 |

## H Gate:
* Description: Hadamard gate
* Aliases:
  * H
* No parameters
* Matrix

| 1/√2 |  1/√2 |
|:----:|:-----:|
| 1/√2 | -1/√2 |

## √Not Gate:
* Description: Square root of the X gate. Applying it twice leads to the same result as applying the X gate
* Aliases:
  * sqrtnot
  * sqrtx
  * v
* No parameters
* Matrix

| 0.5 + 0.5i | 0.5 - 0.5i |
|:----------:|:----------:|
| 0.5 - 0.5i | 0.5 + 0.5i |