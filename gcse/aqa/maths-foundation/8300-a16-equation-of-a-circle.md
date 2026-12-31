**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** A16 Equation of a circle · **Tier:** Foundation

> **Higher tier only.** This sub-point is in the Higher tier content only. It is **not assessed on Foundation tier papers**. It is included here so the Foundation course list is complete and so you can see the tier boundary. If you are entered for Foundation tier, you do not need to learn this for your exam.

## What you need to know

AQA expects you to **recognise and use the equation of a circle with centre at the origin**, and to **find the equation of a tangent to a circle at a given point**.

### The equation of a circle centred at the origin

A circle with centre $(0, 0)$ and radius $r$ has the equation

$$x^2 + y^2 = r^2$$

Notice that the right-hand side is the **radius squared**, not the radius. So:

- $x^2 + y^2 = 25$ is a circle with centre $(0, 0)$ and radius $\sqrt{25} = 5$.
- $x^2 + y^2 = 16$ has radius 4.
- $x^2 + y^2 = 100$ has radius 10.
- $x^2 + y^2 = 8$ has radius $\sqrt{8}$, which simplifies to $2\sqrt{2}$.

If the equation is multiplied through by a number, divide first. For example, $4x^2 + 4y^2 = 36$ becomes $x^2 + y^2 = 9$, so the radius is 3.

### Why the equation works

Take any point $(x, y)$ on the circle. Draw a right-angled triangle from the point to the origin: the horizontal side has length $x$, the vertical side has length $y$, and the hypotenuse is the radius $r$. Pythagoras' theorem gives

$$x^2 + y^2 = r^2$$

This works for negative coordinates too, because the square of a negative number is positive.

### Checking whether a point lies on a circle

Substitute the coordinates into $x^2 + y^2$. If the result equals $r^2$, the point is on the circle.

For example, is $(5, 12)$ on $x^2 + y^2 = 169$? $5^2 + 12^2 = 25 + 144 = 169$. Yes, it lies on the circle. The radius is 13.

And is $(3, 4)$ on $x^2 + y^2 = 20$? $3^2 + 4^2 = 9 + 16 = 25 \ne 20$, so no.

### Finding the equation of a tangent at a point

A **tangent** to a circle is a straight line that touches the circle at exactly one point. The key fact is:

**A tangent is perpendicular to the radius at the point of contact.**

At the point $(x_1, y_1)$ on the circle:

1. Find the gradient of the radius from the origin to the point:

$$m_{\text{radius}} = \frac{y_1}{x_1}$$

2. The tangent is perpendicular to the radius, so its gradient is the **negative reciprocal**:

$$m_{\text{tangent}} = -\frac{x_1}{y_1}$$

3. Use the point and the tangent gradient to find the equation of the tangent, in the form $y = mx + c$ or $ax + by = c$.

For example, the tangent to $x^2 + y^2 = 25$ at the point $(3, 4)$:

- The radius gradient is $\frac{4}{3}$.
- The tangent gradient is $-\frac{3}{4}$ (negative reciprocal of $\frac{4}{3}$).
- Using $y = mx + c$ with $(3, 4)$: $4 = -\frac{3}{4}(3) + c \Rightarrow 4 = -\frac{9}{4} + c \Rightarrow c = \frac{25}{4}$.

So the tangent is $y = -\frac{3}{4}x + \frac{25}{4}$. Multiplying by 4 gives $4y = -3x + 25$, or $3x + 4y = 25$.

### Recognising the graph

The graph of $x^2 + y^2 = r^2$ is a circle centred at the origin, crossing the axes at $(r, 0)$, $(0, r)$, $(-r, 0)$ and $(0, -r)$. It is symmetrical about both axes and about every line through the origin.

### Perpendicular gradients

Two lines are perpendicular if the product of their gradients is $-1$. For example, gradients $2$ and $-\frac{1}{2}$, or $\frac{4}{3}$ and $-\frac{3}{4}$. To find the negative reciprocal of a fraction, turn it upside down and change its sign. This is the key step in the tangent method.

## Key terms

| Term | Meaning |
| --- | --- |
| Circle | The set of points at a fixed distance (the radius) from a fixed centre |
| Centre | The fixed middle point of a circle; here the origin $(0, 0)$ |
| Radius | The distance from the centre to any point on the circle |
| Tangent | A straight line that touches a circle at exactly one point |
| Point of contact | The point where the tangent touches the circle |
| Perpendicular | Two lines meeting at $90^\circ$; their gradients multiply to $-1$ |
| Negative reciprocal | Found by turning a fraction upside down and changing its sign |
| $x^2 + y^2 = r^2$ | The equation of a circle with centre $(0, 0)$ and radius $r$ |
| Origin | The point $(0, 0)$ |
| Pythagoras' theorem | $a^2 + b^2 = c^2$ for a right-angled triangle; used to derive the circle equation |

## Worked examples

### Worked example 1 (state centre and radius)

**Write down the centre and radius of the circle $x^2 + y^2 = 49$.**

Compare with $x^2 + y^2 = r^2$. The centre is $(0, 0)$ and $r^2 = 49$, so $r = \sqrt{49} = 7$. The radius is 7. (**B1** for the centre, **B1** for the radius.)

### Worked example 2 (exam style, point on a circle)

**The circle has equation $x^2 + y^2 = 100$. Show that the point $(6, 8)$ lies on the circle, and state its radius.**

Substitute $x = 6$ and $y = 8$:

$$6^2 + 8^2 = 36 + 64 = 100$$

This equals the right-hand side, so $(6, 8)$ lies on the circle. The radius is $\sqrt{100} = 10$. (**B1** for the substitution, **B1** for the radius.)

### Worked example 3 (exam style, equation of a tangent)

**Find the equation of the tangent to the circle $x^2 + y^2 = 100$ at the point $(6, 8)$. Give the answer in the form $ax + by = c$.**

The radius goes from $(0, 0)$ to $(6, 8)$, so

$$m_{\text{radius}} = \frac{8 - 0}{6 - 0} = \frac{8}{6} = \frac{4}{3}$$

The tangent is perpendicular to the radius, so its gradient is the negative reciprocal:

$$m_{\text{tangent}} = -\frac{3}{4}$$

Use $y = mx + c$ with the point $(6, 8)$:

$$8 = -\frac{3}{4}(6) + c \quad \Rightarrow \quad 8 = -\frac{18}{4} + c \quad \Rightarrow \quad c = \frac{50}{4} = \frac{25}{2}$$

So $y = -\frac{3}{4}x + \frac{25}{2}$. Multiplying by 4: $4y = -3x + 50$, so $3x + 4y = 50$.

Check: $3(6) + 4(8) = 18 + 32 = 50$. Correct. (**M1** for radius gradient, **M1** for perpendicular gradient, **M1** for substituting the point, **A1** for $3x + 4y = 50$.)

### Worked example 4 (exam style, find the equation from a radius)

**A circle is centred at the origin and passes through $(-5, 12)$. Write down the equation of the circle.**

The radius squared is the value of $x^2 + y^2$ at the point:

$$r^2 = (-5)^2 + 12^2 = 25 + 144 = 169$$

So the equation is $x^2 + y^2 = 169$. The radius is $\sqrt{169} = 13$. (**M1** for squaring and adding, **A1** for the equation, **B1** for the radius.)

## Exam technique and mark-scheme wording

- **"Write down the equation of the circle"**: use $x^2 + y^2 = r^2$. Remember to square the radius. A radius of 7 gives $x^2 + y^2 = 49$, not $= 7$.
- **"Write down the radius"**: give the positive square root. From $x^2 + y^2 = 64$, the radius is 8.
- **"Show that the point lies on the circle"**: substitute both coordinates and show the result equals $r^2$. Show the squares explicitly.
- **"Find the equation of the tangent"**: the mark scheme usually has three method marks — radius gradient, perpendicular (negative reciprocal) gradient, and substituting the point — then an accuracy mark for the final equation. Show every step.
- **Give the tangent in the form asked.** If the question says "in the form $ax + by = c$", rearrange; if it says "$y = mx + c$", leave it in that form. Both may be accepted on some mark schemes; the form asked is safest.
- **Use fractions rather than rounded decimals** in the tangent gradient unless the decimal is exact. A rounded value can lose the accuracy mark.
- **Check your tangent passes through the point** by substituting its coordinates into your final equation.
- **Perpendicular gradient:** flip the fraction and change the sign. The perpendicular gradient to $\frac{2}{5}$ is $-\frac{5}{2}$.
- **The equation only holds when the centre is the origin.** A circle with a different centre has a different equation; that is not required here.

## Common examiner mistakes

- **Writing $x^2 + y^2 = r$ instead of $r^2$.** A radius of 5 gives $x^2 + y^2 = 25$.
- **Giving the radius as $r^2$.** From $x^2 + y^2 = 36$ the radius is 6, not 36.
- **Using the same gradient for the radius and the tangent.** The tangent is perpendicular to the radius, so its gradient is the negative reciprocal.
- **Forgetting the minus sign in the negative reciprocal.** If the radius gradient is $\frac{4}{3}$, the tangent gradient is $-\frac{3}{4}$, not $\frac{3}{4}$.
- **Not flipping the fraction.** The perpendicular gradient to 2 is $-\frac{1}{2}$, not $-2$.
- **Not dividing a scaled equation first.** $2x^2 + 2y^2 = 50$ is $x^2 + y^2 = 25$, radius 5.
- **Arithmetic errors with negative coordinates.** $(-5)^2 = +25$, and $(-12)^2 = +144$.
- **Substituting the wrong point** or using the origin instead of the point of contact when finding the tangent.
- **Rounding the tangent gradient too early** and losing accuracy.

## Self-check quiz

1. Write down the centre and radius of $x^2 + y^2 = 81$.
2. Write down the equation of the circle with centre $(0, 0)$ and radius 12.
3. Show that $(3, 4)$ lies on $x^2 + y^2 = 25$.
4. Write down the equation of the circle with centre $(0, 0)$ that passes through $(7, 24)$.
5. The circle $x^2 + y^2 = 169$ passes through $(5, 12)$. Work out the gradient of the radius at that point.
6. Find the gradient of the tangent to the circle at $(5, 12)$.
7. Find the equation of the tangent to $x^2 + y^2 = 25$ at the point $(3, 4)$.
8. Write $4x^2 + 4y^2 = 64$ in the form $x^2 + y^2 = r^2$ and state the radius.

```youtube
id: _DOBTxLmUTM
title: Equation of a Circle - Corbettmaths
channel: corbettmaths
```

```youtube
id: NHrb8N9oAUY
title: Equation of a Tangent to a Circle - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Centre $(0, 0)$, radius $\sqrt{81} = 9$. (**B1** each)
2. $x^2 + y^2 = 144$. (**B1**)
3. $3^2 + 4^2 = 9 + 16 = 25$, which equals $r^2$, so the point lies on the circle. (**B1** for substitution and conclusion.)
4. $r^2 = 7^2 + 24^2 = 49 + 576 = 625$, so $x^2 + y^2 = 625$. The radius is 25. (**M1**, **A1**)
5. $m_{\text{radius}} = \frac{12}{5}$. (**M1**, **A1**)
6. $m_{\text{tangent}} = -\frac{5}{12}$. (**B1**)
7. Radius gradient $= \frac{4}{3}$, so tangent gradient $= -\frac{3}{4}$. $4 = -\frac{3}{4}(3) + c \Rightarrow c = \frac{25}{4}$. Tangent: $y = -\frac{3}{4}x + \frac{25}{4}$, or $3x + 4y = 25$. (**M1** for radius gradient, **M1** for negative reciprocal, **M1** for substitution, **A1** for final equation.)
8. Divide by 4: $x^2 + y^2 = 16$, so the radius is 4. (**B1**)
