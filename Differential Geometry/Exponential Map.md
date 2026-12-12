The exponential map is defined at a point $p$ in a [[Regular Surfaces]] by following the unique [[Geodesics]] obtained by a vector in the [[Tangent Plane]] at $p$ forward by $1$ unit of time. Thus,
$$
\text{exp}_p(v) = \gamma(1, v)
$$
where $\gamma(t,v)$ denotes the geodesic obtained from vector $v$ at point $p$ evaluated for parameter $t$, where $t=0$ corresponds to $p$.

The exponential map is always defined and differentiable for some neighborhood around the origin in $T_p(S)$. Let this neighborhood be set by the interior of a disc of radius $\varepsilon$, denoted $B_\varepsilon$.

We know that $\text{exp}_p: B_\varepsilon \subset T_p(S) \rightarrow S$ is a diffeomorphism on a neighborhood $U \subset B_\varepsilon$, of the origin of $T_p(S)$. For such a $U$, we call $V = \text{exp}_p(U)$ a normal neighborhood of $p \in S$.

A normal neighborhood $V$ of $p \in S$ can be parameterized using geodesic polar coordinates, which takes the domain $U \in T_p(S)$ to be parameterized with normal polar coordinates. So we can parameterize $V$ by the polar coordinates $(\rho, \theta)$, with the mapping $\text{exp}_p: U \rightarrow V$.

In this coordinate system, the circles in $U$ centered at $0$ translate to the geodesic circles in $V$, which are the circles traced by following each direction forward along its geodesic for a fixed time. Each line going through $0$ in $U$ translate to the radial geodesics in $V$, which are the geodesics going outwards from $p$.

For geodesic polar coordinates, the [[First Fundamental Form]] is given by:
$$
E(\rho, \theta) = 1 \qquad F(\rho, \theta) = 0 \qquad \lim_{\rho \rightarrow 0} G(\rho, \theta) = 0 \qquad \lim_{\rho \rightarrow 0} \big(\sqrt{G(\rho, \theta)}\big)_\rho = 1
$$
