The Christoffel symbols are obtained as the coefficients of expressing the derivatives of the vectors $\{\mathbf{x}_u, \mathbf{x}_v, N\}$ for a surface $S$ in their own basis.
$$
\mathbf{x}_{uu} = \Gamma_{11}^1 \mathbf{x}_{u} + \Gamma_{11}^2 \mathbf{x}_{v} + L_1 N
\\ \mathbf{x}_{uv} = \Gamma_{12}^1 \mathbf{x}_{u} + \Gamma_{12}^2 \mathbf{x}_{v} + L_2 N
\\ \mathbf{x}_{vu} = \Gamma_{21}^1 \mathbf{x}_{u} + \Gamma_{21}^2 \mathbf{x}_{v} + \bar{L}_2 N
\\ \mathbf{x}_{vv} = \Gamma_{22}^1 \mathbf{x}_{u} + \Gamma_{22}^2 \mathbf{x}_{v} + L_3 N
\\ N_u = a_{11} \mathbf{x}_{u} + a_{21} \mathbf{x}_{v}
\\ N_v = a_{12} \mathbf{x}_{u} + a_{22} \mathbf{x}_{v}
$$
Taking the inner product of the first four relations with $N$ implies that $L_1 = e$, $L_2 = \bar{L}_2 = f$, $L_3 = g$ which are the coefficients of the [[Second Fundamental Form]] of $S$. The $a$ parameters were determined as the component values of the [[Differential]] operator via the [[Second Fundamental Form]]. The Christoffel symbols are called the $\Gamma_{ij}^k$ components.

Taking the inner product of the first four relations with $\mathbf{x_u}$ and $\mathbf{x_v}$ we obtain a system of equations for the Christoffel Symbols with coefficients given by the [[First Fundamental Form]] of $S$ and its derivatives.
$$
\Gamma_{11}^1 E + \Gamma_{11}^2 F = \frac{1}{2}E_u
\\\Gamma_{11}^1 F + \Gamma_{11}^2 G = F_u - \frac{1}{2}E_v
\\\Gamma_{12}^1 E + \Gamma_{12}^2 F = \frac{1}{2}E_v
\\\Gamma_{12}^1 F + \Gamma_{12}^2 G = \frac{1}{2}G_u
\\\Gamma_{22}^1 E + \Gamma_{22}^2 F = F_v - \frac{1}{2}G_u
\\\Gamma_{22}^1 F + \Gamma_{22}^2 G = \frac{1}{2}G_v
$$
This implies that the Christoffel symbols can be solved in terms of the [[First Fundamental Form]] of $S$ and its derivatives, meaning any geometric quantity that can be expressed in terms of the Christoffel Symbols, is invariant under [[Isometries]]. The most famous and interesting of these is the intrinsic nature of Gauss Curvature, which is described in [[Gauss's Theorema Egregium]].