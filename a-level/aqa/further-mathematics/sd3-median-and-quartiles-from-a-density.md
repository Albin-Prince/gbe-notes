**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD3.

## What you need to know

A continuous random variable $X$ has a probability density function $f(x)$. For a discrete variable the median was the middle value in the list and the quartiles split the list into quarters. A continuous variable has no list of values, so these quantities are defined by **areas under the density**.

**Analogy:** think of cutting a long board with a saw so that its centre of weight falls on the cut. The median is the cut that puts half of the board's weight on each side. Quartiles are the cuts that leave one quarter of the weight to the left (lower quartile) or one quarter to the right (upper quartile).

### 1. Definitions

For a continuous random variable with cdf $F(x)$:

- The **median** $m$ is the value with half the probability below it: $P(X\le m)=\frac12$, so $F(m)=\frac12$, or $\int_{-\infty}^{m} f(x)\,dx = \frac12$.
- The **lower quartile** $Q_1$ solves $F(Q_1)=\frac14$.
- The **upper quartile** $Q_3$ solves $F(Q_3)=\frac34$.
- The **interquartile range** is $\mathrm{IQR}=Q_3-Q_1$.
- The **mode** is the value where $f(x)$ is largest (a peak of the density).

Unlike a discrete variable, the median and quartiles are always defined by these equations; there is no "middle value" or averaging of two values.

### 2. Method for finding the median and quartiles

1. Find the cdf $F(x)$ from the density, or use the cdf given in the question.
2. Check the total area is 1, so that $F$ runs from $0$ to $1$.
3. Decide which piece of the support contains the answer. For a piecewise density, evaluate $F$ at each boundary value: the median lies in the piece where $F$ passes through $\frac12$, and similarly $\frac14$ and $\frac34$ for the quartiles.
4. Solve $F(x)=p$ on that piece, where $p=\frac12$, $\frac14$ or $\frac34$. This is an area equation: $\int_{\text{bottom}}^{x} f(t)\,dt=p$.
5. Check that the answer lies in the piece where it was found. Reject any root outside it.
6. Give the answer with the units and at the accuracy asked for.

### 3. Solving the area equation when $F$ is a simple power

If $F(x)=x^2/36$ on $0\le x\le 6$, the median solves $m^2/36=\frac12$, so $m^2=18$ and $m=\sqrt{18}=3\sqrt2\approx 4.24$ (the negative root is rejected because it is outside the support). Always take the root inside the support.

### 4. Median, mean and skewness

The median and the mean describe the centre in two different ways. For a continuous variable:

- If the distribution is symmetric, the mean equals the median.
- If the mean is greater than the median, the distribution is **positively skewed** (a long tail on the right).
- If the mean is less than the median, the distribution is **negatively skewed** (a long tail on the left).

So a question that asks for the median and the mean of a density can then ask you to comment on skewness. Compare the two values numerically and state which way the tail lies.

### 5. Quantiles from a given cdf

If the cdf is given directly, for example $F(x)=1-(1-x)^2$ on $0\le x\le 1$, solve $F(x)=p$ for each $p$:

1. Write the equation $F(x)=p$.
2. Rearrange for $x$, choosing the root in the support.
3. Repeat for $p=\frac12$ (median), $p=\frac14$ (lower quartile) and $p=\frac34$ (upper quartile).
4. State the median and IQR as your final answers.

## Key terms

| Term | Meaning |
| --- | --- |
| Median | The value $m$ with $F(m)=\frac12$; half the probability is below it and half above |
| Lower quartile $Q_1$ | The value with $F(Q_1)=\frac14$ |
| Upper quartile $Q_3$ | The value with $F(Q_3)=\frac34$ |
| Interquartile range | $Q_3-Q_1$, the width of the middle half of the probability |
| Mode | The value of $x$ where the density $f(x)$ is largest |
| Quantile | A value that splits the probability in a given ratio, such as the median or quartiles |
| Area equation | $F(x)=\int_{-\infty}^{x} f(t)\,dt$; quantiles are found by solving it |
| Piecewise density | A density with different formulas on different intervals; check which piece holds the quantile |
| Cdf | $F(x)=P(X\le x)$, running from 0 to 1 across the support |
| Symmetric distribution | One where the mean and median are equal |
| Positive skew | A long right tail; the mean is greater than the median |
| Negative skew | A long left tail; the mean is less than the median |

## Worked examples

### Example 1: median and quartiles for $f(x)=\frac{x}{18}$ (5 marks)

$X$ has pdf $f(x)=\frac{x}{18}$ for $0\le x\le 6$, and $0$ otherwise. Find the median and the interquartile range.

1. $F(x)=\int_0^x \frac{t}{18}\,dt = \frac{x^2}{36}$ (M1).
2. Median: $\frac{m^2}{36}=\frac12$, so $m^2=18$ (M1).
3. $m=\sqrt{18}=3\sqrt2\approx 4.24$ (A1).
4. Lower quartile: $\frac{Q_1^2}{36}=\frac14$, so $Q_1^2=9$ and $Q_1=3$. Upper quartile: $\frac{Q_3^2}{36}=\frac34$, so $Q_3^2=27$ and $Q_3=3\sqrt3\approx 5.20$ (M1).
5. IQR $=3\sqrt3-3\approx 2.20$ (A1).

### Example 2: median and quartiles for $f(x)=\frac{3}{8}x^2$ (4 marks)

$X$ has pdf $f(x)=\frac38 x^2$ for $0\le x\le 2$, and $0$ otherwise. Find the median and the lower quartile.

1. Check the area: $\int_0^2 \frac38 x^2\,dx = \frac38\cdot\frac83 = 1$. Then $F(x)=\frac{x^3}{8}$ (M1).
2. Median: $\frac{m^3}{8}=\frac12$, so $m^3=4$ (M1).
3. $m=\sqrt[3]{4}\approx 1.59$ (A1).
4. Lower quartile: $\frac{Q_1^3}{8}=\frac14$, so $Q_1^3=2$ and $Q_1=\sqrt[3]{2}\approx 1.26$ (A1).

### Example 3: a piecewise density (5 marks)

$X$ has pdf $f(x)=0.4x$ for $0\le x\le 1$ and $f(x)=0.4$ for $1<x\le 3$, with $f(x)=0$ otherwise. Find the median and the upper quartile.

1. On $0\le x\le 1$: $F(x)=\int_0^x 0.4t\,dt = 0.2x^2$, so $F(1)=0.2$ (M1).
2. On $1\le x\le 3$: $F(x)=0.2+\int_1^x 0.4\,dt = 0.2+0.4(x-1)=0.4x-0.2$ (M1).
3. The median needs $F=0.5$, which is greater than $0.2$, so it lies in the second piece: $0.4m-0.2=0.5$ (M1).
4. $m=\frac{0.7}{0.4}=1.75$ (A1).
5. Upper quartile: $0.4Q_3-0.2=0.75$, so $Q_3=\frac{0.95}{0.4}=2.375$ (A1).

### Example 4: a symmetric density on $[-1,1]$ (6 marks)

$X$ has pdf $f(x)=\frac34(1-x^2)$ for $-1\le x\le 1$, and $0$ otherwise. Find the median and interquartile range.

1. Check the area: $\int_{-1}^{1}\frac34(1-x^2)\,dx = \frac34\left[x-\frac{x^3}{3}\right]_{-1}^{1} = \frac34\cdot\frac43=1$. The density is symmetric about $x=0$, so the median is $0$ (B1, B1).
2. cdf on the support: $F(x)=\frac12+\frac34 x-\frac14 x^3$ (M1).
3. Lower quartile solves $\frac12+\frac34 x-\frac14 x^3=\frac14$, so $x^3-3x-1=0$ (M1).
4. The root in $(-1,0)$ is $x\approx -0.347$ (3 d.p.) (A1).
5. By symmetry $Q_3\approx 0.347$ (3 d.p.), so IQR $=Q_3-Q_1\approx 0.694$ (A1).

## Exam technique and mark-scheme wording

- The method mark for a quantile is for the correct equation, such as "$F(m)=\frac12$" or the definite integral "$\int_0^m f(x)\,dx=\frac12$". Always write it down before solving.
- For a piecewise density, state which piece contains the quantile and why: quote $F$ at the join values. This earns the reasoning mark and protects later marks.
- Answers for a continuous distribution usually have no simple exact form; give decimals to 3 significant figures unless the question asks for exact values or a given number of decimal places.
- Reject roots outside the support explicitly, for example "$m=-\sqrt{18}$ is rejected because the support is $0\le x\le 6$".
- "Comment on the skewness" needs numbers: quote the mean and the median, compare them, then name the skew. Do not just write "positively skewed" with no comparison.
- For the mode, look for the maximum of $f(x)$ on the support; for a decreasing density the mode is at the left end of the support, and state that this is the boundary maximum.

## Common examiner mistakes

1. **Integrating instead of solving $F(m)=\frac12$** — find the cdf first, then solve the equation for the median. Do not integrate $x f(x)$ (that gives the mean).
2. **Solving $f(m)=\frac12$** — the density is not a probability; the median comes from area, not from the height.
3. **Choosing the wrong piece** — for a piecewise density, check whether $F$ at the join is below or above the target probability before selecting the formula.
4. **Keeping the negative root** — take only the root inside the support.
5. **Using $Q_1=Q_3$ or $Q_3-Q_1$ wrongly for the IQR** — IQR is upper quartile minus lower quartile, and it is positive.
6. **Confusing the mean and the median when commenting on skew** — the mean responds to the tail, so positive skew means mean greater than median.
7. **Rounding the quantile too early** — keep the exact form or more decimal places until the final answer; a rounded IQR is then wrong.
8. **Forgetting the units** — if $X$ is a mass in grams, give the median and quartiles in grams.

## Self-check quiz

1. $f(x)=\frac{x}{8}$ for $0\le x\le 4$, and $0$ otherwise. Find the median.
2. For the pdf in question 1, find the lower and upper quartiles.
3. $f(x)=kx^2$ for $0\le x\le 2$, and $0$ otherwise. Find $k$.
4. For the pdf in question 3, find the lower quartile.
5. $f(x)=0.4x$ for $0\le x\le 1$ and $f(x)=0.4$ for $1<x\le 3$, and $0$ otherwise. Find the median.
6. For the pdf in question 5, find the upper quartile.
7. $f(x)=\frac34(1-x^2)$ for $-1\le x\le 1$, and $0$ otherwise. State the median and explain your answer without integrating.
8. For the pdf in question 7, the lower quartile is $-0.347$ to 3 d.p. Find the interquartile range.

```youtube
id: UxpPrh-Dmm0
title: Median and Quartiles of a continuous random variable. Example | ExamSolutions
channel: ExamSolutions
```

```youtube
id: p7N3huX5nfU
title: Finding the Median in a pdf : S2 Edexcel January 2013 Q7(d) : ExamSolutions Statistics Revision
channel: ExamSolutions
```

## Self-check answers

1. $F(x)=\frac{x^2}{16}$; $\frac{m^2}{16}=\frac12$ gives $m^2=8$, so $m=\sqrt8=2\sqrt2\approx 2.83$. (M1, M1, A1)
2. $Q_1^2=4$ gives $Q_1=2$; $Q_3^2=12$ gives $Q_3=2\sqrt3\approx 3.46$. (M1, A1, M1, A1)
3. $\int_0^2 kx^2\,dx = \frac{8k}{3}=1$, so $k=\frac38$. (M1, A1)
4. $F(x)=\frac{x^3}{8}$; $\frac{Q_1^3}{8}=\frac14$ gives $Q_1^3=2$, so $Q_1=\sqrt[3]{2}\approx 1.26$. (M1, M1, A1)
5. $F(x)=0.2x^2$ on $[0,1]$ with $F(1)=0.2$; for $1\le x\le 3$, $F(x)=0.4x-0.2$. Setting $0.4m-0.2=0.5$ gives $m=1.75$. (M1, M1, M1, A1)
6. $0.4Q_3-0.2=0.75$ gives $Q_3=2.375$. (M1, A1)
7. The median is $0$. The density is symmetric about $x=0$ (it depends on $x^2$), so the area to the left of $0$ equals the area to the right, each $0.5$. (B1, B1)
8. By symmetry $Q_3=+0.347$, so IQR $=0.347-(-0.347)=0.694$. (M1, A1)
