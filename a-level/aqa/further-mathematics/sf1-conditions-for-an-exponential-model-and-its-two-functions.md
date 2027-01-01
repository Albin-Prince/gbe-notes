**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SF1.

## What you need to know

**Analogy:** the exponential distribution is the "waiting room clock" of a Poisson process. If people arrive at a ticket desk at a steady average rate, the time you wait for the next arrival is exponential.

### 1. What the exponential distribution models

The exponential distribution models the **waiting time** until the next event when events happen:

1. singly (one at a time, never two exactly together);
2. independently of one another (an event does not make the next one more or less likely);
3. at a **constant average rate** in continuous time, measured by the rate parameter $\lambda > 0$ (events per unit of time);
4. with the clock starting at any moment after which nothing special has just happened (the memoryless property, SF4).

The random variable $X$ is the time until the next event and is written $X \sim \operatorname{Exp}(\lambda)$. Units matter: if $\lambda$ is in calls per minute, then $X$ is in minutes.

### 2. Why the rate, not the mean, is the parameter

A large $\lambda$ means events arrive often, so waiting times are short. A small $\lambda$ means rare events, so waiting times are long. The mean waiting time is therefore $1/\lambda$ (the reciprocal of the rate), which is confirmed in SF3.

### 3. The probability density function (PDF)

For $x \ge 0$ the density is

$$f(x) = \lambda e^{-\lambda x},$$

and $f(x) = 0$ for $x < 0$. A density is not a probability: probabilities are areas under $f$. Check that the total area is 1:

$$ \int_0^\infty \lambda e^{-\lambda x}\,dx = \left[-e^{-\lambda x}\right]_0^\infty = 0 - (-1) = 1. $$

The curve is highest at $x = 0$, where $f(0) = \lambda$, falls steadily and never reaches 0. So the mode is 0, the distribution is **right-skewed** (a long tail to the right) and it has no upper limit.

### 4. The cumulative distribution function (CDF)

$F(x) = P(X \le x)$ is found by integrating the density from 0 to $x$:

$$F(x) = \int_0^x \lambda e^{-\lambda t}\,dt = \left[-e^{-\lambda t}\right]_0^x = 1 - e^{-\lambda x} \quad \text{for } x \ge 0,$$

and $F(x) = 0$ for $x < 0$. Checks: $F(0) = 1 - 1 = 0$, $F(x) \to 1$ as $x \to \infty$, and differentiating gives $F'(x) = \lambda e^{-\lambda x} = f(x)$.

A very useful shortcut follows:

$$P(X > x) = 1 - F(x) = e^{-\lambda x}.$$

Remember that for a continuous variable $P(X \ge x) = P(X > x)$ and $P(X \le x) = P(X < x)$.

### 5. Mean, variance, standard deviation and median (summary)

These results are proved in SF3:

- $E(X) = \frac{1}{\lambda}$;
- $\operatorname{Var}(X) = \frac{1}{\lambda^2}$;
- standard deviation $= \frac{1}{\lambda}$, the same number as the mean;
- median $m$ solves $1 - e^{-\lambda m} = \frac{1}{2}$, so $m = \frac{\ln 2}{\lambda}$.

Since $\ln 2 \approx 0.693 < 1$, the median is always less than the mean: the long right tail pulls the mean to the right. The distribution is not symmetric about the mean.

### 6. Method for an exponential question

1. Write down $\lambda$ with its units; if the mean is given, use $\lambda = 1/\text{mean}$.
2. Decide whether the question wants $f$, $F$ or a probability.
3. For $P(X \le a)$ use $1 - e^{-\lambda a}$; for $P(X > a)$ use $e^{-\lambda a}$.
4. For $P(a < X < b)$ use $e^{-\lambda a} - e^{-\lambda b}$ (SF2).
5. State the answer to the requested accuracy, with units (minutes, seconds, and so on).

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential distribution | The distribution of the waiting time between independent events at a constant rate |
| Rate parameter $\lambda$ | Average number of events per unit of time, $\lambda > 0$ |
| Continuous random variable | A variable that can take any value in an interval, such as a time |
| Probability density function, $f(x)$ | The formula whose area over an interval gives the probability of that interval |
| Cumulative distribution function, $F(x)$ | $P(X \le x)$, the area under $f$ to the left of $x$ |
| Support | The set of values with positive density; here $x \ge 0$ |
| Waiting time | The time from now until the next event |
| Memoryless property | The future wait has the same distribution whatever time has already passed (SF4) |
| Right-skewed | A distribution with a long tail on the right; mean > median |
| Median | The value $m$ with $F(m) = 0.5$; for the exponential $m = \ln 2 / \lambda$ |
| Mode | The most likely single region of the density; for the exponential it is at $x = 0$ |
| Poisson process | Events occurring singly, independently, at a constant rate in continuous time |

## Worked examples

### Example 1: show that $f$ is a valid density and find $F$ (4 marks)

A continuous random variable $X$ has density $f(x) = \lambda e^{-\lambda x}$ for $x \ge 0$ and $0$ otherwise, where $\lambda > 0$. Show that $f$ is a valid probability density function and find $F(x)$.

Solution: $\int_0^\infty \lambda e^{-\lambda x}\,dx = \left[-e^{-\lambda x}\right]_0^\infty$ (M1) $= 0 - (-1) = 1$, and $f(x) \ge 0$ for all $x$ (A1). So $f$ is a valid density. For $x \ge 0$, $F(x) = \int_0^x \lambda e^{-\lambda t}\,dt = \left[-e^{-\lambda t}\right]_0^x = 1 - e^{-\lambda x}$ (M1), with $F(x) = 0$ for $x < 0$ (A1).

### Example 2: a call centre (6 marks)

Calls arrive at a call centre at a constant average rate of $0.2$ per minute, independently and one at a time. The waiting time $T$ minutes until the next call is modelled by an exponential distribution with $\lambda = 0.2$. Find the mean, variance and standard deviation of $T$, the median of $T$, and $P(T \le 5)$.

Solution: mean $= \frac{1}{\lambda} = \frac{1}{0.2} = 5$ minutes (M1 A1). Variance $= \frac{1}{\lambda^2} = \frac{1}{0.04} = 25$ minutes$^2$ (M1 A1). Standard deviation $= \frac{1}{\lambda} = 5$ minutes. Median $m$: $1 - e^{-0.2m} = 0.5$, so $e^{-0.2m} = 0.5$, $-0.2m = \ln 0.5$, $m = \frac{\ln 2}{0.2} \approx 3.47$ minutes (3 s.f.) (M1 A1). $P(T \le 5) = 1 - e^{-0.2 \times 5} = 1 - e^{-1} \approx 0.632$ (3 s.f.).

### Example 3: finding $\lambda$ from the mean (1 marks)

A machine breaks down at a constant average rate, independently and one at a time. The mean time between breakdowns is 12 days. Find $\lambda$, write down the density and the distribution function of the waiting time $T$ days, and find $P(T \le 6)$.

Solution: $\lambda = \frac{1}{\text{mean}} = \frac{1}{12}$ per day (M1 A1). So $f(t) = \frac{1}{12}e^{-t/12}$ for $t \ge 0$ and $F(t) = 1 - e^{-t/12}$ for $t \ge 0$ (A1). $P(T \le 6) = 1 - e^{-6/12} = 1 - e^{-0.5} \approx 1 - 0.6065 = 0.393$ (3 s.f.) (M1 A1).

### Example 4: is the model suitable? (3 marks)

A student models the time between buses arriving at a stop as an exponential distribution with $\lambda = 6$ per hour. Give one reason why this model may not be suitable.

Solution: buses run to a timetable, so arrivals are not independent and the rate is not constant throughout the hour (for example two buses may come close together) (B1). The exponential model requires events to occur singly, independently and at a constant average rate (B1); a timetable breaks these conditions, so waiting times are better modelled in clusters around departure times (B1).

## Exam technique and mark-scheme wording

- State $\lambda$ with its units before substituting. "$\lambda = 0.2$ per minute" earns the parameter mark; a bare number can lose it.
- For "write down" questions on $F(x)$, write both branches: $F(x) = 1 - e^{-\lambda x}$ for $x \ge 0$ and $F(x) = 0$ for $x < 0$.
- "Show that" for a density needs two things: non-negative everywhere and total integral 1. Show the limits $0$ and $\infty$ explicitly.
- A1 marks for probabilities need 3 significant figures unless the question asks for exact values; exact forms such as $1 - e^{-1}$ or $\ln 2 / 0.2$ are often accepted and safer.
- For "give a reason why the model may not be suitable" (AO3), name the broken condition (constant rate or independence) and link it to the context. "It is only a model" earns nothing.
- Do not use the normal distribution or symmetry arguments for an exponential; the skew is the point of the question.

## Common examiner mistakes

1. Writing the density as $e^{-\lambda x}$ and forgetting the factor $\lambda$. The density is $\lambda e^{-\lambda x}$; without $\lambda$ the area is $1/\lambda$, not 1.
2. Using $F(x) = 1 - e^{-\lambda x}$ for negative $x$. For $x < 0$, $F(x) = 0$, because waiting times cannot be negative.
3. Mixing up variance and standard deviation: $\operatorname{Var}(T) = 1/\lambda^2$ but the standard deviation is $1/\lambda$, the same number as the mean.
4. Giving the mean as $\lambda$ instead of $1/\lambda$. The mean waiting time is the reciprocal of the rate.
5. Using the wrong units: $\lambda = 0.2$ per minute needs times in minutes, so 2 hours must be converted to 120 minutes before substituting.
6. Treating the median as the mean. The median is $\ln 2/\lambda \approx 0.693/\lambda$, which is less than the mean $1/\lambda$.
7. Assuming the distribution is symmetric about the mean. It is right-skewed, so $P(X > \text{mean}) = e^{-1} \approx 0.368$, not 0.5.
8. Writing $P(X \ge x) = 1 - e^{-\lambda x}$ for the upper tail. The upper tail is $P(X > x) = e^{-\lambda x}$; the lower tail is $1 - e^{-\lambda x}$.

## Self-check quiz

1. A random variable $X \sim \operatorname{Exp}(\lambda)$ has $\lambda = 0.4$ per hour. State the mean and the standard deviation of $X$.
2. Write down the density $f(x)$ and distribution function $F(x)$ of $X \sim \operatorname{Exp}(2)$ for all real $x$.
3. The waiting time $T$ seconds until the next customer arrives has mean 25 seconds, and the exponential model is appropriate. Find $\lambda$.
4. For $T \sim \operatorname{Exp}(0.1)$ (time in minutes), find $P(T \le 10)$.
5. For $X \sim \operatorname{Exp}(0.25)$, find the median of $X$ in exact form and to 3 significant figures.
6. A shop receives customers at a rate of 1.5 per minute. State two conditions that must hold for the waiting time to the next customer to be modelled by an exponential distribution.
7. Show that $f(x) = 3e^{-3x}$ for $x \ge 0$, and $0$ otherwise, is a valid probability density function.
8. For $X \sim \operatorname{Exp}(\lambda)$, explain why the median is less than the mean.

## Self-check answers

1. Mean $= 1/0.4 = 2.5$ hours; standard deviation $= 1/0.4 = 2.5$ hours. (M1 reciprocal, A1 both)
2. For $x \ge 0$: $f(x) = 2e^{-2x}$ and $F(x) = 1 - e^{-2x}$. For $x < 0$: $f(x) = 0$ and $F(x) = 0$. (A1 density, A1 both branches of $F$)
3. $\lambda = 1/\text{mean} = 1/25 = 0.04$ per second. (M1 A1)
4. $P(T \le 10) = 1 - e^{-0.1 \times 10} = 1 - e^{-1} \approx 0.632$. (M1, A1)
5. $m = \ln 2 / \lambda = \ln 2 / 0.25 = 4\ln 2 \approx 2.77$. (M1 substituting, A1 exact, A1 3 s.f.)
6. Customers arrive singly, independently, and at a constant average rate in continuous time (any two of these). (B1 B1)
7. $\int_0^\infty 3e^{-3x}\,dx = \left[-e^{-3x}\right]_0^\infty = 0 - (-1) = 1$ (M1), and $3e^{-3x} > 0$ for $x \ge 0$ (A1), so it is a valid density.
8. The median solves $e^{-\lambda m} = 0.5$, so $m = \ln 2 / \lambda \approx 0.693/\lambda$. Since $\ln 2 < 1$, the median is less than the mean $1/\lambda$; the long right tail pulls the mean to the right (B1 B1).
