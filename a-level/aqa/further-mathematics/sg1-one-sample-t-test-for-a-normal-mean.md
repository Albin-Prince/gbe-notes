**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SG1.

## What you need to know

A one-sample $t$-test checks a claim about the mean $\mu$ of a normal population. You use it when you have one random sample, you do not know the population standard deviation $\sigma$, and you must estimate it from the sample.

**Analogy:** you want the average weight of potatoes in a large sack, so you weigh a small handful. The average of the handful is your best guess. With only a few potatoes the guess is rough, so you must allow a wide margin for error. The $t$-test does this: it measures how far the sample mean is from the claimed mean in units of that margin.

### 1. What you need from A-level Maths

1. Sample mean: $\bar x=\frac{1}{n}\sum x$, the best single estimate of $\mu$.
2. Sample variance with divisor $n-1$:
$$s^2=\frac{1}{n-1}\sum (x-\bar x)^2=\frac{\sum x^2-\frac{(\sum x)^2}{n}}{n-1}.$$
This is the unbiased estimator of $\sigma^2$, often called the sample standard deviation measured by $s$. Some calculators label it $s_{n-1}$ or $\sigma_{n-1}$.
3. Standard error: $\frac{s}{\sqrt n}$. It estimates how much $\bar x$ varies from sample to sample.
4. If $\sigma$ were known, the standardised distance would be $\frac{\bar x-\mu}{\sigma/\sqrt n}\sim N(0,1)$.

### 2. Why the $t$-distribution is needed

When $\sigma$ is unknown, we replace it by its estimate $s$ from the same sample. This adds extra uncertainty, because $s$ itself varies from sample to sample. So the ratio
$$t=\frac{\bar x-\mu}{s/\sqrt n}$$
does not follow a normal distribution. It follows a **$t$-distribution** with $\nu=n-1$ degrees of freedom, written $t_\nu$.

The $t$-distribution is bell-shaped and symmetric about $0$, but its tails are heavier than the normal curve. It depends on one number, the degrees of freedom $\nu=n-1$. As $\nu$ grows, the curve comes closer to $N(0,1)$; for large samples the critical values are almost the same as $z$ values.

### 3. The hypotheses

- $H_0$: $\mu=\mu_0$, where $\mu_0$ is the claimed value.
- $H_1$: one of
  - $\mu>\mu_0$ (upper tail: testing for an increase),
  - $\mu<\mu_0$ (lower tail: testing for a decrease),
  - $\mu\ne\mu_0$ (two-tailed: testing for any change).

Write the hypotheses in words using the context as well, for example "$H_0$: the mean fill is 500 g".

### 4. The method

1. Write $H_0$ and $H_1$ in terms of $\mu$, with the context.
2. State the significance level $\alpha$ (usually 5 % or 1 %) and whether the test is one-tailed or two-tailed.
3. Calculate $\bar x$ and $s$ from the data (or use the values given).
4. Calculate the test statistic $t=\frac{\bar x-\mu_0}{s/\sqrt n}$.
5. Find the degrees of freedom $\nu=n-1$ and the critical value from the $t$-tables:
   - two-tailed: compare $\lvert t\rvert$ with $t_{\alpha/2,\,\nu}$, the value with tail area $\alpha/2$ in one tail;
   - upper tail: compare $t$ with $t_{\alpha,\,\nu}$ (reject for large positive $t$);
   - lower tail: compare $t$ with $-t_{\alpha,\,\nu}$ (reject for large negative $t$).
6. **p-value method (equivalent):** the $p$-value is the probability, under $H_0$, of a value at least as extreme as the one observed. Reject $H_0$ if $p\le\alpha$.
7. Decide and write the conclusion in context. Never write "accept $H_0$". Say "do not reject $H_0$; there is insufficient evidence that ...".

### 5. Assumptions

- The sample is random, and the observations are independent.
- The population is normally distributed. The $t$-test is exactly valid only for normal populations, because $\bar x$ must be normal for the ratio to have a $t$-distribution.
- The population standard deviation $\sigma$ is unknown and is estimated by $s$ with divisor $n-1$.

### 6. Link with a confidence interval

A two-tailed test of $H_0$: $\mu=\mu_0$ at level $\alpha$ rejects $H_0$ exactly when $\mu_0$ lies outside the $100(1-\alpha)\%$ confidence interval
$$\bar x\pm t_{\alpha/2,\,n-1}\frac{s}{\sqrt n}.$$
So the test and the interval give the same decision.

## Key terms

| Term | Meaning |
| --- | --- |
| One-sample $t$-test | A test of the mean $\mu$ of one normal population when $\sigma$ is unknown |
| Null hypothesis $H_0$ | $\mu=\mu_0$: the claimed value of the mean |
| Alternative hypothesis $H_1$ | $\mu>\mu_0$, $\mu<\mu_0$ or $\mu\ne\mu_0$ |
| Test statistic $t$ | $\frac{\bar x-\mu_0}{s/\sqrt n}$: distance of the sample mean from $\mu_0$ in standard errors |
| Sample standard deviation $s$ | $\sqrt{\frac{\sum(x-\bar x)^2}{n-1}}$, the estimate of $\sigma$ |
| Standard error | $\frac{s}{\sqrt n}$, the estimated standard deviation of $\bar x$ |
| Degrees of freedom $\nu$ | $n-1$, the single number that fixes the $t$-distribution |
| $t$-distribution | A symmetric bell-shaped distribution with heavier tails than $N(0,1)$ |
| Critical value | $t_{\alpha/2,\,\nu}$ or $t_{\alpha,\,\nu}$ from tables; the boundary of the critical region |
| Critical region | Values of $t$ for which $H_0$ is rejected |
| $p$-value | Probability, under $H_0$, of a result at least as extreme as the observed one |
| Significance level $\alpha$ | The maximal accepted probability of rejecting a true $H_0$ |
| Conclusion in context | A sentence about the mean in the problem, not just about $t$ |

## Worked examples

### Example 1: two-tailed test (5 marks)

A machine part has mean length claimed to be 50 mm. A random sample of 16 parts from a normal population gives $\bar x=52.0$ mm and $s=4.0$ mm. Test at the 5 % level whether the mean length differs from 50 mm.

1. $H_0$: $\mu=50$; $H_1$: $\mu\ne50$, where $\mu$ is the mean length in mm (B1).
2. Standard error $=\frac{4.0}{\sqrt{16}}=1.0$ (M1). Test statistic $t=\frac{52.0-50}{1.0}=2.0$ (A1).
3. Degrees of freedom $\nu=16-1=15$. Two-tailed 5 %, so compare $\lvert t\rvert$ with $t_{0.025,\,15}=2.131$ (M1).
4. $\lvert t\rvert=2.0<2.131$, so do not reject $H_0$ (A1).
5. At the 5 % level there is insufficient evidence that the mean length differs from 50 mm.

### Example 2: one-tailed test from raw data (7 marks)

A bag-filling machine should put a mean of 500 g in each bag. A random sample of 10 bags from a normal population gives:
$$498,\ 497,\ 496,\ 499,\ 495,\ 497,\ 498,\ 494,\ 497,\ 502.$$
Test at the 5 % level whether the mean fill has decreased.

1. $H_0$: $\mu=500$; $H_1$: $\mu<500$, where $\mu$ is the mean fill in grams (B1, B1 for the direction).
2. $\sum x=4973$, so $\bar x=497.3$. Also $\sum x^2=2473117$ (M1).
3. $s^2=\frac{2473117-\frac{4973^2}{10}}{9}=\frac{44.1}{9}=4.9$ (M1, A1). So $s=\sqrt{4.9}=2.2136$.
4. Standard error $=\frac{2.2136}{\sqrt{10}}=0.7$ exactly. So $t=\frac{497.3-500}{0.7}=-3.857$ (M1, A1).
5. Degrees of freedom $\nu=9$. Lower tail at 5 %: the critical value is $-t_{0.05,\,9}=-1.833$. Since $-3.857<-1.833$, reject $H_0$ (M1).
6. At the 5 % level there is sufficient evidence that the mean fill has decreased below 500 g (A1).

### Example 3: effect of the significance level (6 marks)

A random sample of 20 values from a normal population gives $\bar x=14.0$ and $s=1.8$. Test $H_0$: $\mu=15$ against $H_1$: $\mu\ne15$ at the 5 % level and at the 1 % level.

1. $H_0$: $\mu=15$; $H_1$: $\mu\ne15$ (B1).
2. Standard error $=\frac{1.8}{\sqrt{20}}=0.4025$ (M1). $t=\frac{14.0-15}{0.4025}=-2.485$ (A1).
3. Degrees of freedom $\nu=19$. At 5 % two-tailed, $t_{0.025,\,19}=2.093$; $\lvert t\rvert=2.485>2.093$, so reject $H_0$ (M1, A1).
4. At 1 % two-tailed, $t_{0.005,\,19}=2.861$; $\lvert t\rvert=2.485<2.861$, so do not reject $H_0$ (A1).
5. At the 5 % level there is sufficient evidence that the mean differs from 15; at the 1 % level there is insufficient evidence to say so.

### Example 4: upper-tail test (5 marks)

A company claims its bulbs last a mean of 30 hours. A random sample of 12 bulbs from a normal population gives $\bar x=31.4$ hours and $s=2.6$ hours. Test at the 5 % level whether the mean life is greater than 30 hours.

1. $H_0$: $\mu=30$; $H_1$: $\mu>30$ (B1).
2. Standard error $=\frac{2.6}{\sqrt{12}}=0.7506$. $t=\frac{31.4-30}{0.7506}=1.865$ (M1, A1).
3. Degrees of freedom $\nu=11$. Upper tail at 5 %: $t_{0.05,\,11}=1.796$ (M1).
4. $1.865>1.796$, so reject $H_0$ (A1).
5. At the 5 % level there is sufficient evidence that the mean life is greater than 30 hours.

## Exam technique and mark-scheme wording

- Write both hypotheses in terms of $\mu$: "$H_0$: $\mu=50$", and give the direction of $H_1$ in words: "$\mu<500$ (mean fill has decreased)". A one-tailed test with the wrong direction scores no marks.
- Do not write hypotheses about $\bar x$. The hypotheses are always about the population mean $\mu$.
- State the test statistic formula or the substitution: $\frac{52.0-50}{4.0/\sqrt{16}}$. The substitution earns the method mark.
- Use $s$ with divisor $n-1$. If you use the divisor $n$ value, the test statistic is wrong.
- Quote the comparison explicitly: "$t=2.0<2.131$, so do not reject $H_0$". A decision with no critical value or $p$-value loses the decision mark.
- Give the degrees of freedom: "$\nu=15$". Using the wrong row of the $t$-table loses the critical value mark.
- The final accuracy mark is for the **conclusion in context** with the significance level and the word "insufficient" when $H_0$ is not rejected.
- Never write "accept $H_0$". Use "do not reject $H_0$" and "there is insufficient evidence that ...".
- Do not use the normal $z$ value when $\sigma$ is unknown and $n$ is small. The $t$-table must be used.
- If the question says "from a normal population", quote this when you state the assumption. If the population is not normal, the $t$-test is not valid.

## Common examiner mistakes

1. Using the normal critical value $1.96$ instead of the $t$ critical value for a small sample. Correct: use the $t$-table with $n-1$ degrees of freedom.
2. Using the standard deviation of the sample with divisor $n$ instead of $n-1$. Correct: $s^2=\frac{\sum(x-\bar x)^2}{n-1}$.
3. Dividing by $s$ or by $\sqrt{n-1}$ instead of $\frac{s}{\sqrt n}$. Correct: the standard error is $\frac{s}{\sqrt n}$.
4. Putting $\bar x$ or $s$ in the hypotheses. Correct: $H_0$ and $H_1$ are statements about $\mu$.
5. For a lower-tail test, rejecting when $t$ is large and positive. Correct: reject when $t<-t_{\alpha,\,\nu}$, for example $t<-1.833$.
6. Comparing $t$ with the two-tailed value $t_{\alpha/2,\,\nu}$ in a one-tailed test. Correct: one-tailed uses the tail area $\alpha$ in one tail only.
7. Using the wrong degrees of freedom, such as $n$ instead of $n-1$. Correct: $\nu=n-1$.
8. Concluding "the mean is 50 mm" when $H_0$ is not rejected. Correct: "there is insufficient evidence that the mean differs from 50 mm".

## Self-check quiz

1. State the null and alternative hypotheses for testing whether the mean lifetime of a battery is less than 40 hours.
2. A sample of five values is $4,6,5,7,8$. Show that $\bar x=6$ and find $s$ using divisor $n-1$.
3. A random sample of 25 values from a normal population has $\bar x=48.2$ and $s=5.0$. Test $H_0$: $\mu=50$ against $H_1$: $\mu\ne50$ at the 5 % level.
4. A one-sample $t$-test gives $t=2.4$ with 15 degrees of freedom. State the decision for a two-tailed test at the 5 % level and comment on the $p$-value.
5. True or false: as the degrees of freedom increase, the $t$-distribution becomes closer to the standard normal distribution.
6. State the three conditions needed for a one-sample $t$-test to be valid.
7. A random sample of 16 values from a normal population has $\bar x=18.5$ and $s=3.2$. Find a 95 % confidence interval for $\mu$.
8. Explain why a $z$-test is not used when $\sigma$ is unknown and the sample is small.

## Self-check answers

1. $H_0$: $\mu=40$ hours; $H_1$: $\mu<40$ hours, where $\mu$ is the mean battery lifetime. (B1, B1)
2. $\sum x=30$, $\bar x=6$. $\sum x^2=190$, so $s^2=\frac{190-\frac{30^2}{5}}{4}=\frac{10}{4}=2.5$ and $s=\sqrt{2.5}=1.581$. (M1, A1, A1)
3. Standard error $=\frac{5.0}{\sqrt{25}}=1.0$, so $t=\frac{48.2-50}{1.0}=-1.8$. With $\nu=24$, $t_{0.025,\,24}=2.064$. Since $\lvert-1.8\rvert=1.8<2.064$, do not reject $H_0$. There is insufficient evidence at the 5 % level that the mean differs from 50. (M1, A1, M1, A1)
4. For $\nu=15$, $t_{0.025,\,15}=2.131$. Since $2.4>2.131$, reject $H_0$ at the 5 % level. The $t$-table gives $t_{0.01,\,15}=2.602>2.4$, so the two-tailed $p$-value is between 0.02 and 0.05. (M1, A1, A1)
5. True. The $t$-distribution approaches $N(0,1)$ as $\nu\to\infty$. (B1)
6. The sample is random (observations independent); the population is normal; $\sigma$ is unknown and estimated by $s$ with divisor $n-1$. (B1, B1, B1)
7. $\nu=15$, so $t_{0.025,\,15}=2.131$. Interval: $18.5\pm2.131\times\frac{3.2}{\sqrt{16}}=18.5\pm1.7048$, giving $(16.80,\,20.20)$ to 2 decimal places. (M1, A1, A1)
8. With unknown $\sigma$, the standardised statistic uses $s$ in place of $\sigma$. The extra uncertainty from estimating $\sigma$ makes the tails heavier than the normal curve, so the critical values must come from the $t$-distribution with $n-1$ degrees of freedom. (E1, E1)
