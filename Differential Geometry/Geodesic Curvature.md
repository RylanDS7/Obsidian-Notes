For [[Curves Parameterized by Arc Length]] $\alpha$ lying in an [[Orientable Surfaces]] $S$, the algebraic value of the [[Covariant Derivative]] $[\frac{D\alpha'}{dt}] = k_g$ is called the geodesic curvature. The equation to get $k_g$ is given as
$$
k_g = \bigg\langle \frac{d\alpha'(s)}{ds}, N \times \alpha'(s) \bigg\rangle
$$
The absolute value of $k_g$ is the absolute value of the tangential component of the curvature $k$ ([[Curvature and Torsion]]) of $\alpha$. The absolute value of the projection of the curvature into the surface normal direction is the [[Normal Curvature]] $k_n$. From these facts we obtain the conclusion
$$
k^2 = k_g^2 + k_n^2
$$
Another way to view the geodesic curvature is of the rate of change of the angle that the tangent of the curve makes with a parallel direction of the curve. Denoting this angle $\phi$, we see:
$$
k_g(s) = \bigg[\frac{D\alpha'(s)}{ds}\bigg] = \frac{d\phi}{ds}
$$
For a plane, the parallel direction is fixed and so the geodesic curvature matches the typical curvature $k$, as expected from the above relation when $k_n = 0$.

Another relation for $k_g$ of a curve $\alpha$ can be defined for a parameterization $\mathbf{x}$ of the surface $S$. If $\phi(s)$ is defined as the angle $\mathbf{x}_u$ makes with $\alpha'(s)$, then
$$
k_g = (k_g)_1\cos(\phi) + (k_g)_2\sin(\phi) + \frac{d\phi}{ds}
$$
where $(k_g)_1$ and $(k_g)_2$ are the geodesic curvatures of the coordinate curves $v = \text{const}$ and $u = \text{const}$ respectively.
