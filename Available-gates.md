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

## Phase-Shift Gate:
* Description: family of single-qubit gates that leave the basis state | 0 ⟩ unchanged and map | 1 ⟩ to e^(iϕ)| 1 ⟩
* Aliases:
  * r
  * phaseshift
  * phasechange
* Parameters:
  * ϕ: the angle
* Matrix

| 1 |    0   |
|:-:|:------:|
| 0 | e^(iϕ) |

## Rx Gate:
* Description: family of single-qubit gates that rotate ϕ radians around X axis
* Aliases:
  * Rx
* Parameters:
  * ϕ: the angle
* Matrix

|   cos(ϕ/2)  | -i*sin(ϕ/2) |
|:-----------:|:-----------:|
| -i*sin(ϕ/2) |   cos(ϕ/2)  |

## Ry Gate:
* Description: family of single-qubit gates that rotate ϕ radians around Y axis
* Aliases:
  * Ry
* Parameters:
  * ϕ: the angle
* Matrix

| cos(ϕ/2) | -sin(ϕ/2) |
|:--------:|:---------:|
| sin(ϕ/2) |  cos(ϕ/2) |

## Rz Gate:
* Description: family of single-qubit gates that rotate ϕ radians around Z axis. Same as the Phase Shift gate but with a hidden phase change. No observable differences
* Aliases:
  * Rz
* Parameters:
  * ϕ: the angle
* Matrix

| e^(i*-ϕ/2) |     0     |
|:----------:|:---------:|
|      0     | e^(i*ϕ/2) |

## Root of the Unity gate:
* Description: family of single-qubit gates used in the QFT
* Aliases:
  * runity
  * rootphase
* Parameters:
  * n: refers to the nth root of the unity
* Matrix: Phase shift with ϕ = 2𝜋/2^n