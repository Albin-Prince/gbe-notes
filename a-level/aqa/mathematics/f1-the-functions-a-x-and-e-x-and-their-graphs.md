**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F1.

## What you need to know

**Analogy:** $2^x$ is like a snowball rolling downhill: each metre it rolls, it multiplies by the same factor instead of adding the same amount. The graph of $a^x$ shows that multiplying pattern, and $e^x$ is the special snowball whose growth rate exactly equals its current size.

### 1. An exponential function

An **exponential function** has the variable in the power: $y=a^x$, where the **base** $a$ is a positive constant, $a>0$ and $a\ne1$. The **exponent** $x$ can be any real number.

- $a^0=1$ for every base, so the graph always passes through $(0,1)$.
- $a^1=a$, so the graph passes through $(1,a)$.
- Because $a^x>0$ for every $x$, the range is $y>0$. The graph never touches the $x$-axis.
- Increasing $x$ by $1$ multiplies $y$ by $a$: $a^{x+1}=a\cdot a^x$. That is what "multiplicative growth" means.

### 2. The shape of the graph

| Base | Behaviour | End behaviour | Sketch |
| --- | --- | --- | --- |
| $a>1$ | increasing | rises steeply for large $x$; tends to $0$ as $x\to-\infty$ | curve through $(0,1)$ climbing to the right |
| $0<a<1$ | decreasing | falls towards $0$ as $x\to+\infty$; grows for large negative $x$ | mirror image of the first curve in the $y$-axis |

In both cases the $x$-axis ($y=0$) is a **horizontal asymptote**. The $y$-axis ($x=0$) is not an asymptote; the graph crosses it at $y=1$.

The graphs of $y=a^x$ and $y=\left(\tfrac1a\right)^x$ are reflections of each other in the $y$-axis, because $\left(\tfrac1a\right)^x=a^{-x}$.

### 3. Transformations of exponential graphs

The usual graph transformations (from B9) apply:

| Graph | Transformation of $y=a^x$ |
| --- | --- |
| $y=a^{x+c}$ | translation by $(-c,0)$, i.e. $c$ units left |
| $y=a^x+c$ | translation by $(0,c)$; the asymptote becomes $y=c$ |
| $y=a^{kx}$ | stretch, scale factor $\tfrac1k$ parallel to the $x$-axis |
| $y=-a^x$ | reflection in the $x$-axis; range becomes $y<0$ |
| $y=a^{-x}$ | reflection in the $y$-axis |

For example, for $y=a^x+c$ the asymptote is $y=c$ and the $y$-intercept is $1+c$. Sketch the asymptote as a dashed line and mark the intercept and one other point.

### 4. The number $e$

The **number $e$** is a constant, $e\approx2.71828$ (to 5 d.p.). It is the special base for which the graph $y=e^x$ has gradient exactly equal to its value at every point. That means:

$$\frac{d}{dx}\left(e^x\right)=e^x.$$

So the tangent to $y=e^x$ at $(0,1)$ has gradient $1$, at $(1,e)$ has gradient $e$, and so on. $e^x$ is called the **natural exponential function** (or "the exponential function"). Its graph has the same shape as the $a>1$ case above, passes through $(0,1)$ and has the $x$-axis as an asymptote. The value of $e^x$ lies between the powers: for example $e^{0.5}\approx1.6487$ lies between $e^0=1$ and $e^1=2.71828$.

### 5. Using the calculator

Use the $e^x$ key (often "shift + ln") for values and for sketching points. Give numerical answers to 3 s.f. unless told otherwise, and keep the exact form $e^x$ when the question asks for an exact answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential function | A function of the form $y=a^x$ with base $a>0$, $a\ne1$ |
| Base | The constant $a$ being raised to a power |
| Exponent | The index or power; in $a^x$ it is the variable $x$ |
| Asymptote | A line the curve approaches but never touches |
| Horizontal asymptote | The line $y=0$ for $y=a^x$ |
| Growth | Exponential increase, when $a>1$ |
| Decay | Exponential decrease, when $0<a<1$ |
| Natural exponential function | The function $y=e^x$, with base $e\approx2.71828$ |
| Natural base $e$ | The base for which $\dfrac{d}{dx}(e^x)=e^x$ |
| Domain | The set of allowed $x$-values; all real numbers for $a^x$ |
| Range | The set of possible $y$-values; $y>0$ for $a^x$ |
| Reflection in the $y$-axis | The transformation from $y=a^x$ to $y=a^{-x}$ |

## Worked examples

### Example 1 (3 marks)

Sketch the graph of $y=e^x+2$. State its asymptote, its $y$-intercept and its range.

The graph is $y=e^x$ translated up by $2$ units, so the $x$-axis asymptote moves to $y=2$ (A1). At $x=0$, $y=e^0+2=3$, so the $y$-intercept is $(0,3)$ (A1). The range is $y>2$, because $e^x>0$ (A1). The curve increases and approaches $y=2$ as $x\to-\infty$.

### Example 2 (3 marks)

Find the gradient of $y=e^{2x}$ at the point $(0,1)$, and write down the equation of the tangent there.

Using $\dfrac{d}{dx}(e^{kx})=ke^{kx}$ with $k=2$, $\dfrac{dy}{dx}=2e^{2x}$ (M1). At $x=0$, the gradient is $2e^0=2$ (A1). The tangent through $(0,1)$ with gradient $2$ is $y-1=2(x-0)$, so $y=2x+1$ (A1).

### Example 3 (5 marks)

A population is modelled by $P=500e^{0.04t}$, where $t$ is the number of years after 2027.

1. State the population in 2027 (M1): $P=500e^0=500$.
2. Find the population after 10 years (M1): $P=500e^{0.4}=500\times1.49182=745.9$, so $746$ to 3 s.f. (A1).
3. Find the rate of change $\dfrac{dP}{dt}$ after 10 years and interpret it (M1): $\dfrac{dP}{dt}=500\times0.04e^{0.04t}=0.04P$. At $t=10$, $\dfrac{dP}{dt}=0.04\times745.9=29.8$ per year (A1). The population is growing at about 30 people per year at that moment.
4. Explain why the model has the form $P=Ae^{kt}$ (already implied by the rate being proportional to $P$).

### Example 4 (4 marks)

Describe the transformations that map the graph of $y=2^x$ onto (a) $y=2^{x+3}$ and (b) $y=2^{3x}$. For (b), state the $y$-intercept of the new graph.

(a) $y=2^{x+3}=f(x+3)$ is a translation by $(-3,0)$, i.e. 3 units to the left (M1 A1).

(b) $y=2^{3x}=f(3x)$ is a stretch parallel to the $x$-axis with scale factor $\tfrac13$ (M1). At $x=0$, $y=2^0=1$, so the $y$-intercept is still $(0,1)$ (A1).

## Exam technique and mark-scheme wording

- For a sketch, draw the asymptote as a dashed line, mark the $y$-intercept and label it with coordinates, and show the growth or decay direction. These are the marks.
- "State" or "write down" needs no working; "find" needs the calculation.
- Use the exact form $e^x$ when the answer must be exact, and give decimals to 3 s.f. otherwise.
- When differentiating, write the rule you use: "$\frac{d}{dx}(e^{kx})=ke^{kx}$". A method mark is earned for $ke^{kx}$.
- For modelling, state the initial value at $t=0$ and the meaning of the rate of change with units and context.
- Describing transformations: state the type (translation, stretch, reflection), the direction or scale factor, and which axis. A translation can also be given as a vector.

## Common examiner mistakes

1. Treating $a^x$ like the power function $x^a$. Correct: in $a^x$ the variable is the exponent, so the graph is exponential, not a parabola or cubic.
2. Thinking the graph crosses the $x$-axis. Correct: $a^x>0$ for all $x$, so $y=0$ is an asymptote.
3. Mixing up the $x$-axis and the $y$-axis asymptotes. Correct: $y=a^x$ has the horizontal asymptote $y=0$; $y=\log_a x$ has the vertical asymptote $x=0$.
4. Writing $2^{x+3}=2^x+3$. Correct: $2^{x+3}=2^3\cdot2^x=8\cdot2^x$.
5. Forgetting to move the asymptote after a vertical translation. Correct: $y=e^x+2$ has asymptote $y=2$.
6. Differentiating $e^{2x}$ as $e^{2x}$ or $2xe^{2x}$. Correct: $\dfrac{d}{dx}(e^{2x})=2e^{2x}$.
7. Using a base other than $e$ in the derivative rule: $\frac{d}{dx}(2^x)\ne2^x$. Correct: the rule $\frac{d}{dx}(a^x)=a^x$ holds only for $a=e$.
8. Getting the stretch factor wrong for $y=a^{kx}$: it is $\tfrac1k$ parallel to the $x$-axis, not $k$.

## Self-check quiz

1. State the coordinates of the point where $y=5^x$ crosses the $y$-axis.
2. Is $y=a^x$ increasing or decreasing when $0<a<1$?
3. Differentiate $y=e^{5x}$.
4. Differentiate $y=3e^{-4x}$.
5. Find the gradient of $y=e^{3x}$ at $x=0$.
6. The graph of $y=e^{-x}$ is a reflection of $y=e^x$ in which line?
7. The tangent to $y=e^{kx}$ at $(0,1)$ has gradient $4$. Find $k$.
8. A colony of cells is modelled by $N=200\times2^t$, where $t$ is hours. Find the number of cells at $t=3$ and state the factor by which $N$ grows each hour.

```youtube
id: NnADzPniNuc
title: A-Level Maths: F1-01 [Exponentials: Introducing the function a^x]
channel: TLMaths
```

```youtube
id: PcLb9kB7ALw
title: A-Level Maths: F1-17 [Exponentials: Sketching y = e^x]
channel: TLMaths
```

## Self-check answers

1. At $x=0$, $y=5^0=1$, so the point is $(0,1)$. (1 mark)
2. Decreasing, because $a=0.5$ gives $a^{x}$ smaller as $x$ increases (for example $0.5^2=0.25<0.5$). (1 mark)
3. $\dfrac{dy}{dx}=5e^{5x}$. (1 mark)
4. $\dfrac{dy}{dx}=3\times(-4)e^{-4x}=-12e^{-4x}$. (1 mark)
5. $\dfrac{dy}{dx}=3e^{3x}$, so at $x=0$ the gradient is $3e^0=3$. (1 mark)
6. Reflection in the $y$-axis, since $e^{-x}=f(-x)$ with $f(x)=e^x$. (1 mark)
7. $\dfrac{dy}{dx}=ke^{kx}$, so at $x=0$ the gradient is $ke^0=k$. Hence $k=4$. (1 mark)
8. $N=200\times2^3=200\times8=1600$ cells. Each hour $t$ rises by 1, so $N$ multiplies by $2$. (2 marks)
