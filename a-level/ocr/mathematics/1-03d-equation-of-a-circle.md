**Specification:** OCR A Level Mathematics A H240 — 1.03d Equation of a circle (Coordinate geometry in the x-y plane).

## What you need to know

A **circle** is the set of points a fixed distance (the **radius**) from a fixed point (the **centre**). Using the distance formula, a point $(x,y)$ lies on the circle with centre $(a,b)$ and radius $r$ exactly when its distance from the centre is $r$. Squaring gives the standard equation.

**Analogy:** a circle is like a rope of fixed length tied to a post in the ground. The post is the centre, the rope is the radius, and every point the rope can reach is on the circle. The equation is just Pythagoras on the horizontal and vertical steps from the post to the rope's end.

### 1. Standard equation

A circle with centre $(a,b)$ and radius $r$ has equation

$$(x-a)^2+(y-b)^2=r^2.$$

- When the centre is the origin: $x^2+y^2=r^2$.
- Check the signs: centre $(3,-4)$ gives $(x-3)^2+(y+4)^2=r^2$.
- The right-hand side is $r^2$, so the radius is $r=\sqrt{\text{right-hand side}}$ (take the positive root).

### 2. Expanded form and completing the square

Expanding the standard equation gives

$$x^2+y^2+2gx+2fy+c=0.$$

To recover the centre and radius:

1. Group the $x$ terms and the $y$ terms.
2. Complete the square in $x$ and in $y$ separately.
3. Move the constant to the right-hand side and read off the centre and radius.
4. Check that the right-hand side is positive; if it is negative there is no real circle.

Example: $x^2+y^2-4x+6y=3$ gives $(x-2)^2-4+(y+3)^2-9=3$, so $(x-2)^2+(y+3)^2=16$: centre $(2,-3)$, radius $4$.

### 3. Finding the equation from information

- **Centre and radius given:** substitute directly into the standard form.
- **Centre and one point on the circle:** the radius squared is the squared distance from the centre to the point, $r^2=(x_1-a)^2+(y_1-b)^2$.
- **Endpoints of a diameter:** the centre is the midpoint of the diameter and the radius is half the diameter.

### 4. Checking whether a point lies on a circle

1. Substitute the coordinates into the left-hand side $(x-a)^2+(y-b)^2$.
2. Compare with $r^2$: equal, the point is on the circle; less, inside; greater, outside.
3. For an expanded equation, compare the substituted value with the completed-square form.

### 5. Circles and lines

1. A line meets a circle in 0, 1 or 2 points.
2. To find them, substitute the line equation into the circle equation to get a quadratic in $x$.
3. The discriminant $\Delta$ tells you the number of intersections: $\Delta>0$ two points, $\Delta=0$ one point (a tangent), $\Delta<0$ no intersection.
4. The radius to the point of contact is **perpendicular** to the tangent there, so the tangent's gradient is the negative reciprocal of the radius gradient (see note 1.03f).

## Key terms

| Term | Meaning |
| --- | --- |
| Circle | All points a fixed distance from a fixed centre point |
| Centre | The fixed point $(a,b)$ in the middle of a circle |
| Radius | The distance from the centre to any point on the circle |
| Diameter | A chord through the centre; twice the radius |
| Standard equation | $(x-a)^2+(y-b)^2=r^2$ for centre $(a,b)$ and radius $r$ |
| Expanded form | $x^2+y^2+2gx+2fy+c=0$, with centre $(-g,-f)$ and radius $\sqrt{g^2+f^2-c}$ |
| Completing the square | The method that converts expanded form back to standard form |
| Tangent | A line that meets the circle at exactly one point, perpendicular to the radius there |
| Chord | A line segment joining two points on the circle |

## Worked examples

### Example 1: writing the equation (2 marks)

Write the equation of the circle with centre $(3,-4)$ and radius 6.

1. Use $(x-a)^2+(y-b)^2=r^2$ with $a=3$, $b=-4$, $r=6$ (M1).
2. $(x-3)^2+(y+4)^2=36$ (A1).

### Example 2: centre and radius from expanded form (4 marks)

Find the centre and radius of $x^2+y^2-4x+6y=3$.

1. Group and complete the square: $(x^2-4x)+(y^2+6y)=3$ (M1).
2. $(x-2)^2-4+(y+3)^2-9=3$ (M1).
3. $(x-2)^2+(y+3)^2=16$ (A1).
4. Centre $(2,-3)$, radius $\sqrt{16}=4$ (A1).

### Example 3: circle from centre and point (3 marks)

Find the equation of the circle with centre $(1,2)$ that passes through $(5,5)$.

1. $r^2=(5-1)^2+(5-2)^2=16+9$ (M1).
2. $r^2=25$ (A1).
3. $(x-1)^2+(y-2)^2=25$ (A1).

### Example 4: is the point on the circle? (2 marks)

Decide whether $(2,1)$ lies on the circle $x^2+y^2-4x+6y-3=0$.

1. Substitute: $4+1-8+6-3=0$ (M1).
2. The value is 0, so the point lies on the circle (A1).

### Example 5: circle from a diameter (3 marks)

$A(-1,2)$ and $B(5,10)$ are the endpoints of a diameter of a circle. Find its equation.

1. Centre is the midpoint: $\left(\frac{-1+5}{2},\frac{2+10}{2}\right)=(2,6)$ (M1).
2. $r^2=(5-2)^2+(10-6)^2=9+16=25$ (M1).
3. $(x-2)^2+(y-6)^2=25$ (A1).

## Exam technique and mark-scheme wording

- Learn both forms; the expanded form often appears in questions that ask you to "complete the square" or "find the centre and radius".
- Remember that the right-hand side of the standard equation is $r^2$, so the radius is the square root.
- "Show that the point lies on the circle" means substitute and show the equation balances exactly.
- "Show that the line is a tangent" means substitute, form the quadratic and show $\Delta=0$.
- If the completed-square form ends with a negative right-hand side, state that the equation does not represent a real circle.
- In a tangent question, use the radius–tangent perpendicular property rather than the discriminant unless the point of contact is unknown.
- Write coordinates as ordered pairs and do not confuse the centre with the negative of what appears in the bracket.

## Common examiner mistakes

1. Writing the centre as $(a,b)$ with the wrong signs: $(x-3)^2$ gives centre $+3$, $(y+4)^2$ gives centre $-4$.
2. Forgetting to square the radius: the right-hand side is $r^2$, so for radius 6 write 36, not 6.
3. Taking the wrong square root or forgetting the radius is positive: $r=\sqrt{16}=4$.
4. Errors completing the square with two variables; do $x$ and $y$ separately.
5. Treating $g$ and $f$ in $x^2+y^2+2gx+2fy+c=0$ as the centre. Correct: the centre is $(-g,-f)$.
6. Computing $r^2$ from the centre to a point with a sign slip: subtract centre coordinates from point coordinates consistently.
7. Using the diameter as the radius.
8. Assuming a line always cuts a circle twice; check the discriminant.

## Self-check quiz

1. Write the equation of the circle with centre $(2,-5)$ and radius 3.
2. Find the centre and radius of $x^2+y^2-6x+8y-11=0$.
3. Find the equation of the circle with centre $(-1,4)$ that passes through $(2,0)$.
4. Does $(3,4)$ lie on $x^2+y^2=25$?
5. $A(0,0)$ and $B(8,6)$ are the ends of a diameter. Find the circle's equation.
6. Show that the circle with centre $(2,1)$ and radius 5 passes through the points $(5,5)$ and $(-1,-2)$.
7. The equation $x^2+y^2+2x-4y+8=0$ is given. Show that it does not represent a real circle.
8. State the gradient of the tangent to the circle with centre $(1,2)$ at the point $(4,6)$.

```youtube
id: wevlcglqJDw
title: Equation of a Circle
channel: 1st Class Maths
```

## Self-check answers

1. $(x-2)^2+(y+5)^2=9$ (A1, A1).
2. $(x-3)^2-9+(y+4)^2-16-11=0$ gives $(x-3)^2+(y+4)^2=36$: centre $(3,-4)$, radius 6 (M1, A1, A1).
3. $r^2=(2+1)^2+(0-4)^2=9+16=25$, so $(x+1)^2+(y-4)^2=25$ (M1, A1, A1).
4. $3^2+4^2=25$, yes it lies on the circle (M1, A1).
5. Centre $(4,3)$, $r^2=4^2+3^2=25$: $(x-4)^2+(y-3)^2=25$ (M1, A1, A1).
6. For $(5,5)$: $(5-2)^2+(5-1)^2=9+16=25$ and for $(-1,-2)$: $(-3)^2+(-4)^2=25$; both equal $r^2$, so both points lie on the circle (M1, A1, A1).
7. $(x+1)^2-1+(y-2)^2-4+8=0$, so $(x+1)^2+(y-2)^2=-3$, which is impossible for real $x,y$ (M1, A1).
8. Radius gradient $=\frac{6-2}{4-1}=\frac43$, so tangent gradient $=-\frac34$ (M1, A1).
