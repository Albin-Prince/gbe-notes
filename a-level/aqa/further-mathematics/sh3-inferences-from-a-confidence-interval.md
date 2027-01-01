**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SH3.

## What you need to know

A confidence interval is not just a range. You can **read decisions from it**. In particular, it answers a two-tailed hypothesis test about $\mu$ at the matching significance level, without any new calculation.

**Analogy:** a friend says the parcel weighs 5 kg. The scales show a range of "between 3.0 and 4.2 kg with 95 % confidence". Because 5 kg is outside the range, you have evidence against the claim. If the claim were 3.8 kg, inside the range, you would have no good reason to doubt it.

### 1. What the confidence level means (and does not mean)

A 95 % confidence interval means: if we repeated the whole sampling procedure many times, about 95 % of the intervals we make would contain the true mean $\mu$.

It does **not** mean:
- that there is a 95 % probability that $\mu$ lies in this particular interval (the interval is fixed once the sample is taken);
- that 95 % of the individual values lie in the interval (that would need $\bar x\pm1.96\sigma$);
- that the interval contains every plausible value — 5 % of such intervals miss $\mu$.

### 2. The link between an interval and a test

For a symmetric $100(1-\alpha)\%$ confidence interval for $\mu$:

| Confidence level | Matches a two-tailed test at |
| --- | --- |
| 90 % | 10 % significance level |
| 95 % | 5 % significance level |
| 99 % | 1 % significance level |

Decision rule for a **two-tailed** test of $H_0$: $\mu=\mu_0$:

1. If $\mu_0$ lies **inside** the $100(1-\alpha)\%$ interval, do not reject $H_0$ at level $\alpha$.
2. If $\mu_0$ lies **outside** the interval, reject $H_0$ at level $\alpha$.

This works because the interval is exactly the set of values of $\mu_0$ that would not be rejected by the two-tailed test at level $\alpha$. The test statistic ($t$ or $z$) and the interval use the same standard error and the same critical value.

### 3. One-tailed conclusions from an interval

The symmetry rule only matches **two-tailed** tests. For a one-tailed test at level $\alpha$, you need a 90 % interval for a 5 % one-tailed test (that is, confidence level $100(1-2\alpha)\%$). However, you can still reason about direction:

- If the **whole** interval is above $\mu_0$, then $\mu_0$ is outside it, and the data give evidence that $\mu>\mu_0$ at significance level $\alpha$. For example, a 95 % interval that lies entirely above 30 gives evidence that $\mu>30$ at the 5 % one-tailed level.
- If the interval contains $\mu_0$, you cannot claim an increase or a decrease.

The safest wording: "the whole 95 % interval is above 30, so at the 5 % level a one-tailed test of $H_0$: $\mu=30$ against $H_1$: $\mu>30$ would reject $H_0$" — because the 90 % interval, being narrower than the 95 % interval, also lies above 30.

### 4. Precision, width and sample size

The interval gives both a best estimate ($\bar x$, the midpoint) and a measure of precision (the half-width or margin of error).

- A **narrow** interval means a precise estimate: the data pin down $\mu$ well.
- A **wide** interval means a vague estimate: the data are consistent with a broad range of means.
- Higher confidence gives a wider interval. There is a trade-off between confidence and precision.
- Width is proportional to $\frac{1}{\sqrt n}$. Quadrupling the sample size halves the width.

### 5. Overlapping intervals

If two separate confidence intervals overlap, you cannot conclude that the two population means are the same, and if they do not overlap you cannot formally conclude they differ. Comparing two means needs a proper two-sample test (or an interval for the difference). The overlap rule is only a rough guide.

### 6. Statistical significance is not practical importance

A very precise interval can show a real but tiny difference from $\mu_0$. Decide in context: the difference is statistically significant, but is it large enough to matter? Say both: "the mean differs from the target (significant), but by only 0.2 mm, which may not matter in practice".

## Key terms

| Term | Meaning |
| --- | --- |
| Confidence interval | Range of plausible values for $\mu$ from a sample |
| Confidence level | Long-run percentage of intervals that contain $\mu$ |
| Point estimate | Single best value, $\bar x$, the midpoint of the interval |
| Margin of error | Half the width of the interval |
| Matching significance level | The two-tailed test level $\alpha$ for a $100(1-\alpha)\%$ interval |
| Two-tailed test | Test with $H_1$: $\mu\ne\mu_0$ |
| One-tailed test | Test with $H_1$: $\mu>\mu_0$ or $\mu<\mu_0$ |
| Precision | How narrow the interval is; improved by larger $n$ |
| Statistical significance | A difference unlikely under $H_0$ |
| Practical importance | Whether the size of the difference matters in context |
| Overlapping intervals | Common values shared by two intervals; not a formal test |

## Worked examples

### Example 1: testing a claim from a 95 % interval (5 marks)

A 95 % confidence interval for the mean length $\mu$ of a component, from a sample of 16, is $(49.87,\ 54.13)$ mm. The sample mean is $52.0$ mm and $s=4.0$ mm. A customer claims the mean length is 50 mm. Test this claim at the 5 % level.

1. $H_0$: $\mu=50$; $H_1$: $\mu\ne50$, a two-tailed test at 5 % (B1).
2. The matching interval is the 95 % interval; 50 lies between 49.87 and 54.13, so 50 is inside the interval (M1).
3. Therefore do not reject $H_0$ at the 5 % level (A1).
4. Check with the $t$-test: $t=\frac{52.0-50}{4.0/\sqrt{16}}=2.0$ and $t_{0.025,\,15}=2.131$; $2.0<2.131$, so do not reject $H_0$, the same decision (M1).
5. At the 5 % level there is insufficient evidence that the mean length differs from 50 mm (A1).

### Example 2: a claim outside the interval (4 marks)

A 90 % confidence interval for the mean delivery time $\mu$, in minutes, is $(31.2,\ 38.4)$. A manager claims that the mean delivery time is 30 minutes. Test the claim at the 10 % level, two-tailed, and comment.

1. $H_0$: $\mu=30$; $H_1$: $\mu\ne30$, tested at the 10 % level, which matches a 90 % interval (B1).
2. Since 30 is less than 31.2, 30 lies outside the interval (M1).
3. Reject $H_0$ at the 10 % level (A1).
4. The whole interval lies above 30, so the data suggest the mean delivery time is greater than 30 minutes. Indeed, the 90 % interval being above 30 is equivalent to rejecting $H_0$: $\mu=30$ against $H_1$: $\mu>30$ at the 5 % one-tailed level (E1).

### Example 3: two claims about one interval (3 marks)

A 95 % confidence interval for the mean fill $\mu$ of bags, in grams, is $(490.1,\ 511.9)$. The target is 500 g. A customer claims the mean is 512 g. Test each claim at the 5 % level, two-tailed.

1. Target 500: 500 lies inside the interval, so do not reject $H_0$: $\mu=500$. There is insufficient evidence that the machine is off target (M1, A1).
2. Claim 512: 512 lies outside the interval, so reject $H_0$: $\mu=512$ at the 5 % level. The claim of 512 g is not supported by the data (M1, A1).

### Example 4: precision and sample size (4 marks)

A 95 % confidence interval for $\mu$ from a sample of 25 with known $\sigma=6$ is $42.0\pm2.352$. Find its width. Find the sample size needed to halve the width.

1. Width $=2\times2.352=4.704$ (B1).
2. Halving the width needs $\frac{1}{\sqrt n}$ to halve, so $\sqrt n$ must double: $n=25\times4=100$ (M1, A1).
3. Check: margin $=1.96\times\frac{6}{\sqrt{100}}=1.96\times0.6=1.176$, which is half of 2.352, so the width is $2.352$ (A1).

## Exam technique and mark-scheme wording

- Match the interval to the test level in words: "a 95 % interval matches a two-tailed test at the 5 % level". This reasoning earns the explanation mark.
- Say where the claimed value lies: "50 lies inside the interval (49.87, 54.13)", not just "do not reject".
- The decision from an interval is only equivalent to a **two-tailed** test. If the test is one-tailed, say so and adjust the argument, or do the test directly.
- Never write "the probability that $\mu$ lies in the interval is 0.95". Write "95 % of intervals made in this way contain $\mu$".
- When asked for a conclusion in context, include the claim and the direction: "there is insufficient evidence that the mean differs from 50 mm".
- When comparing precision, mention the width or margin and the sample size or confidence level that causes it.
- For AO3 questions on decisions, give the statistical decision and the practical comment: "the mean is significantly different from 500 g, but by only 0.4 g, so the machine may still be acceptable".
- If two intervals overlap, do not claim "the means are the same". Say a formal test is needed.

## Common examiner mistakes

1. Using a 95 % interval to decide a test at the 1 % level. Correct: 95 % matches 5 % two-tailed; 99 % matches 1 %.
2. Using a symmetric interval to decide a one-tailed test at the same level without adjustment. Correct: a one-tailed test at 5 % matches a 90 % interval.
3. Saying "there is a 95 % probability that $\mu$ is in the interval". Correct: the confidence level describes the long-run behaviour of the method.
4. Claiming "the interval contains the true mean" as a certainty for this sample. Correct: "we are 95 % confident".
5. Saying the mean has not changed when the claimed value is inside the interval. Correct: "there is insufficient evidence that the mean differs".
6. Saying "the probability that $\mu=50$ is high" after a non-rejection. Correct: "there is insufficient evidence against $\mu=50$".
7. Treating overlapping intervals as proof that two means are equal, or non-overlapping intervals as a formal test. Correct: use a test for a difference.
8. Treating a significant difference as important. Correct: comment on the size of the difference in context.

## Self-check quiz

1. A 95 % confidence interval for $\mu$ is $(12.4,\ 15.8)$. State the decision for $H_0$: $\mu=16$, $H_1$: $\mu\ne16$ at the 5 % level.
2. Using the interval in question 1, state the decision for $H_0$: $\mu=12$, $H_1$: $\mu\ne12$ at the 5 % level.
3. Explain what is wrong with the statement: "there is a 95 % chance that $\mu$ lies in the interval $(12.4,\ 15.8)$".
4. A 95 % interval for $\mu$ is $(31.5,\ 38.2)$. Does this give evidence that $\mu>30$ at the 5 % one-tailed level? Explain.
5. A 95 % interval from a sample of 25 is $\bar x\pm2.35$. Find the interval width if the sample size is increased to 100.
6. Which confidence level matches a two-tailed test at the 1 % significance level?
7. Two 95 % intervals for two means are $(10.2,\ 14.8)$ and $(13.5,\ 18.1)$. They overlap. Can you conclude that the two means are equal? Explain.
8. A 99 % interval for $\mu$ is $(18.0,\ 24.0)$. State the decision for $H_0$: $\mu=25$, $H_1$: $\mu\ne25$ at the 1 % level.

## Self-check answers

1. 16 is greater than 15.8, so 16 lies outside the interval. The 95 % interval matches a two-tailed test at 5 %, so reject $H_0$ at the 5 % level. (M1, A1)
2. 12 is less than 12.4, so 12 lies outside the interval. Reject $H_0$ at the 5 % level. (M1, A1)
3. $\mu$ is a fixed number and the interval is fixed once the sample is taken, so it is not a probability statement about this interval. The 95 % refers to the method: about 95 % of intervals made this way contain $\mu$. (E1, E1)
4. Yes. The whole 95 % interval lies above 30. The 90 % interval (matching a 5 % one-tailed test) is narrower and so also lies above 30, so reject $H_0$: $\mu=30$ against $H_1$: $\mu>30$ at the 5 % level. (E1, E1)
5. Width is proportional to $\frac{1}{\sqrt n}$. With $n=100$ instead of 25, $\sqrt n$ doubles, so the width halves: $4.70$ becomes $2.35$. (M1, A1)
6. 99 %. (B1)
7. No. Overlapping intervals are only a rough guide. The population means may differ or may be equal; a formal test or an interval for the difference is needed to decide. (E1, E1)
8. 25 lies outside $(18.0,\ 24.0)$. The 99 % interval matches a two-tailed test at 1 %, so reject $H_0$ at the 1 % level. (M1, A1)
