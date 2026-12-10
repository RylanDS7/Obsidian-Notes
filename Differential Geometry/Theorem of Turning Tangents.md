A simple, closed, piecewise [[Regularly Parameterized Curve]] $\alpha$ has the following properties:

1) $\alpha(0) = \alpha(\ell)$
2) $t_1 \neq t_2, t_1, t_2 \in [0, \ell)$ implies that $\alpha(t_1) \neq \alpha(t_2)$ (no intersections)
3) There exists a subdivision:$$
0 = t_0 < t_1 < t_2 < \dots < t_k < t_{k+1} = \ell
$$of $[0, \ell)$ such that $\alpha$ is differentiable and regular in each $(t_i, t_{i+1})$ interval

For each piecewise vertex we define an angle $\theta_i$ which is measured between the tangent vector on both sides of the vertex in the orientation of the curve.

Let $\phi_i : [t_i, t_{i+1}] \rightarrow R$ be a differentiable function which measures the positive angle from $\mathbf{x}_u$ to $\alpha'(t)$.

The theorem states that
$$
\sum_{i=0}^k \big(\phi_i(t_{i+1}) - \phi_i(t_i)\big) + \sum_{i=0}^k \theta_i = \pm2\pi
$$
with the sign depending on the orientation of $\alpha$.

This means that the total change in the angle of the tangent vector around the curve must be $2\pi$.