The local version of this theorem applies to a surface with isothermal parameterization: $\mathbf{x}: U \rightarrow S$, where we have a simple region of $S$, $R \subset \mathbf{x}(U)$ where the boundary is given by the positively oriented curve $\alpha$: $\partial R = \alpha(I)$, where $\alpha$ is defined piecewise as described in the [[Theorem of Turning Tangents]]. Then,
$$
\sum_{i=0}^k \int_{s_i}^{s_{i+1}}k_g(s)ds + \iint_R K d\sigma + \sum_{i=0}^k \theta_i = 2\pi
$$
This statement says that the difference between the angle changes at the curve vertices and $2\pi$ is given by the integral over the [[Geodesic Curvature]] of each curve segment and the surface integral of the [[Gaussian and Mean Curvature]]. I think intuitively, this can be viewed best for a smooth curve where the theta sum is $0$, so that the "total curvature" required to close the curve is $2\pi$, and it needs to come from a combination of intrinsic curving of $\alpha$ (geodesic curvature) or the curving of the surface (gaussian curvature).

The global version of Gauss-Bonnet Theorem extends this idea to a region of a surface that may not be simple:
$$
\sum_{i=0}^k \int_{s_i}^{s_{i+1}}k_g(s)ds + \iint_R K d\sigma + \sum_{i=0}^k \theta_i = 2\pi \chi(R)
$$
where $\chi(R)$ is the [[Euler-Poincaré Characteristic]] of $R$.