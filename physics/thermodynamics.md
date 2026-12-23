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
