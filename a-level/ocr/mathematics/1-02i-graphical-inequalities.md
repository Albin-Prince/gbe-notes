**Specification:** OCR A Level Mathematics A H240 — 1.02i Graphical inequalities (Algebra and functions).

## What you need to know

An inequality in two letters, such as $y > 2x + 1$, has infinitely many pairs $(x, y)$ that satisfy it. Each pair is a point in the plane, so the whole solution is a **region** of the graph. The edge of the region is a line or a curve called the **boundary**. This note shows how to draw the boundary, decide which side to keep, and combine several inequalities into one region.

**Analogy:** a solid boundary is a fence you may stand on; a dashed boundary is a rope you may not touch. The region is the side of the fence that passes the test.

### 1. Drawing the boundary

1. Replace the inequality sign by $=$ and draw the graph of the resulting equation. Use a straight line for a linear inequality and a curve for a quadratic or circle.
2. Use a **solid** line or curve when the inequality is $\le$ or $\ge$: points on the boundary are included.
3. Use a **dashed** line or curve when the inequality is $<$ or $>$: points on the boundary are excluded.
4. Decide which side is wanted by testing a point that is not on the boundary.
5. Label the region $R$ or shade the unwanted side; always state clearly which region you mean.

A horizontal line $y = c$ gives regions "above" ($y > c$) or "below" ($y < c$). A vertical line $x = c$ gives "to the right" ($x > c$) or "to the left" ($x < c$).

### 2. The test-point method

Pick a point that is easy to calculate and is not on the boundary, usually $(0, 0)$ if it is not on the line.

1. Substitute the point into the original inequality.
2. If the result is true, keep the side that contains the point.
3. If the result is false, keep the other side.

Example: for $y \ge 2x + 1$, the boundary $y = 2x + 1$ is solid. Test $(0, 0)$: $0 \ge 1$ is false, so the region is the side not containing the origin, that is, above the line.

Example: for $y < x^2 - 2$, the boundary is the dashed parabola. Test $(0, 0)$: $0 < -2$ is false, so the region is inside (below) the parabola, not the side containing the origin.

If the origin lies on the boundary (the line or curve passes through it), choose another point such as $(1, 0)$ or $(0, 1)$.

### 3. Curved boundaries

- **Parabola** $y = ax^2 + bx + c$: the boundary divides the plane into an "inside" bowl and an "outside" region. If $a > 0$, the parabola opens upwards.
- **Circle** $x^2 + y^2 = r^2$: the boundary is a dashed circle for $<$ or $>$ and a solid circle for $\le$ or $\ge$. The region $x^2 + y^2 \le r^2$ is the closed disc inside the circle (test the centre).
- **Shaded region questions**: if the region is shaded, read the boundary type from the drawing (solid or dashed) and read the side by testing a point strictly inside the shaded region.

### 4. Regions defined by several inequalities

When a question gives two or more inequalities, the solution is the set of points satisfying **all** of them: the overlap of their regions, called the **feasible region**.

1. Draw each boundary with the correct solid or dashed style.
2. Find the wanted side of each boundary.
3. The feasible region is where all wanted sides overlap.
4. Mark the **vertices** (corner points) of the feasible region, where boundary lines or curves cross. These are usually where the maximum or minimum of a quantity occurs in an optimisation problem.

Example: the region $x + y \le 6$, $x \ge 0$, $y \ge 0$ is the triangle with vertices $(0,0)$, $(6,0)$ and $(0,6)$. The line $x + y = 6$ is solid, the axes are solid because of $\ge$, and the region lies below the line and in the first quadrant.

### 5. Reading a region from a graph

To write the inequality that describes a given shaded region:

1. Find the equation of the boundary line (gradient and intercept, or two points).
2. Decide solid or dashed: solid means $\le$ or $\ge$, dashed means $<$ or $>$.
3. Test a point inside the shaded region to decide between $y <$ and $y >$ (or rewrite the line as $y = mx + c$).
4. If the boundary is vertical, write $x \le c$ or $x \ge c$ instead.

For a line such as $2x + 3y = 12$, rearrange to $y = 4 - \frac{2}{3}x$. If the shaded side is below the solid line, the inequality is $2x + 3y \le 12$.

### 6. Unbounded regions and notation

Some regions run off to infinity, for example $y > 2x + 1$ or $x + y \ge 4$ with no other restrictions. Draw the boundary and show the region extends to the edge of the grid. Feasible regions in linear programming (a common context) are often polygons, possibly unbounded, defined by several solid inequalities including $x \ge 0$ and $y \ge 0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Inequality in two variables | A relation such as $y > 2x + 1$ satisfied by pairs $(x, y)$ |
| Region | The set of all points satisfying an inequality, shown on a graph |
| Boundary | The line or curve where the inequality is an equality |
| Solid boundary | Boundary drawn with a solid line, used for $\le$ or $\ge$ |
| Dashed boundary | Boundary drawn with a dashed line, used for $<$ or $>$ |
| Test point | A point substituted into the inequality to choose the correct side |
| Feasible region | Overlap of the regions for several inequalities |
| Vertex | A corner point of a feasible region |
| Half-plane | One side of a straight line |
| Closed disc | Region inside or on a circle, $x^2 + y^2 \le r^2$ |
| Unbounded region | A region that extends infinitely far in some direction |

## Worked examples

### Example 1: linear inequality (3 marks)

Draw and label the region $y > 2x - 1$.

1. Boundary: the straight line $y = 2x - 1$, drawn **dashed** because the inequality is strict. It passes through $(0, -1)$ and $(1, 1)$. (B1)
2. Test $(0, 0)$: $0 > -1$ is true, so keep the side containing the origin. (M1)
3. The region is the open half-plane above and to the left of the dashed line, labelled $R$. (A1)

### Example 2: quadratic inequality (3 marks)

Draw the region $y \le x^2 - 2$.

1. Boundary: the parabola $y = x^2 - 2$, drawn **solid** because of $\le$. Its vertex is $(0, -2)$, and it passes through $(2, 2)$ and $(-2, 2)$. (B1)
2. Test $(0, 0)$: $0 \le -2$ is false, so the origin is outside the region. (M1)
3. The region is the closed bowl inside and below the parabola. (A1)

### Example 3: feasible region and vertices (4 marks)

A region is defined by $x + y \le 6$, $x \ge 0$ and $y \ge 0$. Draw the region and state its vertices.

1. Draw the solid line $x + y = 6$ through $(6, 0)$ and $(0, 6)$, and the solid axes. (B1)
2. Test $(0, 0)$ in $x + y \le 6$: $0 \le 6$ is true; with $x \ge 0$, $y \ge 0$ the region is the triangle bounded by the axes and the line. (M1)
3. Vertices where the boundaries meet: $(0, 0)$, $(6, 0)$ and $(0, 6)$. (A1, A1)

### Example 4: inequality from a graph (2 marks)

A dashed line $y = 3 - x$ has its shaded region above and to the right of the line. Write the inequality.

1. Dashed boundary means $<$ or $>$; the line passes through $(0, 3)$ and $(3, 0)$. (B1)
2. Test $(3, 2)$ inside the shaded region: $2 > 3 - 3 = 0$ is true, so the inequality is $y > 3 - x$, that is $x + y > 3$. (A1)

## Exam technique and mark-scheme wording

- "Draw the region satisfying…" needs three things for full marks: the correct boundary (shape and line style), the correct side, and a clear label or shading. Missing the dashed/solid distinction loses a mark.
- "On the diagram, shade the region that satisfies…" — shade the wanted region neatly and write the letter $R$ if a label is given in the question.
- "Write down the inequalities that define the region" — state one inequality per boundary; include non-negativity conditions only if the region touches the axes.
- "State the coordinates of the vertices" — give exact coordinates as pairs $(x, y)$; these come from solving the two boundary equations simultaneously.
- Use "test point" working to justify the side: writing "test $(0,0)$: $0 \le 6$ true" earns the reasoning mark.
- For a quadratic boundary, name the curve and its vertex; for a circle, show its centre and radius.
- Questions on maximum or minimum values link to the vertices: evaluate at each vertex and state that the optimum occurs at a corner.
- Draw on the grid given; a rough sketch without the required accuracy loses the accuracy mark.

## Common examiner mistakes

1. Using a dashed boundary for $\le$ or $\ge$. Correct: $\le$ and $\ge$ include the boundary, so draw a solid line or curve.
2. Shading the side containing the test point when the test failed. Correct: compute the test carefully; $(0,0)$ fails $y \ge 2x + 1$, so the answer is the other side.
3. Testing a point that lies on the boundary. Correct: choose a point not on the line, e.g. $(1, 1)$.
4. Drawing the wrong parabola orientation for $y = x^2 + c$ by swapping $x$ and $y$ axes. Correct: $y = x^2 - 2$ opens upwards with vertex $(0, -2)$.
5. Writing only one inequality when several define the region. Correct: list every boundary, including the axes when they form edges.
6. Reading a dashed circle as the inside including the edge. Correct: $x^2 + y^2 < r^2$ excludes the circle itself.
7. Forgetting to rearrange to make $y$ the subject before reading an inequality from a graph. Correct: $2x + 3y \le 12$ becomes $y \le 4 - \frac{2}{3}x$.
8. Giving vertices as a list of single numbers. Correct: give coordinate pairs such as $(6, 0)$.

## Self-check quiz

1. Should the boundary of $y \ge 3x - 2$ be solid or dashed? Explain.
2. Which point is a good test point for the region $y > 2x$, and why is $(0, 0)$ no use?
3. Does $(1, 2)$ lie in the region $y < x^2 + 2$? Show your check.
4. State the inequality whose region is the closed disc centre $(0,0)$ with radius $3$.
5. A region is $x + y \le 4$, $x \ge 0$, $y \ge 0$. Find its three vertices.
6. Write the inequality for the half-plane below the solid line $y = 5 - 2x$.
7. The boundary $y = x^2 + 1$ is dashed and the shaded region contains $(0, 0)$. Write the inequality.
8. Explain how you decide whether to use $\le$ or $\ge$ when the boundary is a solid line and the region is below it.

```youtube
id: 3lDUKqp9RFI
title: A-Level Maths B5-27 [Inequalities: Draw and Shade a Region]
channel: TLMaths
```

## Self-check answers

1. Solid, because the inequality includes equality ($\ge$): points on the line $y = 3x - 2$ are in the region.
2. Use $(1, 0)$ or $(1, 1)$. $(0,0)$ lies on the boundary $y = 2x$, so it cannot tell you which side is wanted.
3. Yes: $2 < 1^2 + 2 = 3$ is true, so $(1, 2)$ is in the region (it is strictly below the parabola).
4. $x^2 + y^2 \le 9$. The closed disc includes the circle.
5. $(0, 0)$, $(4, 0)$ and $(0, 4)$, where the line $x + y = 4$ meets the axes.
6. $y \le 5 - 2x$, or $2x + y \le 5$.
7. Dashed means strict; $(0, 0)$ fails $0 < 0^2 + 1$, so the region is the other side: $y > x^2 + 1$.
8. Below a line means smaller $y$-values for the same $x$, so use $\le$ when the line is solid and the region is below ($y \le mx + c$); the solid boundary supplies the "or equal to" part.
