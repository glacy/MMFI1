- (a): $\mathcal{H}_2$ como espacio vectorial

Denótese

$$
\mathcal{H}_2 = \left\{ A \in M_{2\times2}(\mathbb{C}) \;\middle|\; A^\dagger = A \right\}.
$$

*Cierre de la suma.* Si $A^\dagger = A$ y $B^\dagger = B$, entonces

$$
(A + B)^\dagger = A^\dagger + B^\dagger = A + B,
$$

y la suma de dos matrices hermíticas es hermítica.

*Cierre del producto por escalares reales.* Para $\lambda \in \mathbb{R}$,

$$
(\lambda A)^\dagger = \lambda^* A^\dagger = \lambda A,
$$

pues $\lambda^* = \lambda$.

Las demás propiedades (conmutatividad y asociatividad de la suma, distributividades, existencia de la matriz nula como neutro aditivo, de $-A$ como inverso aditivo y de $1$ como neutro multiplicativo) se reducen, una a una, a propiedades de los números complejos, y por lo tanto **se heredan** de $M_{2\times2}(\mathbb{C})$. En consecuencia $\mathcal{H}_2$ es un espacio vectorial (un subespacio real de $M_{2\times2}(\mathbb{C})$).

---

- (b): combinación lineal en la base de Pauli

Toda matriz hermítica tiene la forma $A = \begin{pmatrix} a & z \\ z^* & b \end{pmatrix}$ con $a, b \in \mathbb{R}$ (la diagonal de una matriz hermítica es real) y $z = x + iy \in \mathbb{C}$. Escribiendo

$$
A = \frac{a+b}{2}\,I + x\,\sigma_x - y\,\sigma_y + \frac{a-b}{2}\,\sigma_z,
$$

pues

$$
\frac{a+b}{2}\,I + \frac{a-b}{2}\,\sigma_z = \begin{pmatrix} a & 0 \\ 0 & b \end{pmatrix},
$$

$$
x\,\sigma_x - y\,\sigma_y = \begin{pmatrix} 0 & x + iy \\ x - iy & 0 \end{pmatrix} = \begin{pmatrix} 0 & z \\ z^* & 0 \end{pmatrix}.
$$

El conjunto $\{I, \sigma_x, \sigma_y, \sigma_z\}$ **genera** todo $\mathcal{H}_2$ con coeficientes reales $(\alpha, \beta, \gamma, \delta) = \left(\tfrac{a+b}{2},\; x,\; -y,\; \tfrac{a-b}{2}\right)$.

---

- (c): independencia y dimensión

Sea $\alpha I + \beta\sigma_x + \gamma\sigma_y + \delta\sigma_z = \begin{pmatrix} \alpha+\delta & \beta - i\gamma \\ \beta + i\gamma & \alpha-\delta \end{pmatrix} = 0$:

$$
\alpha + \delta = 0, \quad \alpha - \delta = 0 \;\Rightarrow\; \alpha = \delta = 0;
\qquad
\beta - i\gamma = 0, \quad \beta + i\gamma = 0 \;\Rightarrow\; \beta = \gamma = 0.
$$

La única combinación lineal que da la matriz nula es la trivial: el conjunto es **linealmente independiente**.

Con independencia (anterior) y generación ((b)), $\{I, \sigma_x, \sigma_y, \sigma_z\}$ es una **base** de $\mathcal{H}_2$ y

$$
\dim \mathcal{H}_2 = 4.
$$

> Cualquier observable de un cúbit es una combinación $\varepsilon I + \beta\sigma_x + \gamma\sigma_y + \delta\sigma_z$.)

---

- (d): ortogonalidad y normas de la base de Pauli

Con el producto interno de Hilbert-Schmidt, $\langle A, B\rangle = \text{tr}(A^\dagger B) = \sum_{i,j} a_{ij}^*\, b_{ij}$.

**La identidad es ortogonal a las tres matrices de Pauli:**

$$
\langle I, \sigma_x\rangle = \text{tr}(\sigma_x) = 0, \qquad
\langle I, \sigma_y\rangle = \text{tr}(\sigma_y) = 0, \qquad
\langle I, \sigma_z\rangle = \text{tr}(\sigma_z) = 0,
$$

pues las tres matrices de Pauli son **traza nula**.

**Entre ellas**, multiplicando matrices:

$$
\sigma_x\sigma_y = i\sigma_z, \qquad \sigma_y\sigma_z = i\sigma_x, \qquad \sigma_z\sigma_x = i\sigma_y,
$$

de modo que

$$
\langle \sigma_x, \sigma_y\rangle = \text{tr}(\sigma_x^\dagger\sigma_y) = \text{tr}(\sigma_x\sigma_y) = i\,\text{tr}(\sigma_z) = 0,
$$

y análogamente $\langle \sigma_y, \sigma_z\rangle = i\,\text{tr}(\sigma_x) = 0$ y $\langle \sigma_z, \sigma_x\rangle = i\,\text{tr}(\sigma_y) = 0$.

**Normas** (suma de los módulos al cuadrado de las entradas):

$$
\|I\|^2 = (1)^2 + (1)^2 = 2,
\qquad
\|\sigma_x\|^2 = (0)^2 + (1)^2 + (1)^2 + (0)^2 = 2,
$$

y análogamente $\|\sigma_y\| = \|\sigma_z\| = \sqrt2$.

El conjunto $\{I, \sigma_x, \sigma_y, \sigma_z\}$ es **ortogonal**, con todos sus elementos de norma $\sqrt2$.

---

- (e): producto interno, normas y ángulo entre $A$ y $B$

Para $A = I + \sigma_x$ y $B = \sigma_x + \sigma_z$, por linealidad y ortogonalidad de la base:

$$
\langle A, B\rangle = \underbrace{\langle I, \sigma_x\rangle}_{0} + \underbrace{\langle I, \sigma_z\rangle}_{0} + \underbrace{\langle \sigma_x, \sigma_x\rangle}_{2} + \underbrace{\langle \sigma_x, \sigma_z\rangle}_{0} = 2,
$$

$$
\|A\|^2 = \|I + \sigma_x\|^2 = \|I\|^2 + \|\sigma_x\|^2 = 2 + 2 = 4 \;\Rightarrow\; \|A\| = 2,
$$

$$
\|B\|^2 = \|\sigma_x + \sigma_z\|^2 = \|\sigma_x\|^2 + \|\sigma_z\|^2 = 2 + 2 = 4 \;\Rightarrow\; \|B\| = 2.
$$

El "ángulo" entre ambas matrices:

$$
\cos\theta = \frac{\langle A, B\rangle}{\|A\|\,\|B\|} = \frac{2}{2 \cdot 2} = \frac{1}{2}
\qquad\Rightarrow\qquad
\theta = 60^\circ.
$$

---
