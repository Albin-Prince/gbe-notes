**Specification:** OCR A Level Mathematics A H240 — 1.02m Graphs of functions and plotting versus sketching (Algebra and functions).

## What you need to know

The **graph** of a function $y = f(x)$ is the set of all points $(x, y)$ where $y = f(x)$. You can produce a graph in two different ways: **plotting** means working out a table of values and marking the points accurately on graph paper; **sketching** means drawing the essential shape and key features without needing exact points. This note teaches both, and how to read information from a graph.

**Analogy:** plotting is like taking a photograph: every point must be in the right place. Sketching is like a cartoon portrait: you keep the features that make the face recognisable (shape, intercepts, turning points, asymptotes) and leave out exact centimetres.

### 1. Domain, range and the graph

- The **domain** is the set of inputs $x$ for which the function is defined.
- The **range** is the set of outputs $y$ that the function actually takes.
- The graph is the set of points $(x, f(x))$ for $x$ in the domain.

For example, $y = \sqrt{x}$ has domain $x \ge 0$ and range $y \ge 0$. The graph starts at $(0, 0)$ and curves up to the right.

### 2. Plotting a graph from a table

1. Choose a sensible set of $x$-values covering the required range, including negative values where relevant.
2. Calculate $y = f(x)$ for each $x$ and record the results in a table.
3. Choose scales for both axes so the graph uses most of the paper.
4. Plot each point accurately as a small cross or dot.
5. Join the points with a smooth curve for a quadratic, cubic or other curved function, or with a straight line for a linear function. Never join a curve with straight line segments between points.
6. Label the axes with the variable and show the scales clearly.

An **asymptote** is a line the curve approaches but never touches; it is not plotted as a point but marked as a dashed line or noted at the edge.

### 3. What a sketch must show

A sketch does not need a perfect scale, but it must show the right shape and these key features:

1. The **general shape**: straight line, parabola, cubic, reciprocal, exponential, modulus and so on.
2. The **intercepts** with the axes, with values where they are easy to find.
3. Any **turning points** (maximum, minimum or point of inflection), labelled with coordinates where possible.
4. Any **asymptotes**, drawn as dashed lines or indicated by the curve approaching a line.
5. **Symmetry** (for example a parabola symmetric about its axis).
6. **End behaviour**: what happens to $y$ as $x \to \infty$ and $x \to -\infty$.
7. **Axes and labels** clearly drawn, with the origin marked as $O$.

The graph should look right at a glance; a sketch that is a straight line when the function is a cubic earns no credit.

### 4. Sketching by type

- **Linear** $y = mx + c$: a straight line with gradient $m$ and $y$-intercept $c$.
- **Quadratic** $y = ax^2 + bx + c$: parabola; opens up if $a > 0$, down if $a < 0$; $y$-intercept $c$; axis of symmetry $x = -\frac{b}{2a}$.
- **Cubic** $y = ax^3 + \dots$: starts low-left and ends high-right if $a > 0$, and the reverse if $a < 0$; up to two turning points and up to three roots.
- **Reciprocal** $y = \frac{1}{x}$: two branches in opposite quadrants with asymptotes $x = 0$ and $y = 0$; $y = \frac{1}{x^2}$ has both branches above the $x$-axis.
- **Exponential** $y = a^x$ ($a > 1$): passes through $(0, 1)$, always positive, grows steeply, $y = 0$ is an asymptote.
- **Modulus** $y = |x|$: V-shape with a corner at the origin.

### 5. Using a graph to solve equations

- Solutions of $f(x) = 0$ are the **$x$-intercepts** of the graph (the roots).
- Solutions of $f(x) = g(x)$ are the **$x$-coordinates of the intersection points** of the graphs of $y = f(x)$ and $y = g(x)$.
- The number of intersections gives the **number of solutions**: a line and a parabola can meet 0, 1 or 2 times.
- To solve $f(x) = k$, draw the horizontal line $y = k$ and read off where it crosses the graph.
- **Interpolation** reads between known points; **extrapolation** reads beyond the plotted data and is less reliable.

Example: the graphs of $y = x^2 - 4$ and $y = x + 2$ meet where $x^2 - 4 = x + 2$, i.e. $x^2 - x - 6 = 0$, giving $x = 3$ and $x = -2$. On a sketch, mark both intersection points at $(3, 5)$ and $(-2, 0)$.

### 6. Reading and interpreting a graph in context

In a modelling question, state what the axes represent with units, and state what an intercept, turning point or asymptote means in context (for example, the $y$-intercept is the starting value, a maximum turning point is the optimum, an asymptote is a limiting value that cannot be exceeded).

### 7. Sketching from a factorised form

1. Find the roots from each factor and mark them on the $x$-axis.
2. Mark the $y$-intercept by putting $x = 0$.
3. Work out the sign of $y$ on each interval between roots to see whether the curve is above or below the axis.
4. Determine the end behaviour from the leading term.
5. Join with a smooth curve.

## Key terms

| Term | Meaning |
| --- | --- |
| Graph of a function | All points $(x, f(x))$ for $x$ in the domain |
| Plot | Draw accurately from a table of calculated points |
| Sketch | Draw the shape and key features without an accurate scale |
| Domain | Set of inputs for which the function is defined |
| Range | Set of outputs the function takes |
| Intercept | Point where the graph crosses an axis |
| Turning point | Point where the gradient is zero and the curve changes direction |
| Asymptote | Line that a curve approaches but does not reach |
| End behaviour | What $y$ does as $x \to \pm\infty$ |
| Intersection | Point where two graphs meet; solves $f(x) = g(x)$ |
| Extrapolation | Using a graph beyond the plotted points |

## Worked examples

### Example 1: identify key features and sketch (4 marks)

Sketch $y = x^2 - 4x + 3$ showing the intercepts and the turning point.

1. Factorise: $y = (x - 1)(x - 3)$, so the $x$-intercepts are $1$ and $3$. (M1)
2. $y$-intercept: when $x = 0$, $y = 3$. (M1)
3. Turning point: complete the square, $y = (x - 2)^2 - 1$, so the minimum is at $(2, -1)$. (A1)
4. Upward parabola through $(1, 0)$, $(3, 0)$ and $(0, 3)$ with minimum $(2, -1)$. (A1)

### Example 2: sketch a cubic (4 marks)

Sketch $y = x(x - 2)(x + 2)$ and state its end behaviour.

1. Roots: $x = 0$, $x = 2$, $x = -2$. (B1)
2. $y$-intercept: $x = 0$ gives $y = 0$ (the origin is also a root). (B1)
3. Leading term $x^3$ with positive coefficient: as $x \to \infty$, $y \to \infty$; as $x \to -\infty$, $y \to -\infty$. (M1)
4. Sketch: starts low-left, crosses at $-2$, rises to a local maximum, crosses at $0$, falls to a local minimum, crosses at $2$ and rises to high-right. (A1)

### Example 3: solve an equation graphically (3 marks)

The curve $y = x^2 - 2x - 3$ and the line $y = 1$ are drawn. Use the graph to find the number of solutions of $x^2 - 2x - 3 = 1$.

1. The solutions are the $x$-coordinates where the line crosses the curve. (M1)
2. The line $y = 1$ is horizontal; it cuts the upward parabola at two points. (A1)
3. So there are $2$ solutions (the curve $y = (x - 1)^2 - 4$ has its minimum below $1$). (A1)

### Example 4: sketch a reciprocal (3 marks)

Sketch $y = \frac{1}{x}$.

1. The curve has a vertical asymptote $x = 0$ (the $y$-axis) and a horizontal asymptote $y = 0$ (the $x$-axis), neither drawn as part of the curve. (M1)
2. Branch in the first quadrant and branch in the third quadrant, passing through $(1, 1)$ and $(-1, -1)$. (A1)
3. Both branches approach the axes as $x$ becomes large or small; the curve never touches either axis. (A1)

## Exam technique and mark-scheme wording

- "Sketch" means show shape and key features; marks come for roots, intercepts, turning points, asymptotes and correct shape. Label any coordinates you can calculate.
- "On the same axes sketch $y = \dots$" — both graphs must be labelled, with the intersections clear.
- "Write down the number of solutions of $f(x) = g(x)$" — count the intersections of the two graphs; if a line is tangent to the curve it is one (repeated) solution.
- "Use the graph to find…" — read the value from your own sketch or the printed graph; do not solve algebraically unless asked.
- "State, with a reason…" needs the feature named (for example "the $x$-intercept is the value that makes $y = 0$").
- In a modelling context, give units and interpret the key point in words: "the turning point is the maximum height, $20$ m".
- Draw the axes large enough and mark the origin; do not draw a ruler-straight line for a curve.
- AO2 reasoning: explain how the number of intersections relates to the number of real roots (a tangent gives a repeated root).

## Common examiner mistakes

1. Drawing a sketch without any axes, labels or key coordinates. Correct: axes, origin and labelled key points are needed.
2. Joining plotted points dot-to-dot for a curve. Correct: join with a smooth curve.
3. Putting the turning point of $y = ax^2 + bx + c$ at the wrong $x$-value. Correct: $x = -\frac{b}{2a}$, or complete the square.
4. Forgetting the $y$-intercept of a polynomial. Correct: put $x = 0$.
5. Drawing a reciprocal graph through its asymptotes. Correct: the branches approach the axes without touching them.
6. Getting end behaviour wrong for a negative leading coefficient: $y = -x^3$ rises to the left and falls to the right. Correct: check the sign of the leading term.
7. Counting one solution when a line is tangent to the curve. Correct: a tangent gives one repeated root, so it counts as one distinct solution.
8. Giving solutions of $f(x) = 0$ as $y$-values. Correct: roots are the $x$-intercepts.

## Self-check quiz

1. State the difference between plotting and sketching a graph.
2. Find the intercepts of $y = (x + 1)(x - 4)$.
3. Find the turning point of $y = x^2 + 6x + 5$ by completing the square.
4. Describe the end behaviour of $y = -2x^3 + x$.
5. Sketch the shape of $y = \frac{1}{x^2}$ and state its asymptotes.
6. How many solutions does $x^2 - 4 = x + 1$ have? Give a reason using a graph.
7. The graph of $y = f(x)$ passes through $(0, 0)$, $(2, 0)$ and has a maximum at $(1, 3)$. Describe what this tells you about the solutions of $f(x) = 2$.
8. Explain why the $y$-intercept of $y = (x - 2)^2 + 5$ is $(0, 9)$.

```youtube
id: vd714NIXZd4
title: CURRENT SPEC A-Level Maths Graphs YOU MUST KNOW HOW TO SKETCH!
channel: TLMaths
```

## Self-check answers

1. Plotting uses a table of values and accurate points on a scale; sketching shows the essential shape and key features without an exact scale.
2. $x$-intercepts: $x = -1$ and $x = 4$; $y$-intercept: $(0, -4)$.
3. $y = (x + 3)^2 - 4$, so the minimum is $(-3, -4)$.
4. Leading term $-2x^3$ is negative: as $x \to \infty$, $y \to -\infty$; as $x \to -\infty$, $y \to \infty$ (rises to the left, falls to the right).
5. Two branches above the $x$-axis, symmetric about the $y$-axis; asymptotes $x = 0$ and $y = 0$; never touches either axis and never goes below the $x$-axis.
6. Two solutions: the parabola $y = x^2 - 4$ and the line $y = x + 1$ meet twice (one on each side of the parabola's axis of symmetry).
7. The maximum value of $f$ is $3$. The line $y = 2$ cuts the curve twice (one point on each side of the maximum), so $f(x) = 2$ has two solutions.
8. Putting $x = 0$: $y = (0 - 2)^2 + 5 = 4 + 5 = 9$, so the graph crosses the $y$-axis at $(0, 9)$.
