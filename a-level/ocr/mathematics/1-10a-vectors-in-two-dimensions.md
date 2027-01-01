**Specification:** OCR A Level Mathematics A H240 — 1.10a Vectors in two dimensions (Vectors).

## What you need to know

A **vector** is a quantity with both a size (its **magnitude**) and a direction. A **scalar** has size only. "Walk 5 metres" is a scalar instruction (distance); "walk 5 metres east" is a vector instruction (displacement), because it tells you how far and which way. In two dimensions a vector is drawn as an arrow in the $x$–$y$ plane: the arrow's length is the magnitude and the arrow points in the direction.

**Analogy:** a vector is like a delivery instruction "3 streets east and 4 streets north". The order of the two parts does not matter for the total position, and you can treat east and north as two separate tally counters that never interfere with each other. That is exactly how the two components of a vector behave.

### 1. Scalars and vectors

- **Scalars:** distance, speed, mass, time, temperature, energy. They are numbers with units.
- **Vectors:** displacement, velocity, acceleration, force, momentum. They have size, direction and units.
- When you write a vector by hand, underline the letter ($\underline{a}$) or put an arrow over it ($\vec{a}$). In printed maths it is usually bold: $\mathbf{a}$. The magnitude of $\mathbf{a}$ is written $|\mathbf{a}|$, or simply $a$ in handwriting.

### 2. Ways to write a vector in two dimensions

1. **Column vector:** $\mathbf{a}=\binom{x}{y}$. The top number $x$ is the displacement in the $x$-direction (positive to the right); the bottom number $y$ is the displacement in the $y$-direction (positive upwards).
2. **$\mathbf{i}$–$\mathbf{j}$ form:** $\mathbf{a}=x\mathbf{i}+y\mathbf{j}$, where $\mathbf{i}$ is the vector $1$ unit to the right and $\mathbf{j}$ is the vector $1$ unit upwards. So $\mathbf{i}$ and $\mathbf{j}$ are **unit vectors** along the axes.
3. **Geometric form:** an arrow from a start point to an end point. The vector from $A$ to $B$ is written $\overrightarrow{AB}$.

The two forms carry the same information: $\binom{3}{4}=3\mathbf{i}+4\mathbf{j}$ means 3 units right and 4 units up.

### 3. The vector from one point to another

If $A=(x_A,y_A)$ and $B=(x_B,y_B)$, then the vector $\overrightarrow{AB}$ is found in steps:

1. Take the $x$-coordinate of the end point $B$ minus the $x$-coordinate of the start point $A$.
2. Take the $y$-coordinate of the end point $B$ minus the $y$-coordinate of the start point $A$.
3. Write the two results as a column vector:

$$\overrightarrow{AB}=\binom{x_B-x_A}{y_B-y_A}.$$

Think "end minus start". For example, from $A(2,1)$ to $B(5,5)$ the vector is $\binom{5-2}{5-1}=\binom{3}{4}=3\mathbf{i}+4\mathbf{j}$: 3 right and 4 up.

### 4. Equal vectors, negatives and the zero vector

- Two vectors are **equal** if they have the same magnitude and the same direction. In component form, $\binom{x_1}{y_1}=\binom{x_2}{y_2}$ only when $x_1=x_2$ and $y_1=y_2$.
- Position does not matter: the arrow from $(0,0)$ to $(3,4)$ and the arrow from $(1,1)$ to $(4,5)$ are the same vector $\binom{3}{4}$. A vector with no fixed start point is called a **free vector**.
- The **negative** of a vector reverses its direction: $-\binom{x}{y}=\binom{-x}{-y}$. Reversing an arrow from $A$ to $B$ gives $\overrightarrow{BA}=-\overrightarrow{AB}$.
- The **zero vector** $\mathbf{0}=\binom{0}{0}$ has zero magnitude and no direction.

### 5. Equality of components

Because the horizontal and vertical directions are independent, a single vector equation in two dimensions is really two scalar equations:

$$\binom{x_1}{y_1}=\binom{x_2}{y_2} \quad\text{means}\quad x_1=x_2 \text{ and } y_1=y_2.$$

This is the rule you use to find unknown components or unknown constants.

### 6. Using 2-D vectors in context

- A **displacement** vector tells you how far and in which direction an object has moved from its start.
- A **velocity** vector tells you the speed and the direction of motion (for example $3\mathbf{i}+4\mathbf{j}$ m/s means 3 m/s east and 4 m/s north).
- A **force** vector can be written in the same way (for example $8\mathbf{i}-6\mathbf{j}$ N).
- Any vector in the plane can be written as $x\mathbf{i}+y\mathbf{j}$, so all the algebra below (addition, scalars, magnitudes) works in exactly the same way for displacement, velocity and force.

## Key terms

| Term | Meaning |
| --- | --- |
| Scalar | A quantity with magnitude (size) only, such as speed, mass or time |
| Vector | A quantity with both magnitude and direction, such as velocity, displacement or force |
| Magnitude | The size (length) of a vector, written $\lvert\mathbf{a}\rvert$ |
| Column vector | A vector written as $\binom{x}{y}$, giving the $x$ and $y$ components |
| Unit vector | A vector of length 1; $\mathbf{i}$ along the positive $x$-axis and $\mathbf{j}$ along the positive $y$-axis |
| Component | The part of a vector in one direction: $x$ is the $\mathbf{i}$-component and $y$ is the $\mathbf{j}$-component |
| Position vector | The vector from a fixed origin $O$ to a point |
| Displacement | The vector giving how far and in which direction on object has moved from its start |
| Free vector | A vector that can be drawn anywhere without changing its value |
| Zero vector | The vector $\mathbf{0}$ with magnitude 0 and no direction |
| Equal vectors | Vectors with the same magnitude and direction, so the same components |

## Worked examples

### Example 1: writing a vector in two forms and reversing it (2 marks)

$A$ is the point $(1,-2)$ and $B$ is the point $(6,6)$. Write $\overrightarrow{AB}$ and $\overrightarrow{BA}$ as column vectors and in $\mathbf{i}$–$\mathbf{j}$ form.

1. End minus start: $\overrightarrow{AB}=\binom{6-1}{6-(-2)}=\binom{5}{8}$ (M1).
2. So $\overrightarrow{AB}=5\mathbf{i}+8\mathbf{j}$; reversing gives $\overrightarrow{BA}=-\binom{5}{8}=\binom{-5}{-8}=-5\mathbf{i}-8\mathbf{j}$ (A1).

### Example 2: equal vectors — finding an unknown (2 marks)

Given $\binom{x+1}{7}=\binom{4}{y-2}$, find $x$ and $y$.

1. Compare the top components: $x+1=4$, so $x=3$ (M1).
2. Compare the bottom components: $7=y-2$, so $y=9$ (A1).

### Example 3: finding a coordinate from a vector (3 marks)

The point $A$ is $(3,5)$ and $\overrightarrow{AB}=\binom{-2}{7}$. Find the coordinates of $B$.

1. In coordinates, $\overrightarrow{AB}=(x_B-3)\mathbf{i}+(y_B-5)\mathbf{j}$ (M1).
2. $x_B-3=-2$, so $x_B=1$ (M1).
3. $y_B-5=7$, so $y_B=12$. Therefore $B=(1,12)$ (A1).

### Example 4: a velocity vector in context (2 marks)

A drone has velocity $\mathbf{v}=6\mathbf{i}-8\mathbf{j}$ m/s. State its velocity in words and its speed.

1. The drone moves 6 m/s east and 8 m/s south (1 mark).
2. Its speed is the magnitude: $\sqrt{6^2+(-8)^2}=\sqrt{100}=10$ m/s (1 mark).

## Exam technique and mark-scheme wording

- "Write $\overrightarrow{AB}$ as a column vector" needs the components in the order $x$ on top, $y$ underneath. Do not write it as a row.
- "Find the magnitude" means use $\sqrt{x^2+y^2}$; leave the answer as an exact surd such as $\sqrt{26}$ unless a decimal is asked for.
- "Show that the vector $\overrightarrow{AB}$ is equal to …" needs both components calculated, then a clear concluding statement.
- For questions about a **free vector**, do not subtract the coordinates of a chosen point; a vector given as $3\mathbf{i}+4\mathbf{j}$ already tells you the displacement.
- When a question says "in the direction of $\mathbf{i}$" or "parallel to $\mathbf{i}$", write the vector as a scalar multiple of $\mathbf{i}$.
- In modelled contexts (velocity, force), give the direction as well as the size when asked to "describe" or "interpret": for example "6 m/s east and 8 m/s south".
- Method marks are available for the "end minus start" differences, so write them down before writing the final column vector.

## Common examiner mistakes

1. Writing $\overrightarrow{AB}=\mathbf a-\mathbf b$ (start minus end). Correct: $\overrightarrow{AB}=\mathbf b-\mathbf a$, end minus start.
2. Adding magnitudes to add vectors: saying $\binom{3}{4}$ has magnitude $3+4=7$. Correct: it is $\sqrt{3^2+4^2}=5$.
3. Treating a column vector as a point: writing the "point $\binom{3}{4}$" when you mean a displacement. Correct: call it the vector $\binom{3}{4}$ and give coordinates as $(3,4)$.
4. Mixing up the order: writing the $y$-component on top. Correct: the top entry is the $x$-component and the bottom entry is the $y$-component.
5. Forgetting the minus sign when a vector points left or down: writing $\binom{5}{3}$ for a displacement 5 right and 3 down. Correct: $\binom{5}{-3}$.
6. Saying two vectors are equal when they are the same length but point in different directions. Correct: equal vectors need the same magnitude *and* the same direction (the same components).
7. Writing $\mathbf{i}$ and $\mathbf{j}$ separate from the numbers in a coordinate answer, for example "$3\mathbf{i}+4\mathbf{j}$" when the question asks for the point. Correct: $(3,4)$ for the point, $3\mathbf{i}+4\mathbf{j}$ for the vector.
8. Leaving a vector in two forms at once, such as $\binom{3}{4}=3\mathbf{i}+4\mathbf{j}$ written as "$3\mathbf{i}+4\mathbf{j}\binom{3}{4}$". Correct: write one form, or write them as separate equal expressions.

## Self-check quiz

1. Write the vector from $A(4,1)$ to $B(1,-3)$ as a column vector and in $\mathbf{i}$–$\mathbf{j}$ form.
2. Find the magnitude of $5\mathbf{i}-12\mathbf{j}$.
3. Given $\binom{2}{a}=\binom{b}{-5}$, find $a$ and $b$.
4. $P=(1,2)$ and $\overrightarrow{PQ}=\binom{4}{-1}$. Find the coordinates of $Q$.
5. State whether $\binom{3}{4}$ and $\binom{6}{8}$ are equal. Explain your answer.
6. A particle moves with velocity $\mathbf{v}=9\mathbf{i}+12\mathbf{j}$ m/s. Find its speed.
7. A free vector is drawn from $(2,2)$ to $(5,6)$. Write the vector in component form.
8. Write $-\left(2\mathbf{i}-5\mathbf{j}\right)$ as a column vector and describe its direction in words.

```youtube
id: iobbAP7-zvE
title: A-Level Maths: J1-01 [Vectors: What is a Vector?]
channel: TLMaths
```

## Self-check answers

1. $\binom{1-4}{-3-1}=\binom{-3}{-4}=-3\mathbf{i}-4\mathbf{j}$ (M1 for differences, A1).
2. $\sqrt{5^2+(-12)^2}=\sqrt{169}=13$ (M1 for squares, A1).
3. $a=-5$ and $b=2$ (1 mark each).
4. $Q=(1+4,\,2-1)=(5,1)$ (M1, A1).
5. Not equal: they have the same direction but different magnitudes (5 and 10). A free vector is equal only when the components are identical (2 marks).
6. $\sqrt{9^2+12^2}=\sqrt{225}=15$ m/s (M1, A1).
7. $(5-2)\mathbf{i}+(6-2)\mathbf{j}=3\mathbf{i}+4\mathbf{j}$, or $\binom{3}{4}$ (M1, A1).
8. $-\left(2\mathbf{i}-5\mathbf{j}\right)=\binom{-2}{5}$, which is 2 units left and 5 units up (2 marks).
