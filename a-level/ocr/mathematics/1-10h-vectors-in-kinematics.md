**Specification:** OCR A Level Mathematics A H240 — 1.10h Vectors in kinematics (Vectors).

## What you need to know

In two dimensions, the **suvat** equations of constant acceleration hold in vector form: displacement, initial velocity, final velocity and acceleration are all vectors, and the same equations apply component by component. Motion in the $x$-direction and the $y$-direction are independent, so you can solve each direction separately, with the time $t$ shared between them.

**Analogy:** a drone flying over a field has an east–west speed and a north–south speed at the same time. Its horizontal motion and vertical motion are like two separate runners on two tracks who start and stop together: neither affects the other, but they share the same clock $t$. Vectors let you write both runners' equations in one line.

### 1. Vector suvat equations

For constant acceleration $\mathbf{a}$, initial velocity $\mathbf{u}$, final velocity $\mathbf{v}$, displacement $\mathbf{s}$ in time $t$:

$$\mathbf{v}=\mathbf{u}+\mathbf{a}t,\qquad \mathbf{s}=\mathbf{u}t+\tfrac{1}{2}\mathbf{a}t^{2},\qquad \mathbf{s}=\tfrac{1}{2}(\mathbf{u}+\mathbf{v})t.$$

The fourth equation is used in component form: $v_x^2=u_x^2+2a_xs_x$ and $v_y^2=u_y^2+2a_ys_y$. Each equation holds for each component separately.

### 2. Component equations

Write $\mathbf{u}=u_x\mathbf{i}+u_y\mathbf{j}$, $\mathbf{a}=a_x\mathbf{i}+a_y\mathbf{j}$, and so on. Then for constant acceleration:

$$v_x=u_x+a_xt,\qquad v_y=u_y+a_yt,$$

$$s_x=u_xt+\tfrac{1}{2}a_xt^{2},\qquad s_y=u_yt+\tfrac{1}{2}a_yt^{2}.$$

Numbered method for a vector kinematics question:

1. Write $\mathbf{u}$, $\mathbf{a}$ (and $\mathbf{s}$ or $\mathbf{v}$) in component form using $\mathbf{i}$ and $\mathbf{j}$ with directions stated.
2. Choose the component direction you need and write the scalar equation for that direction.
3. Solve for the unknown.
4. Repeat in the other direction with the same value of $t$.
5. Reassemble the vector if asked, then find magnitude and direction.

### 3. Position vectors and velocity

If a particle is at position vector $\mathbf{r}_0$ at time $0$, then for constant acceleration its position at time $t$ is

$$\mathbf{r}=\mathbf{r}_0+\mathbf{u}t+\tfrac{1}{2}\mathbf{a}t^{2}.$$

Its velocity at time $t$ is $\mathbf{v}=\mathbf{u}+\mathbf{a}t$. The **displacement** after time $t$ is $\mathbf{s}=\mathbf{r}-\mathbf{r}_0$ (the change in position vector, end minus start), not the position vector itself.

### 4. Velocity, speed and direction

- The **velocity** is the vector $\mathbf{v}=v_x\mathbf{i}+v_y\mathbf{j}$ m/s.
- The **speed** is the magnitude $|\mathbf{v}|=\sqrt{v_x^2+v_y^2}$.
- The **direction of motion** is the direction of $\mathbf{v}$: an angle from a stated axis, or a bearing with three digits.
- The particle is **moving due east** when $v_y=0$ and $v_x>0$; **due north** when $v_x=0$ and $v_y>0$; **stationary** when both components are zero.

### 5. Constant acceleration under gravity (projectiles)

Take $\mathbf{i}$ horizontal and $\mathbf{j}$ vertically upwards, with gravitational acceleration $g$ downwards, so the acceleration vector is $\mathbf{a}=-g\mathbf{j}$ (with $g=9.8$ m/s² or $g=10$ as the question specifies):

- Horizontal: $a_x=0$, so $v_x=u_x$ (constant) and $x=u_xt$. The horizontal motion is constant velocity.
- Vertical: $a_y=-g$, so $v_y=u_y-gt$ and $y=u_yt-\frac{1}{2}gt^2$.
- At the **highest point** $v_y=0$; the speed there is $|v_x|=u_x$.
- The time of flight, or range, or angle of impact is found by solving the component equations and combining the final velocity components.
- Assumptions: no air resistance, constant uniform $g$, the projectile is treated as a particle.

### 6. Interpreting and checking

- Units: displacements in m, velocities in m/s, acceleration in m/s², time in s. If a velocity is in km/h, convert (divide by 3.6).
- A negative component means the direction is opposite to the positive axis you chose.
- When a question asks for "the displacement from the starting point", give $\mathbf{r}-\mathbf{r}_0$ and then its magnitude; do not confuse the displacement with the distance travelled (which can be longer).
- Check reasonableness: a flight time or speed must be positive; a projectile's vertical velocity changes sign at the highest point.

## Key terms

| Term | Meaning |
| --- | --- |
| Vector kinematics | Solving motion problems using displacement, velocity and acceleration as vectors |
| Component equation | A scalar suvat equation applied to one direction: e.g. $v_x=u_x+a_xt$ |
| Position vector | $\mathbf r(t)$, the vector from the origin to the particle at time $t$ |
| Displacement | The change in position, $\mathbf s=\mathbf r-\mathbf r_0$, a vector |
| Velocity | The rate of change of displacement, a vector; its magnitude is speed |
| Speed | The magnitude of velocity, $\lvert\mathbf v\rvert=\sqrt{v_x^2+v_y^2}$ |
| Due east / due north | Motion with zero component in the perpendicular direction, in the stated sense |
| Projectile | A particle moving only under gravity after projection; acceleration $g$ downwards |
| Highest point | The point where the vertical velocity component is zero |
| Uniform acceleration | Acceleration constant in magnitude and direction; required for suvat equations |
| Modelling assumption | A simplification such as no air resistance or a flat surface |

## Worked examples

### Example 1: velocity after a time (3 marks)

A particle has initial velocity $\mathbf{u}=3\mathbf{i}+5\mathbf{j}$ m/s and constant acceleration $\mathbf{a}=2\mathbf{i}-\mathbf{j}$ m/s². Find its velocity and speed after 4 s.

1. $\mathbf{v}=\mathbf{u}+\mathbf{a}t=(3\mathbf{i}+5\mathbf{j})+4(2\mathbf{i}-\mathbf{j})=(3+8)\mathbf{i}+(5-4)\mathbf{j}$ (M1).
2. $\mathbf{v}=11\mathbf{i}+\mathbf{j}$ m/s (A1).
3. Speed $=\sqrt{11^2+1^2}=\sqrt{122}$ m/s $\approx 11.0$ m/s (to 3 s.f.) (A1).

### Example 2: finding a direction of motion (3 marks)

A particle has position vector $\mathbf{r}=(t^{2}-4t)\mathbf{i}+(3t)\mathbf{j}$ m at time $t$ s. At what time does it move due north?

1. Velocity is $\mathbf{v}=\frac{d\mathbf{r}}{dt}=(2t-4)\mathbf{i}+3\mathbf{j}$ m/s (M1).
2. Due north means the $\mathbf{i}$-component is zero: $2t-4=0$ (M1).
3. $t=2$ s (A1).

### Example 3: constant acceleration components (4 marks)

A particle starts at the origin with velocity $4\mathbf{i}+2\mathbf{j}$ m/s and constant acceleration $-2\mathbf{i}+0\mathbf{j}$ m/s². Find its position vector after 5 s.

1. $\mathbf{s}=\mathbf{u}t+\frac{1}{2}\mathbf{a}t^{2}$ (M1).
2. $\mathbf{u}t=20\mathbf{i}+10\mathbf{j}$; $\frac{1}{2}\mathbf{a}t^{2}=\frac{1}{2}(-2)(25)\mathbf{i}=-25\mathbf{i}$ (M1).
3. $\mathbf{s}=(20-25)\mathbf{i}+10\mathbf{j}=-5\mathbf{i}+10\mathbf{j}$ m (A1).
4. Position vector $=-5\mathbf{i}+10\mathbf{j}$ m, since $\mathbf{r}_0=\mathbf{0}$ (A1).

### Example 4: projectile — highest point (4 marks)

A ball is projected with velocity $\mathbf{u}=12\mathbf{i}+20\mathbf{j}$ m/s from ground level. Take $g=10$ m/s² vertically downwards. Find the time to reach the highest point and the speed there.

1. Vertically: $v_y=u_y-gt=20-10t$ (M1).
2. At the highest point $v_y=0$: $t=2$ s (A1).
3. Horizontally $v_x=12$ is constant, and $v_y=0$ there (M1).
4. Speed $=\sqrt{12^2+0^2}=12$ m/s (A1).

## Exam technique and mark-scheme wording

- Write the component equations separately: $v_x=u_x+a_xt$ for the $\mathbf{i}$-direction and $v_y=u_y+a_yt$ for the $\mathbf{j}$-direction. Each correct equation earns method marks.
- The value of $t$ is the same in both directions; never solve for two different times.
- "Find the speed" needs the magnitude $\sqrt{v_x^2+v_y^2}$, not just a component. "Find the velocity" needs the vector.
- "Moving due east" means $v_y=0$ and $v_x>0$; state both (some marks are for rejecting the wrong sign).
- When differentiating a position vector, differentiate each component: $\mathbf{v}=\dot{x}\mathbf{i}+\dot{y}\mathbf{j}$.
- Displacement $\mathbf{s}$ and position $\mathbf{r}$ differ by the starting position: $\mathbf{s}=\mathbf{r}-\mathbf{r}_0$.
- Choose and state the sign convention (for example $\mathbf{j}$ vertically upwards) and keep it; gravity is then $-g\mathbf{j}$.
- Round to 3 significant figures unless told otherwise, and keep units throughout.

## Common examiner mistakes

1. Adding speeds instead of components: taking the final speed as $v_x+v_y$. Correct: $\sqrt{v_x^2+v_y^2}$.
2. Using a different time in the $x$ and $y$ directions. Correct: the same $t$ applies to both directions.
3. Taking gravity as $+g$ when $\mathbf{j}$ is upwards. Correct: $\mathbf{a}=-g\mathbf{j}$; with $g=10$, $a_y=-10$.
4. Confusing the position vector with displacement: answering $s_x=u_xt+\frac12a_xt^2$ as the position when the start is not the origin. Correct: $\mathbf{r}=\mathbf{r}_0+\mathbf{s}$.
5. Forgetting to state a sign convention and reporting directions wrongly. Correct: define $\mathbf{i}$ and $\mathbf{j}$ and interpret signs in words.
6. Saying the projectile's speed is zero at the highest point. Correct: the vertical component is zero, but the horizontal speed $u_x$ remains.
7. In "moving due north", accepting $t$ where $v_x=0$ but $v_y<0$. Correct: check the sign of the other component.
8. Trying to differentiate the unit vectors $\mathbf{i}$ and $\mathbf{j}$ along with the components. Correct: $\mathbf{i}$ and $\mathbf{j}$ are constant, so $\frac{d}{dt}(x\mathbf{i}+y\mathbf{j})=\dot{x}\mathbf{i}+\dot{y}\mathbf{j}$: differentiate only the components.

## Self-check quiz

1. $\mathbf{u}=2\mathbf{i}+\mathbf{j}$ m/s and $\mathbf{a}=3\mathbf{i}-2\mathbf{j}$ m/s². Find $\mathbf{v}$ after 2 s.
2. For the same particle, find the speed after 2 s.
3. A particle starts from rest at the origin and has acceleration $4\mathbf{i}+0\mathbf{j}$ m/s². Find its displacement after 3 s.
4. $\mathbf{r}=(2t)\mathbf{i}+(6-t^{2})\mathbf{j}$ m. Find the velocity at $t=1$ s.
5. For the same $\mathbf{r}$, find the time when the particle's motion is horizontal.
6. A stone is thrown with $\mathbf{u}=8\mathbf{i}+14\mathbf{j}$ m/s and $g=10$ m/s² downwards. Find the time to the highest point.
7. For that stone, find its speed at the highest point.
8. Explain why the horizontal and vertical motions of a projectile can be treated separately.

```youtube
id: yGfwQ-oORIY
title: Vectors - Constant Acceleration Formulae - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\mathbf{v}=(2+6)\mathbf{i}+(1-4)\mathbf{j}=8\mathbf{i}-3\mathbf{j}$ m/s (M1, A1).
2. $\sqrt{64+9}=\sqrt{73}\approx 8.54$ m/s (M1, A1).
3. $\mathbf{s}=\mathbf{u}t+\frac12\mathbf{a}t^{2}=\mathbf{0}+\frac12(4)(9)\mathbf{i}=18\mathbf{i}$ m (M1, A1).
4. $\mathbf{v}=2\mathbf{i}-2t\mathbf{j}$, so at $t=1$: $\mathbf{v}=2\mathbf{i}-2\mathbf{j}$ m/s (M1, A1).
5. Horizontal motion means $v_y=0$: $-2t=0$, so $t=0$ s (the initial instant) (M1, A1).
6. $v_y=14-10t=0$ gives $t=1.4$ s (M1, A1).
7. At the highest point $v_y=0$ and $v_x=8$, so speed $=8$ m/s (M1, A1).
8. The horizontal and vertical directions are independent components; gravity acts only vertically, so $a_x=0$ and the horizontal velocity is constant, while $a_y=-g$. The same time $t$ links the two directions (2 marks).
