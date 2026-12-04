
**(a) Propiedades de los proyectores.** 

Ambas matrices son reales y simétricas, $\hat{P}_\pm^\dagger = \hat{P}_\pm$: **hermíticas**. $\checkmark$

*Idempotencia:*
$$
\hat{P}_+^2 = \frac{1}{16}\begin{pmatrix} 1+3 & \sqrt3 + 3\sqrt3 \\ \sqrt3 + 3\sqrt3 & 3 + 9 \end{pmatrix}
= \frac{1}{16}\begin{pmatrix} 4 & 4\sqrt3 \\ 4\sqrt3 & 12 \end{pmatrix}
= \frac{1}{4}\begin{pmatrix} 1 & \sqrt3 \\ \sqrt3 & 3 \end{pmatrix} = \hat{P}_+. \checkmark
$$
(análogamente $\hat{P}_-^2 = \hat{P}_-$).

*Exclusión mutua:*
$$
\hat{P}_+\hat{P}_- = \frac{1}{16}\begin{pmatrix} 3 - 3 & -\sqrt3 + \sqrt3 \\ 3\sqrt3 - 3\sqrt3 & -3 + 3 \end{pmatrix} = 0. \checkmark
$$

*Completitud:*
$$
\hat{P}_+ + \hat{P}_- = \frac{1}{4}\begin{pmatrix} 4 & 0 \\ 0 & 4 \end{pmatrix} = I. \checkmark
$$

---

**(b) Reconstrucción del observable y su espectro.**
$$
\hat{\sigma}_n = \hat{P}_+ - \hat{P}_- = \frac{1}{4}\begin{pmatrix} 1-3 & \sqrt3+\sqrt3 \\ \sqrt3+\sqrt3 & 3-1 \end{pmatrix}
= \begin{pmatrix} -\tfrac12 & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & \tfrac12 \end{pmatrix},
$$
que coincide con la definición del enunciado, pues $\cos 120^\circ = -\tfrac12$ y $\sin 120^\circ = \tfrac{\sqrt3}{2}$:
$$
-\tfrac12\,\sigma_z + \tfrac{\sqrt3}{2}\,\sigma_x
= \begin{pmatrix} -\tfrac12 & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & \tfrac12 \end{pmatrix} = \hat{\sigma}_n. 
$$


---

**(c) Probabilidades con los proyectores.** Como $|-\rangle = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$, cada probabilidad es la entrada $(2,2)$ del proyector:
$$
\text{Prob}(+\tfrac{\hbar}{2}) = \langle -|\hat{P}_+|-\rangle = \left(\hat{P}_+\right)_{22} = \frac{3}{4},
\qquad
\text{Prob}(-\tfrac{\hbar}{2}) = \langle -|\hat{P}_-|-\rangle = \left(\hat{P}_-\right)_{22} = \frac{1}{4}.
$$

*Conservación:*
$$
\text{Prob}(+) + \text{Prob}(-) = \frac{3}{4} + \frac{1}{4} = 1,
$$

---

**(d) Valor esperado.** 

*Primera vía*, como promedio ponderado de los resultados:
$$
\langle S_n\rangle = \left(\tfrac{\hbar}{2}\right)\text{Prob}(+) + \left(-\tfrac{\hbar}{2}\right)\text{Prob}(-)
= \frac{\hbar}{2}\left(\frac{3}{4} - \frac{1}{4}\right) = \frac{\hbar}{2}\cdot\frac{1}{2} = \frac{\hbar}{4}.
$$

*Segunda vía*, con el observable:
$$
\langle S_n\rangle = \frac{\hbar}{2}\,\langle -|\hat{\sigma}_n|-\rangle
= \frac{\hbar}{2}\begin{pmatrix} 0 & 1 \end{pmatrix}\begin{pmatrix} \tfrac{\sqrt3}{2} \\[2pt] \tfrac12 \end{pmatrix}
= \frac{\hbar}{2}\cdot\frac{1}{2} = \frac{\hbar}{4}. \checkmark
$$
