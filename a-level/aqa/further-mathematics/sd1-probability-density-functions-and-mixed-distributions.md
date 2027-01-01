**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD1.

## What you need to know

In A-level Mathematics a random variable was usually **discrete**: it took separate values such as $0,1,2,3$ with a probability for each. Many measurements are not like that. A mass, a time or a length can take any value in an interval, so its possible values cannot be listed. For these **continuous random variables** probability is described by a **probability density function** (pdf), written $f(x)$.

**Analogy:** a pdf is like the thickness of a rod along its length. The rod has no weight at one exact point; what has weight is a section of rod between two marks. In the same way, the probability for a continuous variable is the area under the graph of $f(x)$ between two marks, not the height at a single point.

### 1. The two conditions for a pdf

A function $f(x)$ is a probability density function for a continuous random variable $X$ when:

1. $f(x) \ge 0$ for every $x$ in the range of $X$ (a density cannot be negative).
2. $\int_{-\infty}^{\infty} f(x)\,dx = 1$ (the total probability is 1, so the total area under the graph is 1).

The set of $x$ for which $f(x)>0$ is called the **support**. Outside the support, $f(x)=0$, so integrals outside the support contribute nothing.

### 2. Probabilities are areas

For any interval $(a,b)$:
$$P(a < X < b) = \int_a^b f(x)\,dx.$$

For a continuous variable, the probability of one exact value is zero:
$$P(X = c) = \int_c^c f(x)\,dx = 0.$$

So $P(a<X<b)$, $P(a\le X\le b)$ and $P(a\le X<b)$ are all the same. Because probabilities are areas, they also satisfy $P(X<a)+P(X>a)=1$.

### 3. Finding an unknown constant

Exam questions often give $f(x) = k g(x)$ on an interval and ask for $k$. Use condition 2:

1. Write down the support and split the integral if $f$ has more than one piece.
2. Integrate $f(x)$ over the whole support.
3. Set the result equal to $1$ and solve for $k$.
4. Check the sign: $k$ must make $f(x)\ge 0$ on the support.

For example, if $f(x)=\frac12 x$ for $0\le x\le 2$ and $0$ otherwise, then $\int_0^2 \frac12 x\,dx = \left[\frac{x^2}{4}\right]_0^2 = 1$, so this really is a pdf.

### 4. From $f(x)$ to the cumulative distribution function

The **cumulative distribution function** (cdf) is $F(x)=P(X\le x)$:
$$F(x) = \int_{-\infty}^{x} f(t)\,dt.$$

So $F(x)=0$ to the left of the support, $F(x)$ rises from $0$ to $1$ across the support, and $F(x)=1$ to the right of the support. Where $F$ is differentiable, $f(x) = F'(x)$: the density is the gradient of the cdf. Probabilities between two values are found from the cdf by subtraction:
$$P(a<X<b)=F(b)-F(a).$$

### 5. Mixed distributions

A **mixed distribution** has both a discrete part and a continuous part. A machine may fail at switch-on with probability $0.25$ (then $X=0$ exactly), and otherwise give a continuous measurement. For a mixed variable:

1. A single point can have non-zero probability: $P(X=c)$ is the **point mass** at $c$, read directly from the question.
2. On the continuous part, probabilities are areas under the density.
3. The total is $1$: the sum of all point masses plus the integral of the density equals $1$.
4. For an interval, add the point masses that lie inside it to the integral of the density over the continuous part:
$$P(X\le t) = \sum_{x_i \le t} p_i + \int_{\text{continuous part up to } t} f(x)\,dx.$$

## Key terms

| Term | Meaning |
| --- | --- |
| Continuous random variable | A variable that can take any value in an interval, so single values have probability 0 |
| Probability density function (pdf) | A function $f(x)\ge 0$ whose area over an interval gives the probability for that interval |
| Support | The set of values where $f(x)>0$; outside it $f(x)=0$ |
| Total probability condition | $\int_{-\infty}^{\infty} f(x)\,dx = 1$ |
| $P(a<X<b)$ | The area under $f$ from $a$ to $b$, equal to $\int_a^b f(x)\,dx$ |
| $P(X=c)$ | Zero for a continuous variable; a point mass for a discrete part of a mixed variable |
| Cumulative distribution function (cdf) | $F(x)=P(X\le x)=\int_{-\infty}^{x} f(t)\,dt$ |
| Derivative link | $f(x)=F'(x)$ where $F$ is differentiable |
| Unknown constant $k$ | Found by integrating over the support and setting the result equal to 1 |
| Mixed distribution | A distribution with point masses at some values and a density on other intervals |
| Point mass | A value $c$ with $P(X=c)=p>0$ in the discrete part of a mixed distribution |
| Piecewise density | A pdf defined by different expressions on different parts of the support |

## Worked examples

### Example 1: finding $k$ and an upper-tail probability (4 marks)

A continuous random variable $X$ has pdf $f(x)=kx^2$ for $0\le x\le 3$, and $f(x)=0$ otherwise. Find $k$ and $P(X>2)$.

1. Integrate over the support and set equal to 1: $\int_0^3 kx^2\,dx = k\left[\frac{x^3}{3}\right]_0^3 = 9k$ (M1).
2. So $9k=1$ and $k=\frac19$ (A1).
3. Because $k>0$, $f(x)\ge 0$ on $0\le x\le 3$, so this is a valid pdf.
4. $P(X>2)=\int_2^3 \frac{x^2}{9}\,dx = \left[\frac{x^3}{27}\right]_2^3$ (M1).
5. $=\frac{27-8}{27}=\frac{19}{27}\approx 0.704$ (A1).

### Example 2: deriving the cdf from the pdf (4 marks)

For $f(x)=\frac{x}{18}$ on $0\le x\le 6$ (and $0$ otherwise), find $F(x)$ and hence $P(X\le 4)$.

1. For $x<0$, $F(x)=0$; for $x>6$, $F(x)=1$.
2. For $0\le x\le 6$: $F(x)=\int_0^x \frac{t}{18}\,dt = \left[\frac{t^2}{36}\right]_0^x$ (M1).
3. So $F(x)=\frac{x^2}{36}$ on $0\le x\le 6$ (A1).
4. Check: $F(6)=\frac{36}{36}=1$ (B1).
5. $P(X\le 4)=F(4)=\frac{16}{36}=\frac49\approx 0.444$ (A1).

### Example 3: a piecewise density (5 marks)

The pdf of $X$ is $f(x)=kx$ for $0\le x\le 1$ and $f(x)=k$ for $1<x\le 3$, with $f(x)=0$ otherwise. Find $k$ and $P(0.5<X<2)$.

1. Total area: $\int_0^1 kx\,dx + \int_1^3 k\,dx = \frac{k}{2} + 2k = \frac{5k}{2}$ (M1).
2. Set $\frac{5k}{2}=1$, giving $k=\frac25=0.4$ (A1).
3. Split the probability at $x=1$: $P(0.5<X<2)=\int_{0.5}^1 0.4x\,dx + \int_1^2 0.4\,dx$ (M1).
4. $\int_{0.5}^1 0.4x\,dx = 0.2\left[x^2\right]_{0.5}^1 = 0.2(1-0.25)=0.15$ and $\int_1^2 0.4\,dx = 0.4$ (M1).
5. Total $0.15+0.4=0.55$ (A1).

### Example 4: a mixed distribution (4 marks)

A random variable $X$ has $P(X=0)=0.25$. On $(0,2]$ the variable is continuous with density $f(x)=cx$, and $f(x)=0$ elsewhere. Find $c$, then $P(0<X<1)$ and $P(X\le 1)$.

1. Point mass plus density total 1: $0.25 + \int_0^2 cx\,dx = 0.25 + 2c$ (M1).
2. So $2c=0.75$ and $c=0.375=\frac38$ (A1).
3. $P(0<X<1)=\int_0^1 \frac38 x\,dx = \frac38\times\frac12=\frac{3}{16}=0.1875$ (M1).
4. Add the point mass: $P(X\le 1)=0.25+0.1875=0.4375$ (A1).

## Exam technique and mark-scheme wording

- To show a function is a pdf, write two facts: "$f(x)\ge 0$ on the given interval" and "$\int f(x)\,dx = 1$ over the support". Give the integration explicitly; a jump straight to 1 earns no method mark.
- For "find $k$", the method mark is for setting the integral equal to 1. Show the limits from the support. Allow correct fractions or decimals; do not round $k$ too early.
- For "find the cdf $F(x)$", give the three pieces ($0$, the formula, $1$) with the range attached to each. The piecewise definition is part of the answer. A1 depends on correct limits and the constant of integration.
- "Hence find $P(\dots)$" means use your cdf: write $F(b)-F(a)$ or the integral, then the value. An exact value or 3 significant figures is accepted unless the question asks otherwise.
- For mixed distributions, show the discrete sum and the integral as separate terms. Writing only the integral, or only the sum, loses marks. A point mass inside the interval must be added even if the interval is written with strict inequalities.
- Calculator use: numerical integration on a calculator can check an area, but the method marks need the algebraic integral shown.

## Common examiner mistakes

1. **Integrating over the wrong limits** — use the support of $X$, not $0$ to $\infty$, for example $\int_0^3$ for $f(x)=kx^2$ on $0\le x\le 3$.
2. **Forgetting the non-negativity condition** — when asked to verify a pdf, say $f(x)\ge 0$ as well as showing the integral is 1.
3. **Treating the density as a probability** — $P(X=0.5)=0$ for a continuous variable; $f(0.5)$ is a density, not a probability.
4. **Ignoring the point mass in a mixed variable** — $P(X\le 1)$ must include $P(X=0)$ when $0\le 1$.
5. **Dropping the zero part of a piecewise density** — integrate each non-zero piece and add the areas.
6. **Writing $F(x)=0$ for all $x$ below the support and forgetting $F(x)=1$ above it** — state all three parts.
7. **Using $F(x)=1$ at the lower limit** — the cdf starts at 0 and ends at 1; check both ends.

## Self-check quiz

1. $f(x)=kx$ for $0\le x\le 4$, and $0$ otherwise. Find $k$.
2. For the pdf in question 1, find $P(1<X<3)$.
3. $f(x)=k(1-x)$ for $0\le x\le 1$, and $0$ otherwise. Find $k$ and $F(x)$ on $0\le x\le 1$.
4. For the pdf in question 3, find $P(X>0.5)$.
5. $f(x)=k$ for $0\le x\le 1$ and $f(x)=kx$ for $1<x\le 3$, and $0$ otherwise. Find $k$.
6. For the pdf in question 5, find $P(X>2)$.
7. A mixed variable has $P(X=-1)=0.1$, $P(X=0)=0.2$, and density $f(x)=cx$ on $(0,1]$. Find $c$.
8. For the variable in question 7, find $P(X\le 0.5)$. Explain why $P(X=0.5)=0$ but $P(X=0)>0$.

```youtube
id: flNS7ubhgTU
title: Probability Density Functions (pdf) | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\int_0^4 kx\,dx = 8k = 1$, so $k=\frac18$. (M1, A1)
2. $\int_1^3 \frac{x}{8}\,dx = \left[\frac{x^2}{16}\right]_1^3 = \frac{9-1}{16} = \frac12$. (M1, A1)
3. $\int_0^1 k(1-x)\,dx = \frac{k}{2} = 1$, so $k=2$. Then $F(x)=\int_0^x 2(1-t)\,dt = 2x-x^2$. (M1, A1, A1)
4. $P(X>0.5)=1-F(0.5)=1-(1-0.25)=0.25$, or $\int_{0.5}^1 2(1-x)\,dx = \left[2x-x^2\right]_{0.5}^1 = 1-0.75=0.25$. (M1, A1)
5. Area $= k\times 1 + \int_1^3 kx\,dx = k + \frac{k}{2}(9-1) = 5k$, so $k=\frac15$. (M1, M1, A1)
6. $P(X>2)=\int_2^3 \frac{x}{5}\,dx = \frac{9-4}{10} = \frac12$. (M1, A1)
7. $0.1+0.2+\int_0^1 cx\,dx = 0.3+\frac c2 = 1$, so $c=1.4$. (M1, A1)
8. $P(0<X\le 0.5)=\int_0^{0.5} 1.4x\,dx = 0.7(0.25)=0.175$, so $P(X\le 0.5)=0.1+0.2+0.175=0.475$. (M1, A1). $X=0.5$ lies in the continuous part, so $P(X=0.5)=0$; $X=0$ is a point mass, so $P(X=0)=0.2>0$. (B1, B1)
