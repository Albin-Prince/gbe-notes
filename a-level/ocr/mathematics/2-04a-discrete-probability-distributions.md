**Specification:** OCR A Level Mathematics A H240 — 2.04a Discrete probability distributions (Statistical distributions).

## What you need to know

**Analogy:** a bakery sells between 0 and 4 trays of rolls each day. A probability distribution is a list that shares out 100% of the chance between the possible daily totals: "0 trays: 10%, 1 tray: 30%, ...". Every possible total gets a share, and the shares must add up to 100%.

### 1. Random variables

A **random variable** is a number whose value is decided by chance, so it does not have one fixed value. We use a capital letter for it, such as $X$.

- A **discrete** random variable takes separate values that can be listed, usually counts: the number of heads in 10 spins is $0,1,2,\dots,10$.
- A **continuous** random variable takes any value in a range, usually a measurement: the mass of a parcel in grams is $2.47$, $2.4701$, and so on.

This note is only about discrete random variables.

### 2. What a discrete probability distribution is

A **discrete probability distribution** gives the probability $P(X=x)$ of each value $x$ that $X$ can take. It can be written as a table or as a formula.

Every discrete probability distribution must satisfy two conditions:

1. $0\le P(X=x)\le 1$ for every value of $x$ (a probability is never negative or more than 1).
2. $\displaystyle\sum P(X=x)=1$ over all values of $x$ (the total probability must be 1, or 100%).

### 3. Probabilities of events

An **event** is a set of values. Its probability is the sum of the probabilities of those values:

$$P(X\in A)=\sum_{x\in A} P(X=x).$$

Two useful rearrangements:

- $P(X\ge 3)=P(X=3)+P(X=4)+\cdots=P(X\ge 3)$ from the table, or $P(X\ge 3)=1-P(X\le 2)$ to avoid adding many terms.
- $P(X\le a)=1-P(X\ge a+1)$.

### 4. The cumulative distribution function

The **cumulative distribution function** is $F(x)=P(X\le x)$. It adds up all the probabilities up to and including $x$. It never decreases, starts at 0 before the first value, and ends at 1. For a discrete variable the graph is a set of steps; for example $F(x)=0$ for $x<0$, $F(1)=P(X=1)$ for $1\le x<2$, and so on.

### 5. The mean (expectation) of $X$

The **expected value** or **mean** of a discrete random variable is

$$\mu=E(X)=\sum_x x\,P(X=x).$$

Each value is multiplied by its probability and the results are added. It is a long-run average: if you repeat the random process very many times, the average of the values tends to $E(X)$. It is not usually a value you can actually get: the expected score on a die is $3.5$, but no face shows $3.5$.

For a function $g$ of $X$,

$$E(g(X))=\sum_x g(x)\,P(X=x).$$

In particular $E(X^2)=\sum x^2P(X=x)$ is the average of the squared values. The rules $E(aX+b)=aE(X)+b$ follow from the formula.

### 6. The variance and standard deviation

The **variance** of a discrete random variable is

$$\sigma^2=\operatorname{Var}(X)=E\left((X-\mu)^2\right)=\sum_x x^2P(X=x)-\mu^2.$$

The second form, $E(X^2)-[E(X)]^2$, is usually quicker: square the values, average those squares, then subtract the square of the mean. The **standard deviation** is $\sigma=\sqrt{\operatorname{Var}(X)}$, in the same units as $X$.

For a change of scale and shift, $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$: adding $b$ moves the spread and changes nothing; multiplying by $a$ multiplies every gap by $a$, so variances multiply by $a^2$.

### 7. Finding an unknown constant

When a distribution is given by a formula with an unknown constant, use condition 2, $\sum P(X=x)=1$, to find it. Then check that every probability is between 0 and 1.

## Key terms

| Term | Meaning |
|---|---|
| Random variable | A number whose value is decided by chance; written $X$. |
| Discrete random variable | A random variable that takes separate, listable values (usually counts). |
| Probability distribution | The table or formula giving $P(X=x)$ for every value of $X$. |
| Event | A set of values of $X$; its probability is the sum of their probabilities. |
| Cumulative distribution function | $F(x)=P(X\le x)$, the total probability up to and including $x$. |
| Expected value (mean) | $E(X)=\sum xP(X=x)$, the long-run average value. |
| Variance | $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$, the average squared distance from the mean. |
| Standard deviation | $\sigma=\sqrt{\operatorname{Var}(X)}$, the spread in the same units as $X$. |
| Parameter | A number that fixes the distribution, e.g. $n$ and $p$ for a binomial. |
| Discrete uniform distribution | Every allowed value has the same probability, e.g. a fair die. |

## Worked examples

### Example 1 — checking a formula and finding mean and variance

$X$ has $P(X=x)=0.05x(x+1)$ for $x=1,2,3$. Show that this is a valid distribution, and find $E(X)$ and $\operatorname{Var}(X)$.

1. Substitute each value: $P(X=1)=0.05(1)(2)=0.1$; $P(X=2)=0.05(2)(3)=0.3$; $P(X=3)=0.05(3)(4)=0.6$. (M1)
2. Check: each probability is between 0 and 1, and $0.1+0.3+0.6=1$. Valid. (A1)
3. $E(X)=1(0.1)+2(0.3)+3(0.6)=0.1+0.6+1.8=2.5$. (M1 A1)
4. $E(X^2)=1^2(0.1)+2^2(0.3)+3^2(0.6)=0.1+1.2+5.4=6.7$. (M1)
5. $\operatorname{Var}(X)=6.7-2.5^2=6.7-6.25=0.45$, so $\sigma=\sqrt{0.45}\approx0.671$ (3 s.f.). (A1)

### Example 2 — finding an unknown constant and an event probability

$P(X=x)=kx$ for $x=1,2,3,4$. Find $k$, then find $P(X\ge 3)$.

1. The probabilities must sum to 1: $k(1)+k(2)+k(3)+k(4)=10k=1$. (M1)
2. So $k=0.1$. (A1)
3. $P(X\ge 3)=P(X=3)+P(X=4)=0.3+0.4=0.7$. (A1)
4. Check every probability: $0.1,0.2,0.3,0.4$ are all between 0 and 1. Valid.

### Example 3 — linear function of $X$

$X$ has the distribution below. Find $E(2X-3)$ and $\operatorname{Var}(2X-3)$.

| $x$ | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| $P(X=x)$ | 0.2 | 0.3 | 0.4 | 0.1 |

1. $E(X)=0(0.2)+1(0.3)+2(0.4)+3(0.1)=0+0.3+0.8+0.3=1.4$. (M1)
2. $E(X^2)=0(0.2)+1(0.3)+4(0.4)+9(0.1)=0.3+1.6+0.9=2.8$. (M1)
3. $\operatorname{Var}(X)=2.8-1.4^2=2.8-1.96=0.84$. (A1)
4. $E(2X-3)=2E(X)-3=2(1.4)-3=-0.2$. (A1)
5. $\operatorname{Var}(2X-3)=2^2\operatorname{Var}(X)=4(0.84)=3.36$, so the standard deviation is $\sqrt{3.36}\approx1.83$. (A1)

### Example 4 — using the distribution in context

The number $X$ of people arriving at a small shop in a minute has the distribution below. Find $P(X\ge 2)$ and $E(X)$, and interpret the mean in context.

| $x$ | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| $P(X=x)$ | 0.15 | 0.35 | 0.30 | 0.20 |

1. $P(X\ge 2)=P(X=2)+P(X=3)=0.30+0.20=0.50$, or $1-P(X\le 1)=1-0.50=0.50$. (M1 A1)
2. $E(X)=0(0.15)+1(0.35)+2(0.30)+3(0.20)=0+0.35+0.60+0.60=1.55$. (M1 A1)
3. In context: over many minutes, the average number of arrivals per minute is 1.55. (E1)

## Exam technique and mark-scheme wording

- **Always write the formula before substituting**: "$\operatorname{Var}(X)=E(X^2)-[E(X)]^2$" earns the method mark, then the numbers earn the accuracy mark.
- "Show that the distribution is valid" needs both conditions: each probability is between 0 and 1 (and usually a list), and the probabilities sum to 1. "All probabilities are positive and sum to 1" is enough.
- For "find the value of $k$", the mark is for using $\sum P(X=x)=1$ explicitly, e.g. "$10k=1$", not just for the value of $k$.
- When a question says "interpret", give a sentence in context, e.g. "in the long run the average number of ... per ... is ...". An answer that only gives a number earns no interpretation mark.
- State exact answers for variance and mean, then round only at the end. Keep at least 4 significant figures in working.
- If you are asked for the standard deviation, you must take the square root of the variance. Give units if the variable has units.

## Common examiner mistakes

- **Squaring after subtracting in the variance:** $\operatorname{Var}=E(X^2)-[E(X)]^2$, not $E(X^2)-E(X)$ or $[E(X^2)-E(X)]^2$.
- **Forgetting to subtract $[E(X)]^2$:** $E(X^2)$ alone is not the variance.
- **Ignoring the "sum to 1" check:** answers for $k$ from a partly listed table must still make every probability lie between 0 and 1.
- **Treating the mean as a possible value:** $E(X)$ is a long-run average and need not be one of the listed values.
- **For a function of $X$, using $E(2X-3)=2X-3$ or replacing $X$ by $E(X)$ inside a square:** use $E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$.
- **Forgetting the square root:** $\operatorname{Var}$ is in squared units; the standard deviation is the square root.
- **Wrong tail for "at least":** $P(X\ge k)$ includes $k$. Use a clearly written list or $1-P(X\le k-1)$.

## Self-check quiz

1. State the two conditions that every discrete probability distribution must satisfy.
2. $P(X=x)=k(x+1)$ for $x=0,1,2,3$. Find $k$.
3. $X$ has $P(X=1)=0.2$, $P(X=2)=0.5$, $P(X=3)=0.3$. Find $E(X)$ and $\operatorname{Var}(X)$.
4. Using the distribution in question 3, find $E(4-2X)$ and $\operatorname{Var}(4-2X)$.
5. $X$ has $P(X=0)=0.1$, $P(X=1)=0.4$, $P(X=2)=0.3$, $P(X=3)=0.2$. Find $P(X\ge 2)$ and $F(1)$.
6. $X$ takes values 1 to 4 with equal probability. Find $E(X)$ and $E(X^2)$.
7. Explain why the mean of a discrete random variable need not be a value the variable can take.
8. The number of goals $G$ in a match has mean 1.6 and variance 1.2. Find the mean and variance of $2G+1$.

```youtube
id: w4NP8zAVR_0
title: Discrete Random Variables - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. Every probability is between 0 and 1 inclusive, and the probabilities of all values sum to 1.
2. $k(1+2+3+4)=10k=1$, so $k=0.1$. Probabilities are $0.1,0.2,0.3,0.4$: all valid.
3. $E(X)=1(0.2)+2(0.5)+3(0.3)=0.2+1.0+0.9=2.1$; $E(X^2)=0.2+4(0.5)+9(0.3)=0.2+2.0+2.7=4.9$; $\operatorname{Var}(X)=4.9-2.1^2=4.9-4.41=0.49$ ($\sigma=0.7$).
4. $E(4-2X)=4-2(2.1)=-0.2$; $\operatorname{Var}(4-2X)=(-2)^2(0.49)=1.96$ ($\sigma=1.4$).
5. $P(X\ge 2)=0.3+0.2=0.5$; $F(1)=P(X\le 1)=0.1+0.4=0.5$.
6. $E(X)=\frac14(1+2+3+4)=2.5$; $E(X^2)=\frac14(1+4+9+16)=7.5$.
7. It is a long-run average (a weighted mean), not an outcome: a fair die has $E(X)=3.5$, which is not on any face.
8. $E(2G+1)=2(1.6)+1=4.2$; $\operatorname{Var}(2G+1)=4(1.2)=4.8$.
