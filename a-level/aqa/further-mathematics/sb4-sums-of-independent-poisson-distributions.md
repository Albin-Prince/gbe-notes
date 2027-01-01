**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SB4.

## What you need to know

This note explains a remarkable property of the Poisson distribution: if $X$ and $Y$ are independent Poisson random variables, then their sum $X+Y$ is also Poisson, with parameter equal to the sum of the two parameters.

$$X\sim\mathrm{Po}(\lambda_1),\quad Y\sim\mathrm{Po}(\lambda_2),\quad X,Y\text{ independent}\quad\Longrightarrow\quad X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2).$$

**Analogy:** imagine two independent streams of buses arriving at two separate stops on the same road, each arriving at random in a Poisson pattern. Watching both stops together, the combined stream is still random and has no memory: the total number of buses in an hour is Poisson, with mean equal to the sum of the two rates.

### 1. Why the sum should be Poisson

Imagine two independent Poisson processes: recorded events from process 1 at rate $\lambda_1$ per interval, and from process 2 at rate $\lambda_2$ per interval. Together:

1. Events still occur one at a time.
2. The two processes are independent, so knowing what one did gives no information about the other.
3. The combined average rate is constant at $\lambda_1+\lambda_2$ per interval.

So the combined count satisfies the Poisson conditions, and its parameter is $\lambda_1+\lambda_2$.

### 2. An algebraic check at $r=0$ and $r=1$

Let $W$ be a Poisson variable with parameter $\lambda_1+\lambda_2$.

1. $P(W=0)=e^{-(\lambda_1+\lambda_2)}$. Also $P(X+Y=0)=P(X=0)P(Y=0)$ by independence, so $P(X+Y=0)=e^{-\lambda_1}e^{-\lambda_2}=e^{-(\lambda_1+\lambda_2)}$. They agree.
2. $P(W=1)=(\lambda_1+\lambda_2)e^{-(\lambda_1+\lambda_2)}$. Also
$$P(X+Y=1)=P(X=1)P(Y=0)+P(X=0)P(Y=1)=\lambda_1e^{-\lambda_1}e^{-\lambda_2}+e^{-\lambda_1}\lambda_2e^{-\lambda_2}=(\lambda_1+\lambda_2)e^{-(\lambda_1+\lambda_2)}.$$
3. They agree again. In fact every probability agrees (the proof for general $r$ uses the binomial theorem), so $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$.

### 3. Mean and variance add

Using the results $E=\lambda$ and $\operatorname{Var}=\lambda$:

$$E(X+Y)=E(X)+E(Y)=\lambda_1+\lambda_2,\qquad \operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)=\lambda_1+\lambda_2.$$

The variance adds only because $X$ and $Y$ are independent. The standard deviation of the sum is $\sqrt{\lambda_1+\lambda_2}$, which is **not** $\sqrt{\lambda_1}+\sqrt{\lambda_2}$.

### 4. Sums of more than two Poissons

For $n$ independent variables $X_i\sim\mathrm{Po}(\lambda_i)$:

$$X_1+X_2+\cdots+X_n\sim\mathrm{Po}(\lambda_1+\lambda_2+\cdots+\lambda_n).$$

In particular, $n$ independent variables each $\mathrm{Po}(\lambda)$ have sum $\mathrm{Po}(n\lambda)$. This is the same as counting over $n$ separate equal intervals: the rate per interval adds.

### 5. When the result does not apply

- **The variables must be independent.** If the counts affect one another (for example, shared rush-hour traffic), the sum need not be Poisson.
- **A difference $X-Y$ is not Poisson** in general (it can be negative).
- **Scale $\lambda$ to the intervals first.** A rate of 1.5 per hour over 4 hours gives $\lambda=4\times1.5=6$, not four separate parameters of 1.5 added to the right-hand side of the wrong interval.

## Key terms

| Term | Meaning |
| --- | --- |
| Independent | Knowing the value of one variable gives no information about the other |
| $\mathrm{Po}(\lambda)$ | Poisson distribution with mean and variance $\lambda$ |
| Sum of Poissons | Result $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$ for independent $X,Y$ |
| Parameter addition | The parameters of independent Poisson variables add |
| Combined rate | Total mean number of events per interval for both processes |
| Standard deviation of the sum | $\sqrt{\lambda_1+\lambda_2}$ |
| Non-negative integer | Possible value of $X+Y$: $0,1,2,\ldots$ |
| Scaling | Multiplying a rate by the length of the interval |
| Total count | The random variable $X+Y$ counting events from both sources |
| Independence check | Confirming the two sources are not linked before adding |

## Worked examples

### Example 1: sum of two Poissons (4 marks)

$X\sim\mathrm{Po}(2)$ and $Y\sim\mathrm{Po}(3)$ are independent. Find $P(X+Y=0)$ and $P(X+Y=2)$.

1. Since $X$ and $Y$ are independent, $X+Y\sim\mathrm{Po}(2+3)=\mathrm{Po}(5)$ (B1).
2. $P(X+Y=0)=e^{-5}\dfrac{5^0}{0!}=e^{-5}=0.00674$ to 3 s.f. (M1, A1).
3. $P(X+Y=2)=e^{-5}\dfrac{5^2}{2!}=12.5e^{-5}=0.0842$ to 3 s.f. (M1, A1).

### Example 2: calls over several independent hours (5 marks)

Calls to a helpline arrive at a Poisson rate of 1.5 per hour, independently from hour to hour. Find the distribution of the total number of calls in 4 hours, the mean total, and the probability of 11 or more calls in 4 hours.

1. Each hour gives an independent count of $\mathrm{Po}(1.5)$; the sum over 4 hours is $\mathrm{Po}(4\times1.5)=\mathrm{Po}(6)$ (M1, A1).
2. Mean $=6$ and variance $=6$ (B1).
3. $P(X\ge11)=1-P(X\le10)$ with $X\sim\mathrm{Po}(6)$ (M1).
4. Using $P(X\le10)=0.95738\ldots$, $P(X\ge11)=0.0426$ to 3 s.f. (A1).

### Example 3: two independent machines over two hours (5 marks)

Machine $A$ breaks down at a Poisson rate of 0.5 per hour and machine $B$ at an independent Poisson rate of 0.8 per hour. Find the probability that there are no breakdowns on either machine in a 2-hour period.

1. Over 2 hours, the counts are independent: $A\sim\mathrm{Po}(1)$ and $B\sim\mathrm{Po}(1.6)$ (M1 scaling both rates).
2. Total $A+B\sim\mathrm{Po}(1+1.6)=\mathrm{Po}(2.6)$ (M1, A1).
3. $P(A+B=0)=e^{-2.6}=0.0743$ to 3 s.f. (M1, A1).

### Example 4: checking the probability of one event (4 marks)

$X\sim\mathrm{Po}(\lambda_1)$ and $Y\sim\mathrm{Po}(\lambda_2)$ are independent. Show that $P(X+Y=1)=(\lambda_1+\lambda_2)e^{-(\lambda_1+\lambda_2)}$, and explain why this supports the rule for the sum.

1. $X+Y=1$ happens in two ways: $(X=1,Y=0)$ or $(X=0,Y=1)$ (M1).
2. Independence: $P(X+Y=1)=\lambda_1e^{-\lambda_1}e^{-\lambda_2}+e^{-\lambda_1}\lambda_2e^{-\lambda_2}$ (M1).
3. Factor out $e^{-(\lambda_1+\lambda_2)}$: $P(X+Y=1)=(\lambda_1+\lambda_2)e^{-(\lambda_1+\lambda_2)}$ (A1).
4. This is exactly $P(W=1)$ for $W\sim\mathrm{Po}(\lambda_1+\lambda_2)$, consistent with $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$ (E1).

## Exam technique and mark-scheme wording

- State the sum distribution explicitly before computing: "$X+Y\sim\mathrm{Po}(5)$" earns a mark of its own.
- Show independence as the reason: "since $X$ and $Y$ are independent, the parameters add". Write the word **independent**.
- When the interval is given as hours and the rate per hour, show the scaling: "$4\times1.5=6$".
- Use the complement clearly: $P(X+Y\ge k)=1-P(X+Y\le k-1)$. An error of one in the cut-off loses the accuracy mark.
- Give answers to 3 significant figures unless exact forms are asked for. Exact answers such as $e^{-5}$ or $12.5e^{-5}$ are acceptable where the question says "exact" or "in terms of $e$".
- For "show that" questions, do not assume the result: split the event into the disjoint cases and add.
- AO2 marks come from explaining why the sum is Poisson (independent processes with constant total rate).

## Common examiner mistakes

1. Adding standard deviations instead of variances. Correct: variances add, so $\sigma_{X+Y}=\sqrt{\lambda_1+\lambda_2}$.
2. Forgetting to scale the rate to the interval before adding: a rate of 0.5 per hour and 0.8 per hour over 2 hours gives $\mathrm{Po}(1+1.6)$, not $\mathrm{Po}(0.5+0.8)$.
3. Using $X+Y$ when the sources are not independent. Correct: independence must be stated for the parameter rule.
4. Treating $X-Y$ as Poisson. Correct: a difference of counts is not a Poisson variable.
5. Writing $P(X+Y=k)=P(X=k)+P(Y=k)$. Correct: the total $k$ can be split in $k+1$ ways.
6. Using mean $\lambda$ and variance $2\lambda$ for the sum. Correct: both mean and variance are $\lambda_1+\lambda_2$.
7. Mixing the two parameters when computing one probability: "$P(X+Y=2)$ with $\mathrm{Po}(5)$" uses the total parameter 5, not 2 or 3.
8. Rounding each parameter before adding; keep exact values until the final answer.

## Self-check quiz

1. $X\sim\mathrm{Po}(1.2)$ and $Y\sim\mathrm{Po}(0.8)$ are independent. State the distribution of $X+Y$ and find $P(X+Y=0)$.
2. $X\sim\mathrm{Po}(2)$, $Y\sim\mathrm{Po}(2)$ and $Z\sim\mathrm{Po}(3)$ are independent. State the distribution of $X+Y+Z$ and its mean and variance.
3. Events occur at a Poisson rate of 0.6 per minute. Find the distribution, mean and $P(X=0)$ for the count in 5 minutes.
4. $X\sim\mathrm{Po}(3)$ and $Y\sim\mathrm{Po}(1)$ are independent. Find $P(X+Y=1)$.
5. $X\sim\mathrm{Po}(\lambda_1)$ and $Y\sim\mathrm{Po}(\lambda_2)$ are independent. Find $P(X+Y\ge1)$ in terms of $\lambda_1$ and $\lambda_2$.
6. Explain why $X+Y$ need not be Poisson if $X$ and $Y$ are not independent.
7. Calls arrive at a Poisson rate of 2 per hour, independently of earlier hours. Find $P(\text{no calls in 2 hours})$.
8. A count in each of two independent 2-hour periods is $\mathrm{Po}(4)$. What is the distribution of the total over the 4 hours?

```youtube
id: 79FV5F7_f6Q
title: OCR MEI Statistics Minor J: Poisson Distribution: 10 Sum of Distributions
channel: TLMaths
```

## Self-check answers

1. $X+Y\sim\mathrm{Po}(2)$. $P(X+Y=0)=e^{-2}=0.135$ to 3 s.f. (B1, M1, A1)
2. $X+Y+Z\sim\mathrm{Po}(7)$; mean $=7$ and variance $=7$. (B1, B1)
3. $\lambda=0.6\times5=3$, so the count is $\mathrm{Po}(3)$; mean $=3$; $P(X=0)=e^{-3}=0.0498$ (3 s.f.). (M1, A1, M1A1)
4. $X+Y\sim\mathrm{Po}(4)$, so $P(X+Y=1)=e^{-4}\dfrac{4^1}{1!}=4e^{-4}=0.0733$ (3 s.f.). (M1, A1)
5. $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$, so $P(X+Y\ge1)=1-P(X+Y=0)=1-e^{-(\lambda_1+\lambda_2)}$. (B1, M1, A1)
6. Without independence the events are linked (for example, a shared cause makes bursts), so the "events occur independently" condition for a Poisson count fails and the total need not be Poisson. (B1, E1)
7. Over 2 hours $\lambda=2\times2=4$, so $P(\text{none})=e^{-4}=0.0183$ (3 s.f.). (M1, A1)
8. The two counts are independent $\mathrm{Po}(4)$ variables, so the total is $\mathrm{Po}(4+4)=\mathrm{Po}(8)$. This matches the rate 2 per hour over 4 hours. (B1, E1)
