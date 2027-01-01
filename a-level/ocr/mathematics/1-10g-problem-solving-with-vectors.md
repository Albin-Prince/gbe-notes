**Specification:** OCR A Level Mathematics A H240 — 1.10g Problem solving with vectors (Vectors).

## What you need to know

Vector problem solving means using vector algebra to model real situations (displacement, velocity, force, relative position) and to prove geometric facts. The method is always the same: choose a starting point, write each quantity as a vector, use addition/subtraction and scalar multiples, then translate the answer back into the context.

**Analogy:** solving a vector problem is like giving directions to a friend. You break the journey into legs ("3 km east, then 4 km north"), add the legs to get the net displacement, and only at the end work out the total distance and the overall compass direction.

### 1. Translating a situation into vectors

1. Choose an origin and a positive direction for each axis, and state it (for example $\mathbf{i}$ east, $\mathbf{j}$ north).
2. Write each displacement, velocity or force as a vector in component form.
3. Use the diagram to decide which arrows add and which subtract: going along arrows adds them; going against an arrow subtracts it.
4. Calculate the resultant vector.
5. Answer in context: give magnitude with units, and direction in words, as an angle or as a bearing.

### 2. Resultants in context

- Two forces $\mathbf{F}_1$ and $\mathbf{F}_2$ have resultant $\mathbf{R}=\mathbf{F}_1+\mathbf{F}_2$.
- A boat's **ground velocity** is the sum of its velocity in still water and the water's velocity: $\mathbf{v}_{\text{ground}}=\mathbf{v}_{\text{boat}}+\mathbf{v}_{\text{water}}$.
- A wind's **velocity relative to the ground** adds to the aircraft's air velocity in the same way.
- If a particle has velocity $\mathbf{u}$ and changes to $\mathbf{v}$ over time $t$, its acceleration is $\mathbf{a}=(\mathbf{v}-\mathbf{u})/t$ (vectors in component form).

### 3. Relative position

If particle $P$ has position vector $\mathbf{p}$ and particle $Q$ has position vector $\mathbf{q}$ (measured from the same origin), then

$$\overrightarrow{PQ}=\mathbf{q}-\mathbf{p}.$$

This is the **displacement of $Q$ from $P$**. Its magnitude is their distance apart, and its direction is the bearing/direction of $Q$ from $P$.

Two objects **collide** if their position vectors become equal at the same time: set $\mathbf{p}(t)=\mathbf{q}(t)$ and solve component by component.

### 4. Geometric proofs with vectors

For a general proof, let position vectors $\mathbf{a}$ and $\mathbf{b}$ stand for the points; do not substitute numbers.

1. Write the vectors along the relevant sides using end minus start.
2. Express the target segment as a fraction and/or scalar multiple of a known vector.
3. Conclude in words: parallel if one vector is a scalar multiple of the other; equal lengths if the magnitudes are equal; collinear if two vectors from a common point are scalar multiples.

Useful standard results proved this way:

- The segment joining the midpoints of two sides of a triangle is parallel to the third side and half its length.
- The diagonals of a parallelogram bisect each other.
- In a parallelogram with position vectors $\mathbf{a}$ and $\mathbf{b}$ and third vertex $\mathbf{a}+\mathbf{b}$, the midpoint of each diagonal has position vector $\frac{1}{2}(\mathbf{a}+\mathbf{b})$.

### 5. Finding unknown scalars

If a point is given by a parametric-looking position vector such as $\mathbf{r}=\mathbf{a}+t\mathbf{b}$, then:

1. Substitute the expression into the condition (for example "lies on the line $OC$", or "the vector is parallel to $\mathbf{c}$").
2. Compare components to form equations.
3. Solve for the unknown scalar(s).
4. Check the solution satisfies all components.

### 6. Interpreting the answer

- Give magnitudes with units (m, m/s, N, km) and round only at the end.
- State direction clearly: an angle from a stated axis, or a bearing with three digits.
- If the model is a simplification (still water, uniform wind, no current change), say what was assumed; a context question asking to "comment on the model" wants a limit such as constant current or ignoring air resistance.

## Key terms

| Term | Meaning |
| --- | --- |
| Resultant | The single vector equal to the vector sum, often of forces or velocities |
| Relative position | The displacement of one point from another, $\overrightarrow{PQ}=\mathbf q-\mathbf p$ |
| Relative velocity | The velocity of one object as seen from another; subtract the observer's velocity |
| Ground velocity | The velocity of an object relative to the ground, found by adding the medium's velocity |
| Collision | Two particles occupy the same position at the same time |
| Scalar multiple | $k\mathbf a$, used to prove vectors are parallel |
| General proof | A proof using letters (position vectors) rather than particular numbers |
| Midpoint theorem | The segment joining midpoints of two sides of a triangle is parallel to the third side and half its length |
| Model assumption | A simplification taken for granted in a context question, such as a constant current |
| Bearing | Direction measured clockwise from north, written to three digits |

## Worked examples

### Example 1: resultant of two velocities (4 marks)

A boat heads due east at 6 m/s in still water. The current flows due north at 8 m/s. Find the boat's ground velocity and the bearing of its path, to the nearest degree.

1. In components with $\mathbf{i}$ east, $\mathbf{j}$ north: $\mathbf{v}_{\text{ground}}=6\mathbf{i}+8\mathbf{j}$ m/s (M1, A1).
2. Speed $=\sqrt{6^2+8^2}=10$ m/s (M1).
3. $\tan\beta=6/8$, so $\beta=36.87^\circ$ clockwise from north: bearing $037^\circ$ (A1).

### Example 2: distance between two moving particles (4 marks)

At time $t$ seconds, particles $P$ and $Q$ have position vectors $\mathbf{p}=2t\mathbf{i}+3\mathbf{j}$ and $\mathbf{q}=10\mathbf{i}+(8-t)\mathbf{j}$ metres. Find the distance $PQ$ when $t=2$.

1. At $t=2$: $\mathbf{p}=4\mathbf{i}+3\mathbf{j}$ and $\mathbf{q}=10\mathbf{i}+6\mathbf{j}$ (B1, B1).
2. $\overrightarrow{PQ}=\mathbf{q}-\mathbf{p}=6\mathbf{i}+3\mathbf{j}$ (M1).
3. $PQ=\sqrt{36+9}=\sqrt{45}=3\sqrt{5}$ m (A1).

### Example 3: geometric proof with midpoints (4 marks)

In triangle $OPQ$, $M$ is the midpoint of $OP$ and $N$ is the midpoint of $OQ$. Show that $MN$ is parallel to $PQ$ and half its length.

1. Let $\overrightarrow{OP}=\mathbf{p}$ and $\overrightarrow{OQ}=\mathbf{q}$. Then $\mathbf{m}=\frac{1}{2}\mathbf{p}$ and $\mathbf{n}=\frac{1}{2}\mathbf{q}$ (B1).
2. $\overrightarrow{MN}=\mathbf{n}-\mathbf{m}=\frac{1}{2}(\mathbf{q}-\mathbf{p})$ (M1).
3. $\overrightarrow{PQ}=\mathbf{q}-\mathbf{p}$ (M1).
4. So $\overrightarrow{MN}=\frac{1}{2}\overrightarrow{PQ}$: $MN$ is parallel to $PQ$ and half its length (A1).

### Example 4: finding when a particle is due east (3 marks)

A particle has position vector $\mathbf{r}=(t-3)\mathbf{i}+(t^2-4)\mathbf{j}$ metres at time $t$ seconds. Find the times when the particle is on the $x$-axis.

1. On the $x$-axis the $\mathbf{j}$-component is zero: $t^2-4=0$ (M1).
2. $t^2=4$, so $t=2$ or $t=-2$ (M1).
3. Time must be $t\ge0$, so $t=2$ s only (A1).

## Exam technique and mark-scheme wording

- Start every context answer by defining your axes and unit vectors in words ("take $\mathbf{i}$ east and $\mathbf{j}$ north"); this earns a mark and fixes signs.
- Give magnitude with units and direction in words or as a bearing. A vector answer with no direction is incomplete for "describe the motion".
- Relative displacement is $\mathbf{q}-\mathbf{p}$ (from $P$ to $Q$), not $\mathbf{p}-\mathbf{q}$.
- For a general proof, keep symbols such as $\mathbf{a}$, $\mathbf{b}$, $\lambda$, $\mu$; do not put in numbers, and finish with the conclusion in words.
- If a question says "comment on the model" or "give a limitation", state an assumption that could fail: for example the current speed is taken as constant, the air is still, or there is no friction.
- When you square to find a magnitude, check for extraneous solutions; a negative time is usually rejected.
- Round only at the final answer; keep exact values (or at least 4 significant figures) during the working.

## Common examiner mistakes

1. Subtracting the relative position the wrong way: writing $\overrightarrow{PQ}=\mathbf{p}-\mathbf{q}$. Correct: $\overrightarrow{PQ}=\mathbf{q}-\mathbf{p}$.
2. Answering a "resultant velocity" question with only the speed. Correct: give the speed *and* the direction (or the full vector).
3. Giving a bearing with two digits or measured from the wrong direction. Correct: bearings are clockwise from north and written with three digits, for example $037^\circ$.
4. Adding magnitudes when combining perpendicular velocities or forces. Correct: add components, then find the magnitude of the resultant.
5. In a general proof, substituting numbers or taking a special triangle. Correct: use the general position vectors throughout.
6. Forgetting to state the conclusion in a proof: stopping at $\overrightarrow{MN}=\frac{1}{2}\overrightarrow{PQ}$ without saying "parallel and half the length". Correct: always finish with the geometric statement.
7. Leaving negative or non-physical values of time in the answer. Correct: reject $t<0$ (and check units of $t$).
8. Dropping units or mixing units (m and km) in a context answer. Correct: convert to one unit before calculating and give units on the final answer.

## Self-check quiz

1. A swimmer swims due north at 3 m/s across a river flowing east at 4 m/s. Find the swimmer's speed over the ground.
2. Forces $\mathbf{F}_1=6\mathbf{i}+2\mathbf{j}$ N and $\mathbf{F}_2=-2\mathbf{i}+5\mathbf{j}$ N act on a point. Find the magnitude and direction of the resultant ($\mathbf{i}$ east, $\mathbf{j}$ north) as an angle from the positive $x$-axis.
3. Particles $P$ and $Q$ have position vectors $\mathbf{p}=\binom{t}{3}$ and $\mathbf{q}=\binom{5}{t+1}$ at time $t$. Find $PQ$ when $t=1$.
4. $A$, $B$, $C$ have position vectors $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$. $M$ is the midpoint of $AB$. Find $\overrightarrow{CM}$ in terms of $\mathbf{a}$, $\mathbf{b}$ and $\mathbf{c}$.
5. A particle has velocity $\mathbf{v}=(t-2)\mathbf{i}+3\mathbf{j}$ m/s. Find the times when it moves due north.
6. Show with vectors that the diagonals of a parallelogram bisect each other.
7. On a model of a river the current is taken as constant. State one limitation of this model.
8. Points $A$, $B$, $C$ have position vectors $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$ with $\mathbf{c}=2\mathbf{b}-\mathbf{a}$. Show that $A$, $B$ and $C$ are collinear.

```youtube
id: TvK4DtOKTiQ
title: Simple Hack to solving the HARD vector geometry problems | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\sqrt{3^2+4^2}=5$ m/s (M1, A1).
2. Resultant $=\binom{4}{7}$ N (M1, A1); magnitude $\sqrt{16+49}=\sqrt{65}$ N (A1); direction $\tan^{-1}(7/4)=60.3^\circ$ above the positive $x$-axis (A1).
3. At $t=1$: $\mathbf p=\binom{1}{3}$, $\mathbf q=\binom{5}{2}$, $\overrightarrow{PQ}=\binom{4}{-1}$ (M1); $PQ=\sqrt{16+1}=\sqrt{17}$ m (A1).
4. $\mathbf m=\frac{1}{2}(\mathbf a+\mathbf b)$, so $\overrightarrow{CM}=\mathbf m-\mathbf c=\frac{1}{2}(\mathbf a+\mathbf b)-\mathbf c$ (M1, A1).
5. The $\mathbf{i}$-component is zero when $t-2=0$, so $t=2$ s (M1, A1).
6. Let $O$ be one vertex with $\overrightarrow{OA}=\mathbf a$, $\overrightarrow{OB}=\mathbf b$, and the opposite vertex $\overrightarrow{OC}=\mathbf a+\mathbf b$. Midpoint of $OC$ is $\frac{1}{2}(\mathbf a+\mathbf b)$; midpoint of $AB$ is $\frac{1}{2}(\mathbf a+\mathbf b)$. They are the same point, so the diagonals bisect each other (M1, M1, A1).
7. The river's current speed or direction may vary across the width or with time (for example with rainfall or tides), so a constant current is a simplification (1 mark).
8. $\overrightarrow{AB}=\mathbf b-\mathbf a$ (M1). $\overrightarrow{BC}=\mathbf c-\mathbf b=(2\mathbf b-\mathbf a)-\mathbf b=\mathbf b-\mathbf a=\overrightarrow{AB}$ (M1). So $\overrightarrow{AB}=\overrightarrow{BC}$: the vectors are parallel and share $B$, hence $A$, $B$, $C$ are collinear (A1).
