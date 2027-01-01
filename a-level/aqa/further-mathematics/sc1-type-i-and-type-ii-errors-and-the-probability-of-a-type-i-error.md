**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SC1.

## What you need to know

A hypothesis test makes a decision from random data, so it can be wrong in two ways. This note defines the two errors, shows how to calculate the probability of a Type I error from a decision rule, and explains the difference between the nominal significance level and the actual probability of rejecting $H_0$.

**Analogy:** a smoke alarm that goes off when there is no fire is a false alarm (Type I: rejecting a true $H_0$). A smoke alarm that stays silent during a real fire is a missed alarm (Type II: failing to reject a false $H_0$). A good test, like a good alarm, tries to keep both small.

### 1. Decisions and errors

There are two possible decisions (reject $H_0$, or do not reject $H_0$) and two possible truths ($H_0$ true or $H_0$ false). That gives four outcomes:

| | $H_0$ is true | $H_0$ is false |
| --- | --- | --- |
| Reject $H_0$ | Type I error | correct decision |
| Do not reject $H_0$ | correct decision | Type II error |

- A **Type I error** occurs when $H_0$ is true but is rejected. It is a false positive.
- A **Type II error** occurs when $H_0$ is false but is not rejected. It is a false negative.

Write them in context: "a Type I error is rejecting the claim that the mean rate is 2 per hour when it really is 2 per hour".

### 2. Probability of a Type I error from a decision rule

The decision rule is the critical region: the values of the test statistic for which $H_0$ is rejected. Then

$$P(\text{Type I error})=P(\text{test statistic in critical region}\mid H_0\text{ true}).$$

1. Write down the distribution of the test statistic under $H_0$.
2. Identify the critical region from the question or the decision rule.
3. Add the probabilities of the values in the critical region, using that null distribution.

This probability is the **actual significance level** (or size) of the test.

### 3. Nominal significance level versus actual probability

- In a **continuous** test (for example a $Z$-test with normal tables) you can choose a critical value to make the probability exactly the nominal level, for example $|Z|>1.96$ has probability 0.05 exactly, equal to a 5 % nominal level.
- In a **discrete** test (binomial, Poisson) the test statistic takes whole-number values, so the critical region usually gives a probability a little **below** the nominal level. The test is then called conservative. For example, a rule "reject if $X\ge6$" for $\mathrm{Po}(2)$ has actual size $P(X\ge6)=0.0166$, well below the nominal 5 %.
- A critical region chosen badly can give a probability **above** the nominal level, for example "reject if $X\ge5$" for $\mathrm{Po}(2)$ has size $P(X\ge5)=0.0527>0.05$. Such a rule is not a 5 % level test.

For a two-tailed discrete test, add the probabilities of both tails in the critical region.

### 4. Probability of a Type II error (lead to SC2)

For a Type II error you need a **specific alternative value** of the parameter:

$$P(\text{Type II error})=P(\text{test statistic not in critical region}\mid H_1\text{ true with that value}).$$

For example, for the rule "reject if $X\ge6$" with $H_0$: $\lambda=2$ and $H_1$: $\lambda=4$, the Type II error probability is $P(X\le5\mid\lambda=4)=0.7851$. The full treatment is in SC2.

## Key terms

| Term | Meaning |
| --- | --- |
| Type I error | Rejecting $H_0$ when $H_0$ is true (false positive) |
| Type II error | Not rejecting $H_0$ when $H_0$ is false (false negative) |
| Decision rule | The rule that says when to reject $H_0$, usually a critical region |
| Critical region | Set of test statistic values for which $H_0$ is rejected |
| Actual significance level | $P(\text{reject }H_0\mid H_0\text{ true})$ for the given rule |
| Nominal significance level | The stated level $\alpha$, such as 5 % |
| Conservative test | Actual probability of a Type I error is below the nominal level |
| Continuous test | Test with a continuous statistic, e.g. the normal $Z$-test |
| Discrete test | Test with a whole-number statistic, e.g. Poisson or binomial |
| Power | Probability of rejecting $H_0$ when a specified $H_1$ value is true |
| Alternative value | A particular value of the parameter assumed under $H_1$ |

## Worked examples

### Example 1: Type I error for a Poisson test (6 marks)

A single observation $X\sim\mathrm{Po}(\lambda)$ is used to test $H_0$: $\lambda=2$ against $H_1$: $\lambda>2$. (a) The critical region is $X\ge6$. Find the probability of a Type I error and comment on the nominal 5 % level. (b) A student uses $X\ge5$ instead. Find the probability of a Type I error and comment.

1. A Type I error is rejecting $H_0$ when $\lambda=2$, so $P(\text{Type I})=P(X\ge6\mid\mathrm{Po}(2))$ (M1).
2. $P(X\ge6)=1-P(X\le5)=1-0.98344=0.0166$ to 3 s.f. (M1, A1).
3. This is below the nominal 5 % level, so the test is conservative (B1).
4. (b) $P(X\ge5\mid\mathrm{Po}(2))=1-P(X\le4)=0.0527$ (M1).
5. $0.0527>0.05$, so the rule $X\ge5$ does not give a 5 % level test; its actual significance level is 5.27 % (A1).

### Example 2: finding the critical region for a binomial test (6 marks)

$X\sim\mathrm{B}(20,p)$. A test of $H_0$: $p=0.5$ against $H_1$: $p>0.5$ uses the upper tail at the 5 % nominal level. Find the critical region and the actual probability of a Type I error.

1. Under $H_0$, $X\sim\mathrm{B}(20,0.5)$. Require the smallest $c$ with $P(X\ge c)\le0.05$ (M1).
2. $P(X\ge14\mid p=0.5)=0.0577>0.05$ and $P(X\ge15\mid p=0.5)=0.0207\le0.05$ (M1).
3. So the critical region is $X\ge15$ (A1).
4. $P(\text{Type I})=P(X\ge15\mid p=0.5)=0.0207$ to 3 s.f. (M1, A1).
5. The actual significance level is 2.07 %, below the nominal 5 %, so the test is conservative (E1).

### Example 3: exact probability for a normal test (4 marks)

A test of $H_0$: $\mu=50$ uses $Z=\dfrac{\bar X-50}{\sigma/\sqrt n}\sim\mathrm{N}(0,1)$ under $H_0$. The rule rejects $H_0$ if $\lvert Z\rvert>1.96$. Find the probability of a Type I error and explain why it equals the nominal level.

1. $P(\text{Type I})=P(\lvert Z\rvert>1.96\mid H_0)$ (M1).
2. $=P(Z>1.96)+P(Z<-1.96)=2\times0.025=0.05$ (M1, A1).
3. $Z$ is continuous, so the critical value can be chosen to make the tail probability exactly the nominal 5 % (E1).

### Example 4: two-tailed Poisson test (5 marks)

A single observation $X\sim\mathrm{Po}(\lambda)$ tests $H_0$: $\lambda=5$ against $H_1$: $\lambda\ne5$ at the 5 % level, using critical regions $X\le0$ and $X\ge11$. Find the probability of a Type I error.

1. $P(\text{Type I})=P(X\le0)+P(X\ge11)$ under $\mathrm{Po}(5)$ (M1).
2. $P(X\le0)=e^{-5}=0.00674$ (B1).
3. $P(X\ge11)=1-P(X\le10)=0.0137$ (M1).
4. Total $=0.00674+0.0137=0.0204$, so 2.04 % to 3 s.f. (A1).
5. The actual level is 2.04 %, below the nominal 5 % (B1).

## Exam technique and mark-scheme wording

- Define the error by its own event: "rejecting $H_0$ when $H_0$ is true". Do not say "accepting $H_1$ when $H_0$ is true" without saying the decision was to reject $H_0$.
- Always write the probability with the conditioning: "$P(X\ge6\mid\mathrm{Po}(2))$" or "$P(\text{reject }H_0\mid H_0\text{ true})$".
- The probability of a Type I error uses the distribution under $H_0$ only. If a question asks for it, no alternative value is needed.
- For a two-tailed test, add both tails of the critical region.
- When asked to "comment on the significance level", compare the calculated probability with the nominal level and say "conservative" if it is smaller, or "exceeds the nominal level" if it is larger.
- If a question says "the test is at the 5 % level" and asks for the actual probability, calculate it and state clearly whether it is below or above 5 %.
- AO2 marks come from linking the calculation to the nominal level; AO3 marks from interpreting the error in context.

## Common examiner mistakes

1. Swapping the errors: calling "failing to reject a true $H_0$" a Type I error. Correct: Type I is rejecting a true $H_0$; Type II is failing to reject a false $H_0$.
2. Calculating $P(\text{Type I})$ with an alternative value of the parameter. Correct: use the null distribution.
3. Adding only one tail of a two-tailed critical region. Correct: add both tails.
4. Treating the nominal level as the actual probability for a discrete test. Correct: calculate the actual sum of critical-region probabilities.
5. Saying the test is conservative when the actual probability is larger than the nominal level. Correct: it exceeds the level; conservative means below it.
6. Using "$P(X\ge x)=1-P(X\le x)$" in a Poisson sum. Correct: $P(X\ge x)=1-P(X\le x-1)$.
7. Writing the error in terms of the statistic only ("rejecting $X$") instead of in terms of $H_0$ in context.
8. Forgetting that a discrete test's critical value must be an integer.

## Self-check quiz

1. Define a Type I error.
2. Define a Type II error.
3. Complete the table: for each of "reject $H_0$" and "do not reject $H_0$", state the outcome when $H_0$ is true and when $H_0$ is false.
4. A single observation $X\sim\mathrm{Po}(3)$ tests $H_0$: $\lambda=3$ against $H_1$: $\lambda>3$ with critical region $X\ge7$. Find the probability of a Type I error.
5. For the same test, a student uses the critical region $X\ge6$. Find the probability of a Type I error and comment on the 5 % nominal level.
6. A single observation $X\sim\mathrm{Po}(4)$ tests $H_0$: $\lambda=4$ against $H_1$: $\lambda>4$ with critical region $X\ge9$. Find the probability of a Type I error.
7. A normal test rejects $H_0$ when $\lvert Z\rvert>2.576$ under $H_0$. Find the probability of a Type I error.
8. Which error probability equals the significance level of a test?

```youtube
id: wn2tjZPiwWk
title: Probability of incorrectly rejecting Ho given critical regions (example) : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. A Type I error is rejecting $H_0$ when $H_0$ is true (a false positive). (B1)
2. A Type II error is not rejecting $H_0$ when $H_0$ is false (a false negative). (B1)
3. Reject $H_0$: Type I error if $H_0$ true, correct decision if $H_0$ false. Do not reject $H_0$: correct decision if $H_0$ true, Type II error if $H_0$ false. (B1, B1)
4. $P(\text{Type I})=P(X\ge7\mid\mathrm{Po}(3))=1-P(X\le6)=0.0335$ (3 s.f.). (M1, A1)
5. $P(X\ge6\mid\mathrm{Po}(3))=1-P(X\le5)=0.0839$. This exceeds 0.05, so the rule $X\ge6$ is not a 5 % level test. (M1, A1, E1)
6. $P(X\ge9\mid\mathrm{Po}(4))=1-P(X\le8)=0.0214$ (3 s.f.). (M1, A1)
7. $P(\lvert Z\rvert>2.576)=2\times0.005=0.01$, so 1 %. (M1, A1)
8. The probability of a Type I error is the (actual) significance level of the test. (B1)
