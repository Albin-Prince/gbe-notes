**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SB5.

## What you need to know

A hypothesis test for a Poisson mean decides whether an observed count gives evidence that the mean rate $\lambda$ has changed from a stated value. The test compares the observed count with what the Poisson distribution with the null value of $\lambda$ would predict.

**Analogy:** a shop counts customers arriving in an hour on a normally quiet day, where the average is 10. If 15 arrive, is that just a busy hour at random, or has something changed? The test asks: if the average were still 10, how likely is a count as extreme as 15? If that is unlikely, the shop has evidence the average has changed.

### 1. The hypotheses

- $H_0$: $\lambda=\lambda_0$, where $\lambda_0$ is the stated mean number of events in the chosen interval.
- $H_1$: one of
  - $\lambda>\lambda_0$ (upper tail: testing for an increase),
  - $\lambda<\lambda_0$ (lower tail: testing for a decrease),
  - $\lambda\ne\lambda_0$ (two-tailed: testing for any change).

Write the hypotheses in words as well, using the context: "$H_0$: the mean number of calls per hour is 1.8".

### 2. The test statistic and its distribution under the null hypothesis

The test statistic is $X$, the number of events observed in the chosen interval (one observation unless the question says otherwise). Under $H_0$, $X\sim\mathrm{Po}(\lambda_0)$ for that interval.

1. **Scale the null rate to the interval used.** If $H_0$ says 4 events per hour and you observe for 2 hours, then under $H_0$ the interval mean is $\lambda_0=4\times2=8$ and $X\sim\mathrm{Po}(8)$.
2. State the significance level $\alpha$, usually 5 % or 1 %.

### 3. The p-value method

1. Find the probability of the observed value and all values at least as extreme, using the Poisson distribution under $H_0$.
   - Upper tail: $p=P(X\ge x)=1-P(X\le x-1)$.
   - Lower tail: $p=P(X\le x)$.
   - Two-tailed: double the smaller tail, or state the method you use (see below).
2. Compare $p$ with $\alpha$.
   - If $p\le\alpha$, reject $H_0$; the result is significant.
   - If $p>\alpha$, do not reject $H_0$; the result is not significant.
3. Write the conclusion in context.

### 4. The critical region method

1. Upper tail: the critical region is $X\ge c$, where $c$ is the smallest integer with $P(X\ge c)\le\alpha$ under $H_0$.
2. Lower tail: the critical region is $X\le c$, where $c$ is the largest integer with $P(X\le c)\le\alpha$ under $H_0$.
3. Two-tailed at level $\alpha$: split the level, $\alpha/2$ for each tail, and find the critical regions from each tail separately. (Some mark schemes accept doubling the smaller tail probability; write down the rule you used.)
4. Reject $H_0$ if the observed value lies in the critical region.

Because $X$ takes whole-number values, the actual probability of a Type I error is usually slightly less than $\alpha$ (the test is conservative).

### 5. The Poisson assumptions and the conclusion

The test uses the Poisson model for $X$ under $H_0$, so the assumptions are: events occur singly and independently, at a constant average rate in the interval, and the probability of an event in a very small interval is proportional to its length. State the conclusion as evidence about the rate in context, for example: "Reject $H_0$. At the 5 % level there is sufficient evidence that the mean number of calls per hour has increased." If $H_0$ is not rejected: "There is insufficient evidence that $\lambda$ has changed."

## Key terms

| Term | Meaning |
| --- | --- |
| Null hypothesis $H_0$ | $\lambda=\lambda_0$: the stated value of the mean count per interval |
| Alternative hypothesis $H_1$ | What the test is looking for: $\lambda>\lambda_0$, $\lambda<\lambda_0$ or $\lambda\ne\lambda_0$ |
| Test statistic | The observed count $X$ in the chosen interval |
| Significance level $\alpha$ | The maximal accepted probability of rejecting a true $H_0$ |
| $p$-value | Probability, under $H_0$, of a result at least as extreme as the one observed |
| Critical region | Values of $X$ for which $H_0$ is rejected |
| Critical value $c$ | The boundary of the critical region, as an integer count |
| One-tailed test | Alternative with $\lambda>\lambda_0$ or $\lambda<\lambda_0$ |
| Two-tailed test | Alternative with $\lambda\ne\lambda_0$; level split between tails |
| Scaled $\lambda_0$ | Null parameter for the interval: rate multiplied by the interval length |
| Actual significance level | $P(X\text{ in critical region}\mid H_0\text{ true})$, which may be below $\alpha$ |
| Conclusion in context | A sentence about the rate, not about the number $X$ |

## Worked examples

### Example 1: upper-tail test (6 marks)

Historically, calls to a support line arrive at a Poisson rate of 1.8 per hour. After a new website, 6 calls arrived in one randomly chosen hour. Test at the 5 % level whether the rate has increased.

1. $H_0$: $\lambda=1.8$ per hour; $H_1$: $\lambda>1.8$ per hour, where $\lambda$ is the mean calls per hour (B1).
2. Under $H_0$, $X\sim\mathrm{Po}(1.8)$ for one hour and the observed count is $x=6$ (B1).
3. Find the critical region: $P(X\ge5)=1-P(X\le4)=0.0364\le0.05$ and $P(X\ge4)=0.1087>0.05$, so the critical region is $X\ge5$ (M1, A1).
4. The observed value 6 lies in the critical region (equivalently $p=P(X\ge6)=0.0104<0.05$), so reject $H_0$ (M1).
5. At the 5 % level there is sufficient evidence that the mean number of calls per hour has increased (A1).

### Example 2: two-tailed test (6 marks)

The number of flaws on a roll of fabric was modelled as Poisson with mean 5 per roll. A new supplier claims the rate may differ. In one roll, 12 flaws are found. Test at the 5 % level.

1. $H_0$: $\lambda=5$ per roll; $H_1$: $\lambda\ne5$ per roll (B1).
2. Under $H_0$, $X\sim\mathrm{Po}(5)$ and $x=12$ (B1).
3. Two-tailed at 5 %: use 2.5 % in each tail. Lower tail: $P(X\le0)=0.00674\le0.025$, $P(X\le1)=0.0404>0.025$, so reject for $X\le0$.
4. Upper tail: $P(X\ge11)=0.0137\le0.025$, $P(X\ge10)=0.0318>0.025$, so reject for $X\ge11$ (M1, A1).
5. The observed value 12 is in the critical region (equivalently $p=2\times P(X\ge12)=2\times0.00545=0.0109<0.05$), so reject $H_0$ (M1).
6. At the 5 % level there is sufficient evidence that the mean number of flaws per roll has changed (A1).

### Example 3: scaling the interval (6 marks)

A shop's customer rate is stated as 4 per hour. In a randomly chosen 2-hour period, 15 customers arrive. Test at the 5 % level whether the mean rate has increased.

1. $H_0$: $\lambda=4$ per hour; $H_1$: $\lambda>4$ per hour (B1).
2. For 2 hours the null mean is $\lambda_0=4\times2=8$, so under $H_0$, $X\sim\mathrm{Po}(8)$ and $x=15$ (M1, A1).
3. $P(X\ge15)=1-P(X\le14)=0.0173$ under $\mathrm{Po}(8)$ (M1).
4. $0.0173<0.05$, so reject $H_0$ (the critical region is $X\ge14$, since $P(X\ge14)=0.0342\le0.05$) (A1).
5. At the 5 % level there is sufficient evidence that the mean customer rate has increased above 4 per hour (A1).

### Example 4: two-tailed test that does not reject (5 marks)

A machine produces a Poisson count with mean 3 per batch. A batch gives a count of 1. Test at the 5 % level whether the mean has changed.

1. $H_0$: $\lambda=3$; $H_1$: $\lambda\ne3$. Under $H_0$, $X\sim\mathrm{Po}(3)$ (B1).
2. Two-tailed 5 %: 2.5 % per tail. Lower: $P(X\le0)=0.0498>0.025$, so there is no lower critical region; upper: $P(X\ge8)=0.0119\le0.025$, $P(X\ge7)=0.0335>0.025$, so reject only for $X\ge8$ (M1, A1).
3. $x=1$ is not in the critical region; or $p=2\times P(X\le1)=2\times0.199=0.398>0.05$ (M1).
4. At the 5 % level there is insufficient evidence that the mean has changed (A1).

## Exam technique and mark-scheme wording

- Write both hypotheses in terms of $\lambda$ with the interval stated: "$H_0$: $\lambda=1.8$ per hour". A hypothesis on the wrong interval loses the mark.
- Show the scaling explicitly: "for 2 hours, $\lambda_0=4\times2=8$".
- State the null distribution: "$X\sim\mathrm{Po}(8)$ under $H_0$". This is usually a B mark.
- Show the tail probability you compared with $\alpha$: write "$P(X\ge6)=0.0104<0.05$" before the decision. A bare "reject" without a justified probability loses marks.
- For two-tailed tests, say what rule you used ("2.5 % in each tail" or "double the smaller tail").
- The final mark is for the **conclusion in context**: "There is sufficient evidence that the mean rate has increased." Do not write "accept $H_1$" and do not write the conclusion about $X$ alone.
- If $H_0$ is not rejected, say "insufficient evidence that ...", not "the rate is unchanged".
- Conclusions must be in context: mention calls per hour, flaws per roll or customers, as appropriate.

## Common examiner mistakes

1. Not scaling the null rate to the interval: testing 15 against $\mathrm{Po}(4)$ instead of $\mathrm{Po}(8)$. Correct: multiply the rate by the interval length.
2. Using the sample mean as the test statistic when one observation is available. Correct: the test statistic is the observed count $X$, and under $H_0$ it is $\mathrm{Po}(\lambda_0)$.
3. Comparing the wrong tail probability: for $P(X\ge x)$ use $1-P(X\le x-1)$, not $1-P(X\le x)$.
4. Using $\alpha$ in both tails of a two-tailed test at level $\alpha$. Correct: use $\alpha/2$ in each tail.
5. Forgetting the whole-number nature of $X$: the critical value is the first integer that makes the tail probability at most $\alpha$.
6. Concluding "the mean has not changed" when $H_0$ is not rejected. Correct: "there is insufficient evidence that the mean has changed".
7. Writing "accept $H_0$". Preferred wording: "do not reject $H_0$".
8. Not stating the distribution of $X$ under $H_0$ or not writing the probability value compared with $\alpha$.

## Self-check quiz

1. State the null and alternative hypotheses for testing whether the mean rate of a Poisson process has increased from 2.5 per minute.
2. For $H_0$: $\lambda=2$, $H_1$: $\lambda>2$ at the 5 % level, find the critical region for a single observation.
3. For $H_0$: $\lambda=2$, $H_1$: $\lambda>2$, a single observation gives $x=5$. Find the $p$-value and state the decision at the 5 % level.
4. For $H_0$: $\lambda=3$, $H_1$: $\lambda<3$ at the 5 % level, find the critical region for a single observation.
5. For $H_0$: $\lambda=5$, $H_1$: $\lambda\ne5$ at the 5 % level, find the critical regions for a single observation.
6. A Poisson rate is stated as 2 per hour. In 3 hours, 12 events are observed. Under $H_0$: rate 2 per hour with $H_1$: rate greater, find the null distribution of the count and the $p$-value, and state the decision at the 5 % level.
7. Write the conclusion in context for question 6.
8. Explain the error in testing an observed count of 15 in 2 hours against $\mathrm{Po}(4)$ when the stated rate is 4 per hour.

```youtube
id: 48gjjjaCVYw
title: How To do a Hypothesis Test : Poisson Distribution : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $H_0$: $\lambda=2.5$ per minute; $H_1$: $\lambda>2.5$ per minute. (B1, B1)
2. $X\sim\mathrm{Po}(2)$ under $H_0$. $P(X\ge6)=0.0166\le0.05$, $P(X\ge5)=0.0527>0.05$, so the critical region is $X\ge6$. (M1, A1)
3. $p=P(X\ge5)=1-P(X\le4)=0.0527>0.05$, so do not reject $H_0$; there is insufficient evidence of an increase. (M1, A1)
4. $P(X\le0)=0.0498\le0.05$, $P(X\le1)=0.199>0.05$, so the critical region is $X=0$ (that is $X\le0$). (M1, A1)
5. Two-tailed 5 %: 2.5 % in each tail. Lower: $P(X\le0)=0.00674\le0.025$, so $X\le0$; upper: $P(X\ge11)=0.0137\le0.025$, $P(X\ge10)=0.0318>0.025$, so $X\ge11$. Critical regions $X\le0$ or $X\ge11$. (M1, A1)
6. Over 3 hours $\lambda=2\times3=6$, so under $H_0$ the count $X\sim\mathrm{Po}(6)$. $p=P(X\ge12)=0.0201$. Since $0.0201<0.05$, reject $H_0$. (B1, M1, A1)
7. At the 5 % level there is sufficient evidence that the mean rate has increased above 2 events per hour. (A1)
8. The rate must be scaled to the 2-hour interval: $\lambda_0=4\times2=8$, so the count should be compared with $\mathrm{Po}(8)$. Comparing with $\mathrm{Po}(4)$ understates the mean under $H_0$ and inflates the evidence against $H_0$. (M1, E1)
