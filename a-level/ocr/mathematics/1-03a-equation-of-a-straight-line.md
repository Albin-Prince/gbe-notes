**Specification:** OCR A Level Mathematics A H240 — 1.03a Equation of a straight line (Coordinate geometry in the x-y plane).

## What you need to know

Coordinate geometry describes curves and lines using algebra. A **straight line** is fully fixed by its **gradient** (how steep it is) and one point on it. The gradient of the line through $(x_1,y_1)$ and $(x_2,y_2)$ is

$$m=\frac{y_2-y_1}{x_2-x_1},$$

the change in $y$ divided by the change in $x$. Coordinate geometry uses three standard forms of the equation of a line, plus two simple formulas for the midpoint and distance between two points.

**Analogy:** a straight line is like a train track on a map: the gradient tells you the slope of the track, and one point pins down which track it is. Two points are enough to lay the track; a third point lets you check it lies on the same track.

### 1. Gradient

1. Pick two points $(x_1,y_1)$ and $(x_2,y_2)$ on the line. The order you label them does not matter as long as you subtract in the same order.
2. Compute $m=\dfrac{y_2-y_1}{x_2-x_1}$.
3. Increasing $x$ to the right: $m>0$ rises, $m<0$ falls, $m=0$ is horizontal. A **vertical line** has undefined gradient and equation $x=k$.

### 2. Forms of the equation of a straight line

- **Gradient-intercept form:** $y=mx+c$, where $m$ is the gradient and $c$ is the $y$-intercept.
- **Point-gradient form:** $y-y_1=m(x-x_1)$, used when you know the gradient and a point.
- **General form:** $ax+by+c=0$, with integer coefficients, usually written in its simplest form.

The same line can be written in all three forms. Rearranging does not change the line.

### 3. Finding the equation from two points

1. Work out the gradient $m$ from the two points.
2. Substitute $m$ and one point into $y-y_1=m(x-x_1)$.
3. Expand and collect to get the form asked for ($y=mx+c$ or $ax+by+c=0$).
4. Check with the other point.

Example: the line through $(1,2)$ and $(3,8)$ has $m=\frac{8-2}{3-1}=3$, so $y-2=3(x-1)$, giving $y=3x-1$.

### 4. Midpoint and distance

For points $A(x_1,y_1)$ and $B(x_2,y_2)$:

- **Midpoint:** $M=\left(\dfrac{x_1+x_2}{2},\ \dfrac{y_1+y_2}{2}\right)$, the average of the coordinates.
- **Distance:** $AB=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$, from Pythagoras.

### 5. Intersection of two lines

1. Write both equations in the form $y=mx+c$ (or use substitution/elimination).
2. Solve the pair of simultaneous equations to find $x$.
3. Substitute back to find $y$, and state the point of intersection.
4. Check the point satisfies both equations.

If the gradients are equal and the constants differ, the lines are parallel and do not meet.

## Key terms

| Term | Meaning |
| --- | --- |
| Gradient | The steepness of a line, $\frac{\text{change in }y}{\text{change in }x}$ |
| $y$-intercept | The value of $y$ where the line crosses the $y$-axis ($x=0$) |
| Gradient-intercept form | $y=mx+c$, with gradient $m$ and $y$-intercept $c$ |
| Point-gradient form | $y-y_1=m(x-x_1)$, for a line through $(x_1,y_1)$ with gradient $m$ |
| General form | $ax+by+c=0$ with integer coefficients |
| Midpoint | The point halfway between two points: the average of their coordinates |
| Distance formula | $\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$, from Pythagoras |
| Vertical line | A line of the form $x=k$, whose gradient is undefined |
| Intersection | The point common to two lines, found by solving their equations together |

## Worked examples

### Example 1: equation through two points (3 marks)

Find the equation of the line through $(1,2)$ and $(3,8)$ in the form $y=mx+c$.

1. $m=\dfrac{8-2}{3-1}=\dfrac{6}{2}=3$ (M1).
2. $y-2=3(x-1)$ (M1).
3. $y=3x-1$ (A1).

### Example 2: general form through two points (4 marks)

Find the equation of the line through $(-2,5)$ and $(4,-1)$ in the form $ax+by+c=0$.

1. $m=\dfrac{-1-5}{4-(-2)}=\dfrac{-6}{6}=-1$ (M1).
2. $y-5=-1(x+2)$ (M1).
3. $y-5=-x-2$, so $x+y-3=0$ (A1).
4. Check with $(4,-1)$: $4-1-3=0$ (A1).

### Example 3: midpoint and distance (3 marks)

Find the midpoint and the distance between $A(1,2)$ and $B(5,8)$.

1. Midpoint $=\left(\frac{1+5}{2},\frac{2+8}{2}\right)=(3,5)$ (M1, A1).
2. $AB=\sqrt{(5-1)^2+(8-2)^2}=\sqrt{16+36}=\sqrt{52}=2\sqrt{13}$ (M1, A1).

### Example 4: intersection of two lines (3 marks)

Find the point of intersection of $y=2x+1$ and $x+y=7$.

1. Substitute: $x+(2x+1)=7$, so $3x=6$ and $x=2$ (M1).
2. $y=2(2)+1=5$ (A1).
3. Intersection: $(2,5)$; check $2+5=7$ (A1).

## Exam technique and mark-scheme wording

- If the question asks for $ax+by+c=0$, clear fractions and make coefficients integers; if it asks for $y=mx+c$, make $y$ the subject.
- "Show that the point lies on the line" means substitute the coordinates and show the equation balances.
- Leave surds in exact form for distances unless told to round.
- Drawing a quick sketch helps you check the sign of the gradient and the intersection.
- If $x_1=x_2$ (vertical line), do not divide by zero: write down $x=k$ directly.
- The method mark for a line through two points goes to the gradient calculation; show it explicitly.

## Common examiner mistakes

1. Subtracting coordinates in opposite orders: $m=\frac{y_1-y_2}{x_2-x_1}$ gives the wrong sign. Correct: subtract in the same order top and bottom.
2. Sign slip in $y-y_1=m(x-x_1)$: for the point $(2,-1)$ it is $y+1$, not $y-1$.
3. Writing the $y$-intercept as $c$ in $y-y_1=m(x-x_1)$ and expanding wrongly; better to expand carefully and tidy.
4. Confusing the gradient and the $y$-intercept in $y=mx+c$.
5. Forgetting the midpoint is the average, not the difference, of the coordinates.
6. Leaving $x^2+y^2$ style errors in the distance formula: the distance formula comes from $(x_2-x_1)^2+(y_2-y_1)^2$, not $x^2+y^2$.
7. Dividing by zero for a vertical line. Correct: vertical lines have equation $x=k$ and no finite gradient.
8. Finding only $x$ at the intersection and forgetting the $y$-coordinate.

## Self-check quiz

1. Find the gradient of the line joining $(-1,4)$ and $(3,-4)$.
2. Find the equation of the line through $(2,-3)$ with gradient $\frac12$, in the form $y=mx+c$.
3. Find the equation of the line through $(0,3)$ and $(4,11)$.
4. Find the midpoint of $A(-2,5)$ and $B(6,-1)$.
5. Find the distance between $A(1,1)$ and $B(5,4)$ in exact form.
6. Find the intersection of $y=3x-2$ and $y=x+4$.
7. Show that $(3,4)$ lies on the line $2x+y=10$.
8. A vertical line passes through $(4,-2)$. Write its equation and explain why its gradient is undefined.

```youtube
id: DkHrJXCDB8o
title: A-Level Maths: C1-10 [Coordinate Geometry: Finding the Equation of a Line in the form ax+by+c=0]
channel: TLMaths
```

## Self-check answers

1. $m=\frac{-4-4}{3-(-1)}=\frac{-8}{4}=-2$ (M1, A1).
2. $y+3=\frac12(x-2)$, so $y=\frac12x-4$ (M1, A1).
3. $m=\frac{11-3}{4-0}=2$; $y=2x+3$ (M1, A1).
4. $\left(\frac{-2+6}{2},\frac{5-1}{2}\right)=(2,2)$ (A1).
5. $\sqrt{4^2+3^2}=\sqrt{25}=5$ (M1, A1).
6. $3x-2=x+4$, so $x=3$ and $y=7$: $(3,7)$ (M1, A1, A1).
7. $2(3)+4=10$ (A1).
8. $x=4$. The gradient would need division by $x_2-x_1=0$, which is undefined (A1, A1).
