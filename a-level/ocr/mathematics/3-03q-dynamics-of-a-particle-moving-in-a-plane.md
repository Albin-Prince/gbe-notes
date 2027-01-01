**Specification:** OCR A Level Mathematics A H240 — 3.03q Dynamics of a particle moving in a plane (Forces and Newton's laws).

## What you need to know

**Analogy:** a paper boat on a stream is pushed by the water (east) and the wind (north) at the same time. Track the east–west push and the north–south push separately; together they decide the path. Vectors do this in one line.

### 1. Newton's second law in vector form

For a particle of constant mass $m$ (kg) with resultant force $\mathbf F$ (N):

$$\mathbf F=m\mathbf a$$

The acceleration $\mathbf a$ (m/s²) is a vector in the same direction as $\mathbf F$. In a plane, use the unit vectors $\mathbf i$ (the $x$-direction) and $\mathbf j$ (the $y$-direction):

$$\mathbf F=F_x\mathbf i+F_y\mathbf j,\qquad \mathbf a=\frac{\mathbf F}{m}=\frac{F_x}{m}\mathbf i+\frac{F_y}{m}\mathbf j$$

The two directions are independent. A force with no $\mathbf j$ part (no north–south part) cannot change the north–south velocity.

### 2. Constant force gives constant acceleration

1. Write the force as a vector (or find the resultant force vector if there are several).
2. Divide each component by the mass: $a_x=\frac{F_x}{m}$ and $a_y=\frac{F_y}{m}$.
3. Use the constant-acceleration equations on each component, or in vector form:
$$\mathbf v=\mathbf u+\mathbf a t,\qquad \mathbf s=\mathbf u t+\tfrac12\mathbf a t^2$$
4. Speed is the magnitude of velocity: $\lvert\mathbf v\rvert=\sqrt{v_x^2+v_y^2}$. Never add the components as plain numbers.

### 3. A force that changes with time

If the force depends on time $t$, the acceleration changes too, so constant-acceleration equations do not apply. Use calculus on each component:

$$\mathbf a(t)=\frac{\mathbf F(t)}{m}$$

$$\mathbf v(t)=\mathbf u+\int_0^t\mathbf a(s)\,\mathrm{d}s,\qquad \mathbf r(t)=\mathbf r_0+\int_0^t\mathbf v(s)\,\mathrm{d}s$$

Steps:
1. Write $\mathbf a$ as a vector function of $t$ by dividing $\mathbf F$ by $m$.
2. Integrate each component once to get $\mathbf v$, using the initial velocity to fix the constant vector.
3. Integrate again to get the position vector $\mathbf r$, using the initial position.
4. Substitute the given time, then state units: m/s for velocity, m for position.

### 4. From position to force

If the position vector $\mathbf r(t)$ is given, differentiate twice, component by component:

$$\mathbf v=\frac{\mathrm{d}\mathbf r}{\mathrm{d}t},\qquad \mathbf a=\frac{\mathrm{d}\mathbf v}{\mathrm{d}t},\qquad \mathbf F=m\mathbf a$$

For example $\mathbf r=(3t^2\mathbf i+t^3\mathbf j)$ m gives $\mathbf v=6t\mathbf i+3t^2\mathbf j$ and $\mathbf a=6\mathbf i+6t\mathbf j$.

### 5. Interpreting the answers

- The velocity vector at any instant points along the direction of motion at that instant.
- If the question asks for a vector, give it as "...$\mathbf i$...$\mathbf j$" or "...$\mathbf i$ + ...$\mathbf j$"; if it asks for magnitude, give a number with units.
- Check the dimensions: force divided by mass gives m/s², not N.

## Key terms

| Term | Meaning |
|---|---|
| Vector | Quantity with magnitude and direction, written with $\mathbf i$ and $\mathbf j$ parts. |
| Position vector $\mathbf r$ | Vector from the origin to the particle, in metres. |
| Velocity $\mathbf v$ | Rate of change of position, $\frac{\mathrm{d}\mathbf r}{\mathrm{d}t}$, in m/s. |
| Acceleration $\mathbf a$ | Rate of change of velocity, $\frac{\mathrm{d}\mathbf v}{\mathrm{d}t}$, in m/s². |
| Resultant force | Vector sum of all forces on the particle, in newtons. |
| Newton's second law | $\mathbf F=m\mathbf a$: resultant force equals mass times acceleration. |
| Component | Part of a vector along the $\mathbf i$ or $\mathbf j$ direction. |
| Initial conditions | Starting values, such as "starts from rest at the origin"; they fix constants of integration. |
| Speed | Magnitude of velocity, $\lvert\mathbf v\rvert=\sqrt{v_x^2+v_y^2}$. |
| Constant acceleration | Acceleration with the same size and direction for the whole motion. |
| Trajectory | The path $\mathbf r(t)$ of the particle. |
| Dynamics | The study of motion caused by forces. |

## Worked examples

### Example 1 (5 marks)
A particle of mass 4 kg is at the origin at $t=0$ with velocity zero under a force $\mathbf F=(4t\mathbf i+8\mathbf j)$ N. Find its velocity and position at time $t$.

1. $\mathbf a=\frac{\mathbf F}{4}=t\mathbf i+2\mathbf j$ m/s² (M1).
2. $\mathbf v=\mathbf 0+\int_0^t(s\mathbf i+2\mathbf j)\,\mathrm{d}s=\left(\frac{t^2}{2}\mathbf i+2t\mathbf j\right)$ m/s (M1 A1).
3. $\mathbf r=\mathbf 0+\int_0^t\left(\frac{s^2}{2}\mathbf i+2s\mathbf j\right)\mathrm{d}s=\left(\frac{t^3}{6}\mathbf i+t^2\mathbf j\right)$ m (M1 A1).
At $t=3$ s: $\mathbf v=(4.5\mathbf i+6\mathbf j)$ m/s, so speed $=\sqrt{4.5^2+6^2}=7.5$ m/s.

### Example 2 (4 marks)
A constant force $\mathbf F=(12\mathbf i+5\mathbf j)$ N acts on a 3 kg particle initially at rest at the origin. Find its speed after 3 s.

1. $\mathbf a=\frac{12\mathbf i+5\mathbf j}{3}=4\mathbf i+\frac53\mathbf j$ m/s² (M1).
2. $\mathbf v=\mathbf a t=(12\mathbf i+5\mathbf j)$ m/s at $t=3$ (A1).
3. Speed $=\sqrt{12^2+5^2}=13$ m/s (M1 A1).

### Example 3 (5 marks)
A 2 kg particle has position vector $\mathbf r=(3t^2\mathbf i+t^3\mathbf j)$ m at time $t$. Find the magnitude of the force on it at $t=2$ s.

1. $\mathbf v=6t\mathbf i+3t^2\mathbf j$ m/s (M1).
2. $\mathbf a=6\mathbf i+6t\mathbf j$ m/s² (M1 A1).
3. At $t=2$: $\mathbf a=6\mathbf i+12\mathbf j$, magnitude $\sqrt{36+144}=\sqrt{180}\approx13.4$ m/s² (M1).
4. $\mathbf F=2\mathbf a=(12\mathbf i+24\mathbf j)$ N, magnitude $\sqrt{12^2+24^2}\approx26.8$ N (A1).

## Exam technique and mark-scheme wording

- Command words: "Find the velocity" expects a vector; "Find the speed" expects a magnitude with units.
- M marks come from dividing force by mass, integrating correctly and using the initial conditions; A marks from the correct vector and the final value with units.
- Show the integration step: write $\mathbf v=\mathbf u+\int\mathbf a\,\mathrm{d}t$ and substitute limits, so the examiner can see the constant handled.
- For "show that ...", keep the exact fractions (such as $\frac{t^3}{6}$) and only evaluate at the end.
- If a particle "passes through the origin at $t=0$", then $\mathbf r_0=\mathbf 0$; if it "starts from rest", then $\mathbf u=\mathbf 0$.
- AO2: a force given with a vector $\mathbf i,\mathbf j$ or a position vector is a cue to use vector calculus.

## Common examiner mistakes

1. Integrating the force instead of the acceleration: correct first step is $\mathbf a=\frac{\mathbf F}{m}$.
2. Forgetting the initial-velocity constant when the particle does not start from rest: add $\mathbf u$ to the velocity integral.
3. Treating speed as $v_x+v_y$: correct answer is $\sqrt{v_x^2+v_y^2}$.
4. Integrating when the question gives $\mathbf r(t)$ and asks for the force: differentiate twice instead.
5. Applying a $\mathbf j$ force to the $\mathbf i$ component, or mixing the two directions.
6. Leaving the answer as a vector when the question asks for a magnitude, or giving a number with no units (m/s², m/s, N, m).
7. Not substituting the given time, or rounding too early.

## Self-check quiz

1. A force $(6\mathbf i+8\mathbf j)$ N acts on a 2 kg particle. Find the acceleration vector and its magnitude.
2. The particle in question 1 starts from rest. Find its speed after 2 s.
3. A 1 kg particle starts from rest under a force $(2t\mathbf i+6t^2\mathbf j)$ N. Find its velocity at time $t$.
4. A 3 kg particle has $\mathbf r=(t^3\mathbf i+2t^2\mathbf j)$ m. Find the magnitude of the force at $t=1$ s.
5. A particle has velocity $(4\mathbf i-3\mathbf j)$ m/s at $t=0$ and constant acceleration $(2\mathbf i+\mathbf j)$ m/s². Find its speed at $t=3$ s.
6. Explain why an eastward force cannot change the northward component of a particle's velocity.
7. A 5 kg particle starts from rest at the origin under a force $(10\mathbf i-15\mathbf j)$ N for 4 s. Find its distance from the origin at the end.
8. A particle moves with velocity $(6t\mathbf i+3\mathbf j)$ m/s and is at the origin at $t=0$. Find its position vector at $t=2$ s and its acceleration vector.

```youtube
id: jzJqQxGb9Ww
title: Newton's Second Law
channel: Maths Genie
```

## Self-check answers

1. $\mathbf a=\frac{6\mathbf i+8\mathbf j}{2}=3\mathbf i+4\mathbf j$ m/s²; magnitude $\sqrt{3^2+4^2}=5$ m/s² (M1, A1, A1).
2. $\mathbf v=\mathbf a t=(6\mathbf i+8\mathbf j)$ m/s; speed $\sqrt{36+64}=10$ m/s (M1, A1).
3. $\mathbf v=\int_0^t(2s\mathbf i+6s^2\mathbf j)\,\mathrm{d}s=(t^2\mathbf i+2t^3\mathbf j)$ m/s (M1, A1, A1).
4. $\mathbf v=3t^2\mathbf i+4t\mathbf j$, $\mathbf a=6t\mathbf i+4\mathbf j$; at $t=1$, $\mathbf a=6\mathbf i+4\mathbf j$; $\mathbf F=3\mathbf a=(18\mathbf i+12\mathbf j)$ N, magnitude $\sqrt{324+144}=\sqrt{468}\approx21.6$ N (M1, A1, M1, A1).
5. $\mathbf v=(4\mathbf i-3\mathbf j)+3(2\mathbf i+\mathbf j)=(10\mathbf i+0\mathbf j)$ m/s; speed $=10$ m/s (M1, A1, A1).
6. By $\mathbf F=m\mathbf a$ the acceleration has the same direction as the force. An eastward force gives the acceleration no northward component, so the northward velocity stays constant (B1, B1).
7. $\mathbf a=(2\mathbf i-3\mathbf j)$ m/s²; $\mathbf s=\tfrac12\mathbf a t^2=\tfrac12(2\mathbf i-3\mathbf j)(16)=(16\mathbf i-24\mathbf j)$ m; distance $=\sqrt{16^2+24^2}=\sqrt{832}\approx28.8$ m (M1, A1, M1, A1).
8. $\mathbf r=\int_0^2(6t\mathbf i+3\mathbf j)\,\mathrm{d}t=(3t^2\mathbf i+3t\mathbf j)$ at $t=2$ gives $(12\mathbf i+6\mathbf j)$ m (M1, A1). $\mathbf a=\frac{\mathrm{d}\mathbf v}{\mathrm{d}t}=6\mathbf i$ m/s² (A1).
