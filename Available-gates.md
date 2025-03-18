The QSimov library lets you use a wide set of quantum gates, with aliases to allow you to use the same gate with different names. This helps people who may have learned quantum computing from other sources.

The parameters are shown in order, so when using for example the $U$ gate, it will be written like $U\left(\theta, \varphi, \lambda\right)$, changing $\theta$, $\varphi$ and $\lambda$ with the desired angles in radians.

## X Gate:
* Description: the Pauli X gate, rotates $\pi$ radians around the X axis. Bit-flip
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
* Description: the Pauli Y gate, rotates $\pi$ radians around the Y axis
* No parameters

$$
Y =
\begin{pmatrix}
    0 & e^{-i\frac{\pi}{2}} \\
    e^{i\frac{\pi}{2}} & 0
\end{pmatrix}
$$

* Aliases:
  * Y

## Z Gate:
* Description: the Pauli Z gate, rotates $\pi$ radians around the Z axis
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
* Description: the Hadamard gate, which rotates $pi$ radians around the $X + Z$ axis. Changes from computational basis to Hadamard basis and vice-versa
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
* Description: the square root of the X gate, also known as $X^{\frac{1}{2}}$. Applying it twice leads to the same result as applying the X-gate
* No parameters

$$
\sqrt{X} = \frac{\sqrt{2}}{2}
\begin{pmatrix}
    e^{i\frac{\pi}{4}} & e^{-i\frac{\pi}{4}} \\
    e^{-i\frac{\pi}{4}} & e^{i\frac{\pi}{4}}
\end{pmatrix}
$$

* Aliases:
  * sqrtnot
  * sqrtx
  * v

## Phase-Shift Gate:
* Description: a family of single-qubit gates that leave the basis state $\left\vert 0 \right\rangle$ unchanged and map $\left\vert 1 \right\rangle$ to $e^{i\varphi} \left\vert 1 \right\rangle$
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
* Description: a family of single-qubit gates that rotate $\varphi$ radians around the X-axis
* Parameters:
  * $\varphi$: the angle

$$
R_X\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\frac{\varphi}{2}\right)} & \sin{\left(\frac{\varphi}{2}\right)} \cdot e^{-i\frac{\pi}{2}} \\
    \sin{\left(\frac{\varphi}{2}\right)} \cdot e^{-i\frac{\pi}{2}} & \cos{\left(\frac{\varphi}{2}\right)}
\end{pmatrix}
$$

* Aliases:
  * Rx

## $R_Y$ Gate:
* Description: a family of single-qubit gates that rotate $\varphi$ radians around the Y-axis
* Parameters:
  * $\varphi$: the angle

$$
R_Y\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\frac{\varphi}{2}\right)} & -\sin{\left(\frac{\varphi}{2}\right)} \\
    \sin{\left(\frac{\varphi}{2}\right)} & \cos{\left(\frac{\varphi}{2}\right)}
\end{pmatrix}
$$

* Aliases:
  * Ry

## $R_Z$ Gate:
* Description: afamily of single-qubit gates that rotate $\varphi$ radians around Z axis. It is the same as the Phase Shift gate but with a global phase change
* Parameters:
  * $\varphi$: the angle

$$
R_Z\left(\varphi\right) =
\begin{pmatrix}
    e^{-i\frac{\varphi}{2}} & 0 \\
    0 & e^{i\frac{\varphi}{2}}
\end{pmatrix}
$$

* Aliases:
  * Rz

## Root of the Unity gate:
* Description: a family of single-qubit gates used when building the QFT (Quantum Fourier Transform)
* Parameters:
  * $n$: refers to the $n^{th}$ root of the unity

$$
R_{Unity}\left(n\right) =
R\left(\frac{2\pi}{2^n}\right) =
\begin{pmatrix}
    1 & 0 \\
    0 & e^{i\frac{2\pi}{2^n}}
\end{pmatrix}
$$

* Aliases:
  * runity
  * rootphase

## Half-Deutsch Gate:
* Description: a family of single-qubit gates where C-C-HalfDeutsch is the so-called Deutsch gate. Therefore it will probably be used in its double-controlled form
* Parameters:
  * $\varphi$: the angle

$$
HalfDeutsch\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\varphi\right)} \cdot e^{i\frac{\pi}{2}} & \sin{\left(\varphi\right)} \\
    \sin{\left(\varphi\right)} & \cos{\left(\varphi\right)} \cdot e^{i\frac{\pi}{2}}
\end{pmatrix}
$$

* Aliases:
  * d
  * deutsch
  * halfdeutsch
  * partialdeutsch

## U Gate:
* Description: a family of single-qubit gates from which any other single-qubit gate can be obtained
* Parameters:
  * $\theta$: an angle
  * $\varphi$: an angle
  * $\lambda$: an angle

$$
U\left(\theta, \varphi, \lambda\right) =
\begin{pmatrix}
    \cos{\left(\frac{\theta}{2}\right)} & -\sin{\left(\frac{\theta}{2}\right)} \cdot e^{i\lambda} \\
    \sin{\left(\frac{\theta}{2}\right)} \cdot e^{i\varphi} & \cos{\left(\frac{\theta}{2}\right)} \cdot e^{i\left(\varphi + \lambda\right)}
\end{pmatrix}
$$

* Aliases:
  * u
  * u3 (DEPRECATED)

## $U_2$ Gate (DEPRECATED):
* Description: a family of single-qubit gates where $U_2\left(\varphi, \lambda\right) = U\left(\frac{\pi}{2}, \varphi, \lambda\right)$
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
* Description: a family of single-qubit gates with the same effects as the Phase-Shift gate. No observable differences
* Parameters:
  * $\varphi$: an angle

$$U_1\left(\varphi\right) = R\left(\varphi\right)$$

* Aliases:
  * u1

## Swap Gate:
* Description: swaps two qubits (therefore it is a two-qubit gate)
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
* Description: swap that also flips the real and the imaginary parts of the swapped values
* No parameters

$$
iSwap =
\begin{pmatrix}
    1 & 0 & 0 & 0 \\
    0 & 0 & e^{i\frac{\pi}{2}} & 0 \\
    0 & e^{i\frac{\pi}{2}} & 0 & 0 \\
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
    0 & \frac{\sqrt{2}}{2} e^{i\frac{\pi}{4}} & \frac{\sqrt{2}}{2} e^{-i\frac{\pi}{4}} & 0 \\
    0 & \frac{\sqrt{2}}{2} e^{-i\frac{\pi}{4}} & \frac{\sqrt{2}}{2} e^{i\frac{\pi}{4}} & 0 \\
    0 & 0 & 0 & 1
\end{pmatrix}
$$

* Aliases:
  * sqrtswap

## Ising XX coupling gate:
* Description: a 2-qubit gate that is implemented natively in some trapped-ion quantum computers. Mølmer–Sørensen gates
* Parameters:
  * $\varphi$: an angle

$$
R_{XX}\left(\varphi\right) = \frac{\sqrt{2}}{2}
\begin{pmatrix}
    1 & 0 & 0 & e^{i\left(\varphi - \frac{\pi}{2}\right)} \\
    0 & 1 & e^{-i\frac{\pi}{2}} & 0 \\
    0 & e^{-i\frac{\pi}{2}} & 1 & 0 \\
    e^{i\left(\varphi - \frac{\pi}{2}\right)} & 0 & 0 & 1
\end{pmatrix}
$$

* Aliases:
  * xx
  * isingx
  * isingxx

## Ising YY coupling gate:
* Description: a 2-qubit gate that is implemented natively in some trapped-ion quantum computers. Mølmer–Sørensen gates
* Parameters:
  * $\varphi$: an angle

$$
R_{YY}\left(\varphi\right) =
\begin{pmatrix}
    \cos{\left(\varphi\right)} & 0 & 0 & e^{i\frac{\pi}{2}}~\sin{\left(\varphi\right)} \\
    0 & \cos{\left(\varphi\right)} & e^{-i\frac{\pi}{2}}~\sin{\left(\varphi\right)} & 0 \\
    0 & e^{-i\frac{\pi}{2}}~\sin{\left(\varphi\right)} & \cos{\left(\varphi\right)} & 0 \\
    e^{i\frac{\pi}{2}}~\sin{\left(\varphi\right)} & 0 & 0 & \cos{\left(\varphi\right)}
\end{pmatrix}
$$

* Aliases:
  * yy
  * isingy
  * isingyy

## Ising ZZ coupling gate:
* Description: a 2-qubit gate that is implemented natively in some trapped-ion quantum computers
* Parameters:
  * $\varphi$: an angle

$$
R_{ZZ}\left(\varphi\right) =
\begin{pmatrix}
    e^{i\frac{\varphi}{2}} & 0 & 0 & 0 \\
    0 & e^{-i\frac{\varphi}{2}} & 0 & 0 \\
    0 & 0 & e^{-i\frac{\varphi}{2}} & 0 \\
    0 & 0 & 0 & e^{i\frac{\varphi}{2}}
\end{pmatrix}
$$

* Aliases:
  * zz
  * isingz
  * isingzz
