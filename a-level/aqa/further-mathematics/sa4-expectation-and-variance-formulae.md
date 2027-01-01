**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA4.

## What you need to know

For a **discrete random variable** (DRV) $X$ with values $x$ and probabilities $p=P(X=x)$, the **expectation** is $E(X)=\sum xp$ and the **variance** is $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$. This note gives the general formulas for the expectation and variance of a function $g(X)$, of a linear transformation $aX+b$, and of the discrete uniform distribution.

**Analogy:** if you stretch a list of numbers by a factor $a$, the centre stretches by $a$ and its spread stretches by $a$ too. But the variance uses squares, so it stretches by $a^2$. Shifting every number by $b$ moves the centre but does not change the spread at all.

### 1. Expectation of a function of $X$

For any function $g$:
$$E(g(X))=\sum g(x)\,P(X=x).$$
Numbered steps:

1. List each value $x$ with its probability $p$.
2. Compute $g(x)$ for each value.
3. Multiply each $g(x)$ by its probability and add.

Examples: $E(X^2)=\sum x^2p$, $E(1/X)=\sum \frac1x p$, $E(3X-1)=3E(X)-1$. In general $E(g(X))\ne g(E(X))$: for example $E(X^2)\ne[E(X)]^2$ (they differ by the variance).

### 2. Expectation of a linear function

For constants $a$ and $b$:
$$E(aX+b)=aE(X)+b.$$
Proof: $E(aX+b)=\sum(ax+b)p=a\sum xp+b\sum p=aE(X)+b(1)=aE(X)+b$. The expectation is linear: $E(aX+bY)=aE(X)+bE(Y)$ for any two DRVs.

### 3. Variance of a linear function

For constants $a$ and $b$:
$$\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X).$$
Proof: adding the constant $b$ shifts every value and the mean by the same amount, so deviations $(x+b)-\mu_x$ do not change; multiplying by $a$ multiplies every deviation by $a$, and variance squares deviations, giving $a^2$.

Consequences:

- $\operatorname{Var}(X+b)=\operatorname{Var}(X)$: a shift changes nothing.
- $\operatorname{Var}(aX)=a^2\operatorname{Var}(X)$.
- $\operatorname{Var}(-X)=\operatorname{Var}(X)$, so spread ignores sign.
- Standard deviation: $\sigma_{aX+b}=\lvert a\rvert\sigma_X$.

### 4. Alternative form of the variance

$$\operatorname{Var}(X)=E\left[(X-\mu)^2\right]=\sum (x-\mu)^2p=E(X^2)-[E(X)]^2.$$
Because every term $(x-\mu)^2p\ge0$, the variance is never negative. The two forms are equal because
$$E(X^2)-[E(X)]^2=\sum(x^2-2\mu x+\mu^2)p=\sum x^2p-2\mu\sum xp+\mu^2\sum p.$$

### 5. Discrete uniform distribution

If $X$ is equally likely to take each of the values $1,2,\dots,n$, then $P(X=r)=\frac1n$ and
$$E(X)=\frac{n+1}{2},\qquad \operatorname{Var}(X)=\frac{n^2-1}{12}.$$
Proof:
$$E(X)=\frac1n\sum_{r=1}^{n}r=\frac1n\cdot\frac{n(n+1)}{2}=\frac{n+1}{2},$$
$$E(X^2)=\frac1n\sum_{r=1}^{n}r^2=\frac1n\cdot\frac{n(n+1)(2n+1)}{6}=\frac{(n+1)(2n+1)}{6},$$
$$\operatorname{Var}(X)=\frac{(n+1)(2n+1)}{6}-\frac{(n+1)^2}{4}=\frac{(n+1)\left[2(2n+1)-3(n+1)\right]}{12}=\frac{(n+1)(n-1)}{12}=\frac{n^2-1}{12}.$$
Use it as a model when outcomes are equally likely, such as a fair die ($n=6$: $E(X)=3.5$, $\operatorname{Var}(X)=\frac{35}{12}$).

### 6. Summary table

| Quantity | Formula |
| --- | --- |
| $E(X)$ | $\sum xp$ |
| $E(X^2)$ | $\sum x^2p$ |
| $\operatorname{Var}(X)$ | $E(X^2)-[E(X)]^2$ |
| $E(g(X))$ | $\sum g(x)p$ |
| $E(aX+b)$ | $aE(X)+b$ |
| $\operatorname{Var}(aX+b)$ | $a^2\operatorname{Var}(X)$ |
| Uniform on $1,\dots,n$ | $E(X)=\frac{n+1}{2}$, $\operatorname{Var}(X)=\frac{n^2-1}{12}$ |

## Key terms

| Term | Meaning |
| --- | --- |
| Expectation $E(X)$ | The mean $\sum xp$, the long-run average |
| $E(g(X))$ | Expectation of a function: $\sum g(x)p$ |
| Variance $\operatorname{Var}(X)$ | $E(X^2)-[E(X)]^2$; never negative |
| Standard deviation $\sigma$ | $\sqrt{\operatorname{Var}(X)}$ |
| Linear function | $aX+b$ with constants $a$ and $b$ |
| Scale factor $a$ | Multiplies mean by $a$, variance by $a^2$, $\sigma$ by $\lvert a\rvert$ |
| Shift $b$ | Changes the mean by $b$, leaves variance unchanged |
| Discrete uniform distribution | Each of $1,\dots,n$ equally likely, probability $\frac1n$ |
| Linear combination | $aX+bY$, with $E(aX+bY)=aE(X)+bE(Y)$ |
| Non-linearity of $E(g(X))$ | In general $E(g(X))\ne g(E(X))$ |
| $\sum p=1$ | Probabilities sum to 1, used in the proofs |
| $\operatorname{Var}(X)\ge0$ | Variance is a sum of non-negative terms |

## Worked examples

### Example 1: transforming a DRV (5 marks)

The DRV $X$ has $E(X)=1.1$ and $\operatorname{Var}(X)=0.49$. Find $E(3X+2)$, $\operatorname{Var}(3X+2)$ and the standard deviation of $3X+2$.

1. $E(3X+2)=3E(X)+2=3(1.1)+2=5.3$. (M1, A1)
2. $\operatorname{Var}(3X+2)=3^2\operatorname{Var}(X)=9(0.49)=4.41$. (M1, A1)
3. $\sigma=\sqrt{4.41}=2.1$. (A1)

### Example 2: negative coefficient (4 marks)

The DRV $Y$ has $E(Y)=6$ and $\operatorname{Var}(Y)=4$. Find $E(5-2Y)$ and $\operatorname{Var}(5-2Y)$.

1. $E(5-2Y)=5-2E(Y)=5-12=-7$. (M1, A1)
2. $\operatorname{Var}(5-2Y)=(-2)^2\operatorname{Var}(Y)=4\times4=16$. (M1, A1)

### Example 3: expectation of a function (5 marks)

The DRV $X$ takes values 1, 2 and 4 with probabilities 0.5, 0.3 and 0.2. Find $E(1/X)$ and $\operatorname{Var}(X)$.

1. $E(1/X)=\frac11(0.5)+\frac12(0.3)+\frac14(0.2)=0.5+0.15+0.05=0.7$. (M1, A1)
2. $E(X)=1(0.5)+2(0.3)+4(0.2)=0.5+0.6+0.8=1.9$. (M1)
3. $E(X^2)=1(0.5)+4(0.3)+16(0.2)=0.5+1.2+3.2=4.9$. (M1)
4. $\operatorname{Var}(X)=4.9-1.9^2=4.9-3.61=1.29$. (A1)

### Example 4: discrete uniform (5 marks)

A fair six-sided die gives $X$ with $P(X=r)=\frac16$ for $r=1,\dots,6$. Use the uniform formulas to find $E(X)$ and $\operatorname{Var}(X)$, and find $E(2X-1)$.

1. $E(X)=\frac{n+1}{2}=\frac{6+1}{2}=3.5$. (M1, A1)
2. $\operatorname{Var}(X)=\frac{n^2-1}{12}=\frac{36-1}{12}=\frac{35}{12}\approx2.917$. (M1, A1)
3. $E(2X-1)=2(3.5)-1=6$. (A1)

## Exam technique and mark-scheme wording

- Quote the formula you use: $E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$. Many mark schemes give M1 for the correct structure with the numbers substituted.
- For $E(g(X))$, show a table or the sum $\sum g(x)p$; "evaluate $g(x)$ for every value and weight by its probability" is the mark-scheme phrase.
- Do not use $E(g(X))=g(E(X))$: for example $E(X^2)\ne[E(X)]^2$. If the scheme wanted $E(X^2)$ it expects the sum of squares.
- For the uniform distribution, "using the standard results" scores quickly, but if the question says "show that", prove it from $\sum r$ and $\sum r^2$.
- Check variance answers are not negative. "awrt" means answers which round to the given value.
- Units: if $X$ is in kg, $E(X)$ is in kg, $\operatorname{Var}(X)$ in kg², $\sigma$ in kg.
- A common final-mark wording: "Var(3X+2) = 9 Var(X), not 3 Var(X)".
- If a question says "hence" or "using your answers to part (a)", do not recompute from raw data.

## Common examiner mistakes

1. Using $\operatorname{Var}(aX+b)=a\operatorname{Var}(X)+b$: the variance is multiplied by $a^2$ and $b$ has no effect.
2. Forgetting to square the negative coefficient: $\operatorname{Var}(5-2Y)=4\operatorname{Var}(Y)$, not $-2\operatorname{Var}(Y)$ or $-4\operatorname{Var}(Y)$.
3. Using $E(X^2)=[E(X)]^2$: these differ by the variance.
4. Thinking $E(1/X)=1/E(X)$ or $E(X^2)=(E(X))^2$. Both are false in general.
5. Adding a constant inside variance: $\operatorname{Var}(X+3)=\operatorname{Var}(X)$, not $\operatorname{Var}(X)+3$.
6. Losing the denominator in the uniform variance: $\frac{n^2-1}{12}$, not $\frac{n^2+1}{12}$ or $\frac{n^2-1}{6}$.
7. Taking $\sigma_{aX+b}=a\sigma_X$ without the modulus: for $a=-2$ the standard deviation is $2\sigma_X$.
8. Dropping units or telling the answer in the wrong units (variance in the units of $X$ rather than squared units).

## Self-check quiz

1. The DRV $X$ has $E(X)=4$ and $\operatorname{Var}(X)=9$. Find $E(2X+5)$.
2. For the same $X$, find $\operatorname{Var}(2X+5)$ and the standard deviation of $2X+5$.
3. The DRV $Y$ has $E(Y)=3$ and $\operatorname{Var}(Y)=2$. Find $E(4-Y)$.
4. For the same $Y$, find $\operatorname{Var}(4-Y)$.
5. The DRV $X$ takes values 1, 2, 3 with probabilities 0.2, 0.5, 0.3. Find $E(X^2)$.
6. For the same $X$, find $\operatorname{Var}(X)$ and $\sigma$.
7. A fair die numbered 1 to 8 is rolled once. Use the uniform formulas to find $E(X)$ and $\operatorname{Var}(X)$.
8. Show that $E(aX+b)=aE(X)+b$ for a DRV $X$ with values $x$ and probabilities $p$.

```youtube
id: _dcyF_H2-r0
title: E(X²)  :  (The meaning and calculation of)  : ExamSolutions
channel: ExamSolutions
```

```youtube
id: AdODwQL9kUI
title: OCR MEI Statistics Minor F: Discrete Random Variables: 05 The Variance Var(x)
channel: TLMaths
```

## Self-check answers

1. $E(2X+5)=2(4)+5=13$. (M1, A1)
2. $\operatorname{Var}(2X+5)=4\operatorname{Var}(X)=4\times9=36$. $\sigma=\sqrt{36}=6$. (M1A1, A1)
3. $E(4-Y)=4-3=1$. (M1, A1)
4. $\operatorname{Var}(4-Y)=(-1)^2\operatorname{Var}(Y)=2$. (M1, A1)
5. $E(X^2)=1(0.2)+4(0.5)+9(0.3)=0.2+2+2.7=4.9$. (M1, A1)
6. $E(X)=0.2+1+0.9=2.1$; $\operatorname{Var}(X)=4.9-2.1^2=4.9-4.41=0.49$; $\sigma=0.7$. (M1, M1, A1, A1)
7. $n=8$: $E(X)=\frac{8+1}{2}=4.5$; $\operatorname{Var}(X)=\frac{64-1}{12}=\frac{63}{12}=\frac{21}{4}=5.25$. (M1A1, M1A1)
8. $E(aX+b)=\sum(ax+b)p=a\sum xp+b\sum p=aE(X)+b(1)=aE(X)+b$, using $\sum p=1$. (M1 for expansion, A1 for splitting sums, A1 for using $\sum p=1$ and $E(X)=\sum xp$)
