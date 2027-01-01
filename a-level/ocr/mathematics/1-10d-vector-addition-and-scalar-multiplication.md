**Specification:** OCR A Level Mathematics A H240 — 1.10d Vector addition and scalar multiplication (Vectors).

## What you need to know

Adding vectors means placing them end to end: the total displacement is the arrow from the start of the first vector to the end of the last. Multiplying a vector by a number (**scalar multiplication**) stretches, shrinks or reverses the arrow without changing its line. Both operations work component by component, which is what makes vector algebra so mechanical.

**Analogy:** adding vectors is like two legs of a walk: walk along the first arrow, then from where you stopped walk along the second. The single arrow from your start to your finish is the sum. Multiplying by 2 means doing the walk twice in the same direction; multiplying by $-1$ means walking the same route backwards.

### 1. Adding two vectors

If $\mathbf{a}=\binom{x_1}{y_1}$ and $\mathbf{b}=\binom{x_2}{y_2}$ then

$$\mathbf{a}+\mathbf{b}=\binom{x_1+x_2}{y_1+y_2}= (x_1+x_2)\mathbf{i}+(y_1+y_2)\mathbf{j}.$$

Steps:

1. Add the two $x$-components (the $\mathbf{i}$-components).
2. Add the two $y$-components (the $\mathbf{j}$-components).
3. In 3-D, also add the $z$-components (the $\mathbf{k}$-components).
4. Write the result as one vector.

Geometrically this is the **triangle law**: draw $\mathbf{a}$, then draw $\mathbf{b}$ from the tip of $\mathbf{a}$; the sum $\mathbf{a}+\mathbf{b}$ is the arrow from the start of $\mathbf{a}$ to the tip of $\mathbf{b}$. If both vectors start at the same point, the sum is the diagonal of the **parallelogram**.

### 2. Subtracting vectors

$$\mathbf{a}-\mathbf{b}=\binom{x_1-x_2}{y_1-y_2}.$$

Steps:

1. Subtract the components of $\mathbf{b}$ from the components of $\mathbf{a}$.
2. Equivalently, add $-\mathbf{b}$, where $-\mathbf{b}$ is $\mathbf{b}$ reversed.

So $\mathbf{a}-\mathbf{b}$ is the vector from the tip of $\mathbf{b}$ to the tip of $\mathbf{a}$ when both start at the origin. In geometric terms, $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}$.

### 3. Scalar multiplication

For a real number $k$ (**scalar**) and a vector $\mathbf{a}$:

$$k\mathbf{a}=\binom{kx}{ky}.$$

- If $k>0$, $k\mathbf{a}$ points in the same direction as $\mathbf{a}$ and is $k$ times as long.
- If $k<0$, $k\mathbf{a}$ points in the opposite direction and is $|k|$ times as long.
- $k\mathbf{a}=\mathbf{0}$ if $k=0$ or $\mathbf{a}=\mathbf{0}$.
- The magnitude scales too: $|k\mathbf{a}|=|k|\,|\mathbf{a}|$.

Example: $3\binom{2}{-1}=\binom{6}{-3}$, and $-2\binom{2}{-1}=\binom{-4}{2}$.

### 4. Parallel vectors

Two non-zero vectors are **parallel** if one is a scalar multiple of the other:

$$\mathbf{a}\parallel\mathbf{b}\quad\Longleftrightarrow\quad \mathbf{a}=k\mathbf{b}\quad\text{for some }k\neq0.$$

If $k>0$ they point in the same direction; if $k<0$ they point in opposite directions. Notice that $k$ is the same for every component: check one component to find $k$, then check the rest agree. For example $\binom{4}{-6}=2\binom{2}{-3}$, so they are parallel.

### 5. The rules of vector algebra

For all vectors $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$ and scalars $k$, $m$:

- **Commutative:** $\mathbf{a}+\mathbf{b}=\mathbf{b}+\mathbf{a}$.
- **Associative:** $(\mathbf{a}+\mathbf{b})+\mathbf{c}=\mathbf{a}+(\mathbf{b}+\mathbf{c})$.
- **Additive identity:** $\mathbf{a}+\mathbf{0}=\mathbf{a}$.
- **Additive inverse:** $\mathbf{a}+(-\mathbf{a})=\mathbf{0}$.
- **Distributive:** $k(\mathbf{a}+\mathbf{b})=k\mathbf{a}+k\mathbf{b}$ and $(k+m)\mathbf{a}=k\mathbf{a}+m\mathbf{a}$.
- **Associative with scalars:** $k(m\mathbf{a})=(km)\mathbf{a}$.

These rules mean you can rearrange and simplify vector expressions in the same way as ordinary algebra, but only for addition and multiplication by scalars.

### 6. Collinear points

Three points $A$, $B$, $C$ lie on one straight line (**collinear**) if $\overrightarrow{AB}$ and $\overrightarrow{BC}$ are parallel, sharing the point $B$. Steps for a proof:

1. Write $\overrightarrow{AB}$ and $\overrightarrow{BC}$ in component form.
2. Show one is a scalar multiple of the other: $\overrightarrow{AB}=k\overrightarrow{BC}$ with an explicit value of $k$.
3. State that they share the point $B$, so $A$, $B$ and $C$ lie on one straight line.

## Key terms

| Term | Meaning |
| --- | --- |
| Vector sum | The vector obtained by adding components: $\mathbf a+\mathbf b$ |
| Triangle law | Drawing vectors tip to tail to show their sum |
| Parallelogram law | Adding two vectors starting at the same point by the parallelogram diagonal |
| Scalar multiplication | Multiplying a vector by a number, changing its length and possibly its direction |
| Negative of a vector | $-\mathbf a$, the same length in the opposite direction |
| Parallel vectors | Vectors where one is a non-zero scalar multiple of the other |
| Collinear points | Points on the same straight line |
| Zero vector | The vector with magnitude 0 and no direction |
| Commutative | Order of addition does not change the sum: $\mathbf a+\mathbf b=\mathbf b+\mathbf a$ |
| Resultant | The single vector equivalent to a sum of vectors, often used for forces |

## Worked examples

### Example 1: adding and subtracting component vectors (2 marks)

$\mathbf{a}=\binom{2}{3}$ and $\mathbf{b}=\binom{-1}{5}$. Find $2\mathbf{a}-\mathbf{b}$.

1. $2\mathbf{a}=\binom{4}{6}$, so $2\mathbf{a}-\mathbf{b}=\binom{4-(-1)}{6-5}$ (M1).
2. $=\binom{5}{1}$ (A1).

### Example 2: parallel vectors (3 marks)

$\mathbf{a}=\binom{k}{8}$ is parallel to $\mathbf{b}=\binom{3}{-4}$. Find $k$.

1. Parallel means $\mathbf{a}=m\mathbf{b}$ for some scalar $m$: $\binom{k}{8}=m\binom{3}{-4}$ (M1).
2. Compare the bottom components: $8=-4m$, so $m=-2$ (M1).
3. Then $k=3m=-6$ (A1).

### Example 3: a geometric vector sum (3 marks)

In a quadrilateral $ABCD$, $\overrightarrow{AB}=\binom{2}{1}$ and $\overrightarrow{BC}=\binom{4}{5}$. Find $\overrightarrow{AC}$ and the magnitude of $\overrightarrow{AC}$.

1. $\overrightarrow{AC}=\overrightarrow{AB}+\overrightarrow{BC}=\binom{2+4}{1+5}=\binom{6}{6}$ (M1, A1).
2. Magnitude $=\sqrt{36+36}=\sqrt{72}=6\sqrt{2}$ (A1).

### Example 4: simplifying a vector expression (2 marks)

Simplify $3(2\mathbf{i}-\mathbf{j})-2(\mathbf{i}+4\mathbf{j})$.

1. Expand: $6\mathbf{i}-3\mathbf{j}-2\mathbf{i}-8\mathbf{j}$ (M1).
2. Collect components: $4\mathbf{i}-11\mathbf{j}$ (A1).

## Exam technique and mark-scheme wording

- Adding vectors: add corresponding components. Write each component's addition so the method mark is clear.
- "Show that $\mathbf{a}$ and $\mathbf{b}$ are parallel" needs an explicit scalar: state $\mathbf{a}=k\mathbf{b}$ and give the value of $k$; simply saying "they look parallel" scores nothing.
- "Show that $A$, $B$ and $C$ are collinear" needs the scalar multiple *and* the statement that the two vectors share a point.
- In geometric questions, follow the arrows: $\overrightarrow{AC}=\overrightarrow{AB}+\overrightarrow{BC}$. Sketch the figure and label each arrow before calculating.
- "Find the resultant" means add the vectors (often forces or velocities); give the resultant as a single vector.
- If a vector is written $k\mathbf{a}$ and a question asks for the length, multiply the length by $|k|$, not by $k$.
- You cannot multiply a vector by another vector in this part of the specification; only scalars multiply vectors. Do not write $\mathbf{a}\mathbf{b}$.
- Simplify in the order: expand brackets, then collect $\mathbf{i}$, $\mathbf{j}$ (and $\mathbf{k}$) terms.

## Common examiner mistakes

1. Adding only the magnitudes: writing $\lvert\mathbf a+\mathbf b\rvert=\lvert\mathbf a\rvert+\lvert\mathbf b\rvert$. Correct: add components, then find the magnitude of the result; the triangle inequality means the sum's magnitude is at most $\lvert\mathbf a\rvert+\lvert\mathbf b\rvert$.
2. Mixing up components: adding the $x$ of one vector to the $y$ of the other. Correct: add like with like: $x$ with $x$, $y$ with $y$.
3. Saying two vectors are parallel because they have the same sign pattern. Correct: one must be a scalar multiple of the other with the same multiplier for every component.
4. Using different scalars for different components: writing $\binom{4}{6}=k\binom{2}{3}=m\binom{2}{3}$ with $k=2$ and $m=2$ but then not checking. Correct: one value of $k$ must work for all components.
5. Forgetting the minus sign when subtracting a negative component: $\binom{4}{6}-\binom{-1}{5}=\binom{3}{1}$. Correct: $\binom{4-(-1)}{6-5}=\binom{5}{1}$.
6. Saying collinear points are proved by equal length vectors. Correct: collinear needs parallel vectors (a scalar multiple), sharing a point.
7. Treating a scalar multiplier as changing only one component: writing $2\binom{3}{4}=\binom{6}{4}$. Correct: $2\binom{3}{4}=\binom{6}{8}$.
8. Writing $\overrightarrow{AC}=\overrightarrow{AB}-\overrightarrow{BC}$ for a path through $B$. Correct: follow the arrows: $\overrightarrow{AC}=\overrightarrow{AB}+\overrightarrow{BC}$.

## Self-check quiz

1. $\mathbf{a}=\binom{3}{-2}$ and $\mathbf{b}=\binom{1}{7}$. Find $\mathbf{a}+\mathbf{b}$.
2. Find $3\mathbf{a}-2\mathbf{b}$ for the same vectors $\mathbf{a}$ and $\mathbf{b}$.
3. $\mathbf{p}=\binom{2}{k}$ is parallel to $\mathbf{q}=\binom{-3}{9}$. Find $k$.
4. Simplify $2(\mathbf{i}+3\mathbf{j})-(\mathbf{i}-\mathbf{j})$.
5. $A$ has position vector $\mathbf{a}$, $B$ has $\mathbf{b}$. Write $\overrightarrow{AB}$ in terms of $\mathbf{a}$ and $\mathbf{b}$.
6. Show that the points $A(1,2)$, $B(3,5)$ and $C(7,11)$ are collinear.
7. Forces $\mathbf{F}_1=3\mathbf{i}+4\mathbf{j}$ N and $\mathbf{F}_2=-5\mathbf{i}+\mathbf{j}$ N act on a particle. Find the resultant and its magnitude.
8. Explain the geometric meaning of $\mathbf{a}-\mathbf{b}$ when $\mathbf{a}$ and $\mathbf{b}$ start at the same point.

```youtube
id: 0i9Cp-6QuUk
title: Vectors : scalar multiplication, addition and subtraction : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\binom{4}{5}$ (1 mark).
2. $3\binom{3}{-2}-2\binom{1}{7}=\binom{9-2}{-6-14}=\binom{7}{-20}$ (M1, A1).
3. $\binom{2}{k}=m\binom{-3}{9}$; $m=-\frac{2}{3}$ and $k=9\times\left(-\frac{2}{3}\right)=-6$ (M1, A1).
4. $2\mathbf{i}+6\mathbf{j}-\mathbf{i}+\mathbf{j}=\mathbf{i}+7\mathbf{j}$ (M1, A1).
5. $\overrightarrow{AB}=\mathbf b-\mathbf a$ (1 mark).
6. $\overrightarrow{AB}=\binom{2}{3}$ and $\overrightarrow{BC}=\binom{4}{6}=2\binom{2}{3}=2\overrightarrow{AB}$ (M1). They are parallel and share $B$, so the points are collinear (A1).
7. Resultant $=\binom{3-5}{4+1}=\binom{-2}{5}$ N (M1, A1); magnitude $=\sqrt{4+25}=\sqrt{29}$ N (A1).
8. $\mathbf a-\mathbf b$ is the vector from the tip of $\mathbf b$ to the tip of $\mathbf a$: it points from the end of $\mathbf b$ to the end of $\mathbf a$ and equals $\overrightarrow{BA}$ if both start at the origin $O$ (2 marks).
