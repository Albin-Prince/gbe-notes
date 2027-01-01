**Specification:** OCR A Level Mathematics A H240 — 2.05c Significance levels and critical values (Statistical hypothesis testing).

## What you need to know

**Analogy:** a smoke alarm set to go off at a low level of smoke (a high significance level) catches fires quickly but also goes off when you make toast. Set it to trigger only at thick smoke (a low significance level) and false alarms are rare, but small real fires are missed. The significance level is the false-alarm rate you choose.

### 1. What the significance level really is

The significance level $\alpha$ is fixed before the data are looked at. It is

$$P(\text{reject } H_0 \mid H_0 \text{ is true}) = \alpha.$$

$\alpha$ is the probability of a false alarm: rejecting $H_0$ when it is true. It is not the probability that $H_0$ is true, and it is not the probability that $H_1$ is true.

Common choices: 10% ($\alpha = 0.10$), 5% ($\alpha = 0.05$), 1% ($\alpha = 0.01$).

The **critical region** is chosen so that, when $H_0$ is true,

$$P(\text{test statistic lies in the critical region}) \le \alpha.$$

The inequality is often strict ($<$) because the test statistic is discrete (a count). For a continuous statistic such as $z$ the probability equals $\alpha$ exactly.

### 2. Critical values from a critical region

The boundary of the critical region is the critical value (or values). How strongly you test depends on $\alpha$:

| $\alpha$ (one-tailed) | Size of critical region | Easier or harder to reject $H_0$ | Risk of false alarm |
|---|---|---|---|
| 10% | Large | Easier | Higher (1 in 10) |
| 5% | Medium | Standard | 1 in 20 |
| 1% | Small | Harder | 1 in 100 |

Lowering $\alpha$ pushes the critical value further into the tail, so you need stronger evidence to reject $H_0$, but you are more likely to miss a real effect.

### 3. Critical values for a binomial test

For $X \sim B(n, p_0)$ at level $\alpha$:

1. **Upper tail:** find the smallest integer $k$ with $P(X \ge k) \le \alpha$. Critical value $k$, critical region $X \ge k$.
2. **Lower tail:** find the largest integer $k$ with $P(X \le k) \le \alpha$. Critical value $k$, critical region $X \le k$.
3. **Two-tailed:** replace $\alpha$ by $\alpha/2$ in each tail and find both boundaries. Critical region $X \le k_1$ or $X \ge k_2$.

Method with a calculator (binomial cumulative, $x$ values from 0 upward):

1. Write down $n$ and $p_0$ from $H_0$.
2. For an upper tail, work down from $n$: compute $P(X \ge n)$, $P(X \ge n-1)$, ... until the probability first drops to $\le \alpha$. Stop at that value.
3. Check the value just below it gives a probability $> \alpha$. This proves the region is the largest one allowed.

### 4. Critical values for the normal distribution

For a standard normal variable $Z$, the critical values come from the inverse normal function (or the table):

| Significance level | One-tailed test | Two-tailed test |
|---|---|---|
| 10% | $z = 1.2816$ | $z = \pm 1.6449$ |
| 5% | $z = 1.6449$ | $z = \pm 1.9600$ |
| 1% | $z = 2.3263$ | $z = \pm 2.5758$ |

For a lower-tail test use the negative value ($z < -1.6449$ at the 5% level). For a two-tailed test use both tails, each with probability $\alpha/2$.

For a sample mean with $\bar X \sim N(\mu, \sigma^2/n)$, the critical region in terms of $\bar x$ is found by rearranging

$$z = \frac{\bar x - \mu_0}{\sigma/\sqrt n}.$$

For an upper tail at level $\alpha$: reject $H_0$ when $\bar x > \mu_0 + z_{\alpha}\frac{\sigma}{\sqrt n}$. For a lower tail: reject when $\bar x < \mu_0 - z_{\alpha}\frac{\sigma}{\sqrt n}$.

### 5. Critical region, critical value, acceptance region, p-value

- **Critical value:** the boundary number, for example $k = 10$ or $z = 1.6449$.
- **Critical region:** all values beyond the boundary, for example $X \ge 10$ or $Z > 1.6449$.
- **Acceptance region:** the values for which $H_0$ is not rejected.
- **p-value:** the probability, under $H_0$, of the observed value or something more extreme. Reject $H_0$ when p-value $\le \alpha$.

The two methods are equivalent: a test statistic lies in the critical region if and only if its p-value is at most $\alpha$.

## Key terms

| Term | Meaning |
|---|---|
| Significance level $\alpha$ | Probability of rejecting $H_0$ when $H_0$ is true |
| Critical value | Boundary value of the critical region |
| Critical region | Values of the test statistic for which $H_0$ is rejected |
| Acceptance region | Values of the test statistic for which $H_0$ is not rejected |
| Upper-tail test | Rejection in the right-hand tail of the distribution |
| Lower-tail test | Rejection in the left-hand tail of the distribution |
| Two-tailed test | Rejection in both tails, each of probability at most $\alpha/2$ |
| Inverse normal | Calculator function giving the $z$ value for a given tail probability |
| Binomial cumulative | Calculator function giving $P(X \le x)$ for $X \sim B(n,p)$ |
| Critical region probability | The actual probability, under $H_0$, of the critical region; at most $\alpha$ |
| p-value | Tail probability at the observed statistic, compared with $\alpha$ |
| Test statistic | Standardised or raw value calculated from the sample |

## Worked examples

### Example 1 — Upper-tail binomial critical region (4 marks)

Find the critical region at the 5% level for testing $H_0: p = 0.3$ against $H_1: p > 0.3$ using 20 trials. Given $P(X \ge 10) = 0.0480$ and $P(X \ge 9) = 0.1133$.

**Solution**

1. Under $H_0$, $X \sim B(20, 0.3)$. (1 mark)
2. $P(X \ge 10) = 0.0480 \le 0.05$. (1 mark)
3. $P(X \ge 9) = 0.1133 > 0.05$, so 9 cannot be included. (1 mark)
4. Critical region $X \ge 10$; critical value 10; the probability of the critical region is 0.0480, which is at most 0.05. (1 mark)

### Example 2 — Two-tailed binomial critical region (5 marks)

Find the critical region at the 5% level for testing $H_0: p = 0.2$ against $H_1: p \ne 0.2$ using 30 trials. Given $P(X \le 1) = 0.0105$, $P(X \le 2) = 0.0442$, $P(X \ge 12) = 0.0095$ and $P(X \ge 11) = 0.0256$.

**Solution**

1. For a two-tailed test at 5%, each tail has probability at most $0.025$. (1 mark)
2. Lower tail: $P(X \le 1) = 0.0105 \le 0.025$, but $P(X \le 2) = 0.0442 > 0.025$. Critical region $X \le 1$. (1 mark)
3. Upper tail: $P(X \ge 12) = 0.0095 \le 0.025$, but $P(X \ge 11) = 0.0256 > 0.025$. Critical region $X \ge 12$. (1 mark)
4. Overall critical region: $X \le 1$ or $X \ge 12$. (1 mark)
5. Total probability $0.0105 + 0.0095 = 0.0200 \le 0.05$, so the significance level condition is met. (1 mark)

### Example 3 — Critical value for a sample mean (4 marks)

The time to fill a bottle is modelled as $X \sim N(\mu, 25)$, in seconds. A sample of 25 bottles is taken. For testing $H_0: \mu = 20$ against $H_1: \mu > 20$ at the 1% level, find the critical value of $\bar X$ and state the critical region.

**Solution**

1. $\bar X \sim N\left(\mu, \frac{25}{25}\right) = N(\mu, 1)$, so the standard deviation of $\bar X$ is $1$. (1 mark)
2. At the 1% level the one-tailed critical $z$ value is $2.3263$. (1 mark)
3. Reject $H_0$ when $\frac{\bar X - 20}{1} > 2.3263$, that is $\bar X > 22.3263$. (1 mark)
4. Critical value $22.33$ s (3 s.f.); critical region $\bar X > 22.33$ s. (1 mark)

### Example 4 — Changing the significance level (3 marks)

A test using $X \sim B(20, 0.5)$ has critical region $X \ge 15$ at the 5% level. Explain whether $X = 14$ would be significant at the 10% level.

**Solution**

1. At the 10% level, find the critical region: $P(X \ge 14) = 0.0577 \le 0.10$, while $P(X \ge 13) = 0.1316 > 0.10$. (1 mark)
2. So the 10% critical region is $X \ge 14$. (1 mark)
3. $X = 14$ lies in it, so $X = 14$ gives a significant result at the 10% level but not at the 5% level. The lower $\alpha$ makes rejection harder. (1 mark)

## Exam technique and mark-scheme wording

- **"Find the critical region"**: give the region as an inequality on the test statistic, for example $X \ge 10$ or $X \le 1$ or $X \ge 12$. A single number with no inequality ("10") that is clearly the boundary may be allowed as the critical value, but the region needs the inequality.
- **Show the boundary and its neighbour.** Marks are given for $P(X \ge k) \le \alpha$ and $P(X \ge k-1) > \alpha$. Write both probabilities.
- **Use $\le \alpha$**, never $< \alpha$ only: a probability equal to $\alpha$ (for example $P(X \ge 8) = 0.05$ for $B(15, 0.3)$) puts the value in the critical region.
- **Two-tailed questions**: state that you are using $\alpha/2$. A common mark is for halving the significance level.
- **Normal critical values**: use the given value or the inverse normal. At 5% one-tailed use 1.6449 (accept 1.645); at 5% two-tailed use 1.96; at 1% one-tailed use 2.3263; at 1% two-tailed use 2.5758.
- **"Interpret the significance level"**: write it as a conditional probability of rejecting $H_0$ given $H_0$ is true, in words: "if $H_0$ is true, the test wrongly rejects it with probability 0.05".
- **Allow / do not accept**: allow any equivalent critical region written with the statistic; do not accept "critical value = 0.05" (that is the significance level).

## Common examiner mistakes

1. Confusing the significance level with the critical value ("the critical value is 0.05"). Wrong: 0.05 is $\alpha$; the critical value is a value of the test statistic.
2. Using $P(X \ge k) < \alpha$ strictly and excluding a boundary value with probability exactly $\alpha$. Wrong: use $\le \alpha$.
3. Forgetting to halve $\alpha$ for a two-tailed test. Wrong: each tail has probability at most $\alpha/2$.
4. Reporting the critical region with no check on the next value. Wrong: show $P(X \ge k) \le \alpha$ and $P(X \ge k-1) > \alpha$.
5. Giving a one-tailed $z$ value for a two-tailed test (using 1.6449 instead of 1.96 at 5%). Wrong: use $\pm 1.96$ for two-tailed 5%.
6. Adding the probabilities of the two tails incorrectly and exceeding $\alpha$. Wrong: check $P(X \le k_1) + P(X \ge k_2) \le \alpha$.
7. Finding the critical region in terms of $Z$ when the question asks for $\bar X$ or $X$. Wrong: convert back with the formula $\bar x = \mu_0 + z\frac{\sigma}{\sqrt n}$ or the binomial count.
8. Saying "a 5% significance level means there is a 5% chance the result is wrong" without conditions. Wrong: it is the chance of rejecting $H_0$ if $H_0$ is true.

## Self-check quiz

1. State what the significance level of a hypothesis test measures.
2. What happens to the size of the critical region when the significance level is changed from 5% to 1%? Explain the effect on the chance of a false alarm.
3. For $X \sim B(10, 0.3)$, find the 5% upper-tail critical region. Given $P(X \ge 6) = 0.0473$ and $P(X \ge 5) = 0.1503$.
4. For $X \sim B(12, 0.5)$, find the 5% two-tailed critical region. Given $P(X \le 2) = 0.0193$ and $P(X \le 3) = 0.0730$.
5. State the two-tailed critical values of $Z$ at the 1% level and explain how they are used.
6. For $X \sim N(\mu, 9)$ with a sample of 16, testing $H_0: \mu = 20$ against $H_1: \mu < 20$ at the 5% level, find the critical region in terms of $\bar X$.
7. A student says "the critical region has probability 0.05, so it is exactly the significance level". Explain why this is only sometimes true.

```youtube
id: 3Nyr4PIsqEU
title: Critical Values (hypothesis test) : S2 Edexcel January 2012 Q7(b) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. The probability of rejecting $H_0$ when $H_0$ is true (the false-alarm rate). (1 mark)
2. The critical region gets smaller (critical value moves further into the tail). The chance of a false alarm falls from 5% to 1%, but a real effect is harder to detect. (2 marks)
3. $P(X \ge 6) = 0.0473 \le 0.05$ and $P(X \ge 5) = 0.1503 > 0.05$, so the critical region is $X \ge 6$ (critical value 6). (2 marks)
4. Each tail at most 0.025: $P(X \le 2) = 0.0193 \le 0.025$ and $P(X \le 3) = 0.0730 > 0.025$, so lower tail $X \le 2$; by symmetry upper tail $X \ge 10$. Critical region $X \le 2$ or $X \ge 10$. (2 marks)
5. $z = \pm 2.5758$. Reject $H_0$ for a two-tailed test if the test statistic $Z < -2.5758$ or $Z > 2.5758$ (each tail has probability 0.005). (2 marks)
6. $\bar X \sim N(\mu, 9/16)$, sd $= 0.75$. Lower-tail 5% critical $z = -1.6449$, so reject when $\frac{\bar X - 20}{0.75} < -1.6449$, that is $\bar X < 18.766$ (3 d.p.). Critical region $\bar X < 18.77$. (3 marks)
7. A count (binomial) is discrete, so the critical region probability is usually less than $\alpha$ (for example 0.0480 at the 5% level). For a continuous statistic such as $Z$, the critical value can be chosen so the probability equals $\alpha$ exactly. (2 marks)
