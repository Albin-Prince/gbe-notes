**Specification:** OCR A Level Mathematics A H240 — 1.02q Intersection points of graphs (Algebra and functions).

## What you need to know

Two graphs meet where they share a point. The **intersection points** are the solutions of the pair of equations taken together: the $x$-coordinate solves $f(x)=g(x)$ and the $y$-coordinate is the common value $y=f(x)=g(x)$. Intersections let you solve equations that have no direct algebraic method, and they let you check how many solutions an equation has.

**Analogy:** an intersection point is like a crossroads on a map. The meeting is a single place that lies on both roads, so you can describe it by the position along each road at once; here the two roads are the two graphs.

### 1. Solving $f(x)=g(x)$ graphically

1. Rearrange the equation, if needed, so the left side is a graph you can sketch and the right side is another graph.
2. Sketch both graphs carefully on the same axes, marking intercepts, turning points, endpoints and asymptotes.
3. Mark every point where the graphs meet.
4. Read the $x$-coordinate of each intersection; those are the solutions of the equation.
5. If the question asks for the coordinates, substitute each $x$ back into either equation to get $y$.

### 2. What different kinds of graphs can do

| Pair of graphs | Number of intersections | How to see it |
| --- | --- | --- |
| Line and parabola | 0, 1 or 2 | discriminant of the resulting quadratic |
| Line and cubic | 1, 2 or 3 | sketch the cubic's two turning points and check where the line lies |
| Line and exponential $y=e^x$ | 0, 1 or 2 | a rising curve cuts a line at most twice |
| Line and reciprocal $y=1/x$ | 0, 1 or 2 | the two branches each give at most one crossing |
| The sine curve and a line | several | count the waves cut by the line; use the bounds $-1\leq\sin x\leq 1$ |
| Two curves | 0, 1, 2, ... | sketch both and count crossings |

### 3. Exponential and trigonometric examples

**Exponential:** the equation $e^x=2x+1$ has two solutions, because $y=e^x$ lies above the line $y=2x+1$ for very negative $x$, dips below it near the origin (at $x=0$, $1<1$ is false; in fact $e^0=1$ and $2(0)+1=1$, so $x=0$ is one solution), and then rises above the line for large $x$. Careful algebra plus a sketch shows the second solution near $x\approx 1.26$.

**Trigonometric:** the equation $\sin x=\dfrac{x}{2}$ has three solutions. Since $-1\leq\sin x\leq 1$, any intersection must have $\left|\dfrac{x}{2}\right|\leq 1$, that is $-2\leq x\leq 2$; within that range the sine curve and the line cross three times (at $x=0$ and at two points either side).

### 4. Finding coordinates, and checking

When the two graphs meet at $(x,y)$, both equations hold. So solve one equation for the $x$-value and substitute into the simpler equation to find $y$. Check the point in the other equation too.

### 5. Intersections and simultaneous equations

The intersection of $y=x^2+1$ and $y=3x-1$ solves the simultaneous equations. Setting the right sides equal gives $x^2+1=3x-1$, so $x^2-3x+2=0$, $(x-1)(x-2)=0$ and $x=1$ or $2$. The $y$-values are $2$ and $5$, so the points are $(1,2)$ and $(2,5)$. Each point lies on both graphs.

## Key terms

| Term | Meaning |
| --- | --- |
| Intersection point | A point that lies on both graphs, so each equation holds there |
| Simultaneous equations | Two equations solved together for values that satisfy both |
| Sketch | A graph showing shape and key features, not a precise plot |
| Root of $f(x)=g(x)$ | An $x$-value where the graphs of $f$ and $g$ meet |
| Exponential function | A function of the form $e^x$, growing quickly and always positive |
| Reciprocal graph | The two-branch graph of $y=a/x$ with the axes as asymptotes |
| Bounds | The limits on a function's values, such as $-1\leq\sin x\leq 1$ |
| Tangency | A single meeting point where the graphs touch without crossing |
| Approximate solution | A solution read from a graph to sensible accuracy |
| Graphical calculator | A calculator that can plot graphs and find intersections numerically |

## Worked examples

### Example 1: line meets an exponential (4 marks)

The graphs of $y=e^x$ and $y=2x+1$ are sketched. Show that the equation $e^x=2x+1$ has a solution at $x=0$ and state why there is exactly one other solution.

1. At $x=0$: $e^0=1$ and $2(0)+1=1$, so both graphs pass through $(0,1)$ (1 mark).
2. For $x<0$, $e^x>0>2x+1$ once $x<-0.5$, and the exponential decays towards $0$ as $x\to-\infty$ while the line falls without limit; so the graphs meet only at $x=0$ on this side (1 mark).
3. For large positive $x$, $e^x$ grows far faster than the linear function $2x+1$, so the exponential graph rises above the line again (1 mark).
4. Since the exponential curve is convex (bends upwards throughout), a straight line can cross it at most twice; so there is exactly one more solution, with $x>0$ (1 mark).

### Example 2: trigonometric intersections (4 marks)

Find the number of solutions of $\sin x=\dfrac{x}{2}$ for real $x$.

1. Any solution must satisfy $-1\leq\dfrac{x}{2}\leq 1$, so $-2\leq x\leq 2$ (M1).
2. Sketch $y=\sin x$ and the straight line $y=\dfrac{x}{2}$ from $x=-2$ to $x=2$.
3. Both pass through the origin: one solution is $x=0$ (A1).
4. The line cuts the sine curve once on $0<x<2$ and once on $-2<x<0$, giving three solutions in total (A1, plus 1 mark for the correct count with reason).

### Example 3: coordinates of the intersections (4 marks)

Find the coordinates of the points where $y=x^2+1$ meets $y=3x-1$.

1. Equate: $x^2+1=3x-1$, so $x^2-3x+2=0$ (M1).
2. Factorise: $(x-1)(x-2)=0$, so $x=1$ or $x=2$ (A1).
3. Substitute: at $x=1$, $y=1^2+1=2$; at $x=2$, $y=5$ (A1).
4. The points are $(1,2)$ and $(2,5)$; check in $y=3x-1$: $3(1)-1=2$ and $3(2)-1=5$ (A1).

## Exam technique and mark-scheme wording

- "**Find the coordinates**" needs both numbers in brackets. A mark is lost if only $x$ is given.
- "**Show that**" questions expect every algebraic step, starting from equating the two expressions.
- For "**how many solutions**" give the count plus the reason: "the line cuts the curve at ... points" or the bound argument for trig and exponential graphs.
- When a sketch is required, mark the axes and label each graph with its equation; do not rely on the marks alone.
- If a question says "**use your sketch to find approximate solutions**", give values to 1 decimal place (unless stated) and check by substitution.
- Acceptable alternative wording: "the graphs intersect at ... so the equation has ... solutions"; do not accept a count with no justification when the mark is for reasoning (AO2).

## Common examiner mistakes

1. Giving only the $x$-value when coordinates are requested. Correct: substitute to find $y$ and write $(x,y)$.
2. Substituting the solution into the wrong equation and producing a mismatched $y$. Correct: use either equation and check in the other.
3. Assuming a line meets an exponential twice without checking. Correct: sketch the pair and show that the equation has no other crossings.
4. Forgetting the trig bound $|\sin x|\leq 1$, which limits where solutions can be. Correct: use it to restrict the range of $x$ first.
5. Sketching $y=\sin x$ in degrees without checking the scale of the $x$-axis when the equation is in radians (in A-level calculus and trig equations the variable is in radians unless told otherwise).
6. Reading a solution from a rough sketch to too many decimal places. Correct: give 1 decimal place and check.
7. Planting an extra solution from squaring or rearranging wrongly. Correct: check every candidate in the original equation.

## Self-check quiz

1. The graphs of $y=f(x)$ and $y=g(x)$ meet at $(2,5)$ and $(4,3)$. Write down the solutions of $f(x)=g(x)$.
2. How do you find the $y$-coordinate of an intersection once its $x$-coordinate is known?
3. How many intersections can a straight line and a parabola have?
4. State the largest and smallest possible values of $\sin x$, and use this to bound the solutions of $\sin x=0.2x$.
5. Find the coordinates of the point where $y=2x+1$ meets $y=x^2-1$ for $x>0$.
6. Explain why the graphs of $y=e^x$ and $y=x$ never meet.
7. Solve $x^2+2=3x-2$ and interpret your answer as intersections of two graphs.
8. How many times do $y=\dfrac{2}{x}$ and $y=x$ meet?

```youtube
id: yGyaEpz6hU8
title: A-Level Maths: B7-23 [Graphs: Introducing finding Points of Intersection]
channel: TLMaths
```

## Self-check answers

1. $x=2$ and $x=4$ (the $x$-coordinates of the intersections).
2. Substitute the $x$-coordinate into either equation and calculate $y$; check in the other equation.
3. Zero, one (tangent) or two.
4. $-1\leq\sin x\leq 1$; solutions need $-1\leq 0.2x\leq 1$, so $-5\leq x\leq 5$.
5. $2x+1=x^2-1$ gives $x^2-2x-2=0$, so $x=1\pm\sqrt{3}$; for $x>0$, $x=1+\sqrt{3}$ and $y=3+2\sqrt{3}$; the point is $(1+\sqrt{3},\,3+2\sqrt{3})$ (M1 for the quadratic, A1 for the root, A1 for $y$).
6. For $x<0$, $e^x>0>x$; for $x\geq 0$, $e^x\geq 1$ while at $x=0$ we have $1>0$, and then $e^x$ grows faster than $x$, so the graphs never meet.
7. $x^2-3x+4=0$ has discriminant $9-16=-7<0$, so there are no real solutions; the graphs $y=x^2+2$ and $y=3x-2$ never meet.
8. Two, at $x=\sqrt{2}$ and $x=-\sqrt{2}$ (one on each branch, since $x^2=2$).
