**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SH2.

## What you need to know

This note covers the common practical case: the population standard deviation $\sigma$ is unknown, but the sample is large. We then use the sample standard deviation $s$ in place of $\sigma$.

**Analogy:** you want the average height of students in a city. You cannot measure everyone, so you measure a big random group. With a big group, the spread inside your group is a very good guide to the spread in the whole city. So you can use the group's spread as if it were the city's spread.

### 1. What "large sample" means

A large sample here means $n>30$, the standard rule of thumb. Some questions simply tell you that the sample is large. With a large sample:

1. The distribution of $\bar x$ is approximately normal by the central limit theorem, even if the population is not normal.
2. The sample standard deviation $s$ is close to $\sigma$, so the error from using $s\approx\sigma$ is small.

### 2. The sample standard deviation

Use the unbiased value with divisor $n-1$:
$$s=\sqrt{\frac{\sum(x-\bar x)^2}{n-1}}=\sqrt{\frac{\sum x^2-\frac{(\sum x)^2}{n}}{n-1}}.$$
If the question gives you $\sum x$ and $\sum x^2$, use the second form and compute the mean $\bar x=\frac{\sum x}{n}$ first.

Some calculators give two standard deviations. Choose the one with divisor $n-1$, labelled $s_{n-1}$ or $\sigma_{n-1}$. Do not use $\sigma_n$, which divides by $n$.

### 3. The formula

A symmetric $100(1-\alpha)\%$ confidence interval for $\mu$ from a large sample with unknown $\sigma$ is
$$\bar x\pm z_{\alpha/2}\frac{s}{\sqrt n},$$
where $z_{\alpha/2}$ comes from the standard normal tables:

| Confidence level | 90 % | 95 % | 98 % | 99 % |
| --- | --- | --- | --- | --- |
| $z_{\alpha/2}$ | 1.645 | 1.960 | 2.326 | 2.576 |

The term $\frac{s}{\sqrt n}$ is the **standard error** of $\bar x$, now estimated from the sample. The margin of error is $z_{\alpha/2}\frac{s}{\sqrt n}$.

The $t$-distribution is also acceptable when it is used correctly. With $n>30$ its critical value is very close to $z_{\alpha/2}$, so the two methods give almost the same interval. Do not mix them: do not use a $t$ critical value with the $z$ notation without explaining that you used a $t$ value with $n-1$ degrees of freedom.

### 4. The method

1. Find $n$, $\bar x$ and $s$ from the question. If only $\sum x$ and $\sum x^2$ are given, calculate $\bar x$ and $s$ first.
2. Write down the confidence level and choose $z_{\alpha/2}$.
3. Calculate the standard error $\frac{s}{\sqrt n}$ and the margin of error $z_{\alpha/2}\frac{s}{\sqrt n}$.
4. Write the interval $\bar x\pm$ margin of error, with both limits stated.
5. Interpret it: "We are 95 % confident that the true mean ... lies between ...".

### 5. Why the method works

- $\bar x$ is an unbiased estimator of $\mu$, so its expected value is $\mu$.
- Its standard deviation is $\frac{\sigma}{\sqrt n}$. With $\sigma$ unknown, we estimate this by $\frac{s}{\sqrt n}$.
- For large $n$, the central limit theorem says $\bar x$ is approximately $N\left(\mu,\frac{\sigma^2}{n}\right)$, so the multiplier on the standard error is a standard normal value $z_{\alpha/2}$.
- The difference between $s$ and $\sigma$ is small when $n$ is large, so the approximation is good.

### 6. Sample size

If a margin of error $e$ is wanted, use a known or pilot estimate $s$:
$$n\ge\left(\frac{z_{\alpha/2}\,s}{e}\right)^2,$$
and round **up**.

### 7. Assumptions

- The sample is random and the observations are independent.
- The sample is large ($n>30$), so the central limit theorem applies.
- The sample standard deviation $s$ with divisor $n-1$ is used.

## Key terms

| Term | Meaning |
| --- | --- |
| Large sample | A sample with $n>30$, so the central limit theorem applies |
| Sample standard deviation $s$ | The estimate of $\sigma$ using divisor $n-1$ |
| Standard error | $\frac{s}{\sqrt n}$: the estimated standard deviation of $\bar x$ |
| $z_{\alpha/2}$ | Standard normal critical value for the chosen confidence level |
| Margin of error | $z_{\alpha/2}\frac{s}{\sqrt n}$, half the width of the interval |
| Unbiased estimator | A statistic whose average over many samples equals the parameter |
| Confidence interval | A range of plausible values for $\mu$ at a stated confidence level |
| Central limit theorem | For large $n$, sample means are approximately normally distributed |
| Pilot study | A small first study whose value of $s$ is used to plan a sample size |
| Round up rule | For sample size, always take the next whole number above the calculated value |

## Worked examples

### Example 1: 95 % interval from summary statistics (3 marks)

A large random sample of 100 light bulbs has mean life $\bar x=18.6$ hours and standard deviation $s=4.2$ hours. Find a 95 % confidence interval for the mean life $\mu$ of the population.

1. $n=100$ is large, so use $z_{0.025}=1.96$ and $s$ in place of $\sigma$ (B1).
2. Standard error $=\frac{4.2}{\sqrt{100}}=0.42$. Margin of error $=1.96\times0.42=0.8232$ (M1).
3. Interval: $18.6\pm0.8232=(17.78,\ 19.42)$ hours to 2 decimal places (A1).

### Example 2: interval from $\sum x$ and $\sum x^2$ (6 marks)

A random sample of 64 values gives $\sum x=512$ and $\sum x^2=4300$. Find a 95 % confidence interval for the population mean $\mu$.

1. $\bar x=\frac{512}{64}=8.0$ (A1).
2. $\sum(x-\bar x)^2=\sum x^2-\frac{(\sum x)^2}{n}=4300-\frac{512^2}{64}=4300-4096=204$ (M1, A1).
3. $s^2=\frac{204}{63}=3.2381$, so $s=1.7995$ (M1, A1).
4. Standard error $=\frac{1.7995}{\sqrt{64}}=0.2249$. Margin of error $=1.96\times0.2249=0.4409$ (M1).
5. Interval: $8.0\pm0.4409=(7.56,\ 8.44)$ to 2 decimal places.

### Example 3: sample size from a pilot study (4 marks)

A pilot sample gives $s=6.5$ minutes. How large a sample is needed to estimate the mean to within $\pm1$ minute with 95 % confidence?

1. Required: $1.96\times\frac{6.5}{\sqrt n}\le1$ (M1, A1).
2. $\sqrt n\ge\frac{1.96\times6.5}{1}=12.74$, so $n\ge(12.74)^2=162.3$ (M1).
3. Round up: $n=163$ (A1).

### Example 4: 99 % interval (3 marks)

A large random sample of 81 measurements has $\bar x=46.2$ and $s=9.9$. Find a 99 % confidence interval for $\mu$.

1. For 99 %, $z_{0.005}=2.576$ (B1).
2. Standard error $=\frac{9.9}{\sqrt{81}}=\frac{9.9}{9}=1.1$. Margin of error $=2.576\times1.1=2.8336$ (M1).
3. Interval: $46.2\pm2.8336=(43.37,\ 49.03)$ to 2 decimal places (A1).

## Exam technique and mark-scheme wording

- Say why you may use $s$: "large sample, so $s$ is a good estimate of $\sigma$". This earns the reasoning mark when the question asks "give a reason".
- Show the calculation of $s$ from $\sum x$ and $\sum x^2$ step by step: the mark scheme gives a method mark for $\sum x^2-\frac{(\sum x)^2}{n}$ and an accuracy mark for $s^2$.
- Quote "$z_{0.025}=1.96$" or the value for the level asked.
- Use divisor $n-1$ for $s$. Using divisor $n$ gives the wrong standard error and loses accuracy marks.
- If you use a $t$ critical value for a large sample, say so: "using $t$ with $30$ degrees of freedom, $t\approx z$". Both methods are accepted when correctly applied, but the value must match the table used.
- Write the interval with two limits and units. Round to 2 decimal places or 3 significant figures.
- For a sample size, write the inequality, solve, and round **up** with a reason: "$n$ must be a whole number, so $n=163$".
- Remember the correction: an interval is about $\mu$, not about individual values. To contain 95 % of individual measurements you would need $\bar x\pm1.96s$, which is wider.

## Common examiner mistakes

1. Using $\frac{s}{\sqrt n}$ as the population standard deviation when predicting individual values. Correct: the interval is for the mean $\mu$; an interval for individuals would use $s$ directly.
2. Using $s$ with divisor $n$. Correct: $s^2=\frac{\sum(x-\bar x)^2}{n-1}$.
3. Using $z=1.96$ for a 90 % or 99 % interval. Check the level first.
4. Forgetting to take the square root of $s^2$ before dividing by $\sqrt n$.
5. Rounding the sample size down. Correct: always round up.
6. Using a small-sample $t$ method when $n$ is large without stating what was used, or mixing a $t$ value with a $z$ formula.
7. Treating the sample as large when it has only 15 values. For a large sample the rule of thumb is $n>30$; for small samples from a normal population use the $t$-distribution.
8. Saying "there is a 95 % chance that $\mu$ is in the interval". Correct: "we are 95 % confident", describing the method.

## Self-check quiz

1. State the rule of thumb for when a sample counts as large.
2. A large sample of size 64 has $\bar x=25$ and $s=8$. Find the standard error of $\bar x$.
3. Using the data in question 2, find a 90 % confidence interval for $\mu$.
4. Explain why $s$ can be used in place of $\sigma$ for a large sample.
5. A random sample has $n=50$, $\bar x=12.4$ and $s=3.0$. Find a 95 % confidence interval for $\mu$.
6. A pilot study gives $s=10$. Find the sample size needed to estimate $\mu$ to within $\pm1.5$ with 99 % confidence.
7. A sample of 49 values has $\sum x=392$ and $\sum x^2=3332$. Find $\bar x$ and $s^2$.
8. Explain why the interval $\bar x\pm1.96s$ would be wrong for a question that asks for a confidence interval for the mean.

```youtube
id: 6adUCbbLKTM
title: AQA Mathematical Studies 2A: Confidence Intervals 02: Worded Problem 1
channel: TLMaths
```

## Self-check answers

1. A sample is large if $n>30$. (B1)
2. Standard error $=\frac{s}{\sqrt n}=\frac{8}{\sqrt{64}}=\frac{8}{8}=1$. (M1, A1)
3. Margin of error $=1.645\times1=1.645$. Interval: $25\pm1.645=(23.36,\ 26.65)$ to 2 decimal places. (M1, A1, A1)
4. For a large sample, $s$ is close to $\sigma$ because it is an unbiased estimator with small spread, and the central limit theorem makes $\bar x$ approximately normal, so $z$ values are used. (E1, E1)
5. Standard error $=\frac{3.0}{\sqrt{50}}=0.4243$. Margin of error $=1.96\times0.4243=0.8316$. Interval: $12.4\pm0.8316=(11.57,\ 13.23)$. (M1, A1, A1)
6. $n\ge\left(\frac{2.576\times10}{1.5}\right)^2=(17.173)^2=294.9$, so $n=295$. (M1, A1, A1)
7. $\bar x=\frac{392}{49}=8$. $\sum x^2-\frac{(\sum x)^2}{n}=3332-\frac{392^2}{49}=3332-3136=196$. $s^2=\frac{196}{48}=4.083$ to 3 decimal places. (M1, A1, A1)
8. $\bar x\pm1.96s$ is an interval for individual observations. A confidence interval for the mean has standard error $\frac{s}{\sqrt n}$, which is much smaller, so the correct interval is $\bar x\pm z\frac{s}{\sqrt n}$. (E1, E1)
