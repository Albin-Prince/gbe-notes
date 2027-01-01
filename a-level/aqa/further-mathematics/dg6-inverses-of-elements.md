**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG6.

## What you need to know

**Analogy:** An inverse is the "undo" button. Adding $-a$ undoes adding $a$, and multiplying by $\tfrac12$ undoes multiplying by $2$.

Let $*$ be a binary operation on a set $S$, and let $e$ be its identity element. An **inverse** of an element $a\in S$ is an element $b\in S$ such that
$$a*b=e \quad\text{and}\quad b*a=e.$$
The inverse is written $a^{-1}$, so $a*a^{-1}=a^{-1}*a=e$.

Both equations are part of the definition. They are only the same equation when the operation is commutative. In a group they are automatically both true for $a^{-1}$, but in a general set with an operation you must check both.

### How to find the inverse of an element

1. Write $a^{-1}=b$ and set up the equation $a*b=e$.
2. Solve it for $b$ using the rule of the operation.
3. Check that $b$ is an element of the set $S$.
4. Check the other side: $b*a=e$.
5. If no such $b$ exists, then $a$ has no inverse.

### The inverse is unique

If $a$ has an inverse, it has only one.

**Proof.** Suppose $b$ and $c$ are both inverses of $a$. Then
$$b=b*e=b*(a*c)=(b*a)*c=e*c=c.$$
The first step uses the identity, the second uses $a*c=e$, the third uses associativity, and the last uses $b*a=e$.

### Basic rules for inverses

1. $e^{-1}=e$, because $e*e=e$.
2. $a^{-1}$ satisfies $(a^{-1})^{-1}=a$.
3. $(a*b)^{-1}=b^{-1}*a^{-1}$: to undo "do $a$ then $b$", undo $b$ first and then $a$. The order reverses.

**Proof of rule 3.** Multiply $a*b$ by $b^{-1}*a^{-1}$ on the right:
$$(a*b)*(b^{-1}*a^{-1})=a*(b*b^{-1})*a^{-1}=a*e*a^{-1}=a*a^{-1}=e.$$
A similar check on the left gives $e$, so $b^{-1}*a^{-1}$ is the inverse of $a*b$.

### Self-inverse elements

An element $a$ is **self-inverse** (or an involution) if $a*a=e$, that is $a^{-1}=a$. In a Cayley table, $a$ is self-inverse when the cell in row $a$ and column $a$ contains the identity $e$.

### Inverses in modular arithmetic

For multiplication modulo $n$, the element $a$ has an inverse if and only if $\gcd(a,n)=1$. The inverse is the number $b$ with $ab\equiv1\pmod n$.

- If $n=p$ is prime, every $a\in\{1,2,\dots,p-1\}$ has an inverse, because $a$ is coprime to $p$.
- You can find it by testing multiples of $a$ for remainder $1$, or use Fermat's little theorem: $a^{p-1}\equiv1\pmod p$, so $a^{-1}\equiv a^{p-2}\pmod p$.
- For addition modulo $n$, every $a$ has inverse $n-a$ (with $0^{-1}=0$), because $a+(n-a)=n\equiv0\pmod n$.

### Inverses of matrices

A square matrix $A$ has an inverse $A^{-1}$ with $AA^{-1}=A^{-1}A=I$ if and only if $\det A\ne0$. For a $2\times2$ matrix,
$$A=\begin{pmatrix}a&b\\c&d\end{pmatrix},\qquad A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}.$$
Swap the leading diagonal entries, change the sign of the other two, and divide by the determinant. A matrix with determinant $0$ is **singular** and has no inverse.

### Inverses from a Cayley table

For each row, find where the identity $e$ appears. The column heading of that cell is the inverse of the row heading. If some row does not contain $e$, that element has no inverse.

## Key terms

| Term | Meaning |
| --- | --- |
| Inverse of $a$ | An element $b$ with $a*b=b*a=e$; written $a^{-1}$. |
| Self-inverse | An element with $a*a=e$, so $a^{-1}=a$. |
| Uniqueness of inverses | An element of a group has exactly one inverse. |
| $\gcd(a,n)$ | The greatest common divisor of $a$ and $n$; the inverse of $a$ modulo $n$ exists exactly when this is $1$. |
| Congruent modulo $n$ | $x\equiv y\pmod n$ means $n$ divides $x-y$. |
| Determinant | For $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ it is $ad-bc$. |
| Singular matrix | A matrix with determinant $0$; it has no inverse. |
| Identity matrix | $I=\begin{pmatrix}1&0\\0&1\end{pmatrix}$, the identity for matrix multiplication. |
| Cancellation law | In a group, $a*b=a*c$ implies $b=c$, and $b*a=c*a$ implies $b=c$. |
| Reversal rule | $(a*b)^{-1}=b^{-1}*a^{-1}$. |

## Worked examples

### Example 1: inverse modulo 11 (3 marks)

In the set $S=\{1,2,\dots,10\}$ with multiplication modulo $11$, find the inverse of $7$.

1. Find a multiple of $7$ that is $1$ more than a multiple of $11$: $7\times8=56=5\times11+1$. (M1)
2. So $7\times8\equiv1\pmod{11}$, giving $7^{-1}=8$. (A1)
3. Check the other side: $8\times7=56\equiv1$, so $8*7=1$ as well. (A1)

### Example 2: inverse of a $2\times2$ matrix (4 marks)

Find the inverse of $A=\begin{pmatrix}3&1\\2&1\end{pmatrix}$ and check it.

1. $\det A=3\times1-1\times2=1$. (M1)
2. Swap $3$ and $1$, change signs of $1$ and $2$: $A^{-1}=\frac11\begin{pmatrix}1&-1\\-2&3\end{pmatrix}$. (A1)
3. Check $AA^{-1}=\begin{pmatrix}3-2&-3+3\\2-2&-2+3\end{pmatrix}=\begin{pmatrix}1&0\\0&1\end{pmatrix}$. (A1)
4. Check the other order: $A^{-1}A=\begin{pmatrix}3-2&1-1\\-6+6&-2+3\end{pmatrix}=I$. So $A^{-1}=\begin{pmatrix}1&-1\\-2&3\end{pmatrix}$. (A1)

### Example 3: inverse for an algebraic operation (4 marks)

On $\mathbb{R}$ the operation is $a*b=2ab$. Find the identity and the inverse of a general element $a\ne0$.

1. Identity: $a*e=2ae=a$ gives $e=\tfrac12$. Check $e*a=2\cdot\tfrac12\cdot a=a$. (M1 A1)
2. Inverse: solve $a*b=\tfrac12$, so $2ab=\tfrac12$ and $b=\tfrac{1}{4a}$. (M1)
3. Check: $b*a=2\cdot\frac{1}{4a}\cdot a=\tfrac12=e$, and $b\in\mathbb{R}$ since $a\ne0$. So $a^{-1}=\frac{1}{4a}$. (A1)

### Example 4: reversal rule and uniqueness (5 marks)

Prove that if $a$ and $b$ have inverses in a group then $(a*b)^{-1}=b^{-1}*a^{-1}$.

1. Multiply on the right: $(a*b)*(b^{-1}*a^{-1})=a*(b*b^{-1})*a^{-1}$ using associativity. (M1)
2. $b*b^{-1}=e$, so the product is $a*e*a^{-1}=a*a^{-1}$. (A1)
3. $a*a^{-1}=e$, so $(a*b)*(b^{-1}*a^{-1})=e$. (A1)
4. Multiply on the left: $(b^{-1}*a^{-1})*(a*b)=b^{-1}*(a^{-1}*a)*b=b^{-1}*e*b=b^{-1}*b=e$. (M1)
5. Both equations hold, so $b^{-1}*a^{-1}$ is the inverse of $a*b$. By uniqueness it equals $(a*b)^{-1}$. (A1)

## Exam technique and mark-scheme wording

- "Find the inverse of $a$" expects $a^{-1}=b$ and a check that $a*b=b*a=e$. The check is often an accuracy mark.
- To prove uniqueness, use the standard chain $b=b*e=b*(a*c)=(b*a)*c=e*c=c$ and state that associativity is used in the middle.
- For the reversal rule, write both products equal to $e$; one product alone only shows a one-sided inverse.
- "Explain why $a$ has no inverse" expects a reason: no element $b$ satisfies $a*b=e$, or $\gcd(a,n)>1$ for modular multiplication, or the determinant is zero for matrices, or a row of the Cayley table contains no $e$.
- A response that says "the inverse of $7$ is $8$" with no working can miss the method mark. Show the product $56=5\times11+1$.
- If the operation is not known to be commutative, do not write "and similarly on the other side" without at least a word about why the other side works.

## Common examiner mistakes

- **Checking only one side.** The correct version checks $a*b=e$ and $b*a=e$.
- **Reversing the order wrongly.** $(a*b)^{-1}=b^{-1}*a^{-1}$, not $a^{-1}*b^{-1}$, unless the group is abelian.
- **Assuming every element has an inverse.** In $\mathbb{Z}_6$ under multiplication, $2$ has no inverse since $2b$ is always even and never $\equiv1\pmod6$.
- **Confusing inverse with negative for multiplication.** The inverse of $3$ modulo $7$ is $5$ because $3\times5=15\equiv1$, not $-3$.
- **Forgetting the determinant.** A matrix with $\det A=0$ has no inverse; writing $A^{-1}=\frac{1}{0}(\dots)$ is wrong.
- **Using the wrong identity.** Inverses are defined relative to $e$; for example with $a*b=a+b-4$ the inverse of $a$ solves $a+b-4=4$, giving $b=8-a$.
- **Claiming $a*a=e$ for all elements.** Only self-inverse elements satisfy this. For $a$ of order 4, $a^{-1}=a^3\ne a$.

## Self-check quiz

1. Define the inverse of an element $a$ in a set with identity $e$ and operation $*$.
2. Find the inverse of $5$ modulo $11$.
3. Find the inverse of $A=\begin{pmatrix}2&5\\1&3\end{pmatrix}$.
4. On $\mathbb{R}$ with $a*b=a+b-4$, find the inverse of $a$.
5. Prove that an element of a group has only one inverse.
6. In a group, prove that $(a*b)^{-1}=b^{-1}*a^{-1}$.
7. Explain why $4$ has no inverse modulo $8$ under multiplication.
8. On $\mathbb{R}\setminus\{0\}$ with $a*b=3ab$, find the identity and the inverse of $a$.

```youtube
id: 0x-gZK5mAyw
title: Inverse elements for Binary operations : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. An element $b\in S$ with $a*b=e$ and $b*a=e$; it is written $a^{-1}$. (2 marks)
2. $5\times9=45=4\times11+1\equiv1$, so $5^{-1}=9$. Check $9\times5\equiv1$. (2 marks)
3. $\det A=6-5=1$, so $A^{-1}=\begin{pmatrix}3&-5\\-1&2\end{pmatrix}$. Check: $AA^{-1}=\begin{pmatrix}6-5&-10+10\\3-3&-5+6\end{pmatrix}=I$. (3 marks)
4. Solve $a*b=4$: $a+b-4=4$, so $b=8-a$. Check $b*a=8-a+a-4=4$. (2 marks)
5. If $b$ and $c$ are inverses of $a$, then $b=b*e=b*(a*c)=(b*a)*c=e*c=c$. (3 marks)
6. $(a*b)(b^{-1}a^{-1})=a(b\,b^{-1})a^{-1}=a\,e\,a^{-1}=aa^{-1}=e$, and $(b^{-1}a^{-1})(a*b)=b^{-1}(a^{-1}a)b=b^{-1}e\,b=b^{-1}b=e$. So $b^{-1}a^{-1}$ is the inverse of $ab$, and by uniqueness equals $(ab)^{-1}$. (4 marks)
7. Multiples of $4$ modulo $8$ are $0$ or $4$, never $1$, so no $b$ has $4b\equiv1\pmod 8$; equivalently $\gcd(4,8)=4\ne1$. (2 marks)
8. $a*e=3ae=a$ gives $e=\tfrac13$, and $e*a=\tfrac13\cdot3\cdot a=a$. Inverse: $3ab=\tfrac13$ gives $b=\frac{1}{9a}$; check $b*a=3\cdot\frac{1}{9a}\cdot a=\tfrac13=e$. (3 marks)
