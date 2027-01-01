**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C6.

## What you need to know

A square matrix that can be "undone" is called **non-singular**; one that cannot is **singular**. The matrix that undoes $A$ is called the **inverse**, written $A^{-1}$, and it satisfies $AA^{-1}=A^{-1}A=I$, where $I$ is the **identity matrix** (it leaves every vector unchanged).

**Analogy:** a matrix is a set of directions for a walk. The inverse is the directions for the walk back. Some directions take you to a place you can return from (non-singular). Others squash the whole map onto a single road, so you cannot tell where you started: that is a singular matrix, and there is no way back.

We write a matrix by listing its rows. For example $A=(a\ b;\ c\ d)$ is the $2\times2$ matrix with rows $(a,b)$ and $(c,d)$. Column vectors are written $\binom{x}{y}$.

### 1. Singular and non-singular

1. Compute the determinant $\det A$.
2. If $\det A=0$, then $A$ is **singular**: it has no inverse. In 2D it squashes area to zero; in 3D it squashes volume to zero. It also has a non-zero vector $\mathbf{x}$ with $A\mathbf{x}=\mathbf{0}$, so two different inputs give the same output and the map cannot be reversed.
3. If $\det A\neq 0$, then $A$ is **non-singular** and has exactly one inverse $A^{-1}$.

### 2. The inverse of a $2\times2$ matrix

For $A=(a\ b;\ c\ d)$ with $\det A = ad-bc \neq 0$,

$$A^{-1}=\frac{1}{ad-bc}\ (d\ -b;\ -c\ a).$$

In words: swap the two entries on the leading diagonal $a$ and $d$, change the sign of the other two entries $b$ and $c$, then divide every entry by the determinant.

1. Find $\det A = ad-bc$ and check it is not zero.
2. Write the swapped-and-negated matrix $(d\ -b;\ -c\ a)$.
3. Divide by $\det A$.
4. Check by multiplying: $AA^{-1}$ must give $I=(1\ 0;\ 0\ 1)$.

### 3. The inverse of a $3\times3$ matrix

For a $3\times3$ matrix $A$, use the **cofactor matrix** and the **adjugate**:

1. Find $\det A$. If $\det A=0$, stop: $A$ is singular.
2. For each entry find its minor (the $2\times2$ determinant left after deleting its row and column) and attach the checkerboard sign $+,-,+$ to get the cofactor $C_{ij}$.
3. Write the cofactor matrix $C$ with rows $(C_{11},C_{12},C_{13})$, $(C_{21},C_{22},C_{23})$, $(C_{31},C_{32},C_{33})$.
4. **Transpose** $C$ to get the adjugate: $\operatorname{adj}A=C^{T}$.
5. Then $A^{-1}=\dfrac{1}{\det A}\operatorname{adj}A$.
6. Check one row of $A$ times one column of $\operatorname{adj}A$: it must give $\det A$ on the diagonal and $0$ elsewhere.

An alternative is **row reduction**: write the augmented matrix with $A$ on the left and $I$ on the right, apply row operations until the left side becomes $I$; the right side is then $A^{-1}$. Use the method that gives smaller numbers.

### 4. Properties of inverses

For invertible square matrices $A$, $B$ of the same size and a non-zero scalar $k$:

1. $(AB)^{-1}=B^{-1}A^{-1}$ (the order reverses: undo the last step first).
2. $(A^{-1})^{-1}=A$.
3. $(A^{T})^{-1}=(A^{-1})^{T}$.
4. $(kA)^{-1}=\dfrac{1}{k}A^{-1}$.
5. $\det(A^{-1})=\dfrac{1}{\det A}$.
6. If $A$ is the matrix of a transformation, $A^{-1}$ is the matrix of the inverse transformation. For example the inverse of a rotation through $\theta$ is a rotation through $-\theta$.

### 5. Using inverses to solve equations

For $A\mathbf{x}=\mathbf{b}$ with $A$ square and non-singular, multiply on the left by $A^{-1}$: $\mathbf{x}=A^{-1}\mathbf{b}$. The order matters: $A^{-1}$ must be on the left of $\mathbf{b}$. If $\det A=0$ there is no unique solution: the equations are either inconsistent (no solution) or dependent (infinitely many solutions).

## Key terms

| Term | Meaning |
| --- | --- |
| Singular matrix | A square matrix with $\det A=0$; it has no inverse. |
| Non-singular matrix | A square matrix with $\det A\neq0$; it has a unique inverse. |
| Inverse matrix | $A^{-1}$, the matrix with $AA^{-1}=A^{-1}A=I$. |
| Identity matrix | $I$, with $1$s on the leading diagonal and $0$s elsewhere. |
| Minor | The $2\times2$ determinant left after deleting the row and column of an entry. |
| Cofactor | A minor with its checkerboard sign attached. |
| Cofactor matrix | The matrix $C$ of all cofactors in their positions. |
| Adjugate | $\operatorname{adj}A=C^{T}$, the transpose of the cofactor matrix. |
| Row reduction | Using row operations on $(A \mid I)$ to reach $(I \mid A^{-1})$. |
| Augmented matrix | A matrix written with $A$ and $I$ (or $\mathbf{b}$) side by side. |
| Invertible | Another word for non-singular. |

## Worked examples

### Example 1 (3 marks)

Find the inverse of $A=(3\ 1;\ 2\ 4)$ and verify it.

**Solution.** $\det A = 3\times4-1\times2=10$ (M1). Swap $3$ and $4$, negate $1$ and $2$, divide by $10$:

$$A^{-1}=\frac{1}{10}(4\ -1;\ -2\ 3)=\left(\tfrac{4}{10}\ \tfrac{-1}{10};\ \tfrac{-2}{10}\ \tfrac{3}{10}\right).$$

(A1) Check the first row of $A$ times the first column of $A^{-1}$: $3\times0.4+1\times(-0.2)=1$; first row times second column: $3\times(-0.1)+1\times0.3=0$ (B1 verification).

### Example 2 (4 marks)

Solve $x+2y=5$, $3x-y=1$ using an inverse matrix.

**Solution.** Write $A\mathbf{x}=\mathbf{b}$ with $A=(1\ 2;\ 3\ -1)$ and $\mathbf{b}=\binom{5}{1}$ (M1). $\det A = 1\times(-1)-2\times3=-1-6=-7$ (M1). So $A^{-1}=-\dfrac{1}{7}(-1\ -2;\ -3\ 1)$ and

$$\mathbf{x}=A^{-1}\mathbf{b}=-\frac{1}{7}\binom{(-1)(5)+(-2)(1)}{(-3)(5)+(1)(1)}=-\frac{1}{7}\binom{-7}{-14}=\binom{1}{2}.$$

(A1) Check: $1+4=5$ and $3-2=1$ (B1).

### Example 3 (6 marks)

Find the inverse of the $3\times3$ matrix $A$ with rows $(1, 2, 1)$, $(2, 1, 0)$, $(1, 0, 1)$.

**Solution.** Expand along the first row. Minors: $M_{11}=1\times1-0\times0=1$, $M_{12}=2\times1-0\times1=2$, $M_{13}=2\times0-1\times1=-1$. So $\det A = 1(1)-2(2)+1(-1)=1-4-1=-4$ (M1, A1).

Cofactors, with checkerboard signs: $C_{11}=1$, $C_{12}=-2$, $C_{13}=-1$; $C_{21}=-(2\times1-1\times0)=-2$, $C_{22}=1\times1-1\times1=0$, $C_{23}=-(1\times0-2\times1)=2$; $C_{31}=2\times0-1\times1=-1$, $C_{32}=-(1\times0-2\times1)=2$, $C_{33}=1\times1-2\times2=-3$ (M1 for minors, M1 for signs).

So the cofactor matrix is $(1\ -2\ -1;\ -2\ 0\ 2;\ -1\ 2\ -3)$ and its transpose, the adjugate, has rows $(1, -2, -1)$, $(-2, 0, 2)$, $(-1, 2, -3)$ (here the matrix equals its transpose). Divide by $-4$:

$$A^{-1}=\frac{1}{-4}(1\ -2\ -1;\ -2\ 0\ 2;\ -1\ 2\ -3).$$

(A1) Check: row $(1,2,1)$ of $A$ times column $(-1,2,-3)$ of $\operatorname{adj}A$ gives $-1+4-3=0$; times column $(1,-2,-1)$ gives $1-4-1=-4=\det A$ (B1).

### Example 4 (3 marks)

$A=(2\ 4;\ 1\ 2)$. Show that $A$ is singular and explain what this means for $A\mathbf{x}=\binom{3}{1}$.

**Solution.** $\det A = 2\times2-4\times1=0$ (M1), so $A$ is singular and has no inverse (A1). Then $A\mathbf{x}=\mathbf{b}$ has no unique solution: here the second equation is $x+2y=1$ and the first is $2x+4y=3$, which is $x+2y=1.5$; the two lines are parallel, so there is no solution (E1).

## Exam technique and mark-scheme wording

- "**Find** $A^{-1}$": show $\det A$ explicitly before the inverse. The determinant is usually worth a method mark; a correct inverse with a wrong determinant loses accuracy marks.
- For a $3\times3$ inverse, write the cofactor values (or at least one row of them) so the method is visible; then state the adjugate and the final factor $\dfrac{1}{\det A}$.
- "**Verify**": multiply $AA^{-1}$ and show the result is $I$. Do not just say "it checks".
- "**Hence solve**": use the inverse you just found; do not solve by elimination. Write $\mathbf{x}=A^{-1}\mathbf{b}$ with the matrix on the left.
- "**Explain why** $A$ is singular": write $\det A=0$ and link it to no inverse (and, for a system, to no unique solution).
- Use fractions rather than decimals unless the question asks for decimals; exact values avoid rounding errors.
- For "$A$ has no inverse" say "singular" or "$\det A=0$"; "the matrix cannot be inverted" without a reason may not earn the mark.

## Common examiner mistakes

1. **Not dividing by the determinant.** $A^{-1}\neq(d\ -b;\ -c\ a)$ unless $\det A=1$. Correct: multiply the whole matrix by $\dfrac{1}{ad-bc}$.
2. **Wrong entries swapped.** The leading diagonal $a$ and $d$ stay in place, the off-diagonal entries $b$ and $c$ change sign. Correct: $(d\ -b;\ -c\ a)$, not $(-d\ b;\ c\ -a)$.
3. **Forgetting to transpose the cofactor matrix.** The adjugate is $C^{T}$, not $C$. Correct: rows of the adjugate are the columns of the cofactor matrix.
4. **Writing $(AB)^{-1}=A^{-1}B^{-1}$.** The order reverses. Correct: $(AB)^{-1}=B^{-1}A^{-1}$.
5. **Multiplying on the wrong side.** For $A\mathbf{x}=\mathbf{b}$, $\mathbf{x}=A^{-1}\mathbf{b}$; writing $\mathbf{b}A^{-1}$ is not defined for a column vector.
6. **Calling a matrix with $\det A = 0$ "the zero matrix".** A non-zero matrix can be singular. Correct: check the determinant, not whether entries vanish.
7. **Using $\det(A^{-1})=\det A$.** Correct: $\det(A^{-1})=\dfrac{1}{\det A}$.
8. **Missing the inverse sign on a scalar factor.** $(kA)^{-1}=\dfrac{1}{k}A^{-1}$, and for a $2\times2$ matrix $(kA)^{-1}$ is not $kA^{-1}$. Correct: $\dfrac{1}{k}$.

## Self-check quiz

1. State which of these matrices are singular: $P=(3\ 1;\ 6\ 2)$, $Q=(2\ 1;\ 1\ 3)$.
2. Find the inverse of $R=(5\ 2;\ 3\ 1)$.
3. $A=(1\ 2;\ 0\ 1)$. Write down $A^{-1}$ and verify $AA^{-1}=I$.
4. Find the inverse of the matrix with rows $(2, 0, 1)$, $(1, 1, 0)$, $(0, 2, 1)$.
5. $A$ is a $2\times2$ matrix with $\det A=-3$. Write down $\det(A^{-1})$ and $\det(A^{T})$.
6. Given $(AB)^{-1}=B^{-1}A^{-1}$ with $A=(2\ 0;\ 0\ 3)$ and $B=(1\ 1;\ 0\ 1)$, find $(AB)^{-1}$ by computing $B^{-1}A^{-1}$.
7. Use an inverse matrix to solve $2x+y=7$, $x+3y=6$.
8. $M=(1\ k;\ 2\ 4)$. Find the value of $k$ for which $M$ has no inverse.

```youtube
id: Eq78fqBcoUk
title: A-Level Further Maths: C6-01 Inverse Matrices: Introducing Inverse Matrices and Notation
channel: TLMaths
```

## Self-check answers

1. $\det P = 3\times2-1\times6=0$, so $P$ is singular (M1, A1). $\det Q=2\times3-1\times1=5\neq0$, so $Q$ is non-singular.
2. $\det R=5\times1-2\times3=-1$ (M1). $R^{-1}=\dfrac{1}{-1}(1\ -2;\ -3\ 5)=(-1\ 2;\ 3\ -5)$ (A1).
3. $\det A=1\times1-2\times0=1$, so $A^{-1}=(1\ -2;\ 0\ 1)$ (M1, A1). $AA^{-1}=(1\times1+2\times0\ \ 1\times(-2)+2\times1;\ 0\times1+1\times0\ \ 0\times(-2)+1\times1)=(1\ 0;\ 0\ 1)=I$ (B1).
4. Minors: $C_{11}=1\times1-0\times2=1$, $C_{12}=-(1\times1-0\times0)=-1$, $C_{13}=1\times2-1\times0=2$; $C_{21}=-(0\times1-1\times2)=2$, $C_{22}=2\times1-1\times0=2$, $C_{23}=-(2\times2-0\times0)=-4$; $C_{31}=0\times0-1\times1=-1$, $C_{32}=-(2\times0-1\times1)=1$, $C_{33}=2\times1-0\times1=2$ (M1). $\det = 2(1)+0(-1)+1(2)=4$ (M1). Adjugate = transpose of $(1\ -1\ 2;\ 2\ 2\ -4;\ -1\ 1\ 2)$: rows $(1, 2, -1)$, $(-1, 2, 1)$, $(2, -4, 2)$. So $A^{-1}=\dfrac14(1\ 2\ -1;\ -1\ 2\ 1;\ 2\ -4\ 2)$ (A1).
5. $\det(A^{-1})=\dfrac{1}{\det A}=-\dfrac13$ (B1); $\det(A^{T})=\det A=-3$ (B1).
6. $A^{-1}=(\tfrac12\ 0;\ 0\ \tfrac13)$, $B^{-1}=(1\ -1;\ 0\ 1)$ (M1). $B^{-1}A^{-1}=(1\times\tfrac12+(-1)\times0\ \ 1\times0+(-1)\times\tfrac13;\ 0\times\tfrac12+1\times0\ \ 0\times0+1\times\tfrac13)=(\tfrac12\ -\tfrac13;\ 0\ \tfrac13)$ (M1, A1).
7. $A=(2\ 1;\ 1\ 3)$, $\det A=6-1=5$ (M1), $A^{-1}=\dfrac15(3\ -1;\ -1\ 2)$ (M1). $\mathbf{x}=\dfrac15\binom{3\times7-1\times6}{-1\times7+2\times6}=\dfrac15\binom{15}{5}=\binom{3}{1}$ (A1). Check: $6+1=7$, $3+3=6$.
8. $\det M=1\times4-k\times2=4-2k$ (M1). Set $4-2k=0$ to get $k=2$ (A1).
