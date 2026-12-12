A triangulation of a region $R$ of a surface is a cover of $R$ by a family $\mathcal{T}$ of triangles $T_i = T_1, \dots, T_n$ where:
1) $\cup_{i=1}^n T_i = R$
2) If $T_i \cap T_j \neq \emptyset$, then $T_i \cap T_j$ is either a common edge or vertex of $T_i$ and $T_j$

Every regular region admits a triangulation, so for a triangulation of the surface, we denote that the number of triangles (faces) is $F$, the number of unique edges is $E$, and the number of unique vertices is $V$. The Euler-Poincaré Characteristic for the surface, $\chi$, is defined as
$$
\chi = F - E + V
$$
For any regular region of a surface $S$, including $S$ itself, the Euler-Poincaré Characteristic is independent of the triangulation chosen. Furthermore, if $S$ is compact connected, then
$$\chi(S) = 2, 0, -2, \dots, -2n$$
and compact surfaces that share the same $\chi$ are homeomorphic.
This leads to the definition of the genus, $g$, of the surface region which describes how many $g$-handles the surface has:
$$
g = \frac{2 - \chi(S)}{2}
$$
