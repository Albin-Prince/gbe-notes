**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD6.

## What you need to know

A **continuous random variable** $X$ has a **probability density function** (pdf) $f(x)$: a non-negative function with total area 1. Probability is the area under the curve: $P(a\le X\le b)=\int_a^b f(x)\,dx$. Populations are described here; each single value has probability 0.

**Analogy:** a running total on a till. The pdf is the amount added at each instant, and the **cumulative distribution function** $F(x)$ is the running total up to $x$. At the end of the day the total is 1, and the rate of increase of the running total is exactly the pdf again.

### 1. Definition and properties of the cdf

The **cumulative distribution function** (cdf) is
$$F(x)=P(X\le x)=\int_{-\infty}^{x} f(t)\,dt.$$

It has these properties:

1. $F(x)=0$ for $x$ at or below the lowest value of the support (no probability below the support).
2. $F(x)=1$ for $x$ at or above the highest value of the support.
3. $F$ is non-decreasing: as $x$ increases, the running total cannot go down.
4. $F$ is continuous (for a continuous random variable).
5. Where $F$ is differentiable, $f(x)=\dfrac{d}{dx}F(x)$.

### 2. Finding $F(x)$ from $f(x)$

Numbered method:

1. Write the support: suppose $f(x)>0$ only for $a\le x\le b$.
2. For $x<a$: $F(x)=0$.
3. For $a\le x\le b$: $F(x)=\int_a^x f(t)\,dt$. Use $t$ as the dummy variable, not $x$.
4. For $x>b$: $F(x)=1$.
5. Check continuity at the ends: $F(a)=0$ and $F(b)=1$; also check $F$ is non-decreasing.

Example of the form: if $f(x)=\dfrac38x^2$ on $[0,2]$, then $F(x)=0$ for $x<0$, $F(x)=\int_0^x \dfrac38t^2\,dt=\dfrac{x^3}{8}$ for $0\le x\le2$, and $F(x)=1$ for $x>2$. Check: $F(2)=\dfrac88=1$ ✓.

### 3. Finding $f(x)$ from $F(x)$

Differentiate: $f(x)=F'(x)$ on the support, and $f(x)=0$ outside it. If $F$ is given piecewise, differentiate each piece; $f(x)$ is 0 outside the range where $F$ rises from 0 to 1.

### 4. Probabilities from the cdf

For a continuous variable, all of these hold:
$$P(a<X<b)=F(b)-F(a),$$
$$P(X>a)=1-F(a),$$
$$P(X\ge a)=1-F(a)$$
(the last equals the previous one because $P(X=a)=0$).

### 5. Median, quartiles and percentiles

The **median** $m$ solves
$$F(m)=\frac12 \quad\text{or}\quad \int_{-\infty}^{m} f(x)\,dx=\frac12.$$
The lower quartile $Q_1$ solves $F(Q_1)=\dfrac14$; the upper quartile $Q_3$ solves $F(Q_3)=\dfrac34$; the $p$th percentile solves $F(x)=\dfrac{p}{100}$.

Working rules for the median:

1. Find $F(x)$ for the support.
2. Set $F(m)=\dfrac12$ and solve for $m$.
3. If the equation is quadratic in $m$, choose the root inside the support.
4. If $F$ is piecewise, first decide which piece contains $\dfrac12$ by comparing $F$ at the join points.

### 6. Checking a valid cdf

A function is a valid cdf when: $F(x)=0$ far left, $F(x)=1$ far right, it never decreases, and it is continuous. A jump would mean a discrete point mass, which a continuous variable does not have.

## Key terms

| Term | Meaning |
| --- | --- |
| Continuous random variable | A variable taking any value in an interval; $P(X=x)=0$ for every $x$ |
| Probability density function (pdf) | The function $f(x)\ge0$ with total area 1; probability is area |
| Cumulative distribution function (cdf) | $F(x)=P(X\le x)=\int_{-\infty}^{x} f(t)\,dt$, the running total of probability |
| Support | The interval where $f(x)>0$ or where $F$ rises |
| $f(x)=F'(x)$ | The pdf is the derivative of the cdf on the support |
| $P(a<X<b)$ | $F(b)-F(a)$, the area between $a$ and $b$ |
| $P(X>a)$ | $1-F(a)$, the upper tail |
| Median | The value $m$ with $F(m)=\dfrac12$ |
| Quartiles | Values with $F(Q_1)=\dfrac14$ and $F(Q_3)=\dfrac34$ |
| Percentile | $x$ with $F(x)=\dfrac{p}{100}$ |
| Piecewise cdf | A cdf given by different formulas on different intervals |
| Step function | A cdf with jumps, which belongs to a discrete variable, not a continuous one |

## Worked examples

### Example 1: build the cdf and use it (2 marks)

$X$ has pdf $f(x)=\dfrac{x-1}{2}$ for $1\le x\le3$, and $0$ otherwise. Find $F(x)$ and hence $P(1.5<X<2.5)$.

1. Check the pdf: $\int_1^3 \dfrac{x-1}{2}\,dx=\dfrac12\left[\dfrac{(x-1)^2}{2}\right]_1^3=\dfrac12\cdot\dfrac42=1$ ✓ (B1).
2. For $1\le x\le3$: $F(x)=\int_1^x \dfrac{t-1}{2}\,dt=\dfrac12\cdot\dfrac{(x-1)^2}{2}=\dfrac{(x-1)^2}{4}$ (M1 A1).
3. State the full cdf: $F(x)=0$ for $x<1$; $F(x)=\dfrac{(x-1)^2}{4}$ for $1\le x\le3$; $F(x)=1$ for $x>3$. Check $F(3)=\dfrac44=1$ ✓ (B1).
4. $P(1.5<X<2.5)=F(2.5)-F(1.5)=\dfrac{(1.5)^2}{4}-\dfrac{(0.5)^2}{4}=\dfrac{2.25-0.25}{4}=\dfrac{2}{4}=\dfrac12$ (M1 A1).

### Example 2: median and quartiles (3 marks)

For the $X$ in Example 1, find the median and the quartiles.

1. Inside the support, $F(m)=\dfrac{(m-1)^2}{4}$ (B1).
2. Median: $\dfrac{(m-1)^2}{4}=\dfrac12$, so $(m-1)^2=2$ and $m=1+\sqrt2\approx2.414$ (choose the root in $[1,3]$) (M1 A1).
3. Lower quartile: $\dfrac{(Q_1-1)^2}{4}=\dfrac14$, so $(Q_1-1)^2=1$ and $Q_1=2$ (M1).
4. Upper quartile: $\dfrac{(Q_3-1)^2}{4}=\dfrac34$, so $Q_3-1=\sqrt3$ and $Q_3=1+\sqrt3\approx2.732$ (A1).

Sanity check: $1<Q_1<2<\text{median}<Q_3<3$ ✓.

### Example 3: pdf from a cdf (2 marks)

$X$ has cdf $F(x)=0$ for $x<0$; $F(x)=\dfrac{x^2+x}{2}$ for $0\le x\le1$; $F(x)=1$ for $x>1$. Find the pdf and $P(X>0.5)$.

1. Check the join values: $F(0)=0$ and $F(1)=\dfrac{1+1}{2}=1$ ✓ (B1).
2. Differentiate on the support: $f(x)=F'(x)=\dfrac{2x+1}{2}=x+\dfrac12$ for $0\le x\le1$, and $f(x)=0$ otherwise (M1 A1).
3. $P(X>0.5)=1-F(0.5)=1-\dfrac{0.25+0.5}{2}=1-0.375=0.625=\dfrac58$ (A1).

### Example 4: median from a piecewise cdf (3 marks)

The cdf of $X$ is $F(x)=0$ for $x<2$; $F(x)=\dfrac{x^2-4}{12}$ for $2\le x\le4$; $F(x)=1$ for $x>4$. Find the median and $P(X>3.5)$.

1. Check $F(4)=\dfrac{16-4}{12}=1$ ✓; $F$ is increasing because $f(x)=F'(x)=\dfrac{x}{6}>0$ (B1).
2. Median: $\dfrac{m^2-4}{12}=\dfrac12$, so $m^2-4=6$ and $m^2=10$ (M1).
3. $m=\sqrt{10}\approx3.162$ (positive root; it lies in $[2,4]$) (A1).
4. $P(X>3.5)=1-F(3.5)=1-\dfrac{12.25-4}{12}=1-\dfrac{8.25}{12}=1-0.6875=0.3125=\dfrac{5}{16}$ (M1 A1).

## Exam technique and mark-scheme wording

- "Find the cumulative distribution function" needs the complete piecewise definition: the zero part, the formula on the support, and the "1" part. Writing only the middle formula can lose a mark.
- Method marks come from setting up $\int_a^x f(t)\,dt$ with $t$ as the dummy variable. Writing $\int_a^x f(x)\,dx$ is poor notation and may be penalised.
- "Show that $F(x)=...$" needs the integration shown and a check at the top end, for example $F(b)=1$.
- For a median or quartile, show the equation $F(m)=\dfrac12$; the answer alone earns no method mark. When the equation is a quadratic, state which root you reject and why ("$m$ must lie in the support").
- Probabilities: write $P(a<X<b)=F(b)-F(a)$ explicitly.
- From a cdf to a pdf: differentiate each piece and say "$f(x)=0$ otherwise".
- Command word "state" (for example "state $P(X=2)$") needs no working: for a continuous variable the answer is 0.
- If asked to "verify that $F$ is a valid cdf", check the two end values, continuity and non-decreasing in words.

## Common examiner mistakes

1. **Forgetting the outer pieces.** The full cdf has $F(x)=0$ below the support and $F(x)=1$ above it.
2. **Using $x$ as both the limit and the dummy variable.** Write $\int_a^x f(t)\,dt$.
3. **Choosing the wrong root of a quadratic.** Only a value inside the support can be the median or a quartile.
4. **Writing $F(m)=\dfrac12$ with the wrong sign.** $F(m)$ is the lower-tail area up to $m$, which is $\dfrac12$ at the median.
5. **Giving $P(X>a)=F(a)$.** The upper tail is $1-F(a)$.
6. **Differentiating wrongly.** The pdf is $F'(x)$ on the support only; outside the support it is 0.
7. **Thinking $P(X=a)$ can be positive.** For a continuous variable it is 0, so $P(X\ge a)=P(X>a)$.
8. **Dividing by the support length for a non-rectangular cdf.** That only works for the uniform (rectangular) distribution.

## Self-check quiz

1. $X$ has pdf $f(x)=\dfrac{3}{8}x^2$ for $0\le x\le2$ and $0$ otherwise. Write down the full cdf $F(x)$.
2. For the $X$ in Question 1, find the median.
3. For the $X$ in Question 1, find $P(1<X<1.5)$.
4. $X$ has cdf $F(x)=0$ for $x<1$; $F(x)=\dfrac{(x-1)^2}{4}$ for $1\le x\le3$; $F(x)=1$ for $x>3$. Find the pdf $f(x)$ and $P(X<2)$.
5. For the $X$ in Question 4, find the lower quartile and the median.
6. $X$ has cdf $F(x)=1-e^{-x/2}$ for $x\ge0$ and $0$ for $x<0$. Show that $X$ is continuous and find $f(x)$ for $x\ge0$.
7. For the $X$ in Question 6, find the median and $P(X>4)$.
8. A cdf is given as $F(x)=\dfrac{2x+1}{5}$ for $0\le x\le2$. Explain why this cannot be a valid cdf.

```youtube
id: -FSTXqZJsFc
title: Cumulative Distribution Functions : Introduction | ExamSolutions
channel: ExamSolutions
```

```youtube
id: w-fwPzj9vOs
title: Using a Cumulative Probability Distribution Function : Edexcel S2  June 2012 7c : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $F(x)=0$ for $x<0$; $F(x)=\int_0^x \dfrac38 t^2\,dt=\dfrac{x^3}{8}$ for $0\le x\le2$; $F(x)=1$ for $x>2$. Check $F(2)=1$ ✓. (M1 A1)
2. $\dfrac{m^3}{8}=\dfrac12$, so $m^3=4$ and $m=\sqrt[3]{4}\approx1.587$. (M1 A1)
3. $F(1.5)-F(1)=\dfrac{1.5^3}{8}-\dfrac{1^3}{8}=\dfrac{3.375-1}{8}=\dfrac{2.375}{8}=0.297$ (3 s.f.). (M1 A1)
4. $f(x)=F'(x)=\dfrac{x-1}{2}$ for $1\le x\le3$, and $0$ otherwise. $P(X<2)=F(2)=\dfrac{(2-1)^2}{4}=\dfrac14=0.25$. (M1 A1)
5. Lower quartile: $\dfrac{(q-1)^2}{4}=\dfrac14$, so $q=2$ (inside the support). Median: $\dfrac{(m-1)^2}{4}=\dfrac12$, so $m=1+\sqrt2\approx2.414$. (M1 A1 each)
6. $F$ is continuous at 0 since $1-e^0=0$, and $F\to1$ as $x\to\infty$. $f(x)=F'(x)=\dfrac12 e^{-x/2}$ for $x\ge0$ (and 0 otherwise), which is $\ge0$. (B1 B1)
7. $1-e^{-m/2}=\dfrac12$, so $e^{-m/2}=\dfrac12$, $-\dfrac m2=\ln\dfrac12=-\ln2$, $m=2\ln2\approx1.386$. $P(X>4)=1-F(4)=e^{-2}\approx0.135$. (M1 A1 each)
8. $F(0)=\dfrac15\ne0$ and $F(2)=\dfrac{5}{5}=1$. The zero end fails: a cdf must have $F(x)=0$ below its support, so this formula cannot apply from $x=0$ with $F(0)\ne0$. Also the pdf would be $f(x)=\dfrac25$ on $[0,2]$ with total area $\dfrac45\ne1$. (B1 B1)
