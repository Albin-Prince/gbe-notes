**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, J3.

## What you need to know

**Analogy:** a vector is a set of instructions for a walk: go 3 metres east and 2 metres north. Adding two vectors means doing one walk and then the other; multiplying by a scalar means doing the same walk more times, or walking the same route backwards.

### 1. Vectors and scalars

A **scalar** is a quantity with size only: mass, time, speed, temperature. A **vector** is a quantity with size and direction: displacement, velocity, force. A **vector** has both magnitude and direction; a **scalar** has magnitude only.

In two dimensions a vector is written as a column vector or in component form:
$$\mathbf a=\overrightarrow{AB}=\begin{pmatrix}x\\y\end{pmatrix}=x\mathbf i+y\mathbf j,$$
where $\mathbf i$ is one unit in the positive $x$-direction and $\mathbf j$ is one unit in the positive $y$-direction. In three dimensions we add $\mathbf k$: $\mathbf a=x\mathbf i+y\mathbf j+z\mathbf k$.

The **magnitude** (length) of $\mathbf a=x\mathbf i+y\mathbf j$ is $\lvert\mathbf a\rvert=\sqrt{x^2+y^2}$. In three dimensions $\lvert\mathbf a\rvert=\sqrt{x^2+y^2+z^2}$.

### 2. Adding and subtracting vectors

Addition is **component-wise**: add the $\mathbf i$ parts and add the $\mathbf j$ parts separately.
$$\mathbf a+\mathbf b=(x_1+x_2)\mathbf i+(y_1+y_2)\mathbf j.$$
Geometry: place the vectors **tip to tail**. The vector from the start of the first to the end of the second is the sum (the triangle law). If both start at the same point, their sum is the diagonal of the parallelogram they form.

Subtraction adds the negative: $\mathbf a-\mathbf b=\mathbf a+(-\mathbf b)$, where $-\mathbf b$ has the same length as $\mathbf b$ with the opposite direction. Always subtract the component of the vector you are leaving from the component you are going to.

### 3. Scalar multiples

Multiplying a vector by a scalar $k$ multiplies each component:
$$k\mathbf a=(kx_1)\mathbf i+(ky_1)\mathbf j.$$
- The length becomes $\lvert k\rvert\lvert\mathbf a\rvert$.
- If $k>0$ the direction is unchanged; if $k<0$ the direction is reversed.
- Two vectors are **parallel** when one is a scalar multiple of the other: $\mathbf b=k\mathbf a$ for some scalar $k$. Equal vectors have the same magnitude and direction, which in component form means equal components.

### 4. Unit vectors

A **unit vector** has magnitude $1$. The unit vector in the direction of $\mathbf a$ is
$$\hat{\mathbf a}=\frac{\mathbf a}{\lvert\mathbf a\rvert}.$$
Multiplying a unit vector by a length $r$ gives a vector of length $r$ in that direction.

### 5. Geometry: points, midpoints and ratios

Give each point its **position vector** from the origin $O$: $\overrightarrow{OA}=\mathbf a$, $\overrightarrow{OB}=\mathbf b$. Then:
- $\overrightarrow{AB}=\mathbf b-\mathbf a$ (to go from $A$ to $B$, do $\overrightarrow{OB}-\overrightarrow{OA}$).
- The midpoint $M$ of $AB$ has position vector $\frac12(\mathbf a+\mathbf b)$.
- A point $P$ dividing $AB$ in the ratio $m:n$ (so $AP:PB=m:n$) has position vector $\mathbf p=\mathbf a+\frac{m}{m+n}(\mathbf b-\mathbf a)$.

To prove two lines are parallel, show their direction vectors are scalar multiples. To prove three points are collinear, show $\overrightarrow{AB}$ is a scalar multiple of $\overrightarrow{AC}$ and that they share a point.

### 6. Vectors in context (Method)

For forces and velocities in 2D, follow these steps:

1. Choose axes ($x$ horizontal right, $y$ vertical up) and draw a diagram.
2. Split each vector at an angle $\theta$ to the positive $x$-axis into components: $x=r\cos\theta$, $y=r\sin\theta$, where $r$ is its magnitude.
3. Add the $x$ components and the $y$ components separately to get the **resultant**.
4. Find the magnitude $R=\sqrt{X^2+Y^2}$ and the direction $\tan\theta=\frac{Y}{X}$, choosing the quadrant from the signs of $X$ and $Y$.
5. For equilibrium, the resultant is zero: the vector sum of all forces is $\mathbf 0$, so the sum of $x$ components is $0$ and the sum of $y$ components is $0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Vector | A quantity with magnitude and direction |
| Scalar | A quantity with magnitude only |
| Column vector | A vector written as $\begin{pmatrix}x\\y\end{pmatrix}$ |
| Component | The $\mathbf i$, $\mathbf j$ (and $\mathbf k$) parts of a vector |
| Magnitude | The length of a vector, $\sqrt{x^2+y^2}$ in 2D |
| Resultant | The single vector equal to the sum of two or more vectors |
| Parallel vectors | Vectors where one is a scalar multiple of the other |
| Equal vectors | Vectors with identical magnitude and direction |
| Unit vector | A vector of length $1$, $\hat{\mathbf a}=\mathbf a/\lvert\mathbf a\rvert$ |
| Position vector | The vector $\overrightarrow{OA}$ from the origin to point $A$ |
| Triangle law | Adding vectors tip to tail to find the sum |
| Collinear | Points that lie on one straight line |
| Equilibrium | A state where the resultant force is zero |
| Direction (angle) | The angle $\theta$ with $\tan\theta=Y/X$ for a resultant |

## Worked examples

### Example 1: scalar multiples and magnitude (4 marks)

Given $\mathbf a=2\mathbf i+3\mathbf j$ and $\mathbf b=4\mathbf i-\mathbf j$, find $3\mathbf a-2\mathbf b$ and its magnitude.

Solution: $3\mathbf a=6\mathbf i+9\mathbf j$ and $2\mathbf b=8\mathbf i-2\mathbf j$ (M1). Subtract: $3\mathbf a-2\mathbf b=(6-8)\mathbf i+(9-(-2))\mathbf j=-2\mathbf i+11\mathbf j$ (A1). Magnitude: $\sqrt{(-2)^2+11^2}=\sqrt{4+121}=\sqrt{125}=5\sqrt5\approx11.2$ (M1 A1).

### Example 2: dividing a line in a ratio (4 marks)

$P$ has position vector $2\mathbf i-\mathbf j$ and $Q$ has position vector $5\mathbf i+3\mathbf j$. The point $R$ lies on $PQ$ with $PR:RQ=2:1$. Find the position vector of $R$.

Solution: $\overrightarrow{PQ}=\mathbf q-\mathbf p=(5-2)\mathbf i+(3-(-1))\mathbf j=3\mathbf i+4\mathbf j$ (M1 A1). The ratio $2:1$ has $2+1=3$ parts, so $\overrightarrow{PR}=\frac{2}{3}\overrightarrow{PQ}=2\mathbf i+\frac{8}{3}\mathbf j$ (M1). Then $\overrightarrow{OR}=\mathbf p+\overrightarrow{PR}=(2+2)\mathbf i+\left(-1+\frac{8}{3}\right)\mathbf j=4\mathbf i+\frac{5}{3}\mathbf j$ (A1).

### Example 3: a geometry proof with vectors (4 marks)

In triangle $OAB$, $\overrightarrow{OA}=\mathbf a$ and $\overrightarrow{OB}=\mathbf b$. $M$ is the midpoint of $OA$ and $N$ is the midpoint of $OB$. Prove that $MN$ is parallel to $AB$ and half its length.

Solution: $\overrightarrow{OM}=\frac12\mathbf a$ and $\overrightarrow{ON}=\frac12\mathbf b$ (M1). Then $\overrightarrow{MN}=\overrightarrow{ON}-\overrightarrow{OM}=\frac12\mathbf b-\frac12\mathbf a=\frac12(\mathbf b-\mathbf a)$ (M1 A1). But $\overrightarrow{AB}=\mathbf b-\mathbf a$, so $\overrightarrow{MN}=\frac12\overrightarrow{AB}$: the vectors are scalar multiples, so $MN$ is parallel to $AB$ and its length is half of $AB$ (A1).

### Example 4: resultant of two forces (4 marks)

Two forces act on a particle: $\mathbf F_1=3\mathbf i+4\mathbf j$ N and $\mathbf F_2=-\mathbf i+7\mathbf j$ N. Find the magnitude and direction of the resultant.

Solution: $\mathbf R=\mathbf F_1+\mathbf F_2=(3-1)\mathbf i+(4+7)\mathbf j=2\mathbf i+11\mathbf j$ (M1 A1). Magnitude $\lvert\mathbf R\rvert=\sqrt{2^2+11^2}=\sqrt{125}=5\sqrt5\approx11.18$ N (M1). Direction: $\tan\theta=\frac{11}{2}$, so $\theta\approx79.7^\circ$ above the positive $x$-axis (A1).

## Exam technique and mark-scheme wording

- Write vectors in one form throughout. Column vectors and $\mathbf i,\mathbf j$ notation are both accepted; do not mix them in one line.
- The method mark for a magnitude is usually for squaring and adding the components; the accuracy mark is for the value, in exact surd form unless a decimal is requested.
- For "show that" vector proofs, write each step as a vector equation with arrows or bold letters: $\overrightarrow{MN}=\overrightarrow{ON}-\overrightarrow{OM}$. Marks are for the correct vector relation, then for reaching a multiple of the target vector.
- To show two vectors are parallel, end with the sentence "$\overrightarrow{AB}=k\overrightarrow{CD}$, so $AB$ is parallel to $CD$". Just quoting components is not enough.
- In mechanics questions give units (N, m s$^{-1}$) and state the direction as an angle from a named axis, for example "$79.7^\circ$ above the positive $x$-axis" or "on a bearing of $055^\circ$".
- If the question says "exact", keep surds such as $5\sqrt5$; do not round early.

## Common examiner mistakes

1. Adding an $\mathbf i$ component to a $\mathbf j$ component. Correct: add $\mathbf i$ to $\mathbf i$ and $\mathbf j$ to $\mathbf j$ separately.
2. Finding $\overrightarrow{AB}$ as $\mathbf a+\mathbf b$ or $\mathbf a-\mathbf b$ in the wrong order. Correct: $\overrightarrow{AB}=\mathbf b-\mathbf a$.
3. Forgetting that a negative scalar reverses direction: $k\mathbf a$ points the opposite way when $k<0$.
4. Treating a scalar multiple as changing the length without changing direction, or the reverse. Correct: $\lvert k\mathbf a\rvert=\lvert k\rvert\lvert\mathbf a\rvert$, and negative $k$ reverses direction.
5. Mixing up parallel and equal: parallel vectors can have different lengths ($\mathbf b=k\mathbf a$); equal vectors must have the same length and direction.
6. Giving only the magnitude of a resultant when the question asks for the vector or the direction too.
7. Choosing the wrong quadrant for $\theta$: use the signs of the components. For a resultant in the second quadrant, $\tan^{-1}$ of a negative ratio gives a negative angle; add $180^\circ$.
8. Adding magnitudes of two forces instead of adding them as vectors. Correct: resolve into components first, then add components.

## Self-check quiz

1. $\mathbf a=3\mathbf i-2\mathbf j$ and $\mathbf b=\mathbf i+5\mathbf j$. Find $2\mathbf a-\mathbf b$.
2. For the vectors in question 1, find $\lvert 2\mathbf a-\mathbf b\rvert$ to 3 significant figures.
3. $\mathbf c=4\mathbf i+6\mathbf j$. Write a vector of length $1$ in the direction of $\mathbf c$.
4. $\mathbf p=2\mathbf i+\mathbf j$ and $\mathbf q=-6\mathbf i-3\mathbf j$. Show that $\mathbf p$ and $\mathbf q$ are parallel.
5. $A$ has position vector $\mathbf i+2\mathbf j$ and $B$ has position vector $7\mathbf i+8\mathbf j$. Find the midpoint of $AB$.
6. $P$ has position vector $2\mathbf i-\mathbf j$ and $Q$ has $5\mathbf i+3\mathbf j$. Find the position vector of the point $R$ with $PR:RQ=1:2$.
7. Two forces act on a particle: $4\mathbf i+3\mathbf j$ N and $2\mathbf i-6\mathbf j$ N. Find the magnitude of the resultant to 3 significant figures.
8. A particle is in equilibrium under three forces. Two are $3\mathbf i+2\mathbf j$ N and $2\mathbf i-5\mathbf j$ N. Find the third force and its magnitude to 3 significant figures.

```youtube
id: m2C8x2WhI70
title: A-Level Maths: J3-01 [Vectors: Introducing Resultant Vectors]
channel: TLMaths
```

```youtube
id: f1_n3OgED38
title: A-Level Maths: J3-03 [Vectors: Parallel Vectors]
channel: TLMaths
```

## Self-check answers

1. $2\mathbf a=6\mathbf i-4\mathbf j$, so $2\mathbf a-\mathbf b=5\mathbf i-9\mathbf j$. (1 mark)
2. $\sqrt{5^2+(-9)^2}=\sqrt{106}\approx10.30\approx10.3$. (1 mark)
3. $\lvert\mathbf c\rvert=\sqrt{16+36}=\sqrt{52}=2\sqrt{13}$, so the unit vector is $\frac{1}{2\sqrt{13}}(4\mathbf i+6\mathbf j)=\frac{2}{\sqrt{13}}\mathbf i+\frac{3}{\sqrt{13}}\mathbf j$. (2 marks)
4. $\mathbf q=-3\mathbf p$, so $\mathbf q$ is a scalar multiple of $\mathbf p$ and the vectors are parallel. (1 mark)
5. Midpoint $=\frac12\bigl((1+7)\mathbf i+(2+8)\mathbf j\bigr)=4\mathbf i+5\mathbf j$. (1 mark)
6. $\overrightarrow{PQ}=3\mathbf i+4\mathbf j$; $\overrightarrow{PR}=\frac13\overrightarrow{PQ}=\mathbf i+\frac43\mathbf j$; so $\overrightarrow{OR}=3\mathbf i+\frac13\mathbf j$. (2 marks)
7. Resultant $=6\mathbf i-3\mathbf j$, magnitude $\sqrt{36+9}=\sqrt{45}=3\sqrt5\approx6.71$ N. (2 marks)
8. Sum of the two known forces $=5\mathbf i-3\mathbf j$; for equilibrium the third is $-5\mathbf i+3\mathbf j$ N (1 mark). Magnitude $\sqrt{25+9}=\sqrt{34}\approx5.83$ N (1 mark).
