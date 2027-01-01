**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD4.

## What you need to know

For a discrete random variable the mean and variance were sums: $E(X)=\sum x\,P(X=x)$ and $\operatorname{Var}(X)=\sum x^2 P(X=x)-[E(X)]^2$. For a continuous random variable the sums become integrals, because probabilities are areas under the probability density function $f(x)$.

**Analogy:** the mean of a lamina cut to the shape of the density curve is the point where it would balance on a knife edge. The variance measures how far the lamina spreads out from that balance point. Each thin strip of width $dx$ carries "mass" $f(x)\,dx$, so the balance point and spread come from integrals.

### 1. The mean (expectation)

The mean, also called the expected value, is:
$$E(X)=\mu=\int_{-\infty}^{\infty} x f(x)\,dx.$$

Read it as: each value $x$ is weighted by the probability of the strip at $x$, which is $f(x)\,dx$. Integrate only over the support, where $f(x)>0$. The mean has the same units as $X$.

### 2. The variance and standard deviation

First find the mean square:
$$E(X^2)=\int_{-\infty}^{\infty} x^2 f(x)\,dx.$$

Then:
$$\operatorname{Var}(X)=E(X^2)-[E(X)]^2, \qquad \sigma=\sqrt{\operatorname{Var}(X)}.$$

The variance is in squared units of $X$; the standard deviation is in the original units. Never write $\operatorname{Var}(X)=E(X^2)-E(X)$: the second term is the **square** of the mean.

### 3. Expectation of a function of $X$

For any function $g$:
$$E(g(X))=\int_{-\infty}^{\infty} g(x) f(x)\,dx.$$

For example $E(1/X)=\int \frac{1}{x} f(x)\,dx$ and $E(2^X)=\int 2^x f(x)\,dx$. In general $E(g(X))$ is not equal to $g(E(X))$: for example $E(1/X)\ne 1/E(X)$.

### 4. Linear functions of $X$

For constants $a$ and $b$:
$$E(aX+b)=aE(X)+b, \qquad \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X).$$

Adding $b$ shifts the distribution but does not change its spread. Multiplying by $a$ multiplies the mean and the standard deviation by $a$ and the variance by $a^2$.

### 5. Method for a density

1. Check the total area is 1 and state the support.
2. For $E(X)$, set up $\int x f(x)\,dx$ over the support (split into pieces if $f$ is piecewise).
3. For $E(X^2)$, set up $\int x^2 f(x)\,dx$ over the same pieces.
4. Compute $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$ using exact fractions.
5. Take the positive square root for the standard deviation. Give exact values or 3 significant figures.
6. Interpret the result in the units of $X$. If needed, compare the mean with the median to comment on skewness.

### 6. A quick check

For every density, $\operatorname{Var}(X)\ge 0$. A negative variance means an arithmetic slip. For a density on $[a,b]$, the mean must lie between $a$ and $b$.

## Key terms

| Term | Meaning |
| --- | --- |
| Expected value $E(X)$ | The mean, $\int x f(x)\,dx$ over the support |
| Mean square $E(X^2)$ | $\int x^2 f(x)\,dx$, needed for the variance |
| Variance $\operatorname{Var}(X)$ | $E(X^2)-[E(X)]^2$, in squared units of $X$ |
| Standard deviation $\sigma$ | The positive square root of the variance, in the units of $X$ |
| $E(g(X))$ | $\int g(x) f(x)\,dx$ for a function $g$ of the random variable |
| Linear coding | $E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$ |
| Units of the mean | The same units as $X$ |
| Units of the variance | The square of the units of $X$ |
| Units of the standard deviation | The same units as $X$ |
| Support | The interval(s) where $f(x)>0$, which fix the integral limits |
| Piecewise density | A density with different formulas on different intervals; integrate each piece and add |
| Skewness comparison | Mean greater than median means positive skew; mean less than median means negative skew |

## Worked examples

### Example 1: mean and variance of $f(x)=\frac{x}{18}$ (5 marks)

$X$ has pdf $f(x)=\frac{x}{18}$ for $0\le x\le 6$, and $0$ otherwise. Find $E(X)$, $\operatorname{Var}(X)$ and the standard deviation.

1. $E(X)=\int_0^6 x\cdot\frac{x}{18}\,dx = \int_0^6 \frac{x^2}{18}\,dx = \left[\frac{x^3}{54}\right]_0^6$ (M1).
2. $=\frac{216}{54}=4$ (A1).
3. $E(X^2)=\int_0^6 \frac{x^3}{18}\,dx = \left[\frac{x^4}{72}\right]_0^6 = \frac{1296}{72}=18$ (M1).
4. $\operatorname{Var}(X)=18-4^2=2$ (A1).
5. Standard deviation $=\sqrt2\approx 1.41$ (A1).

### Example 2: a piecewise density (6 marks)

$X$ has pdf $f(x)=0.4x$ for $0\le x\le 1$ and $f(x)=0.4$ for $1<x\le 3$, with $f(x)=0$ otherwise. Find $E(X)$ and $\operatorname{Var}(X)$.

1. $E(X)=\int_0^1 x(0.4x)\,dx + \int_1^3 x(0.4)\,dx$ (M1).
2. $=\left[0.4\frac{x^3}{3}\right]_0^1 + \left[0.2x^2\right]_1^3 = \frac{0.4}{3} + 0.2(9-1)$ (M1).
3. $=\frac{2}{15}+\frac{8}{5}=\frac{2}{15}+\frac{24}{15}=\frac{26}{15}\approx 1.73$ (A1).
4. $E(X^2)=\int_0^1 0.4x^3\,dx + \int_1^3 0.4x^2\,dx = \left[0.1x^4\right]_0^1 + \left[\frac{0.4x^3}{3}\right]_1^3$ (M1).
5. $=0.1+\frac{0.4(27-1)}{3}=0.1+\frac{10.4}{3}=\frac{107}{30}\approx 3.567$ (A1).
6. $\operatorname{Var}(X)=\frac{107}{30}-\left(\frac{26}{15}\right)^2=\frac{107}{30}-\frac{676}{225}=\frac{1605-1352}{450}=\frac{253}{450}\approx 0.562$ (A1).

### Example 3: expectation of a function of $X$ (4 marks)

For $X$ with pdf $f(x)=\frac{x}{18}$ on $0\le x\le 6$, find $E(1/X)$ and compare it with $1/E(X)$.

1. $E(1/X)=\int_0^6 \frac{1}{x}\cdot\frac{x}{18}\,dx = \int_0^6 \frac{1}{18}\,dx$ (M1).
2. $=\frac{6}{18}=\frac13\approx 0.333$ (A1).
3. From Example 1, $E(X)=4$, so $1/E(X)=\frac14=0.25$ (B1).
4. $E(1/X)=\frac13\ne\frac14=1/E(X)$: the expectation of a function is not the function of the expectation (A1).

### Example 4: coding and skewness (5 marks)

For a density, $E(X)=\frac32$, $\operatorname{Var}(X)=\frac{3}{20}$ and the median is $1.59$ (3 s.f.). Find the standard deviation of $Y=3X+2$, and comment on the skewness of $X$.

1. $\operatorname{Var}(Y)=3^2\operatorname{Var}(X)=9\times\frac{3}{20}=\frac{27}{20}=1.35$ (M1).
2. Standard deviation of $Y=\sqrt{1.35}\approx 1.16$ (A1).
3. $E(Y)=3E(X)+2=3\times 1.5+2=6.5$ (B1).
4. Compare mean and median of $X$: mean $1.50<1.59=$ median (M1).
5. Mean less than median means the distribution has a long tail on the left: $X$ is negatively skewed (A1).

## Exam technique and mark-scheme wording

- The method mark for $E(X)$ is for the integral $\int x f(x)\,dx$ with correct limits. Write the integral before you evaluate it.
- Do the same for $E(X^2)$: "$\int x^2 f(x)\,dx$" with limits. A correct final variance from a wrong $E(X^2)$ loses the accuracy mark.
- For a piecewise density, show the integrals for each piece separately and add. One combined integral with the wrong formula loses marks.
- Keep exact fractions through to the variance, then give the standard deviation to 3 significant figures with correct units.
- For $E(g(X))$, quote the formula $E(g(X))=\int g(x)f(x)\,dx$ and substitute the given $g$. Do not compute $g(E(X))$.
- For coding, write the two rules explicitly: $E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$. Standard deviation scales by $a$ (the positive value).
- A skewness comment must quote both numbers: "mean $1.50$ is less than median $1.59$, so the distribution is negatively skewed".

## Common examiner mistakes

1. **Using $E(X^2)-E(X)$** — the correct formula is $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$.
2. **Forgetting to square $a$** — $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$, not $a\operatorname{Var}(X)$.
3. **Integrating with the wrong limits** — use the support of $X$, for example $0$ to $6$ for $f(x)=\frac{x}{18}$.
4. **Assuming $E(1/X)=1/E(X)$** — compute $E(g(X))$ by integrating $g(x)f(x)$.
5. **Taking the square root of the variance before subtracting** — the variance is computed first, then the positive square root is taken.
6. **Giving the variance in the units of $X$** — the variance has squared units; the standard deviation has the original units.
7. **Forgetting one piece of a piecewise density** — add the integrals from both pieces for $E(X)$ and for $E(X^2)$.
8. **Ignoring the boundary maximum** — for a decreasing density, the mode is the left end of the support, not an interior point.

## Self-check quiz

1. $f(x)=\frac{x}{8}$ for $0\le x\le 4$, and $0$ otherwise. Find $E(X)$.
2. For the pdf in question 1, find $\operatorname{Var}(X)$ and the standard deviation.
3. $f(x)=\frac12 x$ for $0\le x\le 2$, and $0$ otherwise. Find $E(X)$ and $E(X^2)$.
4. For the pdf in question 3, find $\operatorname{Var}(X)$.
5. $X$ has density $f(x)=0.4x$ for $0\le x\le 1$ and $f(x)=0.4$ for $1<x\le 3$. Find $E(X)$.
6. For the variable in question 5, the standard deviation is $\sqrt{253/450}\approx 0.750$. Find the standard deviation of $Y=2X-5$.
7. $f(x)=2x$ for $0\le x\le 1$, and $0$ otherwise. Find the standard deviation of $X$.
8. A density on $0\le x\le 1$ has $E(X)=\frac34$ and $E(X^2)=\frac35$. Find $\operatorname{Var}(X)$ and $\sigma$.

```youtube
id: cSvBzHZaCCA
title: Mean E(X) and Variance Var(X) for Continuous Random Variables
channel: ExamSolutions
```

```youtube
id: 8ATSMTZhSY4
title: Mean E(X) and Variance Var(X) for a Continuous Random Variable (Example)
channel: ExamSolutions
```

## Self-check answers

1. $E(X)=\int_0^4 x\cdot\frac{x}{8}\,dx = \left[\frac{x^3}{24}\right]_0^4 = \frac{64}{24}=\frac83\approx 2.67$. (M1, A1)
2. $E(X^2)=\int_0^4 \frac{x^3}{8}\,dx = \left[\frac{x^4}{32}\right]_0^4 = 8$. $\operatorname{Var}(X)=8-\left(\frac83\right)^2=8-\frac{64}{9}=\frac89$; $\sigma=\sqrt{\frac89}=\frac{2\sqrt2}{3}\approx 0.943$. (M1, A1, A1)
3. $E(X)=\int_0^2 \frac{x^2}{2}\,dx = \left[\frac{x^3}{6}\right]_0^2 = \frac43$; $E(X^2)=\int_0^2 \frac{x^3}{2}\,dx = \left[\frac{x^4}{8}\right]_0^2 = 2$. (M1, A1, M1, A1)
4. $\operatorname{Var}(X)=2-\left(\frac43\right)^2=2-\frac{16}{9}=\frac29$. (M1, A1)
5. From Example 2: $E(X)=\frac{26}{15}\approx 1.73$. (M1, A1)
6. $\operatorname{SD}(Y)=\lvert 2\rvert\times 0.7498\approx 1.50$ (to 3 s.f.), or $2\sqrt{\frac{253}{450}}\approx 1.50$. (M1, A1)
7. $E(X)=\int_0^1 2x^2\,dx=\frac23$; $E(X^2)=\int_0^1 2x^3\,dx=\frac12$; $\operatorname{Var}(X)=\frac12-\frac49=\frac{1}{18}$; $\sigma=\frac{1}{3\sqrt2}\approx 0.236$. (M1, A1, M1, A1, M1, A1)
8. $\operatorname{Var}(X)=\frac35-\left(\frac34\right)^2=\frac35-\frac{9}{16}=\frac{48-45}{80}=\frac{3}{80}=0.0375$; $\sigma=\sqrt{0.0375}\approx 0.194$. (M1, A1, A1)
