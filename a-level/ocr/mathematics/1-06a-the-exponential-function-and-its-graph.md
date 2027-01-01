**Specification:** OCR A Level Mathematics A H240 — 1.06a The exponential function and its graph (Exponentials and logarithms).

## What you need to know

An exponential function is a function in which the variable is in the power, such as $y=2^x$ or $y=e^{3x}$. This note explains what such functions are, what their graphs look like, and why the special number $e$ is the natural base for them.

**Analogy:** exponential growth is like a rumour spreading: each person who hears it tells the same number of new people each day, so the number of people who know multiplies by the same factor every day. It adds a fixed percentage, not a fixed amount.

### 1. Words you need first

- The **base** is the number being raised to a power. In $a^x$, $a$ is the base.
- The **exponent** (or **index**, plural indices) is the power. In $a^x$, $x$ is the exponent.
- A **power function** has the variable in the base, such as $x^2$ or $x^3$.
- An **exponential function** has the variable in the exponent: $y=a^x$, where $a>0$ and $a\neq1$.
- An **asymptote** is a line that a curve gets closer and closer to but never meets. The $x$-axis is an asymptote of every curve $y=a^x$.
- The **domain** is the set of allowed inputs; the **range** is the set of possible outputs.

Why must the base be positive? A negative base such as $(-2)^x$ gives no real value at $x=\frac12$, and $a=1$ gives the flat line $y=1$, which is not exponential. So the specification uses $a>0$, $a\neq1$.

The index laws you already know still hold, for example $a^0=1$, $a^{-n}=\frac{1}{a^n}$, $a^{1/n}=\sqrt[n]{a}$ and $a^{m+n}=a^m a^n$. For example $2^{-3}=\frac18$ and $2^{1/2}=\sqrt2$.

### 2. A table of values: growth factor

For $y=2^x$:

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $y$ | $\frac14$ | $\frac12$ | $1$ | $2$ | $4$ | $8$ |

Each time $x$ increases by 1, $y$ is multiplied by 2. This constant multiplier is the **growth factor**. For $y=a^x$ the growth factor per unit increase in $x$ is $a$.

### 3. The graph of $y=a^x$

For any base $a>0$, $a\neq1$, the graph of $y=a^x$:

1. has **domain** $\mathbb{R}$ (all real numbers) and **range** $y>0$;
2. passes through $(0,1)$, because $a^0=1$;
3. has the $x$-axis ($y=0$) as a horizontal asymptote;
4. is **increasing** if $a>1$ and **decreasing** if $0<a<1$;
5. is always above the $x$-axis, so it never has a root.

To sketch an exponential graph:

1. Complete a small table of values, including $x=0$ and one negative $x$.
2. Draw the axes and mark the intercept $(0,1)$.
3. Plot the points and join them with a smooth curve.
4. Label the horizontal asymptote, for example $y=0$.
5. State whether the curve is increasing or decreasing.

The curves $y=2^x$ and $y=(\frac12)^x$ are mirror images in the $y$-axis, because $(\frac12)^x=2^{-x}$. More generally, $y=a^{-x}=\frac{1}{a^x}$ is the reflection of $y=a^x$ in the $y$-axis.

### 4. The number $e$ and the natural exponential

The number $e$ is an irrational constant, $e\approx2.71828$. It is the natural base for exponential functions because the curve $y=e^x$ has a remarkable property: its gradient at any point equals its height at that point.

$$\frac{d}{dx}(e^x)=e^x$$

More generally, for a constant $k$,

$$\frac{d}{dx}(e^{kx})=ke^{kx}$$

This means $e$ is the base for which the gradient of $y=a^x$ at $x=0$ is exactly 1. Any exponential can be rewritten with base $e$: since $a=e^{\ln a}$,

$$a^x=\left(e^{\ln a}\right)^x=e^{x\ln a}$$

So $a^x=e^{kx}$ with $k=\ln a$, and then

$$\frac{d}{dx}(a^x)=(\ln a)\,a^x$$

### 5. What the constant $k$ means

In $y=e^{kx}$ the steepness at every point is $k$ times the height of the curve. If $k>0$ the curve is growing, and $k$ is the continuous growth rate. If $k<0$ the curve is decaying: it gets lower and flatter as $x$ increases, but it never reaches the $x$-axis. The $y$-intercept of $y=e^{kx}$ is always $(0,1)$, and of $y=Ae^{kx}$ is $(0,A)$.

### 6. Simple transformations

- $y=a^{x+c}=a^c\,a^x$: a stretch of $y=a^x$ by factor $a^c$ in the $y$-direction, which is the same shape as a shift left by $c$.
- $y=a^x+d$: a vertical translation; the asymptote becomes $y=d$.
- $y=Aa^{kx}$: a stretch by factor $A$ in the $y$-direction; the asymptote is still $y=0$ and the intercept is $(0,A)$.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential function | A function with the variable in the exponent, $y=a^x$ with $a>0$, $a\neq1$ |
| Base | The number raised to a power, $a$ in $a^x$ |
| Exponent (index) | The power itself, $x$ in $a^x$ |
| Power function | A function with the variable in the base, such as $x^2$ |
| Growth factor | The constant multiplier $a$ of $y=a^x$ for each unit increase in $x$ |
| Asymptote | A line the curve approaches but never meets; for $y=a^x$ it is $y=0$ |
| Domain | The set of allowed inputs of a function |
| Range | The set of possible outputs of a function |
| Natural base $e$ | The irrational number $e\approx2.71828$ with $\frac{d}{dx}(e^x)=e^x$ |
| Natural exponential function | The function $y=e^x$ |
| Continuous growth rate | The constant $k$ in $y=e^{kx}$: the gradient is always $k$ times the value |
| Reflection | $y=a^{-x}$ is the reflection of $y=a^x$ in the $y$-axis |

## Worked examples

### Example 1: intercept and asymptote (2 marks)

The curve $y=4^x$ is sketched. State the coordinates of its $y$-intercept and the equation of its horizontal asymptote.

1. At $x=0$, $y=4^0=1$, so the $y$-intercept is $(0,1)$ (1 mark).
2. As $x\to-\infty$, $4^x\to0$, so the asymptote is $y=0$ (1 mark).

### Example 2: writing $a^x$ with base $e$ (4 marks)

(a) Show that $5^x$ can be written in the form $e^{kx}$, stating the value of $k$ in exact form. (b) Solve $5^x=8$, giving $x$ to 3 significant figures.

1. Use $5=e^{\ln5}$, so $5^x=e^{(\ln5)x}$ (M1). Hence $k=\ln5$ (A1).
2. Take natural logs of both sides: $x\ln5=\ln8$ (M1).
3. $x=\frac{\ln8}{\ln5}=1.29203\ldots=1.29$ to 3 s.f. (A1).

### Example 3: growth rate in context (3 marks)

The number of bacteria in a dish after $t$ hours is modelled by $N=500e^{0.4t}$. Find the number after 3 hours, and explain what the constant $0.4$ means.

1. $N=500e^{0.4\times3}=500e^{1.2}$ (M1).
2. $e^{1.2}=3.3201\ldots$, so $N=1660$ bacteria to 3 s.f. (A1).
3. $0.4$ is the continuous growth rate per hour: each hour the population is multiplied by $e^{0.4}\approx1.49$, a rise of about 49% per hour (1 mark).

### Example 4: sketch and describe (3 marks)

Sketch $y=e^{-x}$ and describe its shape.

1. It passes through $(0,1)$ and is decreasing for all $x$ (1 mark).
2. It has the $x$-axis as an asymptote, so the curve flattens along $y=0$ for large positive $x$ (1 mark).
3. It is the reflection of $y=e^{x}$ in the $y$-axis, rising steeply for negative $x$ (1 mark).

## Exam technique and mark-scheme wording

- Any sketch of $y=a^x$ must show the intercept $(0,1)$ and the asymptote $y=0$; these are usually separate marks. Label the asymptote, do not just leave the axis unmarked.
- Do not accept a curve that crosses or touches the $x$-axis: the range is $y>0$, so the curve stays above it.
- "Show that" questions on changing base expect the line $a=e^{\ln a}$ or taking logs of both sides; write the step, not just the answer.
- "State" needs no working; "find" and "solve" need working with an exact form or a stated degree of accuracy.
- For growth and decay, match the model to the words: $k>0$ is growth, $k<0$ is decay; if asked what a constant means, give its units (per hour, per year) and say what it multiplies the quantity by.
- The link between height and gradient, $\frac{d}{dx}(e^{kx})=ke^{kx}$, is a standard accuracy mark in calculus questions on this topic.

## Common examiner mistakes

1. Drawing $y=a^x$ through the origin. Correct: it passes through $(0,1)$.
2. Writing the range as $y\ge0$ or "all real $y$". Correct: the range is $y>0$.
3. Confusing $a^x$ with $x^a$; for example treating $2^x$ as a power function like $x^2$. Correct: in $a^x$ the variable is the exponent.
4. Using a negative base or $a=1$, for example writing $y=(-2)^x$ or $y=1^x$ as an exponential function. Correct: $a>0$, $a\neq1$.
5. Using $e^{a+b}=e^a+e^b$. Correct: $e^{a+b}=e^a\times e^b$.
6. Forgetting the factor $\ln a$ when differentiating $a^x$, writing $\frac{d}{dx}(2^x)=2^x$. Correct: $\frac{d}{dx}(2^x)=(\ln2)2^x$.
7. Giving $k=\ln a$ wrongly as $k=a$ in $a^x=e^{kx}$. Correct: $k=\ln a$.

## Self-check quiz

1. State the coordinates of the point where $y=7^x$ crosses the $y$-axis.
2. State the equation of the horizontal asymptote of $y=3^x$ and the range of the function.
3. Is $y=(\frac25)^x$ increasing or decreasing? Explain your answer in one sentence.
4. Write $3^x$ in the form $e^{kx}$, giving $k$ in exact form.
5. Find the gradient of $y=4e^{2x}$ at $x=0$.
6. The value of a car is modelled by $V=12000e^{-0.15t}$, where $t$ is the number of years after purchase. Find the value after 4 years, to the nearest pound.
7. The curve $y=e^{x}$ is reflected in the $y$-axis. Write the equation of the new curve.
8. Explain why $y=(-3)^x$ is not used as an exponential function for all real $x$.

```youtube
id: oUcjmGThMdc
title: Exponential Graphs - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $(0,1)$ (1 mark): $7^0=1$.
2. Asymptote $y=0$ (1 mark); range $y>0$ (1 mark).
3. Decreasing (1 mark), because the base $\frac25$ lies between 0 and 1, so each unit increase in $x$ multiplies $y$ by $\frac25$ (1 mark).
4. $3^x=e^{(\ln3)x}$ (1 mark), so $k=\ln3$ (1 mark).
5. $\frac{dy}{dx}=8e^{2x}$ (M1); at $x=0$, gradient $=8$ (A1).
6. $V=12000e^{-0.15\times4}=12000e^{-0.6}$ (M1); $e^{-0.6}=0.54881\ldots$ (A1); $V=6585.73\ldots=\pounds6586$ to the nearest pound (A1).
7. $y=e^{-x}$ (1 mark).
8. A negative base gives no real value for fractional powers such as $x=\frac12$, so the function would not be defined for all real $x$ (1 mark).
