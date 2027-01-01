**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SB3.

## What you need to know

A Poisson random variable $X\sim\mathrm{Po}(\lambda)$ counts how many events happen in a fixed interval of time, length, area or volume. The single number $\lambda$ (the mean number of events in that interval) controls the whole distribution. This note shows that the mean and variance of $X$ are both $\lambda$, so the standard deviation is $\sqrt{\lambda}$.

**Analogy:** a Poisson count is like raindrops landing on one paving slab in a shower. The average number hitting the slab is $\lambda$. A shower that is steady and random gives drops spread out evenly, so the typical up-and-down scatter (the variance) equals the average count $\lambda$. A shower with sudden bursts scatters much more, and the Poisson model no longer fits.

### 1. What mean and variance mean for a discrete random variable

For a discrete random variable $X$ that takes values $r=0,1,2,\ldots$ with probabilities $P(X=r)$:

$$E(X)=\sum r\,P(X=r),\qquad \operatorname{Var}(X)=E(X^2)-\big(E(X)\big)^2.$$

$E(X)$ is the long-run average value (the mean). $\operatorname{Var}(X)$ measures the spread of the values about the mean, and the standard deviation is $\sigma=\sqrt{\operatorname{Var}(X)}$.

### 2. The Poisson probability formula

$$P(X=r)=e^{-\lambda}\frac{\lambda^{r}}{r!},\qquad r=0,1,2,\ldots$$

The formula is given in the formulae booklet. Two consequences you use all the time: $P(X=0)=e^{-\lambda}$ and $P(X\ge r)=1-P(X\le r-1)$.

### 3. Derivation that $E(X)=\lambda$

1. Write $E(X)=\sum_{r=0}^{\infty} r\,e^{-\lambda}\dfrac{\lambda^r}{r!}$. The $r=0$ term is $0$, so start at $r=1$.
2. Since $r/r!=1/(r-1)!$, take out $\lambda e^{-\lambda}$:
$$E(X)=\lambda e^{-\lambda}\sum_{r=1}^{\infty}\frac{\lambda^{r-1}}{(r-1)!}.$$
3. Put $s=r-1$. The sum is $\sum_{s=0}^{\infty}\dfrac{\lambda^s}{s!}=e^{\lambda}$ (the series for $e^\lambda$).
4. So $E(X)=\lambda e^{-\lambda}e^{\lambda}=\lambda$.

### 4. Derivation that $\operatorname{Var}(X)=\lambda$

1. First find $E\big(X(X-1)\big)=\sum_{r=2}^{\infty} r(r-1)e^{-\lambda}\dfrac{\lambda^r}{r!}$.
2. Since $r(r-1)/r!=1/(r-2)!$, take out $\lambda^2e^{-\lambda}$:
$$E\big(X(X-1)\big)=\lambda^2e^{-\lambda}\sum_{r=2}^{\infty}\frac{\lambda^{r-2}}{(r-2)!}=\lambda^2e^{-\lambda}e^{\lambda}=\lambda^2.$$
3. Now $E(X^2)=E\big(X(X-1)\big)+E(X)=\lambda^2+\lambda$.
4. So $\operatorname{Var}(X)=E(X^2)-\big(E(X)\big)^2=(\lambda^2+\lambda)-\lambda^2=\lambda$.

Therefore, for $X\sim\mathrm{Po}(\lambda)$:

$$E(X)=\lambda,\qquad \operatorname{Var}(X)=\lambda,\qquad \sigma=\sqrt{\lambda}.$$

### 5. What the result tells you in practice

- **Mean equals variance.** The Poisson is the only standard model with this property, so it is a quick test of fit. If a long run of counts in equal intervals has sample mean close to sample variance, a Poisson model is plausible.
- **Variance much larger than the mean (overdispersion)** means the events are clustered or the rate changes. A Poisson model is then not suitable.
- **Variance much smaller than the mean** means the events come more regularly than at random. A Poisson model is again doubtful.
- **Scaling.** If events occur at a rate $\rho$ per unit, then in an interval of size $t$ the count is $\mathrm{Po}(\rho t)$. Mean and variance are both $\rho t$. Always convert the rate to the interval being counted before quoting a mean.
- **Units.** The variance is measured in squared units of the count, so the standard deviation is in counts, the same unit as the mean.

## Key terms

| Term | Meaning |
| --- | --- |
| Poisson distribution | Model for the number of events in a fixed interval: $P(X=r)=e^{-\lambda}\lambda^r/r!$ |
| Parameter $\lambda$ | The mean number of events in the chosen interval |
| $E(X)$ | Expectation or mean: the long-run average count |
| $\operatorname{Var}(X)$ | Variance: average squared deviation from the mean |
| Standard deviation $\sigma$ | Square root of the variance, in the same units as the count |
| $E(X^2)$ | Second moment, used in $\operatorname{Var}(X)=E(X^2)-(E(X))^2$ |
| $E(X(X-1))$ | Factorial moment used in the derivation of the variance |
| Rate $\rho$ | Mean events per unit time, length, area or volume |
| Scaled parameter $\rho t$ | Mean for an interval of size $t$ when the rate is $\rho$ per unit |
| Overdispersion | Sample variance much larger than the sample mean |
| Underdispersion | Sample variance much smaller than the sample mean |
| Distributional fit | Checking whether a proposed model agrees with observed data |

## Worked examples

### Example 1: mean, variance and a probability for $X\sim\mathrm{Po}(2.5)$ (5 marks)

$X$ is the number of faults on a 10 m cable, with $X\sim\mathrm{Po}(2.5)$. Find the mean, the variance and the standard deviation of $X$, and find $P(X\le 2)$.

1. Mean $=\lambda=2.5$ (B1).
2. Variance $=\lambda=2.5$, so the standard deviation is $\sqrt{2.5}=1.58$ to 3 s.f. (M1, A1).
3. $P(X\le2)=P(0)+P(1)+P(2)=e^{-2.5}\left(1+2.5+\dfrac{2.5^2}{2}\right)$ (M1).
4. $=e^{-2.5}(1+2.5+3.125)=6.625e^{-2.5}=0.54381\ldots=0.544$ to 3 s.f. (A1).

### Example 2: finding $\lambda$ from the probability of no events (4 marks)

For $X\sim\mathrm{Po}(\lambda)$, $P(X=0)=0.2$. Find $\lambda$ and the standard deviation of $X$.

1. $P(X=0)=e^{-\lambda}=0.2$ (B1).
2. Take logs: $-\lambda=\ln 0.2$, so $\lambda=-\ln 0.2=1.6094\ldots$ (M1).
3. Mean $=$ variance $=1.609$ to 4 s.f.; standard deviation $=\sqrt{1.6094}=1.269=1.27$ to 3 s.f. (A1, A1).

### Example 3: scaling the rate and using $E(X^2)$ (5 marks)

Blemishes occur on a sheet of glass at a Poisson rate of 1.5 per square metre. Let $X$ be the number of blemishes on a 2 m$^2$ sheet. Find the mean and variance of $X$, the value of $E(X^2)$, and $P(X=0)$.

1. For area $t=2$, $\lambda=1.5\times2=3$, so $X\sim\mathrm{Po}(3)$ (M1).
2. Mean $=3$ and variance $=3$ (B1).
3. $E(X^2)=\operatorname{Var}(X)+\big(E(X)\big)^2=3+3^2=12$ (M1, A1).
4. $P(X=0)=e^{-3}=0.0498$ to 3 s.f. (A1).

### Example 4: judging whether a Poisson model is suitable (5 marks)

A factory records the number of machine breakdowns in each of 50 one-hour periods. The sample mean is 2.4 and the sample variance is 4.9. Comment on whether a Poisson model is suitable for the breakdown count per hour.

1. For a Poisson model, the mean and variance should both equal $\lambda$, so the sample mean and sample variance should be close (B1).
2. Here the variance (4.9) is about twice the mean (2.4), so the counts are overdispersed (M1).
3. This means the breakdowns are clustered or the rate is not constant within hours, which breaks the Poisson conditions (M1, A1).
4. Conclusion: a Poisson model is not suitable without modification, such as allowing a varying rate or using a different model (B1).

## Exam technique and mark-scheme wording

- Quote the result "$E(X)=\operatorname{Var}(X)=\lambda$" directly: it earns the mark for stating mean and variance. Give the standard deviation as $\sqrt{\lambda}$ and round only at the end.
- When asked to "define" or "state", write the value, not just $\lambda$: "the mean is 2.5 and the variance is 2.5".
- For a scaling question, show the multiplication: "$\lambda=1.5\times2=3$". A mark for the scaled parameter is often separate from the final probability mark.
- For "derive" or "show that" $E(X)=\lambda$, the mark scheme looks for the split $r/r!=1/(r-1)!$ and the recognition of the series for $e^{\lambda}$. An answer that quotes the result without working earns little.
- For "comment" questions on a fitted model, compare the sample variance with the sample mean explicitly ("variance 4.9 is greater than the mean 2.4") before naming overdispersion and the effect on the model.
- Probabilities must be given to 3 significant figures unless the question says otherwise. Exact forms such as $e^{-3}$ may earn full marks where the question says "exact".
- AO2 and AO3 marks come from the interpretation in context ("the breakdowns are clustered"), not from the arithmetic alone.

## Common examiner mistakes

1. Writing the variance as $\sqrt{\lambda}$ instead of $\lambda$. Correct: $\operatorname{Var}(X)=\lambda$ and $\sigma=\sqrt{\lambda}$.
2. Using the rate per hour without scaling when the interval is 20 minutes. Correct: multiply the rate by the interval length.
3. Computing $E(X^2)=\lambda^2$ only. Correct: $E(X^2)=\lambda^2+\lambda$.
4. Taking $\lambda$ as negative from $P(X=0)=e^{-\lambda}$. Correct: $\lambda=-\ln P(X=0)>0$.
5. Quoting a probability when a sample mean and variance are asked for. Read the demand: "state the mean and variance" wants numbers, not a distribution.
6. Comparing standard deviation with the mean when judging a model. Compare the variance with the mean.
7. Rounding $\lambda$ before squaring or taking the root. Keep full accuracy until the final answer.
8. Concluding "Poisson is not suitable" from a small difference. Sample mean and variance only approximate $\lambda$; say they are "consistent with" or "close", not "equal".

## Self-check quiz

1. $X\sim\mathrm{Po}(0.8)$. State the mean, the variance and the standard deviation of $X$.
2. $X\sim\mathrm{Po}(3)$. Find $E(X^2)$.
3. For $X\sim\mathrm{Po}(\lambda)$, $P(X=0)=0.25$. Find $\lambda$, the mean and the standard deviation.
4. Defects occur at a Poisson rate of 4 per cubic metre. Find the mean and variance of the number of defects in 0.25 m$^3$.
5. $X\sim\mathrm{Po}(\lambda)$ has standard deviation 1.5. Find $\lambda$ and the mean.
6. True or false: for a Poisson random variable the mean and the variance are equal. Explain briefly.
7. $X\sim\mathrm{Po}(2)$. Find $\operatorname{Var}(2X)$.
8. A sample of counts in equal intervals has mean 1.8 and variance 6.1. What does this suggest about the Poisson model, and why?

```youtube
id: IrlyHyKgbSI
title: OCR MEI Statistics Minor J: Poisson Distribution: 02 EXTENSION Deriving E(X)
channel: TLMaths
```

```youtube
id: jZxDEMaze1A
title: OCR MEI Statistics Minor J: Poisson Distribution: 03 EXTENSION Deriving Var(X)
channel: TLMaths
```

## Self-check answers

1. Mean $=0.8$; variance $=0.8$; standard deviation $=\sqrt{0.8}=0.894$ (3 s.f.). (B1, B1, M1A1)
2. $E(X^2)=\operatorname{Var}(X)+(E(X))^2=3+9=12$. (M1 for $E(X^2)=\lambda^2+\lambda$, A1)
3. $e^{-\lambda}=0.25$, so $\lambda=-\ln0.25=1.386$ (4 s.f.). Mean $=1.386$; standard deviation $=\sqrt{1.386}=1.18$ (3 s.f.). (M1 log, A1, A1)
4. $\lambda=4\times0.25=1$. Mean $=1$, variance $=1$. (M1 scaling, A1)
5. Variance $=\sigma^2=1.5^2=2.25$, so $\lambda=2.25$ and the mean is 2.25. (M1, A1)
6. True. For $X\sim\mathrm{Po}(\lambda)$, $E(X)=\lambda$ and $\operatorname{Var}(X)=\lambda$; the variance equals the mean $\lambda$. (B1, E1)
7. $\operatorname{Var}(2X)=4\operatorname{Var}(X)=4\times2=8$. (M1 for scaling by $2^2$, A1)
8. The variance (6.1) is much larger than the mean (1.8), so the counts are overdispersed. The events are clustered or the rate is not constant, so a Poisson model is not suitable. (B1 comparison, M1 overdispersion, A1 conclusion)
