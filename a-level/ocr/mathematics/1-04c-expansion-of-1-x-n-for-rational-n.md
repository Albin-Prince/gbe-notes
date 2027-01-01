**Specification:** OCR A Level Mathematics A H240 — 1.04c Expansion of $(1+x)^n$ for rational n (Sequences and series).

## What you need to know

For a positive integer $n$, the expansion of $(a+b)^n$ stops after $n+1$ terms. For a **negative** or **fractional (non-integer)** $n$, the same pattern of binomial coefficients never reaches a zero coefficient, so the expansion continues forever: it is an **infinite series**. It only gives a sensible total when $\lvert x\rvert<1$, where the terms shrink.

**Analogy:** a positive integer power is like folding a sheet $n$ times and stopping. A fractional or negative power is like folding forever: the folds get thinner and thinner, so the total only settles if each fold is small enough.

### 1. The general binomial series

For any real $n$ and $\lvert x\rvert<1$:

$$(1+x)^n=1+nx+\frac{n(n-1)}{2!}x^2+\frac{n(n-1)(n-2)}{3!}x^3+\cdots$$

The coefficient of $x^r$ is $\dfrac{n(n-1)(n-2)\cdots(n-r+1)}{r!}$. Notice:
- the numerator starts at $n$ and steps down by 1 each time;
- the denominator is $r!$ (not $\binom nr$ in factorial form with $n$);
- each new term multiplies the previous coefficient by $\dfrac{n-r+1}{r}x$;
- there are infinitely many terms unless $n$ is a non-negative integer.

### 2. The standard special cases

| Expression | First terms | Valid for |
| --- | --- | --- |
| $(1+x)^{-1}$ | $1-x+x^2-x^3+\cdots$ | $\lvert x\rvert<1$ |
| $(1+x)^{-2}$ | $1-2x+3x^2-4x^3+\cdots$ | $\lvert x\rvert<1$ |
| $(1+x)^{1/2}$ | $1+\frac12x-\frac18x^2+\frac1{16}x^3-\cdots$ | $\lvert x\rvert<1$ |
| $(1+x)^{-1/2}$ | $1-\frac12x+\frac38x^2-\frac5{16}x^3+\cdots$ | $\lvert x\rvert<1$ |
| $(1-x)^{-1}$ | $1+x+x^2+x^3+\cdots$ | $\lvert x\rvert<1$ |

### 3. Expanding $(1+bx)^n$ and $(a+bx)^n$

- $(1+bx)^n=1+n(bx)+\dfrac{n(n-1)}{2!}(bx)^2+\cdots$, valid when $|bx|<1$.
- $(a+bx)^n=a^n\left(1+\dfrac ba x\right)^n$ for $a>0$: factor out $a^n$ first, then use the series with $x$ replaced by $\frac ba x$. Valid when $\left|\dfrac ba x\right|<1$.

Example: $(1+2x)^{-1/2}$: $n=-\frac12$, bracket $2x$:
$1+\left(-\frac12\right)(2x)+\frac{(-\frac12)(-\frac32)}{2}(2x)^2=1-x+\frac34x^2-\cdots$, valid for $\lvert 2x\rvert<1$, i.e. $|x|<\frac12$.

### 4. Method: expand $(1+bx)^n$ to a given term (numbered)

1. Write $n$ as a fraction or negative number and identify the bracket term $bx$.
2. First term: 1. Second term: $n(bx)$.
3. Each next term: previous coefficient $\times\dfrac{(n-r+1)}{r}\times(bx)$ for the term in $x^r$.
4. Simplify fractions carefully; keep the sign inside the bracket term.
5. Stop at the requested power and state the validity condition $|bx|<1$.

### 5. Why it works (idea of the proof)

The binomial series is the infinite form of the finite theorem. For $\lvert x\rvert<1$ the coefficients $\frac{n(n-1)\cdots}{r!}x^r$ tend to zero as $r$ grows and the partial sums converge to $(1+x)^n$. For $|x|\ge1$ the terms do not tend to zero, so the series does not converge to the function.

### 6. Using the series to approximate

With $x$ small, the first few terms give an accurate approximation.
Example: $(1+x)^{10}$ with $x=0.01$: the terms $45x^2=0.0045$ and $120x^3=0.00012$ fall rapidly, so using three terms gives an accurate value. For fractional powers the same idea applies, but the convergence is slower near $|x|=1$.

### 7. Common situations in exam questions

- "Find the first four terms of the binomial expansion of $(1+3x)^{-1}$": write the coefficients in order and simplify.
- "State the values of $x$ for which the expansion is valid": state the range from $\lvert 3x\rvert<1$.
- "By substituting $x=\ldots$ into your expansion, estimate …": substitute only a value inside the validity range, then sum enough terms until they are small enough for the requested accuracy.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational power | An index that is a fraction or a negative number, e.g. $-\frac12$ |
| Binomial series | Infinite expansion of $(1+x)^n$ for non-integer or negative $n$ |
| Infinite series | Sum with infinitely many terms |
| Convergence | The partial sums settle to a limiting value |
| Validity | The condition $\|x\|<1$ (or $\|bx\|<1$) for convergence |
| Partial sum | Sum of the first few terms |
| Coefficient of $x^r$ | $\frac{n(n-1)\cdots(n-r+1)}{r!}$ |
| Factorial denominator | $r!$ on the bottom of each coefficient |
| Scale factor | $a^n$ taken out of $(a+bx)^n$ before expanding |
| Ascending powers | Terms written in increasing powers of $x$ |
| Approximation | Summing a few terms when $x$ is small |
| Binomial model | Using the series to approximate a fractional power |

## Worked examples

### Example 1: expand $(1+x)^{-1}$ to three terms (2 marks)

1. $n=-1$: $1+(-1)x+\dfrac{(-1)(-2)}{2!}x^2$ (M1).
2. $=1-x+x^2-\cdots$, valid for $\lvert x\rvert<1$ (A1).

### Example 2: expand $(1+2x)^{1/2}$ to three terms and state validity (3 marks)

1. $n=\frac12$: $1+\frac12(2x)+\dfrac{\frac12(-\frac12)}{2}(2x)^2$ (M1).
2. $=1+x-\frac14(4x^2)=1+x-\frac12x^2+\cdots$ (M1).
3. Valid when $\lvert 2x\rvert<1$: $|x|<\frac12$ (A1).

### Example 3: expand $(1-3x)^{-1}$ to three terms (3 marks)

1. $n=-1$, bracket $-3x$: $1+(-1)(-3x)+\dfrac{(-1)(-2)}{2}(-3x)^2$ (M1).
2. $=1+3x+9x^2+\cdots$ (M1).
3. Valid when $\lvert -3x\rvert<1$: $|x|<\frac13$ (A1).

### Example 4: expand $(8+2x)^{-2/3}$ to two terms (4 marks)

1. Factor out $8^{-2/3}$: $(8+2x)^{-2/3}=8^{-2/3}\left(1+\frac{2x}{8}\right)^{-2/3}=8^{-2/3}\left(1+\frac x4\right)^{-2/3}$ (M1).
2. $8^{-2/3}=\left(\sqrt[3]{8}\right)^{-2}=2^{-2}=\frac14$ (M1).
3. $\left(1+\frac x4\right)^{-2/3}=1+\left(-\frac23\right)\left(\frac x4\right)+\cdots=1-\frac x6+\cdots$ (M1).
4. So $(8+2x)^{-2/3}=\frac14-\frac{x}{24}+\cdots$ (A1).

## Exam technique and mark-scheme wording

- The first method mark is usually for the correct first two or three binomial coefficients with $n$ as a fraction or negative number. Write the unsimplified coefficient $\frac{n(n-1)}{2!}$ first.
- Always state the validity condition when asked; "valid for $\lvert x\rvert<1$" is worth an accuracy mark on its own.
- "Give the expansion in ascending powers of $x$ up to and including the term in $x^3$" means stop at $x^3$ and end with "+\cdots".
- For $(a+bx)^n$ with $a\ne1$, the method mark is for taking out $a^n$; do not expand the bracket directly with $a^n$ as the first coefficient and $n a^{n-1}bx$ as the second unless you are confident — taking out $a^n$ is safer.
- When asked to estimate, say which terms you are keeping and why the rest are negligible; quote to the accuracy requested.
- Simplification marks are often given for cancelling fractions correctly; leave coefficients as exact fractions.

## Common examiner mistakes

1. Writing $n(n-1)/2$ without the factorial or with the wrong denominator. Correct: $\frac{n(n-1)}{2!}$.
2. Using the finite formula and stopping early (for a positive integer $n$ the series ends; for a negative or fractional $n$ it never ends). Correct: end with "+\cdots" and give the validity range.
3. Forgetting to state the validity condition $|bx|<1$, or writing $x<1$ when the bracket is $2x$. Correct: $\lvert 2x\rvert<1$ gives $|x|<\frac12$.
4. Applying the series with $|x|\ge1$ and claiming a numerical answer. Correct: the series is not valid there.
5. Expanding $(a+bx)^n$ without factoring out $a^n$ and getting the powers of $a$ wrong. Correct: factor out $a^n$ first.
6. Dropping the negative sign in the bracket: $(1-2x)^{-1}=1+2x+4x^2+\cdots$, not $1-2x+4x^2$. Correct: the sign follows $(-2x)^r$.
7. Losing the sign of a negative coefficient in later terms: for $n=-\frac12$, the third coefficient is positive ($+\frac38$). Correct: multiply signs step by step.
8. Rounding coefficients to decimals in an exact expansion. Correct: keep fractions.

## Self-check quiz

1. Write the first three terms of $(1+x)^{-1}$.
2. State the values of $x$ for which $(1+4x)^{-2}$ is valid.
3. Expand $(1+x)^{1/2}$ to three terms.
4. Expand $(1-2x)^{-1}$ to three terms.
5. Find the coefficient of $x^2$ in $(1-3x)^{-1/2}$.
6. Express $(1+2x)^{-1}$ in the form $1+ax+bx^2+\cdots$ and state $a$ and $b$.
7. Explain why the expansion of $(1+x)^{-1}$ is infinite.
8. Expand $(1-x)^{-2}$ to three terms.

```youtube
id: S70GNLBJpj0
title: Binomial Expansion : Rational Powers : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $1-x+x^2-\cdots$ (1 mark).
2. $\lvert 4x\rvert<1$, i.e. $|x|<\frac14$ (1 mark).
3. $1+\frac12x-\frac18x^2+\cdots$ (1 mark).
4. $1+2x+4x^2+\cdots$ (1 mark).
5. $\frac{(-\frac12)(-\frac32)}{2}(-3)^2=\frac38\times9=\frac{27}{8}$ (2 marks).
6. $a=-2$, $b=4$ (1 mark).
7. Because $n=-1$ is not a positive integer, the coefficient formula never reaches zero; the series has infinitely many terms (1 mark).
8. $1+2x+3x^2+\cdots$ (1 mark).
