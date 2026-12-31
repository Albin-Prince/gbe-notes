**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** G25 Vector addition, subtraction and scalar multiplication · **Tier:** Foundation

## What you need to know

A **vector** is a movement. It has a size (how far) and a direction. We can write a vector as a **column vector**, with the horizontal movement on top and the vertical movement underneath:

$$\begin{pmatrix} x \\ y \end{pmatrix}$$

- Top number: movement across. Right is positive, left is negative.
- Bottom number: movement up or down. Up is positive, down is negative.

Once vectors are written as numbers, we can do arithmetic with them just like with coordinates. The two rows are handled separately: top with top, bottom with bottom. Never mix the top of one vector with the bottom of another.

Think of a column vector as an instruction card: "3 steps right, 2 steps up". Adding two vectors means doing one instruction and then the other.

### Adding vectors

To add two vectors, add the top numbers and add the bottom numbers:

$$\begin{pmatrix} 3 \\ 2 \end{pmatrix} + \begin{pmatrix} -1 \\ 4 \end{pmatrix} = \begin{pmatrix} 3 + (-1) \\ 2 + 4 \end{pmatrix} = \begin{pmatrix} 2 \\ 6 \end{pmatrix}.$$

On a grid, this is the **tip-to-tail** rule. Draw the first vector, then start the second vector where the first ends. The vector from the start to the final point is the sum.

The order of adding does not matter: $\mathbf{a} + \mathbf{b} = \mathbf{b} + \mathbf{a}$.

### Subtracting vectors

To subtract, subtract the top numbers and subtract the bottom numbers:

$$\begin{pmatrix} 3 \\ 2 \end{pmatrix} - \begin{pmatrix} -1 \\ 4 \end{pmatrix} = \begin{pmatrix} 3 - (-1) \\ 2 - 4 \end{pmatrix} = \begin{pmatrix} 4 \\ -2 \end{pmatrix}.$$

Take care with double signs: $3 - (-1) = 3 + 1 = 4$.

Subtracting $\mathbf{b}$ is the same as adding $-\mathbf{b}$, where $-\mathbf{b}$ has both numbers reversed in sign. For example,

$$-\begin{pmatrix} -1 \\ 4 \end{pmatrix} = \begin{pmatrix} 1 \\ -4 \end{pmatrix}.$$

Geometrically, $\mathbf{a} - \mathbf{b}$ is the vector that takes you from the end of $\mathbf{b}$ to the end of $\mathbf{a}$.

### Multiplying by a scalar

A **scalar** is just a number (not a vector). Multiplying a vector by a scalar multiplies **both** numbers:

$$3\begin{pmatrix} 2 \\ -4 \end{pmatrix} = \begin{pmatrix} 3 \times 2 \\ 3 \times (-4) \end{pmatrix} = \begin{pmatrix} 6 \\ -12 \end{pmatrix}.$$

The vector now points in the same direction but is 3 times as long.

- A scalar greater than 1 makes the vector longer.
- A scalar between 0 and 1 makes it shorter.
- A negative scalar reverses the direction (and changes both signs).

For example, $-\frac{1}{2}\begin{pmatrix} 4 \\ 6 \end{pmatrix} = \begin{pmatrix} -2 \\ -3 \end{pmatrix}$.

### Using vectors to find a missing point

If a point $A$ is moved by vector $\mathbf{a}$ to $B$, and $B$ is moved by vector $\mathbf{b}$ to $C$, then the single vector from $A$ to $C$ is $\mathbf{a} + \mathbf{b}$. The total movement is the sum of the separate movements.

**Example.** $P = (2, 3)$. The vector from $P$ to $Q$ is $\begin{pmatrix} 4 \\ -1 \end{pmatrix}$. Then $Q = (2+4,\ 3-1) = (6, 2)$.

### Multiplying out brackets

The same rules work for expressions such as $2\mathbf{a} + 3\mathbf{b}$ where $\mathbf{a}$ and $\mathbf{b}$ are known vectors.

**Example.** Let $\mathbf{a} = \begin{pmatrix} 1 \\ 4 \end{pmatrix}$ and $\mathbf{b} = \begin{pmatrix} -2 \\ 3 \end{pmatrix}$. Find $2\mathbf{a} - \mathbf{b}$.

$$2\mathbf{a} - \mathbf{b} = 2\begin{pmatrix} 1 \\ 4 \end{pmatrix} - \begin{pmatrix} -2 \\ 3 \end{pmatrix} = \begin{pmatrix} 2 \\ 8 \end{pmatrix} + \begin{pmatrix} 2 \\ -3 \end{pmatrix} = \begin{pmatrix} 4 \\ 5 \end{pmatrix}.$$

### Working with diagrams

When a vector is shown as an arrow on a grid, read the column vector by counting squares:

- right and up: positive;
- left and down: negative.

If an arrow points the other way, the vector has both signs reversed: $\overrightarrow{BA} = -\overrightarrow{AB}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Vector | A movement with size and direction |
| Column vector | A pair of numbers $\begin{pmatrix} x \\ y \end{pmatrix}$: $x$ across, $y$ up or down |
| Scalar | A single number used to scale a vector |
| Scalar multiple | The result of multiplying a vector by a scalar |
| Tip-to-tail | Drawing vectors one after another to add them |
| Resultant | The single vector equal to the sum of two or more vectors |
| Negative vector | The same vector with both signs reversed |
| Horizontal component | The top number of a column vector |
| Vertical component | The bottom number of a column vector |
| Magnitude | The length (size) of a vector |

## Worked examples

**Worked example 1 (2 marks).** Work out $\begin{pmatrix} 5 \\ -2 \end{pmatrix} + \begin{pmatrix} -3 \\ 7 \end{pmatrix}$.

- Top numbers: $5 + (-3) = 2$. Bottom numbers: $-2 + 7 = 5$ (M1 for adding corresponding components).
- Answer: $\mathbf{\begin{pmatrix} 2 \\ 5 \end{pmatrix}}$ (A1).

**Worked example 2 (2 marks).** Work out $\begin{pmatrix} 1 \\ 4 \end{pmatrix} - \begin{pmatrix} -2 \\ 5 \end{pmatrix}$.

- Top: $1 - (-2) = 1 + 2 = 3$. Bottom: $4 - 5 = -1$ (M1).
- Answer: $\mathbf{\begin{pmatrix} 3 \\ -1 \end{pmatrix}}$ (A1).

**Worked example 3 (2 marks).** Work out $4\begin{pmatrix} -2 \\ 3 \end{pmatrix}$.

- Multiply each number by 4: $4 \times (-2) = -8$ and $4 \times 3 = 12$ (M1).
- Answer: $\mathbf{\begin{pmatrix} -8 \\ 12 \end{pmatrix}}$ (A1).

**Worked example 4 (3 marks).** Let $\mathbf{a} = \begin{pmatrix} 2 \\ -1 \end{pmatrix}$ and $\mathbf{b} = \begin{pmatrix} -3 \\ 4 \end{pmatrix}$. Work out $3\mathbf{a} + 2\mathbf{b}$.

- $3\mathbf{a} = \begin{pmatrix} 6 \\ -3 \end{pmatrix}$ and $2\mathbf{b} = \begin{pmatrix} -6 \\ 8 \end{pmatrix}$ (M1 for each scalar multiple).
- Add: $\begin{pmatrix} 6 + (-6) \\ -3 + 8 \end{pmatrix} = \begin{pmatrix} 0 \\ 5 \end{pmatrix}$ (M1 for adding).
- Answer: $\mathbf{\begin{pmatrix} 0 \\ 5 \end{pmatrix}}$ (A1).

## Exam technique and mark-scheme wording

- **Keep the rows separate.** Work on the top row, then the bottom row. Writing the two rows in line makes it easy to slip and mix them.
- **Show the intermediate vector.** For $3\mathbf{a} + 2\mathbf{b}$, write down $3\mathbf{a}$ and $2\mathbf{b}$ before adding. This earns method marks even if the final addition slips.
- **Be careful with negative signs.** Subtract a negative by adding: $3 - (-1) = 4$. A missing sign loses accuracy marks.
- **Column vectors are not fractions or coordinates.** Write them stacked inside brackets. Do not write them as $(3, 2)$ when the answer should be a column vector.
- **Scalar multiplication multiplies both entries.** $2\begin{pmatrix} 3 \\ -1 \end{pmatrix} = \begin{pmatrix} 6 \\ -2 \end{pmatrix}$, not $\begin{pmatrix} 6 \\ -1 \end{pmatrix}$.
- **"Work out" questions** need the answer in its simplest form. Give a single column vector.
- **Typical mark tariffs.** Adding or subtracting vectors is usually 1–2 marks. A combined expression like $3\mathbf{a} + 2\mathbf{b}$ is usually 2–3 marks, with method marks for the scalar multiples and the addition.
- **"Show that" or "prove" questions** require every step of working, not just the final vector.
- **Leave answers as exact fractions or integers.** If a scalar is a fraction, for example $\frac{1}{2}$, multiply both numbers by it and simplify.

## Common examiner mistakes

- **Multiplying only one row by the scalar.** Both the top and the bottom must be multiplied.
- **Adding the top of one vector to the bottom of another.** Always add top to top and bottom to bottom.
- **Sign errors when subtracting.** $4 - (-2)$ is $6$, not $2$.
- **Writing a vector as a row or a coordinate.** A column vector has the two numbers stacked vertically.
- **Forgetting a negative scalar reverses the direction.** $-2\begin{pmatrix} 3 \\ 1 \end{pmatrix} = \begin{pmatrix} -6 \\ -2 \end{pmatrix}$.
- **Misreading an arrow's direction.** An arrow pointing left has a negative top number; an arrow pointing down has a negative bottom number.
- **Leaving the answer unsimplified** when a single vector is needed, for example writing two vectors instead of their sum.
- **Mixing up the order of subtraction.** For "the vector from $A$ to $B$", use $B - A$, not $A - B$.

## Self-check quiz

1. Work out $\begin{pmatrix} 4 \\ 3 \end{pmatrix} + \begin{pmatrix} -2 \\ 5 \end{pmatrix}$.
2. Work out $\begin{pmatrix} 3 \\ -1 \end{pmatrix} - \begin{pmatrix} 2 \\ -6 \end{pmatrix}$.
3. Work out $5\begin{pmatrix} -1 \\ 4 \end{pmatrix}$.
4. Let $\mathbf{a} = \begin{pmatrix} 3 \\ 2 \end{pmatrix}$ and $\mathbf{b} = \begin{pmatrix} -1 \\ 5 \end{pmatrix}$. Work out $\mathbf{a} + 2\mathbf{b}$.
5. What is the vector $-2\begin{pmatrix} 4 \\ -3 \end{pmatrix}$?
6. The vector from $A$ to $B$ is $\begin{pmatrix} 2 \\ -3 \end{pmatrix}$. What is the vector from $B$ to $A$?
7. A point $P(1, 5)$ is translated by $\begin{pmatrix} 4 \\ -2 \end{pmatrix}$ and then by $\begin{pmatrix} -1 \\ 6 \end{pmatrix}$. Write the single column vector that takes $P$ to its final position.

```youtube
id: xOdkldbusy0
title: Vectors - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\begin{pmatrix} 4+(-2) \\ 3+5 \end{pmatrix} = \mathbf{\begin{pmatrix} 2 \\ 8 \end{pmatrix}}$. (1 mark)
2. $\begin{pmatrix} 3-2 \\ -1-(-6) \end{pmatrix} = \mathbf{\begin{pmatrix} 1 \\ 5 \end{pmatrix}}$. (1 mark)
3. $\mathbf{\begin{pmatrix} -5 \\ 20 \end{pmatrix}}$. (1 mark)
4. $\mathbf{a} + 2\mathbf{b} = \begin{pmatrix} 3 \\ 2 \end{pmatrix} + \begin{pmatrix} -2 \\ 10 \end{pmatrix} = \mathbf{\begin{pmatrix} 1 \\ 12 \end{pmatrix}}$. (2 marks: 1 for $2\mathbf{b}$, 1 for the sum)
5. $\mathbf{\begin{pmatrix} -8 \\ 6 \end{pmatrix}}$. (1 mark)
6. $\mathbf{\begin{pmatrix} -2 \\ 3 \end{pmatrix}}$ (reverse both signs). (1 mark)
7. $\begin{pmatrix} 4 \\ -2 \end{pmatrix} + \begin{pmatrix} -1 \\ 6 \end{pmatrix} = \mathbf{\begin{pmatrix} 3 \\ 4 \end{pmatrix}}$. (1 mark for method, 1 mark for answer)
