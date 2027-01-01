**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, F5.

## What you need to know

**Analogy:** think of turning a stiff door handle with one push. The turning effect depends on the push and on the arm, and it has a direction along the hinge. The vector product works out both the size of that turning effect and the direction of the axis it turns about from two vectors.

### 1. Why we need a second product

A vector in three dimensions is written $\mathbf a=a_1\mathbf i+a_2\mathbf j+a_3\mathbf k=(a_1,a_2,a_3)$, where $\mathbf i=(1,0,0)$, $\mathbf j=(0,1,0)$ and $\mathbf k=(0,0,1)$ are unit vectors. The **scalar product** $\mathbf a\cdot\mathbf b=a_1b_1+a_2b_2+a_3b_3$ gives a number, so it can measure the angle between two vectors but it cannot give a direction. Some questions need a **vector** that is perpendicular to two given vectors at once (a normal to a plane, for example). The **vector product** (or cross product) $\mathbf a\times\mathbf b$ does this.

### 2. Definition and formula

For $\mathbf a=(a_1,a_2,a_3)$ and $\mathbf b=(b_1,b_2,b_3)$:

$$\mathbf a\times\mathbf b=(a_2b_3-a_3b_2)\mathbf i-(a_1b_3-a_3b_1)\mathbf j+(a_1b_2-a_2b_1)\mathbf k$$

This is the expansion of the determinant

$$\mathbf a\times\mathbf b=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\cr a_1&a_2&a_3\cr b_1&b_2&b_3\end{vmatrix}$$

The middle term is **subtracted**. That sign is where most marks are lost.

### 3. Properties you must know

- **Direction:** $\mathbf a\times\mathbf b$ is perpendicular to both $\mathbf a$ and $\mathbf b$, so $\mathbf a\cdot(\mathbf a\times\mathbf b)=0$ and $\mathbf b\cdot(\mathbf a\times\mathbf b)=0$. This is the quickest check of your answer.
- **Magnitude:** $|\mathbf a\times\mathbf b|=|\mathbf a||\mathbf b|\sin\theta$, where $\theta$ is the angle between $\mathbf a$ and $\mathbf b$. Hence $\sin\theta=\frac{|\mathbf a\times\mathbf b|}{|\mathbf a||\mathbf b|}$.
- **Order matters:** $\mathbf b\times\mathbf a=-(\mathbf a\times\mathbf b)$ (the product is **anti-commutative**). Reversing the order flips the direction.
- **Right-hand rule:** if you curl the fingers of your right hand from $\mathbf a$ to $\mathbf b$, your thumb points along $\mathbf a\times\mathbf b$.
- **Zero product:** $\mathbf a\times\mathbf b=\mathbf 0$ exactly when one vector is zero or $\mathbf a$ and $\mathbf b$ are **parallel** ($\mathbf b=\lambda\mathbf a$). Compare: $\mathbf a\cdot\mathbf b=0$ means **perpendicular**. Do not mix these up.
- **Self product:** $\mathbf a\times\mathbf a=\mathbf 0$.
- **Not associative:** $\mathbf a\times(\mathbf b\times\mathbf c)\ne(\mathbf a\times\mathbf b)\times\mathbf c$ in general.
- The cross product exists only in three dimensions (there is no 2D vector product).

### 4. Areas

The parallelogram with adjacent sides $\mathbf a$ and $\mathbf b$ has area $|\mathbf a\times\mathbf b|$ (base $|\mathbf a|$ times perpendicular height $|\mathbf b|\sin\theta$). A **triangle** with adjacent sides $\mathbf a$ and $\mathbf b$ has area

$$\text{Area}=\tfrac12|\mathbf a\times\mathbf b|.$$

For triangle $ABC$ use the two sides from a common vertex, for example $\mathbf a=\overrightarrow{AB}$ and $\mathbf b=\overrightarrow{AC}$.

### 5. The line through a point

A line through the point $A$ (position vector $\mathbf a$) with direction $\mathbf b$ is the set of points with position vector $\mathbf r$ such that $\mathbf r-\mathbf a$ is parallel to $\mathbf b$. This gives three equivalent forms:

- Vector: $\mathbf r=\mathbf a+t\mathbf b$, where $t\in\mathbb R$.
- Cross-product: $(\mathbf r-\mathbf a)\times\mathbf b=\mathbf 0$.
- Cartesian: $\frac{x-a_1}{b_1}=\frac{y-a_2}{b_2}=\frac{z-a_3}{b_3}$, provided each $b_i\ne0$.

The line through two points $A$ and $B$ has direction $\overrightarrow{AB}=\mathbf b-\mathbf a$.

### 6. Scalar triple product (volume)

The **scalar triple product** $\mathbf a\cdot(\mathbf b\times\mathbf c)$ gives the volume of the parallelepiped with edges $\mathbf a,\mathbf b,\mathbf c$ (the number may be negative; the volume is its absolute value). If $\mathbf a\cdot(\mathbf b\times\mathbf c)=0$ the three vectors are **coplanar**.

### 7. Method: finding a vector product

1. Write $\mathbf a=(a_1,a_2,a_3)$ and $\mathbf b=(b_1,b_2,b_3)$, checking the order.
2. First component: $a_2b_3-a_3b_2$ (cross out row 1 and column 1).
3. Second component: $-(a_1b_3-a_3b_1)$ (include the minus sign).
4. Third component: $a_1b_2-a_2b_1$.
5. Check: take the scalar product of your answer with $\mathbf a$ and with $\mathbf b$; both must be $0$.
6. If the question asks for a **unit** vector, divide by $|\mathbf a\times\mathbf b|$.

## Key terms

| Term | Meaning |
| --- | --- |
| Vector product (cross product) | $\mathbf a\times\mathbf b$, a vector perpendicular to both $\mathbf a$ and $\mathbf b$ |
| Scalar product | $\mathbf a\cdot\mathbf b=a_1b_1+a_2b_2+a_3b_3$, a number |
| Unit vectors | $\mathbf i,\mathbf j,\mathbf k$, the three orthogonal unit vectors along the axes |
| Perpendicular | Two vectors are perpendicular when $\mathbf a\cdot\mathbf b=0$ |
| Parallel | $\mathbf b=\lambda\mathbf a$; then $\mathbf a\times\mathbf b=\mathbf 0$ |
| Anti-commutative | $\mathbf b\times\mathbf a=-(\mathbf a\times\mathbf b)$ |
| Right-hand rule | Rule that fixes the direction of $\mathbf a\times\mathbf b$ along the thumb |
| Magnitude $|\mathbf a|$ | $\sqrt{a_1^2+a_2^2+a_3^2}$ |
| Parallelogram area | $|\mathbf a\times\mathbf b|$ for adjacent sides $\mathbf a$ and $\mathbf b$ |
| Triangle area | $\tfrac12|\mathbf a\times\mathbf b|$ for two sides from one vertex |
| Direction vector | Vector $\mathbf b$ giving the direction of a line |
| $(\mathbf r-\mathbf a)\times\mathbf b=\mathbf 0$ | Cross-product equation of the line through $A$ with direction $\mathbf b$ |
| Scalar triple product | $\mathbf a\cdot(\mathbf b\times\mathbf c)$, volume of the parallelepiped (absolute value) |
| Coplanar | Three vectors with $\mathbf a\cdot(\mathbf b\times\mathbf c)=0$ |

## Worked examples

### Example 1: compute a vector product and check it (3 marks)

Find $\mathbf a\times\mathbf b$ for $\mathbf a=(2,-1,3)$ and $\mathbf b=(1,4,-2)$.

1. First component: $(-1)(-2)-(3)(4)=2-12=-10$ (M1 substituting correctly).
2. Second component: $-\big((2)(-2)-(3)(1)\big)=-\big(-4-3\big)=7$ (M1 for the minus sign and both terms).
3. Third component: $(2)(4)-(-1)(1)=8+1=9$ (A1).

$$\mathbf a\times\mathbf b=(-10,7,9)$$

Check: $\mathbf a\cdot(-10,7,9)=-20-7+27=0$ and $\mathbf b\cdot(-10,7,9)=-10+28-18=0$, so it is perpendicular to both. (3 marks)

### Example 2: area of a triangle (4 marks)

Find the area of the triangle with vertices $A(1,0,2)$, $B(3,-1,4)$ and $C(2,2,1)$.

1. Write the two sides from $A$: $\overrightarrow{AB}=(3-1,\,-1-0,\,4-2)=(2,-1,2)$ and $\overrightarrow{AC}=(2-1,\,2-0,\,1-2)=(1,2,-1)$ (M1).
2. Cross product:

$$\overrightarrow{AB}\times\overrightarrow{AC}=\big((-1)(-1)-(2)(2),\;(2)(1)-(2)(-1),\;(2)(2)-(-1)(1)\big)=(-3,4,5)$$ (M1)

3. Magnitude: $|(-3,4,5)|=\sqrt{9+16+25}=\sqrt{50}=5\sqrt2$ (A1).
4. Triangle area $=\tfrac12\cdot5\sqrt2=\tfrac{5\sqrt2}{2}\approx3.54$ square units (A1).

### Example 3: angle between two vectors (4 marks)

Find the acute angle between $\mathbf a=(1,1,0)$ and $\mathbf b=(0,2,2)$.

1. $\mathbf a\times\mathbf b=\big((1)(2)-(0)(2),\;(0)(0)-(1)(2),\;(1)(2)-(1)(0)\big)=(2,-2,2)$ (M1).
2. $|\mathbf a\times\mathbf b|=\sqrt{4+4+4}=2\sqrt3$, $|\mathbf a|=\sqrt2$, $|\mathbf b|=\sqrt8=2\sqrt2$ (A1).
3. $\sin\theta=\frac{2\sqrt3}{\sqrt2\cdot2\sqrt2}=\frac{2\sqrt3}{4}=\frac{\sqrt3}{2}$, so $\theta=60^\circ$ or $120^\circ$ (M1).
4. $\mathbf a\cdot\mathbf b=0+2+0=2>0$, so the angle is acute: $\theta=60^\circ$ (A1).

### Example 4: line through a point (3 marks)

Find the vector equation, the cross-product form, and the Cartesian equations of the line through $A(2,1,-3)$ with direction $\mathbf b=(2,-1,2)$.

1. Vector form: $\mathbf r=(2,1,-3)+t(2,-1,2)$ (M1).
2. Cross-product form: $(\mathbf r-\mathbf a)\times\mathbf b=\mathbf 0$, that is $(\mathbf r-(2,1,-3))\times(2,-1,2)=\mathbf 0$ (A1).
3. Cartesian: $\frac{x-2}{2}=\frac{y-1}{-1}=\frac{z+3}{2}$ (A1).

## Exam technique and mark-scheme wording

- **M1** is given for a correct determinant set-up or a correct substitution into at least two components; **A1** for all three components correct. Show the component working, not only the answer.
- For areas, the marks are usually: **M1** cross product of two side vectors, **A1** magnitude, **A1** halving for a triangle (or units squared for a parallelogram). Leave the answer exact as a surd unless told otherwise, and give "square units".
- To show two vectors are perpendicular, write $\mathbf a\cdot(\mathbf a\times\mathbf b)=0$ explicitly with the numbers; "by the vector product" alone is not enough for a reasoning mark (AO2).
- When a question says "hence" or "by finding a vector product", the cross product must appear; a guessed normal scored no method marks.
- If a **unit** normal is asked for, the mark-scheme wording is "divide by the magnitude": $\mathbf n=\frac{\mathbf a\times\mathbf b}{|\mathbf a\times\mathbf b|}$.
- The direction of $\mathbf a\times\mathbf b$ and $-\mathbf a\times\mathbf b$ are both perpendicular; the sign matters only when the question names an order (for example right-handed) or a specific direction.
- State the formula used in words when asked to explain, for example: "A vector perpendicular to both is $\mathbf a\times\mathbf b$" (AO2 communication mark).

## Common examiner mistakes

1. **Missing the minus sign** in the $\mathbf j$ component: it is $-(a_1b_3-a_3b_1)$, not $a_1b_3-a_3b_1$.
2. **Reversing the order** without changing the sign: $\mathbf b\times\mathbf a=-(\mathbf a\times\mathbf b)$.
3. **Writing a scalar product where a vector product is needed** (or the reverse). A cross product must have three components.
4. **Confusing the conditions:** $\mathbf a\cdot\mathbf b=0$ means perpendicular; $\mathbf a\times\mathbf b=\mathbf 0$ means parallel. Correct version: they are the opposite tests.
5. **Forgetting to halve** for a triangle: $\tfrac12|\mathbf a\times\mathbf b|$, not $|\mathbf a\times\mathbf b|$.
6. **Using $\cos\theta=\frac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}$ and then calling it the angle from the cross product**, or forgetting to state that $\sin\theta=\frac{|\mathbf a\times\mathbf b|}{|\mathbf a||\mathbf b|}$ cannot tell $60^\circ$ from $120^\circ$; check the sign of the dot product.
7. **Using $\mathbf a\times\mathbf b=\mathbf 0$ as proof of perpendicularity.** Correct version: zero cross product means parallel.
8. **Leaving a normal as $\mathbf a\times\mathbf b$ when a unit normal is required:** divide by its magnitude.

## Self-check quiz

1. For $\mathbf a=(3,1,-2)$ and $\mathbf b=(1,0,4)$, find $\mathbf a\times\mathbf b$.
2. Find a unit vector perpendicular to both $(1,2,-1)$ and $(2,0,1)$.
3. Find the area of the triangle with adjacent sides $\mathbf u=(1,-1,2)$ and $\mathbf v=(2,1,0)$ from a common vertex.
4. Show that $\mathbf a=(1,2,-1)$ and $\mathbf b=(-2,-4,2)$ are parallel and state $\mathbf a\times\mathbf b$.
5. Find the angle between $\mathbf a=(2,-1,2)$ and $\mathbf b=(1,1,0)$.
6. Find the vector equation of the line through $A(1,-2,4)$ and $B(3,1,5)$.
7. Find the volume of the parallelepiped with edges $\mathbf a=(1,2,0)$, $\mathbf b=(0,1,3)$ and $\mathbf c=(2,0,1)$.
8. Find the value of $k$ such that $(k,1,3)\times(2,-1,1)$ is perpendicular to $(1,0,2)$.

```youtube
id: DRqxKxsaQuk
title: A-Level Further Maths F6-06 Vector Product: Introducing the Vector Product
channel: TLMaths
```

```youtube
id: _Zk-PuJXKQo
title: A-Level Further Maths F6-14 Vector Product: The Vector Product Form of a Line
channel: TLMaths
```

## Self-check answers

1. $(1)(4)-(-2)(0)=4$; $-((3)(4)-(-2)(1))=-(12+2)=-14$; $(3)(0)-(1)(1)=-1$. So $\mathbf a\times\mathbf b=(4,-14,-1)$. Check: $\mathbf a\cdot(4,-14,-1)=12-14+2=0$ and $\mathbf b\cdot(4,-14,-1)=4+0-4=0$. (M1, A1, A1)
2. Cross product: $(2)(1)-(-1)(0)=2$; $-((1)(1)-(-1)(2))=-(1+2)=-3$; $(1)(0)-(2)(2)=-4$. Vector $(2,-3,-4)$, magnitude $\sqrt{4+9+16}=\sqrt{29}$. Unit vector $\pm\frac{1}{\sqrt{29}}(2,-3,-4)$ (either sign is perpendicular). (M1, A1, A1)
3. $\mathbf u\times\mathbf v=\big((-1)(0)-(2)(1),\;(2)(2)-(1)(0),\;(1)(1)-(-1)(2)\big)=(-2,4,3)$. Magnitude $\sqrt{4+16+9}=\sqrt{29}$. Area $=\tfrac{\sqrt{29}}{2}\approx2.69$ square units. (M1, A1, A1)
4. $\mathbf b=-2\mathbf a$, so the vectors are parallel. Therefore $\mathbf a\times\mathbf b=\mathbf 0$ (both vectors are multiples of the same direction). (M1, A1)
5. $\mathbf a\times\mathbf b=\big((-1)(0)-(2)(1),\;(2)(1)-(2)(0),\;(2)(1)-(-1)(1)\big)=(-2,2,3)$. $|\mathbf a\times\mathbf b|=\sqrt{17}$, $|\mathbf a|=3$, $|\mathbf b|=\sqrt2$, so $\sin\theta=\frac{\sqrt{17}}{3\sqrt2}=\frac{\sqrt{34}}{6}\approx0.9718$. $\mathbf a\cdot\mathbf b=2-1+0=1>0$, so the angle is acute: $\theta\approx76.4^\circ$. (M1, A1, A1)
6. $\overrightarrow{AB}=(3-1,\,1-(-2),\,5-4)=(2,3,1)$. $\mathbf r=(1,-2,4)+t(2,3,1)$. (M1, A1)
7. $\mathbf b\times\mathbf c=\big((1)(1)-(3)(0),\;(3)(2)-(0)(1),\;(0)(0)-(1)(2)\big)=(1,6,-2)$. $\mathbf a\cdot(\mathbf b\times\mathbf c)=1+12+0=13$. Volume $=|13|=13$ cubic units. (M1, A1, A1)
8. $(k,1,3)\times(2,-1,1)=\big((1)(1)-(3)(-1),\;(3)(2)-k(1),\;(k)(-1)-(1)(2)\big)=(4,\,6-k,\,-k-2)$. Perpendicular to $(1,0,2)$ requires $(4)(1)+(6-k)(0)+(-k-2)(2)=0$, so $4-2k-4=0$, giving $k=0$. (The vector product is then $(4,6,-2)$.) (M1, M1, A1)
