**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SA6.

## What you need to know

A **discrete random variable** (DRV) $X$ takes values that can be listed, each with a probability. The **discrete uniform distribution** is the simplest DRV: every one of $n$ possible values is equally likely.

If $X$ takes the values $1,2,\ldots,n$ and each is equally likely, then

$$P(X=r)=\frac1n \quad (r=1,2,\ldots,n), \qquad E(X)=\frac{n+1}{2}, \qquad \operatorname{Var}(X)=\frac{n^2-1}{12}.$$

The standard deviation is $\sqrt{\frac{n^2-1}{12}}$. These formulae are proved in the sibling note SA7.

**Analogy:** the discrete uniform distribution is a fair die. Each face is equally likely, so the average is simply the middle of the faces ("3.5" for a die), and the spread depends only on how many faces there are.

### 1. When to use the discrete uniform distribution as a model

Use $X\sim \text{Discrete Uniform}(1,\dots,n)$ as a **model** when you assume:

1. there are exactly $n$ possible outcomes;
2. every outcome is equally likely;
3. on each trial only one outcome can happen;
4. trials are independent if the experiment is repeated (the outcome of one trial does not change the probabilities of the next).

Typical contexts: a fair die ($n=6$), a fair spinner numbered 1 to $n$, a single random digit ($n=10$, values 0 to 9), choosing one ticket at random from tickets numbered 1 to $n$, a random number generator on a computer.

### 2. Other sets of consecutive values

If $X$ takes the values $a,a+1,\ldots,a+n-1$ equally likely (a list of $n$ consecutive integers starting at $a$), then let $Y=X-a+1$; now $Y$ takes the values $1,\ldots,n$. So:

$$E(X)=a+\frac{n-1}{2}, \qquad \operatorname{Var}(X)=\frac{n^2-1}{12}.$$

The variance is unchanged by shifting (adding a constant does not change the spread). For example, a random digit $0$ to $9$ has $a=0$, $n=10$: $E(X)=4.5$ and $\operatorname{Var}(X)=\frac{99}{12}=8.25$.

### 3. Using the mean and variance rules

You can combine the standard results with the linear rules:

$$E(aX+b)=aE(X)+b, \qquad \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X).$$

For example, for a fair die $E(3X-2)=3(3.5)-2=8.5$ and $\operatorname{Var}(3X-2)=9\cdot\frac{35}{12}=26.25$.

### 4. Finding $n$ or $a$ from a mean or variance

- Given the mean: $\frac{n+1}{2}=m$ gives $n=2m-1$. With a general start $a$: $a+\frac{n-1}{2}=m$.
- Given the variance: $\frac{n^2-1}{12}=v$ gives $n^2=12v+1$, so $n=\sqrt{12v+1}$ (it must be a positive whole number).

### 5. Testing the model

A uniform model can be checked by observing frequencies. A **goodness-of-fit test** (chi-squared, studied later) compares observed frequencies with the equal expected frequencies $n\cdot\frac1n$ per outcome. A fair die rolled 60 times should show about 10 of each face. If some faces appear far more often than expected, the uniform model is not suitable.

### 6. Limitations of the model

Real dice and spinners can be biased; people choosing "at random" are often not uniform (they avoid 1 and repeat earlier choices); a computer's random digits may be uniform only in a long run. State these limitations when a question asks you to criticise the model.

## Key terms

| Term | Meaning |
| --- | --- |
| Discrete random variable | A variable with listable values, each with a probability |
| Discrete uniform distribution | Every one of $n$ values is equally likely |
| $n$ | The number of equally likely values |
| $P(X=r)=\frac1n$ | Probability of each of the $n$ values |
| $E(X)$ | Mean: $\frac{n+1}{2}$ for values $1,\ldots,n$ |
| $\operatorname{Var}(X)$ | Variance: $\frac{n^2-1}{12}$ |
| Standard deviation | $\sqrt{\frac{n^2-1}{12}}$ |
| Model | A simplified description of a real situation, with assumptions |
| Assumption | A condition taken to be true, such as "all outcomes equally likely" |
| Goodness of fit | A test comparing observed frequencies with a model's expected frequencies |
| Bias | A systematic tendency away from equal likelihood |
| Consecutive values | Values $a,a+1,\ldots,a+n-1$ |

## Worked examples

### Example 1: a fair die (5 marks)

$X$ is the score on a fair die. Find $E(X)$, $\operatorname{Var}(X)$, $\sigma$ and $P(X\ge 5)$.

1. Here $n=6$, so $E(X)=\frac{6+1}{2}=3.5$. (M1 A1)
2. $\operatorname{Var}(X)=\frac{6^2-1}{12}=\frac{35}{12}=2.917$ (3 d.p.). (A1)
3. $\sigma=\sqrt{\frac{35}{12}}=1.708$ (3 d.p.). (A1)
4. $P(X\ge 5)=P(5)+P(6)=\frac26=\frac13$. (A1)

### Example 2: a 20-sided spinner (5 marks)

A fair spinner is numbered 1 to 20. Find $E(X)$, $\operatorname{Var}(X)$ and $E(3X-2)$, $\operatorname{Var}(3X-2)$.

1. $n=20$: $E(X)=\frac{20+1}{2}=10.5$. (M1 A1)
2. $\operatorname{Var}(X)=\frac{20^2-1}{12}=\frac{399}{12}=33.25$. (A1)
3. $E(3X-2)=3(10.5)-2=29.5$. (M1 A1)
4. $\operatorname{Var}(3X-2)=9(33.25)=299.25$.

### Example 3: finding $n$ (4 marks)

$X$ is equally likely to take the values $1,\ldots,n$. Given $E(X)=12.5$, find $n$ and $\operatorname{Var}(X)$.

1. $\frac{n+1}{2}=12.5$, so $n+1=25$ and $n=24$. (M1 A1)
2. $\operatorname{Var}(X)=\frac{24^2-1}{12}=\frac{575}{12}=47.917$ (3 d.p.). (M1 A1)

### Example 4: a random digit as a model (5 marks)

A computer gives a random digit from 0 to 9, each equally likely. Find the mean and variance and explain one limitation of using this as a model for real PIN digits.

1. Values $0,\ldots,9$: $n=10$, $a=0$: $E(X)=0+\frac{9}{2}=4.5$. (M1 A1)
2. $\operatorname{Var}(X)=\frac{10^2-1}{12}=8.25$. (A1)
3. Limitation: people's PIN digits are not equally likely; for example, they avoid 0 and choose some digits more often. (B1 B1)

## Exam technique and mark-scheme wording

- State the values of $n$ (and $a$) before using a formula: "the 6 possible outcomes are equally likely, so $n=6$" earns the first mark.
- Quote the formula, then substitute: $E(X)=\frac{n+1}{2}=\frac{6+1}{2}=3.5$ is worth M1, then A1.
- Give an exact fraction or value to 3 significant figures, as asked. $\frac{35}{12}$ as exact, $2.92$ or $2.917$ as rounded.
- When a question says "as a model", add a sentence on whether the assumptions hold: outcomes equally likely, independent trials, one outcome per trial.
- For "comment on the suitability" (AO3), name a specific reason: a die may be biased; a spinner may not stop evenly; a human choice is not random.
- If the model is used for observed counts, the expected frequency per value is $\text{number of trials}\times\frac1n$.

## Common examiner mistakes

1. Using $n$ as the largest value when the values start at $a\ne1$; for $0,\ldots,9$ the mean is $4.5$, not $5$.
2. Using $\frac{n-1}{2}$ for the mean: the correct formula is $\frac{n+1}{2}$.
3. Using $\frac{n^2-1}{12}$ for the standard deviation instead of the variance. The standard deviation is $\sqrt{\frac{n^2-1}{12}}$.
4. Finding $n$ from the variance and forgetting that $n$ must be a whole number.
5. Writing $\operatorname{Var}(3X-2)=3\operatorname{Var}(X)-2$. Wrong: $\operatorname{Var}(3X-2)=9\operatorname{Var}(X)$.
6. Forgetting that a fair die's outcomes are $1,\ldots,6$, so $P(X\ge5)=\frac13$, not $\frac12$.
7. Computing the variance for a model without checking whether the outcomes are really equally likely.
8. Using the uniform model when a fixed number of yes/no trials is given: that is a binomial model, not a uniform one.

## Self-check quiz

1. A fair die is rolled. Find $E(X^2)$.
2. A fair spinner is numbered 1 to 8. Find $E(X)$ and $\operatorname{Var}(X)$.
3. $X$ is equally likely to take the values $1,\ldots,n$ and $E(X)=10.5$. Find $n$.
4. $X$ is equally likely to take the values $1,\ldots,n$ and $\operatorname{Var}(X)=14$. Find $n$.
5. A fair spinner is numbered 1 to 10. Find $P(X\le3)$.
6. $X$ is equally likely to take the values $3,4,\ldots,10$. Find $E(X)$ and $\operatorname{Var}(X)$.
7. Give one assumption of the discrete uniform model and one situation where it fails.
8. $X$ is equally likely to take the values $1,\ldots,12$. Find $E(2X+3)$.

```youtube
id: bdW3-y33fZ0
title: A-Level Maths N1-11 [DRV: Discrete Uniform Distributions]
channel: TLMaths
```

## Self-check answers

1. $E(X^2)=\operatorname{Var}(X)+[E(X)]^2=\frac{35}{12}+\left(\frac72\right)^2=\frac{35}{12}+\frac{147}{12}=\frac{182}{12}=\frac{91}{6}=15.17$ (4 s.f.). Check: $(1+4+9+16+25+36)/6=\frac{91}{6}$. (M1 A1)
2. $n=8$: $E(X)=\frac{9}{2}=4.5$; $\operatorname{Var}(X)=\frac{63}{12}=5.25$. (A1 A1)
3. $\frac{n+1}{2}=10.5 \Rightarrow n+1=21 \Rightarrow n=20$. (M1 A1)
4. $\frac{n^2-1}{12}=14 \Rightarrow n^2=169 \Rightarrow n=13$. (M1 A1)
5. $P(X\le3)=\frac3{10}=0.3$. (A1)
6. $n=8$, $a=3$: $E(X)=3+\frac72=6.5$; $\operatorname{Var}(X)=\frac{63}{12}=5.25$. (M1 A1, A1)
7. Assumption: all $n$ outcomes are equally likely. Fails for a biased die, or when a person chooses a "random" number and favours some values. (B1 B1)
8. $E(X)=\frac{13}{2}=6.5$, so $E(2X+3)=2(6.5)+3=16$. (M1 A1)
