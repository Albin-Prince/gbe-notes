**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD2.

## What you need to know

For a continuous random variable $X$ with probability density function $f(x)$, the probability that one observation lies in an interval is the area under the graph of $f$ over that interval. This note teaches how to set up and evaluate those integrals for every kind of interval, and how to use the cumulative distribution function $F(x)$ to do the same job faster.

**Analogy:** think of a row of tiles along a wall. The tiles between two marks have an area that is the width times the average height. The probability of an observation falling between two values is the same idea: measure the area of the strip under $f(x)$ between the two values.

### 1. The basic formula

For an interval $(a,b)$:
$$P(a<X<b)=\int_a^b f(x)\,dx.$$

Read the limits carefully: the lower value of the interval is the **lower limit** of the integral, and the higher value is the **upper limit**. Because the variable is continuous, $P(a<X<b)=P(a\le X\le b)=P(a<X\le b)$: adding or removing the end values changes nothing, because each endpoint has probability zero.

### 2. Intervals that run past the support

The pdf is defined to be $0$ outside the support. If an interval reaches beyond the support, integrate only the part where $f(x)$ is not zero.

1. Write the support, for example $0\le x\le 6$.
2. Take the **overlap** of the interval with the support.
3. If the overlap is empty, the probability is $0$.
4. If the interval covers the whole support, the probability is $1$.

For example, with support $0\le x\le 6$: $P(-2<X<2)=\int_0^2 f(x)\,dx$ and $P(7<X<9)=0$.

### 3. Upper and lower tails from the complement

The total probability is 1, so:
$$P(X>c)=1-P(X\le c)=1-F(c), \qquad P(X<c)=F(c).$$

When the question asks for $P(X\ge c)$ or $P(X>c)$, integrating from $c$ to the top of the support gives the same answer. Decide which route is shorter: an integral of one piece, or $1$ minus an integral.

### 4. Using the cdf

The cumulative distribution function is $F(x)=P(X\le x)=\int_{-\infty}^{x} f(t)\,dt$. Then for any $a<b$:
$$P(a<X<b)=F(b)-F(a).$$

This is quicker than integrating when $F(x)$ is already known or was found in an earlier part. On a piecewise cdf, use the formula that applies to each endpoint, and remember $F(x)=0$ below the support and $F(x)=1$ above it.

### 5. Piecewise densities

If $f$ has different expressions on different pieces of the support, split the interval at the join and add the areas:

1. Mark where the integrand changes its formula, and where the interval ends.
2. Integrate each piece over the part of the interval that lies inside it.
3. Add the results.
4. Keep working in exact fractions where possible, and round only at the end.

### 6. Method summary

1. Identify the support and sketch $f$ if it is simple.
2. Trim the interval to the support.
3. If using $f$: write the integral (split if needed) and evaluate.
4. If using $F$: evaluate $F(b)-F(a)$ with the right piece of $F$ at each end.
5. Check that the answer lies between $0$ and $1$.

## Key terms

| Term | Meaning |
| --- | --- |
| Interval probability | $P(a<X<b)=\int_a^b f(x)\,dx$, the area under the density from $a$ to $b$ |
| Support | The values where $f(x)>0$; outside it the density is 0 |
| Overlap | The part of the interval that lies inside the support; only this part is integrated |
| Endpoint rule | $P(X=c)=0$ for a continuous variable, so strict and non-strict intervals have equal probability |
| Lower tail | $P(X<c)=F(c)$ |
| Upper tail | $P(X>c)=1-F(c)$ |
| Cumulative distribution function | $F(x)=P(X\le x)$, the area from the far left up to $x$ |
| Interval from the cdf | $P(a<X<b)=F(b)-F(a)$ |
| Piecewise density | A density given by different formulas on different intervals |
| Complement rule | $P(A')=1-P(A)$, used for tails and for intervals outside the support |
| Impossible interval | An interval that does not overlap the support has probability 0 |
| Certain interval | An interval that contains the whole support has probability 1 |

## Worked examples

### Example 1: uniform density on an interval (3 marks)

$X$ has pdf $f(x)=\frac16$ for $0\le x\le 6$, and $0$ otherwise. Find $P(2<X<5)$ and $P(X>4.5)$.

1. $P(2<X<5)=\int_2^5 \frac16\,dx = \frac{5-2}{6}$ (M1).
2. $=\frac36=\frac12$ (A1).
3. $P(X>4.5)=\int_{4.5}^6 \frac16\,dx = \frac{1.5}{6}=\frac14$, or $1-F(4.5)=1-\frac{4.5}{6}=\frac14$ (A1).

### Example 2: using the pdf and its cdf (4 marks)

For $f(x)=\frac{x}{18}$ on $0\le x\le 6$ (and $0$ otherwise), with $F(x)=\frac{x^2}{36}$ on that interval, find $P(2<X<4)$ and $P(X\ge 5)$.

1. $P(2<X<4)=\int_2^4 \frac{x}{18}\,dx = \left[\frac{x^2}{36}\right]_2^4$ (M1).
2. $=\frac{16-4}{36}=\frac{12}{36}=\frac13$ (A1).
3. $P(X\ge 5)=1-F(5)$, since $P(X=5)=0$ (M1).
4. $=1-\frac{25}{36}=\frac{11}{36}\approx 0.306$ (A1).

### Example 3: a piecewise density over an interval crossing the join (5 marks)

$X$ has pdf $f(x)=0.4x$ for $0\le x\le 1$ and $f(x)=0.4$ for $1<x\le 3$, with $f(x)=0$ otherwise. Find $P(0.5<X<2)$ and $P(X>2.5)$.

1. The interval crosses the join at $x=1$, so split: $P(0.5<X<2)=\int_{0.5}^1 0.4x\,dx + \int_1^2 0.4\,dx$ (M1).
2. First piece: $0.2\left[x^2\right]_{0.5}^1 = 0.2(1-0.25)=0.15$ (M1).
3. Second piece: $0.4(2-1)=0.4$, so the total is $0.15+0.4=0.55$ (A1).
4. $P(X>2.5)=\int_{2.5}^3 0.4\,dx = 0.4\times 0.5$ (M1).
5. $=0.2$ (A1).

### Example 4: reading probabilities from a piecewise cdf (4 marks)

The cdf of $X$ is $F(x)=0$ for $x<1$, $F(x)=\frac{(x-1)^2}{4}$ for $1\le x\le 3$, and $F(x)=1$ for $x>3$. Find $P(2<X<2.5)$ and $P(X<0.5)$.

1. Both $2$ and $2.5$ lie in $1\le x\le 3$, so use $F(x)=\frac{(x-1)^2}{4}$.
2. $P(2<X<2.5)=F(2.5)-F(2)=\frac{(1.5)^2-(1)^2}{4}$ (M1).
3. $=\frac{2.25-1}{4}=\frac{1.25}{4}=0.3125=\frac{5}{16}$ (A1).
4. $x=0.5$ lies below the support, where $F(x)=0$, so $P(X<0.5)=F(0.5)$ (M1).
5. $=0$ (A1).

## Exam technique and mark-scheme wording

- Always write the integral with the correct limits before evaluating. The method mark is for a correct integral with the interval's limits; the accuracy mark is for the value.
- If the interval goes outside the support, write why the limits change, for example "the support is $0\le x\le 6$, so $P(-2<X<2)=\int_0^2 f(x)\,dx$". This earns the reasoning mark.
- "Hence find" means use the previous part, usually the cdf: write $F(b)-F(a)$.
- For tails, either integrate from $c$ to the top of the support or write $1-F(c)$. Both are accepted; $P(X\ge c)=P(X>c)$ for continuous $X$ should be stated if the question uses $\ge$.
- Answers between 0 and 1: any answer outside $[0,1]$ signals an error. Check it at once.
- Leave answers as exact fractions unless asked otherwise; 3 significant figures are accepted. Do not round intermediate values too early.
- For a piecewise density, show the split explicitly and write both integrals.

## Common examiner mistakes

1. **Wrong limits** — integrating from $0$ to $b$ when the interval is $(a,b)$ with $a\ne 0$.
2. **Integrating the density outside the support** — the density is $0$ there, so take only the overlap.
3. **Forgetting to split a piecewise density** — integrate each piece over the part of the interval inside it and add.
4. **Writing $P(X=a)$ with the density value** — for a continuous variable $P(X=a)=0$; use areas.
5. **Using $F(b)-F(a)$ with the wrong piece of the cdf** — choose the formula for each endpoint separately.
6. **Forgetting $1-$ for a tail** — $P(X>c)=1-F(c)$, not $F(c)$.
7. **Rounding $F$ at the start** — keep exact fractions in the intermediate steps and round the final answer only.
8. **Reporting a negative probability** — a negative answer means the limits or the sign of the antiderivative is wrong.

## Self-check quiz

1. $f(x)=\frac{1}{10}$ for $0\le x\le 10$, and $0$ otherwise. Find $P(3<X<7)$ and $P(X>8)$.
2. $f(x)=\frac{x}{8}$ for $0\le x\le 4$, and $0$ otherwise. Find $P(1<X<2)$.
3. For the pdf in question 2, find $P(X<3)$.
4. $f(x)=0.4x$ for $0\le x\le 1$ and $f(x)=0.4$ for $1<x\le 3$, and $0$ otherwise. Find $P(1.5<X<2.5)$.
5. For the pdf in question 4, find $P(X<0.5)$.
6. $F(x)=\frac{x^2}{25}$ for $0\le x\le 5$, with $F(x)=0$ for $x<0$ and $F(x)=1$ for $x>5$. Find $P(2<X<4)$.
7. $F(x)=0$ for $x<2$, $F(x)=\frac{(x-2)^2}{9}$ for $2\le x\le 5$, and $F(x)=1$ for $x>5$. Find $P(3<X<4)$ and $P(X>5.5)$.
8. Explain why $P(3<X<7)=P(3\le X\le 7)$ for a continuous random variable $X$.

```youtube
id: YJWctcCJk8A
title: Probability from a pdf (example to try) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $P(3<X<7)=\frac{7-3}{10}=\frac{4}{10}=0.4$; $P(X>8)=\frac{10-8}{10}=0.2$. (M1, A1, M1, A1)
2. $\int_1^2 \frac{x}{8}\,dx = \left[\frac{x^2}{16}\right]_1^2 = \frac{4-1}{16} = \frac{3}{16} = 0.1875$. (M1, A1)
3. $P(X<3)=\left[\frac{x^2}{16}\right]_0^3 = \frac{9}{16} = 0.5625$. (M1, A1)
4. On $1.5<x<2.5$ the density is $0.4$ throughout (the interval lies inside $1<x\le 3$), so $P=0.4\times 1 = 0.4$. (M1, A1)
5. The interval $0\le x<0.5$ lies in the piece $f(x)=0.4x$, so $\int_0^{0.5} 0.4x\,dx = 0.2(0.25)=0.05$. (M1, A1)
6. $P(2<X<4)=F(4)-F(2)=\frac{16-4}{25}=\frac{12}{25}=0.48$. (M1, A1)
7. $P(3<X<4)=\frac{(4-2)^2-(3-2)^2}{9}=\frac{4-1}{9}=\frac13$; $P(X>5.5)=1-F(5.5)=1-1=0$ since $F(x)=1$ for $x>5$. (M1, A1, B1)
8. For a continuous variable each single value has probability zero: $P(X=3)=P(X=7)=0$. So adding or removing the endpoints changes nothing: $P(3\le X\le 7)=P(3<X<7)+P(X=3)+P(X=7)=P(3<X<7)$. (B1, B1)
