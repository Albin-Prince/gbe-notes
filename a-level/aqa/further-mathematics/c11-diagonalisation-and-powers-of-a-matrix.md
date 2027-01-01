**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, C11.

## What you need to know

**Analogy:** a matrix is a machine that turns and stretches a sheet of arrows. Diagonalisation is finding the special directions (the eigenvectors) in which the machine only stretches. When you work in those directions the machine is just a list of stretch factors (the eigenvalues), so doing it 100 times is as easy as raising each factor to the power 100.

### 1. The idea: turning a matrix into a diagonal one

You already know (C10) that an eigenvector $\mathbf{v}\ne\mathbf{0}$ of an $n\times n$ matrix $A$ satisfies

$$A\mathbf{v}=\lambda\mathbf{v},$$

where the eigenvalue $\lambda$ is a number. A matrix $A$ is **diagonalisable** if it can be written as

$$A=PDP^{-1},$$

where $P$ is an invertible $n\times n$ matrix and $D$ is a diagonal matrix. In this form the columns of $P$ are eigenvectors of $A$ and the diagonal entries of $D$ are the matching eigenvalues. So a diagonalisable matrix is one whose eigenvectors span all of $\mathbb{R}^n$: they give a new set of axes in which the matrix only stretches.

### 2. Why $A=PDP^{-1}$ works

Suppose $A$ has $n$ linearly independent eigenvectors $\mathbf{v}_1,\dots,\mathbf{v}_n$ with eigenvalues $\lambda_1,\dots,\lambda_n$. Build the matrix $P$ with those eigenvectors as its columns and let $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$. Then

$$AP=A[\mathbf{v}_1\ \cdots\ \mathbf{v}_n]=[\lambda_1\mathbf{v}_1\ \cdots\ \lambda_n\mathbf{v}_n]=PD.$$

Because the eigenvectors are linearly independent, $P$ is invertible, so multiplying on the right by $P^{-1}$ gives $A=PDP^{-1}$.

### 3. When can a matrix be diagonalised?

- An $n\times n$ matrix is diagonalisable **if and only if** it has $n$ linearly independent eigenvectors.
- If an $n\times n$ matrix has $n$ **distinct** eigenvalues, it is automatically diagonalisable (each eigenvalue gives an independent eigenvector).
- If an eigenvalue is **repeated**, it may give two independent eigenvectors (for example $I=\begin{pmatrix}1&0\cr 0&1\end{pmatrix}$, or the matrix in Example 3) or only one (for example $\begin{pmatrix}3&1\cr 0&3\end{pmatrix}$). If any eigenvalue is short of eigenvectors, the matrix is **not** diagonalisable.
- Every real symmetric matrix is diagonalisable.

### 4. Method for diagonalising a $2\times2$ or $3\times3$ matrix

1. Find $A-\lambda I$ and solve $\det(A-\lambda I)=0$ for the eigenvalues.
2. For each eigenvalue solve $(A-\lambda I)\mathbf{v}=\mathbf{0}$ to get a non-zero eigenvector.
3. Count the independent eigenvectors. For an $n\times n$ matrix you need $n$. If you have fewer, the matrix is not diagonalisable.
4. Put the eigenvectors as the **columns** of $P$, and put their eigenvalues in $D$ in the **same order**.
5. Find $P^{-1}$ (the $2\times2$ formula, or for $3\times3$ by cofactors/row reduction). Check $PP^{-1}=I$.
6. Check the order and signs by computing $PDP^{-1}$ and confirming it gives $A$.

### 5. Powers of a matrix $A^n$

If $A=PDP^{-1}$ then

$$A^2=PDP^{-1}PDP^{-1}=PD(P^{-1}P)DP^{-1}=PD^2P^{-1},$$

because $P^{-1}P=I$ cancels in the middle. Repeating this $n$ times gives the key result

$$A^n=PD^nP^{-1},\qquad D^n=\operatorname{diag}(\lambda_1^n,\dots,\lambda_n^n).$$

So instead of multiplying $A$ by itself $n$ times, you just raise each diagonal entry of $D$ to the power $n$. This is how you find $A^{10}$, $A^{100}$ or a general formula for $A^n$.

### 6. Numbered method for finding $A^n$

1. Diagonalise $A$: find the eigenvalues, the eigenvectors, and write $A=PDP^{-1}$.
2. Write down $D^n$: replace each $\lambda_i$ by $\lambda_i^n$, leaving zeros elsewhere.
3. Find $P^{-1}$ exactly (fractions, not decimals).
4. Multiply $P D^n$ first, then multiply the result by $P^{-1}$.
5. Simplify each entry and give a general expression in $n$, or substitute the $n$ required.
6. Check with a small value such as $n=1$ (gives $A$), or compare trace and determinant: $\operatorname{tr}A=\sum\lambda_i$ and $\det A=\prod\lambda_i$.

### 7. Inverting $P$

For $2\times2$, if $P=\begin{pmatrix}a&b\cr c&d\end{pmatrix}$ then

$$P^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\cr -c&a\end{pmatrix}.$$

For $3\times3$, find the matrix of cofactors, transpose it (the adjugate), and divide by $\det P$; or use row reduction on $[P\ \lvert\ I]$. In every case check $PP^{-1}=I$ before using $P^{-1}$.

### 8. What if $A$ is not diagonalisable?

Not being diagonalisable does not stop you finding powers. For $N=\begin{pmatrix}3&1\cr 0&3\end{pmatrix}$ there is only one independent eigenvector, so no $P$ exists. But $N=3I+J$ with $J=\begin{pmatrix}0&1\cr 0&0\end{pmatrix}$ and $J^2=O$, so the binomial expansion stops after two terms:

$$N^n=(3I+J)^n=3^nI+n3^{n-1}J=\begin{pmatrix}3^n&n3^{n-1}\cr 0&3^n\end{pmatrix}.$$

## Key terms

| Term | Meaning |
| --- | --- |
| Diagonal matrix | A square matrix whose only non-zero entries lie on the main diagonal |
| Diagonalisable | There exist an invertible $P$ and diagonal $D$ with $A=PDP^{-1}$ |
| Eigenvalue $\lambda$ | A number with $A\mathbf{v}=\lambda\mathbf{v}$ for some $\mathbf{v}\ne\mathbf{0}$ |
| Eigenvector $\mathbf{v}$ | A non-zero column vector with $A\mathbf{v}=\lambda\mathbf{v}$ |
| Characteristic equation | $\det(A-\lambda I)=0$, the equation giving the eigenvalues |
| Linearly independent | Vectors that are not scalar multiples of each other |
| Diagonalising matrix $P$ | The matrix whose columns are $n$ independent eigenvectors of $A$ |
| $D$ | The diagonal matrix of eigenvalues in the same order as the columns of $P$ |
| Similar matrices | $A$ and $D$ are similar when $A=PDP^{-1}$ for some invertible $P$ |
| Adjugate | The transpose of the cofactor matrix; used with $1/\det P$ to get $P^{-1}$ |
| $A^n$ | The $n$-th power of $A$; equals $PD^nP^{-1}$ when $A=PDP^{-1}$ |
| Repeated eigenvalue | An eigenvalue that is a double (or repeated) root of the characteristic equation |
| Trace | The sum of the diagonal entries; equals the sum of the eigenvalues |

## Worked examples

### Example 1: diagonalising a $2\times2$ matrix (7 marks)

Diagonalise $M=\begin{pmatrix}4&1\cr 2&3\end{pmatrix}$.

1. Characteristic equation (as in C10):
$$\det(M-\lambda I)=(4-\lambda)(3-\lambda)-2=\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)=0,$$ so $\lambda=5$ and $\lambda=2$. (M1, A1)
2. For $\lambda=5$: $M-5I$ has rows $(-1,1)$ and $(2,-2)$, so $-x+y=0$, giving $\mathbf{v}_1=\binom{1}{1}$. (M1, A1)
3. For $\lambda=2$: $M-2I$ has rows $(2,1)$ and $(2,1)$, so $2x+y=0$, giving $\mathbf{v}_2=\binom{1}{-2}$. (M1, A1)
4. The two eigenvectors are not multiples, so they are independent. Put them as columns and match the order in $D$:
$$P=\begin{pmatrix}1&1\cr 1&-2\end{pmatrix},\qquad D=\begin{pmatrix}5&0\cr 0&2\end{pmatrix}.$$
5. Find $P^{-1}$: $\det P=(1)(-2)-(1)(1)=-3$, so
$$P^{-1}=-\frac13\begin{pmatrix}-2&-1\cr -1&1\end{pmatrix}=\frac13\begin{pmatrix}2&1\cr 1&-1\end{pmatrix}.$$
6. Check: $PD=\begin{pmatrix}5&2\cr 5&-4\end{pmatrix}$, so
$$PDP^{-1}=\frac13\begin{pmatrix}5&2\cr 5&-4\end{pmatrix}\begin{pmatrix}2&1\cr 1&-1\end{pmatrix}=\frac13\begin{pmatrix}12&3\cr 6&9\end{pmatrix}=\begin{pmatrix}4&1\cr 2&3\end{pmatrix}=M.$$ (A1)

### Example 2: finding a power $M^n$ (6 marks)

For the matrix in Example 1, find $M^n$ and hence $M^4$.

1. Use $M^n=PD^nP^{-1}$ with $D^n=\operatorname{diag}(5^n,2^n)$. (M1)
2. Compute $PD^n=\begin{pmatrix}5^n&2^n\cr 5^n&-2\times2^n\end{pmatrix}$.
3. Multiply by $P^{-1}=\frac13\begin{pmatrix}2&1\cr 1&-1\end{pmatrix}$: (M1)
$$M^n=\frac13\begin{pmatrix}2\cdot5^n+2^n&5^n-2^n\cr 2\cdot5^n-2\cdot2^n&5^n+2\cdot2^n\end{pmatrix}.$$ (A1)
4. Check $n=1$: $\frac13\begin{pmatrix}12&3\cr 6&9\end{pmatrix}=\begin{pmatrix}4&1\cr 2&3\end{pmatrix}=M$. (B1)
5. Put $n=4$, so $5^4=625$ and $2^4=16$:
$$M^4=\frac13\begin{pmatrix}1250+16&625-16\cr 1250-32&625+32\end{pmatrix}=\frac13\begin{pmatrix}1266&609\cr 1218&657\end{pmatrix}=\begin{pmatrix}422&203\cr 406&219\end{pmatrix}.$$ (A1, A1)

### Example 3: diagonalising a $3\times3$ matrix and finding $A^n$ (10 marks)

The matrix $A$ has rows $(2,1,1)$, $(1,2,1)$, $(1,1,2)$. Show $A$ is diagonalisable and find $A^n$.

1. From C10, $\det(A-\lambda I)=(4-\lambda)(1-\lambda)^2$, so $\lambda=4$ and $\lambda=1$ (repeated). (B1)
2. For $\lambda=4$: solve $(A-4I)\mathbf{v}=\mathbf{0}$ to get $\mathbf{v}_1=(1,1,1)$ as a column. (M1, A1)
3. For $\lambda=1$: $A-I$ has every row $(1,1,1)$, so $x+y+z=0$. Two free choices give two independent eigenvectors, e.g. $\mathbf{v}_2=(1,-1,0)$ and $\mathbf{v}_3=(1,0,-1)$ as columns. (M1, A1)
4. There are 3 independent eigenvectors, so $A$ is diagonalisable. With columns in the order $\mathbf{v}_1,\mathbf{v}_2,\mathbf{v}_3$:
$$P=\begin{pmatrix}1&1&1\cr 1&-1&0\cr 1&0&-1\end{pmatrix},\qquad D=\begin{pmatrix}4&0&0\cr 0&1&0\cr 0&0&1\end{pmatrix}.$$ (A1)
5. Find $P^{-1}$ by cofactors or row reduction: $\det P=3$, and
$$P^{-1}=\frac13\begin{pmatrix}1&1&1\cr 1&-2&1\cr 1&1&-2\end{pmatrix}.$$ (M1, A1)
6. Then $A^n=PD^nP^{-1}$ with $D^n=\operatorname{diag}(4^n,1,1)$ gives
$$A^n=\frac13\begin{pmatrix}4^n+2&4^n-1&4^n-1\cr 4^n-1&4^n+2&4^n-1\cr 4^n-1&4^n-1&4^n+2\end{pmatrix}.$$ (A1)
7. Check $n=1$: $\frac13\begin{pmatrix}6&3&3\cr 3&6&3\cr 3&3&6\end{pmatrix}=\begin{pmatrix}2&1&1\cr 1&2&1\cr 1&1&2\end{pmatrix}=A$. For example $A^2=\begin{pmatrix}6&5&5\cr 5&6&5\cr 5&5&6\end{pmatrix}$. (A1)

### Example 4: a matrix that cannot be diagonalised (7 marks)

Show $N=\begin{pmatrix}3&1\cr 0&3\end{pmatrix}$ is not diagonalisable, and find $N^5$.

1. $\det(N-\lambda I)=(3-\lambda)^2=0$, so $\lambda=3$ is repeated. (M1, A1)
2. For $\lambda=3$: $N-3I$ has rows $(0,1)$ and $(0,0)$, so $y=0$ and $x$ is free. Every eigenvector is a non-zero multiple of $\binom{1}{0}$. (M1, A1)
3. A $2\times2$ matrix needs two independent eigenvectors to be diagonalisable, and there is only one. So $N$ is not diagonalisable. (A1)
4. Write $N=3I+J$ with $J=\begin{pmatrix}0&1\cr 0&0\end{pmatrix}$. Then $J^2=O$, and since $3I$ commutes with $J$,
$$N^5=3^5I+5\cdot3^4J=\begin{pmatrix}243&0\cr 0&243\end{pmatrix}+\begin{pmatrix}0&405\cr 0&0\end{pmatrix}=\begin{pmatrix}243&405\cr 0&243\end{pmatrix}.$$ (M1, A1)

## Exam technique and mark-scheme wording

- **Command words.** *Show that $A$ is diagonalisable*: find the eigenvalues and eigenvectors and state that there are $n$ independent eigenvectors. *Find $A^n$*: you must show $P$, $D$, $P^{-1}$ and the multiplication; a quoted formula with no working loses method marks. *Hence*: use the diagonalisation just found, do not re-multiply the matrices by hand.
- **Mark scheme.** Typically M1 for $A-\lambda I$ or the characteristic equation, A1 for eigenvalues, M1/A1 for eigenvectors (any non-zero multiple), M1 for forming $P$ and $D$ with correct matching order, M1/A1 for $P^{-1}$, M1 for the product $PD^nP^{-1}$, A1 for the simplified entries in $n$.
- **Matching order.** Write "$P=\dots$ and $D=\dots$ where the eigenvalues are in the order $5,2$." That sentence proves you have matched columns of $P$ with diagonal entries of $D$.
- **Eigenvectors may be scaled.** The mark scheme accepts any non-zero multiple of an eigenvector, but $P^{-1}$ must match the scaled $P$.
- **Exact fractions.** Give $P^{-1}$ with fractions or a scalar outside the matrix, for example $\frac13\begin{pmatrix}2&1\cr 1&-1\end{pmatrix}$. Do not use decimals in the diagonalisation working.
- **State the conclusion.** For a non-diagonalisable matrix say explicitly: "there are only one independent eigenvector but a $2\times2$ matrix needs two, so $A$ cannot be diagonalised."
- **AO2 reasoning.** An explanation question may ask why $A^n=PD^nP^{-1}$: answer that $P^{-1}P=I$ cancels in every pair of neighbouring factors, leaving $D$ multiplied by itself $n$ times.
- **Checks that earn marks.** Quote the trace and determinant check: $\operatorname{tr}A=$ sum of eigenvalues, $\det A=$ product of eigenvalues.

## Common examiner mistakes

1. **Mismatching the orders in $P$ and $D$.** Correct: if $\mathbf{v}_1$ is the first column of $P$, then $\lambda_1$ is the first diagonal entry of $D$. Check by computing $PDP^{-1}$.
2. **Writing $A=P^{-1}DP$ or $A=DP^{-1}P$.** Correct: $A=PDP^{-1}$ with $P$ the eigenvector matrix, as derived from $AP=PD$.
3. **Forgetting to check that $P$ is invertible.** Correct: the eigenvectors must be linearly independent; check $\det P\ne0$.
4. **Assuming a repeated eigenvalue always means not diagonalisable.** Correct: repeated eigenvalues may still give two independent eigenvectors (Examples 1 and 3); count them.
5. **Giving only one eigenvector for a repeated eigenvalue that has two.** Correct: for $x+y+z=0$ there are two independent solutions, e.g. $(1,-1,0)$ and $(1,0,-1)$.
6. **Raising the whole matrix $PDP^{-1}$ to the power wrongly, e.g. $P^nD^nP^{-n}$.** Correct: $A^n=PD^nP^{-1}$; the outer matrices are not raised to the power.
7. **Using decimals or a wrong sign in $P^{-1}$.** Correct: compute $P^{-1}$ exactly and verify $PP^{-1}=I$; a sign slip here destroys every entry of $A^n$.
8. **Concluding "not diagonalisable" and stopping when asked for a power.** Correct: use $N=3I+J$ (or induction) to find the power when needed.

## Self-check quiz

1. For $M=\begin{pmatrix}5&2\cr 2&5\end{pmatrix}$, find the eigenvalues and eigenvectors, write down $P$, $D$ and $P^{-1}$, and hence find $M^n$.
2. Given $P=\begin{pmatrix}1&2\cr 1&3\end{pmatrix}$ and $D=\begin{pmatrix}2&0\cr 0&5\end{pmatrix}$, find the matrix $A=PDP^{-1}$.
3. Explain why $\begin{pmatrix}4&1\cr 0&4\end{pmatrix}$ is not diagonalisable.
4. Find $\begin{pmatrix}1&1\cr 0&1\end{pmatrix}^{10}$.
5. Using $M^n=PD^nP^{-1}$ for $M=\begin{pmatrix}4&1\cr 2&3\end{pmatrix}$, find $M^4$.
6. Find the eigenvalues and eigenvectors of $B$ with rows $(3,0,0)$, $(0,1,2)$, $(0,2,1)$, and write down $P$ and $D$.
7. $A=PDP^{-1}$ where $D=\operatorname{diag}(3,-1,2)$. State the eigenvalues of $A^5$, $\det A$ and $\operatorname{tr}(A^5)$.
8. For which values of $k$ is $\begin{pmatrix}1&k\cr 0&2\end{pmatrix}$ diagonalisable? Explain your answer.

```youtube
id: vNOFsSia_aA
title: AQA A-Level Further Maths C11-02 Diagonalisation: Introduction
channel: TLMaths
```

## Self-check answers

1. $\det(M-\lambda I)=(5-\lambda)^2-4=\lambda^2-10\lambda+21=(\lambda-7)(\lambda-3)$, so $\lambda=7$ with $\mathbf{v}=\binom{1}{1}$ and $\lambda=3$ with $\mathbf{v}=\binom{1}{-1}$. $P=\begin{pmatrix}1&1\cr 1&-1\end{pmatrix}$, $D=\begin{pmatrix}7&0\cr 0&3\end{pmatrix}$, and $P^2=2I$ so $P^{-1}=\frac12\begin{pmatrix}1&1\cr 1&-1\end{pmatrix}$. Hence
$$M^n=\frac12\begin{pmatrix}7^n+3^n&7^n-3^n\cr 7^n-3^n&7^n+3^n\end{pmatrix}.$$
(M1, A1, A1, A1)
2. $\det P=3-2=1$, so $P^{-1}=\begin{pmatrix}3&-2\cr -1&1\end{pmatrix}$. Then $PD=\begin{pmatrix}2&10\cr 2&15\end{pmatrix}$ and
$$A=\begin{pmatrix}2&10\cr 2&15\end{pmatrix}\begin{pmatrix}3&-2\cr -1&1\end{pmatrix}=\begin{pmatrix}-4&6\cr -9&11\end{pmatrix}.$$
Check: trace $-4+11=7=2+5$ and determinant $-44+54=10=2\times5$. (M1, A1, A1, A1)
3. $\det(A-\lambda I)=(4-\lambda)^2=0$, so $\lambda=4$ repeated. $A-4I$ has rows $(0,1)$ and $(0,0)$, giving $y=0$; the only independent eigenvector is $\binom{1}{0}$. A $2\times2$ matrix needs two independent eigenvectors, so it is not diagonalisable. (M1, A1, A1)
4. Write $A=I+J$ with $J=\begin{pmatrix}0&1\cr 0&0\end{pmatrix}$ and $J^2=O$. Then
$$A^{10}=I+10J=\begin{pmatrix}1&10\cr 0&1\end{pmatrix}.$$
(M1, A1, A1)
5. From Example 2, $M^n=\frac13\begin{pmatrix}2\cdot5^n+2^n&5^n-2^n\cr 2\cdot5^n-2\cdot2^n&5^n+2\cdot2^n\end{pmatrix}$. With $n=4$:
$$M^4=\frac13\begin{pmatrix}1266&609\cr 1218&657\end{pmatrix}=\begin{pmatrix}422&203\cr 406&219\end{pmatrix}.$$
(M1, A1, A1)
6. $B$ is block diagonal: the first row and column give $\lambda=3$ with $\mathbf{v}_1=(1,0,0)$. The lower block $\begin{pmatrix}1&2\cr 2&1\end{pmatrix}$ has $\det\begin{pmatrix}1-\lambda&2\cr 2&1-\lambda\end{pmatrix}=(1-\lambda)^2-4=(\lambda-3)(\lambda+1)$, giving $\lambda=3$ with $\mathbf{v}_2=(0,1,1)$ and $\lambda=-1$ with $\mathbf{v}_3=(0,1,-1)$. So $P=\begin{pmatrix}1&0&0\cr 0&1&1\cr 0&1&-1\end{pmatrix}$ and $D=\operatorname{diag}(3,3,-1)$. (M1, A1, A1, A1)
7. Eigenvalues of $A^5$: $3^5=243$, $(-1)^5=-1$, $2^5=32$. $\det A=3\times(-1)\times2=-6$ (check $\det(A^5)=243\times(-1)\times32=-7776=(-6)^5$). $\operatorname{tr}(A^5)=243-1+32=274$. (A1, A1, A1)
8. $\det(A-\lambda I)=(1-\lambda)(2-\lambda)$ so the eigenvalues are $1$ and $2$, distinct for every $k$. Hence $A$ is diagonalisable for all real $k$: eigenvectors are $\binom{1}{0}$ for $\lambda=1$ and $\binom{k}{1}$ for $\lambda=2$, and they are independent even when $k=0$. (M1, A1, A1)
