**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G24 Describe translations as 2D vectors · **Tier:** Higher

## What you need to know

A **translation** is a type of transformation. It slides every point of a shape the same distance in the same direction. The shape does not turn, flip or change size.

Think of sliding a book across a desk without lifting or turning it. Every corner of the book moves by the same amount. That "same amount in the same direction" is described by a **vector**.

### Column vectors

A vector is written as a column:

$$\begin{pmatrix} x \\ y \end{pmatrix}$$

- The **top number** tells you how far to move **right** (positive) or **left** (negative).
- The **bottom number** tells you how far to move **up** (positive) or **down** (negative).

So $\begin{pmatrix} 3 \\ -2 \end{pmatrix}$ means "move 3 units right and 2 units down". It does **not** mean the point $(3,-2)$; it is a movement, not a position.

### Applying a translation to coordinates

To translate a point $(x,y)$ by the vector $\begin{pmatrix} p \\ q \end{pmatrix}$, add the vector to the coordinates:

$$(x,y) \to (x+p,\ y+q)$$

**Example.** Translate $A(2,5)$ by $\begin{pmatrix} 4 \\ -3 \end{pmatrix}$.

$$A' = (2+4,\ 5-3) = (6,2)$$

The dash after the letter shows the **image** -- the point after the transformation. The original shape is the **object** and the new shape is the **image**.

### Finding the vector from a point to its image

If a point moves from $P$ to $P'$, the translation vector is the image coordinates minus the object coordinates:

$$\text{vector} = \begin{pmatrix} x\text{-coordinate of image} - x\text{-coordinate of object} \\ y\text{-coordinate of image} - y\text{-coordinate of object} \end{pmatrix}$$

**Example.** A point moves from $A(2,5)$ to $A'(6,2)$.

$$\text{vector} = \begin{pmatrix} 6-2 \\ 2-5 \end{pmatrix} = \begin{pmatrix} 4 \\ -3 \end{pmatrix}$$

### Describing a translation from a diagram

1. Pick one vertex on the object and find the matching vertex on the image.
2. Count how many squares it moves **right or left**. That is the top number (right is positive, left is negative).
3. Count how many squares it moves **up or down**. That is the bottom number (up is positive, down is negative).
4. Write the vector in a bracket with the numbers one above the other.
5. Check that every vertex gives the same vector.

A full description must say **"translation"** and give the vector, for example "translation by the vector $\begin{pmatrix} -2 \\ 5 \end{pmatrix}$".

### Properties that stay the same

Under a translation:

- the shape is the **same size** and the **same shape** (it is congruent to the object);
- the **orientation** stays the same -- the shape is not rotated or reflected;
- every side stays parallel to the matching side of the image;
- the **invariant** property is that the shape keeps its size, shape and orientation (only the position changes).

### Reversing a translation

If a translation moves an object by $\begin{pmatrix} p \\ q \end{pmatrix}$, the translation that takes the image back to the object is $\begin{pmatrix} -p \\ -q \end{pmatrix}$. All the signs change.

### Using vectors to check a translation

A translation vector does not have to describe a single square. For example, $\begin{pmatrix} 0.5 \\ 2 \end{pmatrix}$ would be half a unit right and 2 units up, but at GCSE the values are usually whole numbers or simple fractions. It can also be written in words: "translation 3 units to the right and 2 units down". Both forms mean the same thing, but an exam answer asks for the **vector**.

## Key terms

| Term | Meaning |
| --- | --- |
| Translation | A slide that moves every point the same distance in the same direction |
| Vector | A quantity with size and direction, written as a column at GCSE |
| Column vector | A pair of numbers $\binom{x}{y}$ showing horizontal and vertical movement |
| Object | The original shape before a transformation |
| Image | The shape after the transformation |
| Congruent | Exactly the same shape and size |
| Invariant point | A point that does not move under the transformation |
| Orientation | The direction a shape faces; a translation keeps it the same |
| Horizontal component | The top number of the column vector (left/right) |
| Vertical component | The bottom number of the column vector (up/down) |

## Worked examples

**Worked example 1 (exam style, 2 marks).** Triangle $A$ has vertices $P(1,2)$, $Q(4,2)$ and $R(2,5)$. Triangle $B$ is the image of $A$ under translation by $\begin{pmatrix} 3 \\ -2 \end{pmatrix}$. Find the coordinates of $P'$, $Q'$ and $R'$.

Add the vector to each vertex:

- $P' = (1+3,\ 2-2) = (4,0)$
- $Q' = (4+3,\ 2-2) = (7,0)$
- $R' = (2+3,\ 5-2) = (5,3)$

- **M1** for adding $3$ to each $x$-coordinate and subtracting $2$ from each $y$-coordinate
- **A1** for all three coordinates correct: $P'(4,0)$, $Q'(7,0)$, $R'(5,3)$

**Worked example 2 (exam style, 2 marks).** A point $A(2,5)$ is mapped to $A'(-1,3)$ by a translation. Work out the column vector of the translation.

$$\text{vector} = \begin{pmatrix} -1-2 \\ 3-5 \end{pmatrix} = \begin{pmatrix} -3 \\ -2 \end{pmatrix}$$

- **M1** for subtracting object coordinates from image coordinates
- **A1** for $\begin{pmatrix} -3 \\ -2 \end{pmatrix}$

Check: starting at $(2,5)$, move 3 left and 2 down gives $(-1,3)$. Correct.

**Worked example 3 (exam style, 3 marks).** Shape $A$ is translated to shape $B$. One vertex moves from $(5,4)$ to $(1,9)$. Describe fully the translation.

$1-5 = -4$ (4 left) and $9-4 = 5$ (5 up), so the vector is $\begin{pmatrix} -4 \\ 5 \end{pmatrix}$.

- **B1** for saying "translation" (not rotation, reflection or enlargement)
- **M1** for working out the change in $x$ and the change in $y$
- **A1** for $\begin{pmatrix} -4 \\ 5 \end{pmatrix}$

Full answer: "Translation by the vector $\begin{pmatrix} -4 \\ 5 \end{pmatrix}$."

**Worked example 4 (exam style, 2 marks).** Shape $B$ is the image of shape $A$ after translation by $\begin{pmatrix} -2 \\ 3 \end{pmatrix}$. Vertex $P'$ of shape $B$ is at $(7,1)$. Find the coordinates of the matching vertex $P$ of shape $A$.

Go backwards: subtract the vector, or add the opposite vector.

$$P = (7-(-2),\ 1-3) = (9,\ -2)$$

- **M1** for working backwards (subtracting the vector from the image)
- **A1** for $P(9,-2)$

Check: $(9,-2)$ translated by $\begin{pmatrix} -2 \\ 3 \end{pmatrix}$ gives $(9-2,\ -2+3) = (7,1)$. Correct.

## Exam technique and mark-scheme wording

- **Always name the transformation.** "Describe fully" means give the type plus all the detail. For a translation, the type is "translation" and the detail is the vector. A B1 mark is often given for "translation".
- **Give the vector, not just words.** An answer such as "moves 3 right and 2 down" is usually accepted only if it states the vector. Write $\begin{pmatrix} 3 \\ -2 \end{pmatrix}$ and, to be safe, add "3 units right and 2 units down".
- **Top number first.** The horizontal change is the top number and the vertical change is the bottom number. Never swap them.
- **Signs matter.** Right and up are positive; left and down are negative. A vector with a negative top number means left.
- **Use coordinates carefully.** When you read a vector from a grid, count from the object to the image, not the other way round. If the arrow points from the image to the object you get the opposite vector.
- **Working backwards.** If you know the image and the vector, subtract the vector (or add its negative) to find the object. A common exam step asks for the object coordinates.
- **Show the subtraction.** Writing $\text{vector} = \begin{pmatrix} \text{image }x - \text{object }x \\ \text{image }y - \text{object }y \end{pmatrix}$ earns the method mark.
- **Command words.** "Work out" or "Find" wants a numerical answer. "Describe fully" wants the name and the vector. "State" wants a short answer with little working.
- **Invariant points.** A translation normally has no invariant points because every point moves; do not claim a point stays fixed unless the vector is $\binom{0}{0}$.

## Common examiner mistakes

- **Swapping the components.** Writing $\binom{-2}{3}$ when the shape moved 3 right and 2 up. **Correct:** top = horizontal, bottom = vertical.
- **Using the wrong sign.** Writing $\binom{3}{2}$ when the point moved 3 right and 2 down. **Correct:** down is negative, so $\binom{3}{-2}$.
- **Moving the wrong way.** Counting from image to object instead of object to image. **Correct:** read the vector from the object to the image; if you go backwards, change both signs.
- **Forgetting the word "translation".** Writing only the vector in a "describe fully" question. **Correct:** write "translation by the vector ...".
- **Calling it a slide or a move.** These words alone are not a full description. **Correct:** use the mathematical word "translation" and give the vector.
- **Translating only one vertex.** Applying the vector to one point and leaving the others. **Correct:** add the vector to every vertex of the shape.
- **Rounding or using coordinates instead of movement.** Writing $(3,-2)$ as if it were a point, when it is a vector. **Correct:** keep it as a column vector and use brackets.
- **Thinking the shape turns.** Assuming a translation changes the orientation. **Correct:** a translation keeps every side parallel and the shape faces the same way.
- **Forgetting to subtract for the original shape.** Adding the vector when working backwards from the image. **Correct:** image minus vector gives the object.

## Self-check quiz

1. Translate the point $A(2,1)$ by the vector $\begin{pmatrix} 4 \\ 3 \end{pmatrix}$. Write the coordinates of $A'$.
2. Translate the point $B(5,-2)$ by the vector $\begin{pmatrix} -3 \\ 4 \end{pmatrix}$. Write the coordinates of $B'$.
3. A point $P(4,7)$ moves to $P'(1,2)$. Write the column vector of the translation.
4. Shape $A$ moves to shape $B$ under translation by $\begin{pmatrix} -2 \\ 5 \end{pmatrix}$. A vertex of $A$ is $(-1,3)$. Find the matching vertex of $B$.
5. The image of $Q(3,0)$ after a translation is $Q'(8,-4)$. Write the column vector of the translation.
6. A shape is translated by $\begin{pmatrix} 0 \\ -6 \end{pmatrix}$. Describe this translation in words.
7. Shape $B$ is the image of shape $A$ after a translation of $\begin{pmatrix} 2 \\ -3 \end{pmatrix}$. A vertex of $B$ is at $(4,2)$. Find the matching vertex of $A$.
8. Describe fully the translation that maps the point $(6,3)$ to $(2,8)$.

```youtube
id: -jk7Me1agWQ
title: Translation
channel: Maths Genie
```

## Self-check answers

1. $A' = (2+4,\ 1+3) = (6,4)$ — M1 add the vector, A1 coordinates.
2. $B' = (5-3,\ -2+4) = (2,2)$ — M1 add the vector, A1 coordinates.
3. $\begin{pmatrix} 1-4 \\ 2-7 \end{pmatrix} = \begin{pmatrix} -3 \\ -5 \end{pmatrix}$ — M1 image minus object, A1 vector.
4. $(-1-2,\ 3+5) = (-3,8)$ — M1 add the vector, A1 coordinates.
5. $\begin{pmatrix} 8-3 \\ -4-0 \end{pmatrix} = \begin{pmatrix} 5 \\ -4 \end{pmatrix}$ — M1 image minus object, A1 vector.
6. Translation 6 units down (the horizontal change is 0) — B1 for "6 down" with the direction correct.
7. Go backwards: $(4-2,\ 2-(-3)) = (2,5)$ — M1 subtract the vector, A1 coordinates.
8. Translation by the vector $\begin{pmatrix} -4 \\ 5 \end{pmatrix}$ — B1 "translation", M1 $4$ left and $5$ up, A1 vector.
