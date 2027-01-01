**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C9.

## What you need to know

**Analogy:** moving coins between two pans of a balance changes nothing about the total weight, while swapping the two pans turns a positive tilt into a negative one. Row and column operations on a determinant behave in the same way: some leave its value unchanged, and a swap only flips its sign.

The **determinant** of a square matrix is a single number attached to the matrix. For a $2\times2$ matrix

$$A=\begin{pmatrix}a&b\cr c&d\end{pmatrix}, \qquad \det A=ad-bc.$$

For a $3\times3$ matrix you can expand along any row or column, with the alternating signs $+,-,+$:

$$\det A=a_{11}(a_{22}a_{33}-a_{23}a_{32})-a_{12}(a_{21}a_{33}-a_{23}a_{31})+a_{13}(a_{21}a_{32}-a_{22}a_{31}).$$

Expanding a $3\times3$ by cofactors works, but it is slow when the entries contain a letter such as $x$ or $\lambda$. **Row and column operations** change the determinant into a form that factorises easily.

### 1. The three operations and their effect on the determinant

Write $R_i$ for row $i$ and $C_i$ for column $i$.

1. **Add a multiple of one row to another:** $R_i \to R_i+kR_j$ with $i\ne j$. The determinant is **unchanged**.
2. **Add a multiple of one column to another:** $C_i \to C_i+kC_j$ with $i\ne j$. The determinant is **unchanged**.
3. **Swap two rows or two columns:** $R_i \leftrightarrow R_j$. The determinant **changes sign**: the new determinant is minus the old one.
4. **Multiply a row or column by $k$:** the determinant is multiplied by $k$. Used backwards, a common factor $k$ in a single row or column can be **pulled out** in front of the determinant.

Rules 1 and 2 are the useful ones for factorising. They never change the value, so you may use them freely inside a chain of equals signs.

### 2. Why adding a multiple changes nothing

The determinant is linear in each row on its own: if row $i$ is replaced by $\mathbf{u}+\mathbf{v}$ then

$$\det(\dots,\mathbf{u}+\mathbf{v},\dots)=\det(\dots,\mathbf{u},\dots)+\det(\dots,\mathbf{v},\dots).$$

So $\det(\dots,\mathbf{r}_i+k\mathbf{r}_j,\dots)=\det(\dots,\mathbf{r}_i,\dots)+k\det(\dots,\mathbf{r}_j,\dots)$. In the second determinant row $i$ and row $j$ are equal, so that determinant is $0$. What is left is the original determinant. The same argument applies to columns.

### 3. Consequences you should spot at once

- If two rows (or two columns) are identical or **proportional**, the determinant is $0$.
- If a row or column is all zeros, the determinant is $0$.
- The determinant of an upper or lower triangular matrix is the product of its diagonal entries.
- A matrix with $\det A=0$ is **singular** (it has no inverse).
- $\det(kA)=k^n\det A$ for an $n\times n$ matrix, because every one of the $n$ rows is multiplied by $k$.
- You may mix row and column operations, but a row operation must combine rows only, and a column operation must combine columns only.

### 4. Method for factorising a determinant

1. Look for a **common factor** in a single row or column and take it out.
2. Use $R_i\to R_i\pm kR_j$ (or the column version) to create **zeros** in a column or row, or to make two rows (or columns) share a common factor such as $(x-1)$.
3. Take out the new common factor.
4. If a full row or column now has a common factor, repeat with another operation, for example adding all rows into the first row when every row has the same total.
5. Expand the remaining determinant, or finish when the matrix is triangular.
6. Write the final answer as a **product of linear factors**, for example $(x+2)(x-1)^2$.

### 5. Using this with $M-\lambda I$

To find the determinant $\det(M-\lambda I)$ of a $3\times3$ matrix, subtract $\lambda$ from **each** diagonal entry and leave every other entry alone. Then use the method above. Often adding all three rows into the first row gives a common factor (look at the row totals).

## Key terms

| Term | Meaning |
| --- | --- |
| Determinant | The number $\det A$ attached to a square matrix $A$ |
| Row operation | Replacing a row by itself plus a multiple of another row, or swapping/scaling rows |
| Column operation | The same idea with columns |
| Elementary operation | An operation of the three types: add a multiple, swap, scale |
| Cofactor expansion | Expanding a determinant along a row or column with signs $+,-,+,\dots$ |
| Singular matrix | A square matrix with determinant $0$, so no inverse exists |
| Proportional rows | Two rows that are non-zero multiples of each other; the determinant is $0$ |
| Factorising a determinant | Writing a determinant as a product of factors such as $(x-1)(x+2)$ |
| Common factor of a row | A number or expression dividing every entry in that row; it can be pulled out front |
| Triangular matrix | A matrix with zeros all above or all below the diagonal; its determinant is the product of the diagonal |
| Characteristic determinant | The determinant $\det(M-\lambda I)$ used to find eigenvalues |
| Trace | The sum of the diagonal entries of a square matrix |
| Sign reversal | The change from $\det A$ to $-\det A$ caused by one swap of two rows or columns |

## Worked examples

### Example 1: evaluate a numerical determinant (4 marks)

Evaluate $\det\begin{pmatrix}2&4&6\cr 1&3&5\cr 3&1&7\end{pmatrix}$.

1. Row 1 has common factor $2$, so pull it out:
$$\det\begin{pmatrix}2&4&6\cr 1&3&5\cr 3&1&7\end{pmatrix}=2\det\begin{pmatrix}1&2&3\cr 1&3&5\cr 3&1&7\end{pmatrix}.$$ (M1)
2. Use the first column to create zeros: $R_2\to R_2-R_1$ and $R_3\to R_3-3R_1$. These do not change the determinant:
$$=2\det\begin{pmatrix}1&2&3\cr 0&1&2\cr 0&-5&-2\end{pmatrix}.$$ (M1, A1)
3. Expand along column 1: only the entry $1$ contributes, with which minor?
$$=2\left(1\cdot(1)(-2)-(2)(-5)\right)=2(-2+10)=16.$$ (A1)

Check by direct expansion: $2(21-5)-4(7-15)+6(1-9)=32+32-48=16$. (3 marks)

### Example 2: factorise a determinant containing $x$ (4 marks)

Factorise fully $\det\begin{pmatrix}x&1&1\cr 1&x&1\cr 1&1&x\end{pmatrix}$.

1. Every row adds to $x+2$. Add rows 2 and 3 to row 1: $R_1\to R_1+R_2+R_3$. It leaves the determinant unchanged:
$$\det\begin{pmatrix}x&1&1\cr 1&x&1\cr 1&1&x\end{pmatrix}=\det\begin{pmatrix}x+2&x+2&x+2\cr 1&x&1\cr 1&1&x\end{pmatrix}.$$ (M1)
2. Pull the common factor $(x+2)$ out of row 1:
$$=(x+2)\det\begin{pmatrix}1&1&1\cr 1&x&1\cr 1&1&x\end{pmatrix}.$$ (A1)
3. Now use row 1 to make zeros: $R_2\to R_2-R_1$ and $R_3\to R_3-R_1$:
$$=(x+2)\det\begin{pmatrix}1&1&1\cr 0&x-1&0\cr 0&0&x-1\end{pmatrix}.$$ (M1)
4. The matrix is triangular, so the determinant is the product of its diagonal entries:
$$=(x+2)(1)(x-1)(x-1)=(x+2)(x-1)^2.$$ (A1)

Check: $x=0$ gives $\det\begin{pmatrix}0&1&1\cr 1&0&1\cr 1&1&0\end{pmatrix}=2$ and $(0+2)(-1)^2=2$. (4 marks)

### Example 3: show that a determinant factorises (4 marks)

Show that $\det\begin{pmatrix}1&1&1\cr x&y&z\cr x^2&y^2&z^2\end{pmatrix}=(y-x)(z-x)(z-y)$.

1. Use column 1 to make zeros in row 1: $C_2\to C_2-C_1$ and $C_3\to C_3-C_1$:
$$\det\begin{pmatrix}1&1&1\cr x&y&z\cr x^2&y^2&z^2\end{pmatrix}=\det\begin{pmatrix}1&0&0\cr x&y-x&z-x\cr x^2&y^2-x^2&z^2-x^2\end{pmatrix}.$$ (M1)
2. Expand along row 1:
$$=1\cdot\begin{vmatrix}y-x&z-x\cr y^2-x^2&z^2-x^2\end{vmatrix}.$$ (M1)
3. Factor each entry: $y^2-x^2=(y-x)(y+x)$ and $z^2-x^2=(z-x)(z+x)$:
$$=(y-x)(z-x)\big((z+x)-(y+x)\big).$$ (M1)
4. Simplify the bracket: $(z+x)-(y+x)=z-y$, giving $(y-x)(z-x)(z-y)$ as required. (A1)

Check with $x=1$, $y=2$, $z=3$: left side is $\det\begin{pmatrix}1&1&1\cr 1&2&3\cr 1&4&9\end{pmatrix}=1(18-12)-1(9-3)+1(4-2)=6-6+2=2$, right side $1\cdot2\cdot1=2$. (4 marks)

### Example 4: characteristic determinant of a $3\times3$ matrix (4 marks)

Find the values of $\lambda$ for which $\det(M-\lambda I)=0$, where $M$ has rows $(2,1,1)$, $(1,2,1)$, $(1,1,2)$.

1. Subtract $\lambda$ from each diagonal entry only:
$$M-\lambda I=\begin{pmatrix}2-\lambda&1&1\cr 1&2-\lambda&1\cr 1&1&2-\lambda\end{pmatrix}.$$ (B1)
2. Add rows 2 and 3 to row 1: $R_1\to R_1+R_2+R_3$ gives the row $(4-\lambda,\ 4-\lambda,\ 4-\lambda)$:
$$\det(M-\lambda I)=\det\begin{pmatrix}4-\lambda&4-\lambda&4-\lambda\cr 1&2-\lambda&1\cr 1&1&2-\lambda\end{pmatrix}=(4-\lambda)\det\begin{pmatrix}1&1&1\cr 1&2-\lambda&1\cr 1&1&2-\lambda\end{pmatrix}.$$ (M1)
3. Use $R_2\to R_2-R_1$ and $R_3\to R_3-R_1$:
$$=(4-\lambda)\det\begin{pmatrix}1&1&1\cr 0&1-\lambda&0\cr 0&0&1-\lambda\end{pmatrix}=(4-\lambda)(1-\lambda)^2.$$ (M1)
4. Set this equal to $0$: $\lambda=4$ or $\lambda=1$. (A1)

Check: $\lambda=0$ gives $\det M=2(4-1)-1(2-1)+1(1-2)=6-1-1=4$ and $(4)(1)^2=4$. (4 marks)

## Exam technique and mark-scheme wording

- **Command words.** *Evaluate* means find the number. *Factorise* means write a product of factors. *Show that* means derive the printed result, never assume it. *Hence* means use the result you just proved.
- **Write the operation down.** Show each step as a chain of determinants and name the operation, for example "$R_2\to R_2-R_1$". An un-named jump from one determinant to another can lose the method mark.
- **Method mark (M1)** for a valid row or column operation applied to every entry; **accuracy marks (A1)** for the correct factor or evaluated value; a further A1 for fully factorised form. Usually 3 to 4 marks.
- **Pull the factor out before expanding.** Mark schemes reward the factor $(x+2)$ or $(4-\lambda)$ taken outside. Expanding everything first is slow and often wrong.
- **"Factorise fully"** means a product of linear factors, with powers written as powers: $(x+2)(x-1)^2$, not $x^3-3x+2$ and not $(x+2)(x^2-2x+1)$.
- **Proportional rows:** if an operation gives a zero row or two equal rows, say "two rows are equal, so the determinant is $0$". That sentence earns the reasoning mark.
- **Check with a number.** Put $x=0$ or $\lambda=0$ into both sides. If they agree, your factorisation is very likely right.
- **Reasoning (AO2).** When a factor is $(\lambda-1)^2$, the mark scheme expects you to notice a repeated value of $\lambda$; this matters later for eigenvectors.
- **Do not write $\det A=0$** unless the question asks for it. In a *show that* question finish at the printed expression and write "as required".

## Common examiner mistakes

1. **Applying an operation to only some entries of a row.** Correct: every entry of the row must change, e.g. $R_2\to R_2-2R_1$ changes all three entries of row 2.
2. **Scaling a row without adjusting the determinant.** Correct: if you replace row $i$ by $k$ times itself, the determinant is multiplied by $k$; taking out a common factor means dividing that row by it and writing the factor outside.
3. **Thinking that adding a multiple of a row changes the determinant.** Correct: $R_i\to R_i+kR_j$ changes nothing; only a swap reverses the sign.
4. **Swapping two rows without changing the sign.** Correct: after one swap, new determinant $=-$ old determinant.
5. **Mixing rows and columns in one operation.** Correct: a row operation uses whole rows on both sides, e.g. $R_2\to R_2+R_3$; $C_2\to C_2-R_1$ is not a valid operation.
6. **Taking a factor out of the whole matrix.** Correct: $\det(kA)=k^n\det A$ for $n\times n$; taking out a single row factor leaves the determinant multiplied by it once, not $n$ times.
7. **Subtracting $\lambda$ from one diagonal entry only.** Correct: $M-\lambda I$ subtracts $\lambda$ from all the diagonal entries and changes nothing else.
8. **Sign error in a cofactor expansion.** Correct: signs alternate $+,-,+$ along a row or column, starting with $+$ in the top-left position.

## Self-check quiz

1. Evaluate $\det\begin{pmatrix}3&6&9\cr 2&5&7\cr 1&3&4\end{pmatrix}$ by first taking out a common factor of row 1.
2. Factorise fully $\det\begin{pmatrix}x&2&2\cr 2&x&2\cr 2&2&x\end{pmatrix}$.
3. Use row operations to show that $\det\begin{pmatrix}2&1&1\cr 1&2&1\cr 1&1&2\end{pmatrix}=4$.
4. A $3\times3$ matrix has determinant $6$. What is the determinant after swapping rows 1 and 3?
5. Find all values of $k$ for which $\det\begin{pmatrix}k&2&1\cr 0&k-1&2\cr 0&0&k+3\end{pmatrix}=0$.
6. Given $\det\begin{pmatrix}1&1&1\cr a&b&c\cr a^2&b^2&c^2\end{pmatrix}=(b-a)(c-a)(c-b)$, evaluate $\det\begin{pmatrix}1&1&1\cr 2&3&5\cr 4&9&25\end{pmatrix}$.
7. For $M$ with rows $(3,1)$ and $(2,2)$, write down $\det(M-\lambda I)$ and factorise it.
8. A $3\times3$ matrix $A$ has $\det A=-2$. Find $\det(2A)$.

```youtube
id: 2G1RI111z-I
title: AQA A-Level Further Maths C9-01 Determinants: Rules for the Manipulation of Determinants
channel: TLMaths
```

## Self-check answers

1. Row 1 has common factor $3$, so the determinant is $3\det\begin{pmatrix}1&2&3\cr 2&5&7\cr 1&3&4\end{pmatrix}$. With $R_2\to R_2-2R_1$ and $R_3\to R_3-R_1$ this becomes $3\det\begin{pmatrix}1&2&3\cr 0&1&1\cr 0&1&1\end{pmatrix}=0$, because two rows are equal. Answer $0$. (M1, M1, A1)
2. Add rows 2 and 3 to row 1 ($R_1\to R_1+R_2+R_3$) to get the common row $(x+4,x+4,x+4)$. Pull out $(x+4)$; then $R_2\to R_2-R_1$ and $R_3\to R_3-R_1$ give a triangular determinant with diagonal $1, x-2, x-2$. So the determinant is $(x+4)(x-2)^2$. (M1, A1, A1)
3. $R_1\to R_1+R_2+R_3$ gives the row $(4,4,4)$, so the determinant is $4\det\begin{pmatrix}1&1&1\cr 1&2&1\cr 1&1&2\end{pmatrix}$. Then $R_2\to R_2-R_1$ gives $(0,1,0)$ and $R_3\to R_3-R_1$ gives $(0,0,1)$, so the determinant is $4(1)(1)(1)=4$. (M1, M1, A1)
4. One swap reverses the sign, so the new determinant is $-6$. (A1)
5. The matrix is upper triangular, so its determinant is the product of the diagonal entries: $k(k-1)(k+3)=0$, giving $k=0$, $k=1$ or $k=-3$. (M1, A1, A1)
6. Match $a=2$, $b=3$, $c=5$: the determinant is $(3-2)(5-2)(5-3)=1\cdot3\cdot2=6$. (M1, A1)
7. $M-\lambda I$ has rows $(3-\lambda,1)$ and $(2,2-\lambda)$, so $\det(M-\lambda I)=(3-\lambda)(2-\lambda)-2=\lambda^2-5\lambda+4=(\lambda-1)(\lambda-4)$. (M1, A1, A1)
8. $\det(2A)=2^3\det A=8(-2)=-16$. (M1, A1)
