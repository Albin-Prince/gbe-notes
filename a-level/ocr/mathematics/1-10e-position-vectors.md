**Specification:** OCR A Level Mathematics A H240 — 1.10e Position vectors (Vectors).

## What you need to know

A **position vector** pins a vector down: it is the arrow from a fixed origin $O$ to a point. Once every point has a position vector, the vector between any two points is a simple subtraction, and many geometry proofs become short algebra.

**Analogy:** the origin $O$ is the "You are here" pin on a map. A position vector is the instruction from that pin to one place. To travel from place $A$ to place $B$ you do not need to go back to the pin: you subtract the instruction to $A$ from the instruction to $B$, and that difference is the direct route from $A$ to $B$.

### 1. Position vectors

- Fix an origin $O$. For a point $A$, the position vector is $\overrightarrow{OA}$, written $\mathbf{a}$.
- For a point with coordinates $(x,y)$, its position vector is $\mathbf{a}=x\mathbf{i}+y\mathbf{j}=\binom{x}{y}$. In 3-D, $(x,y,z)$ has position vector $x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$.
- The origin itself has position vector $\mathbf{0}$.
- A position vector always starts at $O$; a general vector does not need a start point.

### 2. The vector between two points

If $\mathbf{a}=\overrightarrow{OA}$ and $\mathbf{b}=\overrightarrow{OB}$, then

$$\overrightarrow{AB}=\overrightarrow{AO}+\overrightarrow{OB}=-\mathbf{a}+\mathbf{b}=\mathbf{b}-\mathbf{a}.$$

Numbered method:

1. Write down the position vectors $\mathbf{a}$ and $\mathbf{b}$ (or their coordinates).
2. Subtract: end minus start, $\mathbf{b}-\mathbf{a}$.
3. Simplify the components.
4. Check the direction with a sketch: $\overrightarrow{AB}$ points from $A$ to $B$; $\overrightarrow{BA}=\mathbf{a}-\mathbf{b}$ points the other way.

### 3. The midpoint

The midpoint $M$ of $AB$ has position vector

$$\mathbf{m}=\frac{\mathbf{a}+\mathbf{b}}{2}.$$

Reason: the midpoint is reached by starting at $A$ and adding half of $\overrightarrow{AB}$: $\mathbf{a}+\frac{1}{2}(\mathbf{b}-\mathbf{a})=\frac{1}{2}(\mathbf{a}+\mathbf{b})$.

### 4. Dividing a segment in a ratio

If point $P$ lies on $AB$ with $AP:PB=m:n$, then $P$ divides $AB$ in the ratio $m:n$, and its position vector is

$$\mathbf{p}=\frac{n\mathbf{a}+m\mathbf{b}}{m+n}.$$

Steps:

1. Note the order: if $AP:PB=m:n$, the part next to $A$ is $m$, so the weight of $B$ in $\mathbf{p}$ is $m$.
2. Compute $\mathbf{p}=\mathbf{a}+\dfrac{m}{m+n}(\mathbf{b}-\mathbf{a})$; this is the same as the formula.
3. Simplify to one vector.
4. Check special cases: $m=n$ gives the midpoint $\frac{\mathbf{a}+\mathbf{b}}{2}$; $m=0$ gives $\mathbf{p}=\mathbf{a}$; $n=0$ gives $\mathbf{p}=\mathbf{b}$.

### 5. Geometric facts proved with position vectors

- **Parallel:** two segments are parallel if their vectors are scalar multiples: $\overrightarrow{AB}=k\overrightarrow{CD}$.
- **Collinear:** $A$, $B$, $C$ are collinear if $\overrightarrow{AB}=k\overrightarrow{BC}$ (they share $B$) or if $\overrightarrow{AB}=k\overrightarrow{AC}$ (they share $A$).
- **Equal and parallel sides (parallelogram):** if $\overrightarrow{AB}=\overrightarrow{DC}$ then $ABCD$ is a parallelogram.
- **Midpoints of diagonals:** the diagonals of a parallelogram bisect each other; using position vectors with $\mathbf{a},\mathbf{b}$ and $\mathbf{a}+\mathbf{b}$, both midpoints come out as $\frac{1}{2}(\mathbf{a}+\mathbf{b})$.
- **Ratios on a line:** to find where a point divides a segment in a given ratio, write the position vector of the point by the ratio formula or by adding a fraction of the direction vector.

### 6. Position vectors in 3-D

The same rules hold in three dimensions with $\mathbf{a}=a_x\mathbf{i}+a_y\mathbf{j}+a_z\mathbf{k}$:

$$\overrightarrow{AB}=\mathbf{b}-\mathbf{a},\qquad \mathbf{m}=\frac{\mathbf{a}+\mathbf{b}}{2},\qquad \mathbf{p}=\frac{n\mathbf{a}+m\mathbf{b}}{m+n}.$$

Nothing changes except the number of components.

## Key terms

| Term | Meaning |
| --- | --- |
| Origin | The fixed point $O$ from which position vectors are measured |
| Position vector | The vector $\overrightarrow{OA}$ from the origin to the point $A$, written $\mathbf a$ |
| Displacement vector | The vector from one point to another, $\overrightarrow{AB}=\mathbf b-\mathbf a$ |
| Midpoint | The point half-way along a segment, with position vector $\frac{\mathbf a+\mathbf b}{2}$ |
| Ratio division | A formula for the position vector of a point dividing $AB$ in a given ratio |
| Collinear | Points lying on one straight line |
| Parallelogram | A quadrilateral with both pairs of opposite sides equal and parallel; opposite sides have the same vector |
| Position vector of a point | Another name for $\overrightarrow{OA}$; in 2-D, $\binom{x}{y}$ for the point $(x,y)$ |
| Diagonal | A line joining opposite corners of a quadrilateral |
| Vector proof | A geometric proof written using vector algebra and position vectors |

## Worked examples

### Example 1: the vector from A to B (2 marks)

$A$ and $B$ have position vectors $\mathbf{a}=\binom{1}{2}$ and $\mathbf{b}=\binom{5}{10}$. Find $\overrightarrow{AB}$.

1. $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}=\binom{5-1}{10-2}$ (M1).
2. $=\binom{4}{8}=4\mathbf{i}+8\mathbf{j}$ (A1).

### Example 2: midpoint (2 marks)

Points $A$ and $B$ have position vectors $\mathbf{a}=2\mathbf{i}-\mathbf{j}$ and $\mathbf{b}=6\mathbf{i}+5\mathbf{j}$. Find the midpoint $M$ of $AB$.

1. $\mathbf{m}=\frac{1}{2}\left[(2\mathbf{i}-\mathbf{j})+(6\mathbf{i}+5\mathbf{j})\right]$ (M1).
2. $=\frac{1}{2}(8\mathbf{i}+4\mathbf{j})=4\mathbf{i}+2\mathbf{j}$, so $M=(4,2)$ (A1).

### Example 3: dividing a segment in a ratio (3 marks)

$A$ and $B$ have position vectors $\mathbf{a}=\binom{0}{1}$ and $\mathbf{b}=\binom{6}{10}$. Point $P$ lies on $AB$ with $AP:PB=1:2$. Find the position vector of $P$.

1. $AP$ is $\frac{1}{3}$ of $AB$, so $\mathbf{p}=\mathbf{a}+\frac{1}{3}(\mathbf{b}-\mathbf{a})$ (M1).
2. $\mathbf{b}-\mathbf{a}=\binom{6}{9}$, so $\frac{1}{3}\binom{6}{9}=\binom{2}{3}$ (M1).
3. $\mathbf{p}=\binom{0}{1}+\binom{2}{3}=\binom{2}{4}$, so $P=(2,4)$ (A1).

### Example 4: a vector proof with midpoints (4 marks)

$O$ is the origin; $A$ has position vector $\mathbf{a}$ and $B$ has position vector $\mathbf{b}$. $M$ is the midpoint of $OA$ and $N$ is the midpoint of $AB$. Show that $\overrightarrow{MN}$ is parallel to $\mathbf{b}$.

1. $\mathbf{m}=\frac{1}{2}\mathbf{a}$ and $\mathbf{n}=\frac{1}{2}(\mathbf{a}+\mathbf{b})$ (B1, B1).
2. $\overrightarrow{MN}=\mathbf{n}-\mathbf{m}=\frac{1}{2}(\mathbf{a}+\mathbf{b})-\frac{1}{2}\mathbf{a}=\frac{1}{2}\mathbf{b}$ (M1).
3. $\overrightarrow{MN}$ is a scalar multiple of $\mathbf{b}$, so it is parallel to $\mathbf{b}$ (A1).

## Exam technique and mark-scheme wording

- Write $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}$, never $\mathbf{a}-\mathbf{b}$: end minus start. A sketch showing the arrows prevents the slip.
- "Write down the position vector of $P$" needs a vector $\overrightarrow{OP}$, not just a coordinate pair, unless coordinates are asked for.
- For "show that $M$ is the midpoint", show its position vector equals $\frac{\mathbf{a}+\mathbf{b}}{2}$, not merely that $M$ looks central on the diagram.
- In ratio questions, read the order of the ratio carefully: $AP:PB=m:n$ weights $B$ by $m$ and $A$ by $n$ in $\mathbf{p}=\frac{n\mathbf{a}+m\mathbf{b}}{m+n}$.
- For a "prove that … is a parallelogram", show one pair of opposite sides is equal as vectors (same magnitude and direction): $\overrightarrow{AB}=\overrightarrow{DC}$.
- Conclude vector proofs with words: "since $\overrightarrow{MN}=\frac{1}{2}\mathbf{b}=k\mathbf{b}$, the lines are parallel". The final statement earns a mark and shows the reasoning is complete.
- Keep unknowns such as $\mathbf{a}$, $\mathbf{b}$, $\lambda$, $\mu$ as vectors when asked to prove a general result; never substitute invented numbers.

## Common examiner mistakes

1. Writing $\overrightarrow{AB}=\mathbf{a}-\mathbf{b}$. Correct: $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}$ (end minus start).
2. Treating a position vector as if it were a direction: saying "the vector from $A$ to $B$ is $\mathbf{a}$". Correct: $\mathbf{a}$ goes from $O$ to $A$; $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}$.
3. Using the ratio the wrong way round: for $AP:PB=1:2$, taking $\frac{2}{3}\mathbf{b}+\frac{1}{3}\mathbf{a}$. Correct: $P$ is one third of the way from $A$ to $B$, so $\mathbf{p}=\frac{2}{3}\mathbf{a}+\frac{1}{3}\mathbf{b}$.
4. Forgetting to halve for a midpoint: writing the midpoint as $\mathbf{a}+\mathbf{b}$. Correct: $\frac{\mathbf{a}+\mathbf{b}}{2}$.
5. In 3-D, losing a component or writing it as a 2-D column. Correct: keep all three components $x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$.
6. Saying two lines are parallel when their vectors have only the same length. Correct: parallel needs one vector to be a scalar multiple of the other.
7. In a proof, using a specific point instead of the general position vectors: proving one example cannot prove a general statement. Correct: keep $\mathbf{a}$ and $\mathbf{b}$ general.
8. Not stating the conclusion at the end of a proof. Correct: finish with a sentence linking the algebra to the geometric property.

## Self-check quiz

1. $A$ has position vector $\binom{3}{-1}$ and $B$ has position vector $\binom{-2}{5}$. Find $\overrightarrow{AB}$.
2. $P$ and $Q$ have position vectors $4\mathbf{i}+2\mathbf{j}$ and $10\mathbf{i}-6\mathbf{j}$. Find the midpoint of $PQ$.
3. $\mathbf{a}=\binom{2}{3}$, $\mathbf{b}=\binom{8}{7}$. $C$ lies on $AB$ with $AC:CB=1:3$. Find the position vector of $C$.
4. $O$, $A(\mathbf{a})$, $B(\mathbf{b})$: $D$ is the midpoint of $OB$. Write $\overrightarrow{AD}$ in terms of $\mathbf{a}$ and $\mathbf{b}$.
5. Show that $\overrightarrow{AB}=\overrightarrow{DC}$ makes $ABCD$ a parallelogram.
6. Position vectors $\mathbf{a}=3\mathbf{i}+\mathbf{j}$ and $\mathbf{b}=\mathbf{i}-5\mathbf{j}$: find $|\overrightarrow{AB}|$.
7. $A$, $B$ and $C$ have position vectors $\mathbf{a}$, $\mathbf{b}$ and $\mathbf{c}$. The point $M$ is the midpoint of $AB$. Write $\overrightarrow{MC}$ in terms of $\mathbf{a}$, $\mathbf{b}$ and $\mathbf{c}$.
8. Explain why $\overrightarrow{AB}$ and $\overrightarrow{BA}$ are position vectors only if $O$ is at $A$ or $B$.

```youtube
id: mJ9FKBbAeto
title: Vectors : Position Vectors : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\binom{-2-3}{5-(-1)}=\binom{-5}{6}$ (M1, A1).
2. Midpoint $=\frac{1}{2}\left[(4+10)\mathbf{i}+(2-6)\mathbf{j}\right]=7\mathbf{i}-2\mathbf{j}$, so $(7,-2)$ (M1, A1).
3. $\mathbf{c}=\mathbf{a}+\frac{1}{4}(\mathbf{b}-\mathbf{a})=\binom{2}{3}+\frac{1}{4}\binom{6}{4}=\binom{2}{3}+\binom{1.5}{1}=\binom{3.5}{4}$ (M1, M1, A1).
4. $\mathbf{d}=\frac{1}{2}\mathbf{b}$, so $\overrightarrow{AD}=\mathbf{d}-\mathbf{a}=\frac{1}{2}\mathbf{b}-\mathbf{a}$ (M1, A1).
5. $\overrightarrow{AB}=\overrightarrow{DC}$ means side $AB$ has the same length and direction as side $DC$, so $AB$ and $DC$ are equal and parallel; hence $ABCD$ is a parallelogram (2 marks).
6. $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}=-2\mathbf{i}-6\mathbf{j}$; $|\overrightarrow{AB}|=\sqrt{4+36}=\sqrt{40}=2\sqrt{10}$ (M1, A1).
7. $\mathbf{m}=\frac{1}{2}(\mathbf{a}+\mathbf{b})$, so $\overrightarrow{MC}=\mathbf{c}-\mathbf{m}=\mathbf{c}-\frac{1}{2}(\mathbf{a}+\mathbf{b})$ (M1, A1).
8. A position vector by definition starts at $O$. $\overrightarrow{AB}$ starts at $A$ and $\overrightarrow{BA}$ starts at $B$, so they are position vectors only when that start point is the origin $O$; otherwise they are displacement vectors between two points (2 marks).
