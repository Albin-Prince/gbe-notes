**Specification:** OCR A Level Mathematics A H240 — 2.05d Sample mean as a random variable (Statistical hypothesis testing).

## What you need to know

**Analogy:** one person's opinion is noisy; ask 25 people and take the average and the noise shrinks. The average is a different random quantity from one person's opinion, and it wobbles less, by a factor of $\sqrt{25} = 5$.

### 1. A sample mean is a random variable

Suppose a population can be modelled by a random variable $X$ with mean $\mu$ and variance $\sigma^2$. You take a random sample $X_1, X_2, \dots, X_n$ and form the sample mean

$$\bar X = \frac{X_1 + X_2 + \dots + X_n}{n}.$$

If you took a second sample of the same size you would get a different value of $\bar X$. So $\bar X$ is itself a random variable, with its own distribution. That distribution is called the **sampling distribution of the sample mean**.

Notice the difference between the two symbols:

- $X$ is the measurement of one item, with mean $\mu$ and **standard deviation $\sigma$**.
- $\bar X$ is the mean of $n$ items, with mean $\mu$ and **standard deviation $\frac{\sigma}{\sqrt n}$**.

### 2. Mean and variance of the sample mean

The mean of $\bar X$ is the population mean:

$$E(\bar X) = \mu.$$

The variance of $\bar X$ is the population variance divided by $n$:

$$\operatorname{Var}(\bar X) = \frac{\sigma^2}{n}, \qquad \text{so the standard deviation is } \frac{\sigma}{\sqrt n}.$$

Why? $\operatorname{Var}(\bar X) = \operatorname{Var}\left(\frac{1}{n}\sum X_i\right) = \frac{1}{n^2}\sum \operatorname{Var}(X_i) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n}$, because the items in a random sample are independent. The standard deviation $\sigma/\sqrt n$ is called the **standard error** of the mean.

Make $n$ four times larger and the standard error halves, because $\sqrt{4n} = 2\sqrt n$. Averaging more items makes $\bar X$ more predictable.

### 3. The distribution of $\bar X$ when $X$ is normal

If $X \sim N(\mu, \sigma^2)$, then any linear combination of independent normal variables is also normal. Since $\bar X$ is a linear combination of the $X_i$, we get the key result:

$$\text{If } X \sim N(\mu, \sigma^2), \quad \text{then } \bar X \sim N\left(\mu, \frac{\sigma^2}{n}\right) \quad \text{for every } n.$$

So the standard deviation of $\bar X$ is $\sigma/\sqrt n$, and to standardise:

$$Z = \frac{\bar X - \mu}{\sigma/\sqrt n} \sim N(0, 1).$$

This is the formula used for hypothesis tests on a normal mean (note 2.05e). Note the second parameter in $N(\mu, \sigma^2)$ is a **variance**: $N(100, 16)$ means $\sigma^2 = 16$, so $\sigma = 4$.

### 4. Method: finding probabilities for $\bar X$

1. Write down $\mu$, $\sigma^2$ and $n$ from the question.
2. Write the distribution of $\bar X$: mean $\mu$, variance $\sigma^2/n$, so standard deviation $\sigma/\sqrt n$.
3. Standardise: $Z = \frac{\bar x - \mu}{\sigma/\sqrt n}$.
4. Use the normal table or calculator on $Z$: for example $P(\bar X > c) = P\left(Z > \frac{c-\mu}{\sigma/\sqrt n}\right)$.
5. State the probability, and check whether the question asks for a probability for the sample mean or for one item.

### 5. Method: finding the sample size

For a required standard error $d$, solve

$$\frac{\sigma}{\sqrt n} = d \quad \text{so} \quad n = \left(\frac{\sigma}{d}\right)^2.$$

For a required probability condition, for example $P(\lvert \bar X - \mu \rvert < c) \ge 0.95$: the interval $\pm c$ must be at least $1.96$ standard errors, so $1.96\frac{\sigma}{\sqrt n} \le c$. Solve for $n$ and round **up** to a whole number.

## Key terms

| Term | Meaning |
|---|---|
| Sample mean $\bar X$ | The average of a random sample of size $n$; it is a random variable |
| Sampling distribution | The probability distribution of a statistic such as $\bar X$ over repeated samples |
| Expected value $E(\bar X)$ | The mean of the sampling distribution, equal to $\mu$ |
| Variance of $\bar X$ | $\operatorname{Var}(\bar X) = \sigma^2/n$ |
| Standard error | The standard deviation of $\bar X$, equal to $\sigma/\sqrt n$ |
| Standardising | Converting to $Z = (\bar x - \mu)/(\sigma/\sqrt n)$, which is $N(0,1)$ |
| $\bar X \sim N(\mu, \sigma^2/n)$ | The distribution of the sample mean when the population is normal |
| Population variance $\sigma^2$ | The second parameter of $N(\mu, \sigma^2)$ |
| Random sample | Items chosen independently and with the same distribution |
| Sample size $n$ | Number of items in the sample; larger $n$ means smaller standard error |
| Probability for $\bar X$ | $P(\bar X > c)$, a probability about an average, not a single item |
| Round up | When solving for a sample size, always round up to the next whole number |

## Worked examples

### Example 1 — Distribution and probability (4 marks)

The mass of a bag of flour is normally distributed with mean 1000 g and variance 16 g². A sample of 25 bags is taken. (a) Write down the distribution of the sample mean $\bar X$. (b) Find $P(\bar X > 1002)$.

**Solution**

1. $\sigma^2 = 16$, so $\sigma = 4$. Variance of $\bar X$ is $\frac{16}{25} = 0.64$, so standard deviation $= 0.8$. (1 mark)
2. $\bar X \sim N(1000, 0.64)$. (1 mark)
3. Standardise: $z = \frac{1002 - 1000}{0.8} = \frac{2}{0.8} = 2.5$. (1 mark)
4. $P(\bar X > 1002) = P(Z > 2.5) = 1 - 0.9938 = 0.0062$ (3 s.f.). (1 mark)

For comparison, one bag has $z = \frac{1002-1000}{4} = 0.5$, so $P(X > 1002) = 0.309$. An average above 1002 g is far rarer than one heavy bag, because averages vary less.

### Example 2 — A lower tail (3 marks)

A machine makes components with lengths $X \sim N(250, 25)$ mm. Find the probability that the mean length of a sample of 16 is less than 247.5 mm.

**Solution**

1. $\sigma = 5$, so $\bar X \sim N\left(250, \frac{25}{16}\right)$, standard deviation $= \frac{5}{4} = 1.25$. (1 mark)
2. $z = \frac{247.5 - 250}{1.25} = \frac{-2.5}{1.25} = -2$. (1 mark)
3. $P(\bar X < 247.5) = P(Z < -2) = 0.0228$ (3 s.f.). (1 mark)

### Example 3 — Between two values (4 marks)

For $X \sim N(20, 9)$ and a sample of size 16, find $P(19.5 < \bar X < 21)$.

**Solution**

1. $\sigma = 3$, standard error $= \frac{3}{\sqrt{16}} = 0.75$. (1 mark)
2. $z_1 = \frac{19.5 - 20}{0.75} = -0.6667$, $z_2 = \frac{21 - 20}{0.75} = 1.3333$. (1 mark)
3. $P = \Phi(1.3333) - \Phi(-0.6667) = 0.9082 - 0.2514$. (1 mark)
4. $P(19.5 < \bar X < 21) = 0.6568$ (3 s.f.). (1 mark)

### Example 4 — Choosing the sample size (4 marks)

A population is normal with $\sigma = 12$. Find the smallest sample size so that the standard error of $\bar X$ is at most 2.

**Solution**

1. Standard error $= \frac{12}{\sqrt n} \le 2$. (1 mark)
2. Multiply by $\sqrt n$ and divide by 2: $\sqrt n \ge 6$. (1 mark)
3. Square: $n \ge 36$. (1 mark)
4. The smallest sample size is $n = 36$. (1 mark)

## Exam technique and mark-scheme wording

- **Always state $\sigma^2$ and $\sigma$ correctly.** If $X \sim N(100, 16)$ then $\sigma = 4$, not 16. Write "$X \sim N(\mu, \sigma^2)$" if it helps you.
- **"Write down the distribution of $\bar X$"**: the answer is $\bar X \sim N(\mu, \sigma^2/n)$ with numbers, for example $\bar X \sim N(1000, 0.64)$ and state the standard deviation $\frac{\sigma}{\sqrt n}$ in the working.
- **Marks for the standard error:** an M1 is usually given for dividing by $\sqrt n$ (some students divide by $n$). Show $\frac{\sigma}{\sqrt n}$ before the numbers.
- **Know whether it is $X$ or $\bar X$.** "The mean of a sample of 25" means $\bar X$; "a randomly chosen item" means $X$.
- **Sample size answers**: solve the inequality and round **up**. Do not give a decimal or round down.
- **Wording for interpretation**: "the sample mean has standard deviation $\sigma/\sqrt n$; as $n$ increases the sample mean becomes a more precise estimator of $\mu$" earns an explanation mark.
- **Command word "explain why"**: explain the division by $\sqrt n$ through independence: the variance of the total is $n\sigma^2$ and dividing by $n$ to get the mean gives $n\sigma^2/n^2 = \sigma^2/n$.

## Common examiner mistakes

1. Using the variance as the standard deviation (taking $\sigma = 16$ from $N(100, 16)$). Wrong: $\sigma^2 = 16$ so $\sigma = 4$.
2. Writing $\bar X \sim N(\mu, \sigma/\sqrt n)$ and putting the standard deviation in the variance slot. Wrong: $\bar X \sim N(\mu, \sigma^2/n)$, for example $N(100, 0.64)$, not $N(100, 0.8)$.
3. Dividing by $n$ instead of $\sqrt n$ for the standard error. Wrong: standard error $= \sigma/\sqrt n$.
4. Finding $P(X > c)$ instead of $P(\bar X > c)$ for a sample mean. Wrong: standardise with $\sigma/\sqrt n$ when the question is about the mean of a sample.
5. Rounding a sample size down or leaving it as a decimal. Wrong: always round $n$ up to the next integer.
6. Using a two-tailed $z$ value when the question asks for a one-sided probability only. Wrong: "less than" or "greater than" uses one tail.
7. Forgetting to state the standard deviation of $\bar X$ before standardising. Wrong: write $\sigma/\sqrt n$ explicitly so the method mark is clear.
8. Thinking $\bar X$ has the same distribution as $X$. Wrong: $\bar X$ is narrower: its variance is divided by $n$.

## Self-check quiz

1. State $E(\bar X)$ and $\operatorname{Var}(\bar X)$ for a random sample of size $n$ from a population with mean $\mu$ and variance $\sigma^2$.
2. $X \sim N(60, 36)$ and a sample of 9 is taken. Find $P(\bar X > 63)$.
3. $X \sim N(500, 100)$ and a sample of 25 is taken. Find $P(\bar X < 496)$.
4. $X \sim N(30, 16)$ and a sample of 16 is taken. Find $P(29 < \bar X < 31.5)$.
5. Find the smallest sample size so that the standard error of $\bar X$ is at most 1 when $\sigma = 8$.
6. True or false: "If $n$ is increased from 25 to 100, the standard deviation of $\bar X$ is halved." Explain.
7. A quality inspector computes $P(X > 52)$ for one item instead of $P(\bar X > 52)$ for the mean of 25 items, where $X \sim N(50, 100)$. Explain how the two probabilities differ.

```youtube
id: TuBAhUK9fWc
title: Sampling distribution of the sample means (Normal distribution) | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $E(\bar X) = \mu$ and $\operatorname{Var}(\bar X) = \frac{\sigma^2}{n}$, so the standard deviation is $\frac{\sigma}{\sqrt n}$. (1 mark)
2. $\sigma = 6$, standard error $= \frac{6}{3} = 2$. $z = \frac{63-60}{2} = 1.5$, so $P(\bar X > 63) = P(Z > 1.5) = 1 - 0.9332 = 0.0668$. (3 marks)
3. $\sigma = 10$, standard error $= \frac{10}{5} = 2$. $z = \frac{496-500}{2} = -2$, so $P(\bar X < 496) = P(Z < -2) = 0.0228$. (3 marks)
4. $\sigma = 4$, standard error $= \frac{4}{4} = 1$. $z_1 = -1$, $z_2 = 1.5$. $P = \Phi(1.5) - \Phi(-1) = 0.9332 - 0.1587 = 0.7745$. (3 marks)
5. $\frac{8}{\sqrt n} \le 1$ gives $\sqrt n \ge 8$, so $n \ge 64$; smallest $n = 64$. (2 marks)
6. True. Standard error is $\sigma/\sqrt n$: from $\sigma/5$ to $\sigma/10$, which is half. (2 marks)
7. For one item the standard deviation is $\sigma = 10$, so $z = \frac{52-50}{10} = 0.2$ and $P(X > 52) = 0.4207$. For the mean of 25 the standard error is $\frac{10}{5} = 2$, so $z = \frac{52-50}{2} = 1$ and $P(\bar X > 52) = 0.1587$. The mean of a sample is much less likely to exceed 52. (3 marks)
