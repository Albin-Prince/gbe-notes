**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG3.

## What you need to know

For an operation with two inputs you already write $a*b$ with no brackets. With three inputs, $a*b*c$ is ambiguous unless the two ways of bracketing give the same answer. **Associativity** is the property that makes this true, and it is one of the group axioms.

**Analogy:** choose a route from three places $A\to B\to C\to D$. Going "($A$ to $B$) then ($B$ to $D$)" or "($A$ to $C$) then ($C$ to $D$)" covers the same journey. If the order of grouping never changes the result, the operation is associative.

### 1. The definition

A binary operation $*$ on a set $S$ is **associative** if

$$(a*b)*c=a*(b*c) \quad \text{for all } a,b,c\in S.$$

Read it carefully:

1. The order of the elements $a,b,c$ stays the same. Only the brackets move.
2. "For all $a,b,c$" means every triple in $S$.
3. To **prove** associativity, take general $a,b,c$ and show the two sides are equal by algebra.
4. To **disprove** it, one triple with different values on the two sides is enough.
5. Associativity is not the same as commutativity. Commutativity swaps inputs; associativity moves brackets.

When an operation is associative, we may write $a*b*c$ without brackets. Powers also make sense: $a^3=(a*a)*a=a*(a*a)$.

### 2. Associative operations

- Addition and multiplication on $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$: $(a+b)+c=a+(b+c)$.
- Addition and multiplication modulo $n$: proved from the integer version (step 3 below).
- Matrix multiplication: $(AB)C=A(BC)$ for all matrices where the products exist.
- Function composition: $(f\circ g)\circ h=f\circ(g\circ h)$.
- On $\mathbb{R}$, $a*b=a+b+ab$ and $a*b=a+b-2ab$: the algebra works out (see Example 2).
- On $\mathbb{Z}$, $a*b=a+b+1$: $(a*b)*c=a+b+1+c+1=a+b+c+2$, and the same for $a*(b*c)$.

### 3. Non-associative operations

- **Subtraction** on $\mathbb{Z}$: $(3-2)-1=0$ but $3-(2-1)=2$.
- **Midpoint average** $a*b=\frac{a+b}{2}$ on $\mathbb{Q}$: $(0*2)*4=1*4=2.5$ but $0*(2*4)=0*3=1.5$.
- **Absolute difference** $a*b=\lvert a-b\rvert$ on $\mathbb{Z}$: $(1*2)*3=1*3=2$ but $1*(2*3)=1*1=0$.
- **Division** on the non-zero reals: $(8\div4)\div2=1$ but $8\div(4\div2)=4$.

A single triple where the two sides differ is a complete disproof.

### 4. Proof method for modular arithmetic

To show that addition (or multiplication) modulo $n$ is associative on $\mathbb{Z}_n$:

1. Let $a,b,c\in\mathbb{Z}_n$.
2. Denote by $r$ the remainder of $(a+b)+c$ modulo $n$; then $(a+_n b)+_n c=r$.
3. As integers, $(a+b)+c=a+(b+c)$.
4. So $a+(b+c)$ has the same remainder $r$ on division by $n$.
5. Hence $a+_n(b+_n c)=r=(a+_n b)+_n c$. The same argument works with multiplication in place of addition.

### 5. Proof that matrix multiplication is associative

For $2\times2$ matrices, write $(AB)_{ij}=\sum_{k=1}^{2} a_{ik}b_{kj}$. Then

$$((AB)C)_{ij}=\sum_{k}a_{ik}(BC)_{kj}=\sum_{k}a_{ik}\left(\sum_{l}b_{kl}c_{lj}\right)=\sum_{l}\left(\sum_{k}a_{ik}b_{kl}\right)c_{lj}=(A(BC))_{ij}.$$

The middle step uses associativity and distributivity of real numbers. So $(AB)C=A(BC)$ for all $2\times2$ matrices.

## Key terms

| Term | Meaning |
|---|---|
| Binary operation | A rule $*$ giving exactly one element $a*b\in S$ for every ordered pair in $S$. |
| Associative | $(a*b)*c=a*(b*c)$ for all $a,b,c\in S$. |
| Non-associative | At least one triple where $(a*b)*c\ne a*(b*c)$. |
| Bracketing | The choice of which pair is combined first. |
| Commutativity | $a*b=b*a$; swapping the inputs. Different from associativity. |
| Integer representative | An ordinary integer whose remainder modulo $n$ equals a given element of $\mathbb{Z}_n$. |
| Remainder argument | Proving a modular law by passing to integers and taking remainders. |
| Summation notation | $(AB)_{ij}=\sum_k a_{ik}b_{kj}$ names entry $(i,j)$ of a matrix product. |
| Function composition | $(f\circ g)(x)=f(g(x))$; associative but not commutative in general. |
| Powers of an element | $a^1=a$ and $a^{n+1}=a^n*a$; well defined when $*$ is associative. |
| Group axiom | One of the four rules (closure, associativity, identity, inverse) a group must satisfy. |

## Worked examples

### Example 1: disproving associativity (2 marks)

On $\mathbb{Z}$ define $a*b=a-b$. Show that $*$ is not associative.

Solution: take $a=3$, $b=2$, $c=1$. Then $(3*2)*1=1*1=1-1=0$, but $3*(2*1)=3*1=3-1=2$ (M1). Since $0\ne2$, the operation is not associative (A1).

### Example 2: proving associativity by algebra (4 marks)

On $\mathbb{R}$ define $a*b=a+b+ab$. Show that $*$ is associative.

Solution: let $a,b,c\in\mathbb{R}$. Then

$$(a*b)*c=(a+b+ab)*c=(a+b+ab)+c+(a+b+ab)c$$ (M1)

$$=a+b+c+ab+ac+bc+abc$$ (M1), and

$$a*(b*c)=a+(b+c+bc)+a(b+c+bc)=a+b+c+ab+ac+bc+abc$$ (M1). The two expressions are identical, so $(a*b)*c=a*(b*c)$ for all $a,b,c$ (A1). Hence $*$ is associative.

### Example 3: associativity of matrix multiplication (3 marks)

$A=\begin{pmatrix} 1 & 2 \\ 0 & 1\end{pmatrix}$, $B=\begin{pmatrix} 1 & 0 \\ 1 & 1\end{pmatrix}$, $C=\begin{pmatrix} 2 & 1 \\ 1 & 0\end{pmatrix}$. Verify $(AB)C=A(BC)$.

Solution:

$$AB=\begin{pmatrix} 3 & 2 \\ 1 & 1\end{pmatrix}, \quad (AB)C=\begin{pmatrix} 3(2)+2(1) & 3(1)+2(0) \\ 1(2)+1(1) & 1(1)+1(0)\end{pmatrix}=\begin{pmatrix} 8 & 3 \\ 3 & 1\end{pmatrix}$$ (M1);

$$BC=\begin{pmatrix} 1(2)+0(1) & 1(1)+0(0) \\ 1(2)+1(1) & 1(1)+1(0)\end{pmatrix}=\begin{pmatrix} 2 & 1 \\ 3 & 1\end{pmatrix}, \quad A(BC)=\begin{pmatrix} 1(2)+2(3) & 1(1)+2(1) \\ 0(2)+1(3) & 0(1)+1(1)\end{pmatrix}=\begin{pmatrix} 8 & 3 \\ 3 & 1\end{pmatrix}$$ (M1). Both sides equal $\begin{pmatrix} 8 & 3 \\ 3 & 1\end{pmatrix}$, so $(AB)C=A(BC)$ in this case (A1).

### Example 4: associativity modulo $7$ (3 marks)

Under multiplication modulo $7$, calculate $(3*4)*2$ and $3*(4*2)$.

Solution: $3*4$ is the remainder of $12$ on division by $7$, so $3*4=5$ (M1). Then $5*2$ is the remainder of $10$, so $(3*4)*2=3$ (M1). Also $4*2=8\equiv1$, so $3*(4*2)=3*1=3$ (A1). Both are $3$, as expected since multiplication modulo $7$ is associative.

## Exam technique and mark-scheme wording

- "Prove that $*$ is associative" needs general letters. "Let $a,b,c\in S$. Then $(a*b)*c=\dots$ and $a*(b*c)=\dots$, which are equal."
- Disproving: state the triple clearly: "Take $a=3$, $b=2$, $c=1$." Then give both values. "Clearly not associative" earns nothing.
- Show **both** bracketings in full for the triple you choose. One side only loses the accuracy mark.
- For modular proofs, refer to the integer calculation and "the same remainder": "$(a+b)+c=a+(b+c)$ as integers, so the remainders modulo $n$ are equal".
- For matrix proofs, state that the result holds for all $2\times2$ matrices, not just one example. One example verifies, it does not prove.
- Do not say "associative because "the answer is the same"" without the two bracketed expressions. Name the property in words at the end.
- If a question says "is the operation associative and commutative?", answer each in a separate sentence with its own reason.

## Common examiner mistakes

1. **Confusing associativity with commutativity.** $(a*b)*c=a*(b*c)$ is associative; $a*b=b*a$ is commutative. An operation can have one without the other (matrix multiplication has associativity but not commutativity).
2. **Using a proof with numbers for "for all".** General letters are needed to prove; a counterexample is needed to disprove.
3. **Counterexample with only one side worked out.** Give both $(a*b)*c$ and $a*(b*c)$.
4. **Assuming subtraction is associative.** $(3-2)-1=0\ne 3-(2-1)=2$.
5. **Assuming every operation is associative.** The midpoint average $\frac{a+b}{2}$ is not.
6. **Treating one verified triple of matrices as proof.** A general proof uses the summation definition of the product.
7. **Losing the modulus.** In $(a*_n b)*_n c$ reduce the inner result modulo $n$ before combining with $c$.

## Self-check quiz

1. State the definition of an associative binary operation on a set $S$.
2. On $\mathbb{Z}$ define $a*b=a-b$. Find $(5*3)*2$ and $5*(3*2)$. Is $*$ associative?
3. On $\mathbb{R}$ define $a*b=\frac{a+b}{2}$. Show with a counterexample that $*$ is not associative.
4. Explain why $(a*b)*c=a*(b*c)$ allows $a*b*c$ to be written without brackets.
5. Under multiplication modulo $5$, find $(2*3)*4$ and $2*(3*4)$.
6. State whether matrix multiplication is associative. Give one sentence about how this is proved.
7. On $\mathbb{Z}$ define $a*b=a+b+1$. Show that $*$ is associative.
8. True or false: if an operation is associative, it is commutative. Give a reason.

```youtube
id: ycdCqpS8_SA
title: Binary Operations (Associative) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $(a*b)*c=a*(b*c)$ for all $a,b,c\in S$.
2. $(5*3)*2=(5-3)*2=2-2=0$. $5*(3*2)=5*(3-2)=5*1=4$. Since $0\ne4$, $*$ is not associative.
3. Take $a=0$, $b=2$, $c=4$. $(0*2)*4=1*4=2.5$ and $0*(2*4)=0*3=1.5$. Different, so not associative.
4. Because both ways of grouping three consecutive elements give the same result; so the value of a string $a*b*c$ does not depend on brackets.
5. $2*3=6\equiv1$, so $(2*3)*4=1*4=4$. $3*4=12\equiv2$, so $2*(3*4)=2*2=4$. Both are $4$.
6. Yes, it is associative: $(AB)C=A(BC)$. It is proved by writing entries with the summation formula and regrouping the sums.
7. $(a*b)*c=(a+b+1)*c=a+b+1+c+1=a+b+c+2$. $a*(b*c)=a*(b+c+1)=a+b+c+1+1=a+b+c+2$. Equal for all $a,b,c$, so associative.
8. False. Matrix multiplication is associative but not commutative. (A single counterexample defeats the claim.)
