**Specification:** OCR A Level Mathematics A H240 — 1.02p Interpreting algebraic solutions graphically (Algebra and functions).

## What you need to know

Every equation in one variable can be read as a question about two graphs. Write the equation as $f(x)=g(x)$, sketch $y=f(x)$ and $y=g(x)$ on the same axes, and the **real roots** (real solutions) are the **$x$-coordinates of the points where the graphs intersect**. This is the graphical meaning of solving an equation.

**Analogy:** solving $f(x)=g(x)$ is like two friends walking along two paths marked on a map. The times or places where they actually meet are the solutions. If the paths never cross, there is no solution.

### 1. Why intersections give solutions

At an intersection point, the point is on both graphs, so it has the same $y$-value from each graph: $f(x)=g(x)$. The $x$-coordinate of that shared point is the solution.

- $y=f(x)$ and $y=g(x)$ cross twice: the equation has two real roots.
- They touch at one point and turn back (are tangent): the equation has one real repeated root.
- They never meet: the equation has no real roots.

### 2. The number of solutions is the number of intersections

For a quadratic $y=f(x)$ and a horizontal line $y=k$, the number of intersections is fixed by the discriminant. Rearrange $f(x)=k$ as $ax^2+bx+c=0$ and use $D=b^2-4ac$:

| Discriminant | Graph and line | Solutions of the equation |
| --- | --- | --- |
| $D>0$ | line cuts the curve twice | two distinct real roots |
| $D=0$ | line touches the curve at the vertex (a tangent) | one repeated real root |
| $D<0$ | line misses the curve | no real roots |

The same idea works for any pair of graphs: count the intersections.

### 3. Choosing a useful pair of graphs

A question often gives an equation that cannot be solved directly and asks you to "**show**" or "**deduce**" how many roots it has. Follow these steps:

1. Rearrange the equation so that one side is a graph you can sketch easily starting from a known curve, and the other side is as simple as possible (often $y=k$).
2. Sketch both graphs on the same axes, marking turning points, intercepts and end behaviour.
3. Count the number of intersections and write down the number of real roots.
4. If approximations are wanted, read the $x$-values off the graph to a sensible accuracy (usually 1 decimal place).

For example, $x^3=x+1$ has roots where the cubic $y=x^3$ meets the line $y=x+1$. Sketching the cubic and the line shows one crossing, between $1$ and $2$, so the equation has exactly one real root.

### 4. Reading approximate roots

When a sketch gives an approximate root, check it by substitution. If $f(1)= -1$ and $f(2)=5$ for $f(x)=x^3-x-1$, the sign change shows the root lies between $1$ and $2$; the graph suggests about $1.3$, and $1.3^3-1.3-1=-3\times 10^{-3}$ confirms it is close.

### 5. Link to "hence" questions

If part (a) asks you to sketch $y=x^2$ and $y=3-2x$, then part (b) can say "hence find the number of solutions of $x^2+2x=3$". Write the equation as $x^2=3-2x$: the solutions are the $x$-coordinates of the intersections (two, since the line cuts the parabola twice). The words "hence" or "hence or otherwise" mean you should use the graph from part (a).

## Key terms

| Term | Meaning |
| --- | --- |
| Real root | A real value of $x$ that makes the equation true |
| Intersection | A point that lies on both graphs |
| Repeated root | A root at a point where the line is tangent to the curve, so two roots have merged |
| Tangent | A line that touches a curve at one point without crossing it there |
| Discriminant | The quantity $b^2-4ac$ for the quadratic $ax^2+bx+c$ |
| Parabola | The U-shaped graph of a quadratic function |
| Cubic | A polynomial with highest power $x^3$; its graph can have two turning points |
| Rearranging an equation | Writing the same equation in a form that makes the graphs easy to sketch |
| Approximate root | A root read from a graph to a sensible accuracy |
| Sign change | $f(a)$ and $f(b)$ have opposite signs, so a root lies between $a$ and $b$ |

## Worked examples

### Example 1: number of roots of a cubic equation (3 marks)

The equation is $x^3=x+1$. By sketching $y=x^3$ and $y=x+1$, state how many real roots it has and give a reason.

1. Sketch $y=x^3$ with its point of inflection at the origin and $y=x+1$ with gradient $1$ and intercept $1$ (M1).
2. The line cuts the cubic once, for $x>1$ (the curve is below the line at $x=1$ since $1<2$, and above it at $x=2$ since $8>3$) (1 mark).
3. So there is exactly one real root (A1).

### Example 2: using the discriminant to count intersections (4 marks)

Find the values of $k$ for which the line $y=k$ meets $y=x^2-4x+7$ twice, once, or not at all.

1. Set $x^2-4x+7=k$, that is $x^2-4x+(7-k)=0$ (M1).
2. $D=(-4)^2-4(1)(7-k)=16-28+4k=4k-12$ (A1).
3. Two intersections: $D>0$ gives $4k-12>0$, so $k>3$; one intersection: $D=0$ gives $k=3$; none: $D<0$ gives $k<3$ (A1 each).
4. Check: the vertex is at $x=2$ with $y=3$, so the line $y=3$ is tangent at the vertex and lines higher than that cut twice (A1).

### Example 3: "hence" question (4 marks)

Part (a) shows the sketch of $y=x^2$ and $y=5-x$. Use it to find the number of real solutions of $x^2+x=5$.

1. Rearrange: $x^2=5-x$ (M1).
2. The solutions are the $x$-coordinates where $y=x^2$ meets $y=5-x$.
3. The line has negative gradient and cuts the upward parabola twice (once with $x<0$, once with $x>0$) (A1).
4. Hence the equation has two real solutions (A1), approximately $x\approx -2.8$ and $x\approx 1.8$ (1 mark if accuracy is asked).

## Exam technique and mark-scheme wording

- "**By sketching**" or "**show graphically**" carries marks for: the correct shapes and positions of both graphs (M1), the number of intersections (A1), and a conclusion sentence (A1).
- Write the pair of equations you used, for example "the solutions are the $x$-coordinates of the intersections of $y=x^3$ and $y=x+1$". Do not just state the number.
- If a graph has key features (turning point, asymptote, intercept), they must be shown or labelled to earn the sketch mark.
- When a tangent point is involved, say "the line touches the curve, giving a repeated root" rather than "the graphs cross".
- A question may say "**given that the line is a tangent**"; then write $D=0$.
- Read approximate roots to 1 decimal place unless told otherwise and check them by substitution; "do not accept" an answer that has no evidence of the graph or calculation.

## Common examiner mistakes

1. Giving the $y$-values of the intersections instead of the $x$-coordinates. Correct: solutions are the $x$-values.
2. Counting a tangency as two solutions. Correct: a tangent point gives one repeated root.
3. Naming the graphs wrongly after rearranging, for example sketching $y=x^2$ for $x^2+2x=-1$. Correct: rearrange to $x^2=-2x-1$ and sketch both sides.
4. Changing the equation while rearranging (for example adding to one side only). Correct: do the same operation to both sides.
5. Forgetting to state the conclusion. Correct: always finish with a sentence such as "so there are two real roots".
6. Using the discriminant formula wrongly: $D=b^2-4ac$ uses $c$ from the rearranged equation $ax^2+bx+c=0$, including the constant after moving $k$ across.
7. Assuming every cubic crosses a line once. Correct: a line can cut a cubic three times or be tangent to it, so sketch rather than guess.

## Self-check quiz

1. The graphs of $y=f(x)$ and $y=g(x)$ intersect at three points. How many real solutions does $f(x)=g(x)$ have?
2. What does a tangent point between the two graphs tell you about the roots?
3. For $x^3=x+1$, state the pair of graphs to sketch.
4. The equation $x^2-4x+7=k$ has equal roots. Find $k$.
5. Explain why $x^2=x-1$ has no real solutions using the discriminant.
6. How would you rearrange $x^2+3x=4$ to solve it graphically with $y=x^2$?
7. State whether the equation $e^x=x$ has any real solutions, and why.
8. For $f(x)=x^2$ and $g(x)=2-x$, how many solutions does the equation $2-x=x^2$ have?

```youtube
id: 7C3f-sYMNCU
title: Solving Quadratic Equations Graphically - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Three (the number of intersections equals the number of roots).
2. The equation has a repeated root (one root where the line touches the curve).
3. $y=x^3$ and $y=x+1$.
4. $x^2-4x+(7-k)=0$, discriminant $16-4(7-k)=4k-12=0$, so $k=3$ (M1, A1).
5. $x^2-x+1=0$ has $D=(-1)^2-4(1)(1)=-3<0$, so no real roots (1 mark for $D$, 1 mark for the conclusion).
6. $x^2=4-3x$; sketch $y=x^2$ and $y=4-3x$ and read the $x$-coordinates where they meet.
7. No real solutions: $e^x>0$ for all real $x$, while $y=x$ is negative for $x<0$ and below the exponential for $x\geq 0$ since $e^0=1>0$ (accept: the graphs never meet).
8. Two, because $y=2-x$ cuts the parabola $y=x^2$ at two points (roughly $x\approx -2$ and $x\approx 1$).
