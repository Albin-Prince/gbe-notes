**Specification:** OCR A Level Mathematics A H240 — 3.03d Newton's second law with vectors (Forces and Newton's laws).

## What you need to know

**Analogy:** a parcel on a conveyor belt: the belt pushes it one way and gravity pulls it down. The parcel speeds up along the belt's line only, because only the belt's push changes the horizontal motion. Vector form of $F=ma$ does the same bookkeeping for every direction at once.

### The vector form

In two dimensions Newton's second law is a vector equation:

$$\mathbf{F}=m\mathbf{a},$$

where $\mathbf{F}$ is the **resultant force vector** in N, $m$ is the mass in kg, and $\mathbf{a}$ is the **acceleration vector** in $\text{m/s}^2$.

It is equivalent to two scalar equations, one for each component:

$$F_x=ma_x, \qquad F_y=ma_y.$$

In component form with unit vectors $\mathbf{i}$ (east or $x$-direction) and $\mathbf{j}$ (north or $y$-direction):

$$\mathbf{F}=F_x\mathbf{i}+F_y\mathbf{j}, \qquad \mathbf{a}=a_x\mathbf{i}+a_y\mathbf{j}.$$

The acceleration points in the same direction as the resultant force. Its magnitude is

$$|\mathbf{a}|=\sqrt{a_x^2+a_y^2}.$$

### Adding forces as vectors

For forces $\mathbf{F}_1=F_{1x}\mathbf{i}+F_{1y}\mathbf{j}$ and $\mathbf{F}_2=F_{2x}\mathbf{i}+F_{2y}\mathbf{j}$:

$$\mathbf{F}=\mathbf{F}_1+\mathbf{F}_2=(F_{1x}+F_{2x})\mathbf{i}+(F_{1y}+F_{2y})\mathbf{j}.$$

Add the $\mathbf{i}$ parts together and the $\mathbf{j}$ parts together. For three or more forces, add each component separately. Write column vectors as $\binom{x}{y}$ only if you prefer; keep the same notation throughout the working.

### Method

1. Choose axes and write every force in $\mathbf{i}$, $\mathbf{j}$ form.
2. Add the forces to find the resultant $\mathbf{F}$.
3. Apply $\mathbf{F}=m\mathbf{a}$ to each component: $ma_x=F_x$ and $ma_y=F_y$.
4. Divide by the mass to get $\mathbf{a}$.
5. If the question asks for magnitude, compute $\sqrt{a_x^2+a_y^2}$ (and a direction if wanted).
6. If the body is at rest or moves with constant velocity, $\mathbf{a}=\mathbf{0}$, so $\mathbf{F}=\mathbf{0}$: the resultant is zero and every component sum is zero.

### Unknown forces and unknown components

- If one force is unknown and the acceleration is known, write $\mathbf{F}_{\text{known}}+\mathbf{P}=m\mathbf{a}$ and solve for $\mathbf{P}$ component by component.
- If a body moves with constant velocity, the unknown force is equal and opposite to the resultant of the others.
- If a component of the resultant force is zero, that component of the acceleration is also zero.

### Worked check on units

The mass in kg multiplied by acceleration in $\text{m/s}^2$ gives kg m/s², which is the newton. For a $2\ \text{kg}$ body with $\mathbf{a}=(4\mathbf{i}-3\mathbf{j})\ \text{m/s}^2$:

$$\mathbf{F}=2(4\mathbf{i}-3\mathbf{j})=(8\mathbf{i}-6\mathbf{j})\ \text{N}, \qquad |\mathbf{F}|=\sqrt{8^2+6^2}=10\ \text{N}.$$

## Key terms

| Term | Meaning |
|---|---|
| Vector equation | An equation true for each component separately. |
| Resultant force vector | Sum of all force vectors on the body, in N. |
| Unit vector | $\mathbf{i}$ or $\mathbf{j}$, with magnitude 1, giving a direction. |
| Component | The part of a vector along an axis, for example $F_x$. |
| $\mathbf{F}=m\mathbf{a}$ | Newton's second law in vector form. |
| Magnitude | Size of a vector: $\sqrt{x^2+y^2}$. |
| Direction | Given by the angle $\tan\theta=\dfrac{y}{x}$ or by a vector itself. |
| Constant velocity | $\mathbf{a}=\mathbf{0}$, so the resultant force vector is zero. |
| Equilibrium | Zero resultant force vector; all components sum to zero. |
| Acceleration vector | Rate of change of velocity, in $\text{m/s}^2$, with direction. |
| Scalar multiple | Multiplying a vector by a number, for example $m\mathbf{a}$. |
| Newton | Unit of force, $1\ \text{N}=1\ \text{kg m/s}^2$. |

## Worked examples

### Example 1: force from an acceleration vector

A body of mass $2\ \text{kg}$ has acceleration $\mathbf{a}=(4\mathbf{i}-3\mathbf{j})\ \text{m/s}^2$. Find the resultant force in vector form and its magnitude.

1. $\mathbf{F}=m\mathbf{a}=2(4\mathbf{i}-3\mathbf{j})$ (M1).
2. $\mathbf{F}=(8\mathbf{i}-6\mathbf{j})\ \text{N}$ (A1).
3. $|\mathbf{F}|=\sqrt{8^2+6^2}=\sqrt{64+36}=10\ \text{N}$ (M1, A1).

### Example 2: two forces on a particle

Forces $\mathbf{F}_1=(7\mathbf{i}+2\mathbf{j})\ \text{N}$ and $\mathbf{F}_2=(-3\mathbf{i}+5\mathbf{j})\ \text{N}$ act on a body of mass $3\ \text{kg}$. Find the acceleration vector and its magnitude.

1. Resultant: $(7-3)\mathbf{i}+(2+5)\mathbf{j}=(4\mathbf{i}+7\mathbf{j})\ \text{N}$ (M1, A1).
2. $\mathbf{a}=\dfrac{1}{3}(4\mathbf{i}+7\mathbf{j})=\left(\dfrac43\mathbf{i}+\dfrac73\mathbf{j}\right)\ \text{m/s}^2$ (M1, A1).
3. $|\mathbf{a}|=\sqrt{\left(\dfrac43\right)^2+\left(\dfrac73\right)^2}=\sqrt{\dfrac{16+49}{9}}=\dfrac{\sqrt{65}}{3}$ (M1).
4. $|\mathbf{a}|=2.69\ \text{m/s}^2$ to 3 s.f. (A1).

### Example 3: constant velocity with an unknown force

A body of mass $5\ \text{kg}$ moves with constant velocity under a force $\mathbf{F}_1=(6\mathbf{i}-2\mathbf{j})\ \text{N}$ and an unknown force $\mathbf{P}$. Find $\mathbf{P}$.

1. Constant velocity means $\mathbf{a}=\mathbf{0}$, so the resultant is zero (B1).
2. $\mathbf{F}_1+\mathbf{P}=\mathbf{0}$ (M1).
3. $\mathbf{P}=-(6\mathbf{i}-2\mathbf{j})=(-6\mathbf{i}+2\mathbf{j})\ \text{N}$ (A1).
4. Check: adding gives $(6-6)\mathbf{i}+(-2+2)\mathbf{j}=\mathbf{0}$.

### Example 4: magnitude and direction of acceleration

A particle of mass $0.5\ \text{kg}$ is acted on by a resultant force of $(3\mathbf{i}-4\mathbf{j})\ \text{N}$. Find the magnitude and direction of its acceleration.

1. $\mathbf{a}=\dfrac{\mathbf{F}}{m}=\dfrac{3\mathbf{i}-4\mathbf{j}}{0.5}=(6\mathbf{i}-8\mathbf{j})\ \text{m/s}^2$ (M1, A1).
2. $|\mathbf{a}|=\sqrt{6^2+(-8)^2}=\sqrt{36+64}=10\ \text{m/s}^2$ (M1, A1).
3. Angle below the positive $x$-axis: $\tan\theta=\dfrac{8}{6}$, $\theta=53.1^\circ$ (A1).
4. Acceleration is $10\ \text{m/s}^2$ at $53.1^\circ$ below the $x$-axis.

## Exam technique and mark-scheme wording

- Show the resultant as a vector before dividing by the mass. A scheme commonly gives M1 for adding the $\mathbf{i}$ and $\mathbf{j}$ components and A1 for the resulting vector.
- When the answer is a vector, write it with the unit: $(8\mathbf{i}-6\mathbf{j})\ \text{N}$ and not just the numbers.
- "Find the magnitude and direction" wants both parts; the magnitude alone is usually one mark fewer.
- "Find the acceleration as a vector" means leave the answer in $\mathbf{i}$, $\mathbf{j}$ form, not as a magnitude.
- Constant velocity or "at rest" means $\mathbf{a}=\mathbf{0}$: say so before solving for the unknown force.
- "Show that $\mathbf{F}$ is parallel to ..." means show the force is a scalar multiple of the given vector.
- AO2: a particle moving with constant velocity under two forces and a third unknown links first and second laws; AO3: evaluate a model that ignores resistance, which would change the resultant vector.

## Common examiner mistakes

1. Dividing only one component by the mass. Correct: divide **both** components by $m$.
2. Adding magnitudes instead of vectors, for example writing $7+3=10\ \text{N}$ for $\mathbf{i}$ components $7$ and $3$ when one is $-3$. Correct: add with signs: $7-3=4$.
3. Forgetting the mass when going from force to acceleration. Correct: $\mathbf{a}=\mathbf{F}/m$.
4. Giving a vector answer with no unit, or with the wrong unit. Correct: $\mathbf{a}$ in $\text{m/s}^2$, $\mathbf{F}$ in N.
5. Treating an unknown force as having only one component. Correct: write $\mathbf{P}=p\mathbf{i}+q\mathbf{j}$ and solve two equations.
6. Finding the magnitude of acceleration but not its direction when both were asked. Correct: give both, with a clear angle reference.
7. Mixing $\mathbf{i}$, $\mathbf{j}$ notation with column vectors in the same answer. Correct: choose one form.

## Self-check quiz

1. Write Newton's second law in vector form and in component form.
2. A body of mass $4\ \text{kg}$ has acceleration $\mathbf{a}=(2\mathbf{i}+5\mathbf{j})\ \text{m/s}^2$. Find the resultant force vector.
3. Forces $(9\mathbf{i}-4\mathbf{j})\ \text{N}$ and $(-2\mathbf{i}+6\mathbf{j})\ \text{N}$ act on a body of mass $2\ \text{kg}$. Find the acceleration vector and its magnitude, to 3 s.f.
4. A body moves with constant velocity under a force of $(4\mathbf{i}+3\mathbf{j})\ \text{N}$, a force of $(-\mathbf{i}+2\mathbf{j})\ \text{N}$ and a third force $\mathbf{P}$. Find $\mathbf{P}$.
5. A resultant force of $(6\mathbf{i}-8\mathbf{j})\ \text{N}$ acts on a $2\ \text{kg}$ body. Find the magnitude of the acceleration.
6. A $2\ \text{kg}$ body has resultant force $(6\mathbf{i}+b\mathbf{j})\ \text{N}$ and acceleration of magnitude $5\ \text{m/s}^2$. Find the two possible values of $b$.
7. Explain why a body moving at constant velocity can still have several forces acting on it.
8. A $0.25\ \text{kg}$ particle experiences a force of $(5\mathbf{i}-12\mathbf{j})\ \text{N}$. Find the magnitude of its acceleration.

```youtube
id: zFdig97mQW8
title: Forces as Vectors - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. $\mathbf{F}=m\mathbf{a}$ (1); $F_x=ma_x$ and $F_y=ma_y$ (1).
2. $\mathbf{F}=4(2\mathbf{i}+5\mathbf{j})=(8\mathbf{i}+20\mathbf{j})\ \text{N}$ (M1, A1). Magnitude $\sqrt{64+400}=\sqrt{464}=21.5\ \text{N}$ to 3 s.f. (A1).
3. Resultant $=(7\mathbf{i}+2\mathbf{j})\ \text{N}$ (M1). $\mathbf{a}=(3.5\mathbf{i}+\mathbf{j})\ \text{m/s}^2$ (A1). $|\mathbf{a}|=\sqrt{3.5^2+1^2}=\sqrt{13.25}=3.64\ \text{m/s}^2$ (M1, A1).
4. Sum of the two known forces $=(3\mathbf{i}+5\mathbf{j})\ \text{N}$ (M1). $\mathbf{P}=(-3\mathbf{i}-5\mathbf{j})\ \text{N}$ (A1).
5. $\mathbf{a}=\dfrac{6\mathbf{i}-8\mathbf{j}}{2}=(3\mathbf{i}-4\mathbf{j})\ \text{m/s}^2$ (M1). $|\mathbf{a}|=\sqrt{9+16}=5\ \text{m/s}^2$ (M1, A1).
6. $|\mathbf{a}|=5$ and $m=2$, so $|\mathbf{F}|=10$ (M1). $6^2+b^2=100$ (M1), $b^2=64$, so $b=8$ or $b=-8$ (A1, A1).
7. Because the vector sum of all the forces is zero (1); the body then has zero acceleration and keeps its velocity (1).
8. $\mathbf{a}=\dfrac{5\mathbf{i}-12\mathbf{j}}{0.25}=(20\mathbf{i}-48\mathbf{j})\ \text{m/s}^2$ (M1, A1). $|\mathbf{a}|=\sqrt{20^2+48^2}=\sqrt{2704}=52\ \text{m/s}^2$ (M1, A1).
