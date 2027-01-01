**Specification:** OCR A Level Mathematics A H240 — 1.10b Vectors in three dimensions (Vectors).

## What you need to know

Three-dimensional vectors work in the same way as two-dimensional vectors, with one extra component for the $z$-direction (height, out of the page). A point in space has three coordinates $(x,y,z)$, and a vector in space has three components. Everything you already know about components, equality and the vector from one point to another carries straight over.

**Analogy:** a 2-D vector is a street map instruction ("3 blocks east, 4 blocks north"). A 3-D vector is a lift instruction added to it ("3 blocks east, 4 blocks north, 12 floors up"). Each direction is a separate counter, so you keep three numbers instead of two.

### 1. The three dimensions and the unit vectors

- The coordinate axes are $x$ (right), $y$ (up the page) and $z$ (out of the page towards you). A point is written $(x,y,z)$.
- The **unit vectors** in the three coordinate directions are $\mathbf{i}$ along the positive $x$-axis, $\mathbf{j}$ along the positive $y$-axis and $\mathbf{k}$ along the positive $z$-axis.
- A vector in space is written $\mathbf{a}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$, or as an ordered column triple. Always give the components in the order $x$, then $y$, then $z$:

$$\mathbf{a}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}.$$

### 2. The vector from one point to another

If $A=(x_A,y_A,z_A)$ and $B=(x_B,y_B,z_B)$ then

$$\overrightarrow{AB}=(x_B-x_A)\mathbf{i}+(y_B-y_A)\mathbf{j}+(z_B-z_A)\mathbf{k}.$$

Use the same numbered method in all three dimensions:

1. Subtract the $x$-coordinates: $x_B-x_A$.
2. Subtract the $y$-coordinates: $y_B-y_A$.
3. Subtract the $z$-coordinates: $z_B-z_A$.
4. Write the three results as $x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$, or as the triple $(x_B-x_A,\,y_B-y_A,\,z_B-z_A)$.

The order matters: "$3\mathbf{i}-4\mathbf{j}+12\mathbf{k}$" means 3 right, 4 down and 12 forwards. Think "end minus start" for every component.

### 3. Equality of vectors

Two 3-D vectors are equal only when all three components agree:

$$x_1\mathbf{i}+y_1\mathbf{j}+z_1\mathbf{k}=x_2\mathbf{i}+y_2\mathbf{j}+z_2\mathbf{k}$$

only when $x_1=x_2$, $y_1=y_2$ and $z_1=z_2$.

This gives three scalar equations from one vector equation, which is how you find unknown components or unknown constants.

### 4. Magnitude

The magnitude of $\mathbf{a}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$ is found by applying Pythagoras twice:

$$|\mathbf{a}|=\sqrt{x^2+y^2+z^2}.$$

For example, $\mathbf{a}=3\mathbf{i}-4\mathbf{j}+12\mathbf{k}$ has magnitude $\sqrt{3^2+(-4)^2+12^2}=\sqrt{9+16+144}=\sqrt{169}=13$. Magnitude is never negative, and the squares remove the minus signs.

### 5. Position vectors and geometry in space

- The **position vector** of a point $P$ is the vector from the origin $O$ to $P$; it is written $\mathbf{p}=\overrightarrow{OP}$.
- If $A$ has position vector $\mathbf{a}$ and $B$ has position vector $\mathbf{b}$, then $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}$ in 3-D too.
- The midpoint of $AB$ has position vector $\dfrac{\mathbf{a}+\mathbf{b}}{2}$.
- Two vectors are **parallel** when one is a scalar multiple of the other, and three points are **collinear** when two connecting vectors are parallel.
- A point in space is written $(x,y,z)$. Do not confuse this with a vector: the point gives a location; the vector gives a movement.

### 6. Special cases

- If the $\mathbf{k}$-component is $0$, the vector lies in the $x$–$y$ plane, so the geometry reduces to 2-D.
- A vector such as $4\mathbf{j}$ points along the $y$-axis only; writing it as $0\mathbf{i}+4\mathbf{j}+0\mathbf{k}$ makes the three components explicit.
- A vector has magnitude and direction only. Its starting point is arbitrary unless it is a position vector.

## Key terms

| Term | Meaning |
| --- | --- |
| Three-dimensional vector | A quantity with three components: in the $\mathbf{i}$, $\mathbf{j}$ and $\mathbf{k}$ directions |
| Component | The scalar part of a vector in one coordinate direction |
| $\mathbf{i}$, $\mathbf{j}$, $\mathbf{k}$ | Unit vectors along the positive $x$, $y$ and $z$ axes respectively |
| Ordered triple | The three components given in the order $(x,y,z)$ |
| Position vector | The vector from the origin $O$ to a point $P$, written $\overrightarrow{OP}$ |
| Displacement vector | The vector from a start point to an end point, $\mathbf b-\mathbf a$ |
| Magnitude | The length of a vector, $\sqrt{x^2+y^2+z^2}$ |
| Unit vector | A vector of magnitude 1, found by dividing the vector by its magnitude |
| Parallel vectors | Vectors where one is a non-zero scalar multiple of the other |
| Collinear points | Points on the same straight line; their connecting vectors are parallel |
| Zero vector | The vector with all three components zero, magnitude 0 and no direction |

## Worked examples

### Example 1: the vector between two points in space (2 marks)

$A$ is $(2,-1,5)$ and $B$ is $(6,3,2)$. Find $\overrightarrow{AB}$.

1. Subtract coordinates: $(6-2)\mathbf{i}+(3-(-1))\mathbf{j}+(2-5)\mathbf{k}$ (M1).
2. $=4\mathbf{i}+4\mathbf{j}-3\mathbf{k}$ (A1).

### Example 2: finding a missing coordinate (3 marks)

$P$ is $(1,4,z)$ and $Q$ is $(-2,4,9)$. Given that $\overrightarrow{PQ}=-3\mathbf{i}-2\mathbf{k}$, find $z$.

1. The $\mathbf{k}$-component of $\overrightarrow{PQ}$ is $9-z$ (M1).
2. Set $9-z=-2$ (M1).
3. $z=11$ (A1). Check: $9-11=-2$, and the $\mathbf{i}$-component is $-2-1=-3$ as required.

### Example 3: magnitude in 3-D (2 marks)

Find the magnitude of $\mathbf{a}=2\mathbf{i}-6\mathbf{j}+9\mathbf{k}$.

1. $|\mathbf{a}|=\sqrt{2^2+(-6)^2+9^2}=\sqrt{4+36+81}$ (M1).
2. $=\sqrt{121}=11$ (A1).

### Example 4: midpoint of a segment in space (2 marks)

$A$ is $(2,0,-4)$ and $B$ is $(6,2,4)$. Find the midpoint $M$ of $AB$.

1. $M$ has position vector $\frac{1}{2}\left[(2\mathbf{i}-4\mathbf{k})+(6\mathbf{i}+2\mathbf{j}+4\mathbf{k})\right]$ (M1).
2. $=\frac{1}{2}\left(8\mathbf{i}+2\mathbf{j}\right)=4\mathbf{i}+\mathbf{j}$, so $M=(4,1,0)$ (A1).

## Exam technique and mark-scheme wording

- Always write the three components in the order $x,y,z$; a vector in $\mathbf{i}$, $\mathbf{j}$, $\mathbf{k}$ form makes the order obvious.
- "Find the vector $\overrightarrow{AB}$" means end minus start component by component. Show the subtraction of each coordinate; that line earns the method mark.
- "Find $|\mathbf{a}|$" needs the square root of the sum of three squares. Leave it as a surd if it does not simplify, and give a decimal only if asked.
- If a question asks for a point, give coordinates $(x,y,z)$; if it asks for a vector, give $x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$.
- For "show that the points are collinear", write $\overrightarrow{AB}=k\overrightarrow{BC}$ with an explicit value of $k$, and state that the vectors share the point $B$.
- When a component works out to be $0$, write it explicitly (for example $3\mathbf{i}+0\mathbf{j}+5\mathbf{k}=3\mathbf{i}+5\mathbf{k}$) so the marker can see all three components were considered.
- Direction questions in 3-D are usually answered by the unit vector: find the magnitude first, then divide.

## Common examiner mistakes

1. Subtracting in the wrong order: writing $\overrightarrow{AB}=\mathbf a-\mathbf b$. Correct: $\overrightarrow{AB}=\mathbf b-\mathbf a$, end minus start.
2. Mixing up the order of coordinates and writing the $z$-component in the middle. Correct: the order is always $x$, then $y$, then $z$.
3. Forgetting to square the negative sign: writing $\sqrt{3^2-4^2+12^2}$. Correct: $\sqrt{3^2+(-4)^2+12^2}$, since every component is squared.
4. Writing a point as a vector or a vector as a point: "the midpoint is $4\mathbf{i}+\mathbf{j}$" when coordinates are asked for. Correct: the point is $(4,1,0)$; its position vector is $4\mathbf{i}+\mathbf{j}$.
5. Treating a vector's magnitude as a sum: saying $3\mathbf{i}-4\mathbf{j}+12\mathbf{k}$ has magnitude $3-4+12$. Correct: magnitude is $\sqrt{3^2+(-4)^2+12^2}=13$.
6. Forgetting a zero component when a vector lies in a coordinate plane, then comparing the wrong components when equating. Correct: write $0\mathbf{i}$, $0\mathbf{j}$ or $0\mathbf{k}$ explicitly.
7. Saying three points are collinear just because two connecting vectors have the same length. Correct: they must be parallel, so one vector is a scalar multiple of the other.
8. Losing the minus sign when a vector points in the negative $z$-direction (into the page): writing $+3\mathbf{k}$ for "3 into the page". Correct: choose a sign convention first and state it.

## Self-check quiz

1. Write the vector from $A(1,0,3)$ to $B(4,2,7)$ in $\mathbf{i}$, $\mathbf{j}$, $\mathbf{k}$ form.
2. Find the magnitude of $\mathbf{a}=2\mathbf{i}+3\mathbf{j}-6\mathbf{k}$.
3. $P=(3,1,2)$ and $\overrightarrow{PQ}=-2\mathbf{i}+0\mathbf{j}+4\mathbf{k}$. Find the coordinates of $Q$.
4. Given $x\mathbf{i}+5\mathbf{j}-2\mathbf{k}=3\mathbf{i}+y\mathbf{j}+z\mathbf{k}$, find $x$, $y$ and $z$.
5. Find the midpoint of the line segment joining $(0,2,6)$ and $(4,-2,0)$.
6. Show that $\mathbf{a}=\binom{4}{-6}$ (in the $x$–$y$ plane, with zero $z$-component) and $\mathbf{b}=2\mathbf{i}-3\mathbf{j}$ are parallel.
7. A vector has magnitude $7$ and components $2\mathbf{i}+y\mathbf{j}+6\mathbf{k}$. Find the possible values of $y$.
8. Explain why a vector's position on a diagram does not change the vector.

```youtube
id: n-8x9wbCJj4
title: A-Level Maths: J1-05 Vectors: Introducing 3D Vectors
channel: TLMaths
```

## Self-check answers

1. $(4-1)\mathbf{i}+(2-0)\mathbf{j}+(7-3)\mathbf{k}=3\mathbf{i}+2\mathbf{j}+4\mathbf{k}$ (M1, A1).
2. $\sqrt{2^2+3^2+(-6)^2}=\sqrt{49}=7$ (M1, A1).
3. $Q=(3-2,\,1+0,\,2+4)=(1,1,6)$ (M1, A1).
4. $x=3$, $y=5$, $z=-2$ (1 mark each).
5. $\frac{1}{2}\left(4\mathbf{i}+0\mathbf{j}+6\mathbf{k}\right)=2\mathbf{i}+3\mathbf{k}$, so the midpoint is $(2,0,3)$ (M1, A1).
6. $2\mathbf{i}-3\mathbf{j}$ has components $(2,-3,0)$, and $\left(4,-6,0\right)=2\times(2,-3,0)$, so $\mathbf{b}=2\mathbf{a}$: they are parallel (2 marks).
7. $2^2+y^2+6^2=49$, so $y^2=9$ and $y=\pm 3$ (M1 for equation, A1 for both values).
8. A free vector is fixed only by its magnitude and direction (its components). Moving the arrow changes its start point but not the displacement it represents, so it is the same vector (2 marks).
