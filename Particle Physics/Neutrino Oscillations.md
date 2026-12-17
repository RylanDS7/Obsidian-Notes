[[Neutrinos]] are typically understood as having weak eigenstates corresponding to the lepton generation they interact with from the [[Weak Interaction]]. Neutrinos interact and are produced via their weak eigenstates, so we only observe them in these states.
However, neutrinos propagate through space via their mass eigenstates, denoted $\nu_1, \nu_2, \nu_3$. The weak eigenstates are taken to be a superposition of the mass eigenstates. The mass eigenstates propagate as plane waves according the free particle $\hat{H}$ ([[The Hamiltonian Operator]]). The mixing of these eigenstates from the time-evolution produces neutrino oscillations.

For 2 flavor oscillations, a neutrino is produced in the pure $\nu_e$ state:
$$
|\psi(0)\rangle = |\nu_e\rangle = \cos(\theta)|\nu_1\rangle + \sin(\theta)|\nu_2\rangle
$$
where $\theta$ is the mixing angle.
The wavefunction evolves according to the time evolution of the mass eigenstates so
$$
|\psi(t,z)\rangle = \cos(\theta)|\nu_1\rangle e^{-i\phi_1(t,z)} + \sin(\theta)|\nu_2\rangle e^{-i\phi_2(t,z)}
$$
Plugging in the weak eigenstates for the mass eigenstates:
$$
|\psi(t,z)\rangle = \cos(\theta)\big(\cos(\theta)|\nu_e\rangle - \sin(\theta)|\nu_\mu\rangle\big) e^{-i\phi_1(t,z)} + \sin(\theta)\big(\sin(\theta)|\nu_e\rangle + \cos(\theta)|\nu_\mu\rangle\big) e^{-i\phi_2(t,z)}
$$
And simplifying out:
$$
|\psi(t,z)\rangle = |\nu_e\rangle\big(\cos^2(\theta)e^{-i\phi_1} + \sin^2(\theta) e^{-i\phi_2}\big) + |\nu_\mu\rangle\sin(\theta)\cos(\theta)\big(-e^{-i\phi_1} + e^{-i\phi_2}\big)
$$
If the masses of each mass eigenstate were the same, we would see that $\phi_1 = \phi_2$ and every $\nu_e$ would remain a $\nu_e$. This is not what is observed however, and neutrino oscillations occur from the second term from the phase difference.
The probability of a flavor oscillation is derived to be
$$
P(\nu_e \rightarrow \nu_\mu) = \sin^2(2\theta)\sin^2\bigg(\frac{(m_2^2-m_1^2)L}{4E}\bigg)
$$
so we see the probability varies sinusoidally as the neutrino path ($L$) is extended. $L$ is on the order of hundreds of kilometers so this effect is only observed for long range neutrino sources, such as solar neutrinos. 
The above form of the probabilities also explains why experimental measurements of the probabilities can only recover the squared mass differences, so we are not actually sure what the neutrino masses are.

Neutrino oscillations actually occurs for all three generations of neutrinos. For this extension, the mixing matrix no longer involves just one angle and is constrained by several experimental parameters expressed in the PNMS matrix:
$$
\begin{pmatrix} \nu_e \\ \nu_\mu \\ \nu_\tau \end{pmatrix}
=
\underbrace{\begin{pmatrix} 1 & 0 & 0 \\ 0 & c_{23} & s_{23} \\ 0 & -s_{23} & c_{23} \end{pmatrix}}_{\substack{\text{atmospheric, beam} \\ \text{Super-Kamiokande, IceCube,} \\ \text{Opera, T2K, NOvA}}}
\underbrace{\begin{pmatrix} c_{13} & 0 & s_{13}e^{-i\delta_{\mathrm{CP}}} \\ 0 & 1 & 0 \\ -s_{13}e^{i\delta_{\mathrm{CP}}} & 0 & c_{13} \end{pmatrix}}_{\substack{\text{reactor, beam} \\ \text{Double Chooz, Daya Bay,} \\ \text{RENO, NOvA, T2K}}}
\underbrace{\begin{pmatrix} c_{12} & s_{12} & 0 \\ -s_{12} & c_{12} & 0 \\ 0 & 0 & 1 \end{pmatrix}}_{\substack{\text{solar, reactor} \\ \text{Super-Kamiokande, SNO,} \\ \text{KamLAND}}}
\begin{pmatrix} \nu_1 \\ \nu_2 \\ \nu_3 \end{pmatrix}
$$where $s_{ij} = \sin\theta_{ij}$ and $c_{ij} = \cos\theta_{ij}$.

