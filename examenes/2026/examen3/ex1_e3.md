---
tags: [espacios-vectoriales, matrices-pauli, producto-interno, hilbert-schmidt]
subject: IF3602 Métodos Matemáticos para Física e Ingeniería I
---

Las *matrices de Pauli* describen el espín de un electrón y estructuran el espacio en el que viven los estados y los observables de un cúbit:
$$\sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix},
\qquad
\sigma_y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix},
\qquad
\sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}.$$
Denótese $\mathcal{H}_2$ al conjunto de todas las **matrices hermíticas** $2\times2$, dotado del **producto interno** (de Hilbert-Schmidt)
$$\langle A, B\rangle = \text{tr}(A^\dagger B) = \sum_{i,j} a_{ij}^*\, b_{ij}.$$

Puede usar, sin demostrarlas, las relaciones
$$\langle I, \sigma_i\rangle = 0,
\qquad
\langle\sigma_i, \sigma_j\rangle = 2\,\delta_{ij},
\qquad i, j = x, y, z.$$

- **(a) [10 puntos]** Escriba el observable
$$A = \begin{pmatrix} 1 & -i \\ i & 2 \end{pmatrix}$$
como **combinación lineal** de $\{I, \sigma_x, \sigma_y, \sigma_z\}$, es decir, halle las componentes $(\alpha, \beta, \gamma, \delta)$ en esta base.
- **(b) [10 puntos]** Calcule la **norma** $\|A\|$ del observable.
- **(c) [15 puntos]** Calcule el producto interno $\langle A, B\rangle$, con $B = \sigma_y + 2\sigma_z$, y el **"ángulo"** entre $A$ y $B$, recordando que
$$\cos\theta = \frac{\langle A, B\rangle}{\|A\|\,\|B\|}.$$

