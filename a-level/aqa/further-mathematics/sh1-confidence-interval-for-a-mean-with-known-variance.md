**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SH1.

## What you need to know

A confidence interval gives a range of plausible values for an unknown population mean $\mu$. This note covers the case where the population standard deviation $\sigma$ is known.

**Analogy:** a weather forecast that says "between 18 and 22 degrees" is more useful and more honest than a single number. A confidence interval is the same idea: instead of one guess for $\mu$, it gives a range with a stated level of confidence.

### 1. From estimate to interval

The sample mean $\bar x$ is a point estimate: one number, our best guess at $\mu$. A different random sample would give a different $\bar x$. The spread of $\bar x$ is measured by the **standard error**
$$\mathrm{SE}(\bar x)=\frac{\sigma}{\sqrt n},$$
where $\sigma$ is the population standard deviation and $n$ is the sample size.

For a random sample from a normal population, or for a large sample by the central limit theorem,
$$\bar x\sim N\!\left(\mu,\frac{\sigma^2}{n}\right),$$
so $\frac{\bar x-\mu}{\sigma/\sqrt n}\sim N(0,1)$.

### 2. The formula

A symmetric $100(1-\alpha)\%$ confidence interval for $\mu$ with known $\sigma$ is
$$\bar x\pm z_{\alpha/2}\frac{\sigma}{\sqrt n},$$
where $z_{\alpha/2}$ is the value of the standard normal distribution with tail area $\alpha/2$ above it.

| Confidence level | $1-\alpha$ | $\alpha/2$ | $z_{\alpha/2}$ |
| --- | --- | --- | --- |
| 90 % | 0.90 | 0.05 | 1.645 |
| 95 % | 0.95 | 0.025 | 1.960 |
| 98 % | 0.98 | 0.01 | 2.326 |
| 99 % | 0.99 | 0.005 | 2.576 |

The part $z_{\alpha/2}\frac{\sigma}{\sqrt n}$ is the **margin of error** (or half-width). The interval is written as $(\text{lower limit},\ \text{upper limit})$.

### 3. The method

1. Identify $\bar x$, $\sigma$ and $n$ from the question.
2. Write down the confidence level and find $z_{\alpha/2}$ from the normal tables.
3. Calculate the standard error $\frac{\sigma}{\sqrt n}$ and the margin of error $z_{\alpha/2}\frac{\sigma}{\sqrt n}$.
4. Form the interval $\bar x-\text{margin}$ to $\bar x+\text{margin}$.
5. Round to a sensible accuracy (usually 2 decimal places or 3 significant figures) and state the interval with units in context.

### 4. What the confidence level means

A 95 % confidence interval means: if we took many random samples of the same size and made an interval from each one in the same way, about 95 % of those intervals would contain the true $\mu$.

It does **not** mean that there is a 95 % probability that $\mu$ lies in this particular interval. Once the sample is taken, the interval is fixed; $\mu$ is a fixed number that is either inside it or not. The 95 % describes the method, not one interval.

### 5. What changes the width

The width of the interval is $2z_{\alpha/2}\frac{\sigma}{\sqrt n}$.

- **Confidence level.** A higher confidence level needs a larger $z$ value, so the interval is wider. More confidence costs precision.
- **Sample size.** Width is proportional to $\frac{1}{\sqrt n}$. To halve the width, multiply $n$ by 4.
- **Variability $\sigma$.** More variable data give wider intervals.

### 6. Sample size for a given margin of error

If a margin of error $e$ is required at a confidence level with value $z$, solve $z\frac{\sigma}{\sqrt n}\le e$:
$$n\ge\left(\frac{z\sigma}{e}\right)^2.$$
Always round $n$ **up** to a whole number, because a smaller $n$ gives too wide an interval.

### 7. Assumptions

- The sample is random and the observations are independent.
- $\sigma$ is known. In practice this usually means it is given, or comes from a long history of the process.
- The population is normal, or $n$ is large enough for the central limit theorem to make $\bar x$ approximately normal.

## Key terms

| Term | Meaning |
| --- | --- |
| Population mean $\mu$ | The unknown quantity being estimated |
| Point estimate | A single value used as a guess for a parameter; here $\bar x$ |
| Estimator | The rule or statistic used to estimate a parameter |
| Standard error | $\frac{\sigma}{\sqrt n}$: the standard deviation of $\bar x$ |
| Confidence interval | A range of plausible values for $\mu$, with a stated confidence level |
| Confidence level | The long-run percentage of intervals that contain $\mu$ |
| $z_{\alpha/2}$ | Standard normal critical value with tail area $\alpha/2$ |
| Margin of error | Half the width of the interval: $z_{\alpha/2}\frac{\sigma}{\sqrt n}$ |
| Lower and upper limits | $\bar x\mp z_{\alpha/2}\frac{\sigma}{\sqrt n}$ |
| Width | Upper limit minus lower limit: $2z_{\alpha/2}\frac{\sigma}{\sqrt n}$ |
| Central limit theorem | For large $n$, $\bar x$ is approximately normal whatever the population shape |

## Worked examples

### Example 1: 95 % interval with known $\sigma$ (4 marks)

The time taken by a machine to make a part is normally distributed with standard deviation $\sigma=6$ seconds. In a random sample of 25 parts, the mean time is $\bar x=42.0$ seconds. Find a 95 % confidence interval for the mean time $\mu$.

1. For 95 %, $z_{0.025}=1.96$ (B1).
2. Standard error $=\frac{6}{\sqrt{25}}=\frac{6}{5}=1.2$ seconds (M1).
3. Margin of error $=1.96\times1.2=2.352$ seconds (A1).
4. Interval: $42.0\pm2.352$, giving $(39.65,\ 44.35)$ seconds to 2 decimal places (A1).

### Example 2: 99 % interval (3 marks)

A random sample of 36 measurements from a normal population with $\sigma=12$ has mean $\bar x=105$. Find a 99 % confidence interval for $\mu$.

1. For 99 %, $z_{0.005}=2.576$ (B1).
2. Margin of error $=2.576\times\frac{12}{\sqrt{36}}=2.576\times2=5.152$ (M1).
3. Interval: $105\pm5.152$, giving $(99.85,\ 110.15)$ (A1).

### Example 3: sample size for a given margin of error (4 marks)

A factory wants to estimate the mean length of a component to within $\pm1.5$ mm with 95 % confidence. Past data show $\sigma=5$ mm. Find the smallest sample size needed.

1. Required: $1.96\times\frac{5}{\sqrt n}\le1.5$ (M1, A1).
2. Rearranging: $\sqrt n\ge\frac{1.96\times5}{1.5}=6.533$, so $n\ge\left(\frac{1.96\times5}{1.5}\right)^2=42.68$ (M1).
3. $n$ must be a whole number and must be large enough, so $n=43$ (A1).

### Example 4: 90 % interval and interpretation (5 marks)

A random sample of 50 students from a normal population with $\sigma=8$ minutes has mean journey time $\bar x=20.4$ minutes. Find a 90 % confidence interval and interpret it.

1. For 90 %, $z_{0.05}=1.645$ (B1).
2. Margin of error $=1.645\times\frac{8}{\sqrt{50}}=1.645\times1.1314=1.861$ (M1).
3. Interval: $20.4\pm1.861=(18.54,\ 22.26)$ minutes (A1).
4. We are 90 % confident that the mean journey time $\mu$ lies between 18.54 and 22.26 minutes, because about 90 % of intervals made in this way contain $\mu$ (A1, E1).

## Exam technique and mark-scheme wording

- Quote the $z$ value you use: "$z_{0.025}=1.96$". This is usually a B mark and shows which confidence level you used.
- Show the standard error $\frac{\sigma}{\sqrt n}$ and the margin of error separately. Method marks are for these steps, even if the final arithmetic is wrong.
- Give the interval as two limits in context with units: "$(39.65,\ 44.35)$ seconds". A bare $\pm$ expression loses the final accuracy mark if the question asks for an interval.
- If the question says "interpret", write the repeated-sampling sentence: "about 95 % of intervals made in this way contain $\mu$".
- Do not write "the probability that $\mu$ lies in the interval is 0.95". This is a common wrong statement and loses the interpretation mark.
- For sample size questions, show the inequality and round **up**: "$\sqrt n\ge6.533$, so $n=43$". Rounding down or leaving $n=42.68$ loses the accuracy mark.
- Use the exact $z$ values from the formulae booklet or tables. Using 1.96 for 90 % or 1.645 for 95 % gives a wrong interval.
- If a question says the population is not normal and the sample is small, say the interval is not valid.

## Common examiner mistakes

1. Using 1.96 for every confidence level. Correct: 90 % uses 1.645, 99 % uses 2.576.
2. Using $\sigma$ instead of $\frac{\sigma}{\sqrt n}$ as the standard error. Correct: divide by $\sqrt n$.
3. Using $\sqrt{n-1}$ or $n$ in place of $\sqrt n$.
4. Rounding the sample size down: $n=42$ from $42.68$. Correct: always round up to 43.
5. Saying "there is a 95 % probability that $\mu$ is in this interval". Correct: "about 95 % of such intervals contain $\mu$".
6. Forgetting that a higher confidence level makes the interval wider, and choosing the narrower interval as "better" in a comparison.
7. Thinking that doubling the sample size halves the margin: the width has $\frac{1}{\sqrt n}$, so doubling $n$ only divides the width by $\sqrt2$; quadrupling $n$ is needed to halve it.
8. Writing the answer without units or without stating the parameter it refers to.

## Self-check quiz

1. Write down the value of $z_{\alpha/2}$ for a 98 % confidence interval.
2. A 95 % confidence interval for a mean is $(18.1,\ 19.9)$. Find the sample mean $\bar x$ and the margin of error.
3. A random sample of 16 values from a normal population with $\sigma=10$ has $\bar x=75$. Find a 95 % confidence interval for $\mu$.
4. A random sample of 100 values from a normal population with $\sigma=15$ has $\bar x=60$. Find a 90 % confidence interval for $\mu$.
5. How large must a sample be to estimate a mean to within $\pm2$ with 95 % confidence when $\sigma=7$?
6. True or false: if the sample size is multiplied by 4, the width of the confidence interval is halved.
7. Explain what "95 % confidence" means in words.
8. A 99 % interval and a 95 % interval are made from the same sample. Which one is wider? Explain why.

```youtube
id: P1q1vL4Arz4
title: AQA Mathematical Studies 2A: Confidence Intervals 01: Introduction
channel: TLMaths
```

## Self-check answers

1. For 98 %, $\alpha=0.02$, $\alpha/2=0.01$, so $z_{0.01}=2.326$. (B1)
2. $\bar x$ is the midpoint: $\frac{18.1+19.9}{2}=19.0$. Margin of error is half the width: $\frac{19.9-18.1}{2}=0.9$. (M1, A1, A1)
3. Margin of error $=1.96\times\frac{10}{\sqrt{16}}=1.96\times2.5=4.9$. Interval: $75\pm4.9=(70.1,\ 79.9)$. (M1, A1, A1)
4. Margin of error $=1.645\times\frac{15}{\sqrt{100}}=1.645\times1.5=2.4675$. Interval: $60\pm2.47=(57.53,\ 62.47)$. (M1, A1, A1)
5. $n\ge\left(\frac{1.96\times7}{2}\right)^2=(6.86)^2=47.06$, so $n=48$. (M1, A1, A1)
6. True. Width is proportional to $\frac{1}{\sqrt n}$; $\sqrt4=2$, so the width is halved. (B1, E1)
7. If many random samples of the same size are taken and an interval is made from each in the same way, about 95 % of those intervals contain the true mean $\mu$. It does not give a probability for this one interval. (E1, E1)
8. The 99 % interval is wider. A higher confidence level has a larger $z_{\alpha/2}$ (2.576 instead of 1.96), so the margin of error is larger. (B1, E1)
