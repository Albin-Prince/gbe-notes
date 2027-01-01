**Specification:** OCR A Level Mathematics A H240 — 3.03o Resolving forces for advanced connected particles (Forces and Newton's laws).

## What you need to know

**Analogy:** imagine a rope linking a block on a ramp to a bucket hanging over the top. The ramp makes the block feel only part of its weight along the slope, like a ramp makes a wheelchair easier to push up. You must split the block's weight into a part along the ramp and a part pressing into the ramp before you can compare it with the bucket.

### The setup

"Advanced connected particles" in OCR means two bodies joined by a light inextensible string, usually with a **smooth pulley at the top of an inclined plane**:

- one particle rests on a smooth plane inclined at $\theta$ to the horizontal;
- the string runs parallel to the plane, over a smooth pulley at the top;
- the other particle hangs vertically (or rests on a second slope).

The assumptions are the same as before: light inextensible string (same $a$ for both particles, no stretch), smooth pulley (same tension $T$ on both sides), particle model (no rotation), smooth planes (no friction).

### The equations

For a particle of mass $m_1$ on a plane at $\theta$, resolve along the plane and perpendicular to it:

- weight component down the plane: $m_1 g\sin\theta$,
- weight component into the plane: $m_1 g\cos\theta$,
- normal reaction: $R=m_1 g\cos\theta$ (when no other force acts perpendicular to the plane).

If the particle on the plane moves **up** the plane and the hanging mass $m_2$ moves **down**:

$$T-m_1 g\sin\theta=m_1 a,\qquad m_2 g-T=m_2 a.$$

If the particle on the plane moves **down** the plane and the hanging mass moves **up**:

$$m_1 g\sin\theta-T=m_1 a,\qquad T-m_2 g=m_2 a.$$

Adding the pair gives the acceleration, and substituting back gives the tension. For motion up the plane:

$$a=\frac{(m_2-m_1\sin\theta)g}{m_1+m_2}.$$

For two particles on two slopes $\theta$ and $\phi$ joined over a smooth pulley at the top (on the same side or on opposite sides of the pulley), each weight component along its own slope is the driving force; the larger component drives the motion:

$$a=\frac{(m_2\sin\phi-m_1\sin\theta)g}{m_1+m_2}$$

with particle 2 moving down its slope and particle 1 moving up its slope.

### Method

1. Draw a separate force diagram for each particle.
2. For the particle on the plane, choose axes parallel and perpendicular to the plane. For the hanging particle, use the vertical.
3. Decide which way the system moves: compare $m_2 g$ with $m_1 g\sin\theta$ (or compare the two slope components).
4. Take that direction as positive for each particle, so both have acceleration $+a$.
5. Write $F=ma$ for each particle, and $R=mg\cos\theta$ perpendicular to the plane.
6. Add the two equations to eliminate $T$ and find $a$.
7. Substitute $a$ back to find $T$. Check: $0\le T$ and the answer is consistent with the direction assumed.

If the value of $a$ comes out negative, the system moves the other way: reverse the assumed direction and recalculate. If the two driving forces are equal, the system is in equilibrium and $a=0$.

### Modelling points to discuss

- A real pulley has mass and axle friction, so the tension differs on the two sides and the acceleration is smaller.
- A real string stretches, so the accelerations are not exactly equal.
- A real slope has friction, which opposes the motion and reduces the acceleration.
- Treating blocks as particles ignores toppling or rotation.

## Key terms

| Term | Meaning |
|---|---|
| Inclined plane | A flat surface slanting at angle $\theta$ to the horizontal. |
| Parallel to the plane | Direction along the slope, the direction of motion. |
| Perpendicular to the plane | Direction into or out of the slope; the normal reaction acts along it. |
| Weight component | Part of the weight along a direction: $mg\sin\theta$ or $mg\cos\theta$. |
| Normal reaction $R$ | Contact force perpendicular to the plane: $R=mg\cos\theta$. |
| Tension $T$ | Shared pull in a light inextensible string over a smooth pulley. |
| Smooth pulley | No friction at the axle, so tension is the same on both sides. |
| Common acceleration $a$ | Same magnitude of acceleration for both connected particles. |
| Driving force | The weight component or hanging weight that causes the motion. |
| Equilibrium | Driving forces balance, so $a=0$. |
| Modelling assumption | A simplification, such as light string or smooth pulley. |
| Limitation | A way the model differs from reality. |

## Worked examples

### Example 1: block on a slope and hanging mass

A block of mass 4 kg rests on a smooth plane inclined at 30° to the horizontal. A light inextensible string parallel to the plane passes over a smooth pulley at the top and is attached to a hanging particle of mass 3 kg. The system is released from rest. Find the acceleration, the tension and the normal reaction on the block. Use $g=9.8\ \text{m/s}^2$.

1. Compare the driving forces: hanging weight $3g=29.4\ \text{N}$; weight component down the slope $4g\sin30^\circ=19.6\ \text{N}$. Since $29.4>19.6$, the hanging particle falls and the block moves up the plane. (M1)
2. Hanging particle: $3g-T=3a$. Block up the plane: $T-4g\sin30^\circ=4a$. (M1, M1)
3. Add: $3g-4g\sin30^\circ=7a$, so $29.4-19.6=7a$, $a=\dfrac{9.8}{7}=1.4\ \text{m/s}^2$. (A1)
4. $T=3(g-a)=3(9.8-1.4)=25.2\ \text{N}$. (A1)
5. Perpendicular to the plane: $R=4g\cos30^\circ=39.2(0.86603)=33.95\ \text{N}$, so $R=34.0\ \text{N}$ (3 s.f.). (A1)

### Example 2: which way does it move?

A block of mass 5 kg rests on a smooth plane inclined at 25°. A light inextensible string parallel to the plane passes over a smooth pulley at the top and is attached to a hanging particle of mass 1.5 kg. Find the acceleration and the tension.

1. Weight component down the slope: $5g\sin25^\circ=49(0.42262)=20.71\ \text{N}$. Hanging weight: $1.5g=14.7\ \text{N}$. (M1)
2. Since $20.71>14.7$, the block moves down the plane and the hanging particle rises. (A1)
3. Block: $20.71-T=5a$. Hanging particle: $T-14.7=1.5a$. (M1)
4. Add: $20.71-14.7=6.5a$, so $6.01=6.5a$ and $a=0.9246\approx0.925\ \text{m/s}^2$. (A1)
5. $T=14.7+1.5(0.9246)=16.09$, so $T=16.1\ \text{N}$ (3 s.f.). (A1)

### Example 3: two particles on two slopes

Particles of mass 2 kg and 3 kg rest on two smooth planes inclined at 40° and 35° respectively. The planes meet at the top, where a smooth pulley is fixed. A light inextensible string joins the particles over the pulley. Find the acceleration and the tension.

1. Components down each slope: $2g\sin40^\circ=19.6(0.64279)=12.60\ \text{N}$; $3g\sin35^\circ=29.4(0.57358)=16.86\ \text{N}$. (M1)
2. Since $16.86>12.60$, the 3 kg particle moves down its slope and the 2 kg particle moves up its slope. (A1)
3. 3 kg particle: $16.86-T=3a$. 2 kg particle: $T-12.60=2a$. (M1)
4. Add: $16.86-12.60=5a$, so $4.26=5a$ and $a=0.852\ \text{m/s}^2$. (A1)
5. $T=12.60+2(0.852)=14.30$, so $T=14.3\ \text{N}$ (3 s.f.). (A1)
6. Check with the 3 kg particle: $16.86-14.30=2.56=3(0.852)$, correct.

### Example 4: find the hanging mass

A block of mass 4 kg rests on a smooth plane inclined at 35°. A light inextensible string parallel to the plane passes over a smooth pulley at the top and is attached to a hanging mass of $m$ kg. When released, the hanging mass falls with acceleration $1.2\ \text{m/s}^2$. Find $m$.

1. Hanging mass: $mg-T=ma$. Block up the plane: $T-4g\sin35^\circ=4a$. (M1)
2. Add to eliminate $T$: $mg-4g\sin35^\circ=(m+4)a$. (M1)
3. $9.8m-4(9.8)(0.57358)=1.2(m+4)$, so $9.8m-22.49=1.2m+4.8$. (A1)
4. $8.6m=27.29$, so $m=3.17$ kg (3 s.f.). (A1)
5. Check: $T=m(g-a)=3.173(8.6)=27.29\ \text{N}$; then $T-22.49=4.80=4(1.2)$, correct. (B1)

## Exam technique and mark-scheme wording

- Always state which way you assume the system moves before writing equations: "the hanging mass falls and the block moves up the plane, so take this as positive for both". This earns a method mark and keeps the signs right.
- Each particle needs its own $F=ma$ equation: M1 for the hanging particle, M1 for the particle on the slope. Adding them to eliminate $T$ is the standard route.
- "Find the tension in the string": A1 for a value in N with 3 s.f. If the question says "show that $T=\ldots$", your working must include the acceleration value you used.
- "Find the normal reaction": M1 for $R=mg\cos\theta$, A1 for the value in N. Do not include $T$ in this equation unless the string is not parallel to the slope.
- "Show that the system is in equilibrium": show the two driving forces are equal ($m_2 g=m_1 g\sin\theta$), so $a=0$.
- AO3 wording: "criticise the model of the pulley": "the pulley is modelled as smooth and light, so the tension is taken as equal on both sides; a real pulley has axle friction, so the actual acceleration is lower." Name the assumption, the failure, and the effect.
- Give answers to 3 s.f. and include units ($\text{m/s}^2$, N).

## Common examiner mistakes

1. Using $mg$ instead of $mg\sin\theta$ for the component down the slope. Correct: along the slope is $mg\sin\theta$.
2. Ignoring the slope component and comparing only the hanging weight with the block's full weight. Correct: compare $m_2 g$ with $m_1 g\sin\theta$.
3. Assuming motion in the wrong direction without checking, then getting a negative acceleration. Correct: compare the two driving forces first.
4. Forgetting to resolve the weight perpendicular to the slope. Correct: $R=mg\cos\theta$.
5. Using different values of $T$ or $a$ on the two sides. Correct: one $T$ and one $a$ (light string, smooth pulley).
6. Forgetting the component $R$ becomes zero when the particle leaves the plane (if $R<0$, the particle has lifted off).
7. Leaving $T$ as the final answer when the question asks for $a$ (or the reverse). Correct: answer exactly what is asked.
8. Writing "the string is frictionless". Correct: the string is light and inextensible; the pulley is smooth; the plane is smooth.

## Self-check quiz

1. A 3 kg block rests on a smooth plane inclined at 20°. A light string parallel to the plane passes over a smooth pulley at the top to a hanging 2 kg particle. Find the acceleration and the tension.
2. A 6 kg block rests on a smooth plane inclined at 30°, joined by a light string over a smooth pulley at the top to a hanging 2 kg particle. Find the acceleration, the tension and the normal reaction on the block.
3. Particles of mass 2 kg and 4 kg rest on smooth slopes of 30° and 45° that meet at the top at a smooth pulley. The particles are joined by a light inextensible string over the pulley. Find the acceleration and the tension.
4. A block of mass 5 kg on a smooth plane inclined at 35° is connected by a light string over a smooth pulley at the top to a hanging mass $m$. Find $m$ if the system is in equilibrium.
5. A block of mass 2 kg on a smooth plane inclined at 40° is connected over a smooth pulley at the top to a hanging mass $m$. When released, the hanging mass falls with acceleration $0.5\ \text{m/s}^2$. Find $m$.
6. Explain why the same value of $a$ and $T$ is used for both particles.
7. A 4 kg block rests on a smooth plane inclined at 25°, held by a string over a smooth pulley at the top attached to a hanging mass. Find the normal reaction on the block.
8. State two limitations of the model in these problems and the effect of each on the predicted acceleration.

```youtube
id: 6jBiNbLjz9k
title: Connected Particles
channel: Maths Genie
```

## Self-check answers

1. Driving forces: $2g=19.6\ \text{N}$ against $3g\sin20^\circ=10.05\ \text{N}$ (M1), so the hanging particle falls and the block rises. $2g-T=2a$, $T-10.05=3a$ (M1): $9.55=5a$, so $a=1.91\ \text{m/s}^2$ (A1) and $T=10.05+3(1.909)=15.8\ \text{N}$ (A1).
2. $6g\sin30^\circ=29.4\ \text{N}$ against $2g=19.6\ \text{N}$, so the block slides down the plane (M1). $29.4-T=6a$, $T-19.6=2a$ (M1): $9.8=8a$, $a=1.225\approx1.23\ \text{m/s}^2$ (A1). $T=19.6+2(1.225)=22.05\approx22.1\ \text{N}$ (A1). $R=6g\cos30^\circ=50.9\ \text{N}$ (A1).
3. $4g\sin45^\circ=27.72\ \text{N}$ against $2g\sin30^\circ=9.8\ \text{N}$ (M1), so the 4 kg particle moves down its slope. $27.72-T=4a$, $T-9.8=2a$ (M1): $17.92=6a$, so $a=2.99\ \text{m/s}^2$ (A1) and $T=9.8+2(2.9865)=15.8\ \text{N}$ (A1).
4. Equilibrium: $mg=5g\sin35^\circ$ (M1), so $m=5\sin35^\circ=2.87$ kg (A1).
5. $mg-T=ma$, $T-2g\sin40^\circ=2a$ (M1). Add: $9.8m-12.60=0.5(m+2)$ (M1), so $9.3m=13.60$, $m=1.46$ kg (A1).
6. The string is inextensible, so its length is fixed and both particles move the same distance in the same time: same magnitude of acceleration (1). The string is light and the pulley smooth, so there is no friction or mass to make the tension differ on the two sides (1).
7. $R=4g\cos25^\circ=39.2(0.90631)=35.5\ \text{N}$ (M1, A1). Note that $R$ does not depend on the tension when the string is parallel to the plane.
8. Any two: the pulley is modelled as smooth and light, but a real pulley has axle friction, so the tension differs and the acceleration is less than predicted (1); the string is modelled as inextensible and light, but a real string stretches slightly, so the accelerations differ slightly (1); the plane is modelled as smooth, but real friction opposes motion, so the actual acceleration is lower (1); the blocks are treated as particles, so toppling and rotation are ignored (1).
