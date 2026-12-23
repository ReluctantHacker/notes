# Classical thermodynamics
## The First law
In classical theory, to keep discussing, we must define **heat** first, as the system's remaining energy difference once mechanical energy difference is excluded.

In short, heat is this:
``` math
dQ = dE_{system}-dW
```

Which is the exactly the first law.

> [!NOTE] 
> The reason we write $$dQ = dE - dW$$ rather than $$dE - dE_{\text{mechanics}}$$ is that every change in mechanical energy is fundamentally driven by work. Although classical mechanics rarely emphasizes this explicitly, it is a crucial concept: any change in potential or kinetic energy must be caused by work. For instance, an object gains gravitational potential energy because you do work against gravity, storing that energy in the gravitational field. Similarly, a spring gains elastic potential energy when you do work against the spring force. Conversely, when an object loses gravitational potential energy, gravity is doing work to release that stored energy into kinetic energy.

However, be careful, if you zoom all the way down to individual particles, heat ceases to exist—there is only pure mechanical energy. Therefore, heat only exists because we impose a continuum limit (coarse-graining) that blurs out microscopic degrees of freedom. Without that hypothesis, "mechanical energy" would swallow everything, leaving zero residual to call "heat." In classical, we don't have this problem.

## Thermal-equilibrium
When there is no heat exchange between two systems (dQ = 0), they are said to be in **thermal equilibrium**, which defines the two systems as having the same **temperature**. Temperature is defined precisely this way—which is why we had to define heat first: without heat, you cannot define thermal equilibrium, and without thermal equilibrium, you cannot define temperature.

## The Zeroth law
Thermal equilibrium alone defines what it means for two temperatures to be equal. However, if we want to establish an objective standard by choosing a reference system (a thermometer) to measure temperature, a logical gap appears: if system A is in thermal equilibrium with the standard $$T_A = T_{\text{std}}$$ and system B is also in equilibrium with the standard $$T_B = T_{\text{std}}$$, we would conclude that $$T_A = T_B$$. Yet, without further guarantee, we cannot be sure that A and B won't exchange heat when placed in direct contact—which would mean $$T_A \neq T_B$$, creating a contradiction. The Zeroth Law of Thermodynamics (if A is in equilibrium with B, and B with C, then A is in equilibrium with C) is the exact axiom needed to close this logical loophole, making a universal temperature scale possible.
> [!NOTE]
> Historically, the First and Second Laws were already established in the 1850s. By the 1930s, physicists realized that without first proving temperature exists as a valid, transitive property, the First and Second Laws lacked a logical foundation. Because the numbering of the existing laws was already set in stone, Ralph H. Fowler named this foundational axiom the Zeroth Law so it could sit logically before the First Law.

## Ideal gas
At this point, heat $$\delta Q$$ and temperature T) are merely newly invented concepts created to preserve energy conservation beyond classical mechanics. However, as isolated definitions, they remain disconnected from the physical quantities we already know—such as volume V, pressure P, and amount of substance N.

Therefore, the next fundamental step is not just bookkeeping energy, but discovering how these new thermal quantities interact with and influence existing classical variables. Establishing these constitutive relationships (equations of state) is essential to anchor "heat" and "temperature" to the physical world and understand how non-mechanical energy changes affect a system's macroscopic mechanical behavior.



# chapters notes

Classical Thermodynamics

1. Thermodynamics Basics. Introduces core definitions, continuum limits, units, temperature scales, and the zeroth law.
2. State Equations. Examines ideal gas laws, van der Waals real gases, P-v-T surfaces, expansivity, and compressibility.
3. First Law. Defines configuration work, dissipative work, adiabatic processes, internal energy, and heat.
4. First-Law Applications. Covers heat capacity, Mayer's relation, enthalpy, latent heats, and adiabatic work.
5. First-Law Consequences. Explores the Gay-Lussac-Joule and Joule-Thomson experiments alongside heat engines and Carnot cycles.
6. Second Law. Establishes entropy principles and the formal statements of the second law.
7. Second-Law Applications. Evaluates reversible and irreversible entropy changes, T-s diagrams, Tds equations, and free expansion.
8. Thermodynamic Potentials. Introduces Legendre transforms, Maxwell relations, Helmholtz and Gibbs functions, phase transitions, and stability.
9. Open Systems. Analyzes chemical potential, phase equilibrium, the Gibbs phase rule, chemical reactions, and mixing.
10. Third Law. Presents third-law statements, cooling methods, and low-temperature consequences.

Statistical Mechanics

11. Kinetic Theory. Models molecular collisions, mean free path, and gas effusion.
12. Statistical Thermodynamics. Introduces probability distributions, microstates, and statistical ensembles.
13. Quantum Statistics. Contrasts classical Maxwell-Boltzmann counting with quantum statistical rules.
14. Ideal Gases. Derives partition functions, speed distributions, equipartition, mixing entropy, and Maxwell's demon.
15. Diatomic Gases. Quantizes vibrational, rotational, and electronic modes to determine heat capacity.
16. Solids. Compares Einstein's and Debye's models for solid heat capacity.
17. Magnetism. Covers paramagnetism, spin-1/2 systems, adiabatic demagnetization, negative temperatures, and ferromagnetism.
18. Bose-Einstein Gases. Examines blackbody radiation, photon gases, Bose-Einstein condensation, and liquid helium.
19. Fermi-Dirac Gases. Explores Fermi energy, chemical potential calculations, conduction electrons, and white dwarf stars.
20. Information Theory. Connects Shannon uncertainty and maximum entropy to thermodynamic laws and Maxwell's demon.
