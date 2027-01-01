**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA3.

## What you need to know

A **discrete random variable** (DRV) $X$ takes values $x$ with probabilities $P(X=x)$ that add to 1. This note is about its **average and spread**: the expectation (mean), the variance and standard deviation, plus the mode and median. Start from zero: an average is a single number that describes the centre; a spread measures how far the values are from that centre.

**Analogy:** the expectation is the balance point of the probability weights on a see-saw. The variance is the average squared distance of the weights from that balance point, and the standard deviation turns that back into the units of $X$.

### 1. Expectation: the mean of a DRV

The **expectation** or **expected value** of $X$ is
$$E(X)=\mu=\sum x\,P(X=x).$$
It is the long-run average value of $X$ if the experiment is repeated many times. Steps:

1. Write a table with columns $x$ and $P(X=x)$.
2. Multiply each $x$ by its probability.
3. Add the products. Add a units line: if $X$ is in cm, $E(X)$ is in cm.

$E(X)$ need not be a value that $X$ can take. For a fair die, $E(X)=3.5$, which is never rolled.

### 2. Variance and standard deviation

The **variance** is the average squared deviation from the mean:
$$\operatorname{Var}(X)=\sigma^2=E\left[(X-\mu)^2\right]=\sum (x-\mu)^2P(X=x).$$
A quicker form, used in exams, is
$$\operatorname{Var}(X)=E(X^2)-\left[E(X)\right]^2,\qquad E(X^2)=\sum x^2P(X=x).$$
The **standard deviation** is $\sigma=\sqrt{\operatorname{Var}(X)}$ and has the same units as $X$.

Numbered method for variance:

1. Complete the table with columns $x$, $P(X=x)$, $xP(X=x)$ and $x^2P(X=x)$.
2. Total the $xP$ column: that is $E(X)$.
3. Total the $x^2P$ column: that is $E(X^2)$.
4. Compute $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$. Square $E(X)$ using the unrounded value.
5. Take the square root for $\sigma$. A variance is never negative; a negative result means an arithmetic slip.

### 3. Mode and median of a DRV

- The **mode** is the value with the largest probability.
- The **median** is the smallest value $m$ with $P(X\le m)\ge\frac12$: add probabilities from the smallest value upwards until the total reaches at least 0.5.

The mode and median are values of $X$; they are not averages in the weighted sense and have no units change.

### 4. Comparing distributions

When comparing two DRVs, compare both mean and spread, in the units of the problem:

- A larger $E(X)$ means a larger typical value.
- A larger $\sigma$ (or variance) means values are more spread out about the mean.
- Say which is more consistent: the smaller standard deviation.

### 5. Using the table to find a missing probability

If the table has an unknown $p$, find it first from $\sum P(X=x)=1$, then compute the mean and variance.

For example, if $x=1,2,3$ has probabilities $0.2$, $p$, $0.4$, then $p=0.4$, $E(X)=0.2+0.8+1.2=2.2$, $E(X^2)=0.2+1.6+3.6=5.4$ and $\operatorname{Var}(X)=5.4-4.84=0.56$.

### 6. Interpretation in context

Always write a sentence for the mean: "the expected claim is £100 per customer" means the average claim per customer in the long run. For the standard deviation: "typical deviations from the mean are about £173".

## Key terms

| Term | Meaning |
| --- | --- |
| Expectation $E(X)$ | The mean $\sum xP(X=x)$; the long-run average |
| $\mu$ | Symbol for $E(X)$ |
| $E(X^2)$ | $\sum x^2P(X=x)$, the mean of the squares |
| Variance $\operatorname{Var}(X)$ | $E(X^2)-[E(X)]^2$, the mean squared deviation |
| $\sigma^2$ | Symbol for the variance |
| Standard deviation $\sigma$ | $\sqrt{\operatorname{Var}(X)}$, in the units of $X$ |
| Mode | Value with the largest probability |
| Median | Smallest value $m$ with $P(X\le m)\ge\frac12$ |
| Consistency | Smaller spread (smaller $\sigma$) means more consistent values |
| Units of $E(X)$ | Same units as $X$ |
| Units of $\operatorname{Var}(X)$ | Squared units of $X$ |
| Units of $\sigma$ | Same units as $X$ |

## Worked examples

### Example 1: mean, variance and standard deviation from a table (5 marks)

The DRV $X$ has the distribution below. Find $E(X)$, $\operatorname{Var}(X)$ and $\sigma$.

| $x$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| $P(X=x)$ | 0.2 | 0.5 | 0.3 |

1. $E(X)=0(0.2)+1(0.5)+2(0.3)=0+0.5+0.6=1.1$. (M1, A1)
2. $E(X^2)=0^2(0.2)+1^2(0.5)+2^2(0.3)=0+0.5+1.2=1.7$. (M1)
3. $\operatorname{Var}(X)=1.7-1.1^2=1.7-1.21=0.49$. (M1, A1)
4. $\sigma=\sqrt{0.49}=0.7$.

### Example 2: interpretation with units (5 marks)

A holiday insurance claim $C$ (in £) has $P(C=0)=0.6$, $P(C=100)=0.25$, $P(C=500)=0.15$. Find the expected claim and the standard deviation, and interpret them.

1. $E(C)=0(0.6)+100(0.25)+500(0.15)=0+25+75=100$. (M1, A1)
2. $E(C^2)=0+100^2(0.25)+500^2(0.15)=2500+37\,500=40\,000$. (M1)
3. $\operatorname{Var}(C)=40\,000-100^2=30\,000$, so $\sigma=\sqrt{30\,000}\approx173.2$. (M1, A1)
4. The mean claim is £100 per policy; a typical claim differs from £100 by about £173. (E1)

### Example 3: missing probability then spread (5 marks)

The DRV $X$ takes values 1, 2, 3 with probabilities $0.2$, $p$ and $0.4$. Find $p$, $E(X)$ and $\operatorname{Var}(X)$.

1. $0.2+p+0.4=1$, so $p=0.4$. (B1)
2. $E(X)=1(0.2)+2(0.4)+3(0.4)=0.2+0.8+1.2=2.2$. (M1, A1)
3. $E(X^2)=1(0.2)+4(0.4)+9(0.4)=0.2+1.6+3.6=5.4$. (M1)
4. $\operatorname{Var}(X)=5.4-2.2^2=5.4-4.84=0.56$. (A1)

### Example 4: comparing two games (4 marks)

Game A pays $X$ with $E(X)=2$, $\sigma_X=1.5$. Game B pays $Y$ with $E(Y)=2$, $\sigma_Y=0.8$. Which game is more consistent, and does either have the larger average payout?

1. Both have the same expected payout, $E(X)=E(Y)=2$. (B1)
2. Game B has the smaller standard deviation, $0.8<1.5$. (B1)
3. So B is more consistent: its payouts vary less about the mean. (E1)
4. Neither has the larger average payout: the means are equal. (A1)

## Exam technique and mark-scheme wording

- Show the sums: $E(X)=\sum xP(X=x)$ and $E(X^2)=\sum x^2P(X=x)$. The method mark is for the correct products and total, not just the final answer.
- Use $E(X^2)-[E(X)]^2$, not $[E(X^2)]$. Write the bracket clearly.
- Square the unrounded $E(X)$: keep it exact (fraction) or in full.
- State the standard deviation as $\sigma=\sqrt{\operatorname{Var}(X)}$ if the question asks for it; a variance answer when $\sigma$ was asked scores no final mark.
- Interpretation marks need context: "on average", "in the long run", the object and the unit (£, cm, minutes).
- "Compare" answers need both a mean statement and a spread statement.
- Mark-scheme wording: "M1 for $\sum x^2p$", "A1 for awrt 0.7" (anything that rounds to 0.7), "B1 for units or context".
- If a table has an unknown probability, find it first and label it (B1). Do not carry it as a letter into the sums.

## Common examiner mistakes

1. Using $\operatorname{Var}(X)=E(X^2)-E(X)^2$ but forgetting the square: $E(X^2)-E(X)$ is wrong.
2. Taking the square root at the wrong stage: $\sigma$ is the square root of the variance, not the variance.
3. Getting a negative variance and not spotting the arithmetic error: variance cannot be negative.
4. Giving the mode or median in place of the mean when asked for $E(X)$.
5. Forgetting units or context in an interpretation: "mean 100" earns less than "mean claim £100".
6. Leaving a missing probability as $p$ instead of finding it from the total of 1.
7. Comparing two distributions using only the means.
8. Rounding $E(X)$ before squaring it, for example squaring 1.1 to 2 decimals early and losing the A1.

## Self-check quiz

1. The DRV $X$ has $P(X=0)=0.1$, $P(X=1)=0.6$, $P(X=2)=0.3$. Find $E(X)$.
2. For the same $X$, find $E(X^2)$ and $\operatorname{Var}(X)$.
3. For the same $X$, find $\sigma$ to 3 significant figures.
4. The DRV $Y$ takes values 2 and 5 with probabilities 0.4 and 0.6. Find $E(Y)$ and $\operatorname{Var}(Y)$.
5. A DRV $W$ takes values 1, 3, 4 with probabilities $0.3$, $p$, $0.2$. Find $p$ and $E(W)$.
6. For $W$ in question 5, find $\operatorname{Var}(W)$.
7. The DRV $T$ has probabilities 0.25, 0.25, 0.5 at $t=1,2,3$. Find the mode and the median of $T$.
8. Distribution $A$ has mean 12 and standard deviation 3; distribution $B$ has mean 15 and standard deviation 3. Which has the larger typical value, and which is more consistent?

```youtube
id: 9Q1V9kZrlsE
title: Discrete Random Variables   The Expected Value of X and VarX
channel: Maths Genie
```

## Self-check answers

1. $E(X)=0(0.1)+1(0.6)+2(0.3)=0+0.6+0.6=1.2$. (M1, A1)
2. $E(X^2)=0+1(0.6)+4(0.3)=0.6+1.2=1.8$. $\operatorname{Var}(X)=1.8-1.2^2=1.8-1.44=0.36$. (M1, M1, A1)
3. $\sigma=\sqrt{0.36}=0.6$ (exactly 0.6, which is 0.600 to 3 s.f.). (A1)
4. $E(Y)=2(0.4)+5(0.6)=0.8+3=3.8$. $E(Y^2)=4(0.4)+25(0.6)=1.6+15=16.6$; $\operatorname{Var}(Y)=16.6-3.8^2=16.6-14.44=2.16$. (M1A1, M1, A1)
5. $0.3+p+0.2=1$, so $p=0.5$. $E(W)=1(0.3)+3(0.5)+4(0.2)=0.3+1.5+0.8=2.6$. (B1, M1, A1)
6. $E(W^2)=1(0.3)+9(0.5)+16(0.2)=0.3+4.5+3.2=8.0$; $\operatorname{Var}(W)=8.0-2.6^2=8.0-6.76=1.24$. (M1, M1, A1)
7. Mode 3 (probability 0.5). Running totals: $P(T\le1)=0.25<0.5$; $P(T\le2)=0.5\ge0.5$, so the median is 2. (B1, A1)
8. $B$ has the larger typical value (mean 15 > 12). Both have the same standard deviation, so they are equally consistent. (A1, A1)
