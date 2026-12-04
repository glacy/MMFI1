
**(a) Ortonormalidad y expansión.** Con $\langle u_m|u_n\rangle = \delta_{mn}$:
$$
\langle u_1|u_2\rangle = \tfrac{1}{2}\begin{pmatrix} 1 & 1 \end{pmatrix}\begin{pmatrix} 1 \\ -1 \end{pmatrix} = \tfrac{1}{2}(1 - 1) = 0,
\qquad
\langle u_1|u_1\rangle = \langle u_2|u_2\rangle = \tfrac{1}{2}(1+1) = 1.
$$
La base es **ortonormal**.

*Coeficientes por proyección* ($c_n = \langle u_n|\psi\rangle$):
$$
c_1 = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \end{pmatrix}\,\frac{1}{\sqrt{10}}\begin{pmatrix} 3 \\ i \end{pmatrix} = \frac{3+i}{\sqrt{20}} = \frac{\sqrt5}{10}\,(3+i),
\qquad
c_2 = \frac{1}{\sqrt2}\begin{pmatrix} 1 & -1 \end{pmatrix}\,\frac{1}{\sqrt{10}}\begin{pmatrix} 3 \\ i \end{pmatrix} = \frac{3-i}{\sqrt{20}} = \frac{\sqrt5}{10}\,(3-i).
$$

*Expansión:*
$$
|\psi\rangle = \frac{3+i}{\sqrt{20}}\,|u_1\rangle + \frac{3-i}{\sqrt{20}}\,|u_2\rangle. \checkmark
$$

---

**(b) Proyectores y descomposición de la identidad.** Con el producto externo $\hat{P}_n = |u_n\rangle\langle u_n|$:
$$
\hat{P}_1 = \frac{1}{2}\begin{pmatrix} 1 \\ 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \end{pmatrix} = \frac{1}{2}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix},
\qquad
\hat{P}_2 = \frac{1}{2}\begin{pmatrix} 1 \\ -1 \end{pmatrix}\begin{pmatrix} 1 & -1 \end{pmatrix} = \frac{1}{2}\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}.
$$

*Completitud:*
$$
\hat{P}_1 + \hat{P}_2 = \frac{1}{2}\begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} = I. \checkmark
$$

---

**(c) Probabilidades de medición.** *Primera vía*, con las amplitudes:
$$
\text{Prob}(u_1) = |c_1|^2 = \frac{|3+i|^2}{20} = \frac{10}{20} = \frac{1}{2},
\qquad
\text{Prob}(u_2) = |c_2|^2 = \frac{|3-i|^2}{20} = \frac{1}{2}.
$$

*Segunda vía*, con los proyectores:
$$
\langle\psi|\hat{P}_1|\psi\rangle
= \frac{1}{2}\cdot\frac{1}{20}\begin{pmatrix} 3 & -i \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 3 \\ i \end{pmatrix}
= \frac{1}{40}\,(3-i)(3+i) = \frac{10}{40} = \frac{1}{2},
$$
y análogamente $\langle\psi|\hat{P}_2|\psi\rangle = \tfrac{1}{2}$: ambas vías coinciden. $\checkmark$

*Conservación de la probabilidad:*
$$
\text{Prob}(u_1) + \text{Prob}(u_2) = \frac{1}{2} + \frac{1}{2} = 1,
$$
en garantía de la descomposición de la identidad $\hat{P}_1 + \hat{P}_2 = I$: algún resultado debe ocurrir.

---

**(d) Elementos de matriz y valor esperado.** Aplicando la definición $A_{mn} = \langle u_m|\mathcal{A}|u_n\rangle$ con la acción dada de $\mathcal{A}$:
$$
A_{11} = \langle u_1|\,\big(4|u_1\rangle + i|u_2\rangle\big) = 4,
\qquad
A_{12} = \langle u_1|\,\big(-i|u_1\rangle + 4|u_2\rangle\big) = -i,
$$
$$
A_{21} = \langle u_2|\,\big(4|u_1\rangle + i|u_2\rangle\big) = i,
\qquad
A_{22} = \langle u_2|\,\big(-i|u_1\rangle + 4|u_2\rangle\big) = 4.
$$

*Matriz en la base $\{|u_1\rangle, |u_2\rangle\}$:*
$$
A = \begin{pmatrix} 4 & -i \\ i & 4 \end{pmatrix},
\qquad
A^\dagger = \begin{pmatrix} 4 & -i \\ i & 4 \end{pmatrix} = A: \text{ hermítica.} \checkmark
$$

*Valor esperado*, con $|\mathcal{A}|\psi\rangle = \big(c_1(4|u_1\rangle + i|u_2\rangle) + c_2(-i|u_1\rangle + 4|u_2\rangle)\big)$:
$$
\langle\psi|\mathcal{A}|\psi\rangle = c_1^*(4c_1 - i c_2) + c_2^*(i c_1 + 4c_2)
= 4\left(|c_1|^2 + |c_2|^2\right) + i\left(c_2^* c_1 - c_1^* c_2\right).
$$
Con $|c_1|^2 = |c_2|^2 = \tfrac12$ y $c_1^* c_2 = \frac{\sqrt5}{10}\frac{\sqrt5}{10}\,(3-i)(3-i) = \frac{1}{20}\,(8 - 6i) = \frac{4 - 3i}{10}$:
$$
i\left(c_2^* c_1 - c_1^* c_2\right) = i\left(\frac{4+3i}{10} - \frac{4-3i}{10}\right) = i\,\frac{6i}{10} = -\frac{3}{5},
$$
de modo que
$$
\langle\psi|\mathcal{A}|\psi\rangle = 4 - \frac{3}{5} = \frac{17}{5}.
$$

El resultado es **real** porque $\mathcal{A}$ es **hermítica**: para todo estado $|\psi\rangle$,
$$
\langle\psi|\mathcal{A}|\psi\rangle^* = \langle\psi|\mathcal{A}^\dagger|\psi\rangle = \langle\psi|\mathcal{A}|\psi\rangle.
$$
Un valor esperado es un promedio de resultados de medición (números reales): la hermiticidad es exactamente la condición que lo garantiza.

---
