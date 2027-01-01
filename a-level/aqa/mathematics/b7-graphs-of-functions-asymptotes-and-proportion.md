**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B7.

## What you need to know

**Analogy:** sketching a graph is like describing a road to a driver in a few words: where it starts and ends, where it crosses the high street, where it climbs steeply, and where it is heading. You need the few facts that fix the shape, not every point along the way.

### 1. What a sketch must show

A **curve** is the graph of an equation such as $y=f(x)$. To **sketch** it means drawing the right shape with the key features labelled:

1. **Intercepts**: where the curve crosses the $x$-axis (put $y=0$) and the $y$-axis (put $x=0$).
2. **Turning points**: local maximum and minimum points.
3. **Asymptotes**: lines the curve approaches but never touches.
4. **End behaviour**: what happens to $y$ as $x\to\infty$ and as $x\to-\infty$.
5. **Symmetry**: some curves are symmetric about the $y$-axis or a line.

### 2. Shapes of polynomial graphs

| Graph | Shape | Key facts |
| --- | --- | --- |
| $y=x^2$ | U-shaped (upward parabola) | minimum at the origin |
| $y=-x^2$ | downward parabola | maximum at the origin |
| $y=x^3$ | S-shape, flat at the origin | goes from bottom left to top right |
| $y=-x^3$ | S-shape reflected | goes from top left to bottom right |
| $y=x^4$ | flatter U than $x^2$ | minimum at the origin |
| $y=ax^3+bx^2+cx+d$ | cubic | up to three $x$-intercepts, up to two turning points |

For any polynomial, the **end behaviour** is controlled by the term of highest power. For a cubic with positive $x^3$ coefficient, $y\to-\infty$ as $x\to-\infty$ and $y\to+\infty$ as $x\to+\infty$; for a negative $x^3$ coefficient the ends are swapped.

### 3. Reciprocal graphs and asymptotes

An **asymptote** is a straight line that a curve gets arbitrarily close to as $x$ or $y$ becomes large.

- $y=\dfrac{1}{x}$ has two branches: one in the first and third quadrants. Its asymptotes are the $x$-axis ($y=0$) and the $y$-axis ($x=0$).
- $y=\dfrac{1}{x^2}$ has two branches, both above the $x$-axis, with the same two asymptotes.
- The graph $y=\dfrac{a}{x-p}+q$ is the same shape moved so that the vertical asymptote is $x=p$ and the horizontal asymptote is $y=q$.

How to find asymptotes:

1. **Vertical asymptote**: set the denominator equal to zero. Here the function is undefined and the curve shoots off to $\pm\infty$.
2. **Horizontal asymptote**: look at the behaviour as $x\to\pm\infty$. If the term with $x$ in the denominator tends to $0$, the curve tends to the constant left over.

The exponential graph $y=a^x$ (with $a>1$) is always above the $x$-axis, passes through $(0,1)$, grows faster and faster and has the $x$-axis as an asymptote. For $0<a<1$ it is the mirror image, falling from left to right.

### 4. Solving equations on a graph

The solutions of $f(x)=g(x)$ are the $x$-coordinates of the points where the graphs of $y=f(x)$ and $y=g(x)$ meet. So:

- the **number of solutions** of $f(x)=g(x)$ equals the number of intersections;
- for $f(x)=k$, draw $y=k$ and count where it meets the curve.

### 5. Proportion

Two quantities are **directly proportional**, written $y\propto x^n$, if $y=kx^n$ for a constant $k$.

Two quantities are **inversely proportional**, written $y\propto \frac{1}{x^n}$, if $y=\dfrac{k}{x^n}$.

The number $k$ is the **constant of proportionality**. In both cases the method is the same:

1. Write the equation with $k$: $y=kx^n$.
2. Substitute the given pair of values to find $k$.
3. Write the formula with $k$ filled in.
4. Use the formula to find the required value. If $x$ is found by a square root, use the positive value if the context needs it.

Useful graphs: $y=kx$ is a straight line through the origin; $y=kx^2$ is a U through the origin, and $y=k\sqrt{x}$ starts at the origin and curves over. Inverse proportion graphs are halves of the reciprocal shape and never touch the axes.

## Key terms

| Term | Meaning |
| --- | --- |
| Sketch | A graph showing the correct shape, intercepts and key features, not plotted point by point. |
| Intercept | A point where a curve crosses an axis. |
| Turning point | A local maximum or minimum of a curve. |
| Asymptote | A line the curve approaches but never meets. |
| Vertical asymptote | The line $x=p$ where the denominator is zero. |
| Horizontal asymptote | The value $y$ approaches as $x\to\pm\infty$. |
| Reciprocal graph | The graph of $y=k/x$ or $y=k/x^2$. |
| Exponential graph | The graph of $y=a^x$; it passes through $(0,1)$ and has $y=0$ as an asymptote. |
| Proportional | $y\propto x^n$ means $y=kx^n$ for a constant $k$. |
| Inversely proportional | $y\propto 1/x^n$ means $y=k/x^n$. |
| Constant of proportionality | The number $k$ linking the two variables. |
| End behaviour | What $y$ does as $x\to\infty$ or $x\to-\infty$. |

## Worked examples

### Example 1: a shifted reciprocal curve (5 marks)

The curve has equation $y=\dfrac{1}{x-2}+3$. Find the equations of its asymptotes and the coordinates where it crosses the axes, and sketch the curve.

1. The denominator is zero when $x=2$, so the vertical asymptote is $x=2$. (M1)
2. As $x\to\pm\infty$, $\frac{1}{x-2}\to 0$, so $y\to 3$: the horizontal asymptote is $y=3$. (A1)
3. Put $x=0$: $y=\frac{1}{-2}+3=\frac52$, so the $y$-intercept is $\left(0,\frac52\right)$. (M1)
4. Put $y=0$: $\frac{1}{x-2}=-3$, so $x-2=-\frac13$ and $x=\frac53$; the $x$-intercept is $\left(\frac53,0\right)$. (A1)
5. Sketch: draw dashed lines $x=2$ and $y=3$. One branch lies between the asymptotes, passing through the two intercepts; the other branch lies in the opposite corner. (A1)

### Example 2: reciprocal of a square (4 marks)

The curve has equation $y=2+\dfrac{1}{x^2}$. Write down its asymptotes and find the coordinates of the points where $y=3$.

1. $x^2=0$ at $x=0$, so the vertical asymptote is $x=0$, the $y$-axis. (M1)
2. As $x\to\pm\infty$, $\frac{1}{x^2}\to 0$, so $y\to 2$: the horizontal asymptote is $y=2$. (A1)
3. Solve $2+\frac{1}{x^2}=3$, so $\frac{1}{x^2}=1$ and $x^2=1$. (M1)
4. Hence $x=\pm 1$, and the points are $(1,3)$ and $(-1,3)$. (A1)

The sketch has two branches, one on each side of the $y$-axis, both above the line $y=2$ and steep near the $y$-axis.

### Example 3: direct proportion (4 marks)

$y$ is proportional to $x^2$. When $x=5$, $y=50$. Find $y$ when $x=7$ and find $x$ when $y=162$, given $x>0$.

1. Write $y=kx^2$. Substitute $x=5$, $y=50$: $50=25k$, so $k=2$. (M1)
2. The formula is $y=2x^2$. (A1)
3. When $x=7$: $y=2(49)=98$. (A1)
4. When $y=162$: $2x^2=162$, so $x^2=81$ and $x=9$ (positive). (A1)

### Example 4: sketching a cubic (5 marks)

The curve has equation $y=(x-1)(x+2)(x-3)$. Find where it crosses the axes and sketch it, stating the behaviour as $x\to\pm\infty$.

1. $y=0$ when $x=1$, $x=-2$ or $x=3$, so the curve crosses the $x$-axis at $(-2,0)$, $(1,0)$ and $(3,0)$. (M1)
2. Put $x=0$: $y=(-1)(2)(-3)=6$, so the $y$-intercept is $(0,6)$. (A1)
3. Expanding the leading term gives $x^3$, so as $x\to\infty$, $y\to\infty$, and as $x\to-\infty$, $y\to-\infty$. (M1)
4. The curve comes up from bottom left, crosses at $(-2,0)$, rises to a local maximum between $-2$ and $1$, crosses down at $(1,0)$, dips to a local minimum between $1$ and $3$, then crosses up at $(3,0)$ and continues upwards. (A1)
5. The sketch shows a smooth cubic with these three crossings, the intercept $(0,6)$ above the $x$-axis, and the two turning points. (A1)

## Exam technique and mark-scheme wording

- Sketch questions give marks for shape, not for plotted accuracy. Label every intercept and asymptote, and show the direction at each end.
- State asymptotes as equations: write "$x=2$" and "$y=3$", not "the line at $2$". AQA accepts only equations for asymptote marks.
- For proportion, write the proportionality as an equation with $k$ on your first line: "$y=kx^2$". The method mark is often for finding $k$.
- In "the number of solutions of $f(x)=g(x)$" questions, say "the graphs intersect ... times, so there are ... solutions". A reason from the graph earns the explanation mark.
- If the question gives a point on a graph, substitute the coordinates; never guess $k$ from a single term.
- Write the coordinates of intercepts as pairs, such as $(0,6)$ and $(-2,0)$.
- For $y=a^x$ or reciprocal graphs, mention the asymptote explicitly; a dashed line on the sketch makes the mark visible.
- When a curve is described as a transformation or a moved reciprocal, find the asymptotes first: they fix the whole sketch.

## Common examiner mistakes

1. Giving an asymptote as a number, "vertical asymptote $2$", rather than its equation $x=2$.
2. Forgetting that $y=\frac{1}{x-2}+3$ moves **both** asymptotes. The new vertical asymptote is $x=2$, not $x=0$, and the horizontal one is $y=3$, not $y=0$.
3. Drawing the branch of a reciprocal curve between the asymptotes in the wrong corner. Check the signs on a test value such as $x=0$ or $x=\infty$.
4. Joining both branches of $y=1/x$ through the axis or drawing a sharp corner at the asymptote. The branches are separate and never touch the asymptotes.
5. Writing $y\propto x^2$ as $y=2x^2$ without finding $k$, or using $k$ from the wrong point.
6. Using $k=x^2y$ for direct proportion. For $y\propto x^2$ the constant is $k=y/x^2$.
7. Mixing up the end behaviour of a cubic: a positive cubic goes to $-\infty$ on the left and $+\infty$ on the right, not the same end at both sides.
8. Drawing the exponential graph $y=a^x$ through the origin. It passes through $(0,1)$ and never touches the $x$-axis.

## Self-check quiz

1. Write down the equation of the vertical asymptote of $y=\frac{1}{x+3}$.
2. Write down the equation of the horizontal asymptote of $y=\frac{1}{x^2}$.
3. $y$ is proportional to $x^3$, and $y=16$ when $x=2$. Find $y$ when $x=3$.
4. $y$ is inversely proportional to $x$, and $y=4$ when $x=3$. Find $y$ when $x=6$.
5. State the equations of both asymptotes of $y=\frac{1}{x+1}-4$.
6. The graph of $y=\frac{k}{x}$ passes through $(2,-6)$. Find $k$ and the value of $y$ when $x=-3$.
7. The curve is $y=(x-2)(x+1)(x+4)$. Find the coordinates of its intersections with the axes.
8. Describe the graph of $y=3^x$.

```youtube
id: 0rNOJNW2qGI
title: A-Level Maths: B7-18 [Graphs: Introducing Reciprocal Graphs of the form y = a/x]
channel: TLMaths
```

```youtube
id: G9AxMH2Mrcg
title: A-Level Maths: B7-26 [Proportion: Introducing Direct Proportion and Inverse Proportion]
channel: TLMaths
```

## Self-check answers

1. $x+3=0$, so $x=-3$. (1 mark)
2. As $x\to\pm\infty$, $\frac{1}{x^2}\to 0$, so $y=0$. (1 mark)
3. $y=kx^3$: $16=8k$, so $k=2$. Then $y=2(3^3)=54$. (3 marks)
4. $y=\frac{k}{x}$: $4=\frac{k}{3}$, so $k=12$. Then $y=\frac{12}{6}=2$. (3 marks)
5. Denominator zero at $x=-1$, so $x=-1$; as $x\to\pm\infty$, $y\to -4$, so $y=-4$. (2 marks)
6. Substitute: $-6=\frac{k}{2}$, so $k=-12$. Then $y=\frac{-12}{-3}=4$. (3 marks)
7. $y=0$ at $x=2$, $x=-1$ and $x=-4$, giving $(2,0)$, $(-1,0)$ and $(-4,0)$. At $x=0$, $y=(-2)(1)(4)=-8$, giving $(0,-8)$. (3 marks)
8. $y=3^x$ is always above the $x$-axis, passes through $(0,1)$, rises faster and faster as $x$ increases, and approaches the $x$-axis ($y=0$) as $x\to-\infty$. (2 marks)
