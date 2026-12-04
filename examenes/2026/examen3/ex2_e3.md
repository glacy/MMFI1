---
tags: [notacion-dirac, base-ortonormal, proyectores, medicion, valor-esperado]
subject: IF3602 Métodos Matemáticos para Física e Ingeniería I
---

Un cúbit — dos niveles de un ion atrapado — se opera sobre una base ortonormal $\{|u_1\rangle, |u_2\rangle\}$ de calibración del hardware, que en la base de referencia $\{|0\rangle, |1\rangle\}$ se escribe
$$|u_1\rangle = \frac{1}{\sqrt2}\begin{pmatrix} 1 \\ 1 \end{pmatrix},
\qquad
|u_2\rangle = \frac{1}{\sqrt2}\begin{pmatrix} 1 \\ -1 \end{pmatrix}.$$

El sistema se prepara en el estado
$$|\psi\rangle = \frac{1}{\sqrt{10}}\begin{pmatrix} 3 \\ i \end{pmatrix}.$$

- **(a) [4 puntos]** Verifique que $\{|u_1\rangle, |u_2\rangle\}$ es una base **ortonormal**.
- **(b) [4 puntos]** Obtenga los coeficientes $c_n = \langle u_n|\psi\rangle$ y escriba la **expansión** $|\psi\rangle = c_1|u_1\rangle + c_2|u_2\rangle$.
- **(c) [8 puntos]** Construya los **proyectores** $\hat{P}_n = |u_n\rangle\langle u_n|$ y verifique la **descomposición de la identidad** $\hat{P}_1 + \hat{P}_2 = I$.
- **(d) [8 puntos]** Calcule las **probabilidades** de obtener cada resultado al medir en la base $\{|u_1\rangle, |u_2\rangle\}$,
$$\text{Prob}(u_n) = |\langle u_n|\psi\rangle|^2 = \langle\psi|\hat{P}_n|\psi\rangle,$$
por ambas vías.
- **(e) [1 puntos]** Verifique que las **probabilidades** de obtener cada resultado al medir en la base $\{|u_1\rangle, |u_2\rangle\}$ suman 1.

