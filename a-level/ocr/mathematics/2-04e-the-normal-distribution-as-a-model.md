**Specification:** OCR A Level Mathematics A H240 — 2.04e The normal distribution as a model (Statistical distributions).

## What you need to know

**Analogy:** a class of students' heights makes a heap: most are near the class average, a few are very short or very tall, and the heap is roughly the same on both sides. A normal curve is the smooth shape that fits that heap.

### 1. Continuous random variables

A **continuous** random variable measures something and can take any value in an interval: mass, length, time, temperature. Its probability cannot be listed at single points. Instead, probability is represented by the **area under a curve**, called the **probability density function** (pdf). The total area under the curve is 1, and $P(a<X<b)$ is the area between $a$ and $b$.

For a continuous variable, $P(X=x)=0$ for every single value $x$, and $P(X\le a)=P(X<a)$.

### 2. The normal distribution

A continuous variable $X$ has a **normal distribution** if its pdf is the bell-shaped curve

$$f(x)=\frac{1}{\sigma\sqrt{2\pi}}\,e^{-\frac{(x-\mu)^2}{2\sigma^2}}.$$

You do not need to integrate this. Its properties are what matter:

- It is **symmetric** about the vertical line $x=\mu$, which is the mean, the median and the mode.
- It is bell-shaped and **extends for ever** in both directions, getting closer to the axis without touching it.
- The **total area** under the curve is 1.
- The **points of inflection** (where the curve changes from bending down to bending up) are at $x=\mu-\sigma$ and $x=\mu+\sigma$.

We write

$$X\sim N(\mu,\sigma^2),$$

where $\mu$ is the mean and $\sigma^2$ is the **variance**. The second parameter is the variance, not the standard deviation; the standard deviation is $\sigma=\sqrt{\sigma^2}$.

### 3. The 68–95–99.7 rule

For any normal distribution:

- about **68%** (roughly two-thirds) of the values lie within $\mu\pm\sigma$;
- about **95%** lie within $\mu\pm2\sigma$;
- almost all (about **99.7%**) lie within $\mu\pm3\sigma$.

So $\sigma$ controls the spread: a larger $\sigma$ gives a wider, flatter bell with the same centre; changing $\mu$ slides the whole curve left or right.

### 4. The standard normal distribution

The normal distribution with mean 0 and variance 1 is the **standard normal**:

$$Z\sim N(0,1).$$

Every normal variable can be converted to $Z$ by **standardising**:

$$Z=\frac{X-\mu}{\sigma},$$

which subtracts the mean (centres at 0) and divides by the standard deviation (scales the spread to 1). Probabilities for any normal distribution are therefore found from the standard normal distribution (see 2.04f).

### 5. Shifting and scaling

If $X\sim N(\mu,\sigma^2)$ then for constants $a$ and $b$,

$$aX+b\sim N\!\left(a\mu+b,\;a^2\sigma^2\right).$$

The mean is shifted and scaled, and the variance is multiplied by $a^2$: this is the usual rule for combining a random variable with a constant.

### 6. Using a normal model

1. Say why the variable is continuous and why a symmetric bell is plausible (for example, many small independent effects add together).
2. Estimate $\mu$ and $\sigma$ from the data (mean and standard deviation of a large sample), and write $X\sim N(\mu,\sigma^2)$.
3. Use the model to find probabilities or to predict a proportion of a population.
4. Comment on the fit: check a histogram is roughly symmetric and bell-shaped; note that the normal model allows impossible negative values if the variable cannot be negative, and that real data may be skewed or have outliers.

## Key terms

| Term | Meaning |
|---|---|
| Continuous random variable | A variable that can take any value in a range, e.g. a measured mass. |
| Probability density function (pdf) | The curve whose area gives probabilities for a continuous variable. |
| Normal distribution | A continuous bell-shaped symmetric distribution written $N(\mu,\sigma^2)$. |
| $\mu$ | The mean; centre of symmetry of the normal curve. |
| $\sigma^2$ | The variance; measures the spread. |
| $\sigma$ | The standard deviation, $\sqrt{\sigma^2}$; a typical distance from the mean. |
| Standard normal distribution | $Z\sim N(0,1)$, mean 0 and variance 1. |
| Standardising | Converting $X$ to $Z=\frac{X-\mu}{\sigma}$. |
| Point of inflection | A point where the curve stops bending one way and starts bending the other; at $\mu\pm\sigma$ for a normal curve. |
| Parameter | A number fixing the distribution; here $\mu$ and $\sigma^2$. |

## Worked examples

### Example 1 — reading off the parameters

$X\sim N(20,9)$. State the mean and the standard deviation of $X$, and find the two points of inflection.

1. Comparing with $N(\mu,\sigma^2)$: $\mu=20$ and $\sigma^2=9$. (B1)
2. $\sigma=\sqrt{9}=3$. (M1 A1)
3. Points of inflection are at $\mu\pm\sigma$: $20-3=17$ and $20+3=23$. (A1)

### Example 2 — using the 68–95–99.7 rule

$X\sim N(50,25)$. Between which values do about 95% of the values of $X$ lie? About what percentage lies between 45 and 55?

1. $\sigma=\sqrt{25}=5$. (M1)
2. 95% lie within $\mu\pm2\sigma$: $50\pm2(5)$, so between 40 and 60. (A1)
3. 45 and 55 are $\mu\pm\sigma$, so about 68% of values lie between them. (A1)

### Example 3 — a linear transformation

$X\sim N(20,9)$. Find the distribution of $Y=2X+5$.

1. Mean: $E(Y)=2E(X)+5=2(20)+5=45$. (M1)
2. Variance: $\operatorname{Var}(Y)=2^2\operatorname{Var}(X)=4(9)=36$. (M1 A1)
3. So $Y\sim N(45,36)$. (A1)

### Example 4 — using a normal model and commenting on it

The masses of apples from an orchard have mean 160 g and standard deviation 12 g. A normal model is assumed. (a) Write down the model. (b) Estimate the proportion of apples with mass between 148 g and 172 g. (c) Give one reason why the model may not be exact.

1. $M\sim N(160,12^2)$, i.e. $N(160,144)$. (B1)
2. $148=160-12$ and $172=160+12$, which is $\mu\pm\sigma$. (M1)
3. About 68% (two-thirds) of apples have masses in this range. (A1)
4. The model is not exact because masses are bounded below (no apple has negative mass), the true distribution may be slightly skewed, and 12 g is only an estimate from a sample. (B1)

## Exam technique and mark-scheme wording

- **Write the distribution with the variance**: "$X\sim N(20,9)$" means variance 9. If you are given a standard deviation, square it for the notation: $\sigma=3$ gives $N(20,9)$.
- **State the mean and standard deviation in words when asked**: "mean 20, standard deviation 3", not just the numbers.
- **Learn the key phrases**: "symmetric", "bell-shaped", "centred at $\mu$", "points of inflection at $\mu\pm\sigma$", "about 68% within one standard deviation of the mean", "95% within two", "almost all within three".
- **For "explain why a normal model may be suitable"**: mention a continuous measurement, a roughly symmetric distribution, and data clustered near the mean.
- **For "give a limitation"**: impossible values (negative masses or times), possible skew, outliers, or estimates of $\mu$ and $\sigma$ taken from a sample.

## Common examiner mistakes

- **Writing the standard deviation as the second parameter:** $N(20,3)$ is wrong when $\sigma=3$; it must be $N(20,9)$. If you write $\sigma$ explicitly, write $N(20,3^2)$.
- **Forgetting to take the square root:** $\sigma=\sqrt{\text{variance}}$ before using $\mu\pm\sigma$ or standardising.
- **Using $\operatorname{Var}(2X+5)=2\operatorname{Var}(X)$:** the constant is squared, so $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$.
- **Saying the normal curve touches the axis:** it approaches the axis but never meets it, and it continues for ever in both directions.
- **Giving the mean as the peak only:** the mean is also the median and the mode for a normal distribution, but state the centre, not just "the top".
- **Thinking a normal distribution can model any data:** skewed data, data with outliers and data bounded on one side (like times) may not be well modelled.
- **Writing $P(X=x)>0$:** for a continuous variable $P(X=x)=0$; use an interval.

## Self-check quiz

1. State two properties of the pdf curve of a normal distribution.
2. $X\sim N(20,9)$. State the mean and the standard deviation.
3. $X\sim N(50,25)$. Between which values do about 95% of the values lie?
4. $X\sim N(20,9)$. Find the distribution of $Y=3X-4$.
5. The points of inflection of a normal curve are at 17 and 23. Find $\mu$ and $\sigma$.
6. About what percentage of the values of $X\sim N(100,16)$ lies between 88 and 112?
7. Give one reason why a normal model may be unsuitable for the time taken by students to travel to school.
8. Explain why $P(X=70)=0$ for a continuous random variable $X$.

```youtube
id: ed-vkd46_m4
title: Normal Distribution | Calculating Probability using Tables (1 of 4)
channel: ExamSolutions
```

## Self-check answers

1. Symmetric about $x=\mu$; bell-shaped; total area 1; extends for ever; points of inflection at $\mu\pm\sigma$. (Any two.)
2. Mean $\mu=20$; variance $\sigma^2=9$, so $\sigma=3$.
3. $\sigma=5$; $\mu\pm2\sigma=50\pm10$, so between 40 and 60 (about 95%).
4. $E(Y)=3(20)-4=56$; $\operatorname{Var}(Y)=9(9)=81$; so $Y\sim N(56,81)$.
5. $\mu$ is the midpoint: $\frac{17+23}{2}=20$; $\sigma=23-20=3$.
6. $\sigma=4$; 88 and 112 are $\mu\pm3\sigma$, so almost all, about 99.7%.
7. Travel times cannot be negative, are often right-skewed (a few very long journeys), and have a lower bound, so a symmetric unbounded normal curve may fit badly.
8. For a continuous variable probability is area under the curve; a single point has zero width, so it has zero area.
