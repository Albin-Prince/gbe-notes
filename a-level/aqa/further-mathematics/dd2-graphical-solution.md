**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DD2.

## What you need to know

A two-variable linear programming problem can be solved by drawing. Each constraint is a half-plane, and the overlap of all the half-planes is the **feasible region**. A **vertex** (corner) of that region is where two boundary lines meet. A theorem (the **corner point principle**) says that if the feasible region is bounded and non-empty, the best value of a linear objective is always reached at a vertex, or along a whole edge joining two vertices.

**Analogy:** Imagine a field where a fence runs round the allowed area. You want the point in the field that is "highest" in some direction, where "height" is profit. Because the ground rises evenly in one direction (the objective is linear), the highest point of the field is always on the fence, at a corner — unless the slope matches a fence edge, then the whole edge is highest.

### 1. Method: solving a linear programming problem graphically

1. **Write the boundary line** for each constraint by replacing $\le$ or $\ge$ by $=$. Find two points on it (set $x = 0$, then $y = 0$) and draw it. Use a solid line; the constraint includes the boundary.
2. **Decide which side is feasible** with a test point such as $(0,0)$. If $(0,0)$ satisfies the constraint, shade the side containing $(0,0)$; otherwise shade the other side. (In exams, mark the feasible region clearly rather than shading out everything else.)
3. **Find the vertices** of the feasible region. At each corner, solve the two boundary equations that meet there simultaneously.
4. **Evaluate the objective at every vertex.** Make a small table: vertex, $x$, $y$, value of $P$ or $C$.
5. **Choose the largest value** for a maximum or the **smallest** for a minimum, and state it with the coordinates and units.
6. **Check** the answer in the original constraints, and round or adjust if the problem requires whole numbers.

### 2. Two useful tools

**Objective line.** The contours of $P = ax + by$ are parallel lines $ax + by = k$. Slide a line with that slope across the feasible region until it just leaves the region in the direction of increasing $P$. The last point it touches is the optimal vertex. If the objective has the same slope as an edge, the line lies along that edge at the end: every point on the edge is optimal (**multiple optima**).

**Vertex table.** For two variables there are only a few corners, so making a table of $P$ at each vertex is usually faster and less error-prone than sliding a line. Use the line only when asked, or to decide which way the region is moving.

### 3. Special cases

- **Minimisation:** the same method works; pick the smallest vertex value. Find where the region is *closest* to the origin in the direction of the cost line.
- **Unbounded region:** if the region runs to infinity and the objective can keep increasing, there is no finite maximum. Say so. A minimum may still exist at a vertex.
- **Empty region:** if the constraints contradict each other, there is no feasible point and the problem has no solution.
- **Whole-number answers:** if $x, y$ must be integers and the optimal vertex is not integral, the LP answer is not the final answer. Test feasible integer points near the vertex and pick the best. Do not simply round the coordinates: rounding can break a constraint or miss a better near-by point.
- **Scales:** choose axes so the region fills most of the page, and label the axes clearly.

### 4. Shading and checking conventions

Mark schemes accept two styles: shade the feasible region, or shade out the infeasible parts and leave the region clear. Choose one style and label the feasible region with an $R$. Check these points before you leave the graph:

- Each boundary passes through the two plotted points (for example $2x + y = 60$ passes through $(0, 60)$ and $(30, 0)$).
- A test point confirms the side for every line, including the $\ge$ lines.
- Every vertex is labelled with its coordinates.
- The axes start at $0$ and the scales are written on the axes.
- The region is inside the first quadrant (because of $x, y \ge 0$).

If two lines meet at a point you have already plotted, still write the simultaneous solution: it earns the method mark.

### 5. Using the objective line properly

The objective line $P = a x + b y$ can be written $y = -\tfrac{a}{b}x + \tfrac{P}{b}$. Its gradient $-\tfrac{a}{b}$ depends only on the objective, and changing $P$ slides the line without turning it. To find the optimum, draw one convenient member, such as $ax + by = k$ for a small $k$, then slide it parallel across the region in the direction of increasing $P$. The last point of contact is the optimal vertex; if the moving line leaves along an edge, both ends of that edge are optimal.

For a minimum, slide in the direction of decreasing $C$, towards the origin.

### 6. Redundant constraints and unbounded regions

A **redundant constraint** does not touch the feasible region: every point that satisfies the other constraints already satisfies it. On a graph it can be spotted because its boundary line misses the region completely. It may still be part of a correct model (for example an unused resource in a slack constraint), so do not delete it from the formulation.

An **unbounded region** occurs when the constraints do not close the region in every direction, for example with only $x + y \ge 4$ and $x, y \ge 0$. Then a maximisation may have no maximum: check whether the objective can be made as large as you like by moving along a direction inside the region. Write "unbounded, so no finite maximum" and, if asked, note that a minimum may still exist at a vertex.

## Key terms

| Term | Meaning |
|---|---|
| Feasible region | The set of points $(x,y)$ satisfying every constraint |
| Boundary line | The line $ax + by = c$ obtained by replacing the inequality sign with $=$ |
| Half-plane | The points on one side of a boundary line that satisfy the inequality |
| Test point | A point such as $(0,0)$ used to find which side of a line is feasible |
| Vertex | A corner point where two boundary lines cross |
| Corner point principle | The best value of a linear objective on a bounded region occurs at a vertex or along an edge |
| Objective line | A line $ax + by = k$ showing all points with the same objective value |
| Multiple optima | A whole edge of the feasible region gives the same best value |
| Bounded region | A feasible region that lies inside a finite boundary all round |
| Unbounded region | A feasible region that extends to infinity in at least one direction |
| Redundant constraint | A constraint that does not change the feasible region |
| Infeasible | Having no point that satisfies all the constraints at once |
| Integer solution | An optimal answer restricted to whole-number coordinates |

## Worked examples

### Example 1: classical first example (5 marks)

Maximise $P = 3x + 2y$ subject to $x + y \le 4$, $x \le 2$, $x \ge 0$, $y \ge 0$.

Solution: The boundary lines are $x + y = 4$ and $x = 2$, together with the axes. The region is bounded by $(0,0)$, $(2,0)$, $(2,2)$ and $(0,4)$ (M1 vertices). Here $(2,2)$ comes from $x = 2$ with $x + y = 4$ (M1). Evaluate $P = 3x + 2y$ (A1): $(0,0) \to 0$; $(2,0) \to 6$; $(2,2) \to 10$; $(0,4) \to 8$. The maximum is $10$ at $(x, y) = (2, 2)$ (A1), and it is a maximum because every other vertex is smaller and the region is bounded (A1). Check: $2 + 2 = 4 \le 4$ and $2 \le 2$. (4 marks)

### Example 2: workshop profit (6 marks)

Maximise $P = 30x + 40y$ subject to $2x + y \le 60$, $x + 2y \le 48$, $x + y \ge 10$, $x, y \ge 0$.

Solution: The lines $2x + y = 60$ and $x + 2y = 48$ meet where doubling the first gives $4x + 2y = 120$; subtracting gives $3x = 72$, so $x = 24$ and $y = 12$ (M1, M1). The feasible region has vertices $(10,0)$, $(30,0)$, $(24,12)$, $(0,24)$, $(0,10)$: the line $x + y = 10$ cuts the axes inside the other two lines (M1, A1). Evaluate $P = 30x + 40y$: $(10,0) \to 300$; $(30,0) \to 900$; $(24,12) \to 720 + 480 = 1200$; $(0,24) \to 960$; $(0,10) \to 400$. The maximum profit is £1200, when $24$ chairs and $12$ tables are made (A1). Check: $2(24) + 12 = 60$ and $24 + 2(12) = 48$, both limits fully used (A1). (6 marks)

### Example 3: minimising cost (6 marks)

Minimise $C = 5x + 4y$ subject to $2x + y \ge 12$, $x + 2y \ge 12$, $x + y \le 10$, $x, y \ge 0$.

Solution: The two "$\ge$" lines meet where $2x + y = 12$ and $x + 2y = 12$, giving $x = y = 4$ (M1). The line $x + y = 10$ meets $2x + y = 12$ at $(2, 8)$ and meets $x + 2y = 12$ at $(8, 2)$ (M1). Test a point: $(0,0)$ fails $2x + y \ge 12$, so the region is the triangle with vertices $(2,8)$, $(4,4)$, $(8,2)$ (A1). Evaluate $C = 5x + 4y$ (M1): $(2,8) \to 10 + 32 = 42$; $(4,4) \to 20 + 16 = 36$; $(8,2) \to 40 + 8 = 48$. The minimum cost is $36$ at $(x, y) = (4, 4)$ (A1). Check: $2(4) + 4 = 12 \ge 12$, $4 + 2(4) = 12 \ge 12$, $4 + 4 = 8 \le 10$ (A1). (6 marks)

### Example 4: an integer problem (6 marks)

Maximise $P = 7x + 10y$ subject to $2x + 3y \le 24$, $3x + y \le 18$, $x, y \ge 0$, where $x$ and $y$ must be integers.

Solution: At the intersection, $2x + 3y = 24$ and $3x + y = 18$ give $y = 18 - 3x$, so $2x + 54 - 9x = 24$, $x = \tfrac{30}{7} \approx 4.29$ and $y = \tfrac{36}{7} \approx 5.14$ (M1). The LP optimum is $P = 30 + \tfrac{360}{7} \approx 81.4$ there (M1). This point is not integral, so test whole-number points nearby (M1). Try $(4,5)$: $8 + 15 = 23 \le 24$, $12 + 5 = 17 \le 18$, $P = 28 + 50 = 78$. Try $(3,6)$: $6 + 18 = 24 \le 24$, $9 + 6 = 15 \le 18$, $P = 21 + 60 = 81$ (A1). Try $(2,6)$: $P = 74$; check $(4,4)$: $P = 68$. The best integer solution is $P = 81$ at $(3, 6)$ (A1), which is less than the LP bound $81.4$ and cannot be exceeded by any integer point (A1). (6 marks)

## Exam technique and mark-scheme wording

- **Draw a large, labelled graph.** Axes labelled $x$ and $y$, a sensible scale, and the feasible region clearly marked. Accuracy marks for the graph are usually for correct boundaries and scaling.
- Show how you found each vertex: write the pair of equations you solved, then the coordinates. "Solving $2x + y = 60$ and $x + 2y = 48$ gives $(24, 12)$" is worth method marks even if arithmetic slips.
- Always **test the objective at all vertices** and show a table or list. This is the standard method mark.
- State the conclusion **in context with units**: "maximum profit £1200 when 24 chairs and 12 tables are made". A bare "(24, 12)" can lose the final mark.
- If the objective line is parallel to an edge, say "the maximum is the same at every point of the edge from … to …", and give both end vertices.
- With integers, write "the LP vertex is not integral, so check nearby integer points". Never just round; show the check and state that you tried neighbours.
- If the region is unbounded and the objective is unbounded above, write "no maximum exists" — do not invent one.

## Common examiner mistakes

1. Shading the wrong side of a line. Correct: test $(0,0)$ (or another point) in the original inequality and shade the side that works, or clearly mark the feasible region.
2. Missing a vertex. Correct: list every corner; with two variables there are at most as many corners as pairs of boundary lines that meet in the region.
3. Dividing one inequality only by its coefficient: solving $2x + y = 60$ with $x + 2y = 48$ wrongly, e.g. getting $(20, 10)$. Correct: solve simultaneously — here $(24, 12)$.
4. Evaluating the objective only at the vertex nearest the origin. Correct: evaluate at every vertex and compare.
5. Printing a rounded coordinate as the integer answer. Correct: round only after checking each constraint; a rounded point can be infeasible or sub-optimal.
6. Using a "$\ge$" constraint as the region below the line. Correct: for $2x + y \ge 12$, the region is above and to the right of $2x + y = 12$.
7. Computing the minimum when the question asks for a maximum. Correct: check the word "maximise" or "minimise" in the question, and pick the matching extreme.
8. Leaving the answer as "$x = 4, y = 4$" with no units or meaning. Correct: "minimum cost £36 for 4 of X and 4 of Y".

## Self-check quiz

1. What is the feasible region of a linear programming problem?
2. Maximise $P = 2x + 3y$ subject to $x + y \le 5$, $x \le 3$, $y \le 3$, $x, y \ge 0$. State the maximum and where it occurs.
3. How do you decide which side of the line $2x + y = 10$ is feasible for the constraint $2x + y \le 10$?
4. Find the intersection of $x + y = 8$ and $2x + 3y = 20$.
5. Minimise $C = 3x + 2y$ subject to $x + y \ge 4$, $x + 3y \ge 6$, $x, y \ge 0$. State the minimum and where it occurs.
6. A feasible region has vertices $(0,0)$, $(4,0)$, $(3,2)$ and $(0,3)$. Maximise $P = x + 2y$.
7. What does it mean if the objective line is parallel to an edge of the feasible region at the optimal vertex?
8. A problem asks for integers. The LP optimum is at $(2.6, 3.4)$. What should you do?

```youtube
id: RsOQzhuCyyo
title: AQA Decision 1 9.01 Linear Programming: Drawing Inequalities and the Objective Line
channel: TLMaths
```

## Self-check answers

1. The set of all points $(x, y)$ that satisfy every constraint, including non-negativity. (1 mark)
2. Vertices: $(0,0) \to 0$; $(3,0) \to 6$; $(3,2) \to 12$; $(2,3) \to 13$; $(0,3) \to 9$. Maximum $13$ at $(2, 3)$. (3 marks)
3. Test a point not on the line, e.g. $(0,0)$: $2(0) + 0 = 0 \le 10$ is true, so the side containing the origin is feasible. (1 mark)
4. From $x = 8 - y$: $2(8 - y) + 3y = 20$, so $16 + y = 20$, $y = 4$, $x = 4$. The point is $(4, 4)$. (2 marks)
5. Vertices: $(0, 4) \to 8$; $(3, 1) \to 11$; $(6, 0) \to 18$. Check $(0,4)$: $0 + 4 = 4 \ge 4$ and $0 + 12 = 12 \ge 6$, feasible. The minimum is $C = 8$ at $(0, 4)$. (3 marks)
6. Values: $(0,0) \to 0$; $(4,0) \to 4$; $(3,2) \to 3 + 4 = 7$; $(0,3) \to 6$. Maximum $7$ at $(3, 2)$. (2 marks)
7. There are multiple optima: every point on that edge gives the same best value, including both end vertices. (1 mark)
8. Test feasible integer points near $(2.6, 3.4)$ — for example $(2,3)$, $(3,3)$, $(2,4)$, $(3,4)$ — check each in the constraints, and choose the best feasible one. Do not just round. (2 marks)
