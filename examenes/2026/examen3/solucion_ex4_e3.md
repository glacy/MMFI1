
**(a) Componentes del Hamiltoniano en la base de Pauli**

Buscamos $H = \alpha I + \beta\sigma_x + \gamma\sigma_y + \delta\sigma_z$ para

$$
H = \begin{pmatrix} 2 & 1+i \\ 1-i & 0 \end{pmatrix},
$$

es decir,

$$
\begin{pmatrix} \alpha + \delta & \beta - i\gamma \\ \beta + i\gamma & \alpha - \delta \end{pmatrix} = \begin{pmatrix} 2 & 1+i \\ 1-i & 0 \end{pmatrix}.
$$

De la diagonal: $\alpha + \delta = 2$ y $\alpha - \delta = 0$, de donde $\alpha = 1$, $\delta = 1$.

De la entrada $(1,2)$: $\beta - i\gamma = 1 + i$, de donde $\beta = 1$ y $\gamma = -1$.

Las componentes son

$$
(\alpha, \beta, \gamma, \delta) = (1, 1, -1, 1).
$$

---

**(b) Forma de Bloch del Hamiltoniano**

De las componentes del anterior, $H = \varepsilon I + \vec{B}\cdot\vec{\sigma}$ con

$$
\varepsilon = \alpha = 1,
\qquad
\vec{B} = (\beta, \gamma, \delta) = (1, -1, 1),
$$
de donde 
$$
\|\vec{B}\| = \sqrt{1^2 + (-1)^2 + 1^2} = \sqrt3.
$$

---

**(c) Espectro desde la forma de Bloch.** Si $\mu$ es un autovalor de $\vec{B}\cdot\vec{\sigma}$ con autovector $|v\rangle \neq 0$, entonces, por la identidad útil,

$$
\left(\vec{B}\cdot\vec{\sigma}\right)^2|v\rangle = \mu^2|v\rangle = \|\vec{B}\|^2|v\rangle = 3|v\rangle
\quad\Longrightarrow\quad
\mu = \pm\sqrt3.
$$

De $H = \varepsilon I + \vec{B}\cdot\vec{\sigma}$, los autovalores del Hamiltoniano son

$$
E_\pm = \varepsilon \pm \|\vec{B}\| = 1 \pm \sqrt3.
$$

