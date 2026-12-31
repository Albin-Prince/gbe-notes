**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** G24 Translations as 2D vectors · **Tier:** Foundation

## What you need to know

A **translation** moves a shape from one place to another without turning it, flipping it or changing its size. Every point on the shape moves the **same distance** in the **same direction**. Think of sliding a book across a desk: the book keeps facing the same way, it just ends up somewhere else.

We describe a translation with a **column vector**. A column vector looks like a small stack of two numbers inside brackets:

$$\begin{pmatrix} x \\ y \end{pmatrix}$$

- The **top number** ($x$) tells you how far to move **across** (horizontally). Positive means **right**, negative means **left**.
- The **bottom number** ($y$) tells you how far to move **up or down** (vertically). Positive means **up**, negative means **down**.

Think of it like directions on a treasure map: "3 steps right, 2 steps up" is the vector $\begin{pmatrix} 3 \\ 2 \end{pmatrix}$. A vector is written as a column, never as a row, and the two numbers are not a fraction.

### Reading a column vector

| Vector | Meaning in words |
| --- | --- |
| $\begin{pmatrix} 3 \\ 2 \end{pmatrix}$ | 3 units right, 2 units up |
| $\begin{pmatrix} -4 \\ 1 \end{pmatrix}$ | 4 units left, 1 unit up |
| $\begin{pmatrix} 2 \\ -5 \end{pmatrix}$ | 2 units right, 5 units down |
| $\begin{pmatrix} -1 \\ -3 \end{pmatrix}$ | 1 unit left, 3 units down |
| $\begin{pmatrix} 0 \\ 4 \end{pmatrix}$ | no horizontal movement, 4 units up |

### Translating a shape

To translate a shape by a column vector, move **every vertex** by that vector and join the new points in the same order.

**Example.** Translate triangle $A$ with vertices $(1,1)$, $(4,1)$ and $(1,3)$ by $\begin{pmatrix} 2 \\ -1 \end{pmatrix}$.

Add $2$ to each $x$-coordinate and subtract $1$ from each $y$-coordinate:

- $(1,1) \to (1+2,\ 1-1) = (3,0)$
- $(4,1) \to (4+2,\ 1-1) = (6,0)$
- $(1,3) \to (1+2,\ 3-1) = (3,2)$

The new triangle has the same shape, the same size and the same orientation. Only its position has changed.

### Finding the vector from a shape to its image

If a shape moves from point $A$ to point $B$, the translation vector is

$$\overrightarrow{AB} = \begin{pmatrix} \text{change in } x \\ \text{change in } y \end{pmatrix} = \begin{pmatrix} x_B - x_A \\ y_B - y_A \end{pmatrix}.$$

**Example.** A point moves from $(2,5)$ to $(7,1)$. The vector is

$$\begin{pmatrix} 7-2 \\ 1-5 \end{pmatrix} = \begin{pmatrix} 5 \\ -4 \end{pmatrix},$$

which means 5 units right and 4 units down.

### The reverse translation

Going back the other way uses the **same numbers with the opposite signs**. If $A \to B$ is $\begin{pmatrix} 5 \\ -4 \end{pmatrix}$, then $B \to A$ is $\begin{pmatrix} -5 \\ 4 \end{pmatrix}$. This is because you undo each movement: right becomes left and down becomes up.

### Describing a translation from a diagram

1. Pick **one** corresponding pair of points (a vertex on the original shape and the matching vertex on the image).
2. Count the horizontal movement: right is positive, left is negative.
3. Count the vertical movement: up is positive, down is negative.
4. Write the two numbers as a column vector.

Check your answer on a second pair of points. For a translation, every pair gives the same vector. If it does not, the shapes are not a translation of each other.

### Stating the translation completely

A full description of a translation needs the **column vector**. Saying "it moved to the right" is not enough. "Translate by $\begin{pmatrix} 3 \\ -2 \end{pmatrix}$" is complete: it gives both the distance and the direction.

## Key terms

| Term | Meaning |
| --- | --- |
| Translation | A slide of a shape that keeps its size and orientation the same |
| Column vector | A pair of numbers written one above the other inside brackets, $\begin{pmatrix} x \\ y \end{pmatrix}$ |
| Vector | A quantity with size and direction; here, a movement |
| Image | The new shape after a transformation |
| Object | The original shape before a transformation |
| Vertex | A corner point of a shape |
| Horizontal component | The top number of a column vector: right is positive, left is negative |
| Vertical component | The bottom number of a column vector: up is positive, down is negative |
| Congruent | Same shape and same size |
| Corresponding points | Matching points on the object and the image |

## Worked examples

**Worked example 1 (2 marks).** Translate the point $P(4, 2)$ by the vector $\begin{pmatrix} -3 \\ 5 \end{pmatrix}$.

- The top number is $-3$, so move 3 units left: $x = 4 - 3 = 1$ (M1).
- The bottom number is $+5$, so move 5 units up: $y = 2 + 5 = 7$ (A1).
- The image of $P$ is $\mathbf{(1, 7)}$.

**Worked example 2 (2 marks).** A shape has a vertex at $A(1, 6)$. After a translation the matching vertex is at $A'(5, 2)$. Write down the column vector for the translation.

- Change in $x$: $5 - 1 = 4$ (M1). Change in $y$: $2 - 6 = -4$.
- The vector is $\mathbf{\begin{pmatrix} 4 \\ -4 \end{pmatrix}}$ (A1), which means 4 right and 4 down.

**Worked example 3 (3 marks).** Triangle $T$ has vertices $(2,2)$, $(5,2)$ and $(2,4)$. It is translated by $\begin{pmatrix} 3 \\ 1 \end{pmatrix}$ to give triangle $T'$. Write down the coordinates of the vertices of $T'$.

- $(2,2) \to (2+3,\ 2+1) = (5,3)$ (M1).
- $(5,2) \to (5+3,\ 2+1) = (8,3)$.
- $(2,4) \to (2+3,\ 4+1) = (5,5)$ (A1 for all three correct).
- $T'$ has vertices $\mathbf{(5,3)}$, $\mathbf{(8,3)}$ and $\mathbf{(5,5)}$ (A1 for the shape named or sketched correctly).

**Worked example 4 (2 marks).** Describe fully the translation that maps shape $A$ onto shape $B$, when a vertex of $A$ at $(3, 4)$ maps to a vertex of $B$ at $(3, 1)$.

- Horizontally: $3 - 3 = 0$. Vertically: $1 - 4 = -3$ (M1).
- Translation by $\mathbf{\begin{pmatrix} 0 \\ -3 \end{pmatrix}}$ (A1), which is 3 units down. Check another vertex to confirm.

## Exam technique and mark-scheme wording

- **Use the words "translation by".** For a full description, write "translation by $\begin{pmatrix} 3 \\ -2 \end{pmatrix}$". A vector alone may be accepted, but the phrase keeps the meaning clear.
- **Column, not row.** Always write the vector as two numbers stacked vertically, with clear brackets. Do not write it like a fraction or as $(3, -2)$ when the question asks for a column vector.
- **Signs matter.** Right and up are positive; left and down are negative. A missing minus sign loses the accuracy mark.
- **Move every vertex.** When drawing a translated shape, count from each corner, not just one. All corners must move by the same vector.
- **Check with a second point.** If two pairs of corresponding points give different column vectors, you have misread the transformation or mis-counted.
- **Do not turn the shape.** A translation never rotates or reflects the shape. If the image is a mirror image or turned, it is not a translation.
- **Typical mark tariff.** "Translate the shape by ..." is usually 2 or 3 marks (method for moving the points, accuracy for the image). Finding a vector from a diagram is usually 1 or 2 marks.
- **You may be asked for the vector in its simplest form.** Keep the numbers as whole units on the grid. If a question asks for a vector that maps $B$ back to $A$, reverse both signs.

## Common examiner mistakes

- **Writing the vector the wrong way up.** The top number is always horizontal and the bottom number is always vertical. Swapping them moves the shape to the wrong place.
- **Dropping negative signs.** $-3$ in the top of the vector means 3 left, not 3 right.
- **Writing a row instead of a column.** Write $\begin{pmatrix} 4 \\ -4 \end{pmatrix}$, not $(4, -4)$ or $4 \choose -4$ in normal text.
- **Turning or flipping the shape.** A translation only slides the shape. The image must be the same way up.
- **Moving only one corner.** Every vertex must move by the same vector.
- **Describing the direction only.** "3 to the right and 2 down" should also be given as the column vector when the question asks for a vector.
- **Forgetting a zero component.** A movement straight down is $\begin{pmatrix} 0 \\ -3 \end{pmatrix}$, not just $-3$.
- **Subtracting in the wrong order.** To find the vector from $A$ to $B$, use $B$ minus $A$, not $A$ minus $B$.

## Self-check quiz

1. Write in words what the translation vector $\begin{pmatrix} 5 \\ -2 \end{pmatrix}$ means.
2. Translate the point $(3, 7)$ by $\begin{pmatrix} -2 \\ 4 \end{pmatrix}$.
3. Write the column vector for a translation of 4 units left and 1 unit up.
4. A point moves from $(2, 1)$ to $(6, 5)$. Write down the translation vector.
5. A shape is translated by $\begin{pmatrix} 3 \\ -1 \end{pmatrix}$. What translation maps the image back to the original shape?
6. Triangle $A$ has vertices $(1,1)$, $(4,1)$ and $(1,2)$. Translate $A$ by $\begin{pmatrix} 2 \\ 3 \end{pmatrix}$ and write the vertices of the image.
7. A shape moves 2 units right and 0 units up. Write the translation vector.

```youtube
id: iSzIrrydyLM
title: Translations - GCSE Maths
channel: 1st Class Maths
```

## Self-check answers

1. 5 units right and 2 units down. (1 mark)
2. $(3-2,\ 7+4) = \mathbf{(1, 11)}$. (1 mark)
3. $\mathbf{\begin{pmatrix} -4 \\ 1 \end{pmatrix}}$. (1 mark)
4. $\begin{pmatrix} 6-2 \\ 5-1 \end{pmatrix} = \mathbf{\begin{pmatrix} 4 \\ 4 \end{pmatrix}}$. (1 mark for method, 1 mark for answer)
5. $\mathbf{\begin{pmatrix} -3 \\ 1 \end{pmatrix}}$ (the same numbers with opposite signs). (1 mark)
6. $(1+2, 1+3)=(3,4)$; $(4+2, 1+3)=(6,4)$; $(1+2, 2+3)=(3,5)$. Image vertices: $\mathbf{(3,4)}$, $\mathbf{(6,4)}$, $\mathbf{(3,5)}$. (2 marks)
7. $\mathbf{\begin{pmatrix} 2 \\ 0 \end{pmatrix}}$. (1 mark)
