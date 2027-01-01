**Specification:** OCR A Level Mathematics A H240 — 1.03b Parallel and perpendicular lines (Coordinate geometry in the x-y plane).

## What you need to know

Two lines in the plane can be **parallel** (they never meet) or **perpendicular** (they meet at a right angle). Both conditions are stated in terms of gradients. The perpendicular condition is one of the most used facts in A-level coordinate geometry, because it links lines to circles (the radius and the tangent are perpendicular).

**Analogy:** parallel lines are like two lanes of a straight road: they head in the same direction and never touch. Perpendicular lines are like a wall meeting a floor: one is the "negative reciprocal" tilt of the other.

### 1. Parallel lines

Two lines are parallel exactly when their gradients are equal:

$$m_1=m_2.$$

They are **distinct** (not the same line) if their $y$-intercepts are different. A line parallel to $y=3x+2$ has gradient 3 and equation $y=3x+c$ for any other $c$.

### 2. Perpendicular lines

Two lines are perpendicular exactly when their gradients multiply to $-1$:

$$m_1m_2=-1,\qquad \text{so the perpendicular gradient is } m_2=-\frac{1}{m_1}.$$

- The perpendicular gradient is the **negative reciprocal** of the original: flip the fraction and change the sign.
- Examples: gradient $2$ is perpendicular to $-\frac12$; gradient $\frac34$ is perpendicular to $-\frac43$; gradient $-5$ is perpendicular to $\frac15$.
- A **horizontal** line ($y=c$, gradient 0) is perpendicular to a **vertical** line ($x=k$, undefined gradient). The formula $-1/m$ does not apply to a horizontal line, so treat this case separately.
- Check: $m_1m_2=-1$, not $1$ and not $-2$.

### 3. Finding parallel and perpendicular lines

1. Find the gradient of the given line: rewrite it as $y=mx+c$ if needed.
2. For a parallel line, keep the same gradient; for a perpendicular line, take $-1/m$.
3. Use $y-y_1=m(x-x_1)$ with the given point.
4. Rearrange into the requested form and check by substitution.

### 4. Perpendicular bisector

The **perpendicular bisector** of $AB$ is the line through the midpoint of $AB$, at right angles to $AB$:

1. Find the midpoint of $A$ and $B$.
2. Find the gradient of $AB$.
3. Take the negative reciprocal for the bisector's gradient.
4. Substitute the midpoint into $y-y_1=m(x-x_1)$.

### 5. Using gradients to prove geometry

- To show a triangle is **right-angled**, show two side gradients have product $-1$.
- To show a **parallelogram**, show opposite sides are parallel (equal gradients) — but remember parallel alone also allows a trapezium unless the lengths are checked.
- To find the shortest distance from a point to a line, the line from the point meeting the given line at right angles uses the negative reciprocal gradient.

## Key terms

| Term | Meaning |
| --- | --- |
| Parallel | Lines that stay the same distance apart and never meet; equal gradients |
| Perpendicular | Lines that meet at $90^\circ$; gradients multiply to $-1$ |
| Negative reciprocal | The value $-1/m$, the gradient of a line perpendicular to one with gradient $m$ |
| Perpendicular bisector | The line through the midpoint of a segment at right angles to it |
| Horizontal line | A line $y=c$ with gradient 0 |
| Vertical line | A line $x=k$ with undefined gradient |
| Distinct lines | Different lines with the same gradient, so different intercepts |
| Product of gradients | $m_1m_2$, equal to $-1$ for perpendicular lines |

## Worked examples

### Example 1: perpendicular line in general form (4 marks)

Find the equation of the line through $(2,-1)$ perpendicular to $3x+4y=5$, giving it in the form $ax+by+c=0$.

1. Rewrite the given line: $y=-\frac34x+\frac54$, so its gradient is $-\frac34$ (M1).
2. Perpendicular gradient: $-\dfrac{1}{-3/4}=\dfrac43$ (M1).
3. $y+1=\dfrac43(x-2)$ (M1).
4. $3y+3=4x-8$, so $4x-3y-11=0$ (A1).

### Example 2: showing a right angle (3 marks)

The points are $P(1,1)$, $Q(5,3)$ and $R(3,7)$. Show that angle $PQR=90^\circ$.

1. Gradient $PQ=\dfrac{3-1}{5-1}=\dfrac12$ (M1).
2. Gradient $QR=\dfrac{7-3}{3-5}=\dfrac{4}{-2}=-2$ (M1).
3. $\frac12\times(-2)=-1$, so $PQ$ is perpendicular to $QR$ and angle $PQR=90^\circ$ (A1).

### Example 3: parallel line (2 marks)

Find the equation of the line through $(0,7)$ parallel to $2y-5x=6$, in the form $ax+by+c=0$.

1. $2y=5x+6$, so $y=\frac52x+3$: gradient $\frac52$ (M1).
2. Parallel line through $(0,7)$: $y=\frac52x+7$, so $5x-2y+14=0$ (A1).

### Example 4: perpendicular bisector (4 marks)

Find the equation of the perpendicular bisector of $A(1,2)$ and $B(5,8)$.

1. Midpoint $=\left(\frac{1+5}{2},\frac{2+8}{2}\right)=(3,5)$ (M1).
2. Gradient $AB=\dfrac{8-2}{5-1}=\dfrac{6}{4}=\dfrac32$, so the bisector has gradient $-\dfrac23$ (M1).
3. $y-5=-\dfrac23(x-3)$ (M1).
4. $3y-15=-2x+6$, so $2x+3y-21=0$ (A1).

## Exam technique and mark-scheme wording

- "Perpendicular" always means use the negative reciprocal; "parallel" means the same gradient.
- If asked for $ax+by+c=0$, clear fractions before giving the final answer.
- To "show that an angle is a right angle", compute both gradients, show the product is $-1$, and state the conclusion.
- For a perpendicular bisector, both the midpoint and the negative reciprocal gradient must be seen for the method marks.
- Check the answer by substituting the given point; a wrong sign in the negative reciprocal is easily caught this way.
- Do not use the perpendicular condition on a vertical or horizontal line without comment: $m_1m_2=-1$ needs both gradients to be finite.

## Common examiner mistakes

1. Using $m_1m_2=1$ instead of $-1$ for perpendicular lines.
2. Taking the reciprocal without changing the sign, or the negative without taking the reciprocal: gradient 2 is perpendicular to $-\frac12$.
3. Changing the gradient when the question says "parallel".
4. Signs in $y-y_1=m(x-x_1)$: for a point with negative coordinates, substitute carefully.
5. Forgetting the midpoint step in a perpendicular bisector question.
6. Treating a vertical line with the $-1/m$ formula. Correct: the perpendicular to $x=k$ is a horizontal line $y=c$.
7. Claiming two lines are parallel when they are the same line (same gradient and same intercept).
8. Not checking the final equation in the requested form.

## Self-check quiz

1. State the gradient of any line parallel to $y=-4x+7$.
2. Find the gradient of a line perpendicular to one with gradient $\frac35$.
3. Find the equation of the line through $(1,4)$ perpendicular to $y=2x+5$.
4. Find the equation of the line through $(-2,1)$ parallel to $3x-y=4$.
5. Show that the points $A(0,0)$, $B(2,4)$ and $C(6,2)$ form a right angle at $B$.
6. Find the perpendicular bisector of the segment joining $(2,2)$ and $(6,10)$.
7. The line $L$ is perpendicular to $2x+3y=6$ and passes through $(4,-1)$. Find its equation in the form $ax+by+c=0$.
8. Explain why the condition $m_1m_2=-1$ cannot be used when one line is vertical.

```youtube
id: WKFovATgmMg
title: A-Level Maths: C1-11 [Coordinate Geometry: Parallel and Perpendicular Lines]
channel: TLMaths
```

## Self-check answers

1. $-4$ (A1).
2. $-\frac53$ (A1).
3. Perpendicular gradient $-\frac12$: $y-4=-\frac12(x-1)$, so $y=-\frac12x+\frac92$ or $x+2y-9=0$ (M1, A1, A1).
4. $3x-y=4$ gives $y=3x-4$, gradient 3: $y-1=3(x+2)$, so $y=3x+7$ (M1, A1).
5. Gradient $AB=\frac{4-0}{2-0}=2$; gradient $BC=\frac{2-4}{6-2}=\frac{-2}{4}=-\frac12$; product $=2\times\left(-\frac12\right)=-1$, so $AB$ is perpendicular to $BC$ and angle $ABC=90^\circ$ (M1, A1, A1).
6. Midpoint $(4,6)$; gradient $AB=\frac{10-2}{6-2}=2$; bisector gradient $-\frac12$; $y-6=-\frac12(x-4)$, so $x+2y-16=0$ (M1, M1, A1, A1).
7. $2x+3y=6$ gives gradient $-\frac23$, perpendicular gradient $\frac32$: $y+1=\frac32(x-4)$, so $3x-2y-14=0$ (M1, M1, A1).
8. Because a vertical line's gradient is undefined (division by zero), so neither $-1/m$ nor $m_1m_2=-1$ involves real numbers; a vertical line is perpendicular to a horizontal line (A1).
