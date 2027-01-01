**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C1.

## What you need to know

**Analogy:** a matrix is like a spreadsheet of numbers. Adding two matrices adds cell by cell. Multiplying two matrices is like a recipe: each row of the first sheet says how much of each ingredient you need, and each column of the second sheet says what each ingredient does, so the two are combined row by row.

In these notes a matrix is written by listing its rows in double brackets. For example, $A=((1,2),(3,4))$ has first row $(1,2)$ and second row $(3,4)$; in the usual box form it is a $2\times2$ block of numbers. This row-list way of writing keeps every calculation easy to read.

### 1. What a matrix is

A **matrix** is a rectangular array of numbers. Its **order** is its number of rows times its number of columns: $m\times n$ means $m$ rows and $n$ columns.

- A matrix with the same number of rows and columns is **square**.
- The entry in row $i$, column $j$ is written $a_{ij}$. In $A=((1,2),(3,4))$ we have $a_{12}=2$ and $a_{21}=3$.
- Two matrices are **equal** only when they have the same order and every matching entry is equal.
- A $2\times1$ matrix, such as $((x),(y))$, is also called a column vector and is written in the notes as the point $(x,y)$.

### 2. Addition and subtraction

Matrices can be added or subtracted only when they have the **same order**. Add or subtract matching entries:

$$((a,b),(c,d))+((e,f),(g,h))=((a+e,\ b+f),(c+g,\ d+h))$$

So for $A=((2,-1),(3,0))$ and $B=((1,2),(-1,4))$:

$$A+B=((3,1),(2,4))$$

A matrix of order $2\times3$ can never be added to one of order $3\times2$.

### 3. Scalar multiples

A **scalar** is just a number. Multiplying a matrix by a scalar $k$ multiplies every entry by $k$:

$$k((a,b),(c,d))=((ka,kb),(kc,kd))$$

The rules $k(A+B)=kA+kB$ and $(k+l)A=kA+lA$ hold for all conformable matrices.

### 4. Matrix multiplication

To find the product $AB$, the number of **columns of $A$** must equal the number of **rows of $B$**. If $A$ is $m\times n$ and $B$ is $n\times p$, then $AB$ is $m\times p$.

**Numbered method for one entry:**

1. Write the row of $A$ and the column of $B$ side by side.
2. Multiply matching entries and add the results.
3. Put the answer in the row of $A$ and the column of $B$ that you used.

For $A=((2,-1),(3,0))$ and $B=((1,2),(-1,4))$, the top-left entry of $AB$ is (row 1 of $A$) times (column 1 of $B$):

$$(2)(1)+(-1)(-1)=2+1=3$$

### 5. Key properties of matrix multiplication

- **Not commutative:** in general $AB\ne BA$. Sometimes one side is not even defined.
- **Associative:** $(AB)C=A(BC)$ when the orders allow it.
- **Distributive:** $A(B+C)=AB+AC$ and $(A+B)C=AC+BC$.
- **Powers:** $A^2=AA$, $A^3=AAA$, and so on, only for square matrices.
- Multiplying by the identity matrix $I$ leaves a matrix unchanged: $AI=IA=A$ (see C2).

### 6. Matrices as transformations

A $2\times2$ matrix $M$ acts on a position vector $\mathbf{x}$ to give a new point $M\mathbf{x}$. For example, $M=((0,-1),(1,0))$ sends $(1,0)$ to $(0,1)$, a $90^\circ$ anticlockwise rotation about the origin.

If transformation $A$ is followed by transformation $B$, the combined matrix is $BA$ (the second one goes on the left).

**Numbered method for successive transformations:**

1. Write the matrix for the first transformation, then the matrix for the second.
2. Multiply them in reverse order: second times first.
3. Apply the single combined matrix to the point.

### 7. Finding unknown entries

If two matrices are equal, their matching entries are equal. This turns a matrix equation into ordinary simultaneous equations, which you solve one entry at a time.

## Key terms

| Term | Meaning |
| --- | --- |
| Matrix | A rectangular array of numbers |
| Order | Rows $\times$ columns of a matrix |
| Element $a_{ij}$ | The entry in row $i$ and column $j$ |
| Square matrix | A matrix with equal numbers of rows and columns |
| Conformable | Two matrices have orders that allow the product to be found |
| Scalar multiple $kA$ | Every entry of $A$ multiplied by the number $k$ |
| Product $AB$ | Matrix whose $(i,j)$ entry is row $i$ of $A$ times column $j$ of $B$ |
| Transpose | Matrix with rows and columns swapped |
| Non-commutative | $AB$ usually differs from $BA$ |
| Associative | $(AB)C=A(BC)$ |
| Power $A^n$ | $A$ multiplied by itself $n$ times (square $A$ only) |
| Position vector | Column vector giving the coordinates of a point |
| Transformation matrix | $2\times2$ or $3\times3$ matrix acting on position vectors |
| Invariant point | A point that is unchanged by a transformation, $M\mathbf{x}=\mathbf{x}$ |

## Worked examples

### Example 1 (Addition, subtraction and scalar multiple)

Given $A=((2,-1),(3,0))$ and $B=((1,2),(-1,4))$, find $2A-B$.

1. $2A=((4,-2),(6,0))$ (M1: every entry multiplied by 2).
2. Subtract matching entries of $B$: $2A-B=((4-1,\ -2-2),(6-(-1),\ 0-4))$ (M1).
3. $2A-B=((3,-4),(7,-4))$ (A1).

Both matrices are $2\times2$, so the calculation is allowed.

### Example 2 (Products $AB$ and $BA$)

With the same $A=((2,-1),(3,0))$ and $B=((1,2),(-1,4))$, find $AB$ and $BA$.

For $AB$, the left factor is $2\times2$ and the right factor is $2\times2$, so the product is $2\times2$.

- Top-left: $2(1)+(-1)(-1)=3$.
- Top-right: $2(2)+(-1)(4)=0$.
- Bottom-left: $3(1)+0(-1)=3$.
- Bottom-right: $3(2)+0(4)=6$.

So $AB=((3,0),(3,6))$ (M1 for two correct entries, A1 for all four).

For $BA$:

- Top-left: $1(2)+2(3)=8$.
- Top-right: $1(-1)+2(0)=-1$.
- Bottom-left: $(-1)(2)+4(3)=10$.
- Bottom-right: $(-1)(-1)+4(0)=1$.

So $BA=((8,-1),(10,1))$ (M1, A1). Since $((3,0),(3,6))\ne((8,-1),(10,1))$, the products differ: $AB\ne BA$ (E1 for the conclusion).

### Example 3 (A product that is not square)

Given $P=((1,-2,3),(0,4,-1))$, order $2\times3$, and $Q=((2,1),(-1,0),(3,-2))$, order $3\times2$, find $PQ$.

1. Columns of $P$ equal 3 and rows of $Q$ equal 3, so $PQ$ is defined and has order $2\times2$.
2. Top-left: $1(2)+(-2)(-1)+3(3)=2+2+9=13$.
3. Top-right: $1(1)+(-2)(0)+3(-2)=1+0-6=-5$.
4. Bottom-left: $0(2)+4(-1)+(-1)(3)=0-4-3=-7$.
5. Bottom-right: $0(1)+4(0)+(-1)(-2)=0+0+2=2$.

So $PQ=((13,-5),(-7,2))$ (M1 for method, A1).

### Example 4 (Finding unknown entries)

$A=((2,a),(-1,3))$ and $B=((b,1),(2,-1))$ satisfy $AB=((6,1),(4,-4))$. Find $a$ and $b$.

1. Top-right entry of $AB$: $2(1)+a(-1)=2-a$. Set $2-a=1$, so $a=1$ (M1, A1).
2. Bottom-left entry of $AB$: $(-1)(b)+3(2)=6-b$. Set $6-b=4$, so $b=2$ (M1, A1).
3. Check the other entries: top-left $2(2)+1(2)=6$ and bottom-right $(-1)(1)+3(-1)=-4$. Both match, so the solution is consistent (B1).

## Exam technique and mark-scheme wording

- Show the intermediate row-times-column sum for at least one entry. AQA gives a method mark for a correct product method and accuracy marks for correct entries.
- Write the **order** of a product before you multiply, and state "not defined" with the reason (for example, "inner dimensions do not match") when asked whether a product exists.
- When asked to show $AB\ne BA$, compute both products fully, then state the conclusion in a sentence.
- In transformation questions, state the order rule: "the matrix for $B$ followed by $A$ is $BA$". Reversing the order is a recognised error and loses the accuracy marks.
- If a question says "show that", every entry must be shown, not just the final matrix.
- AO2 marks come from explaining why two matrices cannot be added (different orders) or why multiplication is not commutative (give a counterexample or compare the orders).

## Common examiner mistakes

1. **Adding matrices of different orders.** Only matrices with the same number of rows and the same number of columns can be added.
2. **Assuming $AB=BA$.** Matrix multiplication is not commutative; compute both products or check the orders.
3. **Multiplying matching positions entry by entry.** The product entry is a whole row times a whole column, added up.
4. **Ignoring conformability.** $A$ (2 by 3) times $B$ (2 by 3) is not defined, because 3 columns of $A$ is not 2 rows of $B$.
5. **Multiplying transformations in the order written.** For "A then B" the combined matrix is $BA$, not $AB$.
6. **Forgetting to multiply every entry by the scalar.** $2A$ doubles all entries, not just the diagonal.
7. **Using $AB$ when a product does not exist and writing a $2\times2$ answer.** Recheck the inner dimensions first.
8. **Treating a column vector as a row.** Multiplication by a $2\times2$ matrix acts on column vectors $((x),(y))$.

## Self-check quiz

1. $A=((1,3),(-2,0))$ and $B=((4,-1),(2,5))$. Find $A+B$ and $A-B$.
2. $A=((2,-1),(0,4))$. Find $3A$.
3. $A$ has order $3\times2$ and $B$ has order $2\times4$. State the order of $AB$ and say whether $BA$ is defined.
4. $P=((2,-1),(3,0))$ and $Q=((1,4),(2,-2))$. Find $PQ$.
5. Using the same $P$ and $Q$, find $QP$ and explain what the two answers show.
6. Solve $A+2X=B$ where $A=((1,2),(3,4))$ and $B=((5,0),(9,2))$.
7. Find $a$ and $b$ such that $((a,1),(2,b))((1,2),(3,4))=((7,12),(14,20))$.
8. Explain why matrix multiplication is not commutative, using an order argument and a $2\times2$ example.

```youtube
id: 7bc7_vA4tn4
title: Matrices - Addition, Subtraction and Scalar Multiplication : ExamSolutions
channel: ExamSolutions
```

```youtube
id: b-EmWWXAaqE
title: A-Level Further Maths: C1-06 Matrices: Multiplying Matrices
channel: TLMaths
```

## Self-check answers

1. $A+B=((5,2),(0,5))$ (A1); $A-B=((-3,4),(-4,-5))$ (A1).
2. $3A=((6,-3),(0,12))$ (all entries multiplied by 3, A1).
3. $AB$ is $3\times4$ (M1: outer dimensions). $BA$ is not defined, because $B$ has 4 columns and $A$ has 3 rows, and $4\ne3$ (A1).
4. $PQ=((2(1)+(-1)(2),\ 2(4)+(-1)(-2)),(3(1)+0(2),\ 3(4)+0(-2)))=((0,10),(3,12))$ (M1, A1).
5. $QP=((1(2)+4(3),\ 1(-1)+4(0)),(2(2)+(-2)(3),\ 2(-1)+(-2)(0)))=((14,-1),(-2,-2))$ (M1, A1). Since $PQ\ne QP$, matrix multiplication does not in general commute (E1).
6. $2X=B-A=((4,-2),(6,-2))$ (M1), so $X=((2,-1),(3,-1))$ (A1).
7. Top-left: $a+3=7$, so $a=4$ (M1, A1). Bottom-left: $2+3b=14$, so $b=4$ (M1, A1). Check: top-right $2(4)+4=12$ and bottom-right $4+4(4)=20$, both correct (B1).
8. For $AB$ to exist, the columns of $A$ must equal the rows of $B$, which need not match the other way round, so $BA$ may not exist (E1). Even when both exist the answers can differ: with $A=((1,1),(0,1))$ and $B=((1,0),(1,1))$, $AB=((2,1),(1,1))$ but $BA=((1,1),(1,2))$ (M1, A1).
