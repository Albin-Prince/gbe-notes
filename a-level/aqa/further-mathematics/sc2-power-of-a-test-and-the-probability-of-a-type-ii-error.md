**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SC2.

## What you need to know

The **power** of a test is the probability that it correctly rejects $H_0$ when $H_0$ is false. Because $H_0$ being false does not say what the true value is, power is always calculated for a **specified alternative value** of the parameter. The probability of a Type II error is written $\beta$, and power $=1-\beta$.

**Analogy:** a metal detector that beeps on a coin-sized lump of metal but stays silent on a coin-sized lump of plastic has power when the true object is metal. The power depends on what the true object is (a large lump is easier to detect than a small one), so "power" only makes sense when you say what is really there.

### 1. Definitions

- A **Type II error** is failing to reject $H_0$ when $H_0$ is false.
- For a specified alternative value of the parameter:
$$\beta=P(\text{Type II error})=P(\text{test statistic not in critical region}\mid H_1\text{ true with that value}).$$
- The **power** of the test at that value is
$$\text{power}=1-\beta=P(\text{test statistic in critical region}\mid H_1\text{ true with that value}).$$

A test with high power is good at detecting a real change. Power is never a single fixed number for a test: it changes with the alternative value.

### 2. Method for a discrete one-tailed test

1. Write down the critical region of the test (from $H_0$ and the significance level).
2. Pick the specified alternative value of the parameter under $H_1$.
3. Compute the probability of **not** being in the critical region using the distribution with that alternative parameter. This is $\beta$.
4. Subtract from 1: power $=1-\beta$.
5. State the power as a probability or percentage, in context.

For a two-tailed test the critical region has two parts, so power $=$ probability of falling in either part under the alternative value.

### 3. What changes the power

1. **Distance from $H_0$.** The further the true value is from the null value, the larger the power.
2. **Significance level $\alpha$.** A larger $\alpha$ gives a larger critical region, so power increases; but then the probability of a Type I error also increases.
3. **Sample size or amount of data.** More observations (a larger $n$, or a longer observation period for a count) make the test sharper, so power increases.
4. **One-tailed or two-tailed.** For the same $\alpha$ and the same true value, a two-tailed test puts half of $\alpha$ in the relevant tail, so the critical value moves further out and its power to detect that directional change is lower than a one-tailed test's power.

### 4. Power curve and the link to SC1

Plotting power against the alternative value gives a power curve that rises as the true value moves away from $\lambda_0$. The probability of a Type I error is fixed by the critical region (SC1); the probability of a Type II error and the power describe what happens when $H_0$ is false.

## Key terms

| Term | Meaning |
| --- | --- |
| Power | Probability of rejecting $H_0$ when a specified alternative value is true |
| $\beta$ | Probability of a Type II error for the specified alternative value |
| Type II error | Not rejecting $H_0$ when $H_0$ is false |
| Specified alternative value | The value of the parameter assumed under $H_1$ when power is calculated |
| Critical region | Values of the test statistic for which $H_0$ is rejected |
| Power curve | Graph of power against the alternative value |
| Test size | Probability of a Type I error for the critical region |
| Sample size effect | Larger samples give higher power |
| One-tailed / two-tailed | One tail or both tails of the distribution form the critical region |
| Independence assumption | The distribution used for $\beta$ must match the design of the test |

## Worked examples

### Example 1: Type II error and power for a Poisson test (5 marks)

A single observation $X\sim\mathrm{Po}(\lambda)$ tests $H_0$: $\lambda=2$ against $H_1$: $\lambda>2$, rejecting $H_0$ when $X\ge6$. Find the probability of a Type II error and the power when the true value is $\lambda=4$.

1. The critical region is $X\ge6$, so a Type II error is $X\le5$ (B1).
2. Under the alternative $\lambda=4$, $X\sim\mathrm{Po}(4)$, so $\beta=P(X\le5\mid\lambda=4)$ (M1).
3. $P(X\le5\mid\lambda=4)=e^{-4}\left(1+4+\dfrac{4^2}{2}+\dfrac{4^3}{6}+\dfrac{4^4}{24}+\dfrac{4^5}{120}\right)=0.7851$ (M1, A1).
4. Power $=1-\beta=1-0.7851=0.2149$, about 21.5 % (A1).

### Example 2: power increases away from $H_0$ (4 marks)

Using the same test as Example 1, find the power when the true value is $\lambda=5$, and comment.

1. $\beta=P(X\le5\mid\lambda=5)$ (M1).
2. $P(X\le5\mid\lambda=5)=0.6160$ (A1).
3. Power $=1-0.6160=0.3840$, about 38.4 % (A1).
4. The power has risen from 21.5 % to 38.4 % because $\lambda=5$ is further from the null value $\lambda=2$, so a count of 6 or more is more likely (E1).

### Example 3: power of a binomial test (5 marks)

$X\sim\mathrm{B}(20,p)$. A test of $H_0$: $p=0.5$ against $H_1$: $p>0.5$ rejects $H_0$ when $X\ge15$. Find the power when $p=0.7$ and when $p=0.8$.

1. Under the alternative $p=0.7$, $X\sim\mathrm{B}(20,0.7)$ and power $=P(X\ge15\mid p=0.7)$ (M1).
2. $P(X\ge15\mid p=0.7)=1-P(X\le14)=1-0.5836=0.4164$ (M1, A1).
3. Under $p=0.8$, power $=P(X\ge15\mid p=0.8)=1-P(X\le14)=1-0.1958=0.8042$ (M1, A1).
4. The power is higher for $p=0.8$ because the true value is further from $0.5$ (B1).

### Example 4: effect of raising the significance level (5 marks)

For $H_0$: $\lambda=2$ against $H_1$: $\lambda>2$, the rule $X\ge6$ has actual size $0.0166$ and power $0.2149$ at $\lambda=4$. A student changes the rule to $X\ge5$ (actual size $0.0527$). Find the power at $\lambda=4$ and comment on the effect of a larger significance level.

1. Power $=P(X\ge5\mid\lambda=4)$ (M1).
2. $P(X\ge5\mid\lambda=4)=1-P(X\le4\mid\lambda=4)=0.3712$ (M1, A1).
3. The power has increased from 0.2149 to 0.3712 (B1).
4. A larger significance level enlarges the critical region, so the probability of rejecting $H_0$ rises both when $H_0$ is true (Type I error, now 0.0527) and when it is false (power) (E1).

## Exam technique and mark-scheme wording

- Always state which distribution you use for the alternative value: "under $\lambda=4$, $X\sim\mathrm{Po}(4)$".
- Show the complement: "$\beta=P(X\le5)$ so power $=1-\beta$".
- Keep the direction right: for an upper-tail critical region $X\ge c$, the Type II error event is $X\le c-1$.
- Label the answer: "power $=0.215$ (3 s.f.)" or "21.5 %".
- If asked to "comment on the power", name the reason: distance from the null value, sample size, significance level or number of tails.
- Do not confuse power with the significance level: the significance level is the probability of rejecting $H_0$ when $H_0$ is true.
- AO2 marks come from the probability calculation; AO3 marks from the comparison or comment.

## Common examiner mistakes

1. Using the null value instead of the alternative value to find $\beta$. Correct: use the specified alternative value.
2. Giving power as $\beta$ instead of $1-\beta$. Correct: power $=1-\beta$.
3. Using $P(X\ge c)$ instead of $P(X\le c-1)$ for the Type II error in an upper-tail test. Correct: a Type II error means the statistic falls outside the critical region.
4. Forgetting to include both tails of the critical region in a two-tailed test's power.
5. Saying "the power of the test is 0.215" without saying for which alternative value. Correct: "the power when $\lambda=4$".
6. Claiming that raising the significance level lowers the power. Correct: raising $\alpha$ enlarges the critical region, so power rises (and so does the Type I error probability).
7. Thinking a larger sample size reduces power. Correct: more data increases power.
8. Rounding $\beta$ before subtracting from 1; keep accuracy until the end.

## Self-check quiz

1. Define the power of a test.
2. A single observation $X\sim\mathrm{Po}(\lambda)$ tests $H_0$: $\lambda=2$ against $H_1$: $\lambda>2$, rejecting $H_0$ when $X\ge6$. Find the probability of a Type II error when the true value is $\lambda=4$.
3. For the test in question 2, find the power when $\lambda=4$.
4. For the same test, find the power when $\lambda=5$.
5. $X\sim\mathrm{B}(20,p)$ tests $H_0$: $p=0.5$ against $H_1$: $p>0.5$, rejecting $H_0$ when $X\ge15$. Find the power when $p=0.7$.
6. State what happens to the power of a test when the sample size is increased, and why.
7. A test's significance level is raised from 5 % to 10 %, with everything else unchanged. State the effect on the probability of a Type I error and on the power.
8. Explain why the power of a test must be quoted for a specified alternative value.

## Self-check answers

1. The power of a test at a specified alternative value is the probability that $H_0$ is rejected when that alternative value is true; it equals $1-\beta$ where $\beta$ is the probability of a Type II error. (B1, B1)
2. The critical region is $X\ge6$, so the Type II error is $X\le5$: $\beta=P(X\le5\mid\lambda=4)=0.7851$ (4 s.f.). (M1, A1)
3. Power $=1-0.7851=0.2149$ (about 21.5 %). (M1, A1)
4. Power $=P(X\ge6\mid\lambda=5)=1-P(X\le5\mid\lambda=5)=1-0.6160=0.3840$ (about 38.4 %). (M1, A1)
5. Power $=P(X\ge15\mid p=0.7)=1-P(X\le14\mid p=0.7)=1-0.5836=0.4164$ (about 41.6 %). (M1, A1)
6. Power increases. More data make the test statistic more informative, so the critical region captures the alternative more often and $\beta$ falls. (B1, E1)
7. The probability of a Type I error rises from 5 % to 10 %, and the power also rises because the critical region is larger. (B1, B1)
8. Power depends on how far the true value is from the null value (and on the sample size and significance level), so it is different for each alternative value; it is only meaningful when that value is stated. (B1, E1)
