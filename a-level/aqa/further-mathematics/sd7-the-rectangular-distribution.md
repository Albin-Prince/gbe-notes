**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SD7.

## What you need to know

The **rectangular distribution** (also called the **continuous uniform distribution**) models a continuous random variable that is equally likely to fall in any sub-interval of the same length inside a fixed interval $[a,b]$.

**Analogy:** a bus that arrives every 12 minutes and is perfectly reliable. If you turn up at a random moment, your waiting time is equally likely to be anywhere from 0 to 12 minutes: the probability lies in the length of a time interval, not in where it is. Its graph is a flat rectangle, which gives the distribution its name.

### 1. The density function

If $X$ is uniform (rectangular) on $[a,b]$, written $X\sim U(a,b)$, then
$$f(x)=\frac{1}{b-a}\quad\text{for } a\le x\le b,$$
and $f(x)=0$ otherwise.

Why $\dfrac{1}{b-a}$? The total area must be 1 and the graph is a rectangle of width $b-a$ and height $h$, so $h(b-a)=1$ and $h=\dfrac{1}{b-a}$.

The height must be positive, so $a<b$.

### 2. Probabilities are lengths

For $a\le c<d\le b$,
$$P(c\le X\le d)=\int_c^d \frac{1}{b-a}\,dx=\frac{d-c}{b-a}.$$
So the probability is the length of the interval divided by the total length $b-a$. For any interval the answer is the same whether the ends are included or not, since single points have probability 0.

### 3. The cumulative distribution function

Integrating from $a$ to $x$:
$$F(x)=0 \text{ for } x<a;\qquad F(x)=\frac{x-a}{b-a} \text{ for } a\le x\le b;\qquad F(x)=1 \text{ for } x>b.$$
On the support, $F$ is a straight line rising from 0 at $x=a$ to 1 at $x=b$.

### 4. Mean and variance

For $X\sim U(a,b)$:
$$E(X)=\frac{a+b}{2},\qquad \operatorname{Var}(X)=\frac{(b-a)^2}{12},\qquad \sigma=\frac{b-a}{\sqrt{12}}=\frac{b-a}{2\sqrt3}.$$

**Derivation of the mean:**
$$E(X)=\int_a^b x\cdot\frac{1}{b-a}\,dx=\frac{1}{b-a}\left[\frac{x^2}{2}\right]_a^b=\frac{b^2-a^2}{2(b-a)}=\frac{(b-a)(b+a)}{2(b-a)}=\frac{a+b}{2}.$$

**Derivation of the variance:** first
$$E(X^2)=\frac{1}{b-a}\left[\frac{x^3}{3}\right]_a^b=\frac{b^3-a^3}{3(b-a)}=\frac{b^2+ab+a^2}{3}.$$
Then
$$\operatorname{Var}(X)=E(X^2)-[E(X)]^2=\frac{b^2+ab+a^2}{3}-\frac{(a+b)^2}{4}=\frac{4(b^2+ab+a^2)-3(a^2+2ab+b^2)}{12}=\frac{(b-a)^2}{12}.$$

The variance depends only on the width $b-a$; shifting the interval changes the mean but not the spread.

### 5. Standard case $U(0,1)$

With $a=0$ and $b=1$: $f(x)=1$ on $[0,1]$, $F(x)=x$, $E(X)=\dfrac12$ and $\operatorname{Var}(X)=\dfrac{1}{12}$.

### 6. Using the distribution

Numbered method:

1. Identify $a$ and $b$ from the description ("equally likely between", "every 10 minutes", "rounded to the nearest ...").
2. Write down $f(x)$ or $F(x)$.
3. For a probability, draw or compute the length of the sub-interval and divide by $b-a$.
4. For the mean and variance, use the standard formulas.
5. When $a$ and $b$ are unknown, form two equations from $E(X)$ and $\operatorname{Var}(X)$: $a+b=2E(X)$ and $(b-a)^2=12\operatorname{Var}(X)$. Take the positive square root for $b-a$, then solve the simultaneous equations.

Common modelling examples: waiting time for a bus that runs every $T$ minutes is $U(0,T)$; the error when a number is rounded to the nearest whole number is $U(-0.5,0.5)$; the position of a point chosen at random on a rod of length $L$ measured from one end is $U(0,L)$.

### 7. Limitations as a model

Real waiting times, rounded errors and random positions are only approximately uniform: buses bunch, people round in certain directions, and measuring points are not perfectly arbitrary. State the assumptions: all sub-intervals of equal length are equally likely, and no value outside $[a,b]$ can occur.

## Key terms

| Term | Meaning |
| --- | --- |
| Rectangular distribution | The continuous uniform distribution on $[a,b]$, with constant pdf $\dfrac{1}{b-a}$ |
| Continuous uniform distribution | Same as rectangular distribution; written $X\sim U(a,b)$ |
| $a$ and $b$ | The lower and upper limits of the support, with $a<b$ |
| Width | $b-a$, the length of the support |
| Density height | $\dfrac{1}{b-a}$, so that the rectangle has area 1 |
| Support | The interval $[a,b]$ where $f(x)>0$ |
| Probability as length | $P(c<X<d)=\dfrac{d-c}{b-a}$ for $a\le c<d\le b$ |
| Mean | $\dfrac{a+b}{2}$, the midpoint of the interval |
| Variance | $\dfrac{(b-a)^2}{12}$ |
| Standard deviation | $\dfrac{b-a}{\sqrt{12}}$ |
| $U(0,1)$ | The standard uniform: mean $\dfrac12$, variance $\dfrac1{12}$ |
| Rounding error | The error from rounding to the nearest unit is modelled as $U(-0.5,0.5)$ |
| Modelling assumption | Every sub-interval of equal length inside $[a,b]$ has the same probability |

## Worked examples

### Example 1: mean, variance and probabilities (2 marks)

$X\sim U(2,10)$. Find $E(X)$, $\operatorname{Var}(X)$ and $P(3<X<7)$.

1. Here $a=2$ and $b=10$, so the width is $8$ and $f(x)=\dfrac18$ on $[2,10]$ (B1).
2. $E(X)=\dfrac{2+10}{2}=6$ (M1 A1).
3. $\operatorname{Var}(X)=\dfrac{(10-2)^2}{12}=\dfrac{64}{12}=\dfrac{16}{3}\approx5.33$ (M1 A1).
4. $P(3<X<7)=\dfrac{7-3}{10-2}=\dfrac48=\dfrac12$ (A1).

Standard deviation: $\sqrt{16/3}\approx2.31$.

### Example 2: waiting time model (3 marks)

A bus arrives every 12 minutes. A passenger arrives at a random time, independent of the timetable. The waiting time $W$ minutes is modelled as $W\sim U(0,12)$. Find the probability of waiting more than 8 minutes, and the probability of waiting between 4 and 9 minutes. Find the mean and variance of $W$.

1. Model statement: $f(w)=\dfrac{1}{12}$ for $0\le w\le12$ (B1).
2. $P(W>8)=\dfrac{12-8}{12}=\dfrac13$ (M1 A1).
3. $P(4<W<9)=\dfrac{9-4}{12}=\dfrac{5}{12}$ (A1).
4. $E(W)=\dfrac{0+12}{2}=6$ minutes; $\operatorname{Var}(W)=\dfrac{12^2}{12}=12$ minutes$^2$ (so the standard deviation is $\sqrt{12}\approx3.46$ minutes) (A1).

The model assumes the bus is never early or late and arrivals are independent of the timetable; in practice buses bunch, so real waiting times are often not uniform.

### Example 3: finding $a$ and $b$ from the mean and variance (1 marks)

$X\sim U(a,b)$ has mean 7 and variance 3. Find $a$ and $b$.

1. From the mean: $\dfrac{a+b}{2}=7$, so $a+b=14$ (M1 A1).
2. From the variance: $\dfrac{(b-a)^2}{12}=3$, so $(b-a)^2=36$ and $b-a=6$ (positive, because $b>a$) (M1 A1).
3. Add and subtract: $b=\dfrac{14+6}{2}=10$ and $a=\dfrac{14-6}{2}=4$ (A1).
4. Check: mean $\dfrac{4+10}{2}=7$ ✓ and variance $\dfrac{6^2}{12}=3$ ✓.

### Example 4: rounding error model (5 marks)

The error $E$ when a length is rounded to the nearest centimetre is modelled as $E\sim U(-0.5,0.5)$ cm. Find the probability that a rounded length is too large by more than 0.2 cm, and the standard deviation of $E$.

1. The support is $-0.5\le e\le0.5$, width 1, so $f(e)=1$ on that interval (B1).
2. "Too large by more than 0.2 cm" means $E>0.2$ (M1).
3. $P(E>0.2)=\dfrac{0.5-0.2}{0.5-(-0.5)}=\dfrac{0.3}{1}=0.3$ (A1).
4. $\operatorname{Var}(E)=\dfrac{(0.5-(-0.5))^2}{12}=\dfrac{1}{12}$ (M1).
5. Standard deviation $=\sqrt{\dfrac1{12}}=\dfrac{1}{2\sqrt3}\approx0.289$ cm (A1).

## Exam technique and mark-scheme wording

- First state the values of $a$ and $b$ and the pdf height $\dfrac{1}{b-a}$. This earns a B1 and sets up every later mark.
- A probability is a length ratio: write $\dfrac{d-c}{b-a}$ with the numbers substituted. $P(X\le x)=\dfrac{x-a}{b-a}$ for $a\le x\le b$.
- Quote the standard results $E(X)=\dfrac{a+b}{2}$ and $\operatorname{Var}(X)=\dfrac{(b-a)^2}{12}$; they are not always printed in the formulae booklet, so learn them. If asked to prove them, use the integrals shown above.
- For "find $a$ and $b$", form $a+b=2\mu$ and $b-a=\sqrt{12\sigma^2}$; explain why $b-a>0$.
- Include units in applied answers: the mean has the units of $X$, the variance has squared units, and the standard deviation has the units of $X$.
- When asked to criticise a uniform model, name the assumption ("equally likely in every sub-interval of the same length") and give a reason it may fail in context.
- Command word "state" means no working is needed (for example "state $E(X)$").

## Common examiner mistakes

1. **Using $a$ and $b$ the wrong way round.** $b>a$ always; the width is $b-a>0$.
2. **Forgetting the pdf is 0 outside $[a,b]$.** Probabilities outside the support are 0 (or 1 if the interval covers the support).
3. **Dividing by the wrong width.** Divide the length of the sub-interval by $b-a$, the width of the whole support.
4. **Using $(b-a)^2/12$ for the standard deviation.** That is the variance; the standard deviation is $\dfrac{b-a}{\sqrt{12}}$.
5. **Shifting the support and expecting the variance to change.** The variance depends only on the width.
6. **Treating $U(a,b)$ as discrete.** There is no probability at single points; $P(X=c)=0$.
7. **Changing the ends of an interval needlessly.** For a continuous variable $P(c<X<d)=P(c\le X\le d)$.
8. **Giving the variance units of the variable.** If $X$ is in cm, the variance is in cm$^2$.

## Self-check quiz

1. $X\sim U(4,16)$. Find $E(X)$ and $\operatorname{Var}(X)$.
2. For the $X$ in Question 1, find $P(X<10)$ and $P(8<X<14)$.
3. $X\sim U(0,1)$. Write down $f(x)$ and $F(x)$, and find $P(0.25<X<0.6)$.
4. The waiting time $W$ minutes for a train that runs every 15 minutes is modelled as $W\sim U(0,15)$. Find $P(W\le 5)$ and $P(W>10\mid W>5)$.
5. A variable $X\sim U(a,b)$ has mean 3 and variance $\dfrac43$. Find $a$ and $b$.
6. For the $X$ in Question 5, find $P(X<2)$.
7. A random variable $X$ has pdf $f(x)=\dfrac{1}{10}$ for $0\le x\le10$. State the distribution of $X$ and find its standard deviation.
8. Give one reason why the waiting time for a bus that runs every 10 minutes might not be exactly uniform.

```youtube
id: r7wnV4ZD4Tg
title: Uniform / Rectangular Distribution (1) : ExamSolutions Maths Made Easy
channel: ExamSolutions
```

```youtube
id: byFuZ88uqnY
title: Continuous Uniform Distribution (3) : E(X), Var(X), F(X) : ExamSolutions Maths Made Easy
channel: ExamSolutions
```

## Self-check answers

1. $E(X)=\dfrac{4+16}{2}=10$; $\operatorname{Var}(X)=\dfrac{(16-4)^2}{12}=\dfrac{144}{12}=12$. (M1 A1 each)
2. $P(X<10)=\dfrac{10-4}{16-4}=\dfrac{6}{12}=\dfrac12$; $P(8<X<14)=\dfrac{14-8}{12}=\dfrac{6}{12}=\dfrac12$. (M1 A1 each)
3. $f(x)=1$ for $0\le x\le1$ (0 otherwise); $F(x)=x$ for $0\le x\le1$ (0 below, 1 above). $P(0.25<X<0.6)=0.6-0.25=0.35$. (B1 M1 A1)
4. $P(W\le5)=\dfrac{5}{15}=\dfrac13$. For $P(W>10\mid W>5)$: $P(W>10\text{ and }W>5)=P(W>10)=\dfrac{5}{15}=\dfrac13$, and $P(W>5)=\dfrac{10}{15}=\dfrac23$, so the answer is $\dfrac{1/3}{2/3}=\dfrac12$. (M1 A1 each)
5. $a+b=2(3)=6$ and $(b-a)^2=12\cdot\dfrac43=16$, so $b-a=4$. Hence $b=5$, $a=1$. (M1 A1 A1)
6. $X\sim U(1,5)$: $P(X<2)=\dfrac{2-1}{5-1}=\dfrac14$. (M1 A1)
7. Rectangular (continuous uniform) $U(0,10)$. Standard deviation $=\dfrac{10-0}{\sqrt{12}}=\dfrac{10}{2\sqrt3}=\dfrac{5}{\sqrt3}\approx2.89$. (B1 A1)
8. Buses can bunch so arrivals are not equally likely in every sub-interval of the same length; for example if one bus is late, the next gap is longer, so waiting times tend to be longer than the uniform model predicts. Any sensible reason that breaks "equally likely in every sub-interval of the same length". (B1)
