**Specification:** OCR A Level Mathematics A H240 — 3.02g Variable acceleration in two dimensions (Kinematics).

## What you need to know

In three dimensions and in a plane, displacement, velocity and acceleration are **vectors**. For motion with variable acceleration in the $xy$-plane, the calculus links of 3.02f apply to each component separately:

$$\mathbf{v}=\frac{d\mathbf{r}}{dt},\qquad \mathbf{a}=\frac{d\mathbf{v}}{dt},\qquad \mathbf{r}=\int \mathbf{v}\,dt,\qquad \mathbf{v}=\int \mathbf{a}\,dt.$$

**Analogy:** a boat crossing a river is driven by two separate forces: the engine pushes it north and the current pushes it east. Each pushes the boat on its own "track" and each track follows its own rule. The boat's real path is just the two tracks read together at the same clock time.

### 1. Position, velocity and acceleration vectors

Let the position vector of a particle at time $t$ seconds be $\mathbf{r}=x\mathbf{i}+y\mathbf{j}$ m, where $\mathbf{i}$ is a unit vector in the positive $x$-direction (east, say) and $\mathbf{j}$ a unit vector in the positive $y$-direction (north, say).

- Velocity: $\mathbf{v}=\frac{d\mathbf{r}}{dt}=\frac{dx}{dt}\mathbf{i}+\frac{dy}{dt}\mathbf{j}$ m/s.
- Acceleration: $\mathbf{a}=\frac{d\mathbf{v}}{dt}=\frac{d^2x}{dt^2}\mathbf{i}+\frac{d^2y}{dt^2}\mathbf{j}$ m/s².
- To differentiate or integrate a vector, do it to each component $\mathbf{i}$ and $\mathbf{j}$ term by term.
- Each integration gives one arbitrary constant **for each component** (for example $c_1\mathbf{i}+c_2\mathbf{j}$), found from the initial position or initial velocity.

### 2. Speed, direction and displacement

- **Speed** is the magnitude: $\lvert\mathbf{v}\rvert=\sqrt{v_x^2+v_y^2}$ m/s.
- **Direction of motion** is the direction of $\mathbf{v}$: an angle $\theta$ from a stated axis with $\tan\theta=\frac{\lvert v_y\rvert}{\lvert v_x\rvert}$, or a bearing measured clockwise from north.
- **Displacement** from time $t_1$ to $t_2$ is the vector $\mathbf{r}(t_2)-\mathbf{r}(t_1)$, which equals $\int_{t_1}^{t_2}\mathbf{v}\,dt$; its magnitude is the distance between the two positions (the straight-line distance, not the length of the path).
- **Moving due east** (parallel to $\mathbf{i}$) means $v_y=0$; **due north** (parallel to $\mathbf{j}$) means $v_x=0$; **instantaneously at rest** means $\mathbf{v}=\mathbf{0}$, that is both components zero at the same time.

### 3. Numbered method for a variable-acceleration question in 2-D

1. Write $\mathbf{r}$, $\mathbf{v}$ or $\mathbf{a}$ in component form: $(\ldots)\mathbf{i}+(\ldots)\mathbf{j}$, with units.
2. Differentiate or integrate each component separately.
3. Add constants $c_1\mathbf{i}+c_2\mathbf{j}$ when integrating; use the given initial condition to find $c_1$ and $c_2$.
4. Convert between vectors and scalars only at the end: speed $=\sqrt{v_x^2+v_y^2}$, direction from $\tan\theta=\frac{v_y}{v_x}$ with the quadrant checked.
5. Give units (m, m/s, m/s²) and round as the question requires.

### 4. Special cases you may meet

- A particle with **constant** acceleration $\mathbf{a}$ can use the vector suvat equations (3.02e); the calculus formulas above still work and give the same results.
- **Maximum or minimum speed:** differentiate $\lvert\mathbf{v}\rvert^2=v_x^2+v_y^2$ with respect to $t$ and set it to zero, or solve $\mathbf{v}\cdot\mathbf{a}=0$ if you have met the scalar product; in this course, work with $v_x^2+v_y^2$ as a function of $t$.
- **Position vector from a velocity:** integrate each component; the constant vector is the **initial position**.

## Key terms

| Term | Meaning |
|---|---|
| Position vector $\mathbf{r}$ | Vector from a fixed origin to the particle, $\mathbf{r}=x\mathbf{i}+y\mathbf{j}$, in m. |
| Displacement vector | Change in position, $\mathbf{r}(t_2)-\mathbf{r}(t_1)$, in m. |
| Unit vector $\mathbf{i}$, $\mathbf{j}$ | Vectors of length 1 in the positive $x$- and $y$-directions. |
| Velocity vector $\mathbf{v}$ | $\frac{d\mathbf{r}}{dt}$, in m/s; components $v_x=\frac{dx}{dt}$ and $v_y=\frac{dy}{dt}$. |
| Acceleration vector $\mathbf{a}$ | $\frac{d\mathbf{v}}{dt}$, in m/s²; components $\frac{d^2x}{dt^2}$ and $\frac{d^2y}{dt^2}$. |
| Speed | Magnitude $\lvert\mathbf{v}\rvert=\sqrt{v_x^2+v_y^2}$, in m/s; a scalar. |
| Direction of motion | Direction of $\mathbf{v}$, given as an angle or bearing. |
| Instantaneously at rest | $\mathbf{v}=\mathbf{0}$, so $v_x=0$ and $v_y=0$ at the same instant. |
| Initial position | The value of $\mathbf{r}$ at $t=0$, used to fix the constants of integration. |
| Component | The $\mathbf{i}$-part or $\mathbf{j}$-part of a vector. |
| Bearing | Direction measured clockwise from north, written with three digits, e.g. $060^\circ$. |
| Definite integral of a vector | $\int_{t_1}^{t_2}\mathbf{v}\,dt$, equal to the displacement from $t_1$ to $t_2$. |

## Worked examples

### Example 1 (differentiate a position vector)

A particle has position vector $\mathbf{r}=(t^2+2t)\mathbf{i}+(3t-t^2)\mathbf{j}$ m, where $t$ is in seconds and $t \ge 0$. Find $\mathbf{v}$ and $\mathbf{a}$, the speed when $t=1$, and the direction of motion when $t=1$.

1. Differentiate each component: $\mathbf{v}=(2t+2)\mathbf{i}+(3-2t)\mathbf{j}$ m/s (M1) (A1).
2. Differentiate again: $\mathbf{a}=2\mathbf{i}-2\mathbf{j}$ m/s² (M1) (A1).
3. At $t=1$: $\mathbf{v}=4\mathbf{i}+\mathbf{j}$ m/s, so speed $=\sqrt{4^2+1^2}=\sqrt{17}\approx 4.12$ m/s (M1) (A1).
4. Direction: $\tan\theta=\frac{1}{4}$ measured anticlockwise from $\mathbf{i}$, so $\theta \approx 14.0^\circ$ above the positive $x$-direction (or bearing $076^\circ$ if $\mathbf{j}$ is north) (B1) (A1).
5. Check: the acceleration is constant here ($2\mathbf{i}-2\mathbf{j}$), which is allowed; the velocity component $v_y$ changes sign at $t=1.5$.

### Example 2 (integrate a constant acceleration vector)

A particle has acceleration $\mathbf{a}=(5-2t)\mathbf{i}-4\mathbf{j}$ m/s², initial velocity $\mathbf{u}=3\mathbf{i}+2\mathbf{j}$ m/s and starts at the origin. Find $\mathbf{v}$ and $\mathbf{r}$ at time $t$, and the speed and direction when $t=2$.

1. Integrate $\mathbf{a}$: $\mathbf{v}=\int \mathbf{a}\,dt=(5t-t^2)\mathbf{i}-4t\mathbf{j}+\mathbf{c}$ (M1 for integrating both components).
2. At $t=0$, $\mathbf{v}=3\mathbf{i}+2\mathbf{j}$, so $\mathbf{c}=3\mathbf{i}+2\mathbf{j}$ (A1) and $\mathbf{v}=(5t-t^2+3)\mathbf{i}+(2-4t)\mathbf{j}$ m/s (A1).
3. Integrate $\mathbf{v}$: $\mathbf{r}=\left(\frac{5t^2}{2}-\frac{t^3}{3}+3t\right)\mathbf{i}+\left(2t-2t^2\right)\mathbf{j}+\mathbf{d}$ (M1). At $t=0$, $\mathbf{r}=\mathbf{0}$, so $\mathbf{d}=\mathbf{0}$ (A1).
4. At $t=2$: $\mathbf{v}=(10-4+3)\mathbf{i}+(2-8)\mathbf{j}=9\mathbf{i}-6\mathbf{j}$ m/s (M1).
5. Speed $=\sqrt{9^2+(-6)^2}=\sqrt{117}\approx 10.8$ m/s (M1) (A1). Direction: $\tan\theta=\frac{6}{9}$, so it moves $33.7^\circ$ below the positive $x$-direction (or bearing $124^\circ$ if $\mathbf{i}$ is east and $\mathbf{j}$ is north) (B1).

### Example 3 (integrate a variable velocity and find a displacement)

A particle has velocity $\mathbf{v}=3t^2\mathbf{i}-4t\mathbf{j}$ m/s for $t \ge 0$. It is at position $2\mathbf{i}+3\mathbf{j}$ m at $t=0$. Find its position vector at time $t$ and its displacement from $t=1$ to $t=3$.

1. $\mathbf{r}=\int \mathbf{v}\,dt=t^3\mathbf{i}-2t^2\mathbf{j}+\mathbf{c}$ (M1).
2. At $t=0$, $\mathbf{r}=2\mathbf{i}+3\mathbf{j}$, so $\mathbf{c}=2\mathbf{i}+3\mathbf{j}$ (A1) and $\mathbf{r}=(t^3+2)\mathbf{i}+(3-2t^2)\mathbf{j}$ m (A1).
3. At $t=1$: $\mathbf{r}_1=3\mathbf{i}+\mathbf{j}$; at $t=3$: $\mathbf{r}_3=29\mathbf{i}-15\mathbf{j}$ (M1 for both).
4. Displacement $=\mathbf{r}_3-\mathbf{r}_1=26\mathbf{i}-16\mathbf{j}$ m (M1) (A1). Check with the definite integral: $\int_1^3 3t^2\,dt=26$ and $\int_1^3 -4t\,dt=-16$, which agrees.
5. Its magnitude is $\sqrt{26^2+(-16)^2}=\sqrt{932}\approx 30.5$ m (M1).

### Example 4 (when is the particle at rest or moving parallel to an axis?)

A particle has velocity $\mathbf{v}=(4-t)\mathbf{i}+(t^2-4)\mathbf{j}$ m/s for $t \ge 0$. Find (a) the times when the particle moves parallel to $\mathbf{i}$, (b) the time when it is instantaneously at rest, and (c) the acceleration at $t=1$.

(a) Parallel to $\mathbf{i}$ means $v_y=0$: $t^2-4=0 \Rightarrow t=2$ s since $t \ge 0$ (M1) (A1). Check $v_x=4-2=2 \ne 0$.

(b) At rest: $v_x=0 \Rightarrow t=4$ and $v_y=0 \Rightarrow t=2$, and these are different times, so the particle is never instantaneously at rest (M1) (A1).

(c) $\mathbf{a}=-\mathbf{i}+2t\mathbf{j}$ m/s² (M1); at $t=1$, $\mathbf{a}=-\mathbf{i}+2\mathbf{j}$ m/s² (A1).

## Exam technique and mark-scheme wording

- "Find an expression for the velocity": differentiate each component. Write $\mathbf{v}=\ldots\mathbf{i}+\ldots\mathbf{j}$ and include the units; component form earns both marks only if both parts are right.
- "Given that the particle is at the point with position vector … at $t=0$": this is the initial condition. Integrate first, then find the constant vector $\mathbf{c}$; it must be a vector, not a single number.
- "Find the speed": you must take the magnitude of the velocity vector. Writing the velocity vector alone gains nothing for the speed.
- "Find the direction of motion" or "find the bearing": state the axis or direction you measure from, check the quadrant from the signs of $v_x$ and $v_y$, and give an angle in degrees (3 significant figures) or a three-figure bearing.
- "Find the displacement" from time $t_1$ to $t_2$: it is a vector $\mathbf{r}(t_2)-\mathbf{r}(t_1)$ (or $\int_{t_1}^{t_2}\mathbf{v}\,dt$), not the distance travelled.
- "Show that the particle is instantaneously at rest at…": solve $v_x=0$ and $v_y=0$ and show they give the **same** time.
- Do not use suvat component equations when acceleration is a function of time; the question stem often says "acceleration is not constant" or gives $t$ in the formula.
- Keep the vectors in $\mathbf{i},\mathbf{j}$ form throughout and only compute scalars at the end; then round to 3 significant figures.

## Common examiner mistakes

1. Using constant-acceleration formulas with an acceleration that depends on time. Correct: differentiate or integrate each component.
2. Adding only one constant of integration for a vector. Correct: use a constant vector $\mathbf{c}=c_1\mathbf{i}+c_2\mathbf{j}$, found from $\mathbf{r}(0)$ or $\mathbf{v}(0)$.
3. Giving speed as the velocity vector, or as one component. Correct: speed $=\sqrt{v_x^2+v_y^2}$.
4. Forgetting to include the initial position when integrating a velocity to get a position vector. Correct: $\mathbf{r}(0)$ is the constant vector $\mathbf{c}$.
5. Calling the displacement the distance travelled. Correct: displacement is the change in position vector, a vector; distance is the total length of the path.
6. Taking an angle with $\tan\theta=v_y/v_x$ without checking signs, giving the wrong quadrant or bearing. Correct: draw a quick sketch and state the reference direction.
7. Saying "at rest" when only one component is zero. Correct: at rest means $\mathbf{v}=\mathbf{0}$, so both components vanish at the same instant.
8. Leaving off the units of $\mathbf{v}$ (m/s), $\mathbf{a}$ (m/s²) or $\mathbf{r}$ (m), or mixing km/h with m/s without converting.

## Self-check quiz

1. A particle has position vector $\mathbf{r}=(t^3-3t)\mathbf{i}+4t^2\mathbf{j}$ m. Find its velocity and acceleration at time $t$.
2. For the particle in question 1, find the speed when $t=1$.
3. A particle has acceleration $\mathbf{a}=4\mathbf{i}-6t\mathbf{j}$ m/s², initial velocity $\mathbf{0}$ and initial position $\mathbf{0}$. Find $\mathbf{v}$ and $\mathbf{r}$ at time $t$.
4. Using question 3, find the speed when $t=2$.
5. A particle has velocity $\mathbf{v}=(6-2t)\mathbf{i}+(t-3)\mathbf{j}$ m/s. Find the time when the particle is instantaneously at rest.
6. A particle has velocity $\mathbf{v}=2t\mathbf{i}+3\mathbf{j}$ m/s and is at the origin at $t=0$. Find its displacement from $t=0$ to $t=3$ and its magnitude.
7. Explain why the particle with velocity $\mathbf{v}=(4-t)\mathbf{i}+(t^2-4)\mathbf{j}$ in Example 4 is never at rest.

```youtube
id: vbEpEGLReUk
title: Variable Acceleration
channel: Maths Genie
```

## Self-check answers

1. $\mathbf{v}=(3t^2-3)\mathbf{i}+8t\mathbf{j}$ m/s (M1) (A1); $\mathbf{a}=6t\mathbf{i}+8\mathbf{j}$ m/s² (M1) (A1).
2. At $t=1$, $\mathbf{v}=0\mathbf{i}+8\mathbf{j}$ m/s (B1), so speed $=8$ m/s (A1).
3. $\mathbf{v}=4t\mathbf{i}-3t^2\mathbf{j}+\mathbf{c}$; $\mathbf{v}(0)=\mathbf{0} \Rightarrow \mathbf{c}=\mathbf{0}$, so $\mathbf{v}=4t\mathbf{i}-3t^2\mathbf{j}$ m/s (M1) (A1). $\mathbf{r}=2t^2\mathbf{i}-t^3\mathbf{j}+\mathbf{d}$; $\mathbf{r}(0)=\mathbf{0} \Rightarrow \mathbf{d}=\mathbf{0}$, so $\mathbf{r}=2t^2\mathbf{i}-t^3\mathbf{j}$ m (M1) (A1).
4. At $t=2$: $\mathbf{v}=8\mathbf{i}-12\mathbf{j}$ m/s (M1), speed $=\sqrt{64+144}=\sqrt{208}\approx 14.4$ m/s (M1) (A1).
5. $v_x=0 \Rightarrow t=3$; $v_y=0 \Rightarrow t=3$; both vanish at $t=3$ s, so the particle is instantaneously at rest at $t=3$ s (M1) (A1) (A1).
6. $\mathbf{r}=\int (2t\mathbf{i}+3\mathbf{j})\,dt=t^2\mathbf{i}+3t\mathbf{j}+\mathbf{c}$ with $\mathbf{c}=\mathbf{0}$ (M1). Displacement from $0$ to $3$ is $9\mathbf{i}+9\mathbf{j}$ m (M1) (A1). Magnitude $=\sqrt{81+81}=\sqrt{162}\approx 12.7$ m (M1) (A1).
7. At rest needs both components zero at the same time: $v_x=0$ at $t=4$, but at $t=4$, $v_y=16-4=12 \ne 0$; $v_y=0$ at $t=2$, but at $t=2$, $v_x=2 \ne 0$. No single instant makes both zero, so the particle is never at rest (B1) (B1).
