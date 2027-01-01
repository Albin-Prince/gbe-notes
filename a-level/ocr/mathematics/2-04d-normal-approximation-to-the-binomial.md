**Specification:** OCR A Level Mathematics A H240 — 2.04d Normal approximation to the binomial (Statistical distributions).

## What you need to know

**Analogy:** a binomial with many trials and a middling $p$ looks, in a bar chart, like a smooth bell: each bar is one count, but the outline of all the bars is nearly a normal curve with the same centre and spread.

### 1. Why the approximation works

For $X\sim B(n,p)$ the mean is $\mu=np$ and the variance is $\sigma^2=np(1-p)$. When $n$ is large and $p$ is not close to 0 or 1, the bar chart of the binomial probabilities is roughly symmetric and bell-shaped, so a normal distribution with the same mean and variance can be used as a model:

$$X\sim B(n,p)\quad\text{is modelled by}\quad Y\sim N\!\left(np,\;np(1-p)\right).$$

The normal has two parameters computed directly from the binomial:

- mean $\mu=np$,
- variance $\sigma^2=np(1-p)$, so standard deviation $\sigma=\sqrt{np(1-p)}$.

### 2. When the approximation is reasonable

Use the standard check:

$$\text{both } np>5 \text{ and } n(1-p)>5.$$

If either is at most 5, the binomial is too skewed or too small for a symmetric bell to fit; the normal model should not be used. The closer $p$ is to $0.5$ and the larger $n$, the more symmetric the binomial is.

### 3. Continuity correction (understanding)

A binomial is discrete and a normal is continuous. To approximate $P(X\ge k)$ we include the whole bar for $k$, from $k-0.5$ upwards, and to approximate $P(X\le k)$ we go up to $k+0.5$:

$$P(X\le k)\approx P(Y<k+0.5),\qquad P(X\ge k)\approx P(Y>k-0.5).$$

For example, for $k=25$, use 25.5 in the $X\le k$ case. Because the counts have width 1, the boundary sits 0.5 below or above the integer.

**Note for OCR H240:** the specification treats the normal approximation as a model whose parameters and conditions you should know and comment on; it does **not** require you to calculate binomial probabilities using the approximation (explicit calculations with the approximation are excluded). The steps above are included so you understand the model; exam questions focus on stating the approximating distribution, checking $np$ and $n(1-p)$, and commenting on whether the approximation is suitable.

### 4. What exam questions ask

1. State the approximating normal distribution $N(\mu,\sigma^2)$ with $\mu=np$ and $\sigma^2=np(1-p)$.
2. Check the conditions $np>5$ and $n(1-p)>5$ and say whether the approximation is reasonable.
3. Compare the binomial's bar chart with a normal curve, or comment on symmetry, spread and centre.
4. Explain why the approximation improves as $n$ increases or as $p$ approaches $0.5$.

## Key terms

| Term | Meaning |
|---|---|
| Binomial distribution | $B(n,p)$: counts successes in $n$ independent trials with success probability $p$. |
| Normal distribution | $N(\mu,\sigma^2)$: continuous bell-shaped model with mean $\mu$ and variance $\sigma^2$. |
| Normal approximation | Using a normal with the same mean and variance to model a binomial. |
| $\mu=np$ | Mean of the binomial, used as the mean of the normal model. |
| $\sigma^2=np(1-p)$ | Variance of the binomial, used as the variance of the normal model. |
| Condition $np>5$, $n(1-p)>5$ | Requirement for the approximation to be reasonable. |
| Continuity correction | Shifting an integer count boundary by 0.5 before using a continuous model. |
| Skewed | Not symmetric: one tail is much longer than the other. |
| Parameter | A number that fixes the distribution ($n,p$ for binomial; $\mu,\sigma^2$ for normal). |
| Model | A simplified description of a random situation with stated assumptions. |

## Worked examples

### Example 1 — stating the approximating distribution

$X\sim B(200,0.4)$. Write down a normal distribution that approximates $X$ and check that the approximation is reasonable.

1. Mean: $\mu=np=200(0.4)=80$. (M1)
2. Variance: $\sigma^2=np(1-p)=200(0.4)(0.6)=48$. (M1 A1)
3. So $X$ is approximately $N(80,48)$, with standard deviation $\sqrt{48}\approx6.93$. (A1)
4. Conditions: $np=80>5$ and $n(1-p)=120>5$, so the approximation is reasonable. (B1)

### Example 2 — another parameter set

$Y\sim B(60,0.3)$. Find the mean and variance of the approximating normal distribution and check the conditions.

1. $\mu=60(0.3)=18$. (M1)
2. $\sigma^2=60(0.3)(0.7)=12.6$, so $\sigma=\sqrt{12.6}\approx3.55$. (M1 A1)
3. $Y\approx N(18,12.6)$. (A1)
4. $np=18>5$ and $n(1-p)=42>5$, so the approximation is reasonable. (B1)

### Example 3 — when the approximation fails

$X\sim B(10,0.2)$. Explain why a normal approximation is not suitable.

1. $\mu=10(0.2)=2$ and $\sigma^2=10(0.2)(0.8)=1.6$. (B1)
2. $np=2\le5$, so the condition fails. (B1)
3. The distribution is skewed, not symmetric: $P(X=0)=0.8^{10}\approx0.107$ while $P(X=5)\approx0.026$, so a normal model would fit badly. (B1)
4. Also $X$ can only take values $0$ to $10$, so a normal model allows impossible negative values. (B1)

### Example 4 — using the approximating model with a continuity correction

$X\sim B(200,0.4)$ is modelled by $Y\sim N(80,48)$. Estimate $P(X\ge 90)$ using the model, and explain the continuity correction.

1. "At least 90" includes 90, so the boundary is $89.5$: $P(X\ge 90)\approx P(Y>89.5)$. (B1)
2. Standardise: $z=\frac{89.5-80}{\sqrt{48}}=\frac{9.5}{6.928}=1.371$. (M1)
3. $P(Y>89.5)=1-P(Z<1.371)\approx1-0.9148=0.0852$. (M1 A1)
4. The continuity correction replaces the bar for 90 by everything from 89.5 upwards, because the normal model is continuous and has no separate bars. (E1)

## Exam technique and mark-scheme wording

- **Write the boxed result clearly**: "$X$ is approximately $N(80,48)$" or "$X\approx N(80,48)$" with the variance (48), not the standard deviation (6.93). If you give the standard deviation, label it: $N(80,6.93^2)$.
- **State both conditions**: say "$np=80>5$ and $n(1-p)=120>5$, so the approximation is reasonable". A bare "$n$ is large" earns no mark.
- **Never write the binomial's parameters as the normal's**: the normal -parameters are the mean $np$ and the variance $np(1-p)$ together with the standard deviation $\sigma$.
- **"Comment on the suitability of the approximation"** expects the conditions and, where relevant, a reason about skew or symmetry.
- **For a continuity correction**, write down the adjusted boundary and say why: "use 89.5 because $X$ is discrete and $Y$ is continuous".

## Common examiner mistakes

- **Giving $N(80,6.93)$ instead of $N(80,48)$:** the second parameter of a normal distribution is the variance, so if you write the standard deviation you must square it in the notation: $N(80,6.93^2)$.
- **Using $np(1-p)$ as the standard deviation:** take the square root for $\sigma$ when you need to standardise.
- **Forgetting the conditions:** the approximation must be checked with $np>5$ and $n(1-p)>5$; "large $n$" alone is not enough.
- **Leaving out the continuity correction:** for $P(X\ge k)$ use $k-0.5$, for $P(X\le k)$ use $k+0.5$; the wrong side shifts the answer in the wrong direction.
- **Approximating when the binomial is small or skewed:** e.g. $B(10,0.2)$ has $np=2$, so a normal model does not fit.
- **Thinking the approximation is exact:** it is a model, and it is only accurate when $n$ is large and $p$ is close to 0.5.
- **Mixing up the two parameters in a sentence:** write "mean 80, variance 48" in words as well as "$N(80,48)$" when the question asks you to state them.

## Self-check quiz

1. Write down the mean and variance of a binomial $B(n,p)$ and the normal distribution that approximates it.
2. $X\sim B(200,0.4)$. Write down the approximating normal distribution and check the conditions.
3. $Y\sim B(60,0.3)$. State the mean and variance of the approximating normal distribution.
4. Explain why $B(10,0.2)$ should not be approximated by a normal distribution.
5. State the continuity correction for approximating $P(X\le 25)$ and for $P(X\ge 25)$ when $X$ is binomial.
6. $X\sim B(200,0.4)$ is approximated by $Y\sim N(80,48)$. Estimate $P(X\ge 90)$.
7. The normal approximation to a binomial improves as $p$ moves closer to which value, and why?
8. Put the distributions $B(10,0.3)$, $B(100,0.5)$ and $B(50,0.48)$ in order of how well a normal model fits, with a reason.

```youtube
id: nKqYdpAlGS4
title: Using the Normal Distribution to approximate the Binomial Distribution
channel: Maths Genie
```

## Self-check answers

1. Mean $np$, variance $np(1-p)$; the approximating normal is $N(np,np(1-p))$.
2. $\mu=80$, $\sigma^2=48$: $X\approx N(80,48)$; $np=80>5$ and $n(1-p)=120>5$, so the approximation is reasonable.
3. $\mu=60(0.3)=18$; $\sigma^2=60(0.3)(0.7)=12.6$.
4. $np=10(0.2)=2\le5$, so the condition fails; the distribution is skewed and $X$ is bounded below at 0.
5. $P(X\le 25)\approx P(Y\le 25.5)$; $P(X\ge 25)\approx P(Y\ge 24.5)$.
6. $z=\frac{89.5-80}{\sqrt{48}}=1.371$; $P(Y>89.5)=1-0.9148=0.0852$ (about 0.085).
7. $p=0.5$: the binomial is symmetric there and is more bell-shaped for every $n$, so a symmetric normal curve fits better.
8. $B(100,0.5)$ best (large $n$, $p=0.5$), then $B(50,0.48)$ (large $n$ but $np=24$, $n(1-p)=26$, still both above 5), then $B(10,0.3)$ (small $n$, $np=3$).
