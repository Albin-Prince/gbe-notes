**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G11 Solve geometrical problems on coordinate axes · **Tier:** Higher

## What you need to know

A coordinate grid is like a map with two rulers: one across, called the $x$-axis, and one up, called the $y$-axis. Every point has an address $(x, y)$ that tells you how far to go across and how far up. Many geometry questions become easy once you draw the shape on this grid, because you can turn lengths into subtraction and slopes into division.

### Midpoints

The **midpoint** of a line segment is the exact point in the middle. It is the average of the two end points.

$$M=\left(\frac{x_1+x_2}{2},\ \frac{y_1+y_2}{2}\right)$$

**In plain words:** add the two $x$-coordinates and halve; add the two $y$-coordinates and halve.

Example: the midpoint of $A(2,1)$ and $B(8,5)$ is $\left(\frac{2+8}{2},\frac{1+5}{2}\right)=(5,3)$.

The midpoint works both ways. If you know one end and the midpoint, the other end is the same distance past it. A good way to see it: from $A$ to $M$ you add the vector once, so from $M$ to $B$ you add it again.

### Distance between two points

To find the length of a segment, draw a right-angled triangle underneath it and use **Pythagoras' theorem**. The horizontal side is the change in $x$ and the vertical side is the change in $y$.

$$AB=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$$

Example: the distance between $(1,2)$ and $(4,6)$ is $\sqrt{3^2+4^2}=\sqrt{9+16}=\sqrt{25}=5$.

Signs do not matter because the change is squared. This is why the order of the two points does not matter either.

### Gradients and perpendicular lines

The **gradient** of a line through two points is "change in $y$ divided by change in $x$":

$$m=\frac{y_2-y_1}{x_2-x_1}$$

A horizontal line has gradient $0$. A vertical line has a gradient that is undefined (you cannot divide by zero).

Two lines are **parallel** if they have the same gradient. Two lines are **perpendicular** if the product of their gradients is $-1$, for example gradients $2$ and $-\frac{1}{2}$. We say one gradient is the **negative reciprocal** of the other.

### Finding the equation of a line

The equation of a straight line is $y=mx+c$, where $m$ is the gradient and $c$ is the $y$-intercept (the $y$-value where the line crosses the $y$-axis).

To find the equation through two points:
1. Work out the gradient $m$ using the formula.
2. Substitute one point into $y=mx+c$ to find $c$.

**Example:** through $(2,5)$ and $(6,13)$: $m=\frac{13-5}{6-2}=\frac{8}{4}=2$. Then $5=2(2)+c$, so $c=1$ and the line is $y=2x+1$.

### Solving shape problems on the grid

Many questions give you the coordinates of corners and ask you to prove something or find a missing point. The tools are the same four ideas: midpoint, distance, gradient and perpendicular gradients.

- To show a triangle is **isosceles**, show two side lengths are equal.
- To show a triangle is **right-angled**, show two gradients are perpendicular (their product is $-1$), or show Pythagoras works with the three side lengths.
- To show a quadrilateral is a **parallelogram**, show opposite sides have equal gradients (or one pair is equal and parallel).
- To show a quadrilateral is a **rectangle**, show opposite sides are parallel and adjacent sides are perpendicular.
- To find a **missing corner** of a parallelogram, use the fact that diagonals bisect each other (they share the same midpoint).
- To find a point on a line at a given distance from another point, use the distance formula and solve.

**Remember:** if you need the length of a slanted side, think "Pythagoras". If you need to know whether two lines meet at $90^\circ$, think "gradients multiply to $-1$".

## Key terms

| Term | Meaning |
| --- | --- |
| Coordinate axes | The $x$-axis and $y$-axis that set the position of every point on a grid |
| Origin | The point $(0,0)$ where the axes cross |
| Midpoint | The point exactly halfway between two points |
| Gradient | The steepness of a line: change in $y$ divided by change in $x$ |
| Parallel | Two lines with the same gradient that never meet |
| Perpendicular | Two lines that meet at $90^\circ$. Their gradients multiply to $-1$ |
| Negative reciprocal | Flip the gradient and change its sign (for example $3 \to -\frac{1}{3}$) |
| $y$-intercept | The value of $y$ where a line crosses the $y$-axis |
| Equation of a line | $y=mx+c$, where $m$ is the gradient and $c$ is the $y$-intercept |
| Vertex | A corner point of a shape |

## Worked examples

**Worked example 1 (2 marks).** The points $A(-2,3)$ and $B(4,11)$ form a line segment. Find the midpoint of $AB$.

$$M=\left(\frac{-2+4}{2},\ \frac{3+11}{2}\right)=\left(\frac{2}{2},\frac{14}{2}\right)=(1,7)$$

- M1 for adding coordinates and dividing by 2.
- A1 for $(1,7)$.

**Worked example 2 (3 marks).** Find the length of the line segment joining $P(1,-2)$ and $Q(7,6)$.

Horizontal change: $7-1=6$. Vertical change: $6-(-2)=8$.

$$PQ=\sqrt{6^2+8^2}=\sqrt{36+64}=\sqrt{100}=10$$

- M1 for using Pythagoras with the two coordinate differences.
- M1 for squaring $6$ and $8$ correctly (or using $36+64$).
- A1 for $10$.

**Worked example 3 (3 marks).** A line passes through $A(1,4)$ and $B(5,10)$. Show that the point $C(3,7)$ is the midpoint of $AB$.

Midpoint: $\left(\frac{1+5}{2},\frac{4+10}{2}\right)=(3,7)$, which is $C$.

- M1 for averaging the $x$-coordinates.
- M1 for averaging the $y$-coordinates.
- A1 for the conclusion that this equals $C$.

**Worked example 4 (4 marks).** The points $A(1,1)$, $B(5,-1)$ and $C(3,-5)$ are the vertices of a triangle. Show that $AB$ is perpendicular to $BC$.

Gradient of $AB$: $\frac{-1-1}{5-1}=\frac{-2}{4}=-\frac{1}{2}$.

Gradient of $BC$: $\frac{-5-(-1)}{3-5}=\frac{-4}{-2}=2$.

Product: $-\frac{1}{2}\times 2=-1$.

Therefore $AB$ and $BC$ are perpendicular.

- M1 for finding the gradient of $AB$.
- M1 for finding the gradient of $BC$.
- M1 for the product $-1$ (or one gradient is the negative reciprocal of the other).
- A1 for the concluding statement with a reason.

**Worked example 5 (3 marks).** Find the equation of the straight line through $(2,7)$ and $(6,19)$.

$$m=\frac{19-7}{6-2}=\frac{12}{4}=3$$

Substitute $(2,7)$ into $y=3x+c$: $7=6+c$, so $c=1$. The line is $y=3x+1$.

- M1 for the gradient.
- M1 for substituting a point to find $c$.
- A1 for $y=3x+1$ (oe).

## Exam technique and mark-scheme wording

- **Always write the formula you are using** before you substitute. For a midpoint or a gradient, writing the formula earns the M mark even if you then slip with the arithmetic.
- **Show the coordinate differences.** Write "$x$-change $= 6$, $y$-change $= 8$" rather than jumping straight to $\sqrt{100}$. This shows the examiner your method clearly.
- **Keep signs in brackets.** For example, $6-(-2)=6+2=8$. Dropping a double negative is the most common arithmetic error on this sub-point.
- **"Show that" questions** give the answer in the question. You must show every step of the working that leads to it, not just state the answer.
- **Do not use a ruler to measure** a slanted length on a coordinate grid unless the question says to. Use Pythagoras or the distance formula.
- **For a proof**, finish with a sentence that says what you have shown and why: "Gradients are $2$ and $-\frac{1}{2}$, and $2\times -\frac{1}{2}=-1$, so the lines are perpendicular." A bare product of $-1$ may not get the reasoning mark.
- **Units:** coordinate geometry has no units unless the question gives them (for example, centimetres on a map). If units are given, write them.
- Common instruction phrases: "Work out the length", "Find the coordinates of the midpoint", "Write down the gradient", "Show that the triangle is right-angled", "Give your answer correct to 3 significant figures".

## Common examiner mistakes

1. **Forgetting the second coordinate.** Students average the $x$-values and write one number as "the midpoint". The midpoint must be a pair: $\left(\frac{x_1+x_2}{2},\frac{y_1+y_2}{2}\right)$.
2. **Subtracting in different orders.** Using $y_2-y_1$ on top but $x_1-x_2$ on the bottom gives the wrong sign for the gradient. Keep the same order on top and bottom.
3. **Dividing by the wrong number.** The midpoint divides by $2$; the gradient does not divide by $2$ at all. Mixing these up loses marks.
4. **Dropping a negative sign.** $6-(-2)$ is $8$, not $4$. Always write the subtraction with brackets.
5. **Saying two lines are perpendicular when the product is $1$.** The product must be $-1$. Parallel lines have equal gradients.
6. **Thinking perpendicular means the gradient is the negative** (for example $-2$ instead of $-\frac{1}{2}$). It is the negative *reciprocal*: flip the fraction and change the sign.
7. **Using the distance formula without squaring.** Writing $\sqrt{6+8}$ instead of $\sqrt{6^2+8^2}$ gives a wrong answer.
8. **Not stating the conclusion in a proof.** The final mark needs the words "therefore perpendicular" or "therefore the triangle is isosceles".

## Self-check quiz

1. Find the midpoint of $A(3,5)$ and $B(9,-1)$.
2. Find the length of the segment joining $(0,0)$ and $(5,12)$.
3. Find the gradient of the line through $(-1,4)$ and $(3,10)$.
4. Are the lines with gradients $4$ and $-\frac{1}{4}$ perpendicular? Explain your answer.
5. The midpoint of $AB$ is $(4,2)$ and $A$ is $(1,5)$. Find the coordinates of $B$.
6. Find the equation of the line through $(1,2)$ and $(3,10)$.
7. The points $P(2,1)$, $Q(5,5)$ and $R(2,7)$ form a triangle. Is it isosceles, right-angled, both, or neither? Explain.
8. A point $C$ has the same $x$-coordinate as $A(4,1)$ and is $5$ units from $A$. Find the possible coordinates of $C$.

```youtube
id: LqEYBytlhek
title: Midpoint of a Line - Corbettmaths
channel: corbettmaths
```

```youtube
id: x8TuICYvQWU
title: Distance Between Two Points - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $(6,2)$. Add: $\frac{3+9}{2}=6$ and $\frac{5+(-1)}{2}=2$.
2. $13$. $\sqrt{5^2+12^2}=\sqrt{25+144}=\sqrt{169}=13$.
3. $\frac{3}{2}$ (or $1.5$). $\frac{10-4}{3-(-1)}=\frac{6}{4}=\frac{3}{2}$.
4. Yes. $4 \times -\frac{1}{4}=-1$, so they are perpendicular.
5. $B=(7,-1)$. From $A$ to $M$ add $(3,-3)$; add it again: $(4+3,\ 2-3)=(7,-1)$.
6. $y=4x-2$. Gradient $\frac{10-2}{3-1}=4$; $2=4(1)+c$, so $c=-2$.
7. Neither. The sides are $PQ=\sqrt{3^2+4^2}=5$, $PR=\sqrt{0^2+6^2}=6$ and $QR=\sqrt{(-3)^2+2^2}=\sqrt{13}$, so no two are equal. $PQ^2+QR^2=25+13=38\ne PR^2=36$, so the triangle is not right-angled. The gradients $\frac{4}{3}$ and $-\frac{2}{3}$ do not multiply to $-1$ either.
8. $C(4,6)$ or $C(4,-4)$. The vertical change must be $\pm 5$, so $y=1+5=6$ or $y=1-5=-4$.
