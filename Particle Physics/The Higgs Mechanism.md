The Higgs mechanism is the process by which particles of [[The Standard Model of Particle Physics]] interact with the Higgs field to acquire mass. 

This mechanism is best understood for a scaled down 2D equivalent process:
Consider [[The Lagrangian]] for a symmetrical potential $V(\phi)$ with 2 minima points:
$$
\mathcal{L} = \underbrace{\frac{1}{2}(\partial_\mu\phi)(\partial^\mu\phi)}_{\text{Kinetic energy term}} - \underbrace{\frac{1}{2}\mu^2\phi^2}_\text{Mass term}-\underbrace{\frac{1}{4}\lambda\phi^4}_{\substack{\text{four point} \\ \text{interaction term}}}
$$
Where the potential has both positive and negative minima:

![[Pasted image 20261217090132.png]]

To apply perturbations, we need to identify a consistent ground state, but there are two degenerate ground states $\pm v$. The choice of this ground state is called [[Spontaneous Symmetry Breaking]]. Once a minima is chosen, the symmetry of the potential is "broken" or "hidden".

Writing the field as a perturbation about the chosen minima, $\phi(x) = v + \eta(x)$
$$
\mathcal{L} = \frac{1}{2}(\partial_\mu\eta)(\partial^\mu\eta) - \lambda v^2\eta^2 - \lambda v \eta^3 - \frac{1}{4}\lambda\eta^4+\frac{1}{4}\lambda v^4
$$
where $\lambda v^2\eta^2$ is identified as the mass term.

Extending this from a discrete symmetry into a continuous symmetry, for example the Lagrangian of a complex scalar field, we have a 3D Mexican Hat potential with a circle of minima.

![[Pasted image 20261217091018.png]]

In this case we have perturbations about the vacuum state in two directions, the mass term for $\eta$ remains the same, but the cylindrical symmetry perturbation, $\xi$, is massless because the potential does not change along the circle.

Thus, the massless particle $\xi$ is known as the Goldstone Boson. This boson is not observed and to resolve this, the Higgs Mechanism was theorized. Applying U(1) local gauge symmetry field $B_\mu$, the Lagrangian can be written in terms of a new field which represents the Goldstone Boson as a longitudinal polarization of the now massive $B_\mu$ field. The new Lagrangian under this transformation is:
$$
\mathcal{L} = \underbrace{\tfrac{1}{2}(\partial_\mu \eta)(\partial^\mu \eta) - \lambda v^2 \eta^2}_{\text{massive } \eta}
+ \underbrace{\tfrac{1}{2}(\partial_\mu \xi)(\partial^\mu \xi)}_{\text{massless } \xi}
- \underbrace{\tfrac{1}{4}F_{\mu\nu}F^{\mu\nu} + \tfrac{1}{2}g^2 v^2 B_\mu B^\mu}_{\text{massive gauge field}}
- V_{\text{int}} + g v B_\mu (\partial^\mu \xi)
$$
Identifying $\eta$ as the Higgs field $h$, and choosing a gauge which absorbs the Goldstone Boson into the gauge field $B_\mu$:
$$
\begin{aligned}
\mathcal{L} = {} & \underbrace{\tfrac{1}{2}(\partial_\mu h)(\partial^\mu h) - \lambda v^2 h^2}_{\text{massive } h \text{ scalar}}
- \underbrace{\tfrac{1}{4}F_{\mu\nu}F^{\mu\nu} + \tfrac{1}{2}g^2 v^2 B_\mu B^\mu}_{\text{massive gauge boson}} \\
& + \underbrace{g^2 v B_\mu B^\mu h + \tfrac{1}{2}g^2 B_\mu B^\mu h^2}_{h,B \text{ interactions}}
- \underbrace{\lambda v h^3 - \tfrac{1}{4}\lambda h^4}_{h \text{ self-interactions}} \,
\end{aligned}
$$
Now, the Lagrangian is constrained by a massive gauge boson $B_\mu$, and the massive [[Higgs Boson]] given by $h$. In [[The Standard Model of Particle Physics]] there 3 massive [[Weak Interaction]] gauge bosons, so 3 Goldstone Bosons are required. A complex doublet scalar field is used to give 4 degrees of freedom, which are absorbed into the physical boson fields ($\gamma, W^-, W^+, Z^0$).

This mechanism ultimately results in the process by which Fermions acquire mass also. Constructing the coupling $f\rightarrow f$ by a virtual Higgs Boson couples with the strength of the fermion mass.