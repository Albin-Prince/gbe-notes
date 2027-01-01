**Specification:** OCR A Level Mathematics A H240 — 2.04h Selecting an appropriate distribution (Statistical distributions).

## What you need to know

**Analogy:** choosing a distribution is like choosing a tool for a job: count the number of successes in fixed independent tries, and the binomial is the right tool; measure a continuous quantity that heaps up symmetrically around a mean, and the normal is the right tool. If neither fits, say so rather than forcing the tool.

### 1. Step 1 — what kind of variable is it?

| Variable | Type | Typical models |
|---|---|---|
| Number of successes in $n$ trials | discrete count | binomial |
| Number on a fair die (1 to 6) | discrete, equally likely | discrete uniform |
| Any discrete count with listed probabilities | discrete | general discrete distribution |
| Height, mass, time, length | continuous measurement | normal (if symmetric bell-shaped) |

A distribution-choice question usually gives a word description of a real situation, not numbers. Your first job is to decide whether the variable is a count (discrete) or a measurement (continuous).

### 2. Step 2 — for a count, check the binomial conditions

A **binomial** model $X\sim B(n,p)$ fits a count when all four hold:

1. a **fixed number** $n$ of trials;
2. each trial has **two outcomes** (define which one is "success");
3. trials are **independent**;
4. the probability of success **$p$ is constant** for every trial.

If all four hold, state the variable, $n$ and $p$, and write $X\sim B(n,p)$. Use $E(X)=np$ and $\operatorname{Var}(X)=np(1-p)$.

If a condition fails, say which one fails and what to do instead: for sampling without replacement from a small group, trials are not independent, so a binomial is not valid (use a tree diagram or another method). If there is no fixed number of trials, there is no binomial model.

### 3. Step 3 — for a measurement, check the normal conditions

A **normal** model $X\sim N(\mu,\sigma^2)$ fits a continuous variable when:

1. the distribution is roughly **symmetric** about the mean and **bell-shaped** (check a histogram);
2. the mean and median are close (a sign of symmetry);
3. about 68% of values lie within $\mu\pm\sigma$ and about 95% within $\mu\pm2\sigma$;
4. values cannot be strongly bounded or skewed.

If so, estimate $\mu$ and $\sigma$ from the data and write $X\sim N(\mu,\sigma^2)$. If the data are skewed, have several peaks or clear outliers, a normal model is not suitable.

### 4. Step 4 — other models

Some situations fit neither simple model:

- A **discrete uniform distribution** gives equal probability to every one of a fixed list of values (a fair die, a random digit).
- A **general discrete distribution** uses relative frequencies from data or a given formula; check that the probabilities sum to 1.
- If no model fits, use the raw data, a histogram or an empirical approach, and say why a standard model is unsuitable.

### 5. Step 5 — always comment on the model

After choosing a model:

1. State its name and parameters in the context of the question.
2. Give the conditions that hold and, where relevant, the assumption you are making.
3. Interpret any probability or mean as a proportion or average in context.
4. For "explain why the model may not be appropriate", name the failed condition: independence, constant $p$, fixed $n$, symmetry, or bounded data.

## Key terms

| Term | Meaning |
|---|---|
| Discrete random variable | A count with separate values that can be listed. |
| Continuous random variable | A measurement that can take any value in a range. |
| Binomial model | $B(n,p)$ for the number of successes in $n$ independent trials with constant $p$. |
| Normal model | $N(\mu,\sigma^2)$ for a continuous, symmetric, bell-shaped variable. |
| Discrete uniform distribution | Every allowed value has the same probability. |
| Parameter | A number fixing the model, e.g. $n,p$ or $\mu,\sigma^2$. |
| Independence | Trials do not affect each other's probabilities. |
| Constant $p$ | The probability of success is the same in every trial. |
| Skewed | Not symmetric; one tail is longer than the other. |
| Model assumption | A condition assumed to hold so that the model can be used. |

## Worked examples

### Example 1 — choosing and justifying

For each situation, say which distribution is appropriate and why.

(a) The number of defective items in a box of 50, where each item is independently defective with probability 0.02.
(b) The heights of adult women in a large population.
(c) The number of red cards drawn when 4 cards are drawn without replacement from a pack of 52.
(d) The number shown when a fair die is rolled once.

1. (a) Count of successes in 50 independent trials with constant $p$: $X\sim B(50,0.02)$. (B1)
2. (b) Continuous measurement, symmetric bell-shaped in a large population: normal model, $X\sim N(\mu,\sigma^2)$. (B1)
3. (c) Not binomial: trials are not independent (the pack's mix changes without replacement). A tree diagram or hypergeometric counting is needed. (B1)
4. (d) Six outcomes, each with probability $\frac16$: discrete uniform distribution. (B1)

### Example 2 — binomial model with a probability

A manufacturer says 5% of its components are faulty, independently of each other. A quality inspector checks 40 components. Let $X$ be the number of faulty components. (a) State the model. (b) Find $P(X=0)$. (c) Find $P(X\ge 4)$.

1. Fixed $n=40$, two outcomes (faulty or not), constant $p=0.05$, independent (stated): $X\sim B(40,0.05)$. (B1 B1)
2. $P(X=0)=(0.95)^{40}=0.128\,512\ldots\approx0.1285$. (M1 A1)
3. $P(X\ge 4)=1-P(X\le 3)=1-0.861\,850=0.138\,150\approx0.1381$ using `BinomCdf(40, 0.05, 3)`. (M1 A1)

### Example 3 — normal model from a summary

A large data set of 500 adult heights (cm) has mean 172 and standard deviation 6, and its histogram is symmetric and bell-shaped. (a) State a suitable model. (b) Estimate how many heights lie between 160 cm and 184 cm.

1. Continuous, symmetric, bell-shaped: $X\sim N(172,36)$ (since $\sigma^2=6^2=36$). (B1 A1)
2. $z_1=\frac{160-172}{6}=-2$ and $z_2=\frac{184-172}{6}=2$. (M1)
3. $P(160<X<184)=P(-2<Z<2)=0.9772-0.0228=0.9545$. (M1 A1)
4. Expected number $=500\times0.9545=477.25\approx477$ heights. (A1)

### Example 4 — explaining why a model is unsuitable

A binomial model is suggested for the number of people out of 100 who catch an illness on a flight. Give two reasons why the binomial model may not be appropriate.

1. Passengers are not independent: people sitting near each other or travelling together are more likely to infect each other, so the trials are not independent. (B1)
2. The probability of catching the illness is not constant: some passengers are vaccinated, some sit further from the infectious passenger, so $p$ varies from person to person. (B1)
3. So the binomial model is only an approximation; the independence and constant-$p$ conditions both fail. (E1)

## Exam technique and mark-scheme wording

- **Name the distribution and its parameters in context**: "Let $X$ be the number of faulty components in a sample of 40; $X\sim B(40,0.05)$" earns both the model mark and the parameter mark.
- **Match conditions to the question's words**: "independently" gives independence; "probability 0.02 for each" gives constant $p$; "a sample of 30" gives fixed $n$; "histogram is symmetric" supports a normal model.
- **When a model fails, state the condition by name**: "trials are not independent because sampling is without replacement" is worth a mark; "not binomial" alone is not.
- **Use "suitable" and "appropriate" in your sentence**: "a binomial model is appropriate because ...".
- **For normal models, give the variance** in the notation: $N(172,36)$ for mean 172 and standard deviation 6.
- **Interpret the final answer**: a probability is the long-run proportion; a mean is the average per trial group.

## Common examiner mistakes

- **Choosing binomial for a continuous measurement:** heights, masses and times are continuous, so use a normal model (if symmetric) not a binomial.
- **Forgetting the fixed $n$ or constant $p$ when saying "binomial":** list all four conditions in words for the situation.
- **Ignoring non-independence in sampling without replacement:** a binomial is not valid when the group is small relative to the sample.
- **Writing the standard deviation as the variance in $N(\mu,\sigma^2)$:** square the standard deviation first.
- **Using a normal model for skewed data:** check the histogram and mean versus median.
- **Mixing up parameter and statistic:** the model's parameters ($p$, $\mu$, $\sigma$) are properties of the population, not of one sample, though we estimate them from a sample.
- **Giving a probability without the context or variable definition:** state what $X$ is and what the probability means.

## Self-check quiz

1. List the four conditions for a binomial model.
2. State whether a binomial model is suitable for each. If not, give a reason.
   (a) Number of faulty items in a box of 50, each independently faulty with probability 0.02.
   (b) Number of red cards drawn in 4 draws without replacement from 52.
   (c) Number of sixes in 20 rolls of a fair die.
   (d) Number of boys in a family of 4 children, assuming each child is equally likely to be a boy or a girl and independently so.
3. State whether a normal model is suitable for each, with a reason.
   (a) Heights of adult women.
   (b) Waiting times at a clinic with a long right-hand tail.
   (c) Masses of apples with a symmetric bell-shaped histogram.
4. A manufacturer says 5% of components are faulty, independently. 40 are checked. Define $X$ and state its distribution.
5. Using the model in question 4, find $P(X=0)$ and $P(X\ge 4)$.
6. Heights are modelled by $N(172,36)$ and 500 heights are recorded. Estimate how many lie between 160 cm and 184 cm.
7. Give two reasons why a binomial model may fail for "the number of passengers out of 100 who catch an illness on a flight".
8. A fair die is rolled once. Name a suitable distribution and give its mean.

```youtube
id: SmjepW2Mb28
title: Normal Approximation to Binomial distribution (Continuity Corrections): ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Fixed number of trials $n$; two outcomes per trial (success or failure); independent trials; constant probability $p$.
2. (a) Yes: $B(50,0.02)$.
   (b) No: trials are not independent (and $p$ changes), since cards are not replaced.
   (c) Yes: $B(20,\frac16)$.
   (d) Yes: $B(4,0.5)$, under the stated independence assumption.
3. (a) Yes, if the histogram is symmetric and bell-shaped; heights are continuous.
   (b) No: the histogram is skewed (long right tail) and waiting times cannot be negative.
   (c) Yes: symmetric and bell-shaped, continuous.
4. $X$ = number of faulty components in 40; $X\sim B(40,0.05)$.
5. $P(X=0)=(0.95)^{40}=0.1285$; $P(X\ge 4)=1-P(X\le 3)=1-0.8619=0.1381$.
6. $z=-2$ and $z=2$; $P=0.9545$; $500\times0.9545=477.25$, about 477 heights.
7. Passengers are not independent (people near each other or travelling together) and $p$ is not constant (some are vaccinated or further away).
8. Discrete uniform on $1,2,3,4,5,6$; mean $=\frac{1+2+3+4+5+6}{6}=3.5$.
