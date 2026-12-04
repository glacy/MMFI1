---
tags: [matrices-pauli, proyectores, descomposicion-espectral, valor-esperado, medicion-de-espin]
subject: IF3602 Métodos Matemáticos para Física e Ingeniería I
---

En un experimento tipo Stern-Gerlach, un electrón de espín $\tfrac{1}{2}$ se prepara con espín "abajo" en la dirección $z$, $|-\rangle = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ en la base de espín $\{|+\rangle, |-\rangle\}$, y luego se mide su espín a lo largo de un eje $\hat{n}$ contenido en el plano $xz$ que forma un ángulo $\theta = 120^\circ$ con el eje $z$. El observable que describe esa medición es la combinación de matrices de Pauli
$$\hat{\sigma}_n = \cos\theta\, \hat{\sigma}_z + \sin\theta\, \hat{\sigma}_x,
\qquad
\sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix},
\qquad
\sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix},$$
y la cantidad física medida es $S_n = \frac{\hbar}{2}\hat{\sigma}_n$.

La calibración del aparato entrega la **descomposición espectral** del observable,
$$\hat{\sigma}_n = \hat{P}_+ - \hat{P}_- = (+1)\,\hat{P}_+ + (-1)\,\hat{P}_-,$$
con los proyectores
$$\hat{P}_+ = \frac{1}{4}\begin{pmatrix} 1 & \sqrt3 \\ \sqrt3 & 3 \end{pmatrix},
\qquad
\hat{P}_- = \frac{1}{4}\begin{pmatrix} 3 & -\sqrt3 \\ -\sqrt3 & 1 \end{pmatrix}.$$
El proyector asociado al resultado $+\tfrac{\hbar}{2}$ de una medición de $S_z$ es $\hat{P}_z^{(+)} = |+\rangle\langle +|$.

- **(a) [10 puntos]** Verifique que $\hat{P}_\pm$ son **proyectores**: hermíticos, **idempotentes** $\hat{P}_\pm^2 = \hat{P}_\pm$, **mutuamente excluyentes** $\hat{P}_+\hat{P}_- = 0$ y **completos** $\hat{P}_+ + \hat{P}_- = I$.
- **(b) [5 puntos]** Reconstruya la matriz del observable $\hat{\sigma}_n = \hat{P}_+ - \hat{P}_-$ y verifique que coincide con $\cos 120^\circ\,\sigma_z + \sin 120^\circ\,\sigma_x$. 
- **(c) [10 puntos]** Calcule las **probabilidades** de obtener cada resultado de $S_n$ al medir sobre el estado preparado $|-\rangle$, mediante
$$\text{Prob}(\pm) = \langle -|\hat{P}_\pm|-\rangle,$$
y verifique que suman 1.
- **(d) [10 puntos]** Calcule el **valor esperado** $\langle S_n\rangle$ de dos maneras: a partir de las probabilidades,
$$\langle S_n\rangle = \sum_\lambda \lambda\,\text{Prob}(\lambda),$$
y directamente como $\langle S_n\rangle = \frac{\hbar}{2}\langle -|\hat{\sigma}_n|-\rangle$. 

