
**(a) Componentes en la base de Pauli.** Toda matriz hermítica tiene la forma $\begin{pmatrix} a & z \\ z^* & b \end{pmatrix}$ con $a, b \in \mathbb{R}$ y $z = x + iy$. Aquí $a = 1$, $b = 2$, $z = -i$ (es decir, $x = 0$, $y = -1$). Con la descomposición
$$
A = \frac{a+b}{2}\,I + x\,\sigma_x - y\,\sigma_y + \frac{a-b}{2}\,\sigma_z
$$
se obtiene
$$
A = \tfrac{3}{2}\,I + 0\cdot\sigma_x + 1\cdot\sigma_y - \tfrac{1}{2}\,\sigma_z,
$$

$$
\rightarrow 
(\alpha_A, \beta_A, \gamma_A, \delta_A) = \left(\tfrac{3}{2},\, 0,\, 1,\, -\tfrac{1}{2}\right).
$$


---

**(b) Norma.** Con $\|A\|^2 = \langle A, A\rangle = \sum_{i,j} |a_{ij}|^2$:
$$
\|A\|^2 = |1|^2 + |-i|^2 + |i|^2 + |2|^2 = 1 + 1 + 1 + 4 = 7
$$
$$
\rightarrow  \|A\| = \sqrt7.
$$


---

**(c) Producto interno y ángulo con $B = \sigma_y + 2\sigma_z$.** Las componentes de $B$ son $(0, 0, 1, 2)$, de modo que, por ortogonalidad de la base,
$$
\langle A, B\rangle
= \gamma_B\,\gamma_A\,\|\sigma_y\|^2 + \delta_B\,\delta_A\,\|\sigma_z\|^2
= (1)(1)(2) + (2)\left(-\tfrac{1}{2}\right)(2) = 2 - 2 = 0.
$$


La norma de $B$ es $\|B\|^2 = 2\,(1^2 + 2^2) = 10$, es decir $\|B\| = \sqrt{10}$. Entonces
$$
\cos\theta = \frac{\langle A, B\rangle}{\|A\|\,\|B\|} = \frac{0}{\sqrt7\sqrt{10}} = 0
\qquad\Longrightarrow\qquad
\theta = 90^\circ.
$$

Los observables $A$ y $B$ son **ortogonales** como elementos del espacio $\mathcal{H}_2$: en el lenguaje de la descomposición de Bloch, sus campos efectivos $\vec{B}_A = (0, 1, -\tfrac12)$ y $\vec{B}_B = (0, 1, 2)$ son perpendiculares entre sí (el término $\varepsilon I$, la componente a lo largo de $I$, no contribuye al ángulo).

---
