**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG2.

## What you need to know

A binary operation combines two elements $a,b$ of a set $S$ into one answer $a*b$. For many operations the order of the inputs matters. This note defines **commutativity**, shows how to prove and disprove it, and links it to **abelian groups**.

**Analogy:** putting on socks and then shoes is one order; shoes and then socks is another. If the final result is the same whatever order you use, the two actions commute. If some order gives a different result, they do not commute.

### 1. The definition

A binary operation $*$ on a set $S$ is **commutative** if

$$a*b=b*a \quad \text{for all } a,b\in S.$$

Read it carefully:

1. "For all $a,b$" means every ordered pair, with no exceptions.
2. The set matters. An operation can be commutative on one set and not on another.
3. To **prove** commutativity, use general letters $a,b$ and show $a*b=b*a$ by algebra.
4. To **disprove** it, one **counterexample** is enough: find one pair with $a*b\ne b*a$.

The word **abelian** means commutative, and is used for groups: a group with $a*b=b*a$ for all $a,b$ is an abelian group.

### 2. Examples and non-examples

**Commutative on the stated set:**

- Addition and multiplication on $\mathbb{Z}$, $\mathbb{Q}$ and $\mathbb{R}$.
- Addition and multiplication modulo $n$ on $\mathbb{Z}_n$. For example, $2\times4=8\equiv3\pmod 5$ and $4\times2=8\equiv3\pmod 5$.
- Matrix **addition**: $A+B=B+A$ for all matrices of the same size.
- On $\mathbb{R}$, $a*b=a+b+2ab$: swapping $a$ and $b$ does not change the answer.
- On $\mathbb{R}$, $a*b=\max(a,b)$: the larger of the two does not depend on order.
- On $\mathbb{Z}$, $a*b=\lvert a-b\rvert$: for example $1*3=2=3*1$, and $(a-b)^2=(b-a)^2$ shows $a*b=b*a$ for all $a,b$.

**Not commutative:**

- Matrix **multiplication**: $AB\ne BA$ in general.
- Function composition: $f\circ g\ne g\circ f$ in general.
- Subtraction on $\mathbb{Z}$: $5-2=3$ but $2-5=-3$.
- On $\mathbb{Z}$, $a*b=2a+b$: $1*2=4$ but $2*1=5$.

### 3. Commutativity from a Cayley table

A **Cayley table** of an operation $*$ on $S=\{s_1,\dots,s_n\}$ has $s_i$ at the left of row $i$ and $s_j$ at the head of column $j$; the entry is $s_i*s_j$.

The operation is commutative **if and only if** the table is symmetric about its main (top-left to bottom-right) diagonal: the entry in row $i$, column $j$ equals the entry in row $j$, column $i$ for every pair.

Numbered check:

1. Compare $s_i*s_j$ and $s_j*s_i$ for every pair above and below the diagonal.
2. If all pairs agree, $*$ is commutative.
3. If any pair differs, $*$ is not commutative, and that pair is the counterexample.

### 4. Why commutativity matters for inverses

An element $e$ is an **identity** if $e*a=a*e=a$ for every $a$. An element $b$ is an **inverse** of $a$ if

$$a*b=e \quad \text{and} \quad b*a=e.$$

Both equations are required. In a **commutative** operation one equation forces the other, since $a*b=b*a$. In a non-commutative operation, such as matrix multiplication, you must check both: the inverse of a matrix $A$ is defined by $AA^{-1}=A^{-1}A=I$.

### 5. Proof method for modular arithmetic

To show addition or multiplication modulo $n$ is commutative:

1. Let $a,b\in\mathbb{Z}_n$.
2. Work with ordinary integers: $a+b=b+a$ (or $ab=ba$).
3. Equal integers have equal remainders on division by $n$.
4. So $a+_n b=b+_n a$ (or $a\times_n b=b\times_n a$).

## Key terms

| Term | Meaning |
|---|---|
| Binary operation | A rule $*$ giving exactly one element $a*b\in S$ for every ordered pair $a,b\in S$. |
| Commutative | $a*b=b*a$ for all $a,b\in S$. |
| Abelian group | A group whose operation is commutative. |
| Non-commutative | There is at least one pair with $a*b\ne b*a$. |
| Counterexample | One pair showing that a "for all" statement is false. |
| Cayley table | A table with row $i$ and column $j$ giving $s_i*s_j$. |
| Main diagonal | The entries $s_i*s_i$ running from top-left to bottom-right. |
| Symmetric table | The entry in row $i$, column $j$ equals the entry in row $j$, column $i$. |
| Identity element | $e$ with $e*a=a*e=a$ for every $a$ in the set. |
| Inverse element | $b$ with $a*b=b*a=e$. |
| Modular arithmetic | Arithmetic with remainders on division by $n$. |
| Matrix multiplication | Row-times-column product; not commutative in general. |

## Worked examples

### Example 1: proving commutativity (3 marks)

On $\mathbb{R}$ define $a*b=a+b+2ab$. Show that $*$ is commutative.

Solution: let $a,b\in\mathbb{R}$. Then

$$a*b=a+b+2ab$$ (M1),

$$b*a=b+a+2ba=b+a+2ab$$ (M1), and $a+b+2ab=b+a+2ab$ because addition and multiplication of real numbers are commutative. So $a*b=b*a$ for all $a,b$: $*$ is commutative (A1).

### Example 2: proving commutativity from the definition (3 marks)

Prove that multiplication modulo $5$ on $S=\{1,2,3,4\}$ is commutative.

Solution: let $a,b\in S$. Let $r$ be the remainder of $ab$ on division by $5$, so $a*b=r$ (M1). Since ordinary multiplication of integers is commutative, $ba=ab$. So $ba$ has the same remainder $r$ on division by $5$, giving $b*a=r=a*b$ (M1 A1). Hence $*$ is commutative for all $a,b\in S$.

### Example 3: a counterexample with matrices (4 marks)

$A=\begin{pmatrix} 1 & 1 \\ 0 & 1\end{pmatrix}$ and $B=\begin{pmatrix} 1 & 0 \\ 2 & 1\end{pmatrix}$. Show that matrix multiplication is not commutative.

Solution:

$$AB=\begin{pmatrix} 1(1)+1(2) & 1(0)+1(1) \\ 0(1)+1(2) & 0(0)+1(1)\end{pmatrix}=\begin{pmatrix} 3 & 1 \\ 2 & 1\end{pmatrix}$$ (M1 A1),

$$BA=\begin{pmatrix} 1(1)+0(0) & 1(1)+0(1) \\ 2(1)+1(0) & 2(1)+1(1)\end{pmatrix}=\begin{pmatrix} 1 & 1 \\ 2 & 3\end{pmatrix}$$ (M1). Since $AB\ne BA$ (for example the top-left entries are $3$ and $1$), the operation is not commutative (A1).

### Example 4: reading commutativity from a table (4 marks)

On $S=\{0,1,2,3\}$ addition is modulo $4$. The table is shown. Explain how the table shows that addition modulo $4$ is commutative.

| $+$ | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 0 | 1 | 2 | 3 |
| 1 | 1 | 2 | 3 | 0 |
| 2 | 2 | 3 | 0 | 1 |
| 3 | 3 | 0 | 1 | 2 |

Solution: compare entries mirrored in the main diagonal: row 1 column 2 is $3$ and row 2 column 1 is $3$; row 1 column 3 is $0$ and row 3 column 1 is $0$; row 2 column 3 is $1$ and row 3 column 2 is $1$ (M1). The table is symmetric about its main diagonal (M1). Every entry equals the entry in the mirror position, so $a+_4 b=b+_4 a$ for all $a,b\in S$ (M1 A1). So the operation is commutative.

## Exam technique and mark-scheme wording

- Proof questions: start "Let $a,b\in S$." A proof with numbers instead of letters earns no marks.
- End a proof with the conclusion in words: "so $a*b=b*a$ for all $a,b$, hence $*$ is commutative."
- Counterexample questions: work out **both** sides, then state that they differ. "Not commutative" alone is not a proof.
- For a table: say "symmetric about the main diagonal", not just "it is symmetric".
- If a question asks "is this operation commutative?", an answer of "yes" must come with a general proof, and "no" with an explicit pair.
- Do not confuse "commutative" with "associative". Commutative swaps the two inputs; associative moves the brackets. A question that says "commutative" is not asking about brackets.
- In matrix questions, quote the actual products $AB$ and $BA$, not only "matrices do not commute".

## Common examiner mistakes

1. **Testing only one or two pairs and concluding "commutative".** One pair never proves a "for all" statement; use general letters.
2. **Concluding "not commutative" without a counterexample.** Give the pair and both values: $1*2=4$, $2*1=5$.
3. **Confusing commutative with associative.** $(a*b)*c=a*(b*c)$ is associativity, not commutativity.
4. **Saying matrix multiplication is commutative.** It is not; use $AB$ and $BA$ on a simple pair of matrices.
5. **Thinking subtraction is commutative.** $5-2\ne 2-5$.
6. **Claiming function composition is commutative.** For example, $f(x)=x+1$ and $g(x)=x^2$ give $f\circ g=x^2+1$ but $g\circ f=(x+1)^2$.
7. **Checking only one inverse equation without comment.** In a non-commutative operation, $a*b=e$ alone does not make $b$ an inverse of $a$; check both sides.

## Self-check quiz

1. State the definition of a commutative binary operation on a set $S$.
2. Is subtraction on $\mathbb{Z}$ commutative? Justify your answer.
3. On $\mathbb{R}$ define $a*b=a^2+b^2$. Is $*$ commutative? Explain.
4. Addition modulo $7$: show that $5+_7 6=6+_7 5$ and state the value.
5. $A=\begin{pmatrix} 1 & 2 \\ 0 & 1\end{pmatrix}$ and $B=\begin{pmatrix} 1 & 0 \\ 1 & 1\end{pmatrix}$. Find $AB$ and $BA$. Is this a counterexample to commutativity of matrix multiplication?
6. How does a Cayley table show that an operation is commutative?
7. On $\mathbb{Z}$ define $a*b=a-b$. Find $3*5$ and $5*3$. Is $*$ commutative?
8. True or false: every group of order $4$ is abelian. Give a reason.

```youtube
id: lxRYOUq7qT4
title: Binary Operations (Commutative) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $a*b=b*a$ for all $a,b\in S$.
2. No. For example $5-2=3$ but $2-5=-3$, and $3\ne-3$.
3. Yes. $a*b=a^2+b^2=b^2+a^2=b*a$ for all real $a,b$.
4. $5+6=11\equiv4\pmod 7$ and $6+5=11\equiv4\pmod 7$. Both equal $4$.
5. $AB=\begin{pmatrix} 1(1)+2(1) & 1(0)+2(1) \\ 0(1)+1(1) & 0(0)+1(1)\end{pmatrix}=\begin{pmatrix} 3 & 2 \\ 1 & 1\end{pmatrix}$. $BA=\begin{pmatrix} 1(1)+0(0) & 1(2)+0(1) \\ 1(1)+1(0) & 1(2)+1(1)\end{pmatrix}=\begin{pmatrix} 1 & 2 \\ 1 & 3\end{pmatrix}$. Different, so yes: this pair is a counterexample.
6. The table is symmetric about its main diagonal: every entry equals the entry in the mirror position, so $s_i*s_j=s_j*s_i$ for all pairs.
7. $3*5=3-5=-2$ and $5*3=5-3=2$. Not equal, so $*$ is not commutative.
8. True. The only groups of order $4$ are the cyclic group $\mathbb{Z}_4$ and the Klein four-group, and both are abelian. (Directly: an element of order $4$ gives $\mathbb{Z}_4$; otherwise every non-identity element has order $2$, which forces $a*b=b*a$.)
