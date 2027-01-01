**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG1.

## What you need to know

This note starts the group theory section. It defines the three objects the rest of the section runs on: a **binary operation**, **arithmetic modulo $n$** and **matrix multiplication**.

**Analogy:** a binary operation is a machine with two slots. You drop in two things from a set, in a fixed order, and the machine gives back exactly one thing from the same set. If it ever gives back something outside the set, or gives back two possible answers, it is not a binary operation on that set.

### 1. Sets and binary operations

A **set** is a collection of objects. For example $S=\{0,1,2,3,4\}$ is the set of five numbers $0$ to $4$, and $\mathbb{Z}$ is the set of all integers.

A **binary operation** $*$ on a set $S$ is a rule that takes each **ordered pair** $(a,b)$ of elements of $S$ and gives **exactly one** element $a*b$ of $S$.

Three things are built into that sentence:

1. It works for every ordered pair in $S$. Nothing is left out.
2. The answer is **unique**: one pair, one answer.
3. **Closure**: the answer $a*b$ is always an element of $S$. This is part of the definition, not an extra condition.

"Ordered pair" matters because many operations are not commutative: $a*b$ need not equal $b*a$ (see the commutativity note).

**Examples of binary operations:**

- Addition $+$ on $\mathbb{Z}$, $\mathbb{Q}$ or $\mathbb{R}$: $a+b$ is unique and stays in the set.
- Addition modulo $5$ on $\{0,1,2,3,4\}$: take the remainder of $a+b$ when divided by $5$.
- Multiplication modulo $5$ on $\{1,2,3,4\}$.
- Matrix multiplication on the set of all $2\times2$ matrices. Matrix **addition** on the same set is also a binary operation.
- Composition of functions on a set (for example, rotations of a square).

**Not binary operations:**

- Subtraction on $\mathbb{N}=\{1,2,3,\dots\}$: $1-2=-1\notin\mathbb{N}$ (not closed).
- Division on $\mathbb{Z}$: $1\div2$ is not an integer.
- "Pick the larger of $a$ and $b$, or either one if they are equal": the answer is not unique.

To **prove** that $*$ is a binary operation on $S$: state the rule, then show that for any $a,b\in S$ the result $a*b$ lies in $S$ and is determined uniquely.

### 2. Arithmetic modulo $n$

Fix an integer $n\ge2$. We say $a\equiv b\pmod n$ when $a-b$ is a multiple of $n$. The set $\{0,1,\dots,n-1\}$ is called $\mathbb{Z}_n$. Each integer has a unique **least non-negative residue** modulo $n$: the remainder on dividing by $n$.

Define on $\mathbb{Z}_n$:

$$a+_n b = \text{the remainder of } a+b \text{ on division by } n,$$

$$a\times_n b = \text{the remainder of } ab \text{ on division by } n.$$

Both are binary operations: each ordered pair has one remainder, and each remainder lies in $\mathbb{Z}_n$.

**Numbered method: calculate modulo $n$.**

1. Do the calculation with ordinary integers first (or reduce as you go).
2. Divide the result by $n$ and write it as $qn+r$ with $0\le r<n$.
3. The answer is the remainder $r$.
4. For powers, reduce at every step.

**Fermat's little theorem.** If $p$ is prime and $p$ does not divide $a$, then

$$a^{p-1}\equiv 1 \pmod p, \qquad \text{so also } a^p\equiv a\pmod p.$$

It reduces large powers quickly: divide the index by $p-1$ and keep the remainder.

### 3. Matrix multiplication

For $2\times2$ matrices $A=\begin{pmatrix} a & b \\ c & d\end{pmatrix}$ and $B=\begin{pmatrix} e & f \\ g & h\end{pmatrix}$,

$$AB=\begin{pmatrix} ae+bg & af+bh \\ ce+dg & cf+dh\end{pmatrix}.$$

That is: row $i$ of $A$ times column $j$ of $B$ gives the entry in row $i$, column $j$.

Facts that matter for group theory:

1. **Closed:** the product of two $2\times2$ matrices is a $2\times2$ matrix.
2. **Associative:** $(AB)C=A(BC)$ for all $A,B,C$.
3. **Identity:** $I=\begin{pmatrix} 1 & 0 \\ 0 & 1\end{pmatrix}$ satisfies $AI=IA=A$.
4. **Not commutative:** usually $AB\ne BA$.
5. **Not every matrix has an inverse:** $A$ has an inverse exactly when its determinant $ad-bc\ne0$.
6. The **invertible** $2\times2$ matrices form a group under multiplication, called $GL(2,\mathbb{R})$. All $2\times2$ matrices form an abelian group under addition.

**Numbered method: multiply two matrices.**

1. Check the sizes allow the product. For $2\times2$ matrices they always do.
2. Row 1 of $A$ with column 1 of $B$ gives the top-left entry.
3. Continue: row 1 with column 2, then row 2 with column 1, then row 2 with column 2.
4. Check with an easy case, such as $AI=A$, when you can.

## Key terms

| Term | Meaning |
|---|---|
| Set | A collection of objects, written $S$. |
| Ordered pair | Two elements $a,b$ with the order fixed: $(a,b)$ is not the same as $(b,a)$. |
| Binary operation | A rule $*$ that gives exactly one element $a*b\in S$ for every ordered pair $a,b\in S$. |
| Closure | For all $a,b\in S$, the answer $a*b$ is also in $S$. Part of being a binary operation. |
| Modulo $n$ | Arithmetic on remainders on division by $n$; $a\equiv b\pmod n$ means $a-b$ is a multiple of $n$. |
| Least non-negative residue | The remainder $r$ with $0\le r<n$ in $a=qn+r$. |
| $\mathbb{Z}_n$ | The set $\{0,1,\dots,n-1\}$ with addition and multiplication modulo $n$. |
| Fermat's little theorem | For prime $p$ and $p\nmid a$: $a^{p-1}\equiv 1\pmod p$. |
| Matrix multiplication | The row-times-column product $AB$ of two matrices. |
| Identity matrix | $I=\begin{pmatrix} 1 & 0 \\ 0 & 1\end{pmatrix}$, with $AI=IA=A$. |
| Determinant | For $A=\begin{pmatrix} a & b \\ c & d\end{pmatrix}$, $\det A=ad-bc$. |
| Inverse matrix | $A^{-1}$ with $AA^{-1}=A^{-1}A=I$; it exists when $\det A\ne0$. |
| Counterexample | A single pair $(a,b)$ for which a claim fails; it disproves a "for all" statement. |

## Worked examples

### Example 1: Fermat's little theorem with a large power (4 marks)

Find the least non-negative residue of $3^{2026}$ modulo $7$.

Solution: $7$ is prime and $7\nmid 3$, so $3^{6}\equiv1\pmod 7$ (M1). Divide $2026$ by $6$: $2026=6\times337+4$ (M1). So

$$3^{2026}=(3^{6})^{337}\times 3^{4}\equiv 1^{337}\times 81\equiv 81\equiv 4 \pmod 7.$$

$81=7\times11+4$, so the remainder is $4$ (A1). Check: $3^4=81\equiv4$, and $3^{2026}\equiv 4\pmod 7$ (A1 accuracy of working).

### Example 2: showing an operation is closed (3 marks)

On $S=\{1,2,3,4\}$ define $a*b$ as the remainder of $ab$ on division by $5$. Show that $*$ is a binary operation on $S$.

Solution: a remainder on division by $5$ is one of $0,1,2,3,4$ (M1). The remainder is $0$ only when $5\mid ab$, which requires $5\mid a$ or $5\mid b$; but $a,b\in\{1,2,3,4\}$ and none is divisible by $5$ (M1). So every answer lies in $\{1,2,3,4\}=S$, and each ordered pair has exactly one remainder, so $*$ is closed and is a binary operation on $S$ (A1).

### Example 3: matrix multiplication is not commutative (4 marks)

$A=\begin{pmatrix} 1 & 2 \\ 0 & 1\end{pmatrix}$ and $B=\begin{pmatrix} 1 & 0 \\ 2 & 1\end{pmatrix}$. Find $AB$ and $BA$ and show that $AB\ne BA$.

Solution:

$$AB=\begin{pmatrix} 1(1)+2(2) & 1(0)+2(1) \\ 0(1)+1(2) & 0(0)+1(1)\end{pmatrix}=\begin{pmatrix} 5 & 2 \\ 2 & 1\end{pmatrix}$$ (M1 A1),

$$BA=\begin{pmatrix} 1(1)+0(0) & 1(2)+0(1) \\ 2(1)+1(0) & 2(2)+1(1)\end{pmatrix}=\begin{pmatrix} 1 & 2 \\ 2 & 5\end{pmatrix}$$ (M1). Since $AB\ne BA$ (for example $5\ne1$ in the top-left entry), matrix multiplication is not commutative (A1).

### Example 4: solving a linear congruence (3 marks)

Solve $4x\equiv 3\pmod 7$ for $x\in\{0,1,\dots,6\}$.

Solution: list multiples of $4$ modulo $7$: $4\times1=4$, $4\times2=8\equiv1\pmod 7$ (M1). So the inverse of $4$ modulo $7$ is $2$. Multiply both sides by $2$:

$$x\equiv 2\times3=6\pmod 7$$ (M1 A1). Check: $4\times6=24=3\times7+3\equiv3$. So $x=6$.

## Exam technique and mark-scheme wording

- "State whether $*$ is a binary operation on $S$" needs the word **closed** and a reason. "The table has only elements of $S$" earns the mark only if you say the table covers **every** ordered pair.
- When you show closure by a table, say: "every entry is an element of $S$, so $S$ is closed under $*$".
- When you disprove commutativity or associativity, give one clear **counterexample** with both sides worked out: "$AB=\dots$, $BA=\dots$, so $AB\ne BA$". A general statement without numbers earns no accuracy mark.
- For Fermat's little theorem, write the condition $p$ prime, $p\nmid a$ and state $a^{p-1}\equiv1\pmod p$ before you use it.
- Modular answers must be the **least non-negative** residue in the range $0$ to $n-1$. $x\equiv -1\pmod 7$ is usually accepted but $x=6$ is safer.
- Matrix products: show the arithmetic for at least one entry. A bare final matrix can lose the accuracy mark if it is wrong.
- For inverse matrices, quote $\det A=ad-bc$ and state $\det A\ne0$ as the condition for an inverse.

## Common examiner mistakes

1. **Forgetting to check closure.** Writing "$a*b=a+b$ is a binary operation" without saying the answer stays in $S$. Subtract on $\mathbb{N}$ shows why closure can fail.
2. **Using the wrong modulus.** Reducing modulo $6$ when the question says modulo $7$. Underline the modulus in the question.
3. **Using Fermat's little theorem when $p\nmid a$ fails or $p$ is not prime.** $4^6\equiv1\pmod 7$ is false because $7\nmid4$ is true but $4^6$ must be checked; and $a^{5}\equiv1\pmod 6$ is not a theorem at all because $6$ is not prime.
4. **Assuming $AB=BA$.** Matrix multiplication is not commutative; always multiply in the stated order.
5. **Giving a non-unique or out-of-set answer.** Saying "$a*b=\pm\sqrt{ab}$" is not a binary operation because the answer is not unique.
6. **Treating a single example as a proof.** One pair with $a*b=b*a$ or $(a*b)*c=a*(b*c)$ never proves a "for all" statement. Use general letters or a counterexample.
7. **Computing an inverse matrix without the determinant.** State $\det A=ad-bc$ and check it is non-zero before writing $A^{-1}$.

## Self-check quiz

1. State what it means for $*$ to be a binary operation on a set $S$.
2. On $\mathbb{N}=\{1,2,3,\dots\}$, is subtraction a binary operation? Give a reason.
3. Find the least non-negative residue of $2^{100}$ modulo $5$.
4. On $S=\{1,2,3,4\}$ under multiplication modulo $5$, evaluate $3*4$ and $2*3$.
5. $A=\begin{pmatrix} 2 & 1 \\ 1 & 1\end{pmatrix}$ and $B=\begin{pmatrix} 0 & 1 \\ 1 & 0\end{pmatrix}$. Find $AB$ and $BA$.
6. Explain why $A=\begin{pmatrix} 1 & 2 \\ 2 & 4\end{pmatrix}$ has no inverse.
7. Solve $3x\equiv 1\pmod{11}$ for $x\in\{0,1,\dots,10\}$.
8. Is the rule $a*b=a+b+1$ on $\mathbb{Z}$ a binary operation on $\mathbb{Z}$? Justify your answer.

```youtube
id: 71y3snoLSGc
title: Binary Operations (definition) : ExamSolutions Maths Revision
channel: ExamSolutions
```

```youtube
id: jKoMerdR2Ig
title: Binary Operations (Closure) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. A rule that assigns to every ordered pair $(a,b)$ of elements of $S$ exactly one element $a*b$ of $S$. (Closure and uniqueness are both part of the definition.)
2. No. $1-2=-1\notin\mathbb{N}$, so $\mathbb{N}$ is not closed under subtraction.
3. $2^4=16\equiv1\pmod 5$, so $2^{100}=(2^4)^{25}\equiv1^{25}=1\pmod 5$. Answer $1$.
4. $3\times4=12\equiv2\pmod 5$, so $3*4=2$. $2\times3=6\equiv1\pmod 5$, so $2*3=1$.
5. $AB=\begin{pmatrix} 2(0)+1(1) & 2(1)+1(0) \\ 1(0)+1(1) & 1(1)+1(0)\end{pmatrix}=\begin{pmatrix} 1 & 2 \\ 1 & 1\end{pmatrix}$. $BA=\begin{pmatrix} 0(2)+1(1) & 0(1)+1(1) \\ 1(2)+0(1) & 1(1)+0(1)\end{pmatrix}=\begin{pmatrix} 1 & 1 \\ 2 & 1\end{pmatrix}$. Different, so not commutative.
6. $\det A=1\times4-2\times2=4-4=0$. A matrix with zero determinant has no inverse, because $A\begin{pmatrix} 1 \\ -2\end{pmatrix}=\mathbf{0}$ with $\begin{pmatrix} 1 \\ -2\end{pmatrix}\ne\mathbf{0}$, so $A$ cannot be reversed.
7. $3\times4=12\equiv1\pmod{11}$, so the inverse of $3$ is $4$ and $x\equiv4\pmod{11}$. Check: $3\times4=12=11+1$. Answer $x=4$.
8. Yes. For any integers $a,b$, $a+b+1$ is a unique integer, so the rule is closed and gives exactly one answer for every ordered pair.
