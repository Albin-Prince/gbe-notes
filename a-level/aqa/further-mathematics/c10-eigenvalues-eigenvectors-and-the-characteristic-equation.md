**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C10.

## What you need to know

**Analogy:** shine a torch through a stretched rubber sheet printed with arrows. Most arrows turn as the sheet stretches, but arrows pointing along two special directions keep their direction and only get longer or shorter. Those special directions are the eigenvectors; the stretch factors are the eigenvalues.

A matrix $M$ acts on a column vector $\mathbf{v}$ by matrix multiplication, producing a new vector $M\mathbf{v}$. Usually the new vector points in a different direction from $\mathbf{v}$. For some special non-zero vectors it points in the **same** direction:

$$M\mathbf{v}=\lambda\mathbf{v}, \qquad \mathbf{v}\ne\mathbf{0}.$$

Here $\lambda$ is a number called an **eigenvalue** (from the German *eigen*, meaning "own" or "characteristic"), and $\mathbf{v}$ is a corresponding **eigenvector**. The word *non-zero* is essential: the zero vector satisfies the equation for every $\lambda$ and is never an eigenvector.

### 1. Geometric meaning

An eigenvector gives a direction that the matrix does not rotate: the matrix only scales it. The eigenvalue is the scale factor. If $\lambda>1$ the vector is stretched; if $0<\lambda<1$ it is shortened; if $\lambda<0$ it is reversed; if $\lambda=0$ the matrix squashes that direction to the origin (so the matrix is singular). The eigenvector can be multiplied by any non-zero scalar and is still an eigenvector for the same $\lambda$: for example, if $\binom{1}{2}$ works, then so do $\binom{2}{4}$ and $\binom{-1}{-2}$.

### 2. Where the characteristic equation comes from

Write $\mathbf{v}=I\mathbf{v}$, where $I$ is the identity matrix. Then

$$M\mathbf{v}=\lambda\mathbf{v} \iff M\mathbf{v}-\lambda I\mathbf{v}=\mathbf{0} \iff (M-\lambda I)\mathbf{v}=\mathbf{0}.$$

The last equation is a system of simultaneous equations with right-hand side zero. Such a system has a non-zero solution only when its coefficient matrix is singular:

$$\det(M-\lambda I)=0.$$

This equation is called the **characteristic equation** of $M$, and $\det(M-\lambda I)$ is the **characteristic polynomial**.

### 3. The characteristic equation for a $2\times2$ matrix

Let $M=\begin{pmatrix}a&b\cr c&d\end{pmatrix}$. Subtracting $\lambda$ from the diagonal entries gives

$$\det(M-\lambda I)=(a-\lambda)(d-\lambda)-bc=\lambda^2-(a+d)\lambda+(ad-bc).$$

So for any $2\times2$ matrix:

$$\lambda^2-(\operatorname{tr}M)\lambda+\det M=0,$$

where the **trace** $\operatorname{tr}M=a+d$ is the sum of the diagonal entries. This quadratic gives both eigenvalues.

### 4. Method for finding eigenvalues and eigenvectors

1. Write down $M-\lambda I$: subtract $\lambda$ from every diagonal entry, leave every other entry alone.
2. Form $\det(M-\lambda I)$ and set it equal to $0$.
3. Solve the characteristic equation for $\lambda$. For a $2\times2$ use the quadratic formula if needed. For a $3\times3$ the cubic has one factor you can find by trying factors of the constant term (or by row operations as in C9), then factorise the rest.
4. For each eigenvalue $\lambda$, solve $(M-\lambda I)\mathbf{v}=\mathbf{0}$. Write out the equations, choose one component freely (often set one at $1$) and find the others. The equations are dependent, so one equation is enough; use the simplest.
5. Write each eigenvector as a column vector and **check** $M\mathbf{v}=\lambda\mathbf{v}$.

### 5. Useful checks

- The sum of the eigenvalues equals $\operatorname{tr}M$ (the sum of the diagonal entries).
- The product of the eigenvalues equals $\det M$.
- If $\lambda$ is an eigenvalue of $M$ with eigenvector $\mathbf{v}$, then $\mathbf{v}$ is also an eigenvector of $M^2$ with eigenvalue $\lambda^2$, of $M^{-1}$ with eigenvalue $\frac{1}{\lambda}$ (when $M$ is invertible), of $M+kI$ with eigenvalue $\lambda+k$, and of $kM$ with eigenvalue $k\lambda$.
- A repeated eigenvalue may give **two** independent eigenvectors (for example a multiple of the identity matrix) or only **one** (for example $\begin{pmatrix}3&1\cr 0&3\end{pmatrix}$). When there is only one, the matrix cannot be diagonalised (see C11).
- An upper or lower triangular matrix has its eigenvalues on the diagonal.

## Key terms

| Term | Meaning |
| --- | --- |
| Eigenvalue $\lambda$ | The number such that $M\mathbf{v}=\lambda\mathbf{v}$ for some $\mathbf{v}\ne\mathbf{0}$ |
| Eigenvector $\mathbf{v}$ | A non-zero column vector with $M\mathbf{v}=\lambda\mathbf{v}$ |
| Characteristic equation | $\det(M-\lambda I)=0$, the equation that gives the eigenvalues |
| Characteristic polynomial | The polynomial $\det(M-\lambda I)$ in $\lambda$ |
| Characteristic matrix | The matrix $M-\lambda I$ |
| Identity matrix $I$ | The square matrix with $1$s on the diagonal and $0$s elsewhere; $I\mathbf{v}=\mathbf{v}$ |
| Trace | The sum of the diagonal entries of a square matrix |
| Determinant | The number $\det M$; for $2\times2$, $ad-bc$ |
| Repeated eigenvalue | An eigenvalue that appears twice as a root of the characteristic equation |
| Linearly independent | Vectors that are not scalar multiples of each other |
| Invariant direction | A direction (through the origin) that a matrix maps to itself |
| Scale factor | The eigenvalue, which tells you how lengths in that direction change |
| Singular matrix | A matrix with $\det M=0$; it has $0$ as an eigenvalue |

## Worked examples

### Example 1: a $2\times2$ matrix (7 marks)

Find the eigenvalues and corresponding eigenvectors of $M=\begin{pmatrix}4&1\cr 2&3\end{pmatrix}$.

1. Subtract $\lambda$ from the diagonal:
$$M-\lambda I=\begin{pmatrix}4-\lambda&1\cr 2&3-\lambda\end{pmatrix}.$$ (B1)
2. Form the characteristic equation:
$$\det(M-\lambda I)=(4-\lambda)(3-\lambda)-2=\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)=0.$$ (M1, A1)
So $\lambda=5$ or $\lambda=2$.
3. For $\lambda=5$: $M-5I$ has rows $(-1,1)$ and $(2,-2)$. The equation is $-x+y=0$, so $y=x$. Choose $x=1$:
$$\mathbf{v}_1=\binom{1}{1}.$$ (M1, A1)
4. For $\lambda=2$: $M-2I$ has rows $(2,1)$ and $(2,1)$. The equation is $2x+y=0$, so $y=-2x$. Choose $x=1$:
$$\mathbf{v}_2=\binom{1}{-2}.$$ (M1, A1)
5. Check: $M\binom{1}{1}=\binom{4+1}{2+3}=\binom{5}{5}=5\binom{1}{1}$ and $M\binom{1}{-2}=\binom{4-2}{2-6}=\binom{2}{-4}=2\binom{1}{-2}$. Also trace $=7=5+2$ and determinant $=10=5\times2$. (5 marks)

### Example 2: a $3\times3$ matrix with a repeated eigenvalue (7 marks)

Find the eigenvalues of $M$ with rows $(2,1,1)$, $(1,2,1)$, $(1,1,2)$, and find an eigenvector for each.

1. Subtract $\lambda$ from each diagonal entry:
$$M-\lambda I=\begin{pmatrix}2-\lambda&1&1\cr 1&2-\lambda&1\cr 1&1&2-\lambda\end{pmatrix}.$$ (B1)
2. Every row adds to $4-\lambda$, so add rows 2 and 3 to row 1 ($R_1\to R_1+R_2+R_3$) and pull out $(4-\lambda)$:
$$\det(M-\lambda I)=(4-\lambda)\det\begin{pmatrix}1&1&1\cr 1&2-\lambda&1\cr 1&1&2-\lambda\end{pmatrix}.$$ (M1)
3. Now $R_2\to R_2-R_1$ and $R_3\to R_3-R_1$ give a triangular determinant:
$$=(4-\lambda)\det\begin{pmatrix}1&1&1\cr 0&1-\lambda&0\cr 0&0&1-\lambda\end{pmatrix}=(4-\lambda)(1-\lambda)^2.$$ (A1)
So $\lambda=4$ and $\lambda=1$ (repeated).
4. For $\lambda=4$: $M-4I$ has rows $(-2,1,1)$, $(1,-2,1)$, $(1,1,-2)$. Adding all three rows gives zero, and the first two equations give $2x=y+z$ and $2y=x+z$; subtracting gives $3(x-y)=0$, so $x=y=z$. Choose
$$\mathbf{v}_1=\begin{pmatrix}1\cr 1\cr 1\end{pmatrix}.$$ (M1, A1)
5. For $\lambda=1$: $M-I$ has the row $(1,1,1)$ repeated three times, so the equation is $x+y+z=0$. This has two free choices, giving two independent eigenvectors, for example
$$\mathbf{v}_2=\begin{pmatrix}1\cr -1\cr 0\end{pmatrix}, \qquad \mathbf{v}_3=\begin{pmatrix}1\cr 0\cr -1\end{pmatrix}.$$ (M1, A1)
6. Check: $M\mathbf{v}_1=(4,4,4)=4\mathbf{v}_1$; $M\mathbf{v}_2=(2-1,1-2,1-1)=(1,-1,0)=1\mathbf{v}_2$; $M\mathbf{v}_3=(2-1,1-1,1-2)=(1,0,-1)=\mathbf{v}_3$. Trace $=6=4+1+1$ and $\det M=4=4\times1\times1$. (6 marks)

### Example 3: repeated eigenvalue with only one eigenvector (4 marks)

Find the eigenvalues and eigenvectors of $A=\begin{pmatrix}3&1\cr 0&3\end{pmatrix}$.

1. $A-\lambda I=\begin{pmatrix}3-\lambda&1\cr 0&3-\lambda\end{pmatrix}$, so $\det(A-\lambda I)=(3-\lambda)^2=0$. (M1, A1)
2. The only eigenvalue is $\lambda=3$ (repeated).
3. For $\lambda=3$: $A-3I$ has rows $(0,1)$ and $(0,0)$. The equation is $0x+y=0$, so $y=0$ and $x$ is free. Choose
$$\mathbf{v}=\binom{1}{0}.$$ (M1, A1)
4. Every eigenvector is a non-zero multiple of $\binom{1}{0}$, so there is only **one** independent eigenvector even though $\lambda=3$ counts twice. Check: $A\binom{1}{0}=\binom{3}{0}=3\binom{1}{0}$. (4 marks)

### Example 4: eigenvalues of a triangular matrix (3 marks)

Find the eigenvalues of $T$ with rows $(5,1,0)$, $(0,2,1)$, $(0,0,3)$ and an eigenvector for $\lambda=2$.

1. $T$ is upper triangular, so its eigenvalues are the diagonal entries: $\lambda=5,\ 2,\ 3$. (B1)
2. For $\lambda=2$: $T-2I$ has rows $(3,1,0)$, $(0,0,1)$, $(0,0,1)$. The third column gives $z=0$; the first row gives $3x+y=0$, so $y=-3x$. Choose
$$\mathbf{v}=\begin{pmatrix}1\cr -3\cr 0\end{pmatrix}.$$ (M1, A1)
3. Check: $T\mathbf{v}=(5-3,\ -6,\ 0)=(2,-6,0)=2\mathbf{v}$. (3 marks)

## Exam technique and mark-scheme wording

- **Command words.** *Find the eigenvalues and corresponding eigenvectors*: do both, and pair them up. *Show that $\lambda=2$ is an eigenvalue*: substitute $\lambda=2$ into $\det(M-\lambda I)$ and show it is $0$, or exhibit a non-zero $\mathbf{v}$ with $M\mathbf{v}=2\mathbf{v}$. *Deduce* or *hence*: use the eigenvalues you have just found, for example that $\det M$ is their product.
- **Mark scheme.** Typically B1 for writing $M-\lambda I$ correctly; M1 for the correct characteristic equation (the determinant set equal to $0$); A1 for correct eigenvalues; then M1 for solving $(M-\lambda I)\mathbf{v}=\mathbf{0}$ for an eigenvalue and A1 for a correct eigenvector. A $3\times3$ question is usually worth 5 to 7 marks.
- **Any non-zero multiple is accepted.** If the mark scheme prints $\binom{1}{1}$, then $\binom{2}{2}$ or $\binom{-1}{-1}$ is equally correct. Never write the zero vector.
- **Word the answer.** "The eigenvalue $\lambda=5$ has eigenvector $\binom{1}{1}$" (or "eigenvectors of the form $k\binom{1}{1}$, $k\ne0$"). This shows which eigenvector goes with which eigenvalue.
- **Show the determinant.** Write $\det(M-\lambda I)=\dots$ explicitly. If you simply quote the characteristic equation without the determinant, you can lose the first method mark.
- **Check with trace and determinant.** Sum and product of eigenvalues must equal trace and determinant. Do this silently; it catches almost every sign error.
- **Repeated roots.** When $\lambda$ is repeated, look at the single equation you get. If one equation remains (one row left), there are two free choices, so two independent eigenvectors; if two independent equations remain (like $y=0$ and $x$ free), there is only one.
- **AO2 reasoning.** A question may ask you to explain geometrically what an eigenvector means: "the matrix maps the line through the origin in the direction of $\mathbf{v}$ to itself, scaling lengths by $\lambda$".

## Common examiner mistakes

1. **Writing the zero vector as an eigenvector.** Correct: eigenvectors are non-zero; the zero vector satisfies $M\mathbf{v}=\lambda\mathbf{v}$ for every $\lambda$ and tells you nothing.
2. **Subtracting $\lambda$ from one diagonal entry only.** Correct: $M-\lambda I$ subtracts $\lambda$ from every diagonal entry.
3. **Confusing the eigenvalue with the eigenvector.** Correct: $\lambda$ is a scalar (a number) and $\mathbf{v}$ is a column vector.
4. **Giving only one eigenvector for a repeated eigenvalue that has two.** Correct: solve $(M-\lambda I)\mathbf{v}=\mathbf{0}$ fully. For $x+y+z=0$ there are two independent solutions, e.g. $\binom{1}{-1}{0}$ and $\binom{1}{0}{-1}$ (written as column vectors).
5. **Giving two eigenvectors for a repeated eigenvalue that has only one.** Correct: in Example 3, $y=0$ forces every eigenvector to be a multiple of $\binom{1}{0}$. Say so.
6. **Arithmetic or sign slip in the characteristic polynomial.** Correct: expand $(a-\lambda)(d-\lambda)-bc$ carefully; then check sum $=$ trace and product $=$ determinant.
7. **Setting $x=1$ when the eigenvector has $x=0$.** Correct: if the equations force $x=0$, put the free choice on another component, for example let $z=1$.
8. **Forgetting to pair eigenvectors with eigenvalues.** Correct: list $\lambda=5$ with $\binom{1}{1}$ and $\lambda=2$ with $\binom{1}{-2}$; a list of unrelated vectors earns no marks.

## Self-check quiz

1. Find the eigenvalues and corresponding eigenvectors of $A=\begin{pmatrix}5&2\cr 2&5\end{pmatrix}$.
2. Write down the eigenvalues and eigenvectors of $B=\begin{pmatrix}2&0\cr 0&-3\end{pmatrix}$.
3. Find the eigenvalues and corresponding eigenvectors of $M$ with rows $(2,1,0)$, $(1,2,0)$, $(0,0,5)$.
4. The matrix $C=\begin{pmatrix}a&2\cr 3&4\end{pmatrix}$ has $\lambda=1$ as an eigenvalue. Find the value of $a$.
5. Verify that $\binom{1}{-2}$ is an eigenvector of $D=\begin{pmatrix}4&1\cr 2&3\end{pmatrix}$ and state its eigenvalue.
6. Find the eigenvalues and eigenvectors of $E=\begin{pmatrix}2&3\cr 0&2\end{pmatrix}$.
7. $\binom{-1}{2}$ is an eigenvector of $F$ with eigenvalue $4$. Find $F\binom{-1}{2}$.
8. The eigenvalues of a matrix $G$ are $2$ and $5$. State the eigenvalues of $G^2$ and of $G^{-1}$.

```youtube
id: dKpiqEsHzR4
title: AQA A-Level Further Maths C10-02 Eigenvalues and Eigenvectors: Formalising Notation & Method
channel: TLMaths
```

## Self-check answers

1. $\det(A-\lambda I)=(5-\lambda)^2-4=\lambda^2-10\lambda+21=(\lambda-7)(\lambda-3)$, so $\lambda=7$ or $\lambda=3$. For $\lambda=7$: rows $(-2,2)$ and $(2,-2)$ give $y=x$, so $\binom{1}{1}$. For $\lambda=3$: rows $(2,2)$ and $(2,2)$ give $x+y=0$, so $\binom{1}{-1}$. Check $A\binom{1}{1}=\binom{7}{7}$ and $A\binom{1}{-1}=\binom{3}{-3}$. (M1, A1, A1, A1)
2. $B$ is diagonal, so its eigenvalues are the diagonal entries $2$ and $-3$. Eigenvectors: $\binom{1}{0}$ for $\lambda=2$ and $\binom{0}{1}$ for $\lambda=-3$, since $B\binom{1}{0}=2\binom{1}{0}$ and $B\binom{0}{1}=-3\binom{0}{1}$. (B1, B1)
3. The top-left $2\times2$ block is Example 1's matrix type: $(2-\lambda)^2-1=\lambda^2-4\lambda+3=(\lambda-3)(\lambda-1)$. The third diagonal entry $5$ is also an eigenvalue (the matrix is block triangular). Eigenvectors: for $\lambda=3$, $\binom{1}{1}{0}$ (written as a column); for $\lambda=1$, $\binom{1}{-1}{0}$; for $\lambda=5$, $\binom{0}{0}{1}$. Check each with $M\mathbf{v}=\lambda\mathbf{v}$. (M1, A1, A1, A1)
4. Put $\lambda=1$: $\det(C-I)=\det\begin{pmatrix}a-1&2\cr 3&3\end{pmatrix}=3(a-1)-6=0$, so $3a=9$ and $a=3$. Check: $C=\begin{pmatrix}3&2\cr 3&4\end{pmatrix}$ has $\det(C-I)=0$. (M1, A1)
5. $D\binom{1}{-2}=\binom{4-2}{2-6}=\binom{2}{-4}=2\binom{1}{-2}$, so it is an eigenvector with eigenvalue $2$. (M1, A1)
6. $\det(E-\lambda I)=(2-\lambda)^2=0$, so $\lambda=2$ (repeated). $E-2I$ has rows $(0,3)$ and $(0,0)$, giving $y=0$ and $x$ free. Only one independent eigenvector, $\binom{1}{0}$; every eigenvector is a non-zero multiple of it. (M1, A1, A1)
7. $F\binom{-1}{2}=4\binom{-1}{2}=\binom{-4}{8}$. (M1, A1)
8. Eigenvalues of $G^2$ are $2^2=4$ and $5^2=25$. Since $\det G=10\ne0$, $G^{-1}$ exists and its eigenvalues are $\frac12$ and $\frac15$. (M1, A1, A1)
