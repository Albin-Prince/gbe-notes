**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, D1.

## What you need to know

**Analogy:** a binomial expansion is like a recipe for multiplying out $(a+bx)$ raised to a power without writing every bracket. For a whole-number power the recipe stops; for a negative or fraction power it goes on for ever, like a decimal that never ends.

A **binomial** is an expression with two terms, such as $a+bx$. To raise it to a power $n$, you multiply the bracket by itself $n$ times. The **binomial expansion** is the answer written as a sum of powers of $x$.

### 1. Binomial coefficients and Pascal's triangle

The number $\binom{n}{r}$ (read "n choose r") counts how many ways you can choose $r$ objects from $n$. For a positive whole number $n$:

$$\binom{n}{r}=\frac{n!}{r!(n-r)!},$$

where $n!$ (n factorial) means $n\times(n-1)\times\cdots\times2\times1$, and $0!=1$. The values for small $n$ form **Pascal's triangle**: each number is the sum of the two above it. Row $n$ gives the coefficients of $(a+b)^n$.

### 2. Positive integer power

For a positive integer $n$, the expansion has $n+1$ terms and stops:

$$(a+bx)^n=\binom{n}{0}a^n+\binom{n}{1}a^{n-1}(bx)+\binom{n}{2}a^{n-2}(bx)^2+\cdots+(bx)^n.$$

The **general term** (the term in $x^r$) is

$$\binom{n}{r}a^{n-r}b^r x^r.$$

This is the fastest way to find one coefficient: set $r$ equal to the power you need and calculate.

### 3. Rational and negative powers

For any rational $n$ (a negative number, a fraction, or both), the series does not stop:

$$(a+bx)^n=a^n+n\,a^{n-1}(bx)+\frac{n(n-1)}{2!}a^{n-2}(bx)^2+\frac{n(n-1)(n-2)}{3!}a^{n-3}(bx)^3+\cdots$$

Each coefficient is the previous one multiplied by the next factor of the pattern and divided by the next integer. The series is infinite and equals $(a+bx)^n$ only when the size of the fraction is less than 1:

$$\left\lvert\frac{bx}{a}\right\rvert<1.$$

With $a=1$ this is $\lvert bx\rvert<1$. These formulae are not in the formulae booklet; they must be recalled.

### 4. Method for a rational power

1. Check that the bracket has the form $(1+kx)$ where possible. If it starts with $a$, take $a^n$ outside first: $(a+bx)^n=a^n\left(1+\frac{bx}{a}\right)^n$.
2. Write down the first term, then build each next term with the pattern coefficients $n$, $\frac{n(n-1)}{2!}$, $\frac{n(n-1)(n-2)}{3!}$.
3. Keep the powers of $kx$ in brackets until you multiply.
4. State the validity condition $\lvert kx\rvert<1$ (or $\left\lvert\frac{bx}{a}\right\rvert<1$).
5. Check by putting a small value of $x$ into both sides.

## Key terms

| Term | Meaning |
| --- | --- |
| Binomial | An expression with two terms, e.g. $a+bx$ |
| Expansion | The bracket written out as a sum of separate terms |
| Binomial coefficient | The number $\binom{n}{r}$ multiplying each term |
| Pascal's triangle | A triangle of binomial coefficients for positive integer powers |
| Factorial, $n!$ | The product $n(n-1)\cdots2\times1$, with $0!=1$ |
| $\binom{n}{r}$ or $^nC_r$ | $\dfrac{n!}{r!(n-r)!}$; "n choose r" |
| General term | The term $\binom{n}{r}a^{n-r}b^r x^r$ in $x^r$ |
| Terminating series | A series that stops, as for a positive integer power |
| Infinite series | A series that never stops, as for a negative or fractional power |
| Rational power | An exponent that is a fraction or a negative number |
| Validity range | The values of $x$ for which an infinite expansion is equal to the function |
| Modulus | $\lvert x\rvert$, the size of $x$ without its sign |

## Worked examples

### Example 1: expand a positive integer power (3 marks)

Expand $(2+3x)^4$.

Solution: Using row 4 of Pascal's triangle, $1,4,6,4,1$:

$$(2+3x)^4=2^4+4(2^3)(3x)+6(2^2)(3x)^2+4(2)(3x)^3+(3x)^4$$ (M1)

$$=16+96x+216x^2+216x^3+81x^4$$ (A1 for the $x$ and $x^2$ terms, A1 for the $x^3$ and $x^4$ terms)

### Example 2: find one coefficient (4 marks)

Find the coefficient of $x^5$ in $(2-x)^8$.

Solution: The general term is $\binom{8}{r}2^{8-r}(-x)^r$ (M1). Put $r=5$: $\binom{8}{5}=56$ (M1). So the term is $56\times2^3\times(-1)^5x^5=56\times8\times(-1)x^5$ (A1), giving coefficient $-448$ (A1).

### Example 3: negative integer power (4 marks)

Find the first four terms of the expansion of $(1+3x)^{-1}$, and state the values of $x$ for which it is valid.

Solution: With $n=-1$, the coefficients are $-1$, $\frac{(-1)(-2)}{2!}=1$, $\frac{(-1)(-2)(-3)}{3!}=-1$ (M1):

$$(1+3x)^{-1}=1+(-1)(3x)+(1)(3x)^2+(-1)(3x)^3+\cdots$$ (A1 for $x$ and $x^2$, A1 for $x^3$)

$$=1-3x+9x^2-27x^3+\cdots$$

Valid when $\lvert3x\rvert<1$, that is $\lvert x\rvert<\frac13$ (A1).

### Example 4: fractional power (5 marks)

Find the first three terms of $(1-2x)^{-1/2}$ in ascending powers of $x$, and state the validity range.

Solution: Here $n=-\frac12$ and $kx=-2x$. The pattern coefficients are $-\frac12$, $\frac{(-1/2)(-3/2)}{2!}=\frac38$.

$$(1-2x)^{-1/2}=1+\left(-\frac12\right)(-2x)+\frac38(-2x)^2+\cdots$$ (M1)

$$=1+x+\frac38(4x^2)$$ (M1)

$$=1+x+\frac32x^2+\cdots$$ (A1)

Valid when $\lvert-2x\rvert<1$ (M1), so $\lvert x\rvert<\frac12$ (A1).

## Exam technique and mark-scheme wording

- "Expand ... in ascending powers of $x$" means write the terms in order $x^0,x^1,x^2,\dots$; give at least the number of terms asked, and stop with "$+\cdots$".
- Method marks (M1) come from the correct binomial pattern: the right number of terms for an integer power, or the correct pattern coefficients for a rational power. A wrong sign on one term usually costs one accuracy mark (A1) only.
- "Find the coefficient of $x^r$" needs the general term, the substitution $r=\dots$, and a clear final coefficient. The coefficient is the number only; do not include $x^r$ in the answer.
- "State the values of $x$ for which the expansion is valid" needs the strict inequality, e.g. $\lvert x\rvert<\frac13$. Do not write $x<\frac13$ alone.
- For $(a+bx)^n$ with $a\ne1$, factor out $a^n$ first; the validity is then $\left\lvert\frac{bx}{a}\right\rvert<1$. Show this line for the reasoning mark (AO2).
- When a question says "using your expansion, estimate ...", substitute the value of $x$ into the terms you found and comment on accuracy if asked.

## Common examiner mistakes

1. Writing the powers of $a$ and $(bx)$ in the wrong direction. Correct: $(a+bx)^n$ starts with $a^n$ and ends with $(bx)^n$.
2. Forgetting the brackets around $bx$ when it is negative or has a coefficient. Correct: write $(bx)^r$ in brackets before squaring.
3. Missing the minus sign for a negative $n$. Correct: for $n=-1$ the signs alternate $+,-,+,-$.
4. Forgetting to state the validity range, or giving $x<\frac13$ instead of $\lvert x\rvert<\frac13$.
5. Using $\binom{n}{r}$ only for whole numbers and thinking negative powers have binomial coefficients from Pascal's triangle. Correct: use the pattern coefficients $n$, $\frac{n(n-1)}{2!}$, and so on.
6. Giving too few terms: "first three terms" means three terms including the constant.
7. Dropping the $a^n$ factor when the bracket does not start with 1. Correct: $(2+x)^3=8\left(1+\frac{x}{2}\right)^3$.
8. Including $x^r$ when the question asks for the coefficient. Correct: the coefficient of $x^3$ is $720$, not $720x^3$.

## Self-check quiz

1. Expand $(1+x)^5$.
2. Find the coefficient of $x^4$ in $(1-2x)^6$.
3. Find the term in $x^3$ in the expansion of $(3+2x)^5$.
4. Expand $(1-x)^{-1}$ in ascending powers of $x$, up to the term in $x^3$.
5. Find the first three terms of $(1+4x)^{1/2}$ and state the validity range.
6. State the values of $x$ for which the expansion of $(1-3x)^{-2}$ is valid.
7. Find the first three terms of $(1+2x)^{-2}$ and state the validity range.
8. Explain why the expansion of $(1+x)^5$ stops after six terms but the expansion of $(1+x)^{-1}$ never stops.

```youtube
id: S70GNLBJpj0
title: Binomial Expansion : Rational Powers : ExamSolutions
channel: ExamSolutions
```

```youtube
id: 9jHo7X-_1As
title: A-Level Maths: D1-26 Binomial Expansion: Introducing the Range of Validity
channel: TLMaths
```

## Self-check answers

1. $1+5x+10x^2+10x^3+5x^4+x^5$ (row 5 of Pascal's triangle). (2 marks)
2. $\binom64(-2)^4=15\times16=240$. (2 marks)
3. $\binom53 3^2(2x)^3=10\times9\times8x^3=720x^3$. (3 marks)
4. $n=-1$: $1+x+x^2+x^3+\cdots$, valid for $\lvert x\rvert<1$. (2 marks)
5. $1+2x-2x^2+\cdots$ (since $\frac{(1/2)(-1/2)}{2}(4x)^2=-\frac18\times16x^2=-2x^2$); valid for $\lvert4x\rvert<1$, i.e. $\lvert x\rvert<\frac14$. (4 marks)
6. $\lvert-3x\rvert<1$, so $\lvert x\rvert<\frac13$. (1 mark)
7. $n=-2$: $1+(-2)(2x)+\frac{(-2)(-3)}{2}(2x)^2=1-4x+12x^2+\cdots$; valid for $\lvert2x\rvert<1$, i.e. $\lvert x\rvert<\frac12$. (4 marks)
8. For $n=5$ the pattern factor $n-r$ reaches zero once $r=6$, so every later coefficient is zero and the series ends. For $n=-1$ no factor is ever zero, so every power of $x$ has a non-zero coefficient and the series is infinite. (2 marks)
