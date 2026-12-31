**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A16 Equation of a circle and tangent · **Tier:** Higher

## What you need to know

A **circle** is the set of all points that are the same distance from a fixed point called the **centre**. The fixed distance is the **radius**. In this topic the circle is always centred at the **origin** $(0, 0)$.

### Where the equation comes from

Pick any point $(x, y)$ on a circle centred at the origin. Draw a right-angled triangle from the origin to the point, using a horizontal step of $x$ and a vertical step of $y$. By Pythagoras:

$$x^2 + y^2 = r^2$$

Here $r$ is the radius. This is the **equation of a circle with centre at the origin**:

$$x^2 + y^2 = r^2$$

The right-hand side is the square of the radius, **not** the radius itself. This is the most common place to lose marks.

### Reading the radius from an equation

| Equation | Radius | Because |
| --- | --- | --- |
| $x^2 + y^2 = 25$ | $5$ | $r^2 = 25$, so $r = \sqrt{25} = 5$ |
| $x^2 + y^2 = 9$ | $3$ | $r = \sqrt{9} = 3$ |
| $x^2 + y^2 = 50$ | $\sqrt{50} = 5\sqrt{2} \approx 7.07$ | $r = \sqrt{50}$ |
| $x^2 + y^2 = 1$ | $1$ | unit circle |

If the equation is not in the form $x^2 + y^2 = r^2$, rearrange it first. For example $x^2 + y^2 - 16 = 0$ becomes $x^2 + y^2 = 16$, so the radius is $4$.

### Checking whether a point lies on a circle

Substitute the coordinates into the left-hand side of the equation. If the answer equals $r^2$, the point is on the circle. If it does not, the point is not on the circle.

Example: does $(3, 4)$ lie on $x^2 + y^2 = 25$?
$$3^2 + 4^2 = 9 + 16 = 25$$
Yes, it lies on the circle. Does $(2, 4)$ lie on it? $2^2 + 4^2 = 4 + 16 = 20 \ne 25$, so no.

### Tangents to a circle

A **tangent** is a straight line that touches a circle at exactly one point. At the point of contact, the tangent is **perpendicular** to the radius. Two perpendicular lines have gradients that multiply to $-1$:

$$m_1 \times m_2 = -1$$

So if the radius has gradient $m_1$, the tangent has gradient $m_2 = -\dfrac{1}{m_1}$.

**Method for the tangent at a point $(x_1, y_1)$ on a circle centred at the origin:**

1. The radius joins $(0, 0)$ to $(x_1, y_1)$, so its gradient is $m_1 = \dfrac{y_1}{x_1}$.
2. The tangent is perpendicular, so its gradient is $m_2 = -\dfrac{x_1}{y_1}$.
3. Use the line formula $y - y_1 = m_2(x - x_1)$ to find the equation of the tangent.
4. Rearrange to the form the question asks for, for example $ax + by = c$.

**Example: find the tangent to $x^2 + y^2 = 25$ at $(3, 4)$.**

- Radius gradient: $\dfrac{4}{3}$.
- Tangent gradient: $-\dfrac{3}{4}$.
- $y - 4 = -\dfrac{3}{4}(x - 3)$
- Multiply by $4$: $4y - 16 = -3x + 9$
- Rearrange: $3x + 4y = 25$.

**Shortcut.** For a circle $x^2 + y^2 = r^2$ with tangent at $(x_1, y_1)$, the tangent is always $x_1x + y_1y = r^2$. For $(3, 4)$ on $x^2 + y^2 = 25$ this gives $3x + 4y = 25$. This is useful to check your answer, but show the gradient method to earn method marks.

### Showing a line is a tangent

A line is a tangent if it meets the circle at exactly one point. Substitute the line into the circle equation, rearrange to a quadratic and check that the discriminant $b^2 - 4ac$ equals $0$. If $b^2 - 4ac > 0$ the line is a chord (cuts the circle twice); if $b^2 - 4ac < 0$ the line misses the circle.

## Key terms

| Term | Meaning |
| --- | --- |
| Circle | The set of points at a fixed distance from a centre point |
| Centre | The fixed point in the middle of a circle; here it is $(0, 0)$ |
| Origin | The point $(0, 0)$ |
| Radius | The distance from the centre to any point on the circle |
| Equation of a circle | $x^2 + y^2 = r^2$, for a circle centred at the origin with radius $r$ |
| Tangent | A straight line that touches the circle at exactly one point |
| Point of contact | The one point where the tangent touches the circle |
| Perpendicular | Meeting at $90^\circ$; gradients multiply to $-1$ |
| Gradient | The slope of a line, $\dfrac{\text{change in } y}{\text{change in } x}$ |
| Discriminant | $b^2 - 4ac$ for the quadratic $ax^2 + bx + c = 0$; tells how many roots there are |

## Worked examples

**Worked example 1 (2 marks).** A circle has equation $x^2 + y^2 = 36$. Write down the radius of the circle.

- Compare with $x^2 + y^2 = r^2$: $r^2 = 36$ (M1).
- $r = \sqrt{36} = 6$ (A1).

**Worked example 2 (3 marks).** Does the point $(-5, 12)$ lie on the circle $x^2 + y^2 = 169$?

- Substitute: $(-5)^2 + 12^2$ (M1)
- $= 25 + 144 = 169$ (A1)
- Since this equals $169$, yes, the point lies on the circle (A1).

**Worked example 3 (4 marks).** Find the equation of the tangent to the circle $x^2 + y^2 = 25$ at the point $(-4, 3)$. Give your answer in the form $ax + by = c$.

- The radius joins $(0, 0)$ to $(-4, 3)$, so its gradient is $\dfrac{3}{-4} = -\dfrac{3}{4}$ (M1).
- The tangent is perpendicular to the radius, so its gradient is $\dfrac{4}{3}$ (M1).
- Use $y - y_1 = m(x - x_1)$ with $(-4, 3)$ and $m = \dfrac{4}{3}$:
  $$y - 3 = \tfrac{4}{3}(x + 4)$$ (M1)
- Multiply by $3$: $3y - 9 = 4x + 16$, so $4x - 3y = -25$ (A1).
- Check with the shortcut: $x_1x + y_1y = r^2$ gives $-4x + 3y = 25$, which is the same equation when multiplied by $-1$. ✓

**Worked example 4 (3 marks).** The line $y = 2x + 5$ is a tangent to a circle centred at the origin. Find the equation of the circle.

- The tangent is perpendicular to the radius at the point of contact. Its gradient is $2$, so the radius has gradient $-\dfrac{1}{2}$ (M1).
- A radius from the origin has the form $y = -\dfrac{1}{2}x$. Solve together with the tangent:
  $$-\tfrac{1}{2}x = 2x + 5$$ (M1)
- Multiply by $2$: $-x = 4x + 10$, so $-5x = 10$ and $x = -2$. Then $y = 2(-2) + 5 = 1$. The point of contact is $(-2, 1)$.
- Radius squared: $r^2 = (-2)^2 + 1^2 = 4 + 1 = 5$ (A1).
- The circle is $x^2 + y^2 = 5$.

## Exam technique and mark-scheme wording

- **"Write down the radius"** means read $r^2$ from the equation and take the square root. Do not write the square of the radius by mistake.
- **"Find the equation of the tangent"** usually carries 3 to 4 marks. Show the radius gradient, the perpendicular gradient and the substitution into the line formula. These are **M1** marks; the final rearranged equation is the **A1**.
- **"Give your answer in the form $ax + by = c$"** means rearrange and, where possible, clear fractions. Accept equivalent forms such as $3x + 4y = 25$ or $4y = 25 - 3x$ only if the question allows them.
- **"Show that"** questions need every step shown; the answer is given, so do not just state it.
- **"Explain why"** or **"Give a reason"** about tangents should say: a tangent is perpendicular to the radius at the point of contact, so the gradients multiply to $-1$.
- **"Find the equation of the circle"** from a tangent: you need the point of contact first (radius perpendicular to the tangent), then find $r^2 = x^2 + y^2$.
- **Show working.** A correct final answer with no working can still lose the method marks on a multi-mark question. Write each gradient and each substitution on its own line.
- **Units are not needed** for equations of circles and lines; the coordinates are numbers, not measurements.
- **Check** by substituting the point into your tangent equation. If the point is on the line, your answer is likely right.

## Common examiner mistakes

- **Writing the radius as the number on the right-hand side.** In $x^2 + y^2 = 25$ the radius is $5$, not $25$. Always take the square root.
- **Using the wrong sign for the tangent gradient.** If the radius gradient is $\dfrac{3}{4}$, the tangent gradient is $-\dfrac{4}{3}$, not $-\dfrac{3}{4}$ and not $\dfrac{4}{3}$.
- **Saying perpendicular gradients are equal.** They multiply to $-1$; they are negative reciprocals.
- **Forgetting to square the coordinates when checking a point.** $(-5)^2 = 25$ and $12^2 = 144$, not $-25$.
- **Mixing up the point coordinates in $y - y_1 = m(x - x_1)$.** The signs flip: for $(-4, 3)$ the bracket is $(x + 4)$.
- **Leaving fractions uncleared when the question asks for $ax + by = c$.** Multiply through to remove the denominators.
- **Using a centre other than the origin without adjusting the equation.** AQA 8300 asks for circles centred at the origin; do not invent a general formula such as $(x-a)^2 + (y-b)^2 = r^2$ unless it is asked for.
- **Assuming every line that touches the drawing is a tangent.** Prove it by substitution and the discriminant, or show the gradient is perpendicular to the radius.

## Self-check quiz

1. Write down the radius of the circle $x^2 + y^2 = 49$.
2. Does the point $(6, 8)$ lie on the circle $x^2 + y^2 = 100$?
3. Find the equation of the tangent to $x^2 + y^2 = 25$ at $(0, 5)$.
4. Find the equation of the tangent to $x^2 + y^2 = 100$ at $(6, 8)$.
5. A circle centred at the origin passes through $(7, 0)$. Write its equation.
6. The point $(1, 2)$ lies on a circle centred at the origin. Find the radius squared.
7. The radius of a circle at a point has gradient $-\dfrac{2}{3}$. What is the gradient of the tangent at that point?
8. Find the equation of the tangent to $x^2 + y^2 = 13$ at $(2, 3)$ in the form $ax + by = c$.

```youtube
id: 12NqSRpfTR4
title: Equation of a Circle - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $r^2 = 49$, so $r = 7$ (1 mark).
2. $6^2 + 8^2 = 36 + 64 = 100$, so yes, the point lies on the circle (2 marks).
3. At $(0, 5)$ the radius is vertical, so the tangent is horizontal: $y = 5$ (or $0x + 1y = 5$) (1 mark).
4. Radius gradient $= \dfrac{8}{6} = \dfrac{4}{3}$ (M1); tangent gradient $= -\dfrac{3}{4}$ (M1); $y - 8 = -\dfrac{3}{4}(x - 6)$ gives $3x + 4y = 50$ (A1). Check: $6(6) + 8(8) = 100$? Shortcut gives $6x + 8y = 100$, which simplifies to $3x + 4y = 50$. ✓
5. $r = 7$, so $x^2 + y^2 = 49$ (1 mark).
6. $r^2 = 1^2 + 2^2 = 5$ (1 mark).
7. $-\dfrac{2}{3} \times \dfrac{3}{2} = -1$, so the tangent gradient is $\dfrac{3}{2}$ (1 mark).
8. $x_1x + y_1y = r^2$ gives $2x + 3y = 13$ (2 marks). Check: at $(2, 3)$, $4 + 9 = 13$. ✓
