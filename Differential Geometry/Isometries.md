Two surfaces are said to be isometric if, given a diffeomorphism $\phi: S \rightarrow \hat{S}$, for all $p \in S$ and for all pairs $w_1, w_2 \in T_p(S)$ in the [[Tangent Plane]] of $S$:
$$
\langle w_1, w_2 \rangle_p = \langle d\phi_p(w_1), d\phi_p(w_2) \rangle_{\phi(p)}
$$
In this case, $\phi$ is called an isometry. This means isometries have a [[Differential]] which preserves the inner product. This directly implies that isometries preserve the [[First Fundamental Form]] also.

Surfaces that are locally isometric have the same first fundamental forms everywhere, even if a homeomorphic isometry cannot be fully defined over the surfaces. By this definition, the cylinder and the plane are locally isometric but not fully isometric.

A related definition, defines $\phi$ as a conformal map if instead:
$$
\lambda^2(p)\langle w_1, w_2 \rangle_p = \langle d\phi_p(w_1), d\phi_p(w_2) \rangle_{\phi(p)}
$$
for a nowhere-zero differentiable function $\lambda$ defined on $S$. This allows for some scaling so conformal maps preserves angles, but not lengths, so the [[First Fundamental Form]] are locally equal up to a factor of $\lambda^2$. It can be shown that all [[Regular Surfaces]] are locally conformal.