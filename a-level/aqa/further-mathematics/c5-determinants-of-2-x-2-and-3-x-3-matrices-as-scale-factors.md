**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C5.

## What you need to know

A **matrix** is a rectangular array of numbers. A matrix acts on a position vector and moves it to a new position, so a matrix is a **transformation**. This note is about the **determinant** of a square matrix: a single number that tells you how much the matrix scales areas or volumes.

**Analogy:** the determinant is the area multiplier of a photocopier. A matrix copies a shape to a new shape; the determinant tells you how many times bigger or smaller the copy's area is. A negative sign means the copy was flipped over like a mirror.

We write a matrix by listing its rows. For example $A=(1\ 2;\ 3\ -1)$ means the $2\times2$ matrix with first row $1, 2$ and second row $3, -1$. A $2\times2$ matrix $A=(a\ b;\ c\ d)$ has rows $(a,b)$ and $(c,d)$.

### 1. The determinant of a $2\times2$ matrix

For $A=(a\ b;\ c\ d)$ the **determinant** is

$$\det A = ad - bc.$$

It is also written $|A|$. The pattern is: multiply the leading diagonal ($a \times d$), subtract the product of the other diagonal ($b \times c$). The order matters: $bc$ is subtracted from $ad$, never the other way round.

### 2. What the determinant means geometrically (2D)

1. Take the **unit square** with corners $(0,0)$, $(1,0)$, $(0,1)$, $(1,1)$. Its area is $1$.
2. Apply the matrix $A$. Its image is a parallelogram with corners at the origin and at the images of the two unit vectors.
3. The area of that parallelogram is $|\det A|$. So $|\det A|$ is the **area scale factor**: every area is multiplied by $|\det A|$.
4. If $\det A > 0$, the transformation keeps the orientation (anticlockwise stays anticlockwise).
5. If $\det A < 0$, the transformation reverses orientation, as a reflection does. Areas are still multiplied by $|\det A|$.
6. If $\det A = 0$, the unit square is squashed onto a line segment or a point: area scale factor $0$, and the matrix is called **singular**.

Useful special cases: a rotation has determinant $1$; a reflection has determinant $-1$; an enlargement with scale factor $k$ has determinant $k^2$; a stretch parallel to the $x$-axis with scale factor $k$ has determinant $k$.

### 3. The determinant of a $3\times3$ matrix

For a $3\times3$ matrix $A$ with rows $(a_{11},a_{12},a_{13})$, $(a_{21},a_{22},a_{23})$, $(a_{31},a_{32},a_{33})$, the **minor** of an entry is the $2\times2$ determinant left when you cross out its row and its column. Call the minor of the entry in row $i$, column $j$ by $M_{ij}$. The **cofactor** is that minor with a sign attached, from the checkerboard pattern of signs:

| + | - | + |
| --- | --- | --- |
| - | + | - |
| + | - | + |

The determinant is found by **expanding along any row or column**: multiply each entry by its cofactor and add. Expanding along the first row gives

$$\det A = a_{11}M_{11} - a_{12}M_{12} + a_{13}M_{13}.$$

Each $M_{ij}$ is the $2\times2$ determinant of the four entries left after deleting row $i$ and column $j$. In words:

1. Choose a row or column that has a zero in it, to save work.
2. For each entry, cross out its row and column and write the $2\times2$ determinant of what is left.
3. Attach the signs $+,-,+$ along a row or column (or the full checkerboard for other rows).
4. Multiply each entry by its signed cofactor and add the results.

**Volume scale factor.** For a $3\times3$ determinant in three dimensions, $|\det A|$ is the **volume scale factor** of the transformation. A negative determinant again means orientation is reversed (for example a reflection in a plane). If $\det A = 0$, solid shapes are flattened into a plane, a line or a point.

### 4. Properties of determinants

These hold for square matrices of the same size $n\times n$:

1. $\det(AB)=\det A \times \det B$. The scale factors multiply.
2. $\det(A^{T})=\det A$.
3. $\det(A^{-1})=\dfrac{1}{\det A}$ when $A$ is invertible.
4. $\det(kA)=k^{n}\det A$: multiplying every entry of an $n\times n$ matrix by $k$ multiplies the determinant by $k^{n}$ (every row is multiplied by $k$).
5. Swapping two rows changes the sign of the determinant.
6. Adding a multiple of one row to another row does not change the determinant.
7. If a matrix has a row or column of zeros, or two identical rows, its determinant is $0$.
8. Using these rules to take out common factors from rows is called **factorising a determinant** and makes algebra much easier.

## Key terms

| Term | Meaning |
| --- | --- |
| Matrix | A rectangular array of numbers that acts as a transformation. |
| Square matrix | A matrix with the same number of rows and columns. |
| Determinant | A number attached to a square matrix; written $\det A$ or $\lvert A\rvert$. |
| Leading diagonal | Entries $a_{11}, a_{22}, \dots$ running from top left to bottom right. |
| Area scale factor | The number every area is multiplied by; equals $\lvert\det A\rvert$ in 2D. |
| Volume scale factor | The number every volume is multiplied by; equals $\lvert\det A\rvert$ in 3D. |
| Orientation | Whether an anticlockwise turn stays anticlockwise; reversed when $\det A<0$. |
| Minor | The determinant left after deleting the row and column of an entry. |
| Cofactor | A minor with a sign from the $+,-,+$ checkerboard. |
| Expansion | Finding a $3\times3$ determinant by adding entries times cofactors along one row or column. |
| Singular matrix | A square matrix with determinant $0$; it collapses area or volume. |
| Identity matrix | $I$, the matrix that leaves every vector unchanged; $\det I=1$. |

## Worked examples

### Example 1 (2 marks)

Find the determinant of $A=(3\ 1;\ 2\ 4)$ and state its meaning for areas.

**Solution.** $\det A = 3\times4 - 1\times2 = 12-2=10$ (M1). This is positive, so the matrix scales every area by $10$ and keeps orientation (A1; AO2 orientation).

### Example 2 (3 marks)

A transformation has matrix $M=(2\ -1;\ 4\ -2)$. Describe its effect on areas and sketch its effect on the unit square.

**Solution.** $\det M = 2\times(-2) - (-1)\times4 = -4+4=0$ (M1). The determinant is zero, so the unit square is flattened: the images of $(1,0)$ and $(0,1)$ are $(2,4)$ and $(-1,-2)$ (M1), and $(-1,-2)$ is $-\tfrac12(2,4)$, so the parallelogram has no area (A1; AO2). The matrix is singular.

### Example 3 (4 marks)

Find the determinant of $B$ with rows $(2, 1, 0)$, $(1, 3, 1)$, $(4, 0, 2)$.

**Solution.** Expand along the first row, which contains a zero (M1). The minor of $2$ is $3\times2-1\times0=6$; the minor of the middle entry $1$ is $1\times2-1\times4=-2$; the third term is $0$ times its minor, which is $0$ (M1). So

$$\det B = 2(6) - 1(-2) + 0 = 12+2=14.$$

(A1) Positive, so a volume scale factor of $14$ with orientation kept (A1; AO2).

### Example 4 (5 marks)

$A$ is a $2\times2$ matrix with $\det A=6$. Find the determinant of $3A$ and of $A^{-1}$.

**Solution.** For a $2\times2$ matrix, $3A$ multiplies both rows by $3$, so $\det(3A)=3^{2}\det A$ (M1) $=9\times6=54$ (A1). Also $\det(A^{-1})=\dfrac{1}{\det A}$ (M1) $=\dfrac{1}{6}$ (A1). The reason each entry is scaled is that the determinant formula $ad-bc$ is quadratic in the entries (E1; AO2 explanation).

## Exam technique and mark-scheme wording

- "**Show that** $\det A = 14$": write the expansion with entries times $2\times2$ determinants, then evaluate. The first expansion line earns the method mark (M1); the arithmetic result earns A1.
- State the geometric interpretation in words: "area scale factor $10$" or "volume scale factor $14$, orientation preserved". "Scale factor $10$" without "area" or "volume" may not be accepted.
- If asked for the area of the image of a shape, find its original area, multiply by $|\det A|$; for a triangle use $\tfrac12 \times$ base $\times$ height or the coordinate formula. Show the absolute value: a negative determinant cannot give a negative area.
- Use determinant properties before expanding a $4\times4$ determinant: factor out a common factor from a row, add or subtract rows to create zeros. Say which row operation you used; "$\det$ unchanged" or "changes sign" earns the reasoning mark.
- Check your expansion by using a different row or column; the value must be the same. This is not required in the answer but catches sign errors.
- "**Explain why** $A$ is singular": write $\det A = 0$, then state that the matrix has no inverse (and, in 2D, that area is collapsed).

## Common examiner mistakes

1. **Wrong diagonal order.** $\det(a\ b;\ c\ d)=ad-bc$, not $bc-ad$ unless you then use the magnitude only. Correct: always $ad-bc$; the sign tells you orientation.
2. **Forgetting the sign pattern in a $3\times3$ determinant.** The middle term of a first-row expansion is negative: $-a_{12}\times\text{minor}$. Correct: use $+,-,+$ along the first row.
3. **Using the minor instead of the cofactor.** The cofactor includes the checkerboard sign. Correct: sign first, then the $2\times2$ determinant.
4. **Writing $\det(kA)=k\det A$.** For an $n\times n$ matrix every row is scaled, so $\det(kA)=k^{n}\det A$. Correct: $k^2$ in 2D, $k^3$ in 3D.
5. **Giving a negative area.** An area must be positive, so multiply by $|\det A|$, not $\det A$. Correct: $\text{area} = |\det A| \times \text{original area}$.
6. **Thinking $\det A=0$ means the matrix is the zero matrix.** A non-zero matrix such as $(2\ -1;\ 4\ -2)$ can have determinant zero. Correct: singular means $\det A=0$.
7. **Assuming $\det(A+B)=\det A+\det B$.** This is false. Correct: only products obey $\det(AB)=\det A\det B$.
8. **Dropping a minus sign on a reflection.** A reflection has determinant $-1$, not $1$; the area scale factor is $1$ and orientation is reversed.

## Self-check quiz

1. Find the determinant of $A=(5\ 2;\ 3\ 4)$.
2. A matrix $T$ has determinant $-3$. What is the area of the image of a triangle of area $5$?
3. Find the determinant of $M=(3, 1, 2; 0, 2, 1; 1, 0, 4)$ by expanding along the first column.
4. Find the value of $k$ for which $P=(k\ 2;\ 3\ 6)$ is singular.
5. $A$ and $B$ are $3\times3$ matrices with $\det A=2$ and $\det B=-5$. Find $\det(AB)$, $\det(A^{-1})$ and $\det(2A)$.
6. Show that $\det(A^{T})=\det A$ for $A=(4\ -1;\ 2\ 7)$.
7. The matrix $R$ represents a rotation of $30^{\circ}$. State $\det R$ and explain why it is not $-1$.
8. A $2\times2$ matrix has determinant $-1$ and $\det(AB)=4$ where $B$ is $2\times2$. Find $\det B$ and state whether $B$ reverses orientation.

```youtube
id: M56FfWj9t_g
title: A-Level Further Maths: C5-02 Determinants: Determinants of 2x2 Matrices
channel: TLMaths
```

```youtube
id: vhUcE7SdO50
title: A-Level Further Maths: C5-07 Determinants: Determinants of 3x3 Matrices
channel: TLMaths
```

## Self-check answers

1. $\det A = 5\times4 - 2\times3 = 20-6=14$ (M1, A1).
2. Image area $=|\det T|\times5 = 3\times5=15$ (M1, A1). The negative sign means orientation is reversed, not a negative area.
3. Expand along the first column. The minor of $3$ is $2\times4-1\times0=8$; the middle entry is $0$; the minor of the $1$ in row 3 is $1\times2-2\times1=-3$. So $\det M = 3(8) - 0 + 1(-3) = 24-3=21$ (M1 for minors, M1 for signs, A1).
4. $\det P = 6k - 6 = 0$ (M1), so $k=1$ (A1).
5. $\det(AB)=\det A\det B = 2\times(-5)=-10$; $\det(A^{-1})=\dfrac{1}{\det A}=\dfrac12$; $\det(2A)=2^{3}\times2=16$ (M1 for $2^3$, A1 each).
6. $A=(4\ -1;\ 2\ 7)$ has $\det A = 28+2=30$; $A^{T}=(4\ 2;\ -1\ 7)$ has $\det A^{T}=28+2=30$ (M1, A1). Equal, as the rule says.
7. $\det R = 1$ (B1). A rotation keeps orientation, so the determinant is positive; a reflection is the transformation with determinant $-1$ (E1).
8. $\det A\det B=4$ with $\det A=-1$ gives $\det B=-4$ (M1, A1). Since $\det B<0$, $B$ reverses orientation (A1).
