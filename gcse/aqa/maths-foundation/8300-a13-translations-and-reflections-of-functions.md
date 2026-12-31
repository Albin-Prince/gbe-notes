**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** A13 Translations and reflections of functions · **Tier:** Foundation

> **Higher tier only.** This sub-point is in the Higher tier content only. It is **not assessed on Foundation tier papers**. It is included here so the Foundation course list is complete and so you can see the tier boundary. If you are entered for Foundation tier, you do not need to learn this for your exam.

## What you need to know

A **function** is a rule that turns an input into an output, such as $f(x) = x^2$. The graph of $y = f(x)$ is the picture of that function. This sub-point is about changing the function — adding or subtracting a number, or putting a minus sign inside or outside — and working out how the **shape and position of the graph** change.

There are two transformations you need: **translations** (sliding the graph) and **reflections** (flipping it).

### Translations: sliding the graph

A translation moves the graph without changing its shape. The four rules are:

| Transformation | What it does to the graph | Direction |
| --- | --- | --- |
| $y = f(x) + a$ | Moves the graph **up** by $a$ | In the $y$-direction |
| $y = f(x) - a$ | Moves the graph **down** by $a$ | In the $y$-direction |
| $y = f(x + a)$ | Moves the graph **left** by $a$ | In the $x$-direction (opposite to the sign) |
| $y = f(x - a)$ | Moves the graph **right** by $a$ | In the $x$-direction (opposite to the sign) |

The key idea: changes **outside** the brackets change $y$ directly and move the graph the way you expect. Changes **inside** the brackets change $x$ and move the graph the **opposite way** to the sign.

For example, the graph of $y = f(x)$ has a turning point at $(2, 5)$.

- $y = f(x) + 3$: the point moves up 3 to $(2, 8)$.
- $y = f(x) - 4$: the point moves down 4 to $(2, 1)$.
- $y = f(x + 1)$: the graph moves left 1, so the point moves to $(1, 5)$.
- $y = f(x - 4)$: the graph moves right 4, so the point moves to $(6, 5)$.

A translation can also be described by a **column vector**. The vector $\begin{pmatrix} a \\ b \end{pmatrix}$ moves the graph $a$ units right and $b$ units up. So $y = f(x - a) + b$ translates the graph by $\begin{pmatrix} a \\ b \end{pmatrix}$.

### Reflections: flipping the graph

A reflection flips the graph over an axis:

| Transformation | What it does to the graph |
| --- | --- |
| $y = -f(x)$ | Reflects the graph in the **$x$-axis** (flips it upside-down) |
| $y = f(-x)$ | Reflects the graph in the **$y$-axis** (flips it left to right) |

For $y = -f(x)$, every $y$-coordinate changes sign: a point $(x, y)$ moves to $(x, -y)$.

For $y = f(-x)$, every $x$-coordinate changes sign: a point $(x, y)$ moves to $(-x, y)$.

For example, if $(3, 4)$ is on $y = f(x)$:

- on $y = -f(x)$ the point is $(3, -4)$ (reflection in the $x$-axis);
- on $y = f(-x)$ the point is $(-3, 4)$ (reflection in the $y$-axis).

### Sketching the transformed graph

To sketch a translation or reflection:

1. Sketch the original graph $y = f(x)$ first, with its key points.
2. Apply the transformation to each key point (turning point, intercepts, roots).
3. Draw the new graph through the transformed points with the same shape.

The shape does not change under a translation or a reflection — only its position or orientation does. For example, $y = (x - 2)^2$ is the graph of $y = x^2$ translated 2 units to the right, with its turning point moved from $(0, 0)$ to $(2, 0)$.

### Combining transformations

If more than one change is made, apply them in the order the expression tells you. For $y = f(x - 2) + 3$, translate the graph right 2 and up 3. The point $(x, y)$ moves to $(x + 2, y + 3)$.

## Key terms

| Term | Meaning |
| --- | --- |
| Function | A rule that maps each input to one output, written $f(x)$ |
| Translation | A slide of a graph without changing its shape or orientation |
| Reflection | A flip of a graph over a line such as the $x$-axis or $y$-axis |
| $x$-axis | The horizontal axis; reflection in it changes the sign of $y$ |
| $y$-axis | The vertical axis; reflection in it changes the sign of $x$ |
| Column vector | A pair $\begin{pmatrix} a \\ b \end{pmatrix}$ describing a translation: $a$ right, $b$ up |
| Image | The new point or graph after a transformation |
| Invariant | A point or property that stays the same after a transformation |
| $f(x)$ notation | Function notation showing the output of function $f$ for input $x$ |
| Asymptote | A line a curve approaches but never touches (for reciprocal graphs) |

## Worked examples

### Worked example 1 (translating a point)

**The graph of $y = f(x)$ passes through the point $(4, 7)$. Find the coordinates of the corresponding point on: (a) $y = f(x) + 2$, (b) $y = f(x - 3)$, (c) $y = f(x + 5)$.**

(a) $f(x) + 2$ adds 2 to $y$, so the point is $(4, 9)$. (**B1**)
(b) $f(x - 3)$ translates the graph 3 to the right, so the point is $(4 + 3, 7) = (7, 7)$. (**B1**)
(c) $f(x + 5)$ translates the graph 5 to the left, so the point is $(4 - 5, 7) = (-1, 7)$. (**B1**)

### Worked example 2 (exam style, sketch a translation)

**Sketch $y = (x - 2)^2$. State the coordinates of the turning point and the $y$-intercept.**

Compare with $y = x^2$, which is a U-shaped parabola with turning point $(0, 0)$. The $(x - 2)$ inside the bracket means a translation 2 units to the **right**. The turning point moves from $(0, 0)$ to $(2, 0)$. The $y$-intercept is found by putting $x = 0$: $y = (0 - 2)^2 = 4$, so the graph crosses the $y$-axis at $(0, 4)$.

Sketch: a U-shaped parabola with its minimum at $(2, 0)$ and passing through $(0, 4)$ and $(4, 4)$. (**A1** for the correct shape, **A1** for the turning point at $(2, 0)$, **A1** for the $y$-intercept at $(0, 4)$.)

### Worked example 3 (reflections)

**The graph of $y = f(x)$ has a point at $(5, -2)$. Find the coordinates of the corresponding point on (a) $y = -f(x)$ and (b) $y = f(-x)$.**

(a) $y = -f(x)$ reflects in the $x$-axis, changing the sign of $y$: $(5, 2)$. (**B1**)
(b) $y = f(-x)$ reflects in the $y$-axis, changing the sign of $x$: $(-5, -2)$. (**B1**)

### Worked example 4 (exam style, combined transformation)

**The graph of $y = f(x)$ has its turning point at $(1, -3)$. Write down the coordinates of the turning point of $y = f(x + 2) - 5$.**

$f(x + 2)$ translates 2 units to the **left**, so the $x$-coordinate changes from 1 to $1 - 2 = -1$. The $-5$ outside translates 5 units **down**, so the $y$-coordinate changes from $-3$ to $-3 - 5 = -8$. The turning point is $(-1, -8)$. (**M1** for left 2, **M1** for down 5, **A1** for $(-1, -8)$.)

## Exam technique and mark-scheme wording

- **"Write down"** the coordinates after a transformation usually needs no working: 1 mark per point. Still check the sign carefully, especially for changes inside the bracket.
- **"Inside the bracket = opposite direction."** For $y = f(x + a)$ move left; for $y = f(x - a)$ move right. This is the single most common source of lost marks.
- **Reflections:** $y = -f(x)$ is a reflection in the **$x$-axis** (outside change), while $y = f(-x)$ is a reflection in the **$y$-axis** (inside change).
- **"Sketch"** the transformed graph: draw the correct shape and mark the key points. You do not need to plot a table of values. Show the axes and label the turning point or intercepts.
- **Column vector notation**: $\begin{pmatrix} a \\ b \end{pmatrix}$ means $a$ units right and $b$ units up. A negative top number means left; a negative bottom number means down.
- **Show the transformation of a point** step by step. If the question says "show that" or "find", write the original point, the change, and the new point.
- **When a point is invariant** (stays in the same place), say so clearly. For example, a point on the $x$-axis stays fixed under a reflection in the $x$-axis.
- Do not confuse $y = f(x) + a$ with $y = f(x + a)$: the first moves the graph up, the second moves it left.

## Common examiner mistakes

- **Moving the wrong way inside the bracket.** In $y = f(x + 3)$ the graph moves **left** 3, not right 3.
- **Confusing inside and outside changes.** $y = f(x) + 3$ moves up; $y = f(x + 3)$ moves left. They are not the same.
- **Reflecting in the wrong axis.** $y = -f(x)$ reflects in the $x$-axis; $y = f(-x)$ reflects in the $y$-axis.
- **Changing the shape.** A translation or reflection does not change the shape or size of the graph, only its position or orientation.
- **Forgetting to apply both parts of a combined transformation.** In $y = f(x - 2) + 3$, move right 2 **and** up 3.
- **Changing the sign of the wrong coordinate.** Reflection in the $x$-axis changes $y$; reflection in the $y$-axis changes $x$.
- **Writing a vector the wrong way round.** $\begin{pmatrix} 3 \\ -2 \end{pmatrix}$ is 3 right and 2 down, not 3 up and 2 left.
- **Plotting points when a sketch is asked for.** A sketch needs the shape and key features; a full table of values wastes exam time.

## Self-check quiz

1. The point $(3, 5)$ lies on $y = f(x)$. Write down the corresponding point on $y = f(x) + 4$.
2. The point $(3, 5)$ lies on $y = f(x)$. Write down the corresponding point on $y = f(x - 2)$.
3. The point $(3, 5)$ lies on $y = f(x)$. Write down the corresponding point on $y = f(x + 1)$.
4. The point $(3, 5)$ lies on $y = f(x)$. Write down the corresponding point on $y = -f(x)$.
5. The point $(3, 5)$ lies on $y = f(x)$. Write down the corresponding point on $y = f(-x)$.
6. Describe the transformation that maps the graph of $y = x^2$ onto $y = (x + 4)^2$.
7. Write down the column vector for the translation that maps the graph of $y = f(x)$ to $y = f(x - 1) - 3$.
8. The turning point of $y = f(x)$ is $(2, -1)$. Find the turning point of $y = f(x + 1) + 2$.

```youtube
id: eiRZATuHYg0
title: Transformations of Graphs - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $(3, 9)$. (**B1**)
2. $(5, 5)$. (**B1**)
3. $(2, 5)$. (**B1**)
4. $(3, -5)$ (reflection in the $x$-axis). (**B1**)
5. $(-3, 5)$ (reflection in the $y$-axis). (**B1**)
6. Translation 4 units to the left. (**B1**)
7. $\begin{pmatrix} 1 \\ -3 \end{pmatrix}$ (1 unit right, 3 units down). (**B1**)
8. $f(x + 1)$ moves left 1: $2 - 1 = 1$. The $+2$ moves up 2: $-1 + 2 = 1$. Turning point $(1, 1)$. (**M1** for each shift, **A1**)
