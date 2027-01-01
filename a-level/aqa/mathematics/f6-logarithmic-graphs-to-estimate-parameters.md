**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F6.

## What you need to know

**Analogy:** a log-log or log-linear graph is a straightening ruler. A curved pattern becomes a straight line, and the gradient and intercept of that line spell out the parameters of the model.

**1. Why take logarithms of a model?** Many models are not straight lines on ordinary axes: $y=ax^n$ is a curve and $y=kb^x$ is exponential. Taking logs turns both into the straight-line form $Y=mX+c$, where $Y$ and $X$ are transformed variables. A straight line is easy to draw, easy to read and easy to fit.

**2. Turning $y=ax^n$ into a line.** For $a>0$ and $x>0$, take $\ln$ of both sides and use the log laws:

$$\ln y=\ln a+n\ln x.$$

Plot $\ln y$ (vertical axis) against $\ln x$ (horizontal axis). The graph is a straight line with

- gradient $m=n$;
- intercept on the vertical axis $c=\ln a$, so $a=e^c$.

**3. Turning $y=kb^x$ into a line.** For $k>0$ and $b>0$, take $\ln$ of both sides:

$$\ln y=\ln k+x\ln b.$$

Plot $\ln y$ (vertical axis) against $x$ (horizontal axis). The graph is a straight line with

- gradient $m=\ln b$, so $b=e^m$;
- intercept $c=\ln k$, so $k=e^c$.

The model $y=ae^{kx}$ is the same case: then $b=e^k$, so the gradient is $k$ itself and the intercept is $\ln a$.

**4. How to find the gradient and intercept from a graph.** Pick two points on the line of best fit, far apart, and read their coordinates $(X_1,Y_1)$ and $(X_2,Y_2)$. Then

$$m=\frac{Y_2-Y_1}{X_2-X_1}, \qquad c=Y_1-mX_1.$$

If the data come in a table, complete extra columns for $\ln y$ and (for the power model) $\ln x$ before plotting.

**5. Converting back to the model.** The numbers you read are logs of the parameters. Always convert: $a=e^{c}$ or $k=e^{c}$, and $b=e^{m}$ or $n=m$. A common error is to write the model as $y=c+mx$ or to forget to undo the logarithm of the intercept.

**6. Method: fitting and using a log model.**

1. Decide which model fits the linear form: a straight line of $\ln y$ against $x$ suggests $y=kb^x$; of $\ln y$ against $\ln x$ suggests $y=ax^n$.
2. Transform the data in a table: add $\ln y$ and, if needed, $\ln x$.
3. Plot the points and draw a line of best fit; comment on how close the points are to the line.
4. Read two points on the line and calculate gradient $m$ and intercept $c$.
5. Convert: $k=e^c$ (or $a=e^c$) and $b=e^m$ (or $n=m$).
6. Write the model, then use it to estimate values or interpret the parameters in context.

**7. Evaluating the fit and extrapolating.** If the log points lie close to a straight line, the chosen model describes the data well over the measured range. Using the model far outside that range (extrapolation) is risky: the pattern may change, and a population model or decay model may stop being valid.

## Key terms

| Term | Meaning |
| --- | --- |
| Power model | $y=ax^n$, which becomes straight on a $\ln y$ against $\ln x$ graph |
| Exponential model | $y=kb^x$, which becomes straight on a $\ln y$ against $x$ graph |
| Log-linear graph | A graph of $\ln y$ against $x$, with gradient $\ln b$ and intercept $\ln k$ |
| Log-log graph | A graph of $\ln y$ against $\ln x$, with gradient $n$ and intercept $\ln a$ |
| Line of best fit | The straight line drawn through the middle of the plotted points |
| Gradient | The slope $m$ of the line; here $m=n$ or $m=\ln b$ |
| Intercept | Where the line meets the vertical axis; here $c=\ln a$ or $c=\ln k$ |
| Linear form | Writing a model as $Y=mX+c$ with transformed variables $X$ and $Y$ |
| Extrapolation | Using the model outside the range of the data, which is less reliable |
| Parameter | A constant in a model, here $a$, $k$, $n$ or $b$ |

## Worked examples

### Example 1: log-linear graph (3 marks)

Data modelled by $y=kb^x$ give a straight line with gradient $0.8$ and intercept $1.2$ when $\ln y$ is plotted against $x$. Find $k$ and $b$ to 3 significant figures and write the model.

$\ln y=\ln k+x\ln b$ (M1). The gradient is $\ln b=0.8$, so $b=e^{0.8}=2.23$ to 3 s.f. (A1). The intercept is $\ln k=1.2$, so $k=e^{1.2}=3.32$ to 3 s.f. (A1). Model: $y=3.32(2.23)^x$.

### Example 2: log-log graph (4 marks)

For a model $y=ax^n$, a graph of $\ln y$ against $\ln x$ is a straight line with gradient $2.5$ and intercept $0.4$. Find $a$ and $n$ to 3 significant figures.

$\ln y=\ln a+n\ln x$ (M1). Gradient $n=2.5$ (A1). Intercept $\ln a=0.4$, so $a=e^{0.4}=1.49$ to 3 s.f. (A1). Model: $y=1.49x^{2.5}$ (A1).

### Example 3: finding the model from two data points (5 marks)

For an exponential model $y=kb^x$, a plot of $\ln y$ against $x$ passes through $(2, 3.912)$ and $(6, 6.685)$, where the second coordinate is $\ln y$. Find $k$ and $b$ to 3 significant figures.

Gradient $=\frac{6.685-3.912}{6-2}=\frac{2.773}{4}=0.6933$ (M1 A1). So $\ln b=0.6933$ and $b=e^{0.6933}=2.00$ to 3 s.f. (M1). Intercept: $\ln k=3.912-0.6933\times2=2.525$, so $k=e^{2.525}=12.5$ to 3 s.f. (M1). Model: $y=12.5(2.00)^x$ (A1). Check: at $x=6$, $12.5\times2^6=800$ and $\ln800=6.685$.

### Example 4: using the model and commenting (3 marks)

Using the model $y=3.32(2.23)^x$ from Example 1, estimate $y$ when $x=10$ and comment on the reliability of the estimate.

Substitute: $y=3.32(2.23)^{10}=3.32\times3040=1.01\times10^4$ to 3 s.f. (M1 A1). The estimate requires extrapolating well beyond the data range unless $x=10$ is within it, so the model may no longer hold and the estimate is unreliable (B1).

## Exam technique and mark-scheme wording

- State the linear form with its variables before using the gradient and intercept. Write "$\ln y=\ln k+x\ln b$", so the marker sees which graph you are using.
- Label the axes as $\ln y$ and $x$ (or $\ln x$). Reading the intercept as $k$ instead of $\ln k$ loses the accuracy mark.
- "Estimate the values of $k$ and $b$ to 3 significant figures" expects the converted values $e^c$ and $e^m$, not the raw intercept and gradient.
- A "comment on the fit" mark is earned by saying the points lie close to a straight line and that the model is appropriate over the observed range. A "comment on limitations" mark needs a specific reason, such as extrapolation beyond the data range.
- Show the points you used for the gradient. A gradient with no working can lose the method mark.
- AO3 marks come from using the model in context and interpreting a parameter: for example, $b$ is the factor by which $y$ multiplies for each unit increase in $x$.

## Common examiner mistakes

1. Writing the model with the raw intercept: $y=k+mx$ or $y=e^c x^n$ with $a=c$. Correct: $k=e^{\text{intercept}}$ and $b=e^{\text{gradient}}$ (or $a=e^{\text{intercept}}$ and $n=\text{gradient}$).
2. Plotting $y$ against $x$ and expecting a straight line. Correct: plot $\ln y$ against $x$ or $\ln y$ against $\ln x$.
3. Swapping which graph gives which model: using $\ln y$ against $\ln x$ for $y=kb^x$. Correct: $\ln y$ against $x$ gives $y=kb^x$; $\ln y$ against $\ln x$ gives $y=ax^n$.
4. Using logs of the wrong base or taking $\log$ of a negative or zero $y$. Correct: use $\ln$ consistently and only for positive data.
5. Forgetting to convert the gradient to $b$: stating the model as $y=12.5(0.693)^x$ when the gradient is $\ln b$. Correct: $b=e^{0.693}=2.00$.
6. Rounding the gradient too early and then exponentiating, so the last significant figure of $k$ or $b$ is wrong. Correct: keep the gradient to at least 4 significant figures before converting.
7. Reading the intercept off the wrong axis or picking points that are not on the line of best fit. Correct: use two points on the drawn line, far apart.
8. Treating an estimate far outside the data range as reliable. Correct: state that extrapolation may be invalid because the trend may change.

## Self-check quiz

1. For $y=ax^n$, what is plotted against what to give a straight line?
2. In question 1, what are the gradient and the intercept equal to?
3. For $y=kb^x$, $\ln y$ is plotted against $x$. What are the gradient and intercept?
4. For $y=ax^n$, a graph of $\ln y$ against $\ln x$ has gradient $0.3$ and intercept $0.5$. Find $n$ and $a$ to 3 significant figures.
5. For $y=kb^x$, a graph of $\ln y$ against $x$ has gradient $-0.7$ and intercept $1.6$. Find $b$ and $k$ to 3 significant figures.
6. A graph of $\ln y$ against $x$ passes through $(1, 2.1)$ and $(4, 4.8)$. Find the gradient and the intercept.
7. For question 6, write the model $y=kb^x$ with $k$ and $b$ to 3 significant figures.
8. Give one reason why using the model from question 6 to predict $y$ at $x=30$ may be unreliable.

```youtube
id: xH_IWUPUO-g
title: Modelling Curves using logarithms : ExamSolutions
channel: ExamSolutions
```

```youtube
id: GVm9y1NN1b4
title: A-Level Maths: F3-03 [Logarithms: Introducing Logarithmic Graphs]
channel: TLMaths
```

## Self-check answers

1. $\ln y$ against $\ln x$ (1 mark).
2. Gradient $=n$; intercept $=\ln a$ (2 marks).
3. Gradient $=\ln b$; intercept $=\ln k$ (2 marks).
4. $n=0.3$; $\ln a=0.5$ so $a=e^{0.5}=1.65$ to 3 s.f. (M1, A1, A1, 3 marks).
5. $\ln b=-0.7$, so $b=e^{-0.7}=0.497$ to 3 s.f.; $\ln k=1.6$, so $k=e^{1.6}=4.95$ to 3 s.f. (M1, A1, A1, 3 marks).
6. Gradient $=\frac{4.8-2.1}{4-1}=\frac{2.7}{3}=0.9$ (M1 A1); intercept $=2.1-0.9\times1=1.2$ (A1).
7. $\ln b=0.9$, so $b=e^{0.9}=2.46$; $\ln k=1.2$, so $k=e^{1.2}=3.32$. Model $y=3.32(2.46)^x$ (A1, A1, 2 marks).
8. $x=30$ is far outside the data range from $x=1$ to $x=4$, so the estimate is an extrapolation and the exponential pattern may not continue (1 mark).
