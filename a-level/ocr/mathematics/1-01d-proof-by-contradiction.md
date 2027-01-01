**Specification:** OCR A Level Mathematics A H240 — 1.01d Proof by contradiction (Proof).

## What you need to know

Some statements are hard to prove directly. **Proof by contradiction** proves a statement by showing that its opposite leads to nonsense. You assume that the statement is false, follow the logical consequences, and arrive at a contradiction with a known fact. Since a valid argument cannot reach a false conclusion from true assumptions, the assumption must have been false, so the original statement is true.

**Analogy:** proof by contradiction is like testing a locked door. Rather than trying every key, you suppose you are locked in, walk through the consequences, and find yourself standing outside. The only way out of the tangle is that your starting supposition — "I am locked in" — was wrong all along.

### The method

1. Write down the statement to be proved.
2. Assume the **negation** (the opposite) of the statement, and say so clearly: "Suppose, for contradiction, that …".
3. Use valid algebra and known facts to derive consequences of the assumption.
4. Keep going until you reach a contradiction: something impossible, such as a number being both odd and even, or a fraction not in lowest terms.
5. Conclude: the assumption must be false, so the original statement is true.

### Getting the negation right

| Statement | Negation to assume |
| --- | --- |
| $\sqrt{2}$ is irrational | $\sqrt{2}$ is rational |
| There is no greatest prime | There is a greatest prime $p$ |
| There are infinitely many primes | There are finitely many primes |
| If $n^2$ is even then $n$ is even | $n^2$ is even and $n$ is odd |
| The sum of a rational and an irrational is irrational | the sum is rational |

The negation of "for all" is "there exists one that fails"; the negation of "there is no" is "there is at least one".

### Standard contradictions to know

- **Irrationality of $\sqrt{p}$** for a prime $p$: if $\sqrt{p} = a/b$ in lowest terms, then $a^2 = p b^2$, so $p$ divides $a$; then $p^2$ divides $p b^2$, so $p$ divides $b$, contradicting lowest terms.
- **No greatest prime:** if $p$ were the largest prime, the number $N = (2 \times 3 \times 5 \times \dots \times p) + 1$ is bigger than $p$ and leaves remainder 1 on division by every prime up to $p$, so $N$ has a prime factor bigger than $p$.
- **Even/odd:** "if $n^2$ is even then $n$ is even" — assume $n$ is odd, write $n = 2k + 1$, so $n^2$ is odd, contradiction.
- **Rational + irrational:** if $r$ is rational and $s$ is irrational, assume $r + s = q$ is rational; then $s = q - r$ is a difference of rationals, so rational, contradiction.

## Key terms

| Term | Meaning |
| --- | --- |
| Proof by contradiction | Proving a statement by showing its negation leads to an impossibility |
| Negation | The opposite statement: "not $P$" |
| Rational number | A number that can be written as $a/b$ with $a, b$ integers and $b \ne 0$ |
| Irrational number | A real number that is not rational, such as $\sqrt{2}$ or $\pi$ |
| Lowest terms | Written with no common factor greater than 1 in numerator and denominator |
| Contradiction | Two statements that cannot both be true |
| Prime factor | A prime number that divides a number exactly |
| "Suppose for contradiction" | The opening phrase that states the assumed negation |
| Fundamental theorem of arithmetic | Every integer $> 1$ is a unique product of primes |
| Infinitely many primes | A proved statement shown by combining "no greatest prime" with the fact that primes exist |

## Worked examples

### Example 1: $\sqrt{2}$ is irrational (4 marks)

Prove by contradiction that $\sqrt{2}$ is irrational.

**Solution**

1. Suppose, for contradiction, that $\sqrt{2}$ is rational, so $\sqrt{2} = \dfrac{a}{b}$ with $a, b$ integers, $b \ne 0$, and $\gcd(a,b) = 1$ (M1).
2. Square and rearrange: $2b^2 = a^2$, so $a^2$ is even, hence $a$ is even: $a = 2k$ (M1).
3. Substitute: $2b^2 = 4k^2$, so $b^2 = 2k^2$, hence $b$ is even too (M1).
4. Then 2 divides both $a$ and $b$, contradicting that $a/b$ is in lowest terms. So $\sqrt{2}$ is irrational (A1).

### Example 2: $\sqrt{3}$ is irrational (3 marks)

Prove that $\sqrt{3}$ is irrational.

**Solution**

1. Suppose $\sqrt{3} = a/b$ in lowest terms; then $a^2 = 3b^2$, so $3 \mid a^2$, and as 3 is prime, $3 \mid a$ (M1).
2. Write $a = 3k$: $9k^2 = 3b^2$, so $b^2 = 3k^2$, and similarly $3 \mid b$ (M1).
3. Then $a$ and $b$ share the factor 3, contradicting lowest terms; so $\sqrt{3}$ is irrational (A1).

### Example 3: no greatest prime (4 marks)

Prove by contradiction that there is no greatest prime number.

**Solution**

1. Suppose $p$ is the greatest prime. Consider $N = (2 \times 3 \times 5 \times \dots \times p) + 1$, the product of all primes up to $p$, plus 1 (M1).
2. Dividing $N$ by any prime $q \le p$ leaves remainder 1, so none of these primes divides $N$ (M1).
3. Every integer greater than 1 has a prime factor, so $N$ has a prime factor $r$; since no prime $q \le p$ divides $N$, $r > p$ (M1).
4. This contradicts $p$ being the greatest prime. So there is no greatest prime (A1).

### Example 4: rational plus irrational (3 marks)

Prove that if $r$ is rational and $s$ is irrational then $r + s$ is irrational.

**Solution**

1. Suppose $r + s$ is rational, say $r + s = q$ (1 mark).
2. Then $s = q - r$. The difference of two rationals is rational, so $s$ is rational (1 mark).
3. This contradicts $s$ being irrational, so $r + s$ must be irrational (1 mark).

## Exam technique and mark-scheme wording

- "**Prove by contradiction**": the first line must state the assumption and be the true negation: "Suppose, for contradiction, that …".
- The assumption earns a method mark only if it is the correct negation. Do **not accept** assuming the statement itself, or assuming a weaker statement.
- Each derived step must be justified: "so $p \mid a^2$, and since $p$ is prime, $p \mid a$".
- State the contradiction explicitly: "but $a$ and $b$ are both even, contradicting that $a/b$ is in lowest terms".
- Finish with the conclusion: "so the original statement is true".
- For irrationality proofs, always set the fraction in lowest terms, or state that you cancel common factors first.
- In "explain" parts, say which known fact the contradiction conflicts with.
- Method marks (M1) come from setting up the assumption and the key algebra; the accuracy mark (A1) comes from the contradiction and the conclusion.

## Common examiner mistakes

1. Assuming the opposite of what you want to prove. Correct: assume the negation: to prove $P$, assume not $P$.
2. Not saying why $p \mid a^2$ implies $p \mid a$. Correct: quote that $p$ is prime (Euclid's lemma), or use the prime factor argument.
3. Forgetting to state that the fraction is in lowest terms. Correct: say $\gcd(a, b) = 1$ before squaring.
4. Stopping at the contradiction without the concluding sentence. Correct: end with "so the original statement is true".
5. Trying to prove "if $n^2$ is even then $n$ is even" by assuming $n$ is even. Correct: assume $n$ is odd, then $n^2$ is odd, contradicting $n^2$ even.
6. Checking a few cases instead of reaching a logical contradiction. Correct: follow the algebra to an impossibility.
7. For $N = 2 \times 3 \times \dots \times p + 1$, claiming $N$ is prime. Correct: $N$ has a prime factor greater than $p$; $N$ itself need not be prime.
8. Mixing up "no greatest prime" with "there are infinitely many primes" without linking them. Correct: no greatest prime means the list of primes never ends, so there are infinitely many.

## Self-check quiz

1. State the negation you would assume to prove by contradiction that $\sqrt{5}$ is irrational.
2. Prove by contradiction that if $n^2$ is even then $n$ is even for an integer $n$.
3. Prove that $\sqrt{2}$ is irrational.
4. Why does $a^2$ even imply $a$ even? Give the reason.
5. Prove that there is no largest integer. (Assume there is one, $N$; consider $N + 1$.)
6. Prove that $\sqrt{6}$ is irrational (hint: $6 = 2 \times 3$).
7. Is the sum of two irrational numbers always irrational? Give a counterexample.
8. In the "no greatest prime" proof, what contradiction is reached?

```youtube
id: 67vevv_5PTM
title: A-Level Maths: A1-10 Introducing Proof by Contradiction
channel: TLMaths
```

## Self-check answers

1. Suppose $\sqrt{5}$ is rational, so $\sqrt{5} = a/b$ in lowest terms (1 mark).
2. Suppose $n$ is odd, $n = 2k + 1$. Then $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$ is odd, contradicting that $n^2$ is even. So $n$ is even (2 marks).
3. $\sqrt{2} = a/b$ lowest terms gives $a^2 = 2b^2$, so $a$ even, $a = 2k$, then $b^2 = 2k^2$ so $b$ even: 2 divides both, contradicting lowest terms (4 marks).
4. If $a$ were odd, $a^2$ would be odd (odd × odd = odd), so $a$ cannot be odd; hence $a$ is even (1 mark).
5. Suppose $N$ is the largest integer; $N + 1$ is an integer greater than $N$, contradiction. So there is no largest integer (2 marks).
6. Suppose $\sqrt{6} = a/b$ in lowest terms. Then $a^2 = 6b^2 = 2(3b^2)$, so $a^2$ is even and $a = 2k$. Then $4k^2 = 6b^2$, so $2k^2 = 3b^2$; hence $b^2$ is even, so $b$ is even. Both $a$ and $b$ are even, contradicting lowest terms. So $\sqrt{6}$ is irrational (3 marks).
7. No: $\sqrt{2} + (-\sqrt{2}) = 0$ is rational, though both are irrational (1 mark).
8. The assumption that $p$ is the greatest prime conflicts with the existence of a prime factor $r$ of $N$ with $r > p$ (1 mark).
