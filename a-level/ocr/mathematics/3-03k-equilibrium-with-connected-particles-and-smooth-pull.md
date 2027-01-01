**Specification:** OCR A Level Mathematics A H240 — 3.03k Equilibrium with connected particles and smooth pulleys (Forces and Newton's laws).

## What you need to know

**Analogy:** connected particles are like two people holding a rope that passes over a pulley: the rope pulls each person with the same force, and when one moves down the other moves up by the same amount. If the two people weigh the same, nobody moves. They balance.

### The standard model for connected particles

In OCR mechanics, particles joined by a string over a pulley are modelled with these assumptions:

| Assumption | What it means in the calculation |
|---|---|
| Light string | The string has no mass, so the string itself adds no weight. |
| Inextensible string | The string cannot stretch, so both particles move with the same magnitude of acceleration $a$. |
| Smooth pulley | No friction at the pulley axle, so the tension $T$ is the same on both sides of the pulley. |
| Particle | No rotation and no toppling; all forces act at one point. |

**Tension** is the pull in a string, measured in newtons (N). When the string is light and the pulley is smooth, one symbol $T$ can be used for both particles. That single shared $T$ is what links the equations for the two particles.

Weight is a force: a particle of mass $m$ has weight $W=mg$, with $g=9.8\ \text{m/s}^2$ at the surface of the Earth. Mass is in kilograms (kg); weight is in newtons (N).

### Equilibrium with connected particles

**Equilibrium** means the resultant force on every particle is zero, so $a=0$. Connected particles in equilibrium have two extra conditions:

1. The tension is the same throughout the light string.
2. Each particle balances its own forces.

For two particles hanging on either side of a smooth pulley:

$$m_1 g = T = m_2 g,$$

so $m_1=m_2$. The masses must be equal.

For a particle on a smooth incline connected over a smooth pulley at the top to a hanging particle, resolve along the slope:

1. Particle of mass $m_1$ on the slope: the weight component down the slope is $m_1 g\sin\theta$; the tension $T$ pulls up the slope. Equilibrium: $T=m_1 g\sin\theta$.
2. Hanging particle of mass $m_2$: equilibrium gives $T=m_2 g$.
3. Equate the two expressions for $T$: $m_2=m_1\sin\theta$.
4. Perpendicular to the slope, only the normal reaction $R$ and the component $m_1 g\cos\theta$ act, so $R=m_1 g\cos\theta$.

Notice that $\sin\theta<1$ unless $\theta=90^\circ$, so the hanging mass must be smaller than the mass on the slope.

### Method: connected particles that move

1. Draw a separate force diagram for each particle.
2. Decide the direction of motion (for example: the heavier hanging particle moves down, so the other moves up). Take that direction as positive for each particle.
3. In each diagram, write $T$ in the positive direction and the opposing force (weight component, weight or resistance) in the negative direction.
4. Write $F=ma$ for each particle, with the same value of $a$ for both.
5. Add the two equations to eliminate $T$ and solve for $a$.
6. Substitute $a$ back to find $T$. Check that $T>0$.

For two hanging masses $m_1>m_2$ over a smooth pulley, with $m_1$ moving down:

$$m_1 g-T=m_1 a,\qquad T-m_2 g=m_2 a.$$

Adding gives $(m_1-m_2)g=(m_1+m_2)a$, so

$$a=\frac{(m_1-m_2)g}{m_1+m_2}.$$

For a hanging mass $m_2$ connected over a smooth pulley to a mass $m_1$ on a smooth horizontal table:

$$m_2 g-T=m_2 a,\qquad T=m_1 a,$$

so $a=\dfrac{m_2 g}{m_1+m_2}$ and after substitution $T=\dfrac{m_1 m_2 g}{m_1+m_2}$.

## Key terms

| Term | Meaning |
|---|---|
| Connected particles | Two or more particles joined by a string, rod or contact. |
| Light | Has no mass, so it adds no force. |
| Inextensible | Cannot stretch, so connected particles share the same magnitude of acceleration. |
| Smooth pulley | A pulley with no friction at its axle, so tension is the same on both sides. |
| Tension ($T$) | The pull in a string, measured in newtons. |
| Weight ($W=mg$) | The gravitational force on a mass, measured in newtons. |
| Normal reaction ($R$) | The contact force perpendicular to a surface. |
| Equilibrium | Resultant force is zero, so the particle stays at rest or moves at constant velocity. |
| Inclined plane | A flat surface slanting at angle $\theta$ to the horizontal. |
| Resultant force | The single force that has the same effect as all the forces together. |
| $F=ma$ | Newton's second law: resultant force $=$ mass $\times$ acceleration. |
| Particle model | Treats the object as a point, so rotation is ignored. |

## Worked examples

### Example 1: two masses over a smooth pulley

Particles of mass 3 kg and 2 kg are connected by a light inextensible string that passes over a smooth pulley. The system is released from rest. Find the acceleration and the tension in the string.

1. The 3 kg particle moves down and the 2 kg particle moves up with the same acceleration $a$. The tension $T$ is the same on both sides. (M1)
2. 3 kg particle: $3g-T=3a$. 2 kg particle: $T-2g=2a$. (M1)
3. Add: $3g-2g=5a$, so $a=\dfrac{g}{5}=\dfrac{9.8}{5}=1.96\ \text{m/s}^2$. (A1)
4. $T=2(g+a)=2(9.8+1.96)=23.52\ \text{N}$, so $T=23.5\ \text{N}$ (3 s.f.). (A1)

### Example 2: equilibrium on a smooth slope

A particle of mass 2 kg rests on a smooth plane inclined at 30° to the horizontal. A light inextensible string parallel to the slope passes over a smooth pulley at the top of the slope and carries a hanging particle of mass 1 kg. Show that the system is in equilibrium, and find the tension and the normal reaction on the 2 kg particle.

1. Weight component down the slope on the 2 kg particle: $2g\sin30^\circ=2(9.8)(0.5)=9.8\ \text{N}$. (M1)
2. The hanging particle is in equilibrium, so $T=1g=9.8\ \text{N}$. (M1)
3. The two forces along the slope are equal and opposite ($9.8\ \text{N}$ up and down the slope), so the resultant along the slope is zero and the system is in equilibrium. (A1)
4. Perpendicular to the slope: $R=2g\cos30^\circ=19.6(0.86603)=16.97\ \text{N}$, so $R=17.0\ \text{N}$ (3 s.f.). (A1)

### Example 3: smooth table and hanging mass

Particles of mass 3 kg and 2 kg are connected by a light inextensible string. The 3 kg particle hangs freely. The 2 kg particle rests on a smooth horizontal table, with the string horizontal, passing over a smooth pulley at the table edge. Find the acceleration and the tension.

1. Both particles have the same acceleration $a$: the 3 kg particle moves down, the 2 kg particle moves towards the pulley. (M1)
2. 3 kg particle: $3g-T=3a$. 2 kg particle: $T=2a$, because the table is smooth so there is no friction. (M1)
3. Add: $3g=5a$, so $a=\dfrac{29.4}{5}=5.88\ \text{m/s}^2$. (A1)
4. $T=2a=11.76\ \text{N}$, so $T=11.8\ \text{N}$ (3 s.f.). (A1)

### Example 4: find the hanging mass for equilibrium

A block of mass 4 kg rests on a smooth plane inclined at 20°. It is held in equilibrium by a light inextensible string parallel to the plane. The string passes over a smooth pulley at the top and is attached to a hanging mass of $m$ kg. Find $m$.

1. For the block, along the slope: $T=4g\sin20^\circ$. (M1)
2. For the hanging mass, in equilibrium: $T=mg$. (M1)
3. Equate: $mg=4g\sin20^\circ$, so the $g$ cancels: $m=4\sin20^\circ=1.368\ldots$ (A1)
4. $m=1.37$ kg (3 s.f.). The answer is a mass, so the unit is kg. (A1)

## Exam technique and mark-scheme wording

- "Show that the system is in equilibrium": write the two equilibrium equations, one per particle, with the same symbol $T$, and state that the forces along the line are equal and opposite. A single equation $m_2=m_1\sin\theta$ with no working usually scores only the method mark.
- "Find the acceleration": M1 for $F=ma$ on each particle (usually one M1 per particle), A1 for $a$ in $\text{m/s}^2$, then A1 for $T$ in N.
- "Find the tension": work from the particle with fewer unknowns, for example $T=m(g-a)$ for a hanging particle accelerating down, or $T=m(g+a)$ if it accelerates up.
- "State one modelling assumption you have made": light inextensible string, smooth pulley, particle model. Name the assumption; do not just say "the model is simple".
- "Criticise the model" / "explain the effect of a real pulley": name the assumption, say how it fails, say the direction of the effect. Example: a real pulley has friction at the axle, so the tension is larger on the side that pulls the pulley round and the acceleration is less than the model predicts.
- Do not leave $g$ in the answer when a number is asked for; use $g=9.8\ \text{m/s}^2$ and give 3 s.f. with units.

## Common examiner mistakes

1. Using different accelerations for the two particles when the string is inextensible. Correct: one value of $a$ for both.
2. Using two different tensions on the two sides of a smooth pulley. Correct: the same $T$ on both sides.
3. Adding the two weights for two hanging masses. Correct: the driving force is $(m_1-m_2)g$; the weights act in opposite directions along the string.
4. Assuming the tension equals the weight of the hanging particle while the system accelerates. Correct: $T=m(g-a)$ when it accelerates down, $T=m(g+a)$ when it accelerates up.
5. Setting $T=mg$ for the particle on the slope in equilibrium. Correct: $T=mg\sin\theta$ along the slope.
6. Forgetting that equilibrium on a slope needs $m_2=m_1\sin\theta$, not $m_1=m_2$.
7. Writing $R=mg$ on an inclined plane. Correct: $R=mg\cos\theta$ when no other force acts perpendicular to the plane.
8. Mixing mass in kg with weight in N in the same equation.

## Self-check quiz

1. State what is meant by (a) a light inextensible string, (b) a smooth pulley.
2. Particles of mass 5 kg and 3 kg hang on either side of a smooth pulley, joined by a light inextensible string. Find the acceleration and the tension.
3. A block of mass 2 kg rests on a smooth plane inclined at 25°, held in equilibrium by a light string parallel to the plane. The string passes over a smooth pulley at the top and is attached to a hanging mass $m$. Find $m$.
4. A 4 kg block on a smooth horizontal table is connected by a light inextensible string over a smooth pulley at the table edge to a hanging 2.5 kg particle. Find the acceleration and the tension.
5. Explain why the tension in a light inextensible string is the same on both sides of a smooth pulley.
6. A 5 kg block rests on a smooth plane inclined at 35°. It is connected by a light string, parallel to the plane, over a smooth pulley at the top to a hanging 2 kg particle. State, with a calculation, which way the system moves. Then find the acceleration and the tension.
7. Particles of mass 6 kg and 4 kg hang on either side of a smooth pulley. Find the tension in the string and the force exerted by the string on the pulley axle.
8. A student says "the tension is 20 N because the hanging mass is 2 kg". Explain why this is wrong when the system accelerates at $1\ \text{m/s}^2$.

```youtube
id: _-9iPu-MqFQ
title: Pulleys - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. (a) Light: the string has no mass. Inextensible: the string cannot stretch, so both particles have the same magnitude of acceleration. (b) Smooth pulley: no friction at the axle, so the tension is the same on both sides. (2 marks)
2. $5g-T=5a$ and $T-3g=3a$ (M1). Add: $2g=8a$, so $a=2.45\ \text{m/s}^2$ (A1). $T=3(9.8+2.45)=36.75\ \text{N}$, so $36.8\ \text{N}$ (A1).
3. $T=mg$ and $T=2g\sin25^\circ$ (M1). So $m=2\sin25^\circ=0.845$ kg (A1).
4. $2.5g-T=2.5a$ and $T=4a$ (M1). Add: $2.5(9.8)=6.5a$, so $a=3.77\ \text{m/s}^2$ (A1). $T=4a=15.08\ \text{N}$, so $15.1\ \text{N}$ (A1).
5. The string is light, so the pulley needs no force to turn it, and the pulley is smooth, so there is no friction at the axle. So the string slides over the pulley without the tension changing. (2 marks)
6. Down-slope component $=5g\sin35^\circ=28.11\ \text{N}$, hanging weight $=2g=19.6\ \text{N}$ (M1). Since $28.11>19.6$, the block moves down the slope and the hanging particle rises (A1). Then $28.11-T=5a$ and $T-19.6=2a$ (M1). Add: $8.51=7a$, so $a=1.22\ \text{m/s}^2$ (A1). $T=19.6+2(1.216)=22.0\ \text{N}$ (A1).
7. $6g-T=6a$ and $T-4g=4a$ (M1). Add: $2g=10a$, so $a=1.96\ \text{m/s}^2$, and $T=4(9.8+1.96)=47.04\ \text{N}$, so $47.0\ \text{N}$ (A1). The pulley is pulled down by both parts of the string, so the force on the axle is $2T=94.08\ \text{N}$, so $94.1\ \text{N}$ downwards (A1).
8. Weight $=2(9.8)=19.6\ \text{N}$, not 20 N (B1). Tension differs from weight when a particle accelerates: $2g-T=2a$, so $T=2(9.8-1)=17.6\ \text{N}$ (M1, A1). The tension equals the weight only when the particle is in equilibrium.
