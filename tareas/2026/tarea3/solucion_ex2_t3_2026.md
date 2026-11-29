
- (a): coeficientes de la expansión

Los coeficientes se obtienen como proyecciones sobre los ejes de la base ortonormal:

$$
c_1 = \langle u_1 | \psi \rangle = \frac{1}{\sqrt5}\cdot\frac{1}{\sqrt2}\left[(1)(1) + (2)(1)\right] = \frac{3}{\sqrt{10}},
$$

$$
c_2 = \langle u_2 | \psi \rangle = \frac{1}{\sqrt5}\cdot\frac{1}{\sqrt2}\left[(2)(1) + (-1)(1)\right] = \frac{1}{\sqrt{10}}.
$$

La expansión es

$$
|\psi\rangle = \frac{3}{\sqrt{10}}|u_1\rangle + \frac{1}{\sqrt{10}}|u_2\rangle.
$$


---

- (b): proyectores

Construcción por producto externo (columna por fila):

$$
\hat{P}_1 = |u_1\rangle\langle u_1| = \frac{1}{5}\begin{pmatrix} 1 \\ 2 \end{pmatrix}\begin{pmatrix} 1 & 2 \end{pmatrix} = \frac{1}{5}\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix},
$$

$$
\hat{P}_2 = |u_2\rangle\langle u_2| = \frac{1}{5}\begin{pmatrix} 2 \\ -1 \end{pmatrix}\begin{pmatrix} 2 & -1 \end{pmatrix} = \frac{1}{5}\begin{pmatrix} 4 & -2 \\ -2 & 1 \end{pmatrix}.
$$

---

- (c): probabilidades de medición

Postulado de medición: $\text{Prob}(u_n) = |\langle u_n|\psi\rangle|^2 = \langle\psi|\hat{P}_n|\psi\rangle$:

$$
\text{Prob}(u_1) = |c_1|^2 = \frac{9}{10},
\qquad
\text{Prob}(u_2) = |c_2|^2 = \frac{1}{10}.
$$

*Conservación de la probabilidad total:* los dos proyectores descomponen la identidad,

$$
\hat{P}_1 + \hat{P}_2 = \frac{1}{5}\begin{pmatrix} 5 & 0 \\ 0 & 5 \end{pmatrix} = \mathbb{I},
$$

de modo que

$$
\text{Prob}(u_1) + \text{Prob}(u_2) = \sum_n \langle\psi|\hat{P}_n|\psi\rangle = \langle\psi|\mathbb{I}|\psi\rangle = \langle\psi|\psi\rangle = 1. 
$$

No hay probabilidades "perdidas" fuera de la base. Tras la medición, el estado colapsa al estado de la base correspondiente: $|u_1\rangle$ con probabilidad $9/10$, $|u_2\rangle$ con probabilidad $1/10$.

---

- (d): elementos de matriz y matriz del observable

Las columnas de la matriz son las imágenes de los vectores de la base:

$$
A_{11} = \langle u_1|\mathcal{A}|u_1\rangle = 3, \quad
A_{21} = \langle u_2|\mathcal{A}|u_1\rangle = i, \quad
A_{12} = \langle u_1|\mathcal{A}|u_2\rangle = -i, \quad
A_{22} = \langle u_2|\mathcal{A}|u_2\rangle = 3,
$$

$$
A = \begin{pmatrix} 3 & -i \\ i & 3 \end{pmatrix}.
$$

---

- (e): descomposición en productos externos

$$
\mathcal{A} = \sum_{m,n} A_{mn}|u_m\rangle\langle u_n|
= 3|u_1\rangle\langle u_1| - i|u_1\rangle\langle u_2| + i|u_2\rangle\langle u_1| + 3|u_2\rangle\langle u_2|.
$$


---

- (f): acción sobre el bra

Como $\langle\phi_n|\mathcal{L} = \sum_m L_{nm}\langle\phi_m|$ — el operador empuja el bra a lo largo de la fila $n$-ésima de la matriz:

$$
\langle u_2|\mathcal{A} = A_{21}\langle u_1| + A_{22}\langle u_2| = i\langle u_1| + 3\langle u_2|.
$$

---

- (g): valor esperado

$$
\mathcal{A}|\psi\rangle = \frac{1}{\sqrt2}\begin{pmatrix} 3 - i \\ i + 3 \end{pmatrix},
$$

$$
\langle\psi|\mathcal{A}|\psi\rangle = \frac{1}{2}\begin{pmatrix} 1 & 1 \end{pmatrix}\begin{pmatrix} 3 - i \\ 3 + i \end{pmatrix} = \frac{(3 - i) + (3 + i)}{2} = 3.
$$

El resultado es **real** porque $\mathcal{A}$ es **hermítico**: $$A^\dagger = \begin{pmatrix} 3 & -i \\ i & 3 \end{pmatrix}^{\dagger} = \begin{pmatrix} 3 & -i \\ i & 3 \end{pmatrix} = A$$

 Note que la diagonal es real y $A_{12} = -i = (i)^* = A_{21}^*$), y para todo estado

$$
\langle\psi|\mathcal{A}|\psi\rangle^* = \langle\psi|\mathcal{A}^\dagger|\psi\rangle = \langle\psi|\mathcal{A}|\psi\rangle.
$$

