**Specification:** OCR A Level Mathematics A H240 — 2.05b Hypothesis test for a binomial proportion (Statistical hypothesis testing).

## What you need to know

**Analogy:** a binomial test is a spinner with a weighted needle. $H_0$ says the needle lands on red $p_0$ of the time. You spin it $n$ times and count the reds. A count far out in the tail of what $p_0$ would normally produce is evidence that the needle's weight has changed.

### 1. When to use a binomial test

Use a binomial test when:

1. Each trial has exactly two outcomes, "success" and "failure".
2. The number of trials $n$ is fixed in advance.
3. The trials are independent.
4. Each trial has the same probability $p$ of success.

Data are then summarised by $X$, the number of successes, where $X \sim B(n, p)$.

### 2. The hypotheses

Let $p$ be the population proportion of successes.

- $H_0: p = p_0$ (the value claimed in the question).
- $H_1: p > p_0$ (increased), $p < p_0$ (decreased) or $p \ne p_0$ (changed).

Under $H_0$, the distribution of the test statistic is $X \sim B(n, p_0)$. Write this line down: every later calculation uses it.

The probability of exactly $r$ successes is

$$P(X = r) = \binom{n}{r} p_0^r (1-p_0)^{n-r}, \qquad \binom{n}{r} = \frac{n!}{r!(n-r)!}.$$

### 3. Finding the critical region

The critical region is the tail (or tails) whose total probability is at most $\alpha$.

1. For an upper-tail test at level $\alpha$: find the smallest integer $k$ such that $P(X \ge k) \le \alpha$. The critical region is $X \ge k$; the critical value is $k$. Every larger value is also in the region, and $P(X \ge k-1) > \alpha$.
2. For a lower-tail test: find the largest integer $k$ such that $P(X \le k) \le \alpha$. The critical region is $X \le k$.
3. For a two-tailed test at level $\alpha$: use $\alpha/2$ in each tail. Find the smallest $k_2$ with $P(X \ge k_2) \le \alpha/2$ and the largest $k_1$ with $P(X \le k_1) \le \alpha/2$. The critical region is $X \le k_1$ or $X \ge k_2$. The actual size of the critical region is $P(X \le k_1) + P(X \ge k_2)$, which is at most $\alpha$ but usually a little less.

You find these probabilities with your calculator's binomial cumulative distribution function (Binomial CD), or by adding terms with the formula above.

### 4. Using a p-value instead

1. Compute the tail probability at the observed value $x$: $P(X \ge x)$ for an upper-tail test, $P(X \le x)$ for a lower-tail test.
2. For a two-tailed test, take the smaller tail and double it: p-value $= 2P(X \le x)$ if $x$ is below the mean, or $2P(X \ge x)$ if $x$ is above the mean.
3. Reject $H_0$ if p-value $\le \alpha$; otherwise do not reject $H_0$.

The critical-region method and the p-value method always give the same decision when the critical region uses probability at most $\alpha$.

### 5. The full routine

1. Define $p$ in words (the population proportion of ...).
2. State $H_0$ and $H_1$ with the correct tail.
3. State $X \sim B(n, p_0)$ under $H_0$ and what $X$ counts.
4. Find the critical region (or p-value) at the given significance level.
5. Evaluate the test statistic $x$ from the data.
6. Compare and decide: reject $H_0$ or do not reject $H_0$.
7. Write the conclusion in context at the stated significance level.

### 6. Worked numbers you can check

For $X \sim B(20, 0.5)$: $P(X \ge 15) = 0.0207$ and $P(X \ge 14) = 0.0577$. So the 5% upper critical region is $X \ge 15$, because 0.0207 $\le$ 0.05 but 0.0577 $>$ 0.05.

## Key terms

| Term | Meaning |
|---|---|
| Trial | One repeat of the random experiment (one spin, one seed) |
| Success | The outcome being counted, not necessarily a "good" outcome |
| Population proportion $p$ | The true probability of success for the whole population |
| $X \sim B(n,p)$ | $X$ is the number of successes in $n$ independent trials with probability $p$ |
| Test statistic | Here the number of successes $X$ in the sample |
| Critical region | Values of $X$ for which $H_0$ is rejected |
| Critical value | The boundary count of the critical region, for example $k = 15$ |
| p-value | The probability of a count at least as extreme as the observed count, if $H_0$ is true |
| One-tailed test | Critical region in one tail, chosen from $>$ or $<$ in $H_1$ |
| Two-tailed test | Critical region split between both tails, each with probability at most $\alpha/2$ |
| Acceptance region | Values of $X$ not in the critical region |
| Conclusion in context | A sentence about the population proportion using "evidence" language |

## Worked examples

### Example 1 — Critical region, upper tail (5 marks)

A coin is suspected of being biased towards heads. In 20 spins, 15 heads appear. Stating the critical region, test at the 5% level.

**Solution**

1. Let $p$ be the probability a spin gives heads. $H_0: p = 0.5$, $H_1: p > 0.5$. (1 mark)
2. Under $H_0$, $X \sim B(20, 0.5)$ where $X$ is the number of heads. (1 mark)
3. $P(X \ge 15) = 0.0207 \le 0.05$ but $P(X \ge 14) = 0.0577 > 0.05$, so the critical region is $X \ge 15$ (critical value 15). (2 marks)
4. $15 \ge 15$, so 15 is in the critical region: reject $H_0$. (1 mark)
5. There is sufficient evidence at the 5% significance level that the coin is biased towards heads. (1 mark)

### Example 2 — p-value with 25 trials (5 marks)

18 of 25 seeds germinated. The supplier claims the germination rate is 50%. Test whether the rate is greater than 50% at the 5% level.

**Solution**

1. Let $p$ be the population germination rate. $H_0: p = 0.5$, $H_1: p > 0.5$. (1 mark)
2. Under $H_0$, $X \sim B(25, 0.5)$. (1 mark)
3. p-value $= P(X \ge 18) = 1 - P(X \le 17) = 0.0216$ (to 3 s.f.). (1 mark)
4. $0.0216 < 0.05$, so reject $H_0$. (1 mark)
5. There is sufficient evidence at the 5% level that the germination rate is greater than 50%. (1 mark)

Check: $P(X \ge 17) = 0.0539 > 0.05$, so the critical region at 5% is $X \ge 18$; the two methods agree.

### Example 3 — Two-tailed test (6 marks)

A machine produces components, 20% of which used to be defective. After a repair, 3 of 30 are defective. Test at the 5% level whether the defect rate has changed.

**Solution**

1. Let $p$ be the population proportion of defective components. $H_0: p = 0.2$, $H_1: p \ne 0.2$. (1 mark)
2. Under $H_0$, $X \sim B(30, 0.2)$, and each tail has probability at most $0.025$. (1 mark)
3. Lower tail: $P(X \le 1) = 0.0105 \le 0.025$ but $P(X \le 2) = 0.0442 > 0.025$, so $X \le 1$. (1 mark)
4. Upper tail: $P(X \ge 12) = 0.0095 \le 0.025$ but $P(X \ge 11) = 0.0256 > 0.025$, so $X \ge 12$. (1 mark)
5. The critical region is $X \le 1$ or $X \ge 12$. The observed value is $X = 3$, which is not in the critical region: do not reject $H_0$. (1 mark)
6. There is insufficient evidence at the 5% level that the defect rate has changed. (1 mark)

### Example 4 — Lower tail (4 marks)

Historically 25% of patients had a side effect. In a trial of 12 patients, none had the side effect. Test at the 5% level whether the side-effect rate has decreased.

**Solution**

1. Let $p$ be the population proportion with the side effect. $H_0: p = 0.25$, $H_1: p < 0.25$. (1 mark)
2. Under $H_0$, $X \sim B(12, 0.25)$. $P(X = 0) = 0.75^{12} = 0.0317 \le 0.05$, while $P(X \le 1) = 0.1584 > 0.05$. So the critical region is $X = 0$. (2 marks)
3. $X = 0$ is in the critical region: reject $H_0$. There is sufficient evidence at the 5% level that the side-effect rate has decreased. (1 mark)

Comment: the evidence rests on only 12 patients, so the result is weak in practice even though it is significant.

## Exam technique and mark-scheme wording

- **Binomial test marks** are typically: parameter defined and hypotheses stated (M1/A1), correct distribution $B(n, p_0)$ (M1), critical region or p-value correct (M1/A1), comparison and decision (A1), conclusion in context (A1).
- **Show the tail probability you compared.** Write "$P(X \ge 15) = 0.0207 < 0.05$" or "$P(X \ge 14) = 0.0577 > 0.05$". The mark scheme allows a correct critical value with supporting probability.
- **"Stating your hypotheses clearly"**: write both $H_0$ and $H_1$ using $p$ and define $p$ in words.
- **Calculator wording**: give probabilities to 3 or 4 significant figures and show the inequality. Do not round a boundary probability such as 0.0544 up or down to 0.05.
- **Two-tailed tests**: state the tail probability used ($\alpha/2 = 0.025$). Do not forget the lower tail.
- **AO3 comment marks**: "the test assumes the trials are independent and $p$ is constant; if the patients influence each other this model fails" or "a significant result from a small sample may not be practically important".
- **Allow / do not accept**: allow the p-value method or the critical-region method; do not accept a conclusion that does not mention the significance level or the population proportion.

## Common examiner mistakes

1. Using the sample proportion in the distribution. Wrong: under $H_0$ use the value in $H_0$: $X \sim B(n, p_0)$.
2. Forgetting to halve $\alpha$ for a two-tailed test. Wrong: use $\alpha/2 = 0.025$ in each tail when $\alpha = 0.05$.
3. Taking the wrong tail from the question ("has it decreased?" with $H_1: p > p_0$). Wrong: "decreased" gives $H_1: p < p_0$.
4. Treating $P(X = x)$ as the p-value. Wrong: for an upper tail use $P(X \ge x)$; for a lower tail use $P(X \le x)$.
5. Doubling the tail probability in a one-tailed test. Wrong: only two-tailed tests double the tail.
6. Saying "the probability that $H_0$ is true is 0.0207". Wrong: 0.0207 is the probability of the data assuming $H_0$ is true.
7. Concluding "the proportion is greater than 0.5" without the significance level or the context. Wrong: "there is sufficient evidence at the 5% level that the proportion of seeds that germinate exceeds 0.5".
8. Quoting a critical region found with the wrong $n$ or $p_0$. Wrong: recheck $n$ and $p_0$ against the question.

## Self-check quiz

1. State the four conditions needed for a binomial model to be appropriate.
2. For $X \sim B(20, 0.3)$, find the 5% upper-tail critical region. Use $P(X \ge 10) = 0.0480$ and $P(X \ge 9) = 0.1133$.
3. A coin is spun 18 times and shows 13 heads. Test at the 5% level whether it is biased towards heads. Use $P(X \ge 13) = 0.0481$ and $P(X \ge 12) = 0.1189$ where $X \sim B(18, 0.5)$, and state the critical region.
4. For $X \sim B(15, 0.5)$, write down the 5% two-tailed critical region. Use $P(X \le 3) = 0.0176$ and $P(X \le 4) = 0.0592$.
5. In a two-tailed test with $X \sim B(30, 0.2)$ and observed value $X = 3$, the critical region is $X \le 1$ or $X \ge 12$. State the decision and the conclusion in context (a change in the proportion of defective items).
6. A student writes: "Under $H_0$, $X \sim B(20, 0.35)$" after observing 7 successes in 20 trials when testing $H_0: p = 0.3$. State the mistake.
7. For $X \sim B(12, 0.25)$, test $H_0: p = 0.25$ against $H_1: p \ne 0.25$ at the 5% level using the p-value method, given $X = 1$. Use $P(X \le 1) = 0.1584$.

```youtube
id: B6i-NjhNbNY
title: Hypothesis Testing (Binomial) - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. A fixed number $n$ of trials; each trial has two outcomes (success or failure); trials are independent; the probability $p$ of success is constant for each trial. (2 marks)
2. $P(X \ge 10) = 0.0480 \le 0.05$ and $P(X \ge 9) = 0.1133 > 0.05$, so the critical region is $X \ge 10$ (critical value 10). (2 marks)
3. $H_0: p = 0.5$, $H_1: p > 0.5$, $X \sim B(18, 0.5)$. Since $P(X \ge 13) = 0.0481 \le 0.05$ and $P(X \ge 12) = 0.1189 > 0.05$, the critical region is $X \ge 13$. Observed $13 \ge 13$, so reject $H_0$: there is sufficient evidence at the 5% level that the coin is biased towards heads. (4 marks)
4. Each tail has probability at most 0.025. Lower tail: $X \le 3$ since $0.0176 \le 0.025$ and $0.0592 > 0.025$. By symmetry the upper tail is $X \ge 12$. Critical region: $X \le 3$ or $X \ge 12$. (2 marks)
5. $X = 3$ lies between 1 and 12, so do not reject $H_0$. There is insufficient evidence at the 5% level that the proportion of defective items has changed. (2 marks)
6. Under $H_0$ the success probability is 0.3, not the observed proportion $7/20 = 0.35$. It should be $X \sim B(20, 0.3)$. (1 mark)
7. $X = 1$ is below the mean $12 \times 0.25 = 3$, so the smaller tail is $P(X \le 1) = 0.1584$. Two-tailed p-value $= 2 \times 0.1584 = 0.3168 > 0.05$, so do not reject $H_0$: insufficient evidence at the 5% level that the proportion differs from 0.25. (3 marks)
