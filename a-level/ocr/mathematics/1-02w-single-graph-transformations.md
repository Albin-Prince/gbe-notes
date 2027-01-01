**Specification:** OCR A Level Mathematics A H240 — 1.02w Single graph transformations (Algebra and functions).

## What you need to know

A **graph transformation** moves or reshapes the graph of $y=f(x)$ to give a new graph. You do not need the formula: changes **outside** the function act on the $y$-values, and changes **inside** the bracket act on the $x$-values in the opposite direction to what you might expect.

**Analogy:** outside changes are like changing the result of a recipe after it is baked — adding sugar on top (translating up) or making double the amount (stretching vertically). Inside changes are like changing the cooking time or oven setting before baking: the effect runs the other way, just as $f(x+3)$ shifts the graph left.

### The five basic transformations

Start from the graph of $y=f(x)$. Every point $(x,y)$ on the graph moves to a new point.

| Transformation | Equation | Effect on a point $(x,y)$ | Direction |
| --- | --- | --- | --- |
| Vertical translation | $y=f(x)+a$ | $(x,\ y+a)$ | Up by $a$ |
| Horizontal translation | $y=f(x+a)$ | $(x-a,\ y)$ | Left by $a$ (right by $a$ for $f(x-a)$) |
| Vertical stretch | $y=af(x)$ | $(x,\ ay)$ | Stretch by factor $a$ |
| Horizontal stretch | $y=f(ax)$ | $(x/a,\ y)$ | Stretch by factor $1/a$ |
| Reflection in the $x$-axis | $y=-f(x)$ | $(x,\ -y)$ | Flip vertically |
| Reflection in the $y$-axis | $y=f(-x)$ | $(-x,\ y)$ | Flip horizontally |

Rules to remember:

1. **Additions outside** translate vertically; **additions inside** translate horizontally in the opposite sense to the sign: $f(x+5)$ moves the graph **left** 5, $f(x-5)$ moves it **right** 5.
2. **Multiplications outside** stretch vertically by that factor; $y=-f(x)$ reflects in the $x$-axis.
3. **Multiplications inside** stretch horizontally by the **reciprocal** of that factor: $f(2x)$ stretches by factor $\frac12$ (it compresses); $f(\frac{x}{2})$ stretches by factor 2.
4. $f(-x)$ reflects in the $y$-axis.
5. Key points to track: turning points, $x$- and $y$-intercepts, endpoints, and **asymptotes**.

### Modulus transformations

- $y=|f(x)|$: keep the part where $f(x) \ge 0$, and reflect the part below the $x$-axis up. Points with $y<0$ become positive; the $x$-intercepts stay fixed.
- $y=f(|x|)$: keep the part for $x \ge 0$, and reflect it across the $y$-axis to form the left side. The new graph is always symmetric about the $y$-axis.

### Sketching steps

1. Identify the parent graph $y=f(x)$ and its key features.
2. Decide which transformation applies (inside or outside).
3. Apply it to the key points using the table above.
4. Mark the new asymptotes and intercepts.
5. Sketch the curve with the new features, keeping the overall shape.

Example: from $y=\sqrt{x}$ (domain $x \ge 0$, range $y \ge 0$), $y=\sqrt{x+2}-1$ moves the start point $(0,0)$ to $(-2,-1)$, so the domain is $x \ge -2$ and the range is $y \ge -1$.

Example: from $y=x^2$ (vertex $(0,0)$), $y=(x-3)^2$ moves the vertex to $(3,0)$ and the graph is $y=x^2$ translated 3 units right.

Example: from $y=\sin x$ (amplitude 1, period $360^\circ$), $y=2\sin x$ has amplitude 2 and the same period; $y=\sin(2x)$ has amplitude 1 and period $180^\circ$.

## Key terms

| Term | Meaning |
| --- | --- |
| Transformation | A movement or stretch applied to a whole graph |
| Translation | Sliding a graph without changing its shape |
| One-way stretch | Stretching in one direction only, by a scale factor |
| Reflection | Flipping a graph in a line (the $x$-axis or $y$-axis) |
| Asymptote | A line the curve approaches but never touches |
| Amplitude | Half the height between the maximum and minimum of a wave |
| Period | The length of one full cycle of a repeating graph |
| $y=f(x)+a$ | Vertical translation by $\binom{0}{a}$ |
| $y=f(x+a)$ | Horizontal translation by $\binom{-a}{0}$ (left by $a$) |
| $y=af(x)$ | Vertical stretch by factor $a$ |
| $y=f(ax)$ | Horizontal stretch by factor $1/a$ |
| Modulus $|f(x)|$ | Reflects the part of the graph below the $x$-axis up |
| $f(|x|)$ | Reflects the right-hand side of the graph in the $y$-axis |

## Worked examples

### Example 1: identify a transformed graph (2 marks)

The curve $y=f(x)$ has its highest point at $(-2, 5)$. State the coordinates of the highest point of $y=3f(x)-1$.

1. Outside changes affect $y$: $y$ becomes $3(5)-1=14$ (M1).
2. $x$ is unchanged, so the highest point is $(-2, 14)$ (A1).

### Example 2: translation direction (3 marks)

Describe fully the transformation that maps the graph of $y=f(x)$ onto $y=f(x-4)$.

1. The change is inside the bracket (B1).
2. $f(x-4)$ moves each point right by 4, since a point $(x,y)$ moves to $(x+4,y)$ (M1).
3. Answer: a translation by $\binom{4}{0}$ (A1).

### Example 3: modulus transformation (3 marks)

The curve $y=f(x)$ crosses the $x$-axis at $x=-1$, $x=2$ and $x=5$, and has a minimum at $(3,-4)$. Sketch $y=|f(x)|$ and state the coordinates of the point corresponding to the minimum.

1. Keep the curve above the $x$-axis and reflect the part below it in the $x$-axis (M1).
2. The $x$-intercepts stay at $-1, 2, 5$ (B1).
3. The minimum $(3,-4)$ becomes a maximum at $(3,4)$ on $y=|f(x)|$ (A1).

### Example 4: stretch factor (3 marks)

The graph of $y=f(x)$ passes through $(4, 2)$. Find the corresponding point on $y=f(2x)$.

1. Inside factor 2 gives a horizontal stretch by factor $\frac12$ (M1).
2. $x=4$ becomes $x=2$; $y$ is unchanged (M1).
3. Answer: $(2, 2)$ (A1).

## Exam technique and mark-scheme wording

- "Describe fully" needs three things: the **type** of transformation, the **direction** or factor, and the **vertex/point** affected. One word ("translation") is not enough.
- "State" means no working is needed; "sketch" needs the shape, the key points labelled, and any asymptotes drawn as dashed lines.
- For a translation write a column vector, e.g. $\binom{-3}{0}$ for 3 left; do not write "left 3 and up 0" alone.
- For a stretch say "stretch by factor $\frac12$ parallel to the $x$-axis" — name the axis.
- Coordinate answers must be given as pairs; a correct $y$ with the wrong $x$ scores nothing.
- If asked "explain how you know", write the rule: "the change is inside the bracket, so it affects $x$".
- Method marks usually go to showing the point mapping; accuracy to the final coordinates.

## Common examiner mistakes

1. Translating $y=f(x+3)$ to the right. Correct: it moves **left** 3.
2. Stretching $y=f(2x)$ by factor 2. Correct: it stretches by factor $\frac12$.
3. Changing $y$ when the change is inside: for $y=f(x-1)+0$, $y$ is unchanged.
4. Reflecting the wrong part for $y=|f(x)|$: reflect the part **below** the $x$-axis up.
5. Treating $f(|x|)$ and $|f(x)|$ as the same. Correct: $f(|x|)$ is symmetric about the $y$-axis; $|f(x)|$ has no negative $y$-values.
6. Leaving the asymptote in the wrong place after a translation. Correct: translate the asymptote as well.
7. Writing "stretch" without naming the axis or giving the factor.

## Self-check quiz

1. State the effect of $y=f(x)+4$ on the graph of $y=f(x)$.
2. Describe the transformation taking $y=f(x)$ to $y=f(x+6)$.
3. The point $(5,-1)$ is on $y=f(x)$. Find its image on $y=-f(x)$ and on $y=f(-x)$.
4. The graph of $y=x^2$ is transformed to $y=(x+2)^2-3$. State the coordinates of the new vertex.
5. $y=f(x)$ has a vertical asymptote $x=2$. Where is the asymptote of $y=f(x-5)$?
6. Describe fully the transformation that maps $y=\sin x$ to $y=\sin(3x)$.
7. The point $(-3, 6)$ lies on $y=f(x)$. Find the corresponding point on $y=2f(x-1)$.

```youtube
id: 6vDVgsRSUFo
title: A-Level Maths: B9-20 [Graph Transformations: Transforming Graphs via ‘Replacing’]
channel: TLMaths
```

## Self-check answers

1. Vertical translation up by 4: $\binom{0}{4}$ (1 mark).
2. Translation left by 6: $\binom{-6}{0}$ (1 mark).
3. $y=-f(x)$: $(5, 1)$ (1 mark); $y=f(-x)$: $(-5, -1)$ (1 mark).
4. $y=x^2$ translated 2 left and 3 down: vertex $(-2, -3)$ (1 mark).
5. The asymptote moves right 5: $x=7$ (1 mark).
6. A horizontal stretch by factor $\frac13$ parallel to the $x$-axis (1 mark); the period becomes $120^\circ$ (1 mark).
7. $x$ becomes $-3+1=-2$ (M1); $y$ becomes $2\times6=12$ (M1); answer $(-2, 12)$ (A1).
