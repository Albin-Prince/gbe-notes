**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, A1.

## What you need to know

**Mathematical induction** is a method of proof that proves a statement $P(n)$ about a positive integer $n$ for every $n$ from a starting value $n_0$ onwards. It does this in two moves: show that the first case is true, then show that each true case forces the next one to be true.

**Analogy:** a long row of dominoes. Knocking over the first domino is the base case. Showing that any falling domino knocks down the next one is the inductive step. Together, they mean every domino falls, no matter how long the row is.

### 1. The statement $P(n)$

$P(n)$ is a claim about the whole number $n$. Examples are "$\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}$", "$7^n-1$ is a multiple of $6$" and "the matrix $M^n$ has top row $(1\ \ n)$ and bottom row $(0\ \ 1)$". Write $P(n)$ out in full before you start. Induction proves a statement you are given; it does not find the formula for you.

### 2. The four-step method

1. **Base case.** Put $n=n_0$ into both sides (or into the statement) and show that it is true. If the claim says $n\ge 1$, use $n_0=1$; if it says $n\ge 2$, use $n_0=2$.
2. **Inductive hypothesis.** Write: "Assume the statement is true for $n=k$, where $k\ge n_0$." State exactly what you are assuming, for example $\sum_{r=1}^{k} r^2=\frac{k(k+1)(2k+1)}{6}$.
3. **Inductive step.** Prove the statement for $n=k+1$, using the hypothesis from step 2. You must use the assumption; without it there is no proof.
4. **Conclusion.** Write: "Therefore, by mathematical induction, the statement is true for all integers $n\ge n_0$." This sentence is worth a mark and must appear.

### 3. Sums of series

1. Write the sum up to $k+1$ as the sum up to $k$ plus the next term: $\sum_{r=1}^{k+1} r^2=\sum_{r=1}^{k} r^2+(k+1)^2$.
2. Replace the sum up to $k$ by the formula in the hypothesis.
3. Factor out the common factor, usually $(k+1)$, and put the rest over one common denominator.
4. Simplify the bracket and match it to the target formula with $n$ replaced by $k+1$. Remember that $2(k+1)+1=2k+3$.

### 4. Divisibility proofs

To prove that $f(n)$ is divisible by $m$ for all $n\ge n_0$:

1. Base case: show that $f(n_0)$ is a multiple of $m$.
2. Hypothesis: write $f(k)=mM$ for some **integer** $M$. Naming the multiple with a letter is essential; it says "some whole number".
3. Find $f(k+1)-f(k)$ and show that it is a multiple of $m$, say $mN$. The usual tool is $a^{k+1}=a\times a^k$.
4. Add back: $f(k+1)=f(k)+mN=mM+mN=m(M+N)$. This is a multiple of $m$ because $M+N$ is an integer.
5. Finish with the induction conclusion and say that $M$ and $N$ are integers.

### 5. Matrix proofs

To prove a formula for $M^n$, where $M$ is a fixed square matrix:

1. Base case: check the formula for $n=1$. It must give $M$ itself.
2. Hypothesis: assume $M^k$ has the proposed form with $n=k$.
3. Step: write $M^{k+1}=M^kM$ and multiply $M^k$ by $M$ on the **right**. The order matters because matrix multiplication is not commutative.
4. Work out each entry: the top-left entry is (top row of $M^k$) multiplied by (left column of $M$), and so on.
5. Show that every entry has the proposed form with $n=k+1$.

### 6. What induction does and does not do

Induction proves a statement true for all $n\ge n_0$. It cannot prove a statement false; one counterexample does that. It also cannot find the formula. Both the base case and the step are needed: a step without a base proves nothing, and a base without a step proves only one case.

## Key terms

| Term | Meaning |
| --- | --- |
| Induction | Proof method: prove $P(n_0)$, then prove that $P(k)$ true implies $P(k+1)$ true |
| Statement $P(n)$ | The claim about the integer $n$ that is to be proved |
| Base case | The proof that $P(n_0)$ is true, the first value |
| Inductive hypothesis | The assumption that $P(k)$ is true for some single integer $k\ge n_0$ |
| Inductive step | The proof that $P(k+1)$ is true, using the hypothesis |
| Conclusion | The sentence "by mathematical induction, true for all $n\ge n_0$" |
| Counterexample | One value of $n$ where the claim fails; disproves a "for all" claim |
| Multiple | $f(n)$ is a multiple of $m$ when $f(n)=mM$ for an integer $M$ |
| Summation notation | $\sum_{r=1}^{n} a_r$ means $a_1+a_2+\dots+a_n$ |
| Matrix power | $M^n$ is $M$ multiplied by itself $n$ times |
| Entry | A number inside a matrix; a $2\times2$ matrix has two rows and two columns |
| Factorial | $n!=1\times2\times\dots\times n$, with $1!=1$ |

## Worked examples

### Example 1 — sum of squares (5 marks)

Prove by induction that $\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}$ for all integers $n\ge 1$.

**Base case $n=1$:** left side $=1^2=1$; right side $=\frac{1\times2\times3}{6}=1$. True. (B1)

**Assume true for $n=k$:** $\sum_{r=1}^{k} r^2=\frac{k(k+1)(2k+1)}{6}$ for some $k\ge 1$. (M1)

**$n=k+1$:**
$$\sum_{r=1}^{k+1} r^2=\frac{k(k+1)(2k+1)}{6}+(k+1)^2$$ (M1)
$$=\frac{(k+1)\left[k(2k+1)+6(k+1)\right]}{6}$$ (M1)
$$=\frac{(k+1)(2k^2+7k+6)}{6}$$
$$=\frac{(k+1)(k+2)(2k+3)}{6}$$ (A1)
This is the formula with $n=k+1$, because $(k+1)+1=k+2$ and $2(k+1)+1=2k+3$.

**Conclusion:** true for $n=1$, and true for $k+1$ whenever it is true for $k$; so by mathematical induction it is true for all $n\ge 1$. (A1)

### Example 2 — divisibility (4 marks)

Prove that $7^n-1$ is divisible by $6$ for all integers $n\ge 1$.

**Base case $n=1$:** $7^1-1=6$, which is divisible by $6$. (B1)

**Assume true for $n=k$:** $7^k-1=6M$ for some integer $M$. (M1)

**$n=k+1$:**
$$7^{k+1}-1=7\times7^k-1=7(7^k-1)+6=7(6M)+6=6(7M+1)$$ (M1)
Here $7M+1$ is an integer, so $7^{k+1}-1$ is a multiple of $6$. (A1)

**Conclusion:** by mathematical induction, $7^n-1$ is divisible by $6$ for all $n\ge 1$.

### Example 3 — a matrix power (4 marks)

The $2\times2$ matrix $M$ has top row $(1\ \ 1)$ and bottom row $(0\ \ 1)$. Prove by induction that for $n\ge 1$, $M^n$ has top row $(1\ \ n)$ and bottom row $(0\ \ 1)$.

**Base case $n=1$:** $M$ has top row $(1\ \ 1)$ and bottom row $(0\ \ 1)$, which is the claim with $n=1$. (B1)

**Assume true for $n=k$:** $M^k$ has top row $(1\ \ k)$ and bottom row $(0\ \ 1)$. (M1)

**$n=k+1$:** $M^{k+1}=M^kM$. Multiply the entries:
- top-left: $1\times1+k\times0=1$
- top-right: $1\times1+k\times1=k+1$
- bottom-left: $0\times1+1\times0=0$
- bottom-right: $0\times1+1\times1=1$ (M1 A1)

So $M^{k+1}$ has top row $(1\ \ k+1)$ and bottom row $(0\ \ 1)$, the claim with $n=k+1$.

**Conclusion:** by mathematical induction, the result is true for all $n\ge 1$.

## Exam technique and mark-scheme wording

- Marks usually split as: base case (1), stating the inductive hypothesis (1), using the hypothesis in the step (method mark), simplifying to the target form (accuracy mark), and the conclusion (1).
- Use the exact phrases: "Assume the statement is true for $n=k$." and "Therefore, by mathematical induction, the statement is true for all $n\ge 1$."
- In the inductive step, start from the expression for $k+1$ and **use** the hypothesis. If the assumption is never used, the step earns no method mark.
- For "show that" sum questions, the target form is given. Write the target with $k+1$ substituted, then show your algebra arrives at it. Do not jump straight from the hypothesis plus next term to the answer.
- For divisibility, name the multiple: "for some integer $M$", and finish with "which is a multiple of 6, so divisible by 6".
- For matrices, state $M^{k+1}=M^kM$ and show the four entries explicitly. Multiplying in the order $MM^k$ is not wrong in value here, but $M^kM$ is the natural and safer way to write it.
- AO2 marks come from explaining why a line is a multiple (because the bracket is an integer) and from a correctly written hypothesis.

## Common examiner mistakes

1. **No base case.** Always prove $P(n_0)$ first; many students lose the first mark.
2. **Circular step.** Writing "assume true for $n=k+1$" and then "therefore true for $n=k+1$". The assumption must be for $n=k$.
3. **Wrong starting value.** Proving $n=0$ when the claim states $n\ge 1$, or forgetting to check $n=1$ when the hypothesis says $k\ge 1$.
4. **Divisibility without the letter.** Saying "$7^k-1$ is divisible by 6" and not writing $7^k-1=6M$ with $M$ an integer. Then the step cannot be scored.
5. **Series algebra slip.** Losing the factor $(k+1)$, or writing $2k+1$ instead of the $2k+3$ needed for $n=k+1$.
6. **No conclusion.** Leaving out the sentence "by mathematical induction ... for all $n\ge n_0$".
7. **Assuming for all $k$.** The hypothesis is for one unspecified $k$; writing "true for all $k$" assumes what is being proved.
8. **Matrix order and entries.** Mixing up rows and columns in $M^kM$, or using $2k$ instead of $k+1$ when simplifying.

## Self-check quiz

1. Prove by induction that $\sum_{r=1}^{n}(2r-1)=n^2$ for all $n\ge 1$.
2. Prove that $3^n-1$ is divisible by $2$ for all $n\ge 1$.
3. The matrix $N$ has top row $(2\ \ 0)$ and bottom row $(0\ \ 1)$. Prove by induction that $N^n$ has top row $(2^n\ \ 0)$ and bottom row $(0\ \ 1)$ for all $n\ge 1$.
4. Prove that $5^n-1$ is a multiple of $4$ for all $n\ge 1$.
5. Prove by induction that $\sum_{r=1}^{n} r(r!)=(n+1)!-1$ for all $n\ge 1$, where $r!=1\times2\times\dots\times r$.
6. Prove by induction that $2^n>n$ for all integers $n\ge 1$.
7. A student writes: "Assume the statement is true for $n=k+1$. Then ... so it is true for $n=k+1$." Explain why this earns no marks, and write the hypothesis correctly for a claim that holds for $n\ge 2$.
8. Prove by induction that $n^3+2n$ is divisible by $3$ for all $n\ge 1$.

```youtube
id: i2dl2S7MeqU
title: A-Level Further Maths: A1-01 Proof by Induction: An Introduction
channel: TLMaths
```

## Self-check answers

1. Base $n=1$: left $=1=1^2$. Assume $\sum_{r=1}^{k}(2r-1)=k^2$. Then $\sum_{r=1}^{k+1}(2r-1)=k^2+\bigl(2(k+1)-1\bigr)=k^2+2k+1=(k+1)^2$. Conclude. (M1 for adding the next term, A1 for the square.)
2. Base $n=1$: $3-1=2$. Assume $3^k-1=2M$, $M$ an integer. Then $3^{k+1}-1=3(3^k-1)+2=6M+2=2(3M+1)$, a multiple of $2$. Conclude. (M1, A1.)
3. Base $n=1$: top row $(2\ \ 0)$, bottom row $(0\ \ 1)$, as required. Assume for $k$. Then $N^{k+1}=N^kN$: top-left $=2^k\times2+0\times0=2^{k+1}$; top-right $=2^k\times0+0\times1=0$; bottom-left $=0\times2+1\times0=0$; bottom-right $=0\times0+1\times1=1$. Conclude. (M1, A1.)
4. Base $n=1$: $5-1=4$. Assume $5^k-1=4M$. Then $5^{k+1}-1=5(5^k-1)+4=20M+4=4(5M+1)$. Conclude. (M1, A1.)
5. Base $n=1$: left $=1\times1!=1$; right $=2!-1=1$. Assume sum up to $k$ is $(k+1)!-1$. Then sum up to $k+1$ is $(k+1)!-1+(k+1)(k+1)!=(k+1)!(1+k+1)-1=(k+2)(k+1)!-1=(k+2)!-1$. Conclude. (M1 for the step, A1 for the factorial form.)
6. Base $n=1$: $2>1$. Assume $2^k>k$. Then $2^{k+1}=2\times2^k>2k=k+k\ge k+1$ because $k\ge1$. Conclude. (M1, A1.)
7. It assumes what it has to prove ($n=k+1$), so the argument is circular and uses no induction hypothesis. Correct: "Assume the statement is true for $n=k$, where $k\ge2$." Then prove it for $n=k+1$ and conclude for all $n\ge2$, after checking the base case $n=2$. (1 mark for the explanation, 1 for the correct hypothesis.)
8. Base $n=1$: $1+2=3$. Assume $k^3+2k=3M$. Then $(k+1)^3+2(k+1)-(k^3+2k)=3k^2+3k+3=3(k^2+k+1)$, so $(k+1)^3+2(k+1)=3M+3(k^2+k+1)=3(M+k^2+k+1)$, a multiple of $3$. Conclude. (M1 for the difference, A1 for the factor $3$.)
