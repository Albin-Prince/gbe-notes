**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C2.

## What you need to know

**Analogy:** the zero matrix is the "add nothing" card in a game, and the identity matrix is the "do nothing" move card. Adding the zero matrix changes nothing, and multiplying by the identity matrix leaves every matrix as it was, just as adding 0 or multiplying by 1 does for ordinary numbers.

As in note C1, a matrix is written by listing its rows in double brackets: $((1,0),(0,1))$ has first row $(1,0)$ and second row $(0,1)$.

### 1. The zero matrix

The **zero matrix** $O$ is the matrix in which every entry is 0. A zero matrix can have any order, and you must choose the order that fits the calculation.

- $A+O=O+A=A$: the zero matrix is the **additive identity**.
- $A-A=O$: subtract a matrix from itself to get the zero matrix.
- $kO=O$ for every number $k$.
- $AO=O$ and $OA=O$ whenever the products are defined (the answer is a zero matrix of the appropriate order).

For example, for $A=((2,1),(3,-1))$ and $O=((0,0),(0,0))$:

$$A+O=((2,1),(3,-1))=A$$

### 2. The identity matrix

The **identity matrix** $I$ is the square matrix with 1s on the leading diagonal (top left to bottom right) and 0s everywhere else:

$$I_2=((1,0),(0,1)),\qquad I_3=((1,0,0),(0,1,0),(0,0,1))$$

For any matrix $A$ whose order allows the product:

$$AI=IA=A$$

The size of $I$ must match: a $2\times3$ matrix needs $I_2$ on the right and $I_3$ on the left, so $AI_2=A$ and $I_3A=A$.

**Numbered check that $AI=A$ for a $2\times2$ matrix:**

1. Take $A=((a,b),(c,d))$ and $I=((1,0),(0,1))$.
2. Top-left entry of $AI$: $a(1)+b(0)=a$. Top-right: $a(0)+b(1)=b$.
3. Bottom-left: $c(1)+d(0)=c$. Bottom-right: $c(0)+d(1)=d$.
4. So $AI=((a,b),(c,d))=A$.

### 3. The identity as a transformation

The matrix $I_2$ sends every point $(x,y)$ to itself:

$$((1,0),(0,1))((x),(y))=((x),(y))$$

So the identity transformation is the "do nothing" transformation. Every point in the plane is an **invariant point**, and every line is an invariant line.

A matrix of the form $kI=((k,0),(0,k))$ is a stretch by factor $k$ in both directions at once (an enlargement from the origin). It commutes with every $2\times2$ matrix: $A(kI)=kA=(kI)A$.

### 4. The identity and inverses

The **inverse** of a square matrix $A$ is a matrix $A^{-1}$ with

$$AA^{-1}=A^{-1}A=I$$

For a $2\times2$ matrix $A=((a,b),(c,d))$, $\det A=ad-bc$, and if $\det A\ne0$:

$$A^{-1}=\frac{1}{ad-bc}((d,-b),(-c,a))$$

If $\det A=0$ the matrix is **singular** and has no inverse. The identity is the "1" of matrix algebra: an inverse undoes the matrix, and multiplying a matrix by its inverse gives $I$.

### 5. Using $I$ and $O$ in matrix equations

Treat $I$ as a matrix, not as a number: you may only add or subtract $I$ from a matrix of the same order, and $kI$ means $k$ on the diagonal and 0 elsewhere.

**Numbered method for solving $2X+I=A$:**

1. Subtract $I$ from both sides: $2X=A-I$ (use the order of $A$ for $I$).
2. Subtract entry by entry, taking 1 off each diagonal entry.
3. Divide every entry by 2.

### 6. Idempotent and zero-product facts

- If $A^2=A$, the matrix $A$ is **idempotent**; $I$ and $O$ are the simplest examples.
- $AB=O$ does **not** force $A=O$ or $B=O$. For example $((1,0),(0,0))((0,0),(0,1))=((0,0),(0,0))$.
- A polynomial in a matrix uses $I$ for the constant term: $A^2-5A+10I$ means $A^2-5A$ plus the matrix $10I$.

## Key terms

| Term | Meaning |
| --- | --- |
| Zero matrix $O$ | Matrix in which every entry is 0 |
| Additive identity | $O$, because $A+O=O+A=A$ |
| Identity matrix $I$ | Square matrix with 1s on the leading diagonal and 0s elsewhere |
| Multiplicative identity | $I$, because $AI=IA=A$ |
| Leading diagonal | Entries $a_{11},a_{22},a_{33},\dots$ |
| $kI$ | Matrix with $k$ on the leading diagonal and 0s elsewhere |
| Inverse $A^{-1}$ | Matrix with $AA^{-1}=A^{-1}A=I$ |
| Singular matrix | Square matrix with $\det A=0$ and no inverse |
| Determinant of a $2\times2$ matrix | $\det((a,b),(c,d))=ad-bc$ |
| Idempotent matrix | Matrix with $A^2=A$ |
| Invariant point | Point unchanged by the transformation, $M\mathbf{x}=\mathbf{x}$ |
| Matrix polynomial | Expression such as $A^2-5A+10I$ using $I$ for the constant |

## Worked examples

### Example 1 (Multiplying by $I$ and adding $O$)

$A=((2,-1),(3,5))$. Find $AI$, $IA$ and $A+O$.

1. $AI=((2(1)+(-1)(0),\ 2(0)+(-1)(1)),(3(1)+5(0),\ 3(0)+5(1)))=((2,-1),(3,5))$ (M1, A1).
2. $IA=((1(2)+0(3),\ 1(-1)+0(5)),(0(2)+1(3),\ 0(-1)+1(5)))=((2,-1),(3,5))$ (A1).
3. $A+O=((2+0,-1+0),(3+0,5+0))=((2,-1),(3,5))$ (B1).
So $AI=IA=A$ and $A+O=A$, as the rules say.

### Example 2 (Solving an equation with $I$)

Solve $2X+I=((7,4),(-2,6))$ for the $2\times2$ matrix $X$.

1. Subtract $I_2$: $2X=((7,4),(-2,6))-((1,0),(0,1))$ (M1, taking 1 off each diagonal entry).
2. $2X=((6,4),(-2,5))$ (A1).
3. Divide by 2: $X=((3,2),(-1,2.5))$ (A1).
4. Check: $2X+I=((7,4),(-2,6))$ (B1).

### Example 3 (Inverse and the identity)

$A=((2,5),(1,3))$. Find $A^{-1}$ and show that $AA^{-1}=I$.

1. $\det A=(2)(3)-(5)(1)=6-5=1$ (M1).
2. $A^{-1}=\frac{1}{1}((3,-5),(-1,2))=((3,-5),(-1,2))$ (A1: swap the diagonal entries and change the signs of the off-diagonal entries).
3. Multiply: top-left $2(3)+5(-1)=1$; top-right $2(-5)+5(2)=0$; bottom-left $1(3)+3(-1)=0$; bottom-right $1(-5)+3(2)=1$ (M1).
4. So $AA^{-1}=((1,0),(0,1))=I_2$ (A1).

### Example 4 (A matrix polynomial using $I$)

$M=((4,-2),(3,1))$. Show that $M^2-5M+10I=O$.

1. $M^2=((4(4)+(-2)(3),\ 4(-2)+(-2)(1)),(3(4)+1(3),\ 3(-2)+1(1)))=((10,-10),(15,-5))$ (M1).
2. $5M=((20,-10),(15,5))$ (B1) and $10I=((10,0),(0,10))$ (B1).
3. $M^2-5M=((10-20,\ -10+10),(15-15,\ -5-5))=((-10,0),(0,-10))$ (M1).
4. Add $10I$: $((-10+10,0),(0,-10+10))=((0,0),(0,0))=O$ (A1).

## Exam technique and mark-scheme wording

- Always state the order of $I$ or $O$ you are using when the question involves non-square matrices: "using $I_2$".
- In inverse questions, show the determinant calculation first: it earns a method mark and tells you whether the matrix is singular.
- When a question says "show that $AA^{-1}=I$", multiply out all four entries and state the result as $I_2$.
- For "explain" questions on $AB=O$, a counterexample with two non-zero matrices earns the mark; a numerical example is enough.
- Write $10I$ rather than $10$ when the constant term multiplies a matrix; a bare number cannot be added to a matrix.
- AO2 marks come from explaining that $I$ is the identity for multiplication and $O$ is the identity for addition, and that a matrix equation needs matching orders.

## Common examiner mistakes

1. **Adding a number to a matrix.** $A+3$ is meaningless; the matrix form is $A+3I$ (with matching order).
2. **Using the wrong size identity.** For a $2\times3$ matrix, $I_2$ goes on the right and $I_3$ on the left.
3. **Forgetting to change the sign of the off-diagonal entries** when writing a $2\times2$ inverse.
4. **Dividing the determinant the wrong way.** $A^{-1}$ multiplies by $\frac{1}{\det A}$; do not divide the determinant by the entries.
5. **Assuming $AB=O$ means $A=O$ or $B=O$.** Matrices can be non-zero and still multiply to the zero matrix.
6. **Treating $O$ and $I$ as the same "do nothing" matrix.** $O$ changes sums, $I$ changes products: $A+O=A$ but $AO=O$, not $A$.
7. **Leaving the constant term as a scalar in a matrix polynomial.** Write $10I$ so that every term is a matrix.
8. **Saying $I$ is invariant under everything without checking the order.** $AI$ only exists when the dimensions match.

## Self-check quiz

1. Write down $I_2$ and $I_3$.
2. $A=((3,-1),(2,4))$. Find $A+O$ and $AI_2$.
3. Solve $X-3I=B$ where $B=((5,2),(-1,4))$.
4. $A=((2,1),(3,-1))$ and $O=((0,0),(0,0))$. Find $AO$.
5. $A=((2,5),(1,3))$. Find $A^{-1}$ and verify $AA^{-1}=I$.
6. $M=((2,0),(0,2))$. Find $M^2$ and write it as a multiple of $I$.
7. Are these statements true or false? (a) For every $2\times2$ matrix $A$, $AI=IA=A$. (b) If $AB=O$ then $A=O$ or $B=O$. Give a reason or counterexample.
8. $B=((4,a),(b,-1))$ satisfies $BI=((4,3),(2,-1))$. Find $a$ and $b$.

```youtube
id: mOUhGvsLEDY
title: A-Level Further Maths: C2-01 Matrices: Using the Zero Matrix
channel: TLMaths
```

```youtube
id: QpjEyyYSBq8
title: A-Level Further Maths: C2-02 Matrices: Using the Identity Matrix
channel: TLMaths
```

## Self-check answers

1. $I_2=((1,0),(0,1))$ and $I_3=((1,0,0),(0,1,0),(0,0,1))$ (B1 each).
2. $A+O=((3,-1),(2,4))=A$ (B1); $AI_2=((3,-1),(2,4))=A$ (B1).
3. $X=B+3I=((5,2),(-1,4))+((3,0),(0,3))=((8,2),(-1,7))$ (M1 for adding $3I$, A1).
4. $AO=((2(0)+1(0),\ 2(0)+1(0)),(3(0)+(-1)(0),\ 3(0)+(-1)(0)))=((0,0),(0,0))=O$ (B1).
5. $\det A=2(3)-5(1)=1$ (M1), so $A^{-1}=((3,-5),(-1,2))$ (A1). Then $AA^{-1}=((6-5,\ -10+10),(3-3,\ -5+6))=((1,0),(0,1))=I_2$ (M1, A1).
6. $M^2=((2(2)+0,\ 0+0),(0+0,\ 0+2(2)))=((4,0),(0,4))=4I_2$ (M1, A1).
7. (a) True: $I$ is the multiplicative identity, so $AI=IA=A$ for every $2\times2$ matrix (B1). (b) False: $A=((1,0),(0,0))$ and $B=((0,0),(0,1))$ are both non-zero but $AB=((0,0),(0,0))=O$ (B1 for the counterexample).
8. $BI=B$ for $2\times2$ $I$, so $B=((4,3),(2,-1))$, giving $a=3$ and $b=2$ (B1, B1).
