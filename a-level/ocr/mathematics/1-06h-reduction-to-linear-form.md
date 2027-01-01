**Specification:** OCR A Level Mathematics A H240 — 1.06h Reduction to linear form (Exponentials and logarithms).

## What you need to know

Some relationships, such as $y=ax^{n}$ or $y=kb^{x}$, give curves, not straight lines. Taking logarithms turns each of them into a linear equation, so you can plot a straight-line graph, decide whether the model fits, and read off the constants from the gradient and intercept.

**Analogy:** a log-log or log-linear graph is like using special graph paper that unwinds a curve: on that paper, multiplying looks like adding, so a power law or an exponential becomes a straight line whose slope is the power or the growth rate.

### 1. Why linearise?

A straight-line graph is easy to test by eye and easy to read: you get the **gradient** from two points and the **intercept** from where the line cuts the vertical axis. If a relationship is a curve, you cannot easily tell whether the fit is good or read its parameters. Taking logs turns the relationship into $Y=mX+c$, where $Y$ and $X$ are transformed variables, $m$ is the gradient and $c$ the vertical intercept.

### 2. The three standard reductions

All logarithms here are natural logs ($\ln$), with the variables positive.

**Power relationship $y=ax^{n}$** (with $a>0$, $x>0$):

1. Take $\ln$ of both sides: $\ln y=\ln(ax^{n})$.
2. Use the laws of logs: $\ln y=\ln a+\ln(x^{n})$.
3. Bring the power down: $\ln y=\ln a+n\ln x$.

Plot $\ln y$ (vertical) against $\ln x$ (horizontal): the graph is a straight line with **gradient $n$** and **intercept $\ln a$**. So $a=e^{\text{intercept}}$.

**Exponential relationship $y=kb^{x}$** (with $k>0$):

1. Take $\ln$: $\ln y=\ln k+\ln(b^{x})$.
2. $\ln y=\ln k+x\ln b$.

Plot $\ln y$ against $x$: gradient $=\ln b$, intercept $=\ln k$. So $b=e^{\text{gradient}}$ and $k=e^{\text{intercept}}$.

**Natural exponential $y=Ae^{cx}$**:

$\ln y=\ln A+cx$: plot $\ln y$ against $x$; gradient $=c$, intercept $=\ln A$.

### 3. Method: finding the parameters from a graph

1. Write the model in log form, for example $\ln y=\ln k+(\ln b)x$.
2. Match with $Y=mX+c$ and say what $m$ and $c$ mean.
3. Find the gradient of the line from two points on the line, not from data points: $m=\frac{\Delta Y}{\Delta X}$.
4. Read the vertical intercept (where $X=0$).
5. Undo the logs: for example $b=e^{m}$ and $k=e^{c}$.
6. Check with a third point or a prediction from the model.

Common mistakes include writing $b=m$ or $k=c$; the parameters are the exponentials of the gradient and intercept.

### 4. Interpreting the model

- In $y=kb^{x}$, the constant $b$ is the factor by which $y$ multiplies each time $x$ increases by 1. If $b<1$ the quantity decays, if $b>1$ it grows.
- In $y=ax^{n}$, $n$ is the power of the relationship; $n=1$ gives direct proportion, $n=2$ gives $y\propto x^{2}$, $n=-1$ gives $y\propto \frac1x$.
- Predictions may be made by substituting into the linear form: $\ln y=\ln k+(\ln b)x$, then exponentiating. Predictions far outside the data range are extrapolation and less reliable.
- A model only holds over a sensible range: populations cannot grow for ever; radioactive decay follows $y=Ae^{-kt}$ well, but measurements carry uncertainty.

### 5. Checking whether a reduction is appropriate

A straight line on a log-log graph supports a power model; a straight line on a log-linear graph supports an exponential model. If the points are curved on one graph, try the other reduction. State the model and the range over which it fits.

### 6. Worked values to know

For $y=kb^{x}$ with gradient $0.8$ and intercept $1.2$ on a $\ln y$ against $x$ graph: $\ln b=0.8$, so $b=e^{0.8}\approx2.23$; $\ln k=1.2$, so $k=e^{1.2}\approx3.32$. A prediction at $x=5$: $\ln y=1.2+0.8\times5=5.2$, so $y=e^{5.2}\approx181$.

## Key terms

| Term | Meaning |
| --- | --- |
| Reduction to linear form | Using logarithms to turn a curved model into a straight-line equation |
| Log-linear graph | A graph of $\ln y$ against $x$, used for $y=kb^{x}$ or $y=Ae^{cx}$ |
| Log-log graph | A graph of $\ln y$ against $\ln x$, used for $y=ax^{n}$ |
| Gradient | $\frac{\Delta Y}{\Delta X}$ of the straight line; equals $n$ or $\ln b$ or $c$ |
| Intercept | The value of $Y$ where $X=0$; equals $\ln a$ or $\ln k$ or $\ln A$ |
| Parameter | A constant in a model, such as $a$, $n$, $k$ or $b$ |
| Power relationship | $y=ax^{n}$; $n$ is the gradient of the log-log graph |
| Exponential relationship | $y=kb^{x}$; $b$ is the growth (or decay) factor per unit $x$ |
| Extrapolation | Using a model outside the range of the data; less reliable |
| Linear form | The equation $Y=mX+c$ that a reduction produces |
| Model limitation | A reason the model may fail, for example outside its range or from measurement error |

## Worked examples

### Example 1: read the parameters of $y=kb^{x}$ (3 marks)

The variables $x$ and $y$ are plotted with $\ln y$ against $x$. The points lie on a straight line with gradient $0.8$ and intercept $1.2$. Given that $y=kb^{x}$, find $b$ and $k$ to 3 significant figures.

1. $\ln y=\ln k+(\ln b)x$, so the gradient is $\ln b$ and the intercept is $\ln k$ (1 mark).
2. $\ln b=0.8$, so $b=e^{0.8}=2.2255\ldots=2.23$ to 3 s.f. (1 mark).
3. $\ln k=1.2$, so $k=e^{1.2}=3.3201\ldots=3.32$ to 3 s.f. (1 mark).

### Example 2: predict from the model (2 marks)

Using the model $y=3.32\times2.23^{x}$ from Example 1, predict $y$ when $x=5$.

1. $\ln y=1.2+0.8\times5=5.2$ (M1).
2. $y=e^{5.2}=181.27\ldots=181$ to 3 s.f. (A1).

### Example 3: reduction of $y=ax^{n}$ (4 marks)

Data satisfy $y=ax^{n}$. A graph of $\ln y$ against $\ln x$ is a straight line with gradient $2.5$ and intercept $0.4$. Find $n$ and $a$ to 3 significant figures, and explain what $n=2.5$ means.

1. $\ln y=\ln a+n\ln x$, so gradient $=n$ and intercept $=\ln a$ (1 mark).
2. $n=2.5$ (1 mark); $\ln a=0.4$, so $a=e^{0.4}=1.4918\ldots=1.49$ to 3 s.f. (1 mark).
3. $y$ is proportional to $x^{2.5}$: multiplying $x$ by 10 multiplies $y$ by $10^{2.5}\approx316$ (1 mark).

### Example 4: choosing the graph (2 marks)

Explain why a graph of $\ln y$ against $x$ is the right choice to test the model $y=4e^{-0.2x}$, and give the gradient and intercept.

1. Taking $\ln$: $\ln y=\ln4-0.2x$, which is linear in $x$ with $Y=\ln y$ and $X=x$ (1 mark).
2. Gradient $=-0.2$ and intercept $=\ln4\approx1.386$ (1 mark).

### Example 5: recover $A$ from a decay model (3 marks)

For a model $N=Ae^{-kt}$, a graph of $\ln N$ against $t$ has gradient $-0.15$ per year and intercept $7.2$. Find $k$ and $A$, and explain why the gradient is negative.

1. $\ln N=\ln A-kt$, so gradient $=-k$ and intercept $=\ln A$ (1 mark).
2. $k=0.15$ per year (1 mark); $A=e^{7.2}=1339.43\ldots=1340$ to 3 s.f. (1 mark). The gradient is negative because $N$ decays as $t$ increases (1 mark).

## Exam technique and mark-scheme wording

- For every reduction, write the log form first: "$\ln y=\ln a+n\ln x$, so gradient $=n$ and intercept $=\ln a$". This comparison is worth the method mark; the parameter values are accuracy marks.
- Read the gradient from two points on the line of best fit, not two data points, and show $\frac{\Delta Y}{\Delta X}$.
- Always undo the logarithm: state explicitly $a=e^{\text{intercept}}$ or $k=e^{\text{intercept}}$. Writing $a=0.4$ is a common lost mark.
- Label the axes as $\ln y$ and $\ln x$ or $x$; a mark is lost if the transformed variable is not shown.
- For a "explain why" or "interpret" mark, say what the parameter means in context: the gradient of the log-linear graph is the growth rate, or the factor $b$ is the multiplier per unit time.
- Give predictions with the same accuracy as the data and say they are reliable only within the observed range; extrapolation is a limitation.

## Common examiner mistakes

1. Writing $b=$ gradient or $k=$ intercept in $y=kb^{x}$. Correct: $b=e^{\text{gradient}}$ and $k=e^{\text{intercept}}$.
2. Plotting $\ln y$ against $\ln x$ for an exponential model. Correct: for $y=kb^{x}$ plot $\ln y$ against $x$; log-log is for $y=ax^{n}$.
3. Using $y$ on the vertical axis and expecting a straight line. Correct: plot $\ln y$.
4. Sign error: for $y=Ae^{-kt}$ the gradient is $-k$, not $k$. Correct: $k=-\text{gradient}$.
5. Forgetting the intercept is $\ln a$ not $a$, and giving the parameter directly. Correct: exponentiate.
6. Predicting far outside the data range and treating the value as reliable. Correct: state it is extrapolation and the model may not apply.
7. Using data points instead of points on the line of best fit to find the gradient. Correct: choose two points on the line.
8. Mixing natural logs with base 10 in one reduction. Correct: use the same base throughout, usually $\ln$.

## Self-check quiz

1. Write $y=ax^{n}$ in log form and state what the gradient and intercept of a $\ln y$ against $\ln x$ graph represent.
2. Write $y=kb^{x}$ in log form and state the meaning of the gradient.
3. A graph of $\ln y$ against $x$ is a straight line with gradient $0.3$ and intercept $1.4$. Given $y=kb^{x}$, find $k$ and $b$ to 3 significant figures.
4. For $y=ax^{n}$, a graph of $\ln y$ against $\ln x$ has gradient $2$ and intercept $0.5$. Find $a$ to 3 significant figures.
5. A model $N=100e^{-0.05t}$. What is the gradient of the $\ln N$ against $t$ graph?
6. The gradient in Question 3 is positive. Does $y$ increase or decrease as $x$ increases? Explain.
7. Why is a prediction made far beyond the data range less reliable?

```youtube
id: xH_IWUPUO-g
title: Modelling Curves using logarithms : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\ln y=\ln a+n\ln x$ (1 mark); gradient $=n$, intercept $=\ln a$ (1 mark).
2. $\ln y=\ln k+(\ln b)x$ (1 mark); gradient $=\ln b$, which is the log of the growth factor per unit $x$ (1 mark).
3. $\ln k=1.4$ so $k=e^{1.4}=4.0552\ldots=4.06$ (1 mark); $\ln b=0.3$ so $b=e^{0.3}=1.3499\ldots=1.35$ (1 mark).
4. $\ln a=0.5$ so $a=e^{0.5}=1.6487\ldots=1.65$ (1 mark).
5. $\ln N=\ln100-0.05t$, so the gradient is $-0.05$ (1 mark).
6. Increases (1 mark): the gradient is $\ln b$ and a positive gradient means $\ln b>0$, so $b>1$ and $y$ is multiplied by a factor greater than 1 each step (1 mark).
7. The model has only been tested on the data range; the real pattern may change, so the extrapolated value is an assumption, not an observation (1 mark).
