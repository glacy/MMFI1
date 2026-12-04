---
tags: [matrices-pauli, hamiltoniano, forma-de-bloch, autovalores, cunbit]
subject: IF3602 Métodos Matemáticos para Física e Ingeniería I
---

:::{attention} Identidad útil
El álgebra de las matrices de Pauli, $\sigma_i\sigma_j = \delta_{ij} I + i\epsilon_{ijk}\sigma_k$, implica que para cualquier vector real $\vec{B}$,
$$\left(\vec{B}\cdot\vec{\sigma}\right)^2 = \|\vec{B}\|^2\, I.$$
:::

En unidades con $\hbar = 1$, el Hamiltoniano efectivo de un cúbit en un procesador cuántico es
$$
H = \begin{pmatrix} 2 & 1+i \\ 1-i & 0 \end{pmatrix}.
$$


- **(a) [10 puntos]** Halle los números **reales** $(\alpha, \beta, \gamma, \delta)$ tales que
$$H = \alpha I + \beta\sigma_x + \gamma\sigma_y + \delta\sigma_z,$$
es decir, las **componentes** del Hamiltoniano en la base de Pauli $\{I, \sigma_x, \sigma_y, \sigma_z\}$.
- **(b) [10 puntos]** Escriba el Hamiltoniano en su **forma de Bloch** $H = \varepsilon I + \vec{B}\cdot\vec{\sigma}$: identifique la energía media $\varepsilon$, el campo efectivo $\vec{B}$ y su magnitud $\|\vec{B}\|$.
- **(c) [15 puntos]** Use la identidad útil para deducir los **autovalores** $E_\pm$ de $\vec{B}\cdot\vec{\sigma}$ y de ellos los autovalores $E_\pm = \varepsilon \pm \|\vec{B}\|$ de $H$.
