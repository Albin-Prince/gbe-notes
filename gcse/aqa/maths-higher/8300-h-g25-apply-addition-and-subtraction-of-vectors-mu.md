**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G25 Vector addition, subtraction, scalar multiplication and vector proofs · **Tier:** Higher

## What you need to know

A **vector** is a quantity that has both a **size** (magnitude) and a **direction**. A force of 5 N to the right is a vector. A temperature of 20 °C is not, because it has no direction.

A vector is drawn as an **arrow**. The length of the arrow shows the size and the arrowhead shows the direction. On a grid we can also write a vector as a **column vector**:

$$\begin{pmatrix} x \\ y \end{pmatrix}$$

The **top number** tells you how far to move right (x direction). The **bottom number** tells you how far to move up (y direction). Moving left is a negative top number. Moving down is a negative bottom number.

For example, $\begin{pmatrix} 4 \\ -3 \end{pmatrix}$ means **4 right and 3 down**.

> **Watch out:** a column vector looks like a coordinate, but it is not a point. $\begin{pmatrix} 3 \\ 2 \end{pmatrix}$ as a vector means "3 right, 2 up" — a movement, not a place.

### Adding and subtracting vectors

To add column vectors, add the top numbers and add the bottom numbers separately:

$$\begin{pmatrix} 3 \\ 2 \end{pmatrix} + \begin{pmatrix} 1 \\ -4 \end{pmatrix} = \begin{pmatrix} 4 \\ -2 \end{pmatrix}$$

To subtract, subtract in the same way:

$$\begin{pmatrix} 3 \\ 2 \end{pmatrix} - \begin{pmatrix} 1 \\ -4 \end{pmatrix} = \begin{pmatrix} 2 \\ 6 \end{pmatrix}$$

On a diagram, addition is the **tip-to-tail** rule. If you walk along the first arrow and then along the second arrow, the arrow from start to finish is the sum (the **resultant**). Subtraction is the same as adding the negative: $a - b = a + (-b)$, where $-b$ is the same arrow as $b$ but pointing the opposite way.

The **triangle law** says: if you go from A to B and then B to C, the total journey from A to C is the vector $AB + BC = AC$.

### Multiplying a vector by a scalar

A **scalar** is just an ordinary number. To multiply a vector by a scalar, multiply **both** components by that number:

$$3\begin{pmatrix} 2 \\ -1 \end{pmatrix} = \begin{pmatrix} 6 \\ -3 \end{pmatrix}$$

- The size of the vector is multiplied by the scalar.
- A positive scalar keeps the direction the same.
- A negative scalar reverses the direction (the arrow points the other way).
- $-\begin{pmatrix} 2 \\ 5 \end{pmatrix} = \begin{pmatrix} -2 \\ -5 \end{pmatrix}$.

Two vectors are **parallel** if one is a scalar multiple of the other. For example, $\begin{pmatrix} 2 \\ 3 \end{pmatrix}$ and $\begin{pmatrix} 6 \\ 9 \end{pmatrix}$ are parallel because $6,9$ is 3 times $2,3$.

### Using vectors in geometry

If $A$ has position vector $a$ from origin $O$ and $B$ has position vector $b$, then the vector from A to B is

$$\vec{AB} = b - a$$

(always "end minus start"). The vector from B to A is the negative: $\vec{BA} = a - b$.

Useful geometry results using vectors:

| Fact | Vector form |
| --- | --- |
| Midpoint of AB | $\vec{OM} = \frac{a + b}{2}$ |
| Point P divides AB in ratio $m:n$ | $\vec{OP} = \frac{n\,a + m\,b}{m+n}$ |
| Parallel lines | One direction vector is a multiple of the other |
| Same length and direction | Vectors are equal |
| Collinear points | The vectors between them are multiples and they share a point |

**Proving points are collinear.** Points on the same straight line are collinear. To prove A, B and C are collinear:

1. Find one vector between two of the points, for example $\vec{AB}$.
2. Find another vector between a shared pair, for example $\vec{BC}$.
3. Show that one is a scalar multiple of the other, so the lines are parallel.
4. State that they **share point B**, so the points lie on the same straight line.

The shared point is essential. Two parallel vectors alone could be on different lines.

**Proving a shape is a parallelogram.** A parallelogram has one pair of sides equal and parallel. Show that $\vec{AB} = \vec{DC}$ (equal vectors, so the sides are equal in length and parallel), and the shape is a parallelogram.

## Key terms

| Term | Meaning |
| --- | --- |
| Vector | A quantity with size and direction, drawn as an arrow |
| Column vector | A vector written as $\begin{pmatrix} x \\ y \end{pmatrix}$: $x$ right, $y$ up |
| Magnitude | The size (length) of a vector |
| Scalar | An ordinary number that scales a vector |
| Resultant | The single vector that has the same effect as two or more vectors combined |
| Position vector | The vector from the origin O to a point |
| Parallel vectors | Vectors where one is a scalar multiple of the other |
| Collinear points | Points that lie on the same straight line |
| Negative vector | A vector the same length but pointing the opposite way |
| Triangle law | $\vec{AB} + \vec{BC} = \vec{AC}$ |

## Worked examples

**Worked example 1 (column vectors).** Let $a = \begin{pmatrix} 3 \\ -2 \end{pmatrix}$ and $b = \begin{pmatrix} -1 \\ 5 \end{pmatrix}$. Work out $2a - 3b$.

1. Find $2a$: $2\begin{pmatrix} 3 \\ -2 \end{pmatrix} = \begin{pmatrix} 6 \\ -4 \end{pmatrix}$. (M1 for multiplying both components)
2. Find $3b$: $3\begin{pmatrix} -1 \\ 5 \end{pmatrix} = \begin{pmatrix} -3 \\ 15 \end{pmatrix}$. (M1)
3. Subtract component by component: $\begin{pmatrix} 6 \\ -4 \end{pmatrix} - \begin{pmatrix} -3 \\ 15 \end{pmatrix} = \begin{pmatrix} 6 - (-3) \\ -4 - 15 \end{pmatrix} = \begin{pmatrix} 9 \\ -19 \end{pmatrix}$. (A1)

**Worked example 2 (geometry with a midpoint).** $OAB$ is a triangle. $\vec{OA} = a$ and $\vec{OB} = b$. Point $M$ is the midpoint of $OA$, and point $N$ is the midpoint of $AB$. Find $\vec{MN}$ in terms of $a$ and $b$, and say what this tells you about $MN$ and $OB$.

1. $\vec{OM} = \frac{1}{2}a$ (M is the midpoint of OA).
2. $\vec{ON} = \vec{OA} + \vec{AN} = a + \frac{1}{2}(b - a) = \frac{1}{2}a + \frac{1}{2}b$. (M1 for $\vec{AN}$)
3. $\vec{MN} = \vec{ON} - \vec{OM} = \left(\frac{1}{2}a + \frac{1}{2}b\right) - \frac{1}{2}a = \frac{1}{2}b$. (A1)
4. $\vec{OB} = b$, so $\vec{MN} = \frac{1}{2}\vec{OB}$. So $MN$ is parallel to $OB$ and half its length.

**Worked example 3 (vector proof — collinear points).** In a triangle, $\vec{OP} = a + b$, $\vec{OQ} = 2a + 2b$ and $\vec{OR} = 3a + 3b$. Prove that P, Q and R lie on the same straight line.

1. $\vec{PQ} = \vec{OQ} - \vec{OP} = (2a + 2b) - (a + b) = a + b$. (M1 for end minus start)
2. $\vec{QR} = \vec{OR} - \vec{OQ} = (3a + 3b) - (2a + 2b) = a + b$. (M1)
3. $\vec{PQ} = \vec{QR}$, so the vectors are parallel (in fact equal).
4. P, Q and R are collinear because the lines share point Q. (A1)

**Worked example 4 (parallelogram proof).** ABCD is a quadrilateral. $\vec{AB} = 2a + b$ and $\vec{DC} = 2a + b$. Prove that ABCD is a parallelogram.

1. $\vec{AB} = \vec{DC}$, so side AB is equal in length and parallel to side DC. (M1)
2. One pair of opposite sides is equal and parallel, so ABCD is a parallelogram. (A1)

## Exam technique and mark-scheme wording

- Column vector arithmetic is usually worth 2–3 marks: M1 for correct scalar multiplication or correct set-up, A1 for the final column vector.
- Always write the final answer as a **column vector** in the form $\begin{pmatrix} x \\ y \end{pmatrix}$. Do not leave it as $6 \text{ top}, -4 \text{ bottom}$ or as a coordinate pair with a comma.
- For geometry questions, write vector expressions in terms of the letters given (for example $a$ and $b$). Do not substitute numbers unless the question gives them.
- $\vec{AB}$ always means **end minus start**: $b - a$. Getting the order the wrong way gives the negative vector and loses the accuracy mark.
- For "show that" vector proofs, every line must follow on. AQA mark schemes usually give M1 for finding one correct vector expression and A1 for completing the proof with the key conclusion.
- For collinear proofs, you must state both "parallel" (the scalar multiple) and that the points **share a point**. Without the shared point you can lose the final mark.
- For "prove the shape is a parallelogram", show the vectors are **equal** (same length and same direction), not just parallel.
- A negative scalar multiple still means the vectors are parallel. If the question asks whether they point the same way, a negative scalar means opposite directions.
- Common command words: "Write as a column vector", "Work out", "Express in terms of $a$ and $b$", "Show that", "Prove that".

## Common examiner mistakes

- **Multiplying only one component by a scalar.** $3\begin{pmatrix} 2 \\ -1 \end{pmatrix}$ is $\begin{pmatrix} 6 \\ -3 \end{pmatrix}$, not $\begin{pmatrix} 6 \\ -1 \end{pmatrix}$. Multiply top and bottom.
- **Sign errors when subtracting.** Subtracting a negative top number adds: $6 - (-3) = 9$. Write the subtraction in brackets first.
- **Using start minus end.** $\vec{AB} = b - a$, not $a - b$.
- **Treating a column vector as a coordinate.** $\begin{pmatrix} 3 \\ 2 \end{pmatrix}$ as a vector is a movement, not the point $(3, 2)$.
- **Forgetting the shared point in a collinear proof.** State "they share point Q, so the points are collinear".
- **Saying vectors are equal when they are only parallel.** $\begin{pmatrix} 2 \\ 4 \end{pmatrix}$ and $\begin{pmatrix} 1 \\ 2 \end{pmatrix}$ are parallel but not equal; their lengths differ.
- **Thinking a negative scalar gives a different direction of line.** A negative scalar reverses direction but the line is still parallel.
- **Not simplifying the final vector.** Finish with a single column vector, not an unsimplified expression.

## Self-check quiz

1. Write $3\begin{pmatrix} 4 \\ -2 \end{pmatrix}$ as a column vector.
2. $a = \begin{pmatrix} 2 \\ 5 \end{pmatrix}$ and $b = \begin{pmatrix} -3 \\ 1 \end{pmatrix}$. Work out $a + 2b$.
3. $p = \begin{pmatrix} 4 \\ -1 \end{pmatrix}$ and $q = \begin{pmatrix} 2 \\ 3 \end{pmatrix}$. Work out $p - q$.
4. The vector from A to B is $\begin{pmatrix} 5 \\ -2 \end{pmatrix}$. What is the vector from B to A?
5. $\vec{OA} = a$ and $\vec{OB} = b$. Write $\vec{AB}$ in terms of $a$ and $b$.
6. $M$ is the midpoint of $OA$, where $\vec{OA} = a$. Write $\vec{OM}$.
7. $\vec{PQ} = 2a + 4b$ and $\vec{QR} = a + 2b$. Show that P, Q and R are collinear.
8. $\vec{AB} = 3a + b$ and $\vec{DC} = 3a + b$. What does this tell you about quadrilateral ABCD?

```youtube
id: PxDfkq3FMaw
title: Vectors - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: h02d922Q5wk
title: Column Vectors - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\begin{pmatrix} 12 \\ -6 \end{pmatrix}$ (both components multiplied by 3). (1 mark)
2. $2b = \begin{pmatrix} -6 \\ 2 \end{pmatrix}$, so $a + 2b = \begin{pmatrix} 2 - 6 \\ 5 + 2 \end{pmatrix} = \begin{pmatrix} -4 \\ 7 \end{pmatrix}$. (M1 for $2b$, A1 for answer)
3. $\begin{pmatrix} 4 - 2 \\ -1 - 3 \end{pmatrix} = \begin{pmatrix} 2 \\ -4 \end{pmatrix}$. (1 mark)
4. $\begin{pmatrix} -5 \\ 2 \end{pmatrix}$ (same length, opposite direction). (1 mark)
5. $\vec{AB} = b - a$. (1 mark)
6. $\vec{OM} = \frac{1}{2}a$. (1 mark)
7. $\vec{PQ} = 2a + 4b = 2(a + 2b)$ and $\vec{QR} = a + 2b$, so $\vec{PQ} = 2\vec{QR}$. The vectors are parallel and they share point Q, so P, Q and R are collinear. (M1 for showing a multiple, A1 for "parallel and share Q")
8. AB and DC are equal in length and parallel (equal vectors). One pair of opposite sides is equal and parallel, so ABCD is a parallelogram. (1 mark)
