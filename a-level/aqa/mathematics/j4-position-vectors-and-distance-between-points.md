**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, J4.

## What you need to know

**Analogy:** the origin $O$ is a landmark in a town. Each place has a set of directions from $O$: that set is its position vector. To find the way from one place to another, undo the walk to the first place and do the walk to the second: subtract one position vector from the other.

### 1. Position vectors

Fix an origin $O$. The **position vector** of a point $A$ is the vector $\overrightarrow{OA}$ from $O$ to $A$. If $A$ has coordinates $(x_1,y_1)$, its position vector is
$$\overrightarrow{OA}=x_1\mathbf i+y_1\mathbf j,$$
and in three dimensions for $A(x_1,y_1,z_1)$ it is $x_1\mathbf i+y_1\mathbf j+z_1\mathbf k$. We often write $\mathbf a=\overrightarrow{OA}$.

### 2. The vector from one point to another

To go from $A$ to $B$, think of a triangle: $\overrightarrow{OA}+\overrightarrow{AB}=\overrightarrow{OB}$ (tip to tail). Rearranging:
$$\overrightarrow{AB}=\overrightarrow{OB}-\overrightarrow{OA}=\mathbf b-\mathbf a.$$
In components, if $A=(x_1,y_1,z_1)$ and $B=(x_2,y_2,z_2)$:
$$\overrightarrow{AB}=(x_2-x_1)\mathbf i+(y_2-y_1)\mathbf j+(z_2-z_1)\mathbf k.$$
Subtract coordinates in the same order: **head minus tail** (the point you go to, minus the point you start from).

### 3. Distance between two points

The distance between $A$ and $B$ is the magnitude of $\overrightarrow{AB}$:
$$\lvert AB\rvert=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}.$$
This is Pythagoras' theorem in 3D. The distance of $A$ from the origin is simply $\lvert\mathbf a\rvert$.

### 4. Unit vector between two points

The unit vector in the direction from $A$ to $B$ is
$$\frac{\overrightarrow{AB}}{\lvert\overrightarrow{AB}\rvert}.$$
Use it when a question asks for "the direction of $AB$" as a unit vector, or for a vector of a given length $\ell$ in that direction: multiply the unit vector by $\ell$.

### 5. Midpoint and division of a segment

- **Midpoint** of $AB$: position vector $\frac12(\mathbf a+\mathbf b)$, that is the average of the two position vectors coordinate by coordinate.
- **Point dividing $AB$ in the ratio $m:n$** (with $AP:PB=m:n$): start at $A$ and go a fraction $\frac{m}{m+n}$ of the way along $\overrightarrow{AB}$:
$$\mathbf p=\mathbf a+\frac{m}{m+n}(\mathbf b-\mathbf a).$$
- To check, confirm that your answer lies between $A$ and $B$ and that the component differences give the ratio $m:n$.

### 6. Geometry checks

- **Parallelogram:** $ABCD$ is a parallelogram when $\overrightarrow{AB}=\overrightarrow{DC}$.
- **Equal lengths:** show the magnitudes of two side vectors are equal.
- **Right angle:** two vectors are perpendicular when the square of one side equals the sum of the squares of the other two (Pythagoras), which is how right angles are tested at this level without the scalar product.
- **Collinear points:** $A$, $B$, $C$ lie on one line when $\overrightarrow{AB}=k\overrightarrow{AC}$ and they share the point $A$.

### 7. Method

1. Write down each position vector from its coordinates.
2. For a vector between points, subtract: head minus tail.
3. For a distance, square each component of that vector, add, and take the square root.
4. Keep exact surds unless a decimal is asked for; round at the end.
5. In 3D, never forget the $\mathbf k$ component in the magnitude.

## Key terms

| Term | Meaning |
| --- | --- |
| Origin | The fixed point $O$ from which position vectors are measured |
| Position vector | The vector $\overrightarrow{OA}$ from the origin to $A$ |
| Displacement vector | The vector $\overrightarrow{AB}$ from $A$ to $B$, equal to $\mathbf b-\mathbf a$ |
| Component | The $\mathbf i$, $\mathbf j$, $\mathbf k$ part of a vector |
| Magnitude | The length of a vector, $\sqrt{x^2+y^2+z^2}$ in 3D |
| Distance | The magnitude of the displacement vector between two points |
| Unit vector | A vector of length $1$ in a stated direction |
| Midpoint | The point half-way along $AB$, position vector $\frac12(\mathbf a+\mathbf b)$ |
| Ratio division | A point splitting $AB$ so that $AP:PB=m:n$ |
| Parallelogram condition | $\overrightarrow{AB}=\overrightarrow{DC}$ for the four vertices in order |
| Collinear | Points on a single straight line; their vectors are scalar multiples |
| $\mathbf i,\mathbf j,\mathbf k$ | Unit vectors along the positive $x$, $y$, $z$ axes |

## Worked examples

### Example 1: vector and distance in 3D (4 marks)

$A(1,-2,3)$ and $B(4,1,5)$. Find $\overrightarrow{AB}$ and the distance $AB$, giving the distance as an exact surd.

Solution: $\overrightarrow{AB}=\mathbf b-\mathbf a=(4-1)\mathbf i+(1-(-2))\mathbf j+(5-3)\mathbf k=3\mathbf i+3\mathbf j+2\mathbf k$ (M1 A1). Distance $=\sqrt{3^2+3^2+2^2}=\sqrt{9+9+4}=\sqrt{22}$ (M1 A1).

### Example 2: midpoint and distance in 2D (4 marks)

$A(2,1)$ and $B(6,5)$. Find the distance $AB$ and the midpoint $M$ of $AB$.

Solution: $\overrightarrow{AB}=4\mathbf i+4\mathbf j$ (M1), so $AB=\sqrt{16+16}=\sqrt{32}=4\sqrt2\approx5.66$ (A1). Midpoint: $\overrightarrow{OM}=\frac12\bigl((2+6)\mathbf i+(1+5)\mathbf j\bigr)=4\mathbf i+3\mathbf j$, so $M=(4,3)$ (M1 A1).

### Example 3: unit vector between two points (4 marks)

$A(2,-1,3)$ and $B(5,1,-1)$. Find the unit vector in the direction of $\overrightarrow{AB}$.

Solution: $\overrightarrow{AB}=(5-2)\mathbf i+(1-(-1))\mathbf j+(-1-3)\mathbf k=3\mathbf i+2\mathbf j-4\mathbf k$ (M1 A1). $\lvert\overrightarrow{AB}\rvert=\sqrt{9+4+16}=\sqrt{29}$ (M1). The unit vector is $\frac{1}{\sqrt{29}}(3\mathbf i+2\mathbf j-4\mathbf k)$ (A1).

### Example 4: dividing a segment in a ratio (4 marks)

$A(1,2)$ and $B(11,17)$. The point $P$ lies on $AB$ with $AP:PB=2:3$. Find the coordinates of $P$.

Solution: $\overrightarrow{AB}=(11-1)\mathbf i+(17-2)\mathbf j=10\mathbf i+15\mathbf j$ (M1). The ratio $2:3$ has $5$ parts, so $\overrightarrow{AP}=\frac25\overrightarrow{AB}=4\mathbf i+6\mathbf j$ (M1). Then $\overrightarrow{OP}=(1+4)\mathbf i+(2+6)\mathbf j=5\mathbf i+8\mathbf j$, so $P=(5,8)$ (M1 A1).

## Exam technique and mark-scheme wording

- Write $\overrightarrow{AB}=\mathbf b-\mathbf a$ before substituting numbers. The method mark is usually for the subtraction in the correct order.
- In 3D, the accuracy mark is lost if the $\mathbf k$ component is missing from the magnitude; write all three squares in one line, for example $\sqrt{3^2+3^2+2^2}$.
- Leave distances as exact surds (for example $\sqrt{22}$ or $4\sqrt2$) unless the question asks for a value to a given number of significant figures or decimal places.
- For a midpoint, you may use the formula $\frac12(\mathbf a+\mathbf b)$ directly; for any other ratio, use $\mathbf a+\frac{m}{m+n}(\mathbf b-\mathbf a)$ and state the fraction clearly.
- Answer "find the coordinates" with a coordinate pair or triple, not a column vector. Answer "find the position vector" with $\mathbf i,\mathbf j,\mathbf k$ form or a column vector.
- A "show that" question about a parallelogram needs the vector equality in a named direction, for example $\overrightarrow{AB}=\overrightarrow{DC}$, and a closing sentence.

## Common examiner mistakes

1. Adding the position vectors to find $\overrightarrow{AB}$. Correct: subtract, $\overrightarrow{AB}=\mathbf b-\mathbf a$.
2. Subtracting in the wrong order, giving $\overrightarrow{BA}$ instead of $\overrightarrow{AB}$. Correct: head minus tail.
3. Forgetting to square the $\mathbf k$ component in 3D, or dropping it altogether.
4. Using coordinates as vectors without naming the origin: write $\overrightarrow{OA}$ or state "position vector".
5. Finding a midpoint when the question wants a different ratio: the midpoint is only the $1:1$ case.
6. Rounding the components before finding the magnitude; keep exact values until the final answer.
7. Giving a distance as a negative number or as a vector. Distance is a scalar, always non-negative.
8. For the ratio $m:n$, going the fraction $\frac{n}{m+n}$ along $AB$ instead of $\frac{m}{m+n}$. Check that a point with $AP:PB=1:3$ is closer to $A$.

## Self-check quiz

1. $A(1,-2,3)$ and $B(4,1,5)$. Write $\overrightarrow{AB}$ in $\mathbf i,\mathbf j,\mathbf k$ form.
2. For the points in question 1, find the exact distance $AB$.
3. $A(-1,4)$ and $B(5,-4)$. Find the exact distance $AB$.
4. For the points in question 3, find the midpoint of $AB$.
5. $A(2,-1,3)$ and $B(5,1,-1)$. Find the exact length of $\overrightarrow{AB}$.
6. For the points in question 5, write the unit vector in the direction of $\overrightarrow{AB}$.
7. $A(1,2)$ and $B(11,17)$. Find the point $P$ on $AB$ with $AP:PB=2:3$.
8. $A(0,1,-1)$ and $B(2,3,3)$. Find the point $M$, the midpoint of $AB$, and the distance from $M$ to the origin.

```youtube
id: 6JLjLaK0UG0
title: A-Level Maths: J4-01 [Vectors: Introducing Position Vectors]
channel: TLMaths
```

```youtube
id: HcV_Z3ege8Y
title: A-Level Maths: J4-02 [Vectors: Finding the Distance between Two Points]
channel: TLMaths
```

## Self-check answers

1. $\overrightarrow{AB}=3\mathbf i+3\mathbf j+2\mathbf k$. (1 mark)
2. $\sqrt{9+9+4}=\sqrt{22}$. (1 mark)
3. $\overrightarrow{AB}=6\mathbf i-8\mathbf j$, so $AB=\sqrt{36+64}=\sqrt{100}=10$. (2 marks)
4. Midpoint $=\frac12\bigl((-1+5)\mathbf i+(4-4)\mathbf j\bigr)=2\mathbf i+0\mathbf j$, so $(2,0)$. (1 mark)
5. $\overrightarrow{AB}=3\mathbf i+2\mathbf j-4\mathbf k$, length $\sqrt{9+4+16}=\sqrt{29}$. (2 marks)
6. $\frac{1}{\sqrt{29}}(3\mathbf i+2\mathbf j-4\mathbf k)$. (1 mark)
7. $\overrightarrow{AB}=10\mathbf i+15\mathbf j$; $\overrightarrow{AP}=\frac25\overrightarrow{AB}=4\mathbf i+6\mathbf j$; $P=(5,8)$. (2 marks)
8. $\overrightarrow{OM}=\frac12\bigl(2\mathbf i+4\mathbf j+2\mathbf k\bigr)=\mathbf i+2\mathbf j+\mathbf k$ (1 mark); distance $=\sqrt{1+4+1}=\sqrt6\approx2.45$ (1 mark).
