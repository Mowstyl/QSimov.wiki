The QSimov library lets you use a wide set of quantum gates, with aliases to let you use the same gate with different names. This helps people that may have learned quantum computing from other sources.

The parameters are shown in order, so when using for example the $U$ gate, it will be written like $U\left(\theta, \varphi, \lambda\right)$, changing $\theta$, $\varphi$ and $\lambda$ with the desired angles in radians.

## X Gate:
* Description: The Pauli X gate, rotates $\pi$ radians around the X axis. Bit-flip
* No parameters

$$
X =
\begin{pmatrix}
    0 & 1 \\
    1 & 0
\end{pmatrix}
$$

* Aliases:
  * X
  * Not

## Y Gate:
* Description: The Pauli Y gate, rotates $\pi$ radians around the Y axis
* No parameters

$$
Y =
\begin{pmatrix}
    0 & -i \\
    i & 0
\end{pmatrix}
$$

* Aliases:
  * Y

## Z Gate:
* Description: The Pauli Z gate, rotates $\pi$ radians around the Z axis
* No parameters

$$
Z =
\begin{pmatrix}
    1 & 0 \\
    0 & -1
\end{pmatrix}
$$

* Aliases:
  * Z

## H Gate:
* Description: Hadamard gate
* No parameters

$$
H = \frac{\sqrt{2}}{2}
\begin{pmatrix}
    1 & 1 \\
    1 & -1
\end{pmatrix}
$$

* Aliases:
  * H

## $\sqrt{X}$ Gate:
* Description: Square root of the X gate. Applying it twice leads to the same result as applying the X gate
* No parameters

$$
\sqrt{X} = \frac{\sqrt{2}}{2}
\begin{pmatrix}
    e^{i\pi/4} & e^{-i\pi/4} \\
    e^{-i\pi/4} & e^{i\pi/4}
\end{pmatrix}
$$

* Aliases:
  * sqrtnot
  * sqrtx
  * v

## Phase-Shift Gate:
* Description: family of single-qubit gates that leave the basis state $\left\vert 0 \right\rangle$ unchanged and map $\left\vert 1 \right\rangle$ to $e^{i\varphi} \left\vert 1 \right\rangle$
* Parameters:
  * $\varphi$: the angle

$$
R\left(\varphi\right) =
\begin{pmatrix}
    1 & 0 \\
    0 & e^{i\varphi}
\end{pmatrix}
$$

* Aliases:
  * r
  * phaseshift
  * phasechange

## $R_X$ Gate:
* Description: family of single-qubit gates that rotate $\varphi$ radians around X axis
* Parameters:
  * $\varphi$: the angle

$$
R_X\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\varphi / 2\right)} & -i \cdot \sin{\left(\varphi / 2\right)} \\
    -i \cdot \sin{\left(\varphi / 2\right)} & \cos{\left(\varphi / 2\right)}
\end{pmatrix}
$$

* Aliases:
  * Rx

## $R_Y$ Gate:
* Description: family of single-qubit gates that rotate $\varphi$ radians around Y axis
* Parameters:
  * $\varphi$: the angle

$$
R_Y\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\varphi / 2\right)} & -\sin{\left(\varphi / 2\right)} \\
    \sin{\left(\varphi / 2\right)} & \cos{\left(\varphi / 2\right)}
\end{pmatrix}
$$

* Aliases:
  * Ry

## $R_Z$ Gate:
* Description: family of single-qubit gates that rotate $\varphi$ radians around Z axis. Same as the Phase Shift gate but with a hidden phase change. No observable differences
* Parameters:
  * $\varphi$: the angle

$$
R_Z\left(\varphi\right) =
\begin{pmatrix}
    e^{-i\varphi/2} & 0 \\
    0 & e^{i\varphi/2}
\end{pmatrix}
$$

* Aliases:
  * Rz

## Root of the Unity gate:
* Description: family of single-qubit gates used in the QFT
* Parameters:
  * $n$: refers to the $n^{th}$ root of the unity

$$
R_{Unity}\left(n\right) = R\left(\frac{2\pi}{2^n}\right)
$$

* Aliases:
  * runity
  * rootphase

## Half-Deutsch Gate:
* Description: family of single-qubit gates where C-C-HalfDeutsch is the so called Deutsch gate. Therefore it will probably be used in its double controlled form
* Parameters:
  * $\varphi$: the angle

$$
HalfDeutsch\left(\varphi\right) =
\begin{pmatrix}
    i \cdot \cos{\left(\varphi\right)} & \sin{\left(\varphi\right)} \\
    \sin{\left(\varphi\right)} & i \cdot \cos{\left(\varphi\right)}
\end{pmatrix}
$$

* Aliases:
  * d
  * deutsch
  * halfdeutsch
  * partialdeutsch

## U Gate:
* Description: family of single-qubit gates from which any other single qubit gate can be obtained
* Parameters:
  * $\theta$: an angle
  * $\varphi$: an angle
  * $\lambda$: an angle

$$
U\left(\theta, \varphi, \lambda\right) =
\begin{pmatrix}
    \cos{\left(\theta / 2\right)} & -e^{i\lambda} \cdot \sin{\left(\theta/2\right)} \\
    e^{i\varphi} \cdot \sin{\left(\theta / 2\right)} & e^{i\left(\varphi + \lambda\right)} \cdot \cos{\left(\theta/2\right)}
\end{pmatrix}
$$

* Aliases:
  * u
  * u3 (DEPRECATED)

## $U_2$ Gate (DEPRECATED):
* Description: family of single-qubit gates where $U_2\left(\varphi, \lambda\right) = U\left(\frac{\pi}{2}, \varphi, \lambda\right)$
* Parameters:
  * $\varphi$: an angle
  * $\lambda$: an angle

$$
U_2\left(\varphi, \lambda\right) = \frac{\sqrt{2}}{2}
\begin{pmatrix}
    1 & -e^{i\lambda} \\
    e^{i\varphi} & e^{i\left(\varphi + \lambda\right)}
\end{pmatrix}
$$

* Aliases:
  * u2

## $U_1$ Gate (DEPRECATED):
* Description: family of single-qubit gates with the same effects as the Phase-Shift gate. No observable differences
* Parameters:
  * $\varphi$: an angle

$$U_1\left(\varphi\right) = R\left(\varphi\right)$$

* Aliases:
  * u1

## Swap Gate:
* Description: swaps two qubits (therefore it is a two qubit gate)
* No parameters

$$
Swap =
\begin{pmatrix}
    1 & 0 & 0 & 0 \\
    0 & 0 & 1 & 0 \\
    0 & 1 & 0 & 0 \\
    0 & 0 & 0 & 1
\end{pmatrix}
$$

* Aliases:
  * swap

## iSwap Gate:
* Description: swap that does something to the imaginary part (therefore it is a two qubit gate)
* No parameters

$$
iSwap =
\begin{pmatrix}
    1 & 0 & 0 & 0 \\
    0 & 0 & i & 0 \\
    0 & i & 0 & 0 \\
    0 & 0 & 0 & 1
\end{pmatrix}
$$

* Aliases:
  * iswap

## $\sqrt{Swap}$ Gate:
* Description: two applications of this gate lead to the same results as applying a Swap
* No parameters

$$
\sqrt{Swap} =
\begin{pmatrix}
    1 & 0 & 0 & 0 \\
    0 & \frac{\sqrt{2}}{2} \cdot e^{i\pi/4} & \frac{\sqrt{2}}{2} \cdot e^{-i\pi/4} & 0 \\
    0 & \frac{\sqrt{2}}{2} \cdot e^{-i\pi/4} & \frac{\sqrt{2}}{2} \cdot e^{i\pi/4} & 0 \\
    0 & 0 & 0 & 1
\end{pmatrix}
$$

* Aliases:
  * sqrtswap

## Ising XX coupling gate:
* Description: 2-qubit gate that is implemented natively in some trapped-ion quantum computers
* Parameters:
  * $\varphi$: an angle

$$
XX\left(\varphi\right) = \frac{\sqrt{2}}{2}
\begin{pmatrix}
    1 & 0 & 0 & e^{i\left(\varphi - \pi/2\right)} \\
    0 & 1 & e^{-i\pi/2} & 0 \\
    0 & e^{-i\pi/2} & 1 & 0 \\
    e^{i\left(\varphi - \pi/2\right)} & 0 & 0 & 1
\end{pmatrix}
$$

* Aliases:
  * xx
  * isingx
  * isingxx

## Ising YY coupling gate:
* Description: 2-qubit gate that is implemented natively in some trapped-ion quantum computers
* Parameters:
  * $\varphi$: an angle

$$
YY\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\varphi\right)} & 0 & 0 & i~\sin{\left(\varphi\right)} \\
    0 & \cos{\left(\varphi\right)} & -i~\sin{\left(\varphi\right)} & 0 \\
    0 & -i~\sin{\left(\varphi\right)} & \cos{\left(\varphi\right)} & 0 \\
    i~\sin{\left(\varphi\right)} & 0 & 0 & \cos{\left(\varphi\right)}
\end{pmatrix}
$$

* Aliases:
  * yy
  * isingy
  * isingyy

## Ising ZZ coupling gate:
* Description: 2-qubit gate that is implemented natively in some trapped-ion quantum computers
* Parameters:
  * $\varphi$: an angle

$$
ZZ\left(\varphi\right) =
\begin{pmatrix}
    e^{i\varphi/2} & 0 & 0 & 0 \\
    0 & e^{-i\varphi/2} & 0 & 0 \\
    0 & 0 & e^{-i\varphi/2} & 0 \\
    0 & 0 & 0 & e^{i\varphi/2}
\end{pmatrix}
$$

* Aliases:
  * zz
  * isingz
  * isingzz
