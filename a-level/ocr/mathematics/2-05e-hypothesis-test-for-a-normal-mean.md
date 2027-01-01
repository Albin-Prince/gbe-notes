**Specification:** OCR A Level Mathematics A H240 — 2.05e Hypothesis test for a normal mean (Statistical hypothesis testing).

## What you need to know

**Analogy:** a factory claims bags weigh 500 g on average. You cannot weigh every bag, so you weigh 25. A sample mean of 503 g might be luck; the test says how many "standard errors" away from 500 g the sample mean is, and whether that is too far to be luck.

### 1. When to use this test

Use a test for a normal mean when:

1. The population is modelled by a normal distribution $X \sim N(\mu, \sigma^2)$.
2. The value of $\sigma$ (or $\sigma^2$) is known, given, or assumed from previous data.
3. A random sample of size $n$ gives the sample mean $\bar x$.
4. The parameter being tested is the population mean $\mu$.

The test uses the result $\bar X \sim N\left(\mu, \frac{\sigma^2}{n}\right)$, so the standard deviation of $\bar X$ is $\frac{\sigma}{\sqrt n}$.

### 2. The hypotheses

Let $\mu$ be the population mean. Always write the hypotheses about $\mu$, not about $\bar x$:

- $H_0: \mu = \mu_0$ (the claimed value).
- $H_1: \mu > \mu_0$, $\mu < \mu_0$ or $\mu \ne \mu_0$.

### 3. The test statistic

Under $H_0$ the standardised test statistic is

$$z = \frac{\bar x - \mu_0}{\sigma/\sqrt n}.$$

Here $\bar x$ is the sample mean, $\mu_0$ the value in $H_0$, $\sigma$ the population standard deviation and $n$ the sample size. Under $H_0$, $Z \sim N(0, 1)$.

Notice the denominator $\frac{\sigma}{\sqrt n}$ is the standard error of the mean. The statistic $z$ counts how many standard errors the sample mean is above (positive) or below (negative) the claimed mean.

### 4. Critical values and the decision

| Significance level | One-tailed test | Two-tailed test |
|---|---|---|
| 10% | 1.2816 | $\pm 1.6449$ |
| 5% | 1.6449 | $\pm 1.9600$ |
| 1% | 2.3263 | $\pm 2.5758$ |

1. For $H_1: \mu > \mu_0$: reject $H_0$ if $z > z_{\alpha}$ (for example $z > 1.6449$ at the 5% level).
2. For $H_1: \mu < \mu_0$: reject $H_0$ if $z < -z_{\alpha}$ (for example $z < -1.6449$ at the 5% level).
3. For $H_1: \mu \ne \mu_0$: reject $H_0$ if $\lvert z \rvert > z_{\alpha/2}$ (for example $\lvert z \rvert > 1.96$ at the 5% level).

### 5. The p-value method

1. One-tailed test: p-value $= P(Z > z)$ for an upper tail, or $P(Z < z)$ for a lower tail.
2. Two-tailed test: p-value $= 2P(Z > \lvert z \rvert)$.
3. Reject $H_0$ if the p-value is at most $\alpha$.

Both methods give the same decision.

### 6. Critical region for $\bar X$ (an alternative form)

Sometimes the question asks for the critical region in terms of $\bar x$. Rearrange the standardising formula:

$$\bar x = \mu_0 + z_{\alpha}\frac{\sigma}{\sqrt n}.$$

For an upper tail, reject $H_0$ when $\bar x > \mu_0 + z_{\alpha}\frac{\sigma}{\sqrt n}$. For a lower tail, reject when $\bar x < \mu_0 - z_{\alpha}\frac{\sigma}{\sqrt n}$.

### 7. The full routine

1. Define $\mu$ in words and state $H_0$, $H_1$, with the correct tail.
2. Compute the standard error $\frac{\sigma}{\sqrt n}$.
3. Compute $z = \frac{\bar x - \mu_0}{\sigma/\sqrt n}$.
4. Compare with the critical values (or find the p-value).
5. Decide and write the conclusion in context, at the stated significance level.

## Key terms

| Term | Meaning |
|---|---|
| Population mean $\mu$ | The true mean of the whole population; the parameter tested |
| $\mu_0$ | The value of $\mu$ claimed in $H_0$ |
| Sample mean $\bar x$ | The mean of the random sample of size $n$ |
| Standard error | $\frac{\sigma}{\sqrt n}$, the standard deviation of $\bar X$ |
| Test statistic $z$ | $\frac{\bar x - \mu_0}{\sigma/\sqrt n}$, compared with standard normal critical values |
| $\sigma$ | The population standard deviation, known or assumed |
| One-tailed test | Uses one tail: $z > z_\alpha$ (upper) or $z < -z_\alpha$ (lower) |
| Two-tailed test | Uses both tails: $\lvert z \rvert > z_{\alpha/2}$ |
| Critical value | The boundary $z$ value for the chosen $\alpha$, such as 1.6449 or 1.96 |
| p-value | Tail probability beyond the observed $z$ (doubled for two tails) |
| Critical region for $\bar X$ | Values of $\bar x$ that lead to rejecting $H_0$, for example $\bar x > 22.33$ |
| Conclusion in context | A sentence about the mean of the population, using "sufficient evidence" language |

## Worked examples

### Example 1 — Lower tail, not significant (6 marks)

A machine is set to produce rods of mean length 50 mm. The lengths are normally distributed with standard deviation 8 mm. A sample of 16 rods has mean 47 mm. Test at the 5% level whether the mean has decreased.

**Solution**

1. Let $\mu$ be the population mean length in mm. $H_0: \mu = 50$, $H_1: \mu < 50$. (1 mark)
2. Standard error $= \frac{\sigma}{\sqrt n} = \frac{8}{\sqrt{16}} = 2$. (1 mark)
3. $z = \frac{47 - 50}{2} = -1.5$. (1 mark)
4. At the 5% one-tailed level the critical value is $-1.6449$; $-1.5 > -1.6449$, so $z$ is not in the critical region. (1 mark)
5. Equivalently, p-value $= P(Z < -1.5) = 0.0668 > 0.05$. Do not reject $H_0$. (1 mark)
6. There is insufficient evidence at the 5% significance level that the mean rod length has decreased. (1 mark)

### Example 2 — Upper tail, significant (6 marks)

Bottles are supposed to contain a mean of 8.2 litres. The volume is normally distributed with standard deviation 0.6 litres. A sample of 20 bottles has mean 8.45 litres. Test at the 5% level whether the mean volume is greater than 8.2 litres.

**Solution**

1. Let $\mu$ be the population mean volume in litres. $H_0: \mu = 8.2$, $H_1: \mu > 8.2$. (1 mark)
2. Standard error $= \frac{0.6}{\sqrt{20}} = 0.1342$ (4 s.f.). (1 mark)
3. $z = \frac{8.45 - 8.2}{0.1342} = \frac{0.25}{0.1342} = 1.863$. (1 mark)
4. At the 5% one-tailed level the critical value is $1.6449$; $1.863 > 1.6449$, so reject $H_0$. (1 mark)
5. p-value $= P(Z > 1.863) = 0.0312 < 0.05$, which confirms the decision. (1 mark)
6. There is sufficient evidence at the 5% level that the mean volume is greater than 8.2 litres. (1 mark)

### Example 3 — Two-tailed test (6 marks)

The time to complete a task is normally distributed with standard deviation 1.2 minutes and mean 5.0 minutes. A new method is tried: a sample of 15 workers takes a mean time of 5.4 minutes. Test at the 5% level whether the mean time has changed.

**Solution**

1. Let $\mu$ be the population mean time in minutes. $H_0: \mu = 5.0$, $H_1: \mu \ne 5.0$. (1 mark)
2. Standard error $= \frac{1.2}{\sqrt{15}} = 0.3098$. (1 mark)
3. $z = \frac{5.4 - 5.0}{0.3098} = 1.291$. (1 mark)
4. Two-tailed 5% critical values are $\pm 1.96$; since $\lvert 1.291 \rvert < 1.96$, do not reject $H_0$. (1 mark)
5. p-value $= 2P(Z > 1.291) = 0.197 > 0.05$. (1 mark)
6. There is insufficient evidence at the 5% level that the mean time has changed. (1 mark)

### Example 4 — Critical region for $\bar X$ (4 marks)

For tests of $H_0: \mu = 20$ against $H_1: \mu < 20$ with $\sigma = 3$ and $n = 9$ at the 1% level, find the critical region for $\bar X$ and state the decision when $\bar x = 17.2$.

**Solution**

1. Standard error $= \frac{3}{\sqrt 9} = 1$; 1% lower critical value $z = -2.3263$. (1 mark)
2. Reject when $\frac{\bar x - 20}{1} < -2.3263$, that is $\bar x < 17.6737$. (1 mark)
3. Critical region $\bar x < 17.67$ (or $17.6737$). (1 mark)
4. $17.2 < 17.6737$, so reject $H_0$: sufficient evidence at the 1% level that $\mu < 20$ (p-value $= P(Z < -2.8) = 0.0026$). (1 mark)

## Exam technique and mark-scheme wording

- **Marks pattern:** define parameter and state hypotheses (1 mark), standard error $\sigma/\sqrt n$ (M1), value of $z$ (A1), critical value/comparison (M1), correct decision (A1), conclusion in context (A1).
- **Write the standard error separately** before computing $z$: $\frac{8}{\sqrt{16}} = 2$. It shows the method clearly and limits damage from arithmetic slips.
- **Use the correct critical value for the tail.** At the 5% level: 1.6449 one-tailed, 1.96 two-tailed. Both a critical-value comparison and a p-value comparison are accepted; the question may say "use a critical value" or "find the p-value".
- **Compare exactly and state the comparison:** "1.863 > 1.6449, so reject $H_0$".
- **Conclusion wording:** "There is sufficient evidence at the 5% significance level that the mean volume exceeds 8.2 litres." Do not write "$\mu = 8.45$" or "the mean is 8.45".
- **"Comment on the validity of the test"**: the sample must be random and independent, and the population normal (or assumed normal); if the sample is small and the population is skewed, the normal model may not hold.
- **Allow / do not accept:** allow small rounding differences in $z$ (1.86 or 1.863) if the decision is unchanged; do not accept a conclusion that does not include the word "mean" and the context.

## Common examiner mistakes

1. Using $\sigma^2$ in place of $\sigma$ in the standard error. Wrong: if variance 16 is given, $\sigma = 4$.
2. Forgetting to divide by $\sqrt n$ (using $z = (\bar x - \mu)/\sigma$). Wrong: the standard error of $\bar X$ is $\sigma/\sqrt n$.
3. Using the one-tailed critical value for a two-tailed test (using 1.6449 instead of 1.96 at 5%). Wrong: halve $\alpha$ for two tails.
4. Comparing $z$ with the wrong sign for a lower-tail test ("$-1.5 < 1.6449$"). Wrong: compare with $-1.6449$; the rejection condition is $z < -1.6449$.
5. Stating hypotheses about $\bar x$ ("$H_0: \bar x = 50$"). Wrong: hypotheses are about $\mu$.
6. Saying "the mean is 8.45 litres" in the conclusion. Wrong: the conclusion is about $\mu$ at the stated significance level.
7. Writing "accept $H_0$" after a non-significant result. Wrong: say "insufficient evidence to reject $H_0$".
8. Forgetting to double the tail probability for a two-tailed p-value. Wrong: p-value $= 2P(Z > \lvert z \rvert)$.

## Self-check quiz

1. State the test statistic used to test a normal mean, defining every symbol.
2. State the critical values of $z$ for: (a) 5% one-tailed, (b) 5% two-tailed, (c) 1% one-tailed.
3. Testing $H_0: \mu = 50$ against $H_1: \mu > 50$ with $\sigma = 10$, $n = 25$ and $\bar x = 52$: compute $z$ and decide at the 5% level.
4. Testing $H_0: \mu = 25$ against $H_1: \mu < 25$ with $\sigma = 5$, $n = 16$ and $\bar x = 24.5$: compute $z$ and decide at the 5% level.
5. Testing $H_0: \mu = 18$ against $H_1: \mu \ne 18$ with $\sigma = 4$, $n = 25$ and $\bar x = 19.2$: compute $z$ and decide at the 5% level.
6. For testing $H_0: \mu = 100$ against $H_1: \mu > 100$ at the 1% level with $\sigma = 12$ and $n = 36$, find the critical value of $\bar X$.
7. Explain why a two-tailed test might be used instead of a one-tailed test when a new teaching method is claimed to "affect" scores.

```youtube
id: ARnE7ND88K0
title: Introduction to Hypothesis testing for Normal distribution | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $z = \frac{\bar x - \mu_0}{\sigma/\sqrt n}$, where $\bar x$ is the sample mean, $\mu_0$ the value in $H_0$, $\sigma$ the population standard deviation and $n$ the sample size. Under $H_0$, $Z \sim N(0,1)$. (2 marks)
2. (a) 1.6449; (b) $\pm 1.96$; (c) 2.3263. (3 marks)
3. Standard error $= \frac{10}{\sqrt{25}} = 2$; $z = \frac{52-50}{2} = 1$. $1 < 1.6449$, so do not reject $H_0$ (p-value $= 0.1587$). There is insufficient evidence at the 5% level that $\mu > 50$. (3 marks)
4. Standard error $= \frac{5}{\sqrt{16}} = 1.25$; $z = \frac{24.5-25}{1.25} = -0.4$. $-0.4 > -1.6449$, so do not reject $H_0$ (p-value $= 0.3446$). (3 marks)
5. Standard error $= \frac{4}{\sqrt{25}} = 0.8$; $z = \frac{19.2-18}{0.8} = 1.5$. $\lvert 1.5 \rvert < 1.96$, so do not reject $H_0$ (p-value $= 2P(Z > 1.5) = 0.1336$). (3 marks)
6. Standard error $= \frac{12}{6} = 2$. Critical value $= 100 + 2.3263 \times 2 = 104.6526$, so $\bar X > 104.65$ (3 s.f.). (3 marks)
7. "Affect" does not say whether scores will go up or down, so both directions of change matter. A two-tailed test with 2.5% in each tail at the 5% level detects an increase or a decrease. A one-tailed test would only detect an increase. (2 marks)
