The Gauss map of an [[Orientable Surfaces]] $S$ with orientation $N$ is defined as follows. 
The map $\hat{N} : S \rightarrow \mathbb{R}^3$ takes values in the unit sphere:
$$
S^2 = \{(x,y,z) \in \mathbb{R}^3; x^2 + y^2 + z^2 = 1\}
$$
We can identify this vector with the unit sphere so that the map $N : S \rightarrow S^2$ defines the Gauss Map of $S$.

The [[Differential]] of $N$ at $p \in S$ is a linear map from $T_p(S)$ to $T_{N(p)}(S^2)$. These tangent spaces are actually the same vector space so $dN_p$ must be a linear map on $T_p(S)$.
This means $dN_p : T_p(S) \rightarrow T_p(S)$ gives the rate of change (and direction of change) of the normal vector as you move in some direction in the [[Tangent Plane]]. This is equivalent to the scalar curvature ([[Curvature and Torsion]]) in the case of curves, but here it is a linear map. Classifications of a point of a surface can be made using the determinant of the [[Differential]] of $N$:

1) Elliptic if $\text{det}(dN_p) > 0$
2) Hyperbolic if $\text{det}(dN_p) < 0$
3) Parabolic if $\text{det}(dN_p) = 0$ with $dN_p \neq 0$
4) Planar if $dN_p = 0$

Related to this, we can also view this classification through the lens of [[Principal Curvatures]] and [[Gaussian and Mean Curvature]]:

1) Elliptic: $k_1$ and $k_2$ have the same sign; $K > 0$
2) Hyperbolic: $k_1$ and $k_2$ have opposite signs; $K < 0$
3) Parabolic: only one of $k_1$ and $k_2$ is non-zero; $K = 0$
4) Planar: both of $k_1$ and $k_2$ are zero; $K = 0$

This characterization relies on the fact that for a sufficiently small curve traced around the point of interest, the image of the Gauss Map will reverse the orientation of the traced curve for hyperbolic points.

Locally, the Gauss Map can be found from a parameterization by
$$
N = \frac{\mathbf{x}_u \times \mathbf{x}_v}{|\mathbf{x}_u \times \mathbf{x}_v|}
$$
