**Specification:** OCR A Level Mathematics A H240 — 2.04f Calculating probabilities for a normal distribution (Statistical distributions).

## What you need to know

**Analogy:** a normal distribution in different units is like the same journey measured in miles or kilometres. Dividing by the standard deviation after subtracting the mean converts any bell curve to one standard bell, $N(0,1)$, so one table or calculator function works for all of them.

### 1. Standardising

If $X\sim N(\mu,\sigma^2)$, then the **standardised value** (or **z-value**) is

$$z=\frac{x-\mu}{\sigma},$$

and $Z\sim N(0,1)$. A $z$-value counts how many standard deviations $x$ lies above the mean: $z=1.5$ means 1.5 standard deviations above the mean; $z=-2$ means 2 standard deviations below.

The **standard normal** distribution has cumulative probabilities $\Phi(z)=P(Z<z)$, available from your calculator's normal cdf or tables. Useful values: $\Phi(1)=0.8413$, $\Phi(1.5)=0.9332$, $\Phi(2)=0.9772$, $\Phi(1.25)=0.8944$.

### 2. The symmetry rule

Because $N(0,1)$ is symmetric about 0,

$$\Phi(-z)=1-\Phi(z).$$

So $P(Z<-1.25)=1-0.8944=0.1056$. This lets you handle negative $z$-values with tables that only list positive ones.

### 3. The four probability shapes

For $X\sim N(\mu,\sigma^2)$, always **sketch the bell curve** and shade the area you want first.

1. **Left tail**: $P(X<a)=P\!\left(Z<\frac{a-\mu}{\sigma}\right)=\Phi(z)$.
2. **Right tail**: $P(X>a)=1-P(X\le a)=1-\Phi(z)$.
3. **Between**: $P(a<X<b)=\Phi(z_b)-\Phi(z_a)$, where $z_a=\frac{a-\mu}{\sigma}$ and $z_b=\frac{b-\mu}{\sigma}$.
4. **Outside two values**: $P(X<a \text{ or } X>b)=1-\left[\Phi(z_b)-\Phi(z_a)\right]$.

For a continuous variable $P(X<a)=P(X\le a)$: the boundary point has probability 0.

### 4. Finding $x$ from a probability (inverse normal)

When you know the probability and need the value:

1. Sketch the curve and shade the known area, marking the unknown boundary $x$.
2. Write the area as a left-tail probability: for a right tail $P(X>x)=p$, use $P(X<x)=1-p$.
3. Find the $z$-value with left-tail area $p$ from the inverse normal on your calculator, or from tables backwards.
4. Convert back: $x=\mu+\sigma z$.

Solve $z=\frac{x-\mu}{\sigma}$ for $x$: $x=\mu+z\sigma$.

### 5. Finding $\mu$ or $\sigma$ from a given probability

Use the same steps: standardise, so $\frac{x-\mu}{\sigma}=z$, then rearrange for the unknown. For example, if $P(X<x_0)=p$ and $z_p$ is the matching value, then $\mu=x_0-\sigma z_p$ or $\sigma=\frac{x_0-\mu}{z_p}$.

### 6. Calculator methods

Most calculators give normal probabilities directly: enter $\mu$ and $\sigma$ (not the variance), and the lower and upper limits. The inverse normal takes $\mu$, $\sigma$ and a left-tail area. If you use tables, standardise first.

## Key terms

| Term | Meaning |
|---|---|
| Standardise | Convert $x$ to $z=\frac{x-\mu}{\sigma}$. |
| $z$-value | The number of standard deviations a value is from the mean. |
| Standard normal distribution | $Z\sim N(0,1)$. |
| $\Phi(z)$ | $P(Z<z)$, the cumulative probability of the standard normal. |
| Left-tail probability | The area below a value. |
| Right-tail probability | The area above a value. |
| Symmetry rule | $\Phi(-z)=1-\Phi(z)$. |
| Inverse normal | The process of finding $x$ from a known probability. |
| Parameter | $\mu$ (mean) or $\sigma$ (standard deviation) in calculator inputs. |
| Continuous variable | A variable with no gaps in its possible values, so $P(X=a)=0$. |

## Worked examples

### Example 1 — left tail

$X\sim N(100,16)$. Find $P(X<106)$.

1. $\sigma=\sqrt{16}=4$. (B1)
2. Standardise: $z=\frac{106-100}{4}=1.5$. (M1)
3. $P(X<106)=P(Z<1.5)=\Phi(1.5)=0.9332$. (A1)

### Example 2 — right tail

$X\sim N(100,16)$. Find $P(X>92)$.

1. $z=\frac{92-100}{4}=-2$. (M1)
2. $P(X>92)=P(Z>-2)=1-\Phi(-2)$. (M1)
3. By symmetry $\Phi(-2)=1-\Phi(2)$, so $P(Z>-2)=\Phi(2)=0.9772$. (A1)

### Example 3 — between two values

$X\sim N(100,16)$. Find $P(95<X<108)$.

1. $z_1=\frac{95-100}{4}=-1.25$ and $z_2=\frac{108-100}{4}=2$. (M1)
2. $P(95<X<108)=P(-1.25<Z<2)=\Phi(2)-\Phi(-1.25)$. (M1)
3. $\Phi(2)=0.9772$ and $\Phi(-1.25)=1-\Phi(1.25)=1-0.8944=0.1056$. (M1)
4. $P=0.9772-0.1056=0.8716$ (4 d.p.). (A1)

### Example 4 — inverse normal

$X\sim N(100,16)$. Find the value $x$ such that $P(X<x)=0.1$.

1. Sketch: the area 0.1 is in the left tail, so $z$ is negative. (B1)
2. From the inverse normal, the $z$-value with left-tail area 0.1 is $z=-1.2816$ (3 d.p. $-1.282$). (M1)
3. $x=\mu+\sigma z=100+4(-1.2816)=100-5.126=94.874\ldots\approx94.87$. (M1 A1)
4. Check: 94.87 is below the mean 100, consistent with the left tail. (check)

### Example 5 — finding $\sigma$

The masses of a large batch of components are normally distributed with mean 60 g. 20% of the components have a mass less than 70 g. Find the standard deviation.

1. $P(X<70)=0.2$, so the $z$-value has left-tail area 0.2: $z=0.8416$. (M1)
2. $z=\frac{70-60}{\sigma}$, so $0.8416=\frac{10}{\sigma}$. (M1)
3. $\sigma=\frac{10}{0.8416}=11.88\ldots\approx11.9$ g. (A1)
4. Check: a value 10 g above the mean has 80% of the distribution below it, consistent with $\sigma\approx11.9$ g. (check)

## Exam technique and mark-scheme wording

- **Show the standardising step**: write $z=\frac{106-100}{4}=1.5$ explicitly; the method mark is for this line, not for the calculator output.
- **Sketch the curve**: a small bell curve with the shaded area and the $z$-values written on earns explanation marks and prevents tail errors.
- **Give 4 significant figures or 4 decimal places** for probabilities unless the question asks otherwise.
- **Show the inverse steps**: state the $z$-value you read from the inverse normal ("$z=-1.2816$"), then substitute into $x=\mu+\sigma z$. A bare answer loses the method mark.
- **The second parameter is the variance**: for $N(100,16)$, $\sigma=4$. State $\sigma=4$ before standardising.
- **"Find the value of $x$**" or "**find the upper quartile**" needs an inverse normal, not a forward probability.

## Common examiner mistakes

- **Using the variance as the standard deviation:** for $N(100,16)$ use $\sigma=4$, so divide by 4, not 16.
- **Forgetting $1-$ for a right tail:** $P(X>a)$ is the area above $a$. Sketch the curve to avoid giving the left-tail value by mistake.
- **Wrong sign for $z$ in the inverse normal:** a left-tail area below 0.5 has $z<0$; a right-tail of 0.1 means $z$ for a left tail of 0.9, about $+1.2816$.
- **Rearranging $z=\frac{x-\mu}{\sigma}$ wrongly:** $x=\mu+z\sigma$ (multiply by $\sigma$, then add $\mu$), not $\mu+z/\sigma$.
- **Applying a continuity correction to a normal variable:** it is only for approximating a discrete count by a normal; a true normal variable has no correction.
- **Not using the variance-to-$\sigma$ conversion before finding $\mu$ or $\sigma$:** check your answer is plausible against the sketch, e.g. $\sigma>0$.
- **Rounding $z$ too early:** keep 3–4 decimal places in $z$, then round the final answer.

## Self-check quiz

1. $X\sim N(100,16)$. Find $P(X<106)$.
2. $X\sim N(100,16)$. Find $P(X>92)$.
3. $X\sim N(100,16)$. Find $P(95<X<108)$.
4. $X\sim N(100,16)$. Find the value of $x$ such that $P(X<x)=0.1$.
5. The masses of components are modelled by $N(60,\sigma^2)$, and 20% have a mass less than 70 g. Find $\sigma$.
6. $Y\sim N(30,25)$. Find $P(Y>38)$.
7. Explain how you can find the upper quartile of a normal distribution.
8. The heights of a large group are modelled by $N(170,100)$. Find the probability that a height is between 170 cm and 180 cm.

```youtube
id: uxwkx4s7U18
title: Standard Normal Distribution Z~N(0,1) | Calculating Probabilities | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $z=\frac{106-100}{4}=1.5$; $P=0.9332$.
2. $z=-2$; $P(X>92)=P(Z>-2)=\Phi(2)=0.9772$.
3. $z_1=-1.25$, $z_2=2$; $P=0.9772-0.1056=0.8716$.
4. $z=-1.2816$; $x=100+4(-1.2816)=94.874\ldots\approx94.87$.
5. $P(X<70)=0.2$ gives $z=0.8416$; $\sigma=\frac{10}{0.8416}=11.88\ldots\approx11.9$ g.
6. $\sigma=5$; $z=\frac{38-30}{5}=1.6$; $P(Y>38)=1-\Phi(1.6)=1-0.9452=0.0548$.
7. The upper quartile is the value with $P(X<x)=0.75$: find the $z$-value with left-tail area 0.75 ($z=0.6745$) and use $x=\mu+\sigma z$.
8. $\sigma=10$; $z=0$ and $z=1$; $P(0<Z<1)=\Phi(1)-\Phi(0)=0.8413-0.5=0.3413$.
