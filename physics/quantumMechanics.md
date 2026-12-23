# Quantization of light
Can a particle be seen as a wave?

In classical physics we usually treat a particle as a point, but nothing in the definition of a wave forbids describing it as a moving disturbance of mass density. A wave is a propagating change from equilibrium, and a mass distribution that moves through space and evolves fits that description. Mathematically, such a particle is a wave. Its mass is genuinely spread over space, and its evolution is governed by whatever law the density obeys.

Ordinary matter, however, interacts with itself. When two such distributions overlap and exert forces on each other, the result is the familiar particle behavior: collisions, scattering, and trajectories. When they do not interact, they pass through one another and superpose, and the wave phenomena appear. Both descriptions are mathematically consistent. The obstacle is that no one has observed the superposition of ordinary massive matter, because all known massive matter interacts. A hypothetical massive particle that did not interact with ordinary matter(which is actually dark matter), would be a wave in every sense and would show no particle-like behavior toward us. The classical picture is therefore two descriptions for two regimes, and the idea has little work to do.

However, A wave in a fixed medium keeps its speed, even after it exchanges energy and momentum with something else. A particle does not: in a collision its velocity changes. The reason is a constraint. If we describe a particle as a mass disturbance, its mass distribution must additionally stay a single, indivisible whole(This is also the origin of inertia in classical mechanics!), and it is this constraint that lets the velocity change after the collision, because the whole body takes on a new momentum. Remove the constraint, and the mass distribution may be redistributed, divided, or change in total, and the disturbance then behaves like any other wave in a fixed medium, keeping its speed after the collision. Longitudinal waves(or Compressional waves, ex: Sound waves) are the clearest example: the mass density rises and falls from place to place, with no requirement that any portion of the mass keep its identity, and the speed stays fixed.

At its core, treating a particle as a wave—or a wave as a particle—isn't actually a quantum breakthrough. Even in classical physics, a localized wave packet behaves just like a particle carrying momentum and energy, requiring no quantum concepts at all. Therefore, the famous **wave-particle duality** is often a misleading textbook cliché for beginners to memorize.

What quantum mechanics truly discovered isn't duality, but **quantization**—the fundamental limit that physical quantities (like action and energy) cannot be divided infinitely (which classical physics cannot explain it at all). People routinely conflate "quantization" with "particle nature," yet they are fundamentally different: a classical wave packet already mimics a particle, vice versa, whereas quantization enforces a strict "all-or-nothing" rule at a minimum threshold dictated by Planck's constant h.

> [!NOTE]
> - Quantization is a structure of states and values: Its essence is discreteness, meaning that certain physical quantities of a system (such as energy, angular momentum, or electric charge) cannot take arbitrary continuous values, but must exist in discrete integer multiples. Like standing waves on a guitar string that can only produce specific harmonic frequencies, this is purely the result of mathematics and wave boundary conditions—having nothing to do with the existence of "grainy, individual objects."
> - Particle nature is a spatial localization: Rooted in the classical physics intuition of "material substance," it refers to an individual entity that occupies a tiny volume in space, possessing well-defined boundaries and a distinct trajectory.

This restriction **indivisibility** is the true origin behind every bizarre phenomenon in quantum mechanics:

- Probability Waves (Born Rule): A wave spreads continuously across space, yet its energy $(E=hf)$ is indivisible and must be delivered whole to a single point. Since nature cannot split one quantum among multiple locations, the wave's amplitude squared must act as a probability distribution to decide where that single, whole packet gets absorbed.

- Wave Function Collapse: Once that indivisible packet is 100% absorbed at one detector, energy conservation demands that the probability of finding it anywhere else drops instantaneously to zero.

- Uncertainty Principle: Measuring a particle's position precisely requires short-wavelength (high-frequency) light. Because energy cannot be dimmed below a single quantum $(hf)$, even the gentlest possible measurement delivers a massive, indivisible kick to the particle's momentum.

- "All-or-Nothing" Interactions: Because there is no "small change" in quantum energy transactions, interactions are strictly binary. In the photoelectric effect or atomic transitions (like why glass is transparent to visible light), a quantum is either absorbed 100% in a single event or completely ignored—never partially absorbed.

Ultimately, if Planck's constant were zero $(h \to 0)$, energy would be infinitely divisible, and probability waves, collapse, and uncertainty would all vanish back into classical physics.

In hindsight, quantum mechanics revives the classical insight: the particle is a spread-out distribution, and it is that distribution which evolves, spreads, and interferes. What classical physics could not account for was the quantization itself, and the new mathematical structure quantization demands.

The story begins with light, and with the [black-body radiation](http://hyperphysics.phy-astr.gsu.edu/hbase/mod6.html#c1) problem, whose details I will not go into here. Planck(1900) took
```math 
E=hf
```
as a hypothesis, and found that it matched experiment. This was the famous quantization of light energy. A few years later, Einstein(1905) used the same idea to explain the photoelectric effect.

In classical theory, we have 
``` math
\dfrac{dP}{dt} = \dfrac{dE}{ds} = F
```
``` math
\dfrac{ds}{dt} dP = dE
```
then
``` math
v dP = dE
```

For any wave, $v$ depends only on the medium(if it's constant). The integral can therefore be carried out directly, giving
``` math
vP=E
```
This is the famous energy-momentum relation for a wave. Maxwell proved the same relation for electromagnetic waves, by showing that the radiation pressure on a surface equals the energy density of the wave.

A wave can carry energy in the form of an amplitude fluctuation perpendicular to its direction of propagation. As explained earlier, it also carries momentum along the direction of propagation, because the wave exerts an interaction force on ordinary mass.

And once energy is quantized, momentum quantization follows necessarily
``` math
vP=E=hf=h\dfrac{v}{\lambda}
```
So we get the quantization of momentum
```math
P=\dfrac{h}{\lambda}
```

This is because energy is the rate of change of action with respect to time, whereas momentum is the rate of change of action with respect to space

From classical action theory(Hailton-Jacobi), we know
``` math
E = -\frac{\partial S}{\partial t}, \qquad P = \frac{\partial S}{\partial x}
```
and since E=hf, with $$f=\dfrac{\delta n}{\delta t}$$ so more fundamentally, we can get action quantization.

``` math
-\Delta S = \int\; E\,dt = \int\; hf\,dt = h\int\; \frac{\Delta n}{\Delta t}\,dt = nh.
```
# Bohr's theory for hydrogen atom
While Planck and Einstein confined quantization to electromagnetic radiation (light), Niels Bohr(1913)’s pivotal contribution was making the radical ontological leap of extending quantization to matter itself—shattering the classical divide between quantum light and Newtonian matter, and revealing that the very stability of physical substance is governed by discrete quantum rules.

After Planck and Einstein, Planck's constant got used again by Bohr construct his elegant model of the hydrogen atom by using the concept of quantized orbits.

People began to realize that phenomena previously thought to be continuous were actually quantized.

However, Bohr's model had some sincere problems. One and most important one is that: From the model, the electron should fall into nuclear due to continuous radiation emitting from its circular motion(acceleration)?

## de Brogli
Bohr’s model still treated the electron as a classical particle. De Broglie took a bold step forward: if the electron is a wave, then it wouldn’t radiate energy in circular motion — just like a standing wave.

But what kind of wave should the electron be? De Broglie reasoned: like a photon!

He proposed that the electron’s wave-particle relationship mirrors that of the photon, and that Bohr’s quantized orbits are simply standing waves.

## Schrödinger
But what does this “wave” actually mean?
Again, mirror the light! Schrödinger thought.

He assumed that if electron's matter-wave relationship is the same as photon's one, then the wave should mean the same.

First of all, we take a look, what is the meaning of light wave as we known? We know that generally, a electromagnetic wave is like below
```math
E(x, t) = e^{-i(kx - \omega t)}
```

> [!NOTE] 
> We use complex number here. For if you forget what complex number deeply mean, I'll bring your memory back here. First, we have rational number, and then find irrational number which can't be build by rational number. This makes number system expands. This is the definition of real number which can build number line. The reason that number line can be built by real number is that real number geometric can be build by any other real number. So we can conclude that real number is geometric existed number. But here's more, when we solve some algebraic problem, we would find some solution has $\sqrt{-1}$. Intuitively, we would not admit such number exists because we can't build such $\sqrt{-1}$ by any other real number(geometric number) because we can't geometrically find a number in geometric space that has square value of -1. However, again, math is not science(it's a subset of math), we can define what basic axioms is anyway we want as long as the logic derivation keeps.  And it can get and then expands to real number and then expands to complex number. We can say that real number is mostly the number including x^(y). 

E is electric field.

Matter wave should have same form:
```math
\Phi(x, t) = e^{(kx-\omega t)}
```

But what does $\Phi(x, t)$ mean, physically?

An electromagnetic wave itself is indeed a wave but it has no matter-meaning at all, it doesn't tell anything about what behavior(which is the electromagnetic wave's particle form) of photons.(Notice! One electromagnetic wave does not necessarily correspond to one photon)

> [!NOTE] 
> Photons (electromagnetic waves) do not interact with each other directly. While they interact with charged particles, they do not interact with other photons. By analogy, matter waves — if modeled after photons — should not interact with other matter either. (Though they may interact with other entities, we focus here only on matter-matter interaction.)

Although the electromagnetic wave itself doesn’t carry particle meaning, its square does.

Classical electrodynamics tells us that the intensity of a wave is:
```math
I = \dfrac{1}{2} \epsilon_0 c E^2
```

This represents energy per time per area

We also know the energy of a single photon is:
```math
E=hf
```
So $E^2$ is proportional to the **number of photons per time per area**. 

More specifically, the instantaneous energy density is:
```math
u(x, t) = \epsilon_0 E(x, t)^2
```

This gives the energy density at a specific point in space and time — essentially telling us the photon density (photons per unit space) at that space-time point.

If we know the total number $N(t)$ of photons at a specific time $t$. We can have
```math
N(t) = \int{u(x, t) dx} = \int{E(x, t)^2 dx}
```

If the matter wave behaves as light, we can define a matter wave function $\Psi (x,t)$, and write:
```math
N(t) = \int{\Psi(x, t)^2 dx}
```

Now, the interesting part is that the total number N(t) can be one! This is nothing wrong here, when we talk about particle density, we're referring to a statistical average — not a literal count of particles at a point. So something like "0.5 particles per space per time", you're describing a rate or density, not an actual half-particle.

In statistical mechanics, we often deal with average quantities. For example, if 5 particles pass through a surface every 10 seconds, the average rate is 0.5 particles per second.

For Schrödinger, He was trying to describe the behavior of a single particle. So naturally he normalizes the wave function.
```math
\int {\left|\Psi(x, t)\right|^2 dx = 1}
```
$\left|\Psi(x, t)\right|$ this is the famous probability density.


Now we have the meaning of the wave function, we are going to find the equation of motion.


According to matter-wave relationships:
```math
E=hf
```
```math
P=\dfrac{h}{\lambda}
```

we know three things below:
```math
c=f \lambda
```
```math
\omega=2\pi f
```
```math
k=\dfrac{2\pi}{\lambda}
```

which can let this result:
```math
E=\dfrac{h\omega}{2\pi}
```
```math
P=\dfrac{hk}{2\pi}
```

So we can see that energy E is just proportional property to omega. And P is just proportional property to k. so if we want to get momentum from wave function, theoritically we can just differentiate it by x, so that we can let k go appeared from exponential position down!
```math
\dfrac{\partial\Psi(x, t)}{\partial x} = 
```
```math
\dfrac{\partial e^{(kx - \omega t)}}{\partial x} = 
```
```math
k e^{(kx - \omega t)} =  
```
```math
\dfrac{2\pi P}{h} e^{(kx - \omega t)}
```

And now naturally we can and should define an operator call $\hat{P}$ for "getting momentum"
```math
P \Psi(x, t) = \hat{P} \Psi(x, t)
```

so Apparently,
```math
\hat{P} = \dfrac{h}{2\pi}\dfrac{\partial}{\partial x} = i\hbar \frac{\partial}{\partial x}
```

And as for energy E, of course, from the same idea, we can get below:
``` math
\hat{E} = i\hbar \frac{\partial}{\partial t}
```

Now, the idea of Shrodinger is very easy, he just used Energy conservation:
``` math
E = K + V = \dfrac{P^2}{2m} + V
```

And then take the operators into the conservation equation, we can get shrodinger equation:
``` math
i\hbar \frac{\partial}{\partial t}\psi(x,t)
= \left[ -\frac{\hbar^2}{2m}\frac{\partial^2}{\partial x^2} + V(x) \right]\psi(x,t)
```

## Wave Function Collapse
Now we have defined what the wave should look like and what laws it should follow by. Now here comes a problem, when we use experiment to observe the wave, the wave would **collapse** to a certain state(an eigen state) which means it's not superposition no more according to the experiment. 

## EPR paradox
And the famouse Einstein-Bohr debate comes in. In Bohr's view, the theory is complete now, which means quantum mehanics already says everything. 

But Einstein doesn't agree with that. How can that be true according to the classical ideas?

Now we have to talk about two important ideas to keep going what Einstein is trying to argue: 
- **Reality**: things exist even without observing.
- **Locality**: things constrained by spacetime which has a property that speed is limited(light speed)

For Einstein, he thinks that physics should be reality! Which means the moon exists even without your observation. The reality property is what Einstein really cares about. However, in quantum mechanics, take a good notice, it doesn't tell anything real before collapsing! So of course, he think it must not complete.

Einstein proposed EPR paper, he tried to use locality, which is powerfully true according to the authority of relativity, to argues that quantum mechanics has no complete reality. The argument is basically took a pair of entangled particles for example: 

If observer_A who observes particle 甲 and observer_B who observes particle 乙 which entangles with 甲. And when observer_A observes 甲 as 1, observer_B observes 乙 as 0.

If observer_A observes particle 甲, particle 乙 immediately got known. According to locality, particle 乙 doesn't got influenced by this obvervation, so particle 乙 must be an already existed reality. However, quantum mechanics can only give probability of the result and not the real reality. So quantum mechanics is not complete. There must be some hidden variables that can reveal the result with reality.

Briefly, the EPR logic is like below:
- Step 1: Suppose locality is true(甲 doesn't influenced 乙 immediately)
- Step 2: Because Obvervation of 甲 can make sure the prediction of 乙, so 乙 must be pre-existed reality.
- Step 3: Quantum mechanics doesn't give what existed before observation.
- Step 4: Quantum mechanics can't predict something can be predicted(乙 is pre-existed), so quantum mechanics is not complete. 

There's one more thing need to be mentioned, Einstein did define what reality really means, we call it **Criterion of Reality**: If, without in any way disturbing(because it must travel under speed of light) a system, we can predict with certainty (i.e., with probability equal to unity) the value of a physical quantity, then there exists an element of physical reality corresponding to this physical quantity.

Briefly, this criterion means "certainly prediction without outside disturbing is equivalent to pre-existed reality(粗略來說就是能預測即表示預存), vice versa"

So particle 乙 is pre-existed, so a complete theory should be able to predict certainly of 乙 before even observing it. Quantum mechanics can not so it's not complete.

The whole EPR is logically perfect. Bohr's argument for that, unforturnately is very weak and unclear and falling into circular argument. For example, A famouse One of his debates is with the idea on the EPR's reality Criterion has some flaw. He did admit that **disturbance**(relativity information transfer) doesn't happened to 乙, but influence from 甲 to 乙 does exist! So you can't say nothing indluced 乙.

This argument of Bohr is failed! Because he didn't explain and define what "influence" is. According to Einstein, any disturbance should include Bohr's so called influences.

Well, actually, in logic, you have to agree one of two statements below is true to make QM complete.
- admit that non-locality exists
- unobserved objects is objectively reality.

This mean Locality or Reality, you have to abandon at least one of them to make QM complete.

Bohr didn't. So his disprove didn't work actually, though he won in public opinion back then.

So, in the end, EPR's logic is that you have to chose one of two philosphical structures below: 
- locality+reality->QM_non-complete
- QM_complete+(locality XOR reality)

Copenhagen intepretation chose the second one. However, Einstein chose the first one and think that there must be some hidden variables should be put into QM to make it complete.

Notice here, when we talk about **hidden variables**, we have to distinguish two below:
- New basic physics law that human haven't discovered.
- Math structure inside all physics laws that human have already discovered.

Well, I think Einstein prefer the second one, because if he choses the first one, then the whole logic would be non-falsifiable. Because you can't argue something that is not even discovered or it's not science anymore.

## Guide wave theory
The most famouse hidden variable theory was first proposed by De-Broile, and constructed By Bohm, which is the famous Guide wave theory. Bohm did nothing special about the math structure, but give the theory a new way of viewpoint to make reality hold. So my point of view, I would call it a different interpretation. He sees two things as reality:
- matter wave is a field with reality and it does something to particles. 
- particle's position Q(t) is reality and continuous. (this is the hidden variable)

See a matter wave a field is totally fine in both physics and math. Because a field is just a function F(x), as long as x is some space domain coordinate parameter. The key is the "reality".

As long as we define Q(t) is reality. So velocity operator doing on wave function and then we get velocity, we should say this velocity is also reality.

``` math
\textbf{Velocity operator:}
\qquad
\hat{\mathbf v} =
\frac{\hat{\mathbf p}}{m} = -\frac{i\hbar}{m}\nabla
```

``` math
\textbf{Local velocity field:}
\qquad
\mathbf v(\mathbf x,t) = \frac{ \mathrm{Re} \left( \psi^*\hat{\mathbf v}\psi \right)}{|\psi|^2}
=
\frac{\hbar}{m} \mathrm{Im} \left( \frac{\nabla\psi}{\psi} \right)
```

``` math
\boxed{\frac{d\mathbf Q}{dt} = \mathbf v(\mathbf Q,t)}
```

``` math
\textbf{Guidance equation:}
\qquad
\boxed{ \frac{d\mathbf Q}{dt} = \mathbf v(\mathbf Q,t) = \frac{\hbar}{m} \mathrm{Im} \left( \frac{\nabla\psi}{\psi} \right)_{\mathbf x=\mathbf Q}}
```

## Decoherence (part 1)
This idea is very important, because it somehow replace "collapse" idea in modern physics. Most modern quantum interpretation use this idea as basic rule, like New Coppenhagen, multiple-universe, and other lot. 

Well, first of all, we are gonna talk about what is **Coherence**. Roughly speaking, coherence is just "how stablized is the phase difference between waves components in a whole wave". In phenomenon, if a wave that has coherence, it would have some counstructive interference or destructive interference phenomenon. The details about coherence would be discussed latter in Decoherence part 3.

[!NOTE] 
Remember, coherence is not a yes, or no, you can't say if they have coherence or not. You can only say how much coherence they have. In physics and math, it has a strict definition. But we are not gonna talk bout this here.

The main core idea of decoherence is very simple, it's actually just ENTANGLEMENT that makes coherence gone(or tend to be less and less).

Suppose, After the original wavefunctions $\Phi_A$ and $\Phi_B$ of systems A and B become entangled, A and B can no longer be discussed independently. The two systems form a new joint system with a joint wavefunction, and we must base our description on this combined system.

The Decoherence theory just says that every system would finally interact and entangle with Environment(universe) and finally no coherence affect last when we observe system.

There are three common product symbol used in quantum mechanics when we treat wave functions as vectors, we are gonna use these symbol latter.

- tensor product, this one is very important, it's the key idea of entanglement. Conceptually, tensor product $A \otimes B \in V \otimes W$ with $\boxed{A \in V,\qquad B \in W}$ for V and W are all themself own vector spaces:
``` math
\boxed{|A\rangle \otimes |B\rangle=|A\rangle |B\rangle}
\quad\text{tensor product}
```
Moreover, basically, tensor product is just linear version of **Cartesian Product** which is a set theory product with a set output, for example A={1, 2}, B={3, 4}, then AXB is {(1, 3), (1, 4), (2, 3), (2, 4)}. The difference between () and {}, is that the first one is ordered. The tensor product of A and B(if take A and B as vectors), then the result is just (1*3, 1*4, 2*3, 2*4). Remember, it doesn't have to be in the form of matrices as long as you can make it label clearly which element is from A or B. Matrices are just a more visually human-friendly represent things. Moreover again, if you turn linear algebra vectors point of view back to wavefunctions, you'll find that
``` math
\boxed{
\Psi(x,y)=\psi_A(x)\psi_B(y)
\iff
|\Psi_{AB}\rangle
=
|\psi_A\rangle\otimes|\psi_B\rangle
}
```
The left side and right side EQUIVALENTLY mean the same thing! And if $\Psi(x, y) \neq \psi_A(x)\psi_B(y)$ then it means the system entangled(we'll talk about entanglement latter soon). This is a necessary consequence of representing quantum states as vectors and the linear-algebraic structure of the tensor product.


- inner product, this is application of idea of projection, when you let a vector A do inner product with suppose, eigen vector $e_x$. Then the final value would be the projection length of vector A on the direction of $e_x$:
``` math
\boxed{\langle A|B\rangle}
\quad\text{inner product}
```

- outer product, It constructs a linear transformation which means the product result is not a value or a vector but an operator. The outer-production of A and B is an operator, acting on any vector X, takes the component of X along B and uses that scalar to scale the vecotr A. Carefully, this is not the same as the **cross product** we learned in middle school. In chinese math education, they often mixed the term "cross product" and "outer product" together, but they are not the same at all in term of English:
``` math
\boxed{|A\rangle\langle B|}
\quad\text{outer product}
```

Okay, because decoherence idea is based on entanglement, we have to understand what exactly entanglement is here. Mathematically, it actually means the combinational wave function of whole system which includes A system and B system cannot be written separately with tensor product.
``` math
\boxed{
|\Psi_{AB}\rangle \neq |\Psi_A\rangle \otimes |\Psi_B\rangle
}
```
This means you cannot separately talk about $\phi_A$ and $\phi_B$. Because A and B mix each others. Moreover, just like we've talked earlier, we know this:
``` math
\boxed{
\Psi(x,y)=\psi_A(x)\psi_B(y)
\iff
|\Psi_{AB}\rangle
=
|\psi_A\rangle\otimes|\psi_B\rangle
}
```
The reason we call A and B indepedently separated is pretty much the same idea as probability theory, they are actually mathematically same structure deep inside.
``` math
P(x, y) = P_A(x)P_B(y)
```
In this case, we call x, y are independently random variables.

To get things deeper, we know this below
``` math
P(x or y) = P(x)+P(y)
```
``` math
P(x and y) = P(x)*P(y)
```
Notice here, when you write down $P(x or y) = P(x)+P(y)$, you have already see A and B as **disjoint**, means A set and B set are totally counts into the problem. This mean if you have candy packages A and B, when you say "A or B", you have taken count all the candies in A and B together!

Moreover, **or** in set theory is **Union** which is written as $A \cup B$. Foundamentally, **Addition** is to 'OR' as measurement is to existence—the '+' sign is just the numerical shadow cast by the logical '∪'. They are the same substance, expressed in different tongues.

This idea is totally can be transfer into wave theory. When you have two waves superposite each other, you can see the situation as "or" mathematically structurely.

Similar idea can be used in 'AND' logic as well! when you say "A and B", you are actually doing combination of A and B in set theory, which is **Intersection** '∩', so as naturally "multiplication"! Moreover, you can use Cartesian product to operate it! 

And this makes perfect sense that when we say that $\psi_A$ and $\psi_B$ are separately independent with each other, they can be written into a simple multiplication!
``` math
\Psi(x, y) = \psi_A(x) \psi_B(y)
```
The multiplication conlusion is not just for wave. It can be anything else! But, in here, we only talk about wave function here.


## Decoherence(part 2)
But wait a second! How do we have entanglement? I mean what produces entanglement at first?

For now, we have already know what entanglement is, but exactly cause entanglement physically?

Well, Suppose we have two system A and B, you can write Hamiltonian of combinational system as:
``` math
H = H_A+H_B
```
Because $H_A$ and $H_B$ are totally separated, so the final wave function of whole system can be written as this:
``` math
\boxed{
|\Psi_{AB}\rangle = |\Psi_A\rangle \otimes |\Psi_B\rangle
}
```
This means that $\Psi_A$ and $\Psi_B$ can be separately talked about. which mean you have two subsystems $\Psi_A$ and $\Psi_B$ without any problem.

But now, if there is interaction between two systems A and B, the situation becomes like
``` math
H = H_A+H_B+H_int
```

Mostly, we would write it as interaction potential
``` math
H = H_A+H_B+V_int(q_A, q_B)
```
If the interaction potential $V_int$ mixed so deep, so the resulting state cannot be expressed as $\Psi = \psi_A \otimes \psi_B$, naturally, it just causes the so called entanglement here.

## Decoherence(part 3)
We have ideas about entanglement and what causes entanglement. Now, we are gonna talk about how entanglement lower the value of coherence.

When system S entangles with environment E. And you focus observation on S or E, you would see that the coherence is getting lower. This is called Decoherence as we know.

We have roughly talked about coherence. Now, we are gonna define precisely about what **coherence** is. For example, the simplest situation, System S, suppose we have two components of wave with basises:
``` math
|\psi\rangle=\frac{1}{\sqrt{2}}\left(|0\rangle+e^{i\phi}|1\rangle\right)
```
If $\phi$ is constant, then it means the phase difference is stablized, we define it as coherence is 1 here which means perfect coherence.

But of couse, we can have infinity components, so how do we represents the stablization of the phase difference here? It turns out, we use statisics. 

Well, I came up with an obvious idea that uses standard deviation of all the possible phase difference

When the system S entangles with environment E, We suppose the final state(we are choosing a particular model/form of the interaction to illustrate what entanglement does. We are not claiming that this is the unique form that every system–environment interaction must produce.) would like this below that can't be separately cleanly with 0 and 1: (It uses tensor product here. Obviously, it means combination of two vectors, very reasonable)
``` math
|\Psi\rangle_{SE}
=
\frac{1}{\sqrt{2}}
\left(
|0\rangle |E_0\rangle
+
e^{i\phi}|1\rangle |E_1\rangle
\right)
```

Now, you can't say that $|0\rangle$ and $|1\rangle$ are eigenstates of the whole $\langle\Phi\rangle_{SE}$ system any more. The eigenstates are $|0\rangle |E_0\rangle$ and $|1\rangle |E_1\rangle$

However, how this even leads to the result that $|0\rangle$ and $|1\rangle$ are not coherent with each other?

Well, again, to totally understand this, we need to clearly define what **coherent** actually is.

When we say "coherent", we actually mean the phase is stable between two or multiple waves. For example, in $|\Psi\rangle = \dfrac{1}{\sqrt{2}}\left(|0\rangle+e^{i\phi}|1\rangle\right)$, we know $|0\rangle$ and $|1\rangle$ are coherent to each others but what does that mean?

From mathematical point of view, the phase information is hidden inside the amplitudes of two waves. Physically, how do we know if two waves even have phase difference? It's actually simple, observing the addition of their amplitude. 

In system S, we do this below:
``` math
1+e^{i\phi}
```
then 
``` math
|1+e^{i\phi}|^2 = 2 + 2 cos\phi
```
The cross term
``` math
2 cos\phi
```
That is the phase effect for amplitude addition.


Now the environment enters
``` math
|\Psi\rangle_{SE}
=
\frac{1}{\sqrt{2}}
\left(
|0\rangle |E_0\rangle
+
e^{i\phi}|1\rangle |E_1\rangle
\right)
```
When we focus to measure system $S$ with addition, the relevant amplitude is now
``` math
||E_0\rangle + e^{i\phi}|E_1\rangle|^2 = \langle E_0|E_0\rangle + \langle E_1|E_1\rangle + e^{i\phi}\langle E_0|E_1\rangle + e^{-i\phi}\langle E_1|E_0\rangle
```

Obviously, the phase effect here is
``` math
e^{i\phi}\langle E_0|E_1\rangle + e^{-i\phi}\langle E_1|E_0\rangle
```

Suppose $|E_0\rangle$ and $|E_1\rangle$ are orthogonal to each other, then
``` math
\langle E_0|E_1\rangle = \langle E_1|E_0\rangle = 0
```

makes the phase effect gone!

But you may think like hold a second, what if $\phi=0$ at the first place? That makes phase term goes to 0, too. However, it still counts as having phase effect, so what's going on here?

The key idea is that you have to understand the direction of phase. 

Well, in complex plane, every complex number(including real number) is a vector. With operation of addition, substraction, etc. So even $\phi=0$, it still has phase effect. 

A more pratical conclusion would be like this: changing the relative phase does not change the observable

The problem is that when the situation becomes like $|\Psi\rangle_{SE}$, if you sum all the coefficient of the it. You'll find the result is not following the rules in complex plane. It's actually something like a statistical result of summation of all the possible direction(phase) of vectors which makes phase effect gone. 

For $\phi=0$ as an example, you'll find that $(||0\rangle+|1\rangle)/\sqrt(2)| = 1$ and $(||0\rangle-|1\rangle)/\sqrt(2)| = 0$. The direction of complex number is there still. However, for $\Psi\rangle_{SE}$ 

``` math
|\dfrac{1}{\sqrt{2}}(|E_0\rangle + e^{i\phi}|E_1\rangle)|^2 = \dfrac{1}{2}(\langle E_0|E_0\rangle + \langle E_1|E_1\rangle + e^{i\phi}\langle E_0|E_1\rangle + e^{-i\phi}\langle E_1|E_0\rangle) = \dfrac{1}{2}(\langle E_0|E_0\rangle + \langle E_1|E_1\rangle) = 1/2
```

The result is different(the classical probability result) from the simple complex one prevoiusly!









When you only focus on system S itself, you mathematically get this:
``` math
\rho_S
=
\mathrm{Tr}_E
\left(
\rho_{SE}
\right)
=
\mathrm{Tr}_E
\left(
|\Psi\rangle\langle\Psi|
\right)
=
\sum_{k} {\langle E_k | \rho_{SE} | E_k \rangle}
=
\langle E_0 | \rho_{SE} | E_0 \rangle + \langle E_1 | \rho_{SE} | E_1 \rangle 
=
\frac{1}{2}
\left(
|0\rangle\langle0|
+
|1\rangle\langle1|
+
\langle E_1|E_0\rangle |0\rangle\langle1|
+
\langle E_0|E_1\rangle |1\rangle\langle0|
\right)
```

Here we call $\rho$ **density operator**. For example, $\langle0|\rho_S|0\rangle$ means the component density of $\langle0\rangle$ of whole System S. When want to find $\rho_S$, we are actually finding $\rho_S = \sum_{k} {\langle E_k|\rho_{SE}|E_k\rangle}$ which is directly tring to extract the effect of E.

Decoherence makes this:
``` math
\langle E_0|E_1\rangle \approx 0
```

so 
``` math
\rho_S
\approx
\frac{1}{2}
\left(
|0\rangle\langle0|
+
|1\rangle\langle1|
\right)
```



# others temp notes
Locality is based on relativity. There's nothing to reject. But Reality Criterion, Bohr says it is a wrong axiom in the first place. He thinks **prediction with certainty without disturbing** can't be seen as **pre-existing reality**. This mean if you can predict moon is there(and it is there) doesn't mean the moon is pre-existing.

Well, in the end, in their philosophy worldview, they actually accept different axioms:
Einstein's Axioms:
- locality
- reality criterion
Bohr's Axioms(only locality):
- locality

The debate is very important, because if Einstein's idea is right, then the universe is somehow certainly predicted, but if Bohr is right, that means the universe is really uncertainty.

Here's an important thing. If something has reality, then it must have locality. Because special theory of relativity which declare locality is silently and defaultly based on Realism. And so if something has no reality, then it doesn't have to have locality anymore because it doesn't have to be stricted by relativity anymore.

In Bohr argues that physics quantities is not reality which means they are all not certain, or more frighenly, not even exist, until you observe them. So of course, the concept of entangling particles collapse doesn't violate the law of speed of light because the particles physics properties(including location, mass, brabra) not even exist, so we can't say that information transfer faster than speed of light, because we can't even locate the particles.

In Einstein's idea. Everything is local which means everything needs space and time to travel(Everything). And we know that the limit of speed of light is a property of spacetime. So everything is constrainted by speed of light. He called this property **locality**.

So When observer_A observes, 乙 immediate collapse. This is not local.

Well, however, according to **Old Copenhagen Interpretation**, the probability is real random, but wave function is not real! It's just a math tool to describe this random probability. It means that **probability density**(wave function) is not a real physical quantity but just a math tool. And so, the idea of Collapse which based on wave function is not physical real, either. So it doesn't violate relativity(**locality**).

Noticed here, When we talk about "real random probability", it means Bohr declares that random is real physics, not just math tool. In classical probability theory, everything is decided. It is just that we don't have enough information to decide it yet. But Bohr declares that matter random is real undecided. Which means you have no way to know the information, before revealing the result. Notice again, you can't declare that something is decided and also we can't find any information to decide it, because if so, then that thing is real undecided. For quantum mechanics matter wave, Born declare(or define it in quantum mechanics) that matter wave probability is real undecided, which means there's no way from any respect you can decide it before reveal. But he thinks that probability density(wave function) is fake(just a tool to describe real)

More specifically, Again, back to the observers, when observer_A observes 乙 as 1, observer_B observes 乙 as 0. But observer_B has no idea who start the collapse. It means observer_B can't figure out it's him that starts collapse or observer_A start the collapse. For observer_B, the probability density of observing 乙 as 1 or 0 is no different than the situaton that collapse hasn't happen yet. So you see, no information transfering here! Observer_B receive nothing from Observer_乙, because he doesn't know anything from observer_Y.







If we have two particles entangle each other, because the collapse happened to the one whole wave function. Two particles should collapse at the same time because they are just the result of one whole wave function. 

But if two particles are very distant, like thousands of light years away from each other. Then wouldn't that the sudden collapse between two particles violate the law of speed of light?
