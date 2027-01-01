**Specification:** OCR A Level Mathematics A H240 — 3.02e Constant acceleration with vectors (Kinematics).

## What you need to know

**Analogy:** a boat crossing a river while the current pushes it. The boat's own push is one vector and the current is another; each one moves the boat in its own direction, and you add them as separate lists (east and north) rather than mixing them into one.

### Vectors in two dimensions

Motion in a plane needs two directions at once. Use unit vectors $\mathbf{i}$ (one unit in the positive $x$-direction) and $\mathbf{j}$ (one unit in the positive $y$-direction). A vector is written as a column or as components:

$$\mathbf{v}=x\mathbf{i}+y\mathbf{j}$$

The size (magnitude) of the vector is $|\mathbf{v}|=\sqrt{x^2+y^2}$. Its direction is found from $\tan\theta=\dfrac{y}{x}$ and the quadrant.

### Vector suvat formulae

When the acceleration $\mathbf{a}$ is constant (the same vector at every moment), the suvat formulae hold as **vector equations**:

$$\mathbf{v}=\mathbf{u}+\mathbf{a}t,\qquad \mathbf{s}=\mathbf{u}t+\frac{1}{2}\mathbf{a}t^2,\qquad \mathbf{s}=\frac{1}{2}(\mathbf{u}+\mathbf{v})t$$

Only the equations written with vectors work component by component. The scalar form $v^2=u^2+2as$ only works along a straight line with constant direction, so for vectors use the components separately:

$$\mathbf{v}=\mathbf{u}+\mathbf{a}t \text{ splits into } v_x=u_x+a_x t,\quad v_y=u_y+a_y t$$

$$\mathbf{s}=\mathbf{u}t+\frac{1}{2}\mathbf{a}t^2 \text{ splits into } s_x=u_x t+\frac{1}{2}a_x t^2,\quad s_y=u_y t+\frac{1}{2}a_y t^2$$

### The method for vector suvat problems

1. Write $\mathbf{u}$, $\mathbf{a}$ and any other known vector in $\mathbf{i},\mathbf{j}$ form.
2. Write the vector equation you need.
3. Treat the $\mathbf{i}$ components as one ordinary straight-line suvat problem, and the $\mathbf{j}$ components as a second, separate problem.
4. Combine the results back into one vector.
5. If the question asks for speed, use $|\mathbf{v}|=\sqrt{v_x^2+v_y^2}$. If it asks for direction, use $\tan\theta=\dfrac{v_y}{v_x}$ with the correct quadrant, or a bearing.

### Projectiles as a special case

For a projectile under gravity only, with $g=9.8\ \text{m/s}^2$:

- $\mathbf{a}=0\mathbf{i}-9.8\mathbf{j}\ \text{m/s}^2$ (no horizontal acceleration, vertical acceleration $9.8\ \text{m/s}^2$ downwards).
- If the launch speed is $U$ at angle $\theta$ above the horizontal, then $\mathbf{u}=U\cos\theta\,\mathbf{i}+U\sin\theta\,\mathbf{j}$.
- The horizontal component of velocity stays constant; the vertical component changes at $9.8\ \text{m/s}^2$.
- At the highest point, the $\mathbf{j}$ component of velocity is zero, but the $\mathbf{i}$ component is not.

## Key terms

| Term | Meaning |
|---|---|
| Vector | A quantity with magnitude and direction; in 2-D, $x\mathbf{i}+y\mathbf{j}$. |
| $\mathbf{i},\mathbf{j}$ | Unit vectors in the positive $x$ and $y$ directions. |
| Component | The part of a vector along an axis: $x$ along $\mathbf{i}$, $y$ along $\mathbf{j}$. |
| Magnitude | The size of a vector: $\sqrt{x^2+y^2}$, in m/s for velocity. |
| Position vector | A vector from the origin to the particle, in m. |
| Displacement vector $\mathbf{s}$ | Change in position, in m. |
| Constant acceleration vector | The same acceleration vector throughout the motion. |
| Projectile | A particle moving freely under gravity alone. |
| Bearing | A direction measured clockwise from north, written as three digits. |
| Trajectory | The path of the particle, found by eliminating $t$ from the components. |

## Worked examples

### Example 1: velocity from a vector suvat equation

A particle has initial velocity $\mathbf{u}=2\mathbf{i}+\mathbf{j}\ \text{m/s}$ and constant acceleration $\mathbf{a}=3\mathbf{i}-2\mathbf{j}\ \text{m/s}^2$. Find its velocity and displacement after 2 s.

1. $\mathbf{v}=\mathbf{u}+\mathbf{a}t=(2\mathbf{i}+\mathbf{j})+(3\mathbf{i}-2\mathbf{j})(2)$. (M1)
2. $\mathbf{v}=(2+6)\mathbf{i}+(1-4)\mathbf{j}=8\mathbf{i}-3\mathbf{j}\ \text{m/s}$. (A1)
3. $\mathbf{s}=\mathbf{u}t+\frac{1}{2}\mathbf{a}t^2=(2\mathbf{i}+\mathbf{j})(2)+\frac{1}{2}(3\mathbf{i}-2\mathbf{j})(4)$. (M1)
4. $\mathbf{s}=(4\mathbf{i}+2\mathbf{j})+(6\mathbf{i}-4\mathbf{j})=10\mathbf{i}-2\mathbf{j}\ \text{m}$. (A1)
5. Speed $=|\mathbf{v}|=\sqrt{8^2+(-3)^2}=\sqrt{73}=8.54\ \text{m/s}$ to 3 s.f. (M1, A1)

### Example 2: components going opposite ways

A particle has $\mathbf{u}=5\mathbf{i}+12\mathbf{j}\ \text{m/s}$ and $\mathbf{a}=-2\mathbf{i}-4\mathbf{j}\ \text{m/s}^2$. Find its velocity and speed after 3 s, and its displacement.

1. $v_x=u_x+a_x t=5-2(3)=-1\ \text{m/s}$; $v_y=u_y+a_y t=12-4(3)=0\ \text{m/s}$. (M1, A1)
2. $\mathbf{v}=-\mathbf{i}\ \text{m/s}$, so the speed is $1\ \text{m/s}$ in the negative $x$-direction. (A1)
3. $s_x=u_x t+\frac{1}{2}a_x t^2=5(3)+\frac{1}{2}(-2)(9)=15-9=6\ \text{m}$. (M1, A1)
4. $s_y=12(3)+\frac{1}{2}(-4)(9)=36-18=18\ \text{m}$. (A1)
5. $\mathbf{s}=6\mathbf{i}+18\mathbf{j}\ \text{m}$. (A1)

### Example 3: projectile components

A ball is kicked at $20\ \text{m/s}$ at $30^\circ$ above the horizontal from ground level. Take $g=9.8\ \text{m/s}^2$. Find the velocity and position at $t=1\ \text{s}$, and the time of flight.

1. $\mathbf{u}=20\cos30^\circ\,\mathbf{i}+20\sin30^\circ\,\mathbf{j}=17.32\mathbf{i}+10\mathbf{j}\ \text{m/s}$. (M1, A1)
2. $\mathbf{a}=-9.8\mathbf{j}\ \text{m/s}^2$. At $t=1$: $v_x=17.32\ \text{m/s}$, $v_y=10-9.8(1)=0.2\ \text{m/s}$. (M1, A1)
3. $\mathbf{v}=17.32\mathbf{i}+0.2\mathbf{j}\ \text{m/s}$, speed $\approx17.3\ \text{m/s}$ to 3 s.f. (A1)
4. Position: $s_x=17.32(1)=17.32\ \text{m}$, $s_y=10(1)-\frac{1}{2}(9.8)(1)^2=10-4.9=5.1\ \text{m}$. (M1, A1)
5. Time of flight: $s_y=0$ gives $t(10-4.9t)=0$, so $t=\dfrac{10}{4.9}=2.04\ \text{s}$ to 3 s.f. (M1, A1)

### Example 4: highest point of a projectile

For the ball in Example 3, find the highest point and the velocity there.

1. At the highest point $v_y=0$: $10-9.8t=0$, so $t=\dfrac{10}{9.8}=1.02\ \text{s}$. (M1, A1)
2. $s_y=10(1.0204)-\frac{1}{2}(9.8)(1.0204)^2=10.204-5.102=5.10\ \text{m}$ to 3 s.f. (M1, A1)
3. $s_x=17.32(1.0204)=17.7\ \text{m}$ to 3 s.f. (A1)
4. At that moment $\mathbf{v}=17.32\mathbf{i}+0\mathbf{j}\ \text{m/s}$: horizontal only, speed $17.3\ \text{m/s}$. (A1)

## Exam technique and mark-scheme wording

- Write vectors in $\mathbf{i},\mathbf{j}$ form before substituting. M1 is for using the vector equation or resolving into components.
- "Find the velocity" expects a vector answer (or a speed with a direction). A speed alone does not answer a velocity question.
- "Find the speed" needs the magnitude $\sqrt{v_x^2+v_y^2}$. A1 for the value with units.
- "Show that the particle is momentarily at rest" means **both** components are zero at the same time. State $v_x=0$ and $v_y=0$.
- "Find the time of flight" for a projectile launched from ground level: put $s_y=0$ and take the non-zero root. Show the factorised quadratic.
- For the highest point: set $v_y=0$. Do not set $v_x=0$.
- In AO3 questions, state the modelling assumptions: the ball is a particle, air resistance is negligible, $g$ is constant.
- Keep $g=9.8\ \text{m/s}^2$ unless told otherwise. Angles in degrees unless the question gives radians.

## Common examiner mistakes

1. Using $v^2=u^2+2as$ with vector magnitudes and then working out a direction. Correct: apply suvat to the $\mathbf{i}$ and $\mathbf{j}$ components separately.
2. Treating the highest point of a projectile as "velocity is zero". Correct: only the vertical component is zero.
3. Giving acceleration as $-9.8$ without a direction in a vector question. Correct: $\mathbf{a}=-9.8\mathbf{j}\ \text{m/s}^2$ (with $\mathbf{j}$ upwards).
4. Mixing $\mathbf{i}$ and $\mathbf{j}$ components in one scalar equation. Correct: keep two separate columns of working.
5. Forgetting the initial velocity's $\mathbf{j}$ component is $U\sin\theta$ and the $\mathbf{i}$ component is $U\cos\theta$. Correct: check which trigonometric function belongs to each.
6. Rounding $\cos30^\circ$ too early (e.g. to $0.9$) before squaring. Correct: keep full accuracy and round at the end.
7. Answering "speed" when the question asks for "velocity" (or the reverse). Correct: velocity needs a direction.

## Self-check quiz

1. State the vector equation for velocity with constant acceleration, and write its two component equations.
2. A particle has $\mathbf{u}=3\mathbf{i}-\mathbf{j}\ \text{m/s}$ and $\mathbf{a}=\mathbf{i}+2\mathbf{j}\ \text{m/s}^2$. Find its velocity after 4 s.
3. For the particle in question 2, find its displacement after 4 s and its speed at that moment.
4. A particle has $\mathbf{u}=4\mathbf{i}+6\mathbf{j}\ \text{m/s}$ and $\mathbf{a}=-3\mathbf{j}\ \text{m/s}^2$. Find when it is moving horizontally and its velocity then.
5. A stone is thrown at $25\ \text{m/s}$ at $40^\circ$ to the horizontal. Write its initial velocity in $\mathbf{i},\mathbf{j}$ form ($g=9.8\ \text{m/s}^2$).
6. For the stone in question 5, find the time to the highest point and the maximum height above the launch point.
7. Explain why the horizontal speed of a projectile is constant when air resistance is ignored.
8. A particle has $\mathbf{u}=2\mathbf{i}+2\mathbf{j}\ \text{m/s}$ and $\mathbf{a}=-2\mathbf{i}-2\mathbf{j}\ \text{m/s}^2$. Find its speed after 3 s.

```youtube
id: v1N4WVnqxnU
title: Constant Acceleration Vectors : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $\mathbf{v}=\mathbf{u}+\mathbf{a}t$ (1): $v_x=u_x+a_x t$ and $v_y=u_y+a_y t$ (1).
2. $\mathbf{v}=(3\mathbf{i}-\mathbf{j})+(\mathbf{i}+2\mathbf{j})(4)=7\mathbf{i}+7\mathbf{j}\ \text{m/s}$ (M1, A1).
3. $\mathbf{s}=(3\mathbf{i}-\mathbf{j})(4)+\frac{1}{2}(\mathbf{i}+2\mathbf{j})(16)=12\mathbf{i}-4\mathbf{j}+8\mathbf{i}+16\mathbf{j}=20\mathbf{i}+12\mathbf{j}\ \text{m}$ (M1, A1). Speed $=\sqrt{7^2+7^2}=9.90\ \text{m/s}$ to 3 s.f. (M1, A1).
4. Moving horizontally means $v_y=0$: $6-3t=0$, so $t=2\ \text{s}$ (A1). $\mathbf{v}=4\mathbf{i}+0\mathbf{j}\ \text{m/s}$ (A1).
5. $25\cos40^\circ\,\mathbf{i}+25\sin40^\circ\,\mathbf{j}=19.2\mathbf{i}+16.1\mathbf{j}\ \text{m/s}$ to 3 s.f. (M1, A1).
6. $v_y=0$: $16.07-9.8t=0$, $t=1.64\ \text{s}$ (M1, A1). $s_y=16.07(1.64)-\frac{1}{2}(9.8)(1.64)^2=26.4-13.2=13.2\ \text{m}$ to 3 s.f. (M1, A1).
7. Gravity acts vertically only, so there is no horizontal force (1) and no horizontal acceleration; the $\mathbf{i}$ component of velocity is constant (1).
8. $v_x=2-2(3)=-4\ \text{m/s}$, $v_y=2-2(3)=-4\ \text{m/s}$ (M1). Speed $=\sqrt{16+16}=5.66\ \text{m/s}$ to 3 s.f. (M1, A1).
