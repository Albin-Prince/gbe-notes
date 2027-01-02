**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, J1.

## What you need to know

**Analogy:** a shopping list says "3 apples and 2 pears". A vector is a list of numbers like that: so many steps in the $x$ direction and so many in the $y$ direction. The list holds size and direction together.

**1. Scalars and vectors.** A **scalar** is a quantity with size only: mass $5$ kg, temperature $20^\circ$C, speed $12$ m s$^{-1}$. A **vector** is a quantity with size **and** direction: a displacement of $12$ m due east, a force of $20$ N upwards. Two vectors are equal only if they have the same size and the same direction.

**2. Writing vectors in two dimensions.** A vector can be written in three equivalent ways:

- as a bold letter, $\mathbf{a}$, or as a directed line segment $\overrightarrow{AB}$ (from $A$ to $B$);
- as a column vector $\binom{x}{y}$ (also called a component form by some books);
- using the unit vectors $\mathbf{i}$ (one unit along the positive $x$-axis) and $\mathbf{j}$ (one unit along the positive $y$-axis): $\mathbf{a}=x\mathbf{i}+y\mathbf{j}$.

The number $x$ is the $x$-component (how far the vector moves in the $x$ direction) and $y$ is the $y$-component. For example, $3\mathbf{i}-2\mathbf{j}=\binom{3}{-2}$ means "$3$ right and $2$ down".

**3. Vectors in three dimensions.** Add a third unit vector $\mathbf{k}$ along the positive $z$-axis. A three-dimensional vector is $\mathbf{a}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}=\binom{x}{y}{z}$ (a column with three entries). A point in space is written $(x,y,z)$.

**4. The magnitude of a vector.** The **magnitude** (also called the modulus or length) is written $\lvert\mathbf{a}\rvert$ and found with Pythagoras:

$$\lvert x\mathbf{i}+y\mathbf{j}\rvert=\sqrt{x^2+y^2},\qquad \lvert x\mathbf{i}+y\mathbf{j}+z\mathbf{k}\rvert=\sqrt{x^2+y^2+z^2}.$$

The magnitude is a scalar (a number), never negative. It is always $\ge 0$, and equals $0$ only for the zero vector.

**5. Equal, negative and zero vectors.**

- Two vectors are equal when each matching component is equal: $\binom{x_1}{y_1}=\binom{x_2}{y_2}$ only if $x_1=x_2$ and $y_1=y_2$.
- The negative $-\mathbf{a}$ has the same magnitude but the opposite direction: it flips the sign of every component.
- The zero vector $\mathbf{0}$ has all components zero and no direction.

**6. The vector from one point to another.** If $A$ has position vector $\mathbf{a}$ and $B$ has position vector $\mathbf{b}$, the vector from $A$ to $B$ is

$$\overrightarrow{AB}=\mathbf{b}-\mathbf{a}$$

(subtract the coordinates of $A$ from those of $B$: "end minus start"). Reversing the direction gives $\overrightarrow{BA}=\mathbf{a}-\mathbf{b}=-\overrightarrow{AB}$.

**7. Unit vectors.** A **unit vector** has magnitude $1$. The unit vector in the direction of $\mathbf{a}$ is $\hat{\mathbf{a}}=\frac{\mathbf{a}}{\lvert\mathbf{a}\rvert}$: divide each component by the magnitude. For example, the unit vector in the direction of $3\mathbf{i}+4\mathbf{j}$ is $\frac{3}{5}\mathbf{i}+\frac{4}{5}\mathbf{j}$ because $\lvert3\mathbf{i}+4\mathbf{j}\rvert=\sqrt{9+16}=5$. Unit vectors give direction only; multiplying a unit vector by $r$ gives a vector of magnitude $r$ in that direction.

**8. Method for a vector problem.**

1. Draw a small diagram and mark the positive directions ($x$ right, $y$ up, $z$ out of the page).
2. Write each vector in the same form (all component or all $\mathbf{i},\mathbf{j},\mathbf{k}$).
3. Do the algebra component by component: never mix an $x$ part with a $y$ part.
4. For a magnitude, square every component, add, then take the positive square root.
5. State units if the vector is a real quantity (m, N, m s$^{-1}$).

No vector formula is given in the exam: all of these must be recalled. You may use a calculator.

## Key terms

| Term | Meaning |
| --- | --- |
| Scalar | A quantity with size only, such as mass or speed |
| Vector | A quantity with size and direction, such as a displacement or a force |
| Component | One number in the list that makes up a vector; the amount in one coordinate direction |
| Column vector | A vector written as a column of numbers, $\binom{x}{y}$ or with three entries |
| Unit vectors $\mathbf{i}$, $\mathbf{j}$, $\mathbf{k}$ | Vectors of length $1$ along the positive $x$, $y$, $z$ axes |
| Magnitude $\lvert\mathbf{a}\rvert$ | The length of the vector, from Pythagoras |
| Zero vector $\mathbf{0}$ | The vector with every component $0$ |
| Equal vectors | Same magnitude and same direction; matching components are equal |
| Negative vector $-\mathbf{a}$ | Same magnitude, opposite direction; all signs flipped |
| Directed line segment $\overrightarrow{AB}$ | The vector from point $A$ to point $B$ |
| Position vector | The vector from the origin $O$ to a point, written with the point's coordinates |
| Unit vector $\hat{\mathbf{a}}$ | The vector $\mathbf{a}$ divided by its magnitude; length $1$ |
| Dimensions | 2D means two components ($x,y$); 3D means three ($x,y,z$) |

## Worked examples

### Example 1 (4 marks)

The vectors $\mathbf{a}$ and $\mathbf{b}$ are $\mathbf{a}=3\mathbf{i}-2\mathbf{j}$ and $\mathbf{b}=\mathbf{i}+5\mathbf{j}$. Write $\mathbf{a}$ as a column vector and find $\lvert\mathbf{a}\rvert$ and $\lvert\mathbf{b}\rvert$ to 3 significant figures.

**Solution:**
1. Read the components: $x=3$, $y=-2$, so $\mathbf{a}=\binom{3}{-2}$ (B1).
2. $\lvert\mathbf{a}\rvert=\sqrt{3^2+(-2)^2}=\sqrt{9+4}=\sqrt{13}$ (M1)(A1).
3. $\lvert\mathbf{a}\rvert=3.61$ to 3 s.f. and $\lvert\mathbf{b}\rvert=\sqrt{1^2+5^2}=\sqrt{26}=5.10$ to 3 s.f. (A1).

### Example 2 (4 marks)

The vector $\mathbf{p}=2\mathbf{i}-3\mathbf{j}+6\mathbf{k}$. Find $\lvert\mathbf{p}\rvert$ and the unit vector in the direction of $\mathbf{p}$.

**Solution:**
1. Square each of the three components: $2^2=4$, $(-3)^2=9$, $6^2=36$ (M1).
2. $\lvert\mathbf{p}\rvert=\sqrt{4+9+36}=\sqrt{49}=7$ (A1).
3. Divide each component by $7$: $\hat{\mathbf{p}}=\frac{2}{7}\mathbf{i}-\frac{3}{7}\mathbf{j}+\frac{6}{7}\mathbf{k}$ (M1).
4. Check: $\left(\frac{2}{7}\right)^2+\left(\frac{3}{7}\right)^2+\left(\frac{6}{7}\right)^2=\frac{4+9+36}{49}=1$, so the length is indeed $1$ (A1).

### Example 3 (4 marks)

The points $A$ and $B$ have coordinates $A=(1,2,3)$ and $B=(4,-1,5)$. Find the vector $\overrightarrow{AB}$ and its magnitude.

**Solution:**
1. "End minus start": $\overrightarrow{AB}=\mathbf{b}-\mathbf{a}=(4-1)\mathbf{i}+(-1-2)\mathbf{j}+(5-3)\mathbf{k}$ (M1).
2. $=3\mathbf{i}-3\mathbf{j}+2\mathbf{k}$ (A1).
3. $\lvert\overrightarrow{AB}\rvert=\sqrt{3^2+(-3)^2+2^2}=\sqrt{9+9+4}=\sqrt{22}$ (M1).
4. $=4.69$ to 3 s.f. (A1).

### Example 4 (3 marks)

The vectors $\mathbf{u}=(x+3)\mathbf{i}+4\mathbf{j}$ and $\mathbf{v}=2\mathbf{i}+(y-1)\mathbf{j}$ are equal. Find $x$ and $y$.

**Solution:**
1. Equal vectors have equal components: $x+3=2$ and $y-1=4$ (M1).
2. Solve: $x=-1$ and $y=5$ (A1).
3. Check: $\mathbf{u}=2\mathbf{i}+4\mathbf{j}$ and $\mathbf{v}=2\mathbf{i}+4\mathbf{j}$, so both have the same magnitude and direction (A1).

## Exam technique and mark-scheme wording

- Write vectors with a clear letter, such as $\mathbf{a}$, and keep $\mathbf{i},\mathbf{j},\mathbf{k}$ together: "$2\mathbf{i}-3\mathbf{j}+6\mathbf{k}$" not "$2\mathbf{i}+6\mathbf{k}-3\mathbf{j}$" mixed into a sum.
- The magnitude mark is usually M1 for squaring and adding (including all three components in 3D) and A1 for the square root or the value. Missing the $z$ component loses the A1.
- If a question says "give an exact answer", leave it as a surd such as $\sqrt{22}$; if it says "to 3 significant figures", give $4.69$ after the surd.
- For "find the unit vector", write the intermediate magnitude and then divide each component. An answer such as $\frac{1}{7}(2\mathbf{i}-3\mathbf{j}+6\mathbf{k})$ is allowed.
- For $\overrightarrow{AB}$, use "end minus start". Writing $\mathbf{a}-\mathbf{b}$ instead gives the opposite vector and loses marks unless the question asks for $\overrightarrow{BA}$.
- A column vector answer is acceptable wherever component form is acceptable. Do not mix the two forms in the same equation.
- When a vector describes a real quantity, finish with the units: a displacement in metres, a velocity in m s$^{-1}$, a force in newtons. AO2 marks come from clear notation and a labelled diagram where one is asked for.

## Common examiner mistakes

1. Adding an $\mathbf{i}$ component to a $\mathbf{j}$ component. Correct: add only matching components; $2\mathbf{i}+3\mathbf{j}$ cannot be simplified.
2. Forgetting the $z$ component in a 3D magnitude. Correct: $\sqrt{x^2+y^2+z^2}$ uses all three squares.
3. Computing $\overrightarrow{AB}$ as $\mathbf{a}-\mathbf{b}$. Correct: end minus start, $\mathbf{b}-\mathbf{a}$.
4. Leaving a magnitude negative, or writing $\sqrt{x^2+y^2+z^2}=-r$. Correct: a magnitude is the positive square root.
5. Dividing only one component by the magnitude when finding a unit vector. Correct: divide every component by $\lvert\mathbf{a}\rvert$.
6. Treating a vector as a scalar when asked for its magnitude. Correct: the vector is the list of components; the magnitude is a single positive number.
7. Writing a column vector with commas or brackets as a coordinate, such as $(3,-2)$ for $\binom{3}{-2}$. Correct: use a column or $\mathbf{i},\mathbf{j}$ form for a vector, and reserve coordinates for points.
8. Calling $\mathbf{a}$ and $-\mathbf{a}$ equal because the magnitudes match. Correct: they have opposite directions, so they are not equal; $\mathbf{a}\ne-\mathbf{a}$ unless $\mathbf{a}=\mathbf{0}$.

## Self-check quiz

1. State one difference between a scalar and a vector, with one example of each.
2. Write $5\mathbf{i}-12\mathbf{j}$ as a column vector and find its magnitude.
3. Find $\lvert3\mathbf{i}+4\mathbf{j}-12\mathbf{k}\rvert$.
4. The points $A(1,4)$ and $B(6,-2)$ are given. Find $\overrightarrow{AB}$ as a column vector and its magnitude to 3 significant figures.
5. Find the unit vector in the direction of $3\mathbf{i}+4\mathbf{j}$.
6. A vector has magnitude $10$ and is parallel to $3\mathbf{i}+4\mathbf{j}$. Find the two possible vectors.
7. The vectors $\mathbf{p}=2\mathbf{i}+y\mathbf{j}-5\mathbf{k}$ and $\mathbf{q}=x\mathbf{i}+3\mathbf{j}+z\mathbf{k}$ are equal. Find $x$, $y$ and $z$.
8. The vectors $\mathbf{a}=\binom{2}{-4}$ and $\mathbf{b}=\binom{-3}{6}$ are given. Show that they are parallel and state the scalar that multiplies $\mathbf{a}$ to give $\mathbf{b}$.

```youtube
id: iobbAP7-zvE
title: A-Level Maths: J1-01 [Vectors: What is a Vector?]
channel: TLMaths
```

```youtube
id: n-8x9wbCJj4
title: A-Level Maths: J1-05 Vectors: Introducing 3D Vectors
channel: TLMaths
```

## Self-check answers

1. A scalar has size only (for example mass) and a vector has size and direction (for example a displacement) (1 mark).
2. $\binom{5}{-12}$; magnitude $\sqrt{25+144}=\sqrt{169}=13$ (2 marks).
3. $\sqrt{9+16+144}=\sqrt{169}=13$ (1 mark).
4. $\overrightarrow{AB}=\binom{6-1}{-2-4}=\binom{5}{-6}$; magnitude $\sqrt{25+36}=\sqrt{61}=7.81$ to 3 s.f. (2 marks).
5. Magnitude $\sqrt{9+16}=5$, so the unit vector is $\frac{3}{5}\mathbf{i}+\frac{4}{5}\mathbf{j}$ (2 marks).
6. The unit vector is $\frac{3}{5}\mathbf{i}+\frac{4}{5}\mathbf{j}$. Multiply by $10$: $6\mathbf{i}+8\mathbf{j}$; or by $-10$: $-6\mathbf{i}-8\mathbf{j}$ (2 marks).
7. Matching components: $x=2$, $y=3$, $z=-5$ (2 marks).
8. $\mathbf{b}=-\frac32\mathbf{a}$ because $-\frac32(2)=-3$ and $-\frac32(-4)=6$. One vector is a scalar multiple of the other, so they are parallel (2 marks).
