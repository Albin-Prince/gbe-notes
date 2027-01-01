**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, A1.

## What you need to know

A **proof** is a logical argument that shows a statement is true for every case it covers. A statement that looks true but has not been proved is only a **conjecture**. To prove a "for all" statement you must use general letters such as $n$, not examples: one example can never prove a statement about every integer.

**Analogy:** a proof is like a chain of dominoes. Each step (each domino) must touch the one before it, and the first step must rest on something already known. If one step is missing, the chain falls apart and the proof fails.

Every proof in A-level Maths uses one of four methods.

### 1. Proof by deduction

Start from facts you already know (definitions, algebra, previous results) and take logical steps to reach the required statement.

1. Write down what is given and what must be shown.
2. Introduce a general letter for the unknown, for example "let $n$ be an integer".
3. Use algebra or known facts to reach the result.
4. Finish with a sentence that states the conclusion and why it holds (for example "since $n$ is an integer, $8n$ is a multiple of 8").

### 2. Proof by exhaustion

Split all possibilities into a complete list of cases, then prove each case. It is only valid if the list covers every case with none missed.

For example, every integer is even or odd; every integer has remainder $0,1$ or $2$ on division by $3$; every odd number is one of $4k+1$, $4k+3$.

### 3. Disproof by counterexample

To disprove a "for all" statement, one example where it fails is enough. State the example, substitute it and show that the claim is false.

For example, "if $n^2$ is divisible by $4$ then $n$ is divisible by $4$" is false: take $n=2$, then $n^2=4$ is divisible by $4$ but $2$ is not.

### 4. Proof by contradiction

Suppose the statement is false. Follow the logical consequences until you reach a contradiction (something impossible, such as an even number equal to an odd number, or a fraction not in lowest terms). Then the original statement must be true.

The classic example is the proof that $\sqrt2$ is irrational:
1. Assume $\sqrt2$ is rational, so $\sqrt2=\frac{p}{q}$ with integers $p,q$ that share no common factor.
2. Square both sides: $2=\frac{p^2}{q^2}$, so $p^2=2q^2$.
3. Then $p^2$ is even, so $p$ is even. Write $p=2k$.
4. Substitute: $4k^2=2q^2$, so $q^2=2k^2$, and $q$ is even too.
5. Now $p$ and $q$ are both even, so they share the factor $2$. This contradicts step 1. Hence $\sqrt2$ is irrational.

Another standard contradiction proves there are infinitely many prime numbers: assume there are finitely many primes $p_1,\dots,p_n$; then $N=p_1p_2\cdots p_n+1$ leaves remainder $1$ on division by every listed prime, so it has no prime factor from the list, yet every integer greater than $1$ has a prime factor. Contradiction.

**Checking a proof:** every step must follow from the one before; do not write "obviously"; handle all signs and cases; in then-and-only-if proofs you must prove both directions ("if" and "only if").

### 5. Notation in proofs

The symbol $\Rightarrow$ means "implies": $n$ is odd $\Rightarrow$ $n^2$ is odd. The symbol $\Leftarrow$ means "is implied by", and $\Leftrightarrow$ means "implies and is implied by" (if and only if).

- "$P$ is necessary for $Q$" means $Q\Rightarrow P$.
- "$P$ is sufficient for $Q$" means $P\Rightarrow Q$.
- To prove "$P$ if and only if $Q$", prove both $P\Rightarrow Q$ and $Q\Rightarrow P$ separately, and say so.

A statement and its **converse** (swap the two parts) are not the same. "If $n$ is a multiple of $4$ then $n$ is even" is true, but its converse "if $n$ is even then $n$ is a multiple of $4$" is false ($n=2$).

### 6. Proving identities

To prove an identity such as $(a+b)^2=a^2+2ab+b^2$, start with one side (usually the more complicated one) and show step by step that it equals the other side. Do not treat the identity as an equation to solve: never multiply both sides or move terms across, because the result is what you are trying to prove. Write "LHS $=$ ... $=$ RHS" as a chain of equalities and finish with "as required".

## Key terms

| Term | Meaning |
| --- | --- |
| Conjecture | A statement believed true but not yet proved. |
| Theorem | A statement that has been proved. |
| Proof by deduction | Starting from known facts and using logical steps or algebra to reach the result. |
| Proof by exhaustion | Proving a statement by splitting it into a complete set of cases and proving each one. |
| Disproof by counterexample | Showing a general statement is false by giving one example where it fails. |
| Counterexample | A specific example that makes a statement false. |
| Proof by contradiction | Assuming the statement is false and deducing an impossible consequence. |
| Rational number | A number that can be written as $\frac{p}{q}$ with integers $p$ and $q$, $q\ne0$. |
| Irrational number | A real number that is not rational, such as $\sqrt2$ or $\pi$. |
| Lowest terms | A fraction $\frac{p}{q}$ where $p$ and $q$ have no common factor greater than $1$. |
| Even / odd integer | An even integer is $2k$; an odd integer is $2k+1$, for some integer $k$. |
| Necessary and sufficient | "If and only if": the condition is required and is enough. |

## Worked examples

### Example 1: deduction with odd numbers (4 marks)

Prove that $(2n+1)^2-(2n-1)^2$ is a multiple of $8$ for every integer $n$.

1. Expand both squares: $(2n+1)^2=4n^2+4n+1$ and $(2n-1)^2=4n^2-4n+1$. (M1)
2. Subtract: $(4n^2+4n+1)-(4n^2-4n+1)=8n$. (M1 A1)
3. Since $n$ is an integer, $8n$ is a multiple of $8$, so the statement is true for every integer $n$. (A1)

### Example 2: proof by exhaustion (4 marks)

Prove that the square of every odd integer is one more than a multiple of $8$.

1. Every odd integer is congruent to $1,3,5$ or $7$ modulo $8$, so write $n\equiv 1,3,5$ or $7\pmod 8$. (B1)
2. Square each case: $1^2=1$, $3^2=9\equiv1$, $5^2=25\equiv1$, $7^2=49\equiv1\pmod 8$. (M1 A1)
3. Every odd square is therefore congruent to $1$ modulo $8$, so it is one more than a multiple of $8$. (A1)

### Example 3: disproof by counterexample (2 marks)

Disprove the statement: "if $x^2>9$ then $x>3$".

1. Take $x=-4$: $x^2=16>9$, but $-4$ is not greater than $3$. (M1 A1)
2. So the statement is false.

### Example 4: proof by contradiction (5 marks)

Prove that $\sqrt2$ is irrational.

1. Assume $\sqrt2=\frac{p}{q}$ where $p,q$ are integers with no common factor and $q\ne0$. (B1)
2. Squaring gives $2q^2=p^2$, so $p^2$ is even and hence $p$ is even. Write $p=2k$. (M1 A1)
3. Then $2q^2=4k^2$, so $q^2=2k^2$ and $q$ is even as well. (M1)
4. Now $p$ and $q$ are both divisible by $2$, contradicting the assumption that they have no common factor. Hence $\sqrt2$ is irrational. (A1)

## Exam technique and mark-scheme wording

- **"Prove that..."**: use general letters. An answer with numbers only scores no marks, even if the numbers are correct.
- **Deduction**: show every algebraic step. Method marks (M1) are for correct expansion or manipulation, accuracy marks (A1) for the simplified expression and a concluding sentence.
- **Exhaustion**: list the cases and prove each one. Say why the list is complete ("every integer is either even or odd").
- **Counterexample**: state the value, substitute it and show the claim fails. "Try $n=2$: $n^2=4$ is divisible by $4$ but $n=2$ is not" earns full marks.
- **Contradiction**: write the assumption explicitly ("assume, for contradiction, that..."), and finish with a sentence naming the contradiction and the conclusion.
- **"Show that"**: work from the given information towards the printed answer, keeping every line.
- Use AO2 reasoning words: "since", "therefore", "this contradicts".

## Common examiner mistakes

1. Using examples to "prove" a general statement. Correct: use a general letter such as $n$ and show the algebra for all $n$.
2. Skipping the case list in exhaustion, such as only checking odd numbers $4k+1$. Correct: include every case, here $4k+1$ and $4k+3$.
3. Not saying $p/q$ is in lowest terms in the $\sqrt2$ proof. Correct: state "with no common factor" so the final contradiction works.
4. Finishing a contradiction proof without naming the contradiction. Correct: end with "this contradicts...", then state the conclusion.
5. Assuming the converse. "$x^2>9$ so $x>3$" ignores negative $x$; use a counterexample such as $x=-4$.
6. Writing "obviously" or "clearly" in place of a reason. Correct: give the algebra or the fact that justifies the step.
7. Using a decimal or rounded value as if it were exact. Correct: work with exact surds and fractions.

## Self-check quiz

1. Prove that the sum of two odd numbers is even.
2. Prove that the difference of the squares of two consecutive integers is odd.
3. Prove by exhaustion that $n^2+n$ is even for every integer $n$.
4. Disprove: "if $n$ is prime then $n$ is odd".
5. Prove by contradiction that there is no largest integer.
6. Prove that if $a$ and $b$ are rational then $a+b$ is rational.
7. Prove by contradiction that $\sqrt3$ is irrational.
8. Is the statement "if $x^2=16$ then $x=4$" true? Justify your answer.

```youtube
id: aCjmHy943Zg
title: A-Level Maths: A1-01 [Introduction to Proof]
channel: TLMaths
```

```youtube
id: 7p1VgeTZDGw
title: A-Level Maths: A1-11 Proving √2 is Irrational
channel: TLMaths
```

## Self-check answers

1. Let the odd numbers be $2m+1$ and $2n+1$. Their sum is $2m+2n+2=2(m+n+1)$, which is even. (M1 A1)
2. Consecutive integers $n$ and $n+1$: $(n+1)^2-n^2=n^2+2n+1-n^2=2n+1$, which is odd. (M1 A1)
3. If $n$ is even, $n^2+n$ is even $+$ even $=$ even; if $n$ is odd, $n^2$ is odd and odd $+$ odd is even. Every integer is even or odd, so $n^2+n$ is always even. (B1 M1 A1)
4. $n=2$ is prime and even, so the statement is false. (A1)
5. Suppose there is a largest integer $N$. Then $N+1$ is an integer and $N+1>N$, contradicting that $N$ is largest. So there is no largest integer. (M1 A1)
6. Write $a=\frac{p}{q}$ and $b=\frac{r}{s}$ with integers $p,q,r,s$ and $q,s\ne0$. Then $a+b=\frac{ps+rq}{qs}$, a fraction of integers with non-zero denominator, so $a+b$ is rational. (M1 A1)
7. Assume $\sqrt3=\frac{p}{q}$ in lowest terms. Then $3q^2=p^2$, so $3\mid p^2$ and hence $3\mid p$. Write $p=3k$; then $3q^2=9k^2$, so $q^2=3k^2$ and $3\mid q$. Both share the factor $3$, contradicting lowest terms. So $\sqrt3$ is irrational. (M1 A1 A1)
8. False. Take $x=-4$: $x^2=16$ but $x\ne4$. (A1)
