**Specification:** OCR A Level Mathematics A H240 — 2.05a Language of hypothesis testing (Statistical hypothesis testing).

## What you need to know

**Analogy:** a hypothesis test is like a court trial. The court assumes the person is innocent ($H_0$) until the evidence is strong enough to say "guilty beyond reasonable doubt" (reject $H_0$). If the evidence is weak, the court says "not proven", which is not the same as "innocent".

### 1. Population, parameter, sample, statistic

A **population** is the whole group you want to know about (all voters in a city, all bags of crisps from a factory). A **parameter** is a number that describes the whole population. You almost never know it.

A **sample** is the part of the population you measure. A **statistic** is a number calculated from the sample. It is used to estimate the parameter.

| Parameter (population) | Symbol | Statistic (sample) | Symbol |
|---|---|---|---|
| Proportion | $p$ | Proportion of successes | $\hat p = x/n$ |
| Mean | $\mu$ | Sample mean | $\bar x$ |
| Standard deviation | $\sigma$ | Sample standard deviation | $s$ |
| Correlation coefficient | $\rho$ | Sample correlation | $r$ |

A hypothesis is ALWAYS written about the **population parameter**, never about the sample statistic, because the sample has already been seen and is not in doubt.

### 2. The two hypotheses

1. The **null hypothesis**, $H_0$, is the statement of "no change" or "current value". It is the claim you assume is true until the evidence suggests otherwise. It always contains an **equals sign**: $p = 0.5$, $\mu = 12$, $\rho = 0$.
2. The **alternative hypothesis**, $H_1$, is what you are trying to find evidence for. It contains an inequality: $>$, $<$ or $\ne$ (never $\ge$, $\le$ or $=$).

The direction of $H_1$ decides the test:

| Form of $H_1$ | Name of test | Meaning |
|---|---|---|
| $p > p_0$ or $\mu > \mu_0$ | One-tailed (upper tail) | We suspect an increase |
| $p < p_0$ or $\mu < \mu_0$ | One-tailed (lower tail) | We suspect a decrease |
| $p \ne p_0$ or $\mu \ne \mu_0$ | Two-tailed | We suspect a change in either direction |

The alternative comes from the **question wording**: "has the proportion increased?" gives $>$. "Has the mean changed?" gives $\ne$.

### 3. Test statistic, significance level, critical region

A **test statistic** is the single number from the sample that measures how far the data are from $H_0$. Examples: the number of successes $X$, the sample mean $\bar x$, the correlation coefficient $r$, or the standardised value $z$.

The **significance level**, written $\alpha$, is the probability of rejecting $H_0$ when it is actually true. It is a false-alarm rate. Common values are 5% ($\alpha = 0.05$), 1% ($\alpha = 0.01$) and 10% ($\alpha = 0.10$).

The **critical region** is the set of values of the test statistic that are unlikely enough to reject $H_0$. The boundary value is the **critical value**. The remaining values form the **acceptance region**.

- One-tailed test: the whole of $\alpha$ goes in one tail.
- Two-tailed test: $\alpha$ is split between the two tails, so each tail has probability $\alpha/2$ (for example 0.025 each when $\alpha = 0.05$).

### 4. The p-value

The **p-value** is the probability, assuming $H_0$ is true, of getting a result at least as extreme as the observed one. For an upper-tail test with observed value $x$, the p-value is $P(X \ge x)$. For a two-tailed symmetric test it is twice the smaller tail probability.

- If the p-value is **less than or equal to** $\alpha$, reject $H_0$.
- If the p-value is **greater than** $\alpha$, do not reject $H_0$.

### 5. The routine (always the same seven steps)

1. Define the population parameter in words and with a symbol.
2. State $H_0$ and $H_1$ (decide one-tailed or two-tailed).
3. State the distribution of the test statistic under $H_0$ (for example $X \sim B(n, p_0)$).
4. Choose the significance level (given in the question) and find the critical region or the p-value.
5. Calculate the test statistic from the sample.
6. Compare: is the statistic in the critical region, or is the p-value $\le \alpha$?
7. State the conclusion in context, using the words "sufficient evidence" or "insufficient evidence".

### 6. Conclusions that earn the marks

- Reject $H_0$: "There is **sufficient evidence at the 5% significance level** to conclude that $p > 0.5$: the coin is biased towards heads."
- Do not reject $H_0$: "There is **insufficient evidence at the 5% significance level** to conclude that the coin is biased; the data are consistent with $p = 0.5$."
- Never write "we accept $H_0$", "we prove $H_0$" or "we prove $H_1$". A test only weighs evidence.
- The significance level is a probability about the test, not about the hypothesis: it is the chance of rejecting a true $H_0$.

## Key terms

| Term | Meaning |
|---|---|
| Population | The whole group being studied |
| Parameter | A number describing a whole population, such as $p$, $\mu$ or $\rho$ |
| Sample | The subset of the population whose data are collected |
| Statistic | A number calculated from a sample, used to estimate a parameter |
| Null hypothesis $H_0$ | The assumed "no change" claim, always an equality about the parameter |
| Alternative hypothesis $H_1$ | The claim you are looking for evidence of, using $>$, $<$ or $\ne$ |
| Significance level $\alpha$ | The probability of rejecting $H_0$ when $H_0$ is true |
| One-tailed test | A test where the critical region is in one tail only |
| Two-tailed test | A test where $\alpha$ is split equally between both tails |
| Test statistic | The value calculated from the sample and compared with the critical region |
| Critical region | The set of test-statistic values for which $H_0$ is rejected |
| Critical value | The boundary value of the critical region |
| p-value | Probability, if $H_0$ is true, of a result at least as extreme as observed |
| Conclusion in context | A sentence about the real situation, using "sufficient/insufficient evidence" |

## Worked examples

### Example 1 — Writing hypotheses (3 marks)

Write $H_0$ and $H_1$ for each situation. Define any symbol you use.

(a) A coin is suspected of being biased towards heads. (b) A machine fills bags with a mean of 500 g and a worker claims the mean has changed. (c) The proportion of faulty items used to be 10%; a manager claims it has fallen.

**Solution**

1. (a) Let $p$ be the probability that a spin of the coin gives heads. $H_0: p = 0.5$, $H_1: p > 0.5$ (one-tailed). (1 mark for parameter defined, 1 mark each hypothesis) (M1)(A1)
2. (b) Let $\mu$ be the population mean mass of a bag in grams. $H_0: \mu = 500$, $H_1: \mu \ne 500$ (two-tailed, because "changed" can mean either way). (M1)(A1)
3. (c) Let $p$ be the population proportion of faulty items. $H_0: p = 0.1$, $H_1: p < 0.1$ (one-tailed, "fallen"). (M1)(A1)

### Example 2 — A full test with a p-value (5 marks)

A coin is spun 20 times and lands on heads 15 times. Test at the 5% significance level whether the coin is biased towards heads.

**Solution**

1. Let $p$ be the population probability that the coin lands on heads. (1 mark)
2. $H_0: p = 0.5$ against $H_1: p > 0.5$. (1 mark)
3. Under $H_0$, the number of heads $X \sim B(20, 0.5)$. (1 mark)
4. p-value $= P(X \ge 15) = \sum_{k=15}^{20} \binom{20}{k}(0.5)^k(0.5)^{20-k} = 0.0207$ (to 3 s.f.). (1 mark)
5. $0.0207 < 0.05$, so the result lies in the critical region: reject $H_0$. (1 mark)
6. There is sufficient evidence at the 5% significance level to conclude that the coin is biased towards heads. (1 mark)

### Example 3 — Interpreting a non-significant result (3 marks)

In a one-tailed test at the 5% level a student finds a p-value of 0.087. Write the conclusion and say what the 5% significance level means.

**Solution**

1. $0.087 > 0.05$, so do not reject $H_0$. (1 mark)
2. There is insufficient evidence at the 5% significance level to support the alternative hypothesis, so the data are consistent with $H_0$. (1 mark)
3. The 5% significance level is the probability of rejecting $H_0$ when it is true: if the test were repeated many times with $H_0$ true, about 5% of the results would wrongly reject it. (1 mark)

### Example 4 — Choosing the tail (2 marks)

A new drug is supposed to change the recovery rate, which is currently 60%. State the hypotheses and explain the choice of tail.

**Solution**

1. Let $p$ be the population recovery rate. $H_0: p = 0.6$, $H_1: p \ne 0.6$. (1 mark)
2. The word "change" allows the rate to go up or down, so both tails are needed: a two-tailed test with 2.5% in each tail at the 5% level. (1 mark)

## Exam technique and mark-scheme wording

- **Define the parameter in words.** The mark scheme needs to know what $p$, $\mu$ or $\rho$ means: "let $p$ be the probability that a seed germinates".
- **$H_0$ has an equality, $H_1$ has an inequality.** The mark scheme reads the direction of $H_1$ to select the correct critical region; a wrong tail makes the conclusion mark unobtainable.
- **State the distribution under $H_0$** exactly: "$X \sim B(20, 0.5)$ where $X$ is the number of heads". The value of $p$ in the distribution is the value in $H_0$.
- **Compare and decide explicitly.** Write "$0.0207 < 0.05$, so reject $H_0$". Do not leave the comparison to the marker.
- **Conclusion in context**: say what the result means for the real situation. Generic answers such as "reject $H_0$" alone do not get the context mark.
- **Command word "interpret the p-value"**: explain it as a probability conditional on $H_0$. "If $p = 0.5$, there is a 2.07% chance of getting 15 or more heads in 20 spins."
- **Command word "comment"**: an AO3 comment links the decision to the model or to the consequence of the decision, for example "the evidence suggests the coin is biased, so it should not be used for a fair game".
- **Allow / do not accept** points: allow "not enough evidence" or "insufficient evidence to reject $H_0$"; do not accept "accept $H_0$", "prove $H_0$", or "the probability that $H_0$ is true is 0.05".

## Common examiner mistakes

1. Writing hypotheses about the sample statistic ("$H_0: \bar x = 50$"). Wrong: hypotheses use the population parameter ("$H_0: \mu = 50$").
2. Using an equality in $H_1$ ("$H_1: p = 0.5$") or a "$\ge$" sign. Wrong: $H_1$ uses $>$, $<$ or $\ne$ only.
3. Choosing the wrong tail from the wording. Wrong: read "increased" as $>$ and "changed" as $\ne$.
4. Saying "we accept $H_0$". Wrong: say "there is insufficient evidence to reject $H_0$" or "the data are consistent with $H_0$".
5. Saying "there is a 5% chance that $H_0$ is true". Wrong: the significance level is the probability of rejecting $H_0$ when it is true.
6. Splitting the significance level for a one-tailed test. Wrong: only a two-tailed test halves $\alpha$.
7. Giving a conclusion with no context. Wrong: say what $p$, $\mu$ or $\rho$ refers to in the question.
8. Writing "$H_0: p > 0.5$" as the null hypothesis. Wrong: $H_0$ is always the equality $p = 0.5$.

## Self-check quiz

1. Define the terms *population parameter* and *sample statistic*, and give one example of each.
2. A die is suspected of being biased towards showing a 6. Write $H_0$ and $H_1$, defining any symbol.
3. A test gives a p-value of 0.037 at the 1% significance level. Write the decision and the conclusion in context (a claim that battery life has increased).
4. Explain what a *critical region* is.
5. For a two-tailed test at the 10% significance level, what is the probability in each tail?
6. A student writes: "Since the p-value is greater than 0.05 we accept $H_0$." State the mistake and write a better sentence.
7. A quality control manager says "there is a 5% chance the null hypothesis is true". Explain why this is wrong and what the 5% significance level actually means.
8. In a one-tailed test the critical region is $X \ge 15$ for $X \sim B(20, 0.5)$. A sample gives $X = 14$. State the decision and explain why the p-value must be greater than 0.05.

```youtube
id: 4FlUlpSKY_s
title: Hypothesis Testing
channel: Maths Genie
```

## Self-check answers

1. A parameter is a number describing the whole population (for example the population mean $\mu$); a statistic is a number calculated from a sample (for example the sample mean $\bar x$). (2 marks)
2. Let $p$ be the probability a spin of the die shows a 6. $H_0: p = \frac16$, $H_1: p > \frac16$ (one-tailed). (2 marks)
3. $0.037 > 0.01$, so do not reject $H_0$. There is insufficient evidence at the 1% significance level to conclude that the mean battery life has increased. (2 marks)
4. The set of values of the test statistic for which $H_0$ is rejected. It is chosen so that, if $H_0$ is true, the probability of the statistic falling in it is at most the significance level. (2 marks)
5. $10\% \div 2 = 5\%$ in each tail, so 0.05 in each tail. (1 mark)
6. The mistake is "accept $H_0$"; a test never proves $H_0$. Better: "Since the p-value is greater than 0.05, there is insufficient evidence to reject $H_0$ at the 5% significance level." (2 marks)
7. The significance level is a conditional probability: it is $P(\text{reject } H_0 \mid H_0 \text{ true})$, not $P(H_0 \text{ true})$. If $H_0$ is true, about 5% of samples would lead to a wrong rejection. (2 marks)
8. $14 < 15$, so 14 is not in the critical region: do not reject $H_0$. Since $P(X \ge 15) \le 0.05$ and $P(X \ge 14) > 0.05$, the p-value for $X = 14$ is $P(X \ge 14) = 0.0577 > 0.05$. (2 marks)
