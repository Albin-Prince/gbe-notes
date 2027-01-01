**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG5.

## What you need to know

**Analogy:** An identity element is like the "do nothing" setting on a machine. Adding 0 to a number or multiplying it by 1 leaves the number exactly as it was.

A **binary operation** $*$ on a set $S$ is a rule that takes two elements $a,b\in S$ and gives one element $a*b\in S$. Addition modulo $n$ and matrix multiplication are examples. An **identity element** for $*$ on $S$ is an element $e\in S$ such that
$$e*a=a \quad\text{and}\quad a*e=a \quad\text{for every } a\in S.$$

Both sides are required, because $*$ need not be commutative. If you already know that $a*b=b*a$ for all $a,b$, then checking one side is enough, but say so in your answer.

### How to find the identity element

1. Write $e$ for the unknown identity.
2. Solve the equation $a*e=a$ for $e$. Treat $a$ as a general element or use the form of the rule.
3. Check that the value of $e$ actually lies in the set $S$.
4. Check both $e*a=a$ and $a*e=a$ for a general $a\in S$ (or for every row and column of a Cayley table).
5. If no element of $S$ works, then $S$ has no identity element for $*$.

### The identity is unique

A set can have **at most one** identity element for a given operation.

**Proof.** Suppose $e$ and $f$ are both identity elements. Use the fact that $f$ is an identity on the right:
$$e=e*f.$$
Now use the fact that $e$ is an identity on the left:
$$e*f=f.$$
So $e=f$. This proves that the identity is unique.

### Spotting the identity in a Cayley table

A **Cayley table** lists every product $a*b$ in a grid. The row labelled $e$ and the column labelled $e$ both just repeat the column and row headings. So the identity is the element whose row and column copy the headings exactly.

### Standard identities

| Set and operation | Identity element |
| --- | --- |
| $\mathbb{R}$ or $\mathbb{Z}$ with $+$ | $0$ |
| $\mathbb{Z}_n$ with addition modulo $n$ | $0$ |
| $S=\{1,2,\dots,p-1\}$ with multiplication modulo a prime $p$ | $1$ |
| $2\times2$ matrices with multiplication | $\begin{pmatrix}1&0\\0&1\end{pmatrix}$ |
| Functions with composition | the identity function $x\mapsto x$ |
| Symmetries of a shape with "do the two moves in turn" | the "do nothing" symmetry |

The identity of a group is always its own inverse, since $e*e=e$. The identity is not always a number: it can be a matrix, a symmetry, a function or a permutation.

## Key terms

| Term | Meaning |
| --- | --- |
| Binary operation | A rule $*$ that gives a unique element $a*b$ of $S$ for each ordered pair $(a,b)$ from $S$. |
| Identity element | An element $e$ of $S$ with $e*a=a*e=a$ for every $a\in S$. |
| Left identity | An element $e$ with $e*a=a$ for every $a\in S$. |
| Right identity | An element $e$ with $a*e=a$ for every $a\in S$. |
| Two-sided identity | An element that is both a left identity and a right identity; this is what "identity element" means. |
| Uniqueness of identity | A set has at most one identity element for a given operation. |
| Cayley table | A grid showing $a*b$ for every pair of elements $a,b$ of a finite set. |
| Neutral element | Another name for the identity element. |
| Inverse | An element $b$ with $a*b=b*a=e$; the identity is needed before inverses can be defined. |
| Counterexample | One pair of elements for which a rule fails; it proves the rule is not always true. |

## Worked examples

### Example 1: identity of a modified addition (3 marks)

The set $\mathbb{R}$ has the operation $a*b=a+b-4$. Find the identity element.

1. Let $e$ be the identity. Then $a*e=a$ for all $a$. (M1)
2. So $a+e-4=a$, which gives $e=4$. (A1)
3. Check: $a*4=a+4-4=a$ and $4*a=4+a-4=a$ for every $a$. The identity is $e=4$. (A1)

### Example 2: identity by inspection of a rule (3 marks)

The set $S=\{1,2,3,4,5,6\}$ has the operation "multiply and take the remainder modulo 7". Show that $1$ is the identity.

1. For any $a\in S$, $1\times a=a$ and the remainder of $a$ modulo $7$ is $a$ itself since $1\le a\le 6$. (M1)
2. So $1*a=a$. Multiplication of integers is commutative, so $a*1=a\times1=a$ too. (A1)
3. Both sides equal $a$ for every $a\in S$, so $e=1$ is the identity. (A1)

### Example 3: identity of a matrix (3 marks)

Let $M=\begin{pmatrix}1&1\\0&1\end{pmatrix}$. Show that the identity matrix $I=\begin{pmatrix}1&0\\0&1\end{pmatrix}$ satisfies $I*M=M*I=M$ for matrix multiplication.

1. Compute $I*M$: the first row of $I$ picks the first row of $M$ and the second row picks the second row, so $I*M=M$. (M1)
2. Compute $M*I$: the first column of $I$ picks the first column of $M$ and the second column picks the second column, so $M*I=M$. (A1)
3. Hence $I$ is the identity element for matrix multiplication. (A1)

### Example 4: identity from an algebraic rule (4 marks)

The set $S=\mathbb{R}\setminus\{-1\}$ has the operation $a*b=a+b+ab$. Find the identity element and check both sides.

1. Suppose $e$ is the identity. Then $a*e=a+e+ae=a$ for all $a\in S$. (M1)
2. Rearrange: $e+ae=0$, so $e(1+a)=0$. Since $a\ne-1$, divide by $1+a$ to get $e=0$. (A1)
3. Check $e\in S$: $0\ne-1$, so $0$ is allowed. (A1)
4. Check both sides: $a*0=a+0+0=a$ and $0*a=0+a+0=a$. The identity is $e=0$. (A1)

## Exam technique and mark-scheme wording

- "Show that $e$ is the identity" needs the general check $e*a=a$ and $a*e=a$, not one numerical example. Write "for all $a\in S$" or "for general $a$".
- "Find the identity" usually earns a method mark for setting up $a*e=a$ (or reading the Cayley table) and an accuracy mark for the correct element. Add a short check line to secure the final mark.
- If the operation has not been shown to be commutative, check both sides. Write "Both $e*a=a$ and $a*e=a$ hold, so $e$ is the identity."
- For a proof that the identity is unique: start with "Suppose $e$ and $f$ are both identities", then write $e=e*f=f$ and say which element was used as the identity in each step.
- "Give a counterexample to show there is no identity" is answered by showing the candidate value fails, or that the equation $a*e=a$ gives different values of $e$ for different $a$.
- The identity is part of the definition of a group. A response that says "the set is a group because it has an identity" ignores closure, associativity and inverses.

## Common examiner mistakes

- **Checking only one side.** The correct version checks $e*a=a$ and $a*e=a$, unless commutativity has been proved.
- **Using a value outside the set.** For example, $0$ is the identity for addition, but $0\notin S=\{1,2,3,4,5,6\}$ for multiplication modulo 7. The identity is $1$ there.
- **Confusing the identity with $1$ every time.** For $a+b-4$ the identity is $4$, and for $a*b=a+b+ab$ on $\mathbb{R}\setminus\{-1\}$ the identity is $0$. Solve $a*e=a$; do not guess.
- **Treating "no solution" carelessly.** If $a*e=a$ gives different values of $e$ for different $a$, there is no identity; say so.
- **Showing the identity exists but not that it is unique.** Uniqueness is a separate one-line proof with $e=e*f=f$.
- **Writing "the identity is $e=0$ because $0$ changes nothing"** without saying which operation is used. Always name the operation.
- **Using the symbol $e$ for two different elements.** In a uniqueness proof call the two candidates $e$ and $f$.

## Self-check quiz

1. Define the identity element of a set $S$ with binary operation $*$.
2. Find the identity element on $\mathbb{R}$ for $a*b=a+b+7$.
3. Find the identity element on $\mathbb{Z}$ for $a*b=a+b-2$.
4. The set $S=\{1,2,4\}$ has operation "multiply modulo 7". Show that $1$ is the identity.
5. In a Cayley table, how do you recognise the identity element?
6. Prove that a set can have at most one identity element.
7. For $2\times2$ matrices under multiplication, find the identity element and verify it on a general matrix $A=\begin{pmatrix}p&q\\r&s\end{pmatrix}$.
8. Explain why $\mathbb{Z}$ with the operation $a*b=a-b$ has no identity element.

```youtube
id: -CfoWmZw6EA
title: Identity element for binary operations : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $e\in S$ with $e*a=a$ and $a*e=a$ for every $a\in S$. (2 marks)
2. Solve $a+e+7=a$, so $e=-7$. Check: $a+(-7)+7=a$ and $(-7)+a+7=a$. (2 marks)
3. Solve $a+e-2=a$, so $e=2$. Check: $a+2-2=a$ and $2+a-2=a$. (2 marks)
4. For each $a\in\{1,2,4\}$, $1\times a=a$ and $a\bmod 7=a$, so $1*a=a$; multiplication is commutative so $a*1=a$. (2 marks)
5. The row and the column labelled $e$ both repeat the headings in the same order. (1 mark)
6. Suppose $e$ and $f$ are identities. Then $e=e*f$ because $f$ is an identity, and $e*f=f$ because $e$ is an identity. Hence $e=f$. (3 marks)
7. $I=\begin{pmatrix}1&0\\0&1\end{pmatrix}$. Then $IA=A$ (rows of $I$ copy rows of $A$) and $AI=A$ (columns of $I$ copy columns of $A$). (2 marks)
8. If $e$ is an identity then $a*e=a-e$ must equal $a$ for every $a$, giving $e=0$. But then $e*a=0-a=-a$, which equals $a$ only when $a=0$. So no element is a two-sided identity. (3 marks)
