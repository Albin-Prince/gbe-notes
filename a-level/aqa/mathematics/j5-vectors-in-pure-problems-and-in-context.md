**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, J5.

## What you need to know

**Analogy:** vectors are arrows that you can slide anywhere without turning them. Pure geometry questions ask what shape the arrows make (a parallelogram, a line, a half-way point); context questions use the same arrows for forces, velocities and movement, where the direction is part of the physical meaning.

### 1. Vectors in pure problems

Let $\mathbf a$ and $\mathbf b$ be the position vectors of $A$ and $B$ from the origin $O$. Useful facts, all from $\overrightarrow{AB}=\mathbf b-\mathbf a$:

- **Midpoint theorem:** if $M$ and $N$ are the midpoints of $OA$ and $OB$, then $\overrightarrow{MN}=\frac12\overrightarrow{AB}$. So $MN$ is parallel to $AB$ and half its length.
- **Parallelogram:** $OACB$ is a parallelogram when $\overrightarrow{OA}=\overrightarrow{BC}$ (equivalently $\overrightarrow{OB}=\overrightarrow{AC}$).
- **Parallel:** $\overrightarrow{AB}=k\overrightarrow{CD}$ for a scalar $k$.
- **Collinear points:** $A$, $B$, $C$ lie on one straight line when $\overrightarrow{AB}=k\overrightarrow{AC}$ and they share $A$.
- **Equal lengths:** show the magnitudes of the two displacements are the same.

The general method for a vector proof:

1. Choose two base vectors (for example $\mathbf a=\overrightarrow{OA}$ and $\mathbf b=\overrightarrow{OB}$) and state them.
2. Express every vector in the figure in terms of $\mathbf a$ and $\mathbf b$, using $\overrightarrow{PQ}=\mathbf q-\mathbf p$ and midpoint facts.
3. Simplify to reach the target relation, for example $\overrightarrow{MN}=\frac12\overrightarrow{AB}$.
4. Finish with a sentence: scalar multiple means parallel, and state the length factor.

### 2. Vectors in mechanics: forces and motion

**Forces.** Forces are vectors measured in newtons (N). The **resultant** force is their vector sum.
- A particle in **equilibrium** has resultant force zero: the sum of all forces is $\mathbf 0$, so the sum of $\mathbf i$ components is $0$ and the sum of $\mathbf j$ components is $0$.
- With three forces in equilibrium, the third force is the negative of the sum of the other two.
- For a force of magnitude $F$ at angle $\theta$ to the positive $x$-axis, the components are $F\cos\theta$ and $F\sin\theta$.

**Kinematics.** A moving particle has a position vector $\mathbf r(t)$ that depends on time $t$. Then velocity $\mathbf v=\frac{d\mathbf r}{dt}$ and acceleration $\mathbf a=\frac{d\mathbf v}{dt}$, differentiating each component separately.
- Speed is the magnitude $\lvert\mathbf v\rvert$.
- At rest means $\mathbf v=\mathbf 0$.
- Integration reverses the process: $\mathbf r=\int\mathbf v\,dt+\mathbf c_0$, where $\mathbf c_0$ is the position at $t=0$.

**Velocity vectors** add tip to tail (a boat relative to the water and the water relative to the bank gives the boat relative to the bank).

### 3. Choosing a method

1. Read the question and decide: pure geometry (express in base vectors) or context (resolve or differentiate).
2. Draw a clear diagram with axes and mark the directions.
3. Add or resolve components separately in $\mathbf i$ and $\mathbf j$.
4. Solve the scalar equations from each component.
5. Interpret the answer with units and direction; in pure questions state parallel, collinear or the shape.

## Key terms

| Term | Meaning |
| --- | --- |
| Resultant force | The single force equal to the vector sum of all forces on a particle |
| Equilibrium | The resultant force is zero, so the vector sum of the forces is $\mathbf 0$ |
| Collinear points | Points that lie on one straight line |
| Parallel vectors | One is a scalar multiple of the other |
| Midpoint theorem | The segment joining midpoints of two sides is half and parallel to the third side |
| Position vector | $\mathbf r(t)$: the position of a particle as a function of time |
| Velocity | $\mathbf v=\frac{d\mathbf r}{dt}$, a vector; its magnitude is the speed |
| Acceleration | $\mathbf a=\frac{d\mathbf v}{dt}$ |
| Speed | $\lvert\mathbf v\rvert$, a scalar |
| Component | The $\mathbf i$ or $\mathbf j$ part of a vector |
| Resolution | Splitting a vector into perpendicular components $F\cos\theta$, $F\sin\theta$ |
| Scalar multiple | $k\mathbf a$, length $\lvert k\rvert\lvert\mathbf a\rvert$, direction reversed if $k<0$ |
| Parallelogram | Quadrilateral with $\overrightarrow{AB}=\overrightarrow{DC}$ |

## Worked examples

### Example 1: a pure geometry proof (4 marks)

In triangle $OAB$, $\overrightarrow{OA}=\mathbf a$ and $\overrightarrow{OB}=\mathbf b$. $M$ is the midpoint of $AB$ and $N$ is the midpoint of $OB$. Prove that $NM$ is parallel to $OA$ and half its length.

Solution: $\overrightarrow{ON}=\frac12\mathbf b$ and $\overrightarrow{OM}=\frac12(\mathbf a+\mathbf b)$ (M1). Then $\overrightarrow{NM}=\overrightarrow{OM}-\overrightarrow{ON}=\frac12\mathbf a+\frac12\mathbf b-\frac12\mathbf b=\frac12\mathbf a$ (M1 A1). Since $\overrightarrow{NM}=\frac12\overrightarrow{OA}$, $NM$ is parallel to $OA$ and half its length (A1).

### Example 2: proving points are collinear (4 marks)

Relative to an origin $O$, points $P$, $Q$ and $R$ have position vectors $\mathbf p=3\mathbf i+\mathbf j$, $\mathbf q=6\mathbf i+4\mathbf j$ and $\mathbf r=9\mathbf i+7\mathbf j$. Show that $P$, $Q$ and $R$ are collinear.

Solution: $\overrightarrow{PQ}=\mathbf q-\mathbf p=3\mathbf i+3\mathbf j$ (M1). $\overrightarrow{QR}=\mathbf r-\mathbf q=3\mathbf i+3\mathbf j$ (A1). So $\overrightarrow{PQ}=\overrightarrow{QR}$: the two vectors are equal, $Q$ is common, and the points lie on the same straight line (M1 A1).

### Example 3: particle motion by differentiation (5 marks)

A particle moves so that its position vector at time $t$ seconds is $\mathbf r=(4t)\mathbf i+(3t-t^2)\mathbf j$ m. Find the velocity and acceleration at $t=2$, and the speed at $t=2$.

Solution: $\mathbf v=\frac{d\mathbf r}{dt}=4\mathbf i+(3-2t)\mathbf j$, so at $t=2$, $\mathbf v=4\mathbf i-\mathbf j$ m s$^{-1}$ (M1 A1). $\mathbf a=\frac{d\mathbf v}{dt}=-2\mathbf j$ m s$^{-2}$ (A1). Speed $=\sqrt{4^2+(-1)^2}=\sqrt{17}\approx4.12$ m s$^{-1}$ (M1 A1).

### Example 4: equilibrium under three forces (5 marks)

A particle is in equilibrium under three forces. Two are $\mathbf F_1=3\mathbf i+2\mathbf j$ N and $\mathbf F_2=2\mathbf i-5\mathbf j$ N. Find the third force $\mathbf F_3$ and the magnitude of the resultant of $\mathbf F_1$ and $\mathbf F_2$, to 3 significant figures.

Solution: for equilibrium $\mathbf F_1+\mathbf F_2+\mathbf F_3=\mathbf 0$ (M1). Sum of the two known forces $=(3+2)\mathbf i+(2-5)\mathbf j=5\mathbf i-3\mathbf j$ N (M1 A1). So $\mathbf F_3=-5\mathbf i+3\mathbf j$ N (A1). Its magnitude is $\sqrt{25+9}=\sqrt{34}\approx5.83$ N, the same as the resultant of the other two (M1).

## Exam technique and mark-scheme wording

- Start vector proofs by naming your base vectors: "Let $\mathbf a=\overrightarrow{OA}$ and $\mathbf b=\overrightarrow{OB}$." Marks depend on expressing other vectors correctly in terms of these.
- Use arrows for vectors between points and bold letters for position vectors: $\overrightarrow{MN}$, $\mathbf a$, $\mathbf b$.
- To show collinearity, write $\overrightarrow{AB}=k\overrightarrow{AC}$ with a scalar $k$, and say "they share the point $A$". Two parallel vectors alone do not prove the lines are the same line unless they share a point.
- In mechanics questions give units and say what the vector is: velocity, acceleration, force or position.
- "At rest" means the velocity vector is $\mathbf 0$, so both components are zero. Solve both equations.
- "Speed" is the magnitude of the velocity, so it is never negative; include the unit.
- A "show that" proof should end with a conclusion sentence that answers the exact words of the question.

## Common examiner mistakes

1. Using one example or a diagram that is not a proof. Correct: express all vectors in terms of general base vectors.
2. Concluding collinearity from parallel vectors without checking that the two lines share a point.
3. Forgetting the scalar $k$ in a parallel statement: writing $\overrightarrow{AB}=\overrightarrow{CD}$ shows equality, not just parallelism.
4. In context questions, forgetting that equilibrium needs both components zero, not just the magnitudes equal.
5. Forgetting units or giving a vector when the question asks for a magnitude (speed, distance, force size).
6. Differentiating only one component of $\mathbf r(t)$. Correct: differentiate the $\mathbf i$ and $\mathbf j$ components separately.
7. Taking the magnitude before adding forces: add components first, then find the magnitude of the resultant.
8. Thinking $-k\mathbf a$ has length $-k\lvert\mathbf a\rvert$: length is always non-negative, $\lvert k\rvert\lvert\mathbf a\rvert$.

## Self-check quiz

1. In triangle $OAB$, $\overrightarrow{OA}=\mathbf a$ and $\overrightarrow{OB}=\mathbf b$. $N$ is the midpoint of $OB$ and $M$ is the midpoint of $OA$. Write $\overrightarrow{NM}$ in terms of $\mathbf a$ and $\mathbf b$.
2. What does the result of question 1 tell you about the line $NM$ in triangle $OAB$?
3. $P$, $Q$ and $R$ have position vectors $3\mathbf i+\mathbf j$, $6\mathbf i+4\mathbf j$ and $9\mathbf i+7\mathbf j$. Show that $P$, $Q$ and $R$ are collinear.
4. A particle moves with position vector $\mathbf r=(4t)\mathbf i+(3t-t^2)\mathbf j$ m at time $t$ seconds. Find its velocity at $t=2$.
5. Find the speed of the particle in question 4 at $t=2$, to 3 significant figures.
6. Find the acceleration of the particle in question 4. Is it constant?
7. A particle is in equilibrium under three forces. Two are $3\mathbf i+2\mathbf j$ N and $2\mathbf i-5\mathbf j$ N. Find the third force.
8. Find the magnitude of the third force in question 7, to 3 significant figures.

```youtube
id: NVm3pn1PGgk
title: A-Level Maths: J5-01 [Vectors: Vectors Problem 1]
channel: TLMaths
```

```youtube
id: HUhAJoVlUus
title: A-Level Maths: J5-05 Vectors: Kinematics Problem
channel: TLMaths
```

## Self-check answers

1. $\overrightarrow{ON}=\frac12\mathbf b$ and $\overrightarrow{OM}=\frac12\mathbf a$, so $\overrightarrow{NM}=\overrightarrow{OM}-\overrightarrow{ON}=\frac12(\mathbf a-\mathbf b)$. (2 marks)
2. $\overrightarrow{NM}=\frac12(\mathbf a-\mathbf b)=-\frac12\overrightarrow{AB}$, so $NM$ is parallel to $AB$ and half its length. (1 mark)
3. $\overrightarrow{PQ}=3\mathbf i+3\mathbf j$ and $\overrightarrow{QR}=3\mathbf i+3\mathbf j$; the vectors are equal, they share $Q$, so the points are collinear. (2 marks)
4. $\mathbf v=4\mathbf i+(3-2t)\mathbf j$, so at $t=2$, $\mathbf v=4\mathbf i-\mathbf j$ m s$^{-1}$. (2 marks)
5. Speed $=\sqrt{16+1}=\sqrt{17}\approx4.12$ m s$^{-1}$. (1 mark)
6. $\mathbf a=-2\mathbf j$ m s$^{-2}$; it is constant (does not depend on $t$). (2 marks)
7. Sum of the two forces $=5\mathbf i-3\mathbf j$ N, so the third force is $-5\mathbf i+3\mathbf j$ N. (1 mark)
8. $\sqrt{25+9}=\sqrt{34}\approx5.83$ N. (1 mark)
