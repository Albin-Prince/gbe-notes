**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A11 Identify and interpret roots, intercepts and turning points of quadratic functions graphically; deduce roots algebraically; deduce turning points by completing the square · **Tier:** Higher

## What you need to know

A **quadratic function** is a function with a squared term, such as $y = x^2$, $y = x^2 + 3x + 2$ or $y = 2x^2 - 8x + 5$. Its graph is a **parabola** — a smooth U-shaped curve or upside-down U.

Quadratic graphs are described by three key features:

- the **roots** (where the curve crosses the x-axis),
- the **y-intercept** (where it crosses the y-axis),
- the **turning point** (the lowest or highest point of the curve).

This note shows you how to spot each feature on a graph and how to work out each one from the equation.

### The shape of a quadratic graph

The equation $y = ax^2 + bx + c$ always gives a parabola:

- If $a$ is **positive** ($a > 0$), the curve is **U-shaped** and has a **minimum** turning point at the bottom. It opens upwards.
- If $a$ is **negative** ($a < 0$), the curve is **upside-down U-shaped** and has a **maximum** turning point at the top. It opens downwards.

Every parabola has a vertical **line of symmetry** through its turning point. The left and right halves are mirror images.

### Roots (x-intercepts)

A **root** is an x-value where the graph crosses the x-axis. At that point $y = 0$.

So to find the roots from the equation, **set $y = 0$ and solve the quadratic**. For example:

$$y = x^2 - 5x + 6 \implies x^2 - 5x + 6 = 0 \implies (x - 2)(x - 3) = 0 \implies x = 2 \text{ or } x = 3$$

So the graph crosses the x-axis at $x = 2$ and $x = 3$, i.e. at the points $(2, 0)$ and $(3, 0)$.

**Reading roots from a graph:** look where the curve crosses the x-axis. The answer is the x-coordinate(s), not the full point, unless the question asks for coordinates.

A quadratic can have:

| Number of roots | What the graph looks like |
| --- | --- |
| Two roots | The curve crosses the x-axis twice |
| One repeated root | The curve just touches the x-axis at the turning point |
| No real roots | The curve never touches the x-axis (lies completely above or below it) |

### The y-intercept

The **y-intercept** is where the graph crosses the y-axis. At that point $x = 0$.

Substitute $x = 0$ into $y = ax^2 + bx + c$ and you get $y = c$. So the y-intercept is the **constant term $c$**.

For $y = x^2 - 5x + 6$, the y-intercept is 6 — the point $(0, 6)$. You can read it straight off the equation without any working.

### Turning points (minimum and maximum)

The **turning point** is where the curve changes direction — the lowest point (minimum) or highest point (maximum). For a parabola it sits on the line of symmetry halfway between the roots.

The quickest way to find it is to write the quadratic in **completed-square form**:

$$y = a(x + p)^2 + q$$

Then the turning point is at $(-p, q)$. The value inside the bracket with $x$ gives the x-coordinate (with the opposite sign), and the number on the end gives the y-coordinate.

**Mini example.** Complete the square for $y = x^2 - 6x + 11$:

$$x^2 - 6x + 11 = (x - 3)^2 - 9 + 11 = (x - 3)^2 + 2$$

So the turning point is at $(3, 2)$. Since the coefficient of $x^2$ is positive, it is a **minimum**.

### Completing the square — the method

For $y = x^2 + bx + c$:

1. Take half the coefficient of $x$: this gives the number in the bracket.
2. Write $(x + \text{half})^2$.
3. Subtract the square of that half and add the constant $c$.
4. Simplify.

**Example:** $x^2 + 8x + 5$

- Half of 8 is 4, so start with $(x + 4)^2$.
- $(x + 4)^2 = x^2 + 8x + 16$, so subtract 16 and add 5: $(x + 4)^2 - 16 + 5 = (x + 4)^2 - 11$.
- Turning point: $(-4, -11)$ — a minimum.

If $a \neq 1$, first factor out $a$: $2x^2 + 12x + 7 = 2(x^2 + 6x) + 7 = 2\bigl((x + 3)^2 - 9\bigr) + 7 = 2(x + 3)^2 - 11$. Turning point: $(-3, -11)$ — a minimum (because $a = 2 > 0$).

If $a$ is negative, the turning point is a **maximum**. Example: $y = -x^2 + 4x + 5 = -(x^2 - 4x) + 5 = -\bigl((x - 2)^2 - 4\bigr) + 5 = -(x - 2)^2 + 9$. Turning point: $(2, 9)$ — a maximum.

### Connecting roots and turning points

For a parabola, the turning point's x-coordinate is exactly **halfway between the two roots**. If the roots are $x = 2$ and $x = 6$, the line of symmetry is $x = 4$, and the turning point is at $x = 4$. Substitute $x = 4$ into the equation to find the y-coordinate.

**Mini example.** $y = x^2 - 8x + 12$ has roots $x = 2$ and $x = 6$ (since $(x-2)(x-6) = 0$). The turning point is at $x = 4$, so $y = 16 - 32 + 12 = -4$. Turning point: $(4, -4)$, a minimum.

### Solving quadratics — three algebraic tools

To **deduce roots algebraically**:

1. **Factorising** — best when the quadratic factorises neatly:
   $x^2 - 7x + 10 = (x - 2)(x - 5) = 0$, so $x = 2$ or $x = 5$.
2. **The quadratic formula** — works for any quadratic:
   $$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
   For $2x^2 + 5x - 3 = 0$: $a = 2, b = 5, c = -3$, so $x = \frac{-5 \pm \sqrt{25 + 24}}{4} = \frac{-5 \pm 7}{4}$, giving $x = \frac{1}{2}$ or $x = -3$.
3. **Completing the square** — useful when asked to solve by completing the square, or when the answer needs an exact surd form:
   $x^2 + 4x - 1 = 0 \implies (x + 2)^2 - 5 = 0 \implies (x + 2)^2 = 5 \implies x = -2 \pm \sqrt{5}$.

### Sketching a quadratic graph

A sketch should show:

- the shape (U or upside-down U), from the sign of $a$;
- the roots (set $y = 0$ and solve);
- the y-intercept (the constant $c$);
- the turning point (from completing the square);
- the line of symmetry if useful.

You do not need a scale, but all these features must be drawn in the correct relative positions.

## Key terms

| Term | Meaning |
| --- | --- |
| Quadratic function | A function with an $x^2$ term, e.g. $y = ax^2 + bx + c$ |
| Parabola | The smooth U-shaped curve of a quadratic graph |
| Root (x-intercept) | An x-value where the graph crosses the x-axis; solve by setting $y = 0$ |
| y-intercept | Where the graph crosses the y-axis; equals the constant $c$ |
| Turning point | The lowest (minimum) or highest (maximum) point of the curve |
| Minimum | The turning point of a U-shaped parabola ($a > 0$) |
| Maximum | The turning point of an upside-down parabola ($a < 0$) |
| Line of symmetry | The vertical line through the turning point that splits the curve in half |
| Completing the square | Rewriting $ax^2 + bx + c$ as $a(x + p)^2 + q$ |
| Repeated root | A quadratic with only one solution, where the curve touches the x-axis |
| Discriminant | $b^2 - 4ac$; tells you how many roots a quadratic has |
| Coefficient | The number multiplying a power of $x$, e.g. $a$ in $ax^2$ |

## Worked examples

**Worked example 1 (exam style, 4 marks).** The curve $y = x^2 - 4x - 12$ crosses the x-axis at $A$ and $B$ and the y-axis at $C$. Find the coordinates of $A$, $B$ and $C$.

- Roots: set $y = 0$: $x^2 - 4x - 12 = 0 \implies (x - 6)(x + 2) = 0$ (M1 for factorising), so $x = 6$ or $x = -2$ (A1).
- So $A = (-2, 0)$ and $B = (6, 0)$ (A1 for both coordinates — x-coordinates must be right and y-coordinate 0).
- y-intercept: put $x = 0$: $y = -12$, so $C = (0, -12)$ (A1).

**Worked example 2 (exam style, 3 marks).** Write $x^2 + 10x + 21$ in the form $(x + p)^2 + q$, and hence write down the turning point of $y = x^2 + 10x + 21$.

- Half of 10 is 5: $(x + 5)^2 = x^2 + 10x + 25$ (M1).
- Subtract 25 and add 21: $(x + 5)^2 - 4$ (A1).
- Turning point: $(-5, -4)$ (A1). It is a minimum because the coefficient of $x^2$ is positive.

**Worked example 3 (exam style, 4 marks).** The graph of $y = 2x^2 - 12x + 13$ has a turning point $T$. By completing the square, find the coordinates of $T$.

- Factor out 2: $y = 2(x^2 - 6x) + 13$ (M1).
- Complete the square inside: $x^2 - 6x = (x - 3)^2 - 9$, so $y = 2\bigl((x - 3)^2 - 9\bigr) + 13$ (M1).
- Simplify: $y = 2(x - 3)^2 - 18 + 13 = 2(x - 3)^2 - 5$ (A1).
- Turning point: $(3, -5)$ (A1). Minimum, because $a = 2 > 0$.

**Worked example 4 (exam style, 3 marks).** A quadratic graph has roots at $x = -1$ and $x = 5$ and passes through $(0, -10)$. Find the equation of the graph.

- The roots give factors $(x + 1)$ and $(x - 5)$, so $y = k(x + 1)(x - 5)$ for some constant $k$ (M1).
- Substitute $(0, -10)$: $-10 = k(1)(-5) = -5k$, so $k = 2$ (M1).
- Equation: $y = 2(x + 1)(x - 5)$ or expanded $y = 2x^2 - 8x - 10$ (A1).

**Worked example 5 (exam style, 3 marks).** Solve $x^2 + 6x + 2 = 0$ by completing the square. Give your answers in exact form.

- $(x + 3)^2 - 9 + 2 = 0 \implies (x + 3)^2 - 7 = 0$ (M1).
- $(x + 3)^2 = 7 \implies x + 3 = \pm\sqrt{7}$ (A1).
- $x = -3 \pm \sqrt{7}$ (A1). Leave in exact surd form — do not round unless asked.

## Exam technique and mark-scheme wording

- **"Write down the coordinates of the turning point"** from a completed-square form: no working needed, just state $(x, y)$ with both coordinates. Give the point, not just the y-value.
- **"By completing the square"** — you must show the completed-square method. If you use another method, you may lose the method marks even if the answer is right.
- **"Hence"** or **"Hence write down"** means use the result you have just found. For example, after completing the square, "hence write down the turning point" expects the coordinates from the completed-square form.
- **"Solve"** means give the x-values. **"Find the roots"** also means the x-values (not the coordinate pairs unless asked).
- **"Give your answers in exact form"** or **"in surd form"** means leave $\sqrt{\phantom{x}}$ — do not give a decimal. Use $\pm$ where needed.
- **"Give your answers to 2 decimal places"** means round at the end, not before.
- **"Sketch"** means show shape, intercepts and turning point, without a scale. Label the coordinates of the key points.
- **"Show that"** means work from the given information to the stated result. Start from the equation given and show every step.
- Marks often follow **M1** (method — correct start or formula substituted), **A1** (accuracy — correct value), **B1** (independent mark for reading a value or stating a feature). Show the working even when the answer is short.
- In a "sketch" question, a common mark is for the correct shape (U vs upside-down U) and for labelling the roots and turning point.

## Common examiner mistakes

- **Giving only the x-value for a root when coordinates are asked for.** A root is the value $x = 2$; the point is $(2, 0)$. Read the question: "coordinates" means the full pair.
- **Forgetting the y-coordinate is 0 at an x-intercept.** Roots are written as $(a, 0)$, not $(0, a)$.
- **Forgetting the sign in the turning point.** $y = (x - 3)^2 + 2$ has turning point $(3, 2)$, not $(-3, 2)$; $y = (x + 4)^2 - 1$ has $(-4, -1)$, not $(4, -1)$. The bracket gives the opposite sign.
- **Mixing up the y-intercept and the x-intercept.** The y-intercept is the constant $c$ (where $x = 0$). It is not a root.
- **Completing the square wrongly when $a \neq 1$.** For $2x^2 + 12x + 5$, factor out the 2 from the $x$ terms first. It is $2(x + 3)^2 - 13$, not $(2x + 6)^2 - 31$ or similar.
- **Losing the factor $a$ in the completed-square form.** $2(x - 3)^2 - 5$ means the turning point is $(3, -5)$, not $(3, -10)$.
- **Thinking a positive quadratic has a maximum.** A positive $x^2$ coefficient gives a minimum (U-shape). A negative coefficient gives a maximum.
- **Rounding too early in a quadratic formula.** Keep the full value under the square root until the final step, or use exact surds.
- **Saying a graph has "no roots" when it has no real roots.** Say "no real roots" or "the graph does not cross the x-axis".
- **Not checking the sketch features.** A sketch must show the correct shape, the right number of x-axis crossings, and the turning point in the correct position relative to the roots and y-intercept.

## Self-check quiz

1. Find the y-intercept of $y = x^2 - 5x + 4$.
2. Find the roots of $y = x^2 - 5x + 4$ by factorising.
3. Write $x^2 + 8x + 5$ in the form $(x + p)^2 + q$ and state the turning point of $y = x^2 + 8x + 5$.
4. Write $2x^2 - 8x + 3$ in the form $a(x + p)^2 + q$ and state whether the turning point is a maximum or a minimum.
5. Write $y = -x^2 + 6x - 4$ in completed-square form and state the turning point.
6. A quadratic graph has roots at $x = 1$ and $x = 7$. State the x-coordinate of the line of symmetry and the x-coordinate of the turning point.
7. Solve $x^2 + 2x - 4 = 0$ by completing the square. Leave your answer in exact form.
8. A quadratic graph has roots at $x = -2$ and $x = 3$ and passes through $(0, -12)$. Find its equation.

```youtube
id: qveAZLu2xFA
title: Quadratic Graphs - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: XjqQOn3lbx0
title: Finding a Turning Point Using Completed Square Form - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. y-intercept $= 4$, at $(0, 4)$. (1 mark)
2. $x^2 - 5x + 4 = (x - 1)(x - 4) = 0$, so $x = 1$ or $x = 4$. (M1, A1)
3. $(x + 4)^2 - 11$; turning point $(-4, -11)$, a minimum. (M1, A1, A1)
4. $2(x - 2)^2 - 5$; minimum at $(2, -5)$. (M1, A1, A1)
5. $-(x^2 - 6x) - 4 = -\bigl((x - 3)^2 - 9\bigr) - 4 = -(x - 3)^2 + 5$; maximum at $(3, 5)$. (M1, A1, A1)
6. Line of symmetry $x = 4$ (halfway between 1 and 7); the turning point also has x-coordinate 4. (1 mark)
7. $(x + 1)^2 - 1 - 4 = 0 \implies (x + 1)^2 = 5 \implies x = -1 \pm \sqrt{5}$. (M1, A1, A1)
8. $y = k(x + 2)(x - 3)$. Substitute $(0, -12)$: $-12 = k(2)(-3) = -6k$, so $k = 2$. $y = 2(x + 2)(x - 3) = 2x^2 - 2x - 12$. (M1, M1, A1)
