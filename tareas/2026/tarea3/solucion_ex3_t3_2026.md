
- (a): matriz del observable

Con $\cos 60^\circ = \tfrac{1}{2}$ y $\sin 60^\circ = \tfrac{\sqrt3}{2}$:

$$
\hat{\sigma}_n = \frac{1}{2}\,\hat{\sigma}_z + \frac{\sqrt3}{2}\,\hat{\sigma}_x
= \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} + \frac{\sqrt3}{2}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}
= \begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & -\tfrac{1}{2} \end{pmatrix}.
$$

---

- (b): verificación de $\left(\hat{\sigma}_n\right)^2 = I$

Multiplicando matrices:

$$
\left(\hat{\sigma}_n\right)^2 = \begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & -\tfrac{1}{2} \end{pmatrix}\begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & -\tfrac{1}{2} \end{pmatrix}
= \begin{pmatrix} \tfrac{1}{4} + \tfrac{3}{4} & \tfrac{\sqrt3}{4} - \tfrac{\sqrt3}{4} \\[2pt] \tfrac{\sqrt3}{4} - \tfrac{\sqrt3}{4} & \tfrac{3}{4} + \tfrac{1}{4} \end{pmatrix}
= \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I. 
$$

> El resultado refleja el álgebra de Pauli: $\hat{\sigma}_x^2 = \hat{\sigma}_z^2 = I$ y $\hat{\sigma}_x\hat{\sigma}_z + \hat{\sigma}_z\hat{\sigma}_x = 0$ (anticonmutan), de modo que los términos cruzados del cuadrado se cancelan. Cualquier observable de la forma $\hat{n}\cdot\vec{\hat{\sigma}}$ con $|\vec{n}| = 1$ cumple esta propiedad.

---

- (c): ecuación secular y espectro

$$
\det(\hat{\sigma}_n - \lambda I) =
\begin{vmatrix} \tfrac{1}{2} - \lambda & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & -\tfrac{1}{2} - \lambda \end{vmatrix}
= \left(\tfrac{1}{2} - \lambda\right)\left(-\tfrac{1}{2} - \lambda\right) - \frac{3}{4}
= \lambda^2 - \frac{1}{4} - \frac{3}{4} = \lambda^2 - 1 = 0.
$$

El **espectro** del observable es

$$
\lambda_+ = +1, \qquad \lambda_- = -1.
$$


---

- (d): autovectores

**Para $\lambda_+ = +1$:** la primera fila de $(\hat{\sigma}_n - I)|v\rangle = 0$ da

$$
\left(\tfrac{1}{2} - 1\right)v_1 + \tfrac{\sqrt3}{2}\,v_2 = 0
\;\Rightarrow\; -\tfrac{1}{2}\,v_1 + \tfrac{\sqrt3}{2}\,v_2 = 0
\;\Rightarrow\; v_1 = \sqrt3\, v_2.
$$

Tomando $v_2 = \tfrac{1}{2}$ y normalizando:

$$
|n_+\rangle = \begin{pmatrix} \tfrac{\sqrt3}{2} \\[2pt] \tfrac{1}{2} \end{pmatrix}.
$$

**Para $\lambda_- = -1$:** la primera fila da

$$
\left(\tfrac{1}{2} + 1\right)v_1 + \tfrac{\sqrt3}{2}\,v_2 = 0
\;\Rightarrow\; v_2 = -\sqrt3\, v_1,
$$

$$
|n_-\rangle = \begin{pmatrix} \tfrac{1}{2} \\[2pt] -\tfrac{\sqrt3}{2} \end{pmatrix}.
$$

**Ortogonalidad:**

$$
\langle n_-|n_+\rangle = \left(\tfrac{1}{2}\right)\left(\tfrac{\sqrt3}{2}\right) + \left(-\tfrac{\sqrt3}{2}\right)\left(\tfrac{1}{2}\right) = 0. 
$$

---

- (g): proyectores

Construcción por producto tensorial (columna por fila):

$$
\hat{P}_+ = |n_+\rangle\langle n_+| = \begin{pmatrix} \tfrac{\sqrt3}{2} \\[2pt] \tfrac{1}{2} \end{pmatrix}\begin{pmatrix} \tfrac{\sqrt3}{2} & \tfrac{1}{2} \end{pmatrix} = \begin{pmatrix} \tfrac{3}{4} & \tfrac{\sqrt3}{4} \\[2pt] \tfrac{\sqrt3}{4} & \tfrac{1}{4} \end{pmatrix},
$$

$$
\hat{P}_- = |n_-\rangle\langle n_-| = \begin{pmatrix} \tfrac{1}{2} \\[2pt] -\tfrac{\sqrt3}{2} \end{pmatrix}\begin{pmatrix} \tfrac{1}{2} & -\tfrac{\sqrt3}{2} \end{pmatrix} = \begin{pmatrix} \tfrac{1}{4} & -\tfrac{\sqrt3}{4} \\[2pt] -\tfrac{\sqrt3}{4} & \tfrac{3}{4} \end{pmatrix}.
$$

---

- (h): completitud y descomposición espectral

**Completitud:**

$$
\hat{P}_+ + \hat{P}_- = \begin{pmatrix} \tfrac{3}{4}+\tfrac{1}{4} & \tfrac{\sqrt3}{4}-\tfrac{\sqrt3}{4} \\[2pt] \tfrac{\sqrt3}{4}-\tfrac{\sqrt3}{4} & \tfrac{1}{4}+\tfrac{3}{4} \end{pmatrix} = I. 
$$

**Descomposición espectral** (proyectores ponderados por los autovalores):

$$
\hat{\sigma}_n = (+1)\,\hat{P}_+ + (-1)\,\hat{P}_- = \hat{P}_+ - \hat{P}_-
= \begin{pmatrix} \tfrac{3}{4} - \tfrac{1}{4} & \tfrac{\sqrt3}{4} + \tfrac{\sqrt3}{4} \\[2pt] \tfrac{\sqrt3}{4} + \tfrac{\sqrt3}{4} & \tfrac{1}{4} - \tfrac{3}{4} \end{pmatrix}
= \begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt3}{2} \\[2pt] \tfrac{\sqrt3}{2} & -\tfrac{1}{2} \end{pmatrix} = \hat{\sigma}_n. 
$$

---

- (i): probabilidades de medición — regla de Born

El estado preparado es $|+\rangle = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$. Las amplitudes de proyección sobre la base propia de $\hat{\sigma}_n$:

$$
\langle n_+|+\rangle = \frac{\sqrt3}{2},
\qquad
\langle n_-|+\rangle = \frac{1}{2}.
$$

**Regla de Born** (los resultados posibles de medir $S_n = \frac{\hbar}{2}\hat{\sigma}_n$ son sus autovalores $+\frac{\hbar}{2}$ y $-\frac{\hbar}{2}$):

$$
\text{Prob}\left(S_n = +\frac{\hbar}{2}\right) = |\langle n_+|+\rangle|^2 = \frac{3}{4},
\qquad
\text{Prob}\left(S_n = -\frac{\hbar}{2}\right) = |\langle n_-|+\rangle|^2 = \frac{1}{4}.
$$

