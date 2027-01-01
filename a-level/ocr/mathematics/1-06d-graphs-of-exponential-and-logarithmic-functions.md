**Specification:** OCR A Level Mathematics A H240 — 1.06d Graphs of exponential and logarithmic functions (Exponentials and logarithms).

## What you need to know

This note explains how to sketch and recognise the graphs of $y=e^{x}$ and $y=\ln x$, how they are related, and how logarithms turn some curved graphs into straight lines.

**Analogy:** $y=e^{x}$ and $y=\ln x$ are like a photograph and its mirror image in a mirror laid along $y=x$: every point $(x,y)$ on one graph appears as $(y,x)$ on the other. The inputs and outputs swap roles.

### 1. The graph of $y=e^{x}$ and its inverse

The graph of $y=e^{x}$ has these features: domain all real $x$; range $y>0$; passes through $(0,1)$; horizontal asymptote $y=0$; always increasing; steepens rapidly as $x$ increases.

Its inverse is $y=\ln x$. To sketch the graph of an inverse function, reflect the original graph in the line $y=x$: the point $(x,y)$ becomes $(y,x)$.

So the graph of $y=\ln x$ has: domain $x>0$; range all real $y$; passes through $(1,0)$; vertical asymptote $x=0$; always increasing; grows slowly (flattens) as $x$ increases.

### 2. Steps for sketching either graph

1. Draw and label the axes.
2. Plot the key point: $(0,1)$ for $y=e^{x}$, or $(1,0)$ for $y=\ln x$.
3. Plot two or three more points, for example $(1,e)$ and $(-1,e^{-1})$ for $y=e^x$, or $(e,1)$ and $(e^2,2)$ for $y=\ln x$.
4. Draw the asymptote as a dashed line and label it: $y=0$ or $x=0$.
5. Join the points with a smooth curve that approaches the asymptote and never crosses it.
6. Mark the curve's shape: exponential grows faster and faster; logarithmic rises but flattens.

### 3. Recognising the curves

| Feature | $y=e^{x}$ | $y=\ln x$ |
| --- | --- | --- |
| Domain | all real $x$ | $x>0$ |
| Range | $y>0$ | all real $y$ |
| Intercept | $(0,1)$ | $(1,0)$ |
| Asymptote | $y=0$ | $x=0$ |
| Behaviour | increases, steepens | increases, flattens |

A quick check: the graph of $y=\ln x$ lies below the $x$-axis for $0<x<1$ (for example $\ln\frac12\approx-0.69$) and above it for $x>1$.

### 4. Simple transformations

- $y=e^{x}+a$: the exponential graph shifts up by $a$; the asymptote becomes $y=a$.
- $y=e^{x-a}$: shifts right by $a$.
- $y=\ln(x-a)$: the logarithm shifts right by $a$; domain $x>a$; asymptote $x=a$.
- $y=\ln(kx)=\ln k+\ln x$: a vertical shift of $y=\ln x$ by $\ln k$.
- $y=-\ln x$: reflection of $y=\ln x$ in the $x$-axis; passes through $(1,0)$ and decreases.
- $y=\ln\left(\frac1x\right)=-\ln x$, and $y=e^{-x}$ is the reflection of $y=e^{x}$ in the $y$-axis.

To sketch a transformed graph, do the transformation on the key points and on the asymptote: both move.

### 5. Finding intersections and solving equations graphically

The number of solutions of an equation such as $e^{x}=kx$ or $\ln x=mx+c$ equals the number of intersection points of the two graphs. To find them:

1. Sketch both graphs accurately, or use a calculator for the values.
2. Read off the coordinates of each intersection point.
3. Check whether an exact solution follows from the algebra: for example, $e^{x}=2$ gives $x=\ln2$ exactly.

Since $e^{x}>0$ always, the graph of $y=e^{x}$ can never meet the $x$-axis, and $\ln x$ is never defined for $x\le0$.

### 6. Straight-line graphs from logarithms

Logarithms turn certain curves into straight lines. These results let you test a model and read off its constants.

- If $y=ax^{n}$ with $a>0$, $x>0$, then $\ln y=\ln a+n\ln x$. Plot $\ln y$ against $\ln x$: the graph is a straight line with gradient $n$ and vertical intercept $\ln a$.
- If $y=kb^{x}$ with $k>0$, then $\ln y=\ln k+x\ln b$. Plot $\ln y$ against $x$: the gradient is $\ln b$ and the intercept is $\ln k$.
- If $y=Ae^{kx}$, then $\ln y=\ln A+kx$. Plot $\ln y$ against $x$: gradient $k$, intercept $\ln A$.

The intercept is the logarithm of the constant, not the constant itself. To recover the constant, raise $e$ to the intercept value.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential graph | The graph of $y=e^{x}$: through $(0,1)$, asymptote $y=0$ |
| Logarithmic graph | The graph of $y=\ln x$: through $(1,0)$, asymptote $x=0$ |
| Inverse function | The reflection of a graph in $y=x$; swaps domain and range |
| Domain | Allowed inputs of a function |
| Range | Possible outputs of a function |
| Asymptote | A line the curve approaches but never meets |
| Transformation | A shift, stretch or reflection that maps one graph to another |
| Intersection | A point where two graphs meet; gives a solution of the equation |
| Log-linear graph | A graph of $\ln y$ against $x$, used to linearise $y=kb^{x}$ |
| Log-log graph | A graph of $\ln y$ against $\ln x$, used to linearise $y=ax^{n}$ |
| Gradient | The slope of a straight-line graph, $\frac{\Delta Y}{\Delta X}$ |
| Intercept | Where a graph crosses the vertical axis |

## Worked examples

### Example 1: sketch and state features (3 marks)

Sketch the graph of $y=\ln(x-1)$, stating its domain and the equation of its asymptote.

1. The graph is $y=\ln x$ shifted right by 1, with domain $x>1$ (1 mark) and vertical asymptote $x=1$ (1 mark).
2. It passes through $(2,0)$ because $\ln(2-1)=\ln1=0$; the curve rises slowly for large $x$ (1 mark).

### Example 2: intersection of graphs (3 marks)

Find the exact coordinates of the point where the graph of $y=e^{x}$ meets the line $y=2$.

1. Set $e^{x}=2$ (M1).
2. $x=\ln2$ (A1).
3. So the point is $(\ln2,\,2)$ (A1).

### Example 3: describing transformed graphs (2 marks)

Describe how the graph of $y=e^{x}$ is transformed to give (a) $y=e^{x+3}$, (b) $y=3e^{x}$.

1. (a) A translation by 3 units to the left, or equivalently a stretch in the $y$-direction by factor $e^3$ (1 mark).
2. (b) A stretch of $y=e^{x}$ in the $y$-direction by factor 3 (1 mark).

### Example 4: reading a straight-line log graph (3 marks)

Values of $x$ and $y$ are plotted with $\ln y$ on the vertical axis and $x$ on the horizontal axis, and the points lie close to a straight line with gradient $0.5$ and intercept $0.8$. Given that $y=kb^{x}$, find $b$ and $k$ to 3 significant figures.

1. Since $\ln y=\ln k+(\ln b)x$, the gradient is $\ln b$ and the intercept is $\ln k$ (1 mark).
2. $\ln b=0.5$, so $b=e^{0.5}=1.6487\ldots=1.65$ to 3 s.f. (1 mark).
3. $\ln k=0.8$, so $k=e^{0.8}=2.2255\ldots=2.23$ to 3 s.f. (1 mark).

### Example 5: number of solutions from a sketch (2 marks)

Explain how a sketch can show how many solutions $e^{x}=3-x$ has.

1. Sketch $y=e^{x}$ and the straight line $y=3-x$ on the same axes (1 mark).
2. The graphs cross at one point only, so the equation has exactly one solution (1 mark).

## Exam technique and mark-scheme wording

- On a sketch, mark the intercept coordinates explicitly, for example $(0,1)$ or $(1,0)$, and label asymptotes with their equations. Unlabelled axes may lose the mark.
- A correct shape must include the asymptote behaviour and the correct $y$-intercept; for example, a straight line is not accepted for $y=e^x$.
- For transformations, say what happens to the asymptote as well as the curve if it moves; for example $y=\ln(x-a)$ has asymptote $x=a$.
- In log graph questions, label the axes $\ln y$ and $x$, and quote the gradient and intercept with the interpretation: gradient $=\ln b$, intercept $=\ln k$.
- "Explain" questions need a reason linked to the graph: "the graphs intersect once" or "the gradient is positive, so the function is increasing".
- Give exact answers in terms of $\ln$ and $e$ when exact form is requested, for example $(\ln2,2)$.

## Common examiner mistakes

1. Drawing $y=\ln x$ through the origin. Correct: it passes through $(1,0)$ and never meets the $y$-axis.
2. Treating the log intercept as the constant: saying $k=0.8$ when the intercept is $\ln k$. Correct: $k=e^{0.8}$.
3. Plotting $\ln y$ against $y$ and expecting a straight line for $y=kb^x$. Correct: plot $\ln y$ against $x$.
4. Forgetting that $y=\ln(x-a)$ has asymptote $x=a$, not $x=0$. Correct: the whole graph shifts right.
5. Claiming $y=e^{x}$ touches the $x$-axis at infinity or writes $y\ge0$ for the range. Correct: the range is $y>0$ and the $x$-axis is an asymptote.
6. Confusing the reflection in $y=x$ with a reflection in the $y$-axis. Correct: the inverse reflects in $y=x$ and swaps $x$ and $y$.
7. Writing "the graph intersects" without saying how many intersections this gives. Correct: state the number of solutions.

## Self-check quiz

1. State the coordinates of the point where $y=\ln x$ crosses the $x$-axis.
2. State the equation of the asymptote of $y=\ln(x+4)$ and the domain of the function.
3. The graph of $y=e^{x}$ is reflected in the line $y=x$. Write the equation of the resulting curve.
4. Describe the transformation that maps $y=e^{x}$ to $y=e^{x-5}$.
5. Solve exactly $e^{x}=9$, and so state the intersection of $y=e^{x}$ and $y=9$.
6. A graph of $\ln y$ against $x$ is a straight line with gradient $0.3$ and intercept $1.5$. Given $y=kb^{x}$, find $k$ and $b$ to 3 significant figures.
7. Explain whether $y=\ln(2-x)$ is defined for $x=3$.
8. Describe the two features of the graph of $y=\ln x$ that show it grows slowly.

```youtube
id: 0YTsxCObrqw
title: AQA Core 3 1.02 Sketching with e^x and ln(x)
channel: TLMaths
```

## Self-check answers

1. $(1,0)$ (1 mark), since $\ln1=0$.
2. Asymptote $x=-4$ (1 mark); domain $x>-4$ (1 mark).
3. $y=\ln x$ (1 mark). Check: the reflection of $y=e^x$ in $y=x$ is $y=\ln x$.
4. Translation by 5 units to the right (1 mark).
5. $x=\ln9$ (1 mark); the intersection is $(\ln9,\,9)$ (1 mark).
6. $\ln k=1.5$, so $k=e^{1.5}=4.4817\ldots=4.48$ (1 mark); $\ln b=0.3$, so $b=e^{0.3}=1.3499\ldots=1.35$ (1 mark).
7. No (1 mark): the argument $2-3=-1$ is negative, and a logarithm requires a positive argument (1 mark).
8. It is always increasing but its gradient gets smaller and smaller, so the curve flattens as $x$ grows (1 mark); for example $\ln 10\approx2.30$ and $\ln100\approx4.61$, a small rise over a large change in $x$ (1 mark).
