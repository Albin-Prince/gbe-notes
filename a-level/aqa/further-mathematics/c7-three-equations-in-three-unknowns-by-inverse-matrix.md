**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C7.

## What you need to know

**Analogy:** a matrix equation $A\mathbf{x}=\mathbf{b}$ is a locked box that holds the unknowns. The inverse matrix $A^{-1}$ is the key. Turn the key once on the left, and the box opens to give $\mathbf{x}=A^{-1}\mathbf{b}$.

### 1. From three equations to one matrix equation

A system of three linear equations in three unknowns $x,y,z$ has the form
$$a_1x+b_1y+c_1z=d_1,\quad a_2x+b_2y+c_2z=d_2,\quad a_3x+b_3y+c_3z=d_3.$$
Collect the coefficients into a $3\times3$ **coefficient matrix** $A$, the unknowns into a column vector $\mathbf{x}$ and the right-hand sides into a column vector $\mathbf{b}$:
$$A=\begin{pmatrix}a_1 & b_1 & c_1 \cr a_2 & b_2 & c_2 \cr a_3 & b_3 & c_3\end{pmatrix},\quad \mathbf{x}=\begin{pmatrix}x \cr y \cr z\end{pmatrix},\quad \mathbf{b}=\begin{pmatrix}d_1 \cr d_2 \cr d_3\end{pmatrix}.$$
Each row of $A$ times $\mathbf{x}$ gives one left-hand side, so the whole system is the single equation $A\mathbf{x}=\mathbf{b}$. A $3\times3$ system and a $3\times3$ inverse are therefore the same calculation seen from two sides.

### 2. Why the inverse solves it

Multiply both sides of $A\mathbf{x}=\mathbf{b}$ on the **left** by $A^{-1}$:
$$A^{-1}A\mathbf{x}=A^{-1}\mathbf{b}.$$
$A^{-1}A=I$, the identity matrix, and $I\mathbf{x}=\mathbf{x}$, so
$$\mathbf{x}=A^{-1}\mathbf{b}.$$
This is valid only when $A^{-1}$ exists, that is when $\det A\ne0$. If $\det A=0$ then $A$ is **singular** and has no inverse; the system has either no solution or infinitely many solutions, and the inverse method cannot be used. Order matters: $A^{-1}$ must be on the left, because matrix multiplication is not commutative.

### 3. The determinant of a $3\times3$ matrix

Expand along the first row with the sign pattern $+,-,+$:
$$\det A=a(ei-fh)-b(di-fg)+c(dh-eg).$$
Each bracket is a $2\times2$ determinant: $\begin{pmatrix}e & f \cr h & i\end{pmatrix}$ for $a$, $\begin{pmatrix}d & f \cr g & i\end{pmatrix}$ for $b$, $\begin{pmatrix}d & e \cr g & h\end{pmatrix}$ for $c$. The same sign pattern works along any row or column: $\begin{pmatrix}+ & - & + \cr - & + & - \cr + & - & +\end{pmatrix}$.

### 4. Minors and cofactors

The **minor** of the entry in row $i$, column $j$ is the $2\times2$ determinant left when you delete row $i$ and column $j$. The **cofactor** $C_{ij}$ is the minor multiplied by $(-1)^{i+j}$:
$$C_{ij}=(-1)^{i+j}\times(\text{minor}_{ij}).$$
So the cofactor $C_{12}$ of the first row is $-(\text{minor}_{12})$ and $C_{23}$ is $-(\text{minor}_{23})$. The nine cofactors form the **cofactor matrix** $C$.

### 5. The adjugate

The **adjugate** (also called the adjoint) is the transpose of the cofactor matrix:
$$\operatorname{adj}A=C^{T},\quad\text{so }(\operatorname{adj}A)_{ij}=C_{ji}.$$
The transpose step is the one students forget: row 1 of the adjugate is column 1 of the cofactor matrix.

### 6. The inverse of a $3\times3$ matrix

When $\det A\ne0$,
$$A^{-1}=\frac{1}{\det A}\operatorname{adj}A.$$
Keep the scalar $\frac{1}{\det A}$ outside and multiply at the end. Checks: $AA^{-1}=A^{-1}A=I$, and $\det(A^{-1})=\frac{1}{\det A}$.

### 7. Method: solving a $3\times3$ system by inverse matrix

1. Write the system as $A\mathbf{x}=\mathbf{b}$ and check that each row matches its equation.
2. Find $\det A$ by expanding along a convenient row or column.
3. If $\det A=0$, stop: $A$ is singular, so there is no unique solution. Check consistency separately.
4. Find all nine cofactors, keeping the sign pattern, and write the cofactor matrix $C$.
5. Transpose $C$ to get $\operatorname{adj}A$.
6. Write $A^{-1}=\frac{1}{\det A}\operatorname{adj}A$.
7. Multiply $\mathbf{x}=A^{-1}\mathbf{b}$; combine the scalar $\frac{1}{\det A}$ at the end.
8. Check the answer in the original three equations.

### 8. When the determinant is zero

If $\det A=0$, eliminate unknowns to test consistency. A row such as $(0\ 0\ 0 \mid c)$ with $c\ne0$ means no solution (the equations contradict each other). If no such row appears, the equations are dependent and there are infinitely many solutions, written with a parameter. Note that $\det A=0$ alone does not tell you which case applies.

### 9. Useful inverse properties

$$(AB)^{-1}=B^{-1}A^{-1},\qquad (A^{T})^{-1}=(A^{-1})^{T},\qquad (A^{-1})^{-1}=A.$$
The first reverses the order of the product, like taking off socks and shoes: the shoes come off first.

## Key terms

| Term | Meaning |
| --- | --- |
| Coefficient matrix | The $3\times3$ matrix $A$ of the coefficients of $x,y,z$ in the system |
| Column vector | A single column holding the unknowns $\mathbf{x}$ or constants $\mathbf{b}$ |
| Determinant | The number $\det A$; non-zero means the matrix has an inverse |
| Minor | The $2\times2$ determinant left after deleting a row and a column |
| Cofactor | A signed minor: minor times $(-1)^{i+j}$ |
| Sign pattern | The checkerboard of signs attached to cofactors of a $3\times3$ matrix |
| Cofactor matrix | The $3\times3$ matrix $C$ of all nine cofactors |
| Adjugate | The transpose $C^{T}$ of the cofactor matrix |
| Singular | $\det A=0$: no inverse exists |
| Non-singular | $\det A\ne0$: the inverse exists |
| Inverse matrix | $A^{-1}=\frac{1}{\det A}\operatorname{adj}A$, with $AA^{-1}=I$ |
| Identity matrix | $I$, with 1s on the diagonal and 0s elsewhere; $AI=IA=A$ |
| Consistent system | A system that has at least one solution |
| Dependence | When one equation or row is a combination of the others |

## Worked examples

### Example 1 (7 marks)

Find the inverse of $A=\begin{pmatrix}1 & 2 & 3 \cr 2 & -1 & 1 \cr 3 & 1 & -1\end{pmatrix}$ and hence solve the system $x+2y+3z=14$, $2x-y+z=3$, $3x+y-z=2$.

1. Expand along row 1 (M1):
$$\det A=1\bigl((-1)(-1)-1\cdot1\bigr)-2\bigl(2(-1)-1\cdot3\bigr)+3\bigl(2\cdot1-(-1)3\bigr)=0+10+15=25.$$
Since $\det A\ne0$, $A$ is non-singular (A1).
2. Compute the nine cofactors (M1 for at least four correct; A1 for all correct):
$$C_{11}=0,\ C_{12}=5,\ C_{13}=5;\qquad C_{21}=5,\ C_{22}=-10,\ C_{23}=5;\qquad C_{31}=5,\ C_{32}=5,\ C_{33}=-5.$$
3. Transpose the cofactor matrix to get the adjugate, so
$$A^{-1}=\frac{1}{25}\begin{pmatrix}0 & 5 & 5 \cr 5 & -10 & 5 \cr 5 & 5 & -5\end{pmatrix}$$ (A1).
4. Write the system as $A\mathbf{x}=\mathbf{b}$ with $\mathbf{b}=\begin{pmatrix}14 \cr 3 \cr 2\end{pmatrix}$, so
$$\mathbf{x}=\frac{1}{25}\begin{pmatrix}0 & 5 & 5 \cr 5 & -10 & 5 \cr 5 & 5 & -5\end{pmatrix}\begin{pmatrix}14 \cr 3 \cr 2\end{pmatrix}=\frac{1}{25}\begin{pmatrix}0+15+10 \cr 70-30+10 \cr 70+15-10\end{pmatrix}=\frac{1}{25}\begin{pmatrix}25 \cr 50 \cr 75\end{pmatrix}=\begin{pmatrix}1 \cr 2 \cr 3\end{pmatrix}$$ (M1, A1).
5. Check: $1+2(2)+3(3)=14$, $2(1)-2+3=3$, $3(1)+2-3=2$. All correct.

### Example 2 (4 marks)

The system $x+y+z=3$, $x-y+z=1$, $2x+2z=5$ has coefficient matrix $A=\begin{pmatrix}1 & 1 & 1 \cr 1 & -1 & 1 \cr 2 & 0 & 2\end{pmatrix}$. Show that $A$ is singular and describe the solutions.

1. $\det A=1(-2-0)-1(2-2)+1(0+2)=-2+0+2=0$ (M1, A1). So $A$ is singular and there is no unique solution; the inverse method cannot be used.
2. Equation 1 plus equation 2 gives $2x+2z=4$, that is $x+z=2$. Equation 3 says $2x+2z=5$, that is $x+z=2.5$, which contradicts $x+z=2$ (M1).
3. Hence the system is inconsistent and has no solution (A1).

### Example 3 (5 marks)

The matrix $A=\begin{pmatrix}1 & 1 & k \cr 1 & 2 & 3 \cr 1 & 4 & 9\end{pmatrix}$ represents the coefficients of a three-equation system. Find the value of $k$ for which $A$ is singular.

1. Expand along the first row (M1):
$$\det A=1(18-12)-1(9-3)+k(4-2)=6-6+2k=2k.$$
2. Set $\det A=0$: $2k=0$, so $k=0$ (A1).
3. When $k=0$ the matrix is singular and the system has either no solution or infinitely many solutions (A1). Test consistency with the actual right-hand side before deciding which case applies (M1, A1 for a correct full check).

## Exam technique and mark-scheme wording

- The command word decides the method. "Using an inverse matrix" or "by finding $A^{-1}$" means you must show the determinant, the cofactors and the adjugate. A pure elimination solution earns little or no credit there.
- State the matrix equation $A\mathbf{x}=\mathbf{b}$ explicitly and define $A$, $\mathbf{x}$ and $\mathbf{b}$. A correctly formed matrix is often a method mark (M1).
- Write "$\det A=25\ne0$, so $A$ is non-singular and $A^{-1}$ exists" before finding the inverse. This sentence earns the explanation mark when the question asks whether the system has a unique solution.
- Show the cofactor matrix or at least four cofactors; an unsupported inverse loses method marks (M1). The adjugate and the final inverse earn accuracy marks (A1).
- Give exact answers in fraction form, for example $\mathbf{x}=\begin{pmatrix}\frac{3}{5} \cr \frac{6}{5} \cr 1\end{pmatrix}$, unless the question asks for decimals. Do not round a $3\times3$ inverse to 3 s.f. before multiplying: the error grows.
- When $\det A=0$, do not stop at "no solution". Show elimination or a contradiction, and say whether the system is consistent. "The equations are dependent" or "the system is inconsistent" is the wording AQA looks for.
- For "hence" questions, use the inverse you just found; for "show that" questions, end with the bracketed statement as written in the question.
- Standard phrasing for a conclusion: "Since $\det A\ne0$, the matrix is non-singular, so the system has the unique solution $\mathbf{x}=\ldots$".

## Common examiner mistakes

1. **Wrong cofactor signs.** Forgetting $(-1)^{i+j}$ turns the inverse into the wrong matrix. Always write the sign pattern first and check every sign.
2. **Forgetting to transpose.** Writing $A^{-1}=\frac{1}{\det A}C$ instead of $\frac{1}{\det A}C^{T}$ is the commonest $3\times3$ inverse error.
3. **Dividing entry by entry before multiplying.** The scalar $\frac{1}{\det A}$ multiplies the whole matrix. Keep it outside, multiply $\operatorname{adj}A$ by $\mathbf{b}$, then divide.
4. **Arithmetic slips in the determinant.** Sign errors inside a bracket, or using a wrong entry, give a wrong determinant. Expand along a row containing a zero when one exists, and check by expanding along another row.
5. **Multiplying on the wrong side.** $\mathbf{x}=A^{-1}\mathbf{b}$ is correct; $\mathbf{b}A^{-1}$ is meaningless for column vectors.
6. **Assuming $\det A=0$ means no solution.** A singular matrix can still give a consistent system with infinitely many solutions. Test consistency before saying "no solution".
7. **Ignoring the requirement to use an inverse.** Checking the answer is always right, but for "using an inverse matrix" questions the marks are for the inverse, not for the check.
8. **Mixing up the order of unknowns.** The columns of $A$ must follow the order $x,y,z$ used in $\mathbf{x}$; a swapped column gives a wrong solution that fails the check.

## Self-check quiz

1. Find $\det\begin{pmatrix}2 & 1 & 0 \cr 1 & 3 & 1 \cr 0 & 1 & 2\end{pmatrix}$.
2. Write the system $x+2y-z=4$, $3x-y+z=0$, $2x+y+2z=7$ in the form $A\mathbf{x}=\mathbf{b}$.
3. Find $\det\begin{pmatrix}1 & 2 & 3 \cr 0 & 1 & 4 \cr 5 & 6 & 0\end{pmatrix}$ and say whether the matrix has an inverse.
4. For $M=\begin{pmatrix}1 & -1 & 2 \cr 4 & 0 & 3 \cr 2 & 1 & 5\end{pmatrix}$, find the cofactor $C_{32}$.
5. A $3\times3$ matrix $A$ has $\det A=5$. Find $\det(A^{-1})$.
6. The coefficient matrix of a $3\times3$ system has $\det A=0$. What can you say about the solutions?
7. Given $A^{-1}=\begin{pmatrix}2 & -1 \cr 3 & 1\end{pmatrix}$ and $\mathbf{b}=\begin{pmatrix}4 \cr 5\end{pmatrix}$, solve $A\mathbf{x}=\mathbf{b}$.
8. Using $A^{-1}=\frac{1}{25}\begin{pmatrix}0 & 5 & 5 \cr 5 & -10 & 5 \cr 5 & 5 & -5\end{pmatrix}$, solve $A\mathbf{x}=\mathbf{b}$ with $\mathbf{b}=\begin{pmatrix}6 \cr 1 \cr 2\end{pmatrix}$.

```youtube
id: KGWn8V6fC6I
title: A-Level Further Maths: C7-04 Simultaneous Equations: Three Equations
channel: TLMaths
```

## Self-check answers

1. Expand row 1: $2(6-1)-1(2-0)+0=10-2=8$.
2. $A=\begin{pmatrix}1 & 2 & -1 \cr 3 & -1 & 1 \cr 2 & 1 & 2\end{pmatrix}$, $\mathbf{x}=\begin{pmatrix}x \cr y \cr z\end{pmatrix}$, $\mathbf{b}=\begin{pmatrix}4 \cr 0 \cr 7\end{pmatrix}$.
3. Expand row 1: $1(0-24)-2(0-20)+3(0-5)=-24+40-15=1$. Since $\det=1\ne0$, the matrix is non-singular and has an inverse.
4. Delete row 3 and column 2: minor $\det\begin{pmatrix}1 & 2 \cr 4 & 3\end{pmatrix}=3-8=-5$. Sign $(-1)^{3+2}=-1$, so $C_{32}=-1\times(-5)=5$.
5. $\det(A^{-1})=\frac{1}{\det A}=\frac{1}{5}$.
6. $A$ is singular, so it has no inverse. The system has no unique solution: it is either inconsistent (no solution) or has infinitely many solutions.
7. $\mathbf{x}=A^{-1}\mathbf{b}=\begin{pmatrix}2 & -1 \cr 3 & 1\end{pmatrix}\begin{pmatrix}4 \cr 5\end{pmatrix}=\begin{pmatrix}8-5 \cr 12+5\end{pmatrix}=\begin{pmatrix}3 \cr 17\end{pmatrix}$.
8. $\mathbf{x}=\frac{1}{25}\begin{pmatrix}0 & 5 & 5 \cr 5 & -10 & 5 \cr 5 & 5 & -5\end{pmatrix}\begin{pmatrix}6 \cr 1 \cr 2\end{pmatrix}=\frac{1}{25}\begin{pmatrix}0+5+10 \cr 30-10+10 \cr 30+5-10\end{pmatrix}=\frac{1}{25}\begin{pmatrix}15 \cr 30 \cr 25\end{pmatrix}=\begin{pmatrix}\frac{3}{5} \cr \frac{6}{5} \cr 1\end{pmatrix}$. Check: $\frac{3}{5}+\frac{12}{5}+3=6$; $\frac{6}{5}-\frac{6}{5}+1=1$; $3+\frac{6}{5}-1=2$.
