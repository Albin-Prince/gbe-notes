**Specification:** OCR A Level Mathematics A H240 — 1.04a Binomial expansion for positive integer powers (Sequences and series).

## What you need to know

A **binomial** is an expression with two terms, such as $(a+b)$ or $(1+2x)$. **Expanding** $(a+b)^n$ means multiplying it out. For example $(a+b)^2=a^2+2ab+b^2$. The **binomial theorem** gives the general pattern for any positive integer power $n$ without long multiplication.

**Analogy:** expanding $(a+b)^n$ is like choosing from two boxes over $n$ rounds: in each round you take either an $a$ or a $b$, and the coefficients count how many routes give the same number of $b$'s.

### 1. The binomial theorem (positive integer $n$)

$$(a+b)^n=\sum_{r=0}^{n}\binom{n}{r}a^{\,n-r}b^{\,r}$$

where

$$\binom{n}{r}=\frac{n!}{r!(n-r)!},\qquad 0!=1.$$

- The **order** of the expansion is $n$: there are $n+1$ terms, from $r=0$ to $r=n$.
- The powers of $a$ start at $n$ and count down; the powers of $b$ start at $0$ and count up. Each term has powers adding to $n$.
- The coefficients $\binom nr$ are the **binomial coefficients**; they form **Pascal's triangle**:

| $n$ | Coefficients |
| --- | --- |
| 1 | 1, 1 |
| 2 | 1, 2, 1 |
| 3 | 1, 3, 3, 1 |
| 4 | 1, 4, 6, 4, 1 |
| 5 | 1, 5, 10, 10, 5, 1 |

- The coefficients are **symmetric**: $\binom nr=\binom n{n-r}$.
- The first and last coefficients are always 1: $\binom n0=\binom nn=1$.
- The sum of all the coefficients is $2^n$ (set $a=b=1$).

### 2. Method: expanding $(a+bx)^n$ (numbered)

1. Write down the coefficients from Pascal's triangle or $\binom nr$.
2. Remember the bracket term is $bx$, so the power of $x$ in the term with $b^r$ is $x^r$.
3. Build each term: $\binom nr a^{n-r}(bx)^r$.
4. Include the sign inside the bracket: if it is $(a-bx)^n$, treat $b$ as negative, so signs alternate.
5. Simplify coefficients and collect terms in increasing powers of $x$.

### 3. Signs when the bracket has a minus

For $(a-bx)^n$, the $r$-th term is $\binom nr a^{n-r}(-bx)^r$, so the signs alternate $+,-,+,-,\dots$ for a positive $a$ and positive $b$. The safest habit is to put the negative sign into the bracket and keep it inside the power.

### 4. Method: finding a particular term or coefficient (numbered)

1. Write the general term: $\binom nr a^{n-r}(bx)^r=\binom nr a^{n-r}b^r x^r$.
2. Set the power of $x$ equal to the power you want: $r=$ that power.
3. Substitute $r$ into the coefficient $\binom nr a^{n-r}b^r$.
4. Simplify, keeping the sign.

Example: the term in $x^3$ of $(1+2x)^5$: $r=3$, coefficient $=\binom53(2)^3=10\times8=80$.

### 5. Using the expansion (substitution)

You can substitute a small value of $x$ into a binomial expansion to approximate a power.
Example: $(1+x)^4=1+4x+6x^2+4x^3+x^4$. With $x=0.01$, $1.01^4\approx1+0.04+0.0006=1.0406$ (to 5 s.f.), accurate because the $x^3$ and $x^4$ terms are tiny. A **binomial approximation** drops higher powers when $x$ is small.

### 6. What can go wrong, and how to check

- Check the order of the expansion: the last term has $x^n$, and the powers of $a$ must be zero there.
- Check the number of terms is $n+1$.
- Test with $x=1$ and $a=1$: the sum of the coefficients should be $2^n$ (or $(a+b)^n$ with the actual numbers).
- If $(a+bx)^n$ has $a\ne1$, remember the powers of $a$; a common slip is to forget them.

## Key terms

| Term | Meaning |
| --- | --- |
| Binomial | Expression with two terms, e.g. $a+b$ |
| Expansion | Multiplying out powers into a sum of terms |
| Binomial theorem | Formula for expanding $(a+b)^n$ with positive integer $n$ |
| Binomial coefficient | The number $\binom nr$ multiplying each term |
| $\binom nr$ | "$n$ choose $r$", the number of ways to choose $r$ objects from $n$ |
| Pascal's triangle | Triangular array of binomial coefficients |
| Order | The power $n$ of the expansion |
| General term | $\binom nr a^{n-r}(bx)^r$, the $r$-th term plus 1 |
| Symmetry of coefficients | $\binom nr=\binom n{n-r}$ |
| Factorial | $n!=n(n-1)\cdots1$, with $0!=1$ |
| Approximation | Using the first few terms to estimate a power when $x$ is small |
| Coefficient | The number in front of a power of $x$ |

## Worked examples

### Example 1: expand $(1+2x)^3$ (2 marks)

1. Coefficients for $n=3$: $1,3,3,1$; bracket terms: $1$ and $2x$.
2. Expansion: $1^3+3(1)^2(2x)+3(1)(2x)^2+(2x)^3$ (M1).
3. $=1+6x+12x^2+8x^3$ (A1).

### Example 2: expand $(2-3x)^4$ (3 marks)

1. Coefficients $1,4,6,4,1$; $a=2$, bracket $b=-3x$ (M1).
2. $2^4+4(2^3)(-3x)+6(2^2)(-3x)^2+4(2)(-3x)^3+(-3x)^4$.
3. $=16-96x+216x^2-216x^3+81x^4$ (M1, A1).

### Example 3: find the coefficient of $x^3$ in $(2+x)^5$ (3 marks)

1. General term: $\binom5r 2^{5-r}x^r$ (M1).
2. Need $r=3$: $\binom53 2^2$ (M1).
3. $=10\times4=40$ (A1).

### Example 4: approximate $1.02^5$ using the binomial expansion (3 marks)

1. $1.02^5=(1+0.02)^5$ (M1).
2. $=1+5(0.02)+10(0.02)^2+10(0.02)^3+\cdots$ (M1).
3. $=1+0.1+0.004+0.00008+\cdots\approx1.1041$ (to 5 s.f.) (A1).

## Exam technique and mark-scheme wording

- "Expand" means write every term: an expansion with a missing term or a wrong power of $a$ loses accuracy marks.
- If the question says "in ascending powers of $x$", write the terms from the constant term upwards.
- For "find the coefficient of $x^k$", the method mark is for writing the correct general term or the correct binomial coefficient with the powers of $a$ and $b$; the accuracy mark is for the evaluated number with its sign.
- Show the binomial coefficients explicitly (for example $\binom53=10$); this earns a method mark even if the arithmetic slips.
- Approximations: state the power of $x$ used and quote the answer to the requested accuracy; if the terms decrease rapidly, explain that later terms are negligible.
- For a "show that" approximation, write the expansion to the required number of terms and then substitute.
- When a question gives $(a+bx)^n$ with $a\ne1$, the M1 is often for writing $a^n(1+\frac ba x)^n$ or for including powers of $a$ correctly — show the powers.

## Common examiner mistakes

1. Forgetting the powers of $a$ when $a\ne1$. Correct: each term has $a^{n-r}$.
2. Writing $\binom nr=\frac{n!}{r!}$ without $(n-r)!$ in the denominator. Correct: $\frac{n!}{r!(n-r)!}$.
3. Losing the negative sign when the bracket is $(a-bx)$, giving all positive terms. Correct: alternate the signs.
4. Mixing up the powers: writing $a^r b^{n-r}$ instead of $a^{n-r}b^r$. Correct: powers of $a$ count down, $b$ count up.
5. Treating $2x$ as $2\cdot x$ in the power: $(2x)^2$ is $4x^2$, not $2x^2$. Correct: square the whole term.
6. Giving $n$ terms instead of $n+1$ terms. Correct: there are $n+1$ terms, from $r=0$ to $r=n$.
7. In an approximation, keeping terms with large powers of $x$ while calling them negligible. Correct: justify the truncation by the size of each neglected term.
8. Adding coefficients as if $(a+b)^n=a^n+b^n$. Correct: expand fully using the theorem.

## Self-check quiz

1. Write down the coefficients of $(a+b)^4$.
2. Expand $(1+3x)^2$.
3. Expand $(2+x)^3$.
4. Find the coefficient of $x^2$ in $(3+2x)^5$.
5. Find the term in $x^4$ in $(1-2x)^6$.
6. How many terms does $(3+4x)^{10}$ have?
7. Use the first three terms of $(1+x)^6$ to approximate $1.01^6$.
8. For $(2-5x)^3$, write down the constant term and the coefficient of $x$.

```youtube
id: 4oG-XSak22k
title: Binomial Expansion for a positive integer power : tutorial 2 : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. 1, 4, 6, 4, 1 (1 mark).
2. $1+6x+9x^2$ (1 mark).
3. $8+12x+6x^2+x^3$ (1 mark).
4. $\binom52 3^3 2^2=10\times27\times4=1080$ (2 marks).
5. $\binom64(1)^2(-2)^4=15\times16=240$; term $240x^4$ (2 marks).
6. 11 terms (1 mark).
7. $1+6x+15x^2$ with $x=0.01$: $1+0.06+0.0015=1.0615$ (approx) (1 mark).
8. Constant term $8$; $x$-coefficient $3(2)^2(-5)=-60$ (2 marks).
