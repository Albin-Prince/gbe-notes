**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D6.

## What you need to know

Some Maclaurin series are used so often that you should know them by heart. Each one also has a **range of validity**: the set of values of $x$ for which the infinite series actually converges to the function.

**Analogy:** a standard series is like a ready-made tool in a toolkit: you still need to know the material it works on. A tool that fits $\ln(1+x)$ may bend or break if you hammer it with $x=3$, outside its validity range.

### The standard Maclaurin series

1. Exponential (valid for all $x$):
$$e^x=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots=\sum_{n=0}^\infty\frac{x^n}{n!}$$
2. Logarithm (valid for $-1<x\le1$):
$$\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}+\cdots=\sum_{n=1}^\infty\frac{(-1)^{n+1}x^n}{n}$$
3. Sine (valid for all $x$):
$$\sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots=\sum_{n=0}^\infty\frac{(-1)^n x^{2n+1}}{(2n+1)!}$$
4. Cosine (valid for all $x$):
$$\cos x=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots=\sum_{n=0}^\infty\frac{(-1)^n x^{2n}}{(2n)!}$$
5. Binomial (the general binomial expansion): for any real $n$,
$$(1+x)^n=1+nx+\frac{n(n-1)}{2!}x^2+\frac{n(n-1)(n-2)}{3!}x^3+\cdots+\binom{n}{r}x^r+\cdots$$
This is valid for $|x|<1$ when $n$ is not a positive integer. When $n$ is a positive integer the series stops after the $x^n$ term (it is a polynomial) and is valid for all $x$.
6. Two special binomial cases worth remembering: $\dfrac{1}{1-x}=1+x+x^2+x^3+\cdots$ and $\dfrac{1}{1+x}=1-x+x^2-x^3+\cdots$, both valid for $|x|<1$.

### Why validity matters

A series only converges if its terms shrink towards zero. For $\ln(1+x)$ at $x=2$ the terms are $2,-2,\dfrac{8}{3},-4,\dots$ and grow without limit, so the series is meaningless there. At $x=-1$ the input $1+x=0$ and $\ln0$ is undefined. At $x=1$ the series is $1-\dfrac12+\dfrac13-\dfrac14+\cdots$, which converges to $\ln2$, so $x=1$ is included.

### Numbered method: expand using standard series

1. Write the expression in terms of the standard forms $e^{u}$, $\sin u$, $\cos u$, $\ln(1+u)$, $(1+u)^n$.
2. Replace the variable in the standard series by $u$ (for example $u=3x$ or $u=-2x$); every $x$ and every power must be replaced.
3. For a product, expand each factor to at least the highest power asked, multiply and collect like powers.
4. For a composition or quotient, substitute the inner series into the outer one.
5. Simplify coefficients to exact fractions.
6. State the range of validity in terms of $x$: change the inequality for $u$ into one for $x$.

### Validity rules

- **Substitution $u=g(x)$:** valid wherever $g(x)$ lies in the validity range of the standard series. For $\ln(1+2x)$ require $-1<2x\le1$, which gives $-\dfrac12<x\le\dfrac12$.
- **Products and sums:** valid where all the series used are valid (take the overlap). For example $\ln(1+x)\cos x$ is valid for $-1<x\le1$.
- **Binomial $(1+kx)^n$ with non-integer $n$:** valid for $|kx|<1$, that is $|x|<\dfrac{1}{|k|}$.
- **The inequality direction flips when you divide by a negative number.** For $\ln(1-2x)$: $-1<-2x\le1$ becomes $-\dfrac12\le x<\dfrac12$.

## Key terms

| Term | Meaning |
| --- | --- |
| Standard Maclaurin series | Known expansion of $e^x$, $\ln(1+x)$, $\sin x$, $\cos x$, $(1+x)^n$ |
| Range of validity | Values of $x$ for which the infinite series converges to the function |
| Convergence | The terms of the series approach zero and the sum settles to a finite value |
| Divergence | The series does not settle to a finite value |
| Interval of validity | The range written as an inequality, e.g. $-1<x\le1$ |
| General binomial expansion | Series for $(1+x)^n$ with any real $n$, valid for $|x|<1$ when $n$ is not a positive integer |
| Binomial coefficient $\binom{n}{r}$ | $\dfrac{n(n-1)\cdots(n-r+1)}{r!}$ |
| Factorial $r!$ | Product $r(r-1)\cdots2\times1$ with $0!=1$ |
| Substitution | Replacing $x$ by $kx$ or another expression in a standard series |
| Product of series | Multiplying two expansions and collecting like powers |
| Alternating series | Series whose signs alternate, e.g. $\ln(1+x)$ or $\sin x$ |
| Exact coefficient | Fraction such as $\dfrac{1}{6}$, preferred to a decimal |

## Worked examples

### Example 1 (4 marks)

Expand $\ln(1+3x)$ up to and including the term in $x^3$, give the general term, and state the range of validity.

1. In $\ln(1+x)$, replace $x$ by $3x$ (M1): $\ln(1+3x)=3x-\dfrac{(3x)^2}{2}+\dfrac{(3x)^3}{3}-\cdots$
2. Simplify: $3x-\dfrac{9x^2}{2}+9x^3-\cdots$ (A1 A1).
3. General term: $(-1)^{n+1}\dfrac{3^n x^n}{n}$, $n\ge1$.
4. Validity: $-1<3x\le1$, so $-\dfrac13<x\le\dfrac13$ (A1).

### Example 2 (5 marks)

Expand $(1-2x)^{-1/2}$ up to the term in $x^3$, and state the range of validity.

1. Use the binomial series with $n=-\dfrac12$ and $x$ replaced by $-2x$.
2. The binomial coefficient for $x^2$ is $\dfrac{(-1/2)(-3/2)}{2!}=\dfrac{3}{8}$ (M1).
3. The binomial coefficient for $x^3$ is $\dfrac{(-1/2)(-3/2)(-5/2)}{3!}=-\dfrac{5}{16}$ (M1).
4. Substitute $u=-2x$: $1+\left(-\dfrac12\right)(-2x)+\dfrac38(-2x)^2-\dfrac{5}{16}(-2x)^3$ (M1).
5. Simplify: $1+x+\dfrac38\cdot4x^2-\dfrac{5}{16}\cdot(-8x^3)=1+x+\dfrac32x^2+\dfrac52x^3$ (A1 A1).
6. Validity: $|-2x|<1$, so $|x|<\dfrac12$.

### Example 3 (5 marks)

Using standard series, expand $e^{2x}\sin x$ up to and including the term in $x^3$, and state the range of validity.

1. $e^{2x}=1+2x+\dfrac{(2x)^2}{2!}+\dfrac{(2x)^3}{3!}=1+2x+2x^2+\dfrac43x^3$ and $\sin x=x-\dfrac{x^3}{6}$ (M1 A1).
2. Collect powers of the product:
   - $x^1$: $1\cdot x=x$.
   - $x^2$: $2x\cdot x=2x^2$.
   - $x^3$: $1\cdot\left(-\dfrac{x^3}{6}\right)+2x^2\cdot x=-\dfrac16x^3+2x^3=\dfrac{11}{6}x^3$ (M1).
3. So $e^{2x}\sin x=x+2x^2+\dfrac{11}{6}x^3+\cdots$ (A1).
4. Both series are valid for all $x$, so the product is valid for all $x$ (A1).

### Example 4 (4 marks)

Expand $\ln(1-x^2)$ up to and including the term in $x^4$, and state the range of validity.

1. In $\ln(1+x)$, replace $x$ by $-x^2$ (M1): $\ln(1-x^2)=(-x^2)-\dfrac{(-x^2)^2}{2}+\cdots$
2. Simplify: $\ln(1-x^2)=-x^2-\dfrac{x^4}{2}-\dfrac{x^6}{3}-\cdots$ (A1 A1).
3. Validity: $-1<-x^2\le1$. The right part $-x^2\le1$ holds for all $x$, the left part $-1<-x^2$ means $x^2<1$, so $-1<x<1$ (A1). At $x=\pm1$ the input to $\ln$ is $0$, so those values are not allowed.

## Exam technique and mark-scheme wording

- "Write down the first four non-zero terms of the Maclaurin series for ..." can be answered straight from the standard list if it is a simple substitution. Method marks come from showing each factor's series and the multiplication; accuracy marks from the coefficients.
- "Give the general term" needs a formula in $n$ and the starting value of $n$. For example: "$(-1)^{n+1}\dfrac{x^n}{n}$ for $n\ge1$" (A1, independent).
- "State the range of validity" answers with an inequality in $x$. Do not write "$-1<3x\le1$" as the final answer: change it to $-\dfrac13<x\le\dfrac13$. The conversion earns a mark of its own.
- "Show that the first three terms are ..." is AO1: show enough working to reach every term. You may then use the given result in later parts without proving it again.
- "Hence find an approximation to ..." means substitute a small value of $x$ into the series you found, e.g. $x=0.1$ in $\ln(1+x)$ gives $0.1-0.005+0.00033\approx0.0953$. Show the substitution and give the requested accuracy.
- "Do not use a calculator to find the series": all coefficients must be exact. A decimal coefficient scores no accuracy marks unless the question asks for a decimal.
- AO2/AO3 wording: "Explain why the expansion is valid for $|x|<1$" needs the reason: the binomial series with non-integer $n$ converges only when $|x|<1$.
- For an approximation with a series, state that $x$ must lie in the range of validity; a mark is often given for this comment.

## Common examiner mistakes

1. **Not replacing every $x$ by $kx$.** In $\sin 2x$ the denominator of the cubic term becomes $3!$ with $(2x)^3=8x^3$, giving $-\dfrac{8}{6}x^3=-\dfrac43x^3$. Correct: replace $x$ by $2x$ everywhere, including in the powers.
2. **Wrong denominator factorial.** The term in $x^3$ of $\sin x$ is $-\dfrac{x^3}{3!}=-\dfrac{x^3}{6}$, not $-\dfrac{x^3}{3}$. Correct: use $3!=6$.
3. **Forgetting the sign pattern.** $\ln(1+x)$ has $+,-,+,-$ signs starting with $+$ on $x$; $\cos x$ starts with $+,-\,$ on $x^2$. Correct: write the first four terms and check the pattern.
4. **Giving validity in $u$ rather than $x$.** For $\ln(1+2x)$ writing $-1<2x\le1$ is not finished. Correct: $-\dfrac12<x\le\dfrac12$.
5. **Wrong inequality direction.** Dividing $-1<-2x$ by $-2$ flips the sign: $x<\dfrac12$. Correct: for $\ln(1-2x)$ the range is $-\dfrac12\le x<\dfrac12$.
6. **Claiming all $x$ for the binomial series.** $(1+x)^{1/2}$ is valid only for $|x|<1$; the finite expansion works for all $x$ only when $n$ is a positive integer.
7. **Stopping a factor too soon.** To find the $x^3$ term of $e^{2x}\sin x$ you need the $x^3$ term of $e^{2x}$ and the $x^3$ term of $\sin x$. Correct: expand each factor at least to the required power.
8. **Quoting the wrong sign on the $x^2$ term of $\ln(1+x)$.** It is $-\dfrac{x^2}{2}$, not $+\dfrac{x^2}{2}$. Correct: $\ln(1+x)=x-\dfrac{x^2}{2}+\dfrac{x^3}{3}-\cdots$.

## Self-check quiz

1. Write down the first four terms of the Maclaurin series of $e^{-x}$ and state its range of validity.
2. Write the general term of the Maclaurin series of $\sin 3x$, starting at $n=0$.
3. Expand $(1+2x)^3$ by the binomial series. State its range of validity and explain why it differs from $(1+2x)^{1/2}$.
4. Expand $\ln(1-2x)$ up to and including the term in $x^3$, and state the range of validity.
5. Expand $(1+x)^{-1}$ up to the term in $x^3$ and state the range of validity.
6. Expand $\sqrt{1-x}$ up to the term in $x^3$ using the binomial series, and state the range of validity.
7. State the range of validity of the Maclaurin series for $\ln(1+4x)$.
8. Using standard series, expand $e^x\ln(1+x)$ up to and including the term in $x^3$, and state the range of validity.

```youtube
id: pEM2_HUQO9g
title: A-Level Further Maths D6-02 Maclaurin Series: e^x
channel: TLMaths
```

```youtube
id: cosgl9pZtlg
title: A-Level Further Maths D6-03 Maclaurin Series: ln(1+x)
channel: TLMaths
```

## Self-check answers

1. Replace $x$ by $-x$: $e^{-x}=1-x+\dfrac{x^2}{2}-\dfrac{x^3}{6}+\cdots$; valid for all $x$. (A1 A1)
2. Replace $x$ by $3x$: $\dfrac{(-1)^n3^{2n+1}x^{2n+1}}{(2n+1)!}$, since $(3x)^{2n+1}=3^{2n+1}x^{2n+1}$; the first terms are $3x-\dfrac{27}{6}x^3+\cdots=3x-\dfrac92x^3+\cdots$. (A1)
3. $(1+2x)^3=1+3(2x)+3(2x)^2+(2x)^3=1+6x+12x^2+8x^3$. Valid for all $x$ because $n=3$ is a positive integer and the series stops. For $n=\dfrac12$ the series is infinite, so it converges only when $|2x|<1$. (M1 A1 A1)
4. Replace $x$ by $-2x$: $-2x-\dfrac{4x^2}{2}-\dfrac{8x^3}{3}=-2x-2x^2-\dfrac83x^3-\cdots$. Validity: $-1<-2x\le1$, so $-\dfrac12\le x<\dfrac12$. (A1 A1 A1)
5. $\dfrac{1}{1+x}=1-x+x^2-x^3+\cdots$; valid for $|x|<1$. (A1 A1)
6. Binomial with $n=\dfrac12$ and $u=-x$: $1+\dfrac12(-x)+\dfrac{(1/2)(-1/2)}{2}(-x)^2+\dfrac{(1/2)(-1/2)(-3/2)}{6}(-x)^3=1-\dfrac{x}{2}-\dfrac{x^2}{8}-\dfrac{x^3}{16}$. Valid for $|x|<1$. (M1 A1 A1)
7. Require $-1<4x\le1$, so $-\dfrac14<x\le\dfrac14$. (A1)
8. $\left(1+x+\dfrac{x^2}{2}+\dfrac{x^3}{6}\right)\left(x-\dfrac{x^2}{2}+\dfrac{x^3}{3}\right)=x+\left(1-\dfrac12\right)x^2+\left(\dfrac13-\dfrac12+\dfrac12\right)x^3=x+\dfrac{x^2}{2}+\dfrac{x^3}{3}+\cdots$. Valid for $-1<x\le1$ (the validity of $\ln(1+x)$, since $e^x$ is valid for all $x$). (M1 A1 A1 A1)
