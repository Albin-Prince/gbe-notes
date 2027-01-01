**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA7.

## What you need to know

A **discrete random variable** (DRV) $X$ takes values that can be listed, each with a probability. When $X$ is equally likely to take each of the values $1,2,\ldots,n$ it has the **discrete uniform distribution**, with

$$P(X=r)=\frac1n \quad (r=1,2,\ldots,n).$$

Its mean and variance are

$$E(X)=\frac{n+1}{2}, \qquad \operatorname{Var}(X)=\frac{n^2-1}{12}.$$

This note **proves** both formulae from the definition of expectation. The proof uses two standard sums of series from the compulsory content of the course.

**Analogy:** the formulae are shortcuts on a calculator. The proof is the long division behind them: you need to show where the shortcut comes from, so you can trust it for every $n$ and not just for a die you checked by hand.

### 1. What you may quote and what you prove

Three results are used. The first two are standard sums (from the compulsory content D3):

$$\sum_{r=1}^{n} r=\frac{n(n+1)}{2}, \qquad \sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}, \qquad \sum_{r=1}^{n} c=nc.$$

A proof question usually allows the first two to be quoted, but you should be able to derive $\sum r$ quickly and to prove $\sum r^2$ by induction.

### 2. Proof that $E(X)=\frac{n+1}{2}$

1. By definition $E(X)=\sum_r r P(X=r)$.
2. Each value has probability $\frac1n$: $E(X)=\sum_{r=1}^{n} r\cdot\frac1n=\frac1n\sum_{r=1}^{n} r$.
3. Use $\sum_{r=1}^{n} r=\frac{n(n+1)}{2}$.
4. Then $E(X)=\frac1n\cdot\frac{n(n+1)}{2}=\frac{n+1}{2}$.

### 3. Where $\sum r$ comes from (pairing)

Write the sum forwards and backwards:
$$S=1+2+\cdots+(n-1)+n, \qquad S=n+(n-1)+\cdots+2+1.$$
Add the two lines: each of the $n$ columns adds to $n+1$, so $2S=n(n+1)$ and $S=\frac{n(n+1)}{2}$.

### 4. Proof that $\sum r^2=\frac{n(n+1)(2n+1)}{6}$

Prove $P(n)$: $\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}$ for all $n\ge1$.

1. Base case $n=1$: left side $1^2=1$; right side $\frac{1\cdot2\cdot3}{6}=1$. True.
2. Assume true for $n=k$: $\sum_{r=1}^{k} r^2=\frac{k(k+1)(2k+1)}{6}$.
3. For $n=k+1$: $\sum_{r=1}^{k+1} r^2=\frac{k(k+1)(2k+1)}{6}+(k+1)^2$
$=\frac{k+1}{6}\left[k(2k+1)+6(k+1)\right]=\frac{k+1}{6}(2k^2+7k+6)=\frac{(k+1)(k+2)(2k+3)}{6}$.
4. This is the required formula with $k+1$ in place of $n$, so by induction the result holds for all $n\ge1$.

Alternatively, use differences of cubes: $(r+1)^3-r^3=3r^2+3r+1$. Summing $r=1$ to $n$ and cancelling gives $(n+1)^3-1=3\sum r^2+3\sum r+n$, and solving for $\sum r^2$ gives the same formula.

### 5. Finding $E(X^2)$

1. $E(X^2)=\sum_{r=1}^{n} r^2\cdot\frac1n=\frac1n\sum_{r=1}^{n} r^2$.
2. Substitute $\sum r^2=\frac{n(n+1)(2n+1)}{6}$: $E(X^2)=\frac{n(n+1)(2n+1)}{6n}=\frac{(n+1)(2n+1)}{6}$.

### 6. Proof that $\operatorname{Var}(X)=\frac{n^2-1}{12}$

1. $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$.
2. Substitute: $\operatorname{Var}(X)=\frac{(n+1)(2n+1)}{6}-\frac{(n+1)^2}{4}$.
3. Common denominator 12: $=\frac{2(n+1)(2n+1)-3(n+1)^2}{12}$.
4. Factor out $(n+1)$: $=\frac{(n+1)\left[2(2n+1)-3(n+1)\right]}{12}=\frac{(n+1)(4n+2-3n-3)}{12}$.
5. $=\frac{(n+1)(n-1)}{12}=\frac{n^2-1}{12}$.

That completes both proofs. The same argument shows the result is valid for every $n\ge1$: when $n=1$, $\operatorname{Var}(X)=0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Discrete uniform distribution | Every one of the values $1,\ldots,n$ is equally likely |
| $P(X=r)=\frac1n$ | Probability of each value |
| Expectation | $E(X)=\sum r P(X=r)$ |
| $E(X^2)$ | $\sum r^2 P(X=r)$ |
| Variance | $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$ |
| $\sum r$ | $\frac{n(n+1)}{2}$ |
| $\sum r^2$ | $\frac{n(n+1)(2n+1)}{6}$ |
| Induction | Proof method: base case, assume for $n=k$, prove for $n=k+1$ |
| Base case | The first value of $n$ for which the statement is checked |
| Method of differences | Summing $(r+1)^3-r^3$ so that most terms cancel |
| Standard result | A formula you may quote without proof |
| $\operatorname{Var}(X)\ge0$ | A check: variance can be zero but never negative |

## Worked examples

### Example 1: check both formulae for a fair die (4 marks)

Use the definition to verify $E(X)=\frac72$ and $\operatorname{Var}(X)=\frac{35}{12}$ for $n=6$.

1. $E(X)=\frac16(1+2+3+4+5+6)=\frac{21}{6}=\frac72$. (M1 A1)
2. $E(X^2)=\frac16(1+4+9+16+25+36)=\frac{91}{6}$. (M1)
3. $\operatorname{Var}(X)=\frac{91}{6}-\frac{49}{4}=\frac{182-147}{12}=\frac{35}{12}$. (A1)
4. Formula check: $\frac{n^2-1}{12}=\frac{36-1}{12}=\frac{35}{12}$.

### Example 2: prove $\sum_{r=1}^{n} r^2$ by induction (6 marks)

Prove by induction that $\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}$ for $n\ge1$.

1. Base case $n=1$: $1=\frac{1\cdot2\cdot3}{6}=1$. (B1)
2. Assume $\sum_{r=1}^{k} r^2=\frac{k(k+1)(2k+1)}{6}$ for some $k$. (M1 A1)
3. Then $\sum_{r=1}^{k+1} r^2=\frac{k(k+1)(2k+1)}{6}+(k+1)^2$ (M1)
$=\frac{k+1}{6}\left[2k^2+k+6k+6\right]=\frac{(k+1)(2k^2+7k+6)}{6}=\frac{(k+1)(k+2)(2k+3)}{6}$. (A1)
4. This is the formula with $n=k+1$; by induction it holds for all $n\ge1$. (A1)

### Example 3: verify the variance formula for $n=4$ (3 marks)

1. $E(X)=\frac{4+1}{2}=\frac52$ and $E(X^2)=\frac{1+4+9+16}{4}=\frac{30}{4}=\frac{15}{2}$. (M1)
2. $\operatorname{Var}(X)=\frac{15}{2}-\frac{25}{4}=\frac{30-25}{4}=\frac54$. (M1)
3. Formula: $\frac{n^2-1}{12}=\frac{15}{12}=\frac54$. Agrees. (A1)

### Example 4: derive the variance from $(x-\bar x)^2$ (5 marks)

For uniform $X$ on $1,\ldots,n$, show that $\frac1n\sum (r-\mu)^2=\frac{n^2-1}{12}$, where $\mu=\frac{n+1}{2}$.

1. $r-\mu=r-\frac{n+1}{2}$, so $\sum (r-\mu)^2=\sum r^2-2\mu\sum r+n\mu^2$. (M1)
2. Substitute $\sum r=\frac{n(n+1)}{2}=n\mu$: $\sum (r-\mu)^2=\sum r^2-2n\mu^2+n\mu^2=\sum r^2-n\mu^2$. (M1)
3. Divide by $n$: $\operatorname{Var}(X)=\frac{\sum r^2}{n}-\mu^2=E(X^2)-[E(X)]^2$. (M1)
4. This is the stated variance formula, so $\operatorname{Var}(X)=\frac{n^2-1}{12}$ as proved above. (A1 A1)

## Exam technique and mark-scheme wording

- "Show that" questions need every algebra step: a result given in the question is the target, so end with exactly the required expression.
- For induction, write three labelled parts: base case, assumption ("assume the result is true for $n=k$"), and the step to $k+1$ with the target formula reached. Then write the concluding sentence "so by induction the result holds for all $n\ge1$".
- Quote standard sums with their conditions: $\sum_{r=1}^{n} r$ and $\sum_{r=1}^{n} r^2$ may be used without proof unless they are the result being asked for.
- Show the factorisation of $(n+1)(n-1)=n^2-1$ to finish the variance proof.
- If the question gives $\operatorname{Var}(X)=E(X^2)-\mu^2$ as a definition, use it directly; do not re-derive it.
- An "explain" mark (AO2) is earned by saying why each step is valid: for example "each of the $n$ values has probability $\frac1n$, so the factor $\frac1n$ can be taken outside the sum".

## Common examiner mistakes

1. Writing $\sum r=\frac{n(n-1)}{2}$. Wrong: $\frac{n(n+1)}{2}$.
2. Forgetting the factor $\frac1n$ in $E(X)=\sum rP(X=r)$, so the mean comes out as $\frac{n(n+1)}{2}$ instead of $\frac{n+1}{2}$.
3. In induction, using the statement to be proved (for example assuming the $k+1$ case). Assume only for $n=k$.
4. Omitting the base case, or writing "true for $n=1$" without showing the arithmetic.
5. Using the variance formula $\frac{n^2-1}{12}$ for the standard deviation. The standard deviation is the square root of that.
6. Using $\frac{n^2-1}{12}$ with $n$ = the largest value when the values do not start at 1; shift first.
7. In the algebra, dropping the minus sign: $2(2n+1)-3(n+1)=n-1$, not $n+1$.
8. Forgetting the concluding sentence of an induction proof; a proof without it is incomplete.

## Self-check quiz

1. State $E(X)$ for a uniform distribution on $1,\ldots,7$.
2. State $\operatorname{Var}(X)$ for a uniform distribution on $1,\ldots,9$.
3. Use the pairing method to evaluate $1+2+\cdots+5$.
4. Given $E(X^2)=\frac{(n+1)(2n+1)}{6}$ and $E(X)=\frac{n+1}{2}$, show that $\operatorname{Var}(X)=\frac{n^2-1}{12}$.
5. Prove the base case $n=1$ of $\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}$.
6. A uniform distribution on $1,\ldots,n$ has $\operatorname{Var}(X)=10$. Find $n$.
7. Explain why $\operatorname{Var}(X)$ for a uniform distribution on $1,\ldots,n$ is the same as for $a,\ldots,a+n-1$.
8. Check that the formula $\frac{n^2-1}{12}$ gives the correct variance for $n=1$.

```youtube
id: mvnyAFCCRxs
title: OCR MEI Statistics Minor G: Discrete Uniform Distributions: 02 Deriving E(X)
channel: TLMaths
```

```youtube
id: 5a39LdgdT60
title: OCR MEI Statistics Minor G: Discrete Uniform Distributions: 03 Deriving Var(X)
channel: TLMaths
```

## Self-check answers

1. $E(X)=\frac{7+1}{2}=4$. (A1)
2. $\operatorname{Var}(X)=\frac{81-1}{12}=\frac{80}{12}=\frac{20}{3}\approx6.67$. (A1)
3. $S=1+2+3+4+5$ and $S=5+4+3+2+1$; adding gives $2S=5\times6$, so $S=15$. (M1 A1)
4. $\frac{(n+1)(2n+1)}{6}-\frac{(n+1)^2}{4} =\frac{2(n+1)(2n+1)-3(n+1)^2}{12} =\frac{(n+1)(4n+2-3n-3)}{12} =\frac{(n+1)(n-1)}{12} =\frac{n^2-1}{12}$. (M1 M1 A1 A1)
5. Left side $1^2=1$; right side $\frac{1\cdot2\cdot3}{6}=1$; the two sides agree. (B1)
6. $\frac{n^2-1}{12}=10 \Rightarrow n^2=121 \Rightarrow n=11$. (M1 A1)
7. Shifting every value by the same constant $a-1$ leaves every deviation $r-\mu$ unchanged, so the variance is unchanged. (B1 B1)
8. $\frac{1^2-1}{12}=0$: the only value is 1, the mean is 1, and there is no spread. Correct. (B1)
