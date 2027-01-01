**Specification:** OCR A Level Mathematics A H240 — 2.05g Hypothesis test using Pearson's correlation coefficient (Statistical hypothesis testing).

## What you need to know

**Analogy:** two dice thrown at random will sometimes look linked just by luck. The test asks: is the sample correlation $r$ too large to be luck, given the sample is only $n$ pairs? The critical value is the "too large to be luck" bar for that sample size.

### 1. The parameter and the hypotheses

The population correlation coefficient is written $\rho$ (the Greek letter rho). It measures the linear correlation between the two variables in the **whole population**. The sample correlation $r$ estimates it.

- $H_0: \rho = 0$ — there is no linear correlation in the population.
- $H_1: \rho > 0$ (positive correlation), $\rho < 0$ (negative correlation) or $\rho \ne 0$ (any linear correlation).

$H_0$ here is always $\rho = 0$: the test checks whether the correlation could be zero. Use $H_1: \rho \ne 0$ if the question says "is there a linear correlation?" or "any association?". Use $>$ or $<$ if the question says "positive" or "negative".

### 2. The test statistic and the critical value

The test statistic is the sample correlation coefficient $r$, calculated by

$$r = \frac{S_{xy}}{\sqrt{S_{xx} S_{yy}}}.$$

The **critical values** of $r$ come from a table for the sample size $n$ and the significance level. Typical values are shown below (a question will give you the value it needs).

| $n$ | 5% one-tailed | 5% two-tailed | 1% one-tailed | 1% two-tailed |
|---|---|---|---|---|
| 8 | 0.621 | 0.707 | 0.788 | 0.834 |
| 10 | 0.549 | 0.632 | 0.715 | 0.765 |
| 12 | 0.497 | 0.576 | 0.658 | 0.708 |
| 15 | 0.441 | 0.514 | 0.592 | 0.641 |
| 20 | 0.378 | 0.444 | 0.505 | 0.561 |

### 3. The decision rule

1. Upper-tail test ($H_1: \rho > 0$): reject $H_0$ if $r > c$, where $c$ is the one-tailed critical value.
2. Lower-tail test ($H_1: \rho < 0$): reject $H_0$ if $r < -c$.
3. Two-tailed test ($H_1: \rho \ne 0$): reject $H_0$ if $\lvert r \rvert > c$, where $c$ is the two-tailed critical value.

Because the critical value depends on $n$, the same value of $r$ can be significant for a large sample and not significant for a small one. A larger sample gives stronger evidence.

### 4. The routine

1. Define $\rho$ in words: the population linear correlation coefficient between ... and ...
2. State $H_0: \rho = 0$ and $H_1$ with the correct tail.
3. State the sample size $n$ and the significance level.
4. Find or quote the critical value for that $n$, level and tail.
5. Calculate $r$ from the data (or use the value given).
6. Compare and decide: reject $H_0$ or do not reject $H_0$.
7. Write the conclusion in context, at the stated significance level.

### 5. Assumptions and interpretation

1. The data are a random sample of pairs from a population where the two variables are approximately bivariate normal.
2. The sample must contain enough pairs for the test to have meaning; a handful of points gives a weak test.
3. Rejecting $H_0$ gives evidence of a **linear** relationship, not proof of **causation**.
4. Do not extrapolate: the correlation may not hold outside the range of data collected.

### 6. Worked numbers you can check

For $n = 10$ the 5% two-tailed critical value is 0.632. If $r = 0.75$, then $0.75 > 0.632$, so reject $H_0$. For $n = 8$ the same 5% two-tailed critical value is 0.707, and $r = 0.6$ gives $0.6 < 0.707$, so do not reject $H_0$.

## Key terms

| Term | Meaning |
|---|---|
| $\rho$ | Population product-moment correlation coefficient |
| $r$ | Sample product-moment correlation coefficient, used as the test statistic |
| $H_0: \rho = 0$ | The null hypothesis: no linear correlation in the population |
| One-tailed test | $H_1: \rho > 0$ or $\rho < 0$; one critical value $c$ from the table |
| Two-tailed test | $H_1: \rho \ne 0$; compare $\lvert r \rvert$ with the two-tailed critical value |
| Critical value of $r$ | The table value for the sample size $n$ and significance level |
| Rejection condition | $r > c$, $r < -c$, or $\lvert r \rvert > c$ depending on the tail |
| Sample size $n$ | Number of pairs of data; larger $n$ gives a smaller critical value |
| Linear relationship | A straight-line association between the two variables |
| Bivariate normal | A two-variable normal model assumed for the test |
| Causation | A change in one variable directly causes a change in the other |
| Conclusion in context | A sentence about the linear relationship between the named variables at the stated significance level |

## Worked examples

### Example 1 — Two-tailed test (5 marks)

For 10 pairs of data, the sample correlation coefficient is $r = 0.75$. Test at the 5% level whether there is a linear correlation between the two variables. The 5% two-tailed critical value for $n = 10$ is 0.632.

**Solution**

1. Let $\rho$ be the population correlation coefficient between the two variables. $H_0: \rho = 0$, $H_1: \rho \ne 0$. (1 mark)
2. The sample size is $n = 10$ and the 5% two-tailed critical value is 0.632. (1 mark)
3. $\lvert r \rvert = 0.75 > 0.632$, so the statistic lies in the critical region. (1 mark)
4. Reject $H_0$. (1 mark)
5. There is sufficient evidence at the 5% significance level of a linear correlation between the two variables. (1 mark)

### Example 2 — One-tailed test, negative correlation (5 marks)

For 12 pairs of data, $r = -0.62$. A researcher claims that the correlation is negative. Test at the 5% level. The 5% one-tailed critical value for $n = 12$ is 0.497.

**Solution**

1. Let $\rho$ be the population correlation coefficient. $H_0: \rho = 0$, $H_1: \rho < 0$. (1 mark)
2. Critical value $c = 0.497$; reject $H_0$ if $r < -0.497$. (1 mark)
3. $r = -0.62 < -0.497$, so reject $H_0$. (1 mark)
4. There is sufficient evidence at the 5% significance level that the population correlation is negative: (1 mark)
5. as the first variable increases, the second tends to decrease. (1 mark)

### Example 3 — Not significant (5 marks)

For 8 pairs of data, $r = 0.6$. A student claims there is positive correlation. Test at the 5% level. The 5% one-tailed critical value for $n = 8$ is 0.621 and the two-tailed value is 0.707.

**Solution**

1. Let $\rho$ be the population correlation coefficient. $H_0: \rho = 0$, $H_1: \rho > 0$ (the claim is positive correlation). (1 mark)
2. One-tailed 5% critical value $c = 0.621$. (1 mark)
3. $r = 0.6 < 0.621$, so $r$ is not in the critical region. (1 mark)
4. Do not reject $H_0$. (1 mark)
5. There is insufficient evidence at the 5% level of positive linear correlation. (1 mark)

### Example 4 — Changing the level and the tail (5 marks)

A sample of 10 pairs gives $r = 0.75$. Compare the decisions at the 1% level for a one-tailed test ($H_1: \rho > 0$) and a two-tailed test ($H_1: \rho \ne 0$). The 1% critical values for $n = 10$ are 0.715 (one-tailed) and 0.765 (two-tailed).

**Solution**

1. One-tailed: $0.75 > 0.715$, so reject $H_0$. There is evidence at the 1% level of positive linear correlation. (2 marks)
2. Two-tailed: $\lvert r \rvert = 0.75 < 0.765$, so do not reject $H_0$. There is insufficient evidence at the 1% level of any linear correlation. (2 marks)
3. The two-tailed test splits the 1% between two tails, so it needs a larger $\lvert r \rvert$ to reject. The direction given by the one-tailed hypothesis makes rejection easier. (1 mark)

## Exam technique and mark-scheme wording

- **State $H_0: \rho = 0$**, not "$H_0: r = 0$". The hypothesis is about the population parameter $\rho$; $r$ is the sample statistic.
- **Quote the critical value with $n$ and the level**, for example "for $n = 10$, 5% two-tailed critical value 0.632". A mark is usually given for selecting the right column.
- **Compare correctly for one-tailed tests**: for $H_1: \rho < 0$ the rejection condition is $r < -c$, not $\lvert r \rvert > c$.
- **Do not double the significance level** for a one-tailed test, or halve it for a two-tailed test without saying so. Use the correct table column for the tail.
- **Conclusion marks**: "sufficient/insufficient evidence at the 5% significance level of a linear correlation/positive correlation/negative correlation between [variable 1] and [variable 2]".
- **AO3 evaluation**: correlation does not imply causation; a strong sample correlation from a small sample may not hold in the population; the test only detects **linear** association, so a curved relationship may be missed.
- **Allow / do not accept**: allow "there is a significant correlation" with the level stated; do not accept "proves a relationship" or "proves causation".

## Common examiner mistakes

1. Writing $H_0: r = 0$ or $H_0: \rho = 0.75$. Wrong: $H_0: \rho = 0$.
2. Using the two-tailed critical value when the claim is one-tailed ("positive correlation" uses the one-tailed column). Wrong: match the column to $H_1$.
3. For a negative one-tailed test, rejecting when $\lvert r \rvert > c$ even though $r > 0$. Wrong: the condition is $r < -c$.
4. Thinking the same critical value applies to every $n$. Wrong: the critical value depends on the sample size; quote the value for the given $n$.
5. Concluding "there is no correlation" after a non-significant result. Wrong: "there is insufficient evidence of a linear correlation".
6. Claiming causation from a rejected $H_0$. Wrong: the test gives evidence of a linear association only.
7. Forgetting to define $\rho$ in context. Wrong: say what the two variables are.
8. Splitting $\alpha$ for a one-tailed test or comparing with the wrong row of the table. Wrong: check the question wording for one tail or two.

## Self-check quiz

1. State the null hypothesis for a test of whether two variables are linearly correlated in the population, and explain why it is always this value.
2. For 15 pairs of data, the 5% two-tailed critical value is 0.514 and the 5% one-tailed value is 0.441. A sample gives $r = 0.48$. State the decision for a two-tailed test and for a one-tailed test with $H_1: \rho > 0$.
3. For 20 pairs of data, $r = -0.55$. Test at the 1% level whether the correlation is negative, given the 1% one-tailed critical value for $n = 20$ is 0.505.
4. For the same data ($n = 20$, $r = -0.55$), a two-tailed test at the 1% level uses critical value 0.561. State the decision and explain why it differs from question 3.
5. A student finds $r = 0.30$ for $n = 25$; the 5% two-tailed critical value is 0.396. Write the conclusion in context (two variables: hours of TV watched and test score).
6. Explain why a sample of 10 pairs with $r = 0.6$ may suggest a correlation even though it is not significant at the 5% level for a two-tailed test (critical value 0.632).
7. A significant correlation ($r = 0.88$, $n = 30$) is found between the number of books in a home and children's reading scores. State one reason why this does not show that buying books causes better reading.

```youtube
id: ZzgrbveHpGA
title: Correlation Hypothesis Testing
channel: Maths Genie
```

## Self-check answers

1. $H_0: \rho = 0$, where $\rho$ is the population linear correlation coefficient between the two variables. Zero is the value of "no linear correlation", which is the claim assumed until the data give evidence against it. (2 marks)
2. Two-tailed: $\lvert r \rvert = 0.48 < 0.514$, so do not reject $H_0$: insufficient evidence at the 5% level of any linear correlation. One-tailed ($H_1: \rho > 0$): $0.48 > 0.441$, so reject $H_0$: sufficient evidence at the 5% level of positive correlation. (3 marks)
3. $H_0: \rho = 0$, $H_1: \rho < 0$. Reject if $r < -0.505$. Since $-0.55 < -0.505$, reject $H_0$: sufficient evidence at the 1% level that the correlation is negative. (3 marks)
4. Two-tailed: $\lvert -0.55 \rvert = 0.55 < 0.561$, so do not reject $H_0$. The two-tailed test splits the 1% significance level between two tails, so it requires a larger $\lvert r \rvert$ than the one-tailed test. (3 marks)
5. $H_0: \rho = 0$, $H_1: \rho \ne 0$. $\lvert r \rvert = 0.30 < 0.396$, so do not reject $H_0$: there is insufficient evidence at the 5% level of a linear correlation between hours of TV watched and test score. (3 marks)
6. The critical value for $n = 10$ is large because with only 10 pairs, an $r$ of 0.6 can occur by chance fairly often. The sample is too small to give strong evidence; a larger sample with the same $r$ would be significant. (2 marks)
7. Correlation does not imply causation: families with more books may also differ in income, parental education or time spent reading with children, and any of these could explain the higher reading scores. (2 marks)
