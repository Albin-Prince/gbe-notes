**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, C2.

## What you need to know

A circle is the set of all points a fixed distance (the **radius**) from a fixed point (the **centre**). Coordinate geometry describes a circle with an equation, and lets you find tangents, chords and intersections with lines using algebra together with the circle theorems you know from GCSE.

**Analogy:** a circle is like a pebble dropped in a pond: the centre is where it landed, and every ripple (the circle) is the same distance from the centre. The radius is that distance.

### 1. The equation of a circle

A circle with centre $(a,b)$ and radius $r$ has equation

$$(x-a)^2+(y-b)^2=r^2.$$

This comes from Pythagoras' theorem: a point $(x,y)$ on the circle is distance $r$ from $(a,b)$, so $(x-a)^2+(y-b)^2=r^2$. In particular, a circle centred at the origin is $x^2+y^2=r^2$.

### 2. Expanded form: completing the square

When the equation is given multiplied out, for example $x^2+y^2-6x+8y-11=0$, complete the square in $x$ and in $y$ separately:

1. Group the $x$ terms and the $y$ terms.
2. Halve the coefficient of $x$, square it, and add and subtract it: $x^2-6x=(x-3)^2-9$.
3. Do the same for $y$: $y^2+8y=(y+4)^2-16$.
4. Move the constants to the right-hand side and write the equation as $(x-a)^2+(y-b)^2=r^2$.

**Method for any circle problem:**

1. Write the equation in centre–radius form $(x-a)^2+(y-b)^2=r^2$.
2. Read off the centre $(a,b)$ and radius $r$ (take the positive square root).
3. Decide which geometry fact you need (tangent, chord, semicircle, intersection).
4. Use gradients for perpendicular lines and Pythagoras or the discriminant for distances and intersections.

### 3. Circle geometry facts you must know

- **Tangent and radius:** the tangent to a circle at a point is perpendicular to the radius drawn to that point. So (radius gradient) $\times$ (tangent gradient) $=-1$.
- **Angle in a semicircle:** the angle subtended by a diameter at any point on the circle is $90^\circ$. Put algebraically, if $AB$ is a diameter and $P$ is on the circle, then the gradients of $PA$ and $PB$ multiply to $-1$.
- **Perpendicular from the centre to a chord** bisects the chord. So the centre lies on the perpendicular bisector of any chord.
- **Circle from a diameter:** if $AB$ is a diameter, the centre is the midpoint of $AB$ and the radius is half the length $AB$.

### 4. Where a line meets a circle

Substitute the equation of the line into the equation of the circle to get a quadratic in one variable. Then use the discriminant $b^2-4ac$:

- two distinct roots: the line is a **secant** (cuts the circle at two points);
- one repeated root ($b^2-4ac=0$): the line is a **tangent**;
- no real roots ($b^2-4ac<0$): the line does not meet the circle.

### 5. Inside, on or outside a circle

For the circle with centre $(a,b)$ and radius $r$, compare the distance squared from $(a,b)$ to the point with $r^2$:

- $(x-a)^2+(y-b)^2=r^2$: on the circle;
- $(x-a)^2+(y-b)^2<r^2$: inside the circle;
- $(x-a)^2+(y-b)^2>r^2$: outside the circle.

### 6. Finding tangents from a point, or at a point

1. Find the centre.
2. Find the gradient of the radius from the centre to the point of contact.
3. The tangent gradient is the negative reciprocal.
4. Use $y-y_1=m(x-x_1)$ at the point of contact.

If the point of contact is not given, let the tangent be $y=mx+c$ and impose the discriminant condition $b^2-4ac=0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Circle | Set of points a fixed distance from a fixed point |
| Centre | The fixed point $(a,b)$ at the middle of a circle |
| Radius | Distance from the centre to any point on the circle |
| $(x-a)^2+(y-b)^2=r^2$ | Standard equation of a circle, centre $(a,b)$, radius $r$ |
| Completing the square | Rewriting $x^2+bx$ as $(x+\frac{b}{2})^2-\frac{b^2}{4}$ |
| Tangent | A line that touches the circle at exactly one point |
| Chord | A line segment joining two points on the circle |
| Secant | A line that cuts the circle at two points |
| Diameter | A chord passing through the centre; twice the radius |
| Angle in a semicircle | An angle of $90^\circ$ at a point on the circle standing on a diameter |
| Discriminant | $b^2-4ac$; zero means a tangent, negative means no intersection |

## Worked examples

### Example 1: centre and radius from expanded form (3 marks)

Find the centre and radius of the circle $x^2+y^2-6x+8y-11=0$.

**Solution:**

1. Complete the square: $x^2-6x=(x-3)^2-9$ and $y^2+8y=(y+4)^2-16$. (M1)
2. So $(x-3)^2-9+(y+4)^2-16-11=0$, giving $(x-3)^2+(y+4)^2=36$. (A1)
3. Centre $(3,-4)$, radius $\sqrt{36}=6$. (A1)

### Example 2: circle from a centre and a point (4 marks)

A circle has centre $(2,-3)$ and passes through $(5,1)$. Find its equation in the form $x^2+y^2+ax+by+c=0$.

**Solution:**

1. Radius squared is the squared distance from $(2,-3)$ to $(5,1)$: $(5-2)^2+(1+3)^2$. (M1)
2. $r^2=9+16=25$. (A1)
3. Equation: $(x-2)^2+(y+3)^2=25$. (A1)
4. Expand: $x^2-4x+4+y^2+6y+9=25$, so $x^2+y^2-4x+6y-12=0$. (A1)

Check: $(5,1)$ gives $25+1-20+6-12=0$. Correct.

### Example 3: condition for a tangent (4 marks)

The line $y=x+k$ is a tangent to the circle $x^2+y^2=10$. Find the possible values of $k$.

**Solution:**

1. Substitute $y=x+k$ into $x^2+y^2=10$: $x^2+(x+k)^2=10$, so $2x^2+2kx+k^2-10=0$. (M1)
2. Tangency means a repeated root, so the discriminant is zero. (M1)
3. Discriminant: $(2k)^2-4(2)(k^2-10)=4k^2-8k^2+80=80-4k^2=0$, so $k^2=20$. (A1)
4. $k=\pm\sqrt{20}=\pm2\sqrt5$. (A1)

Check: the distance from $(0,0)$ to $y=x+k$, written $x-y+k=0$, is $\frac{|k|}{\sqrt2}=\frac{2\sqrt5}{\sqrt2}=\sqrt{10}$, which equals the radius. Correct.

### Example 4: tangent at a point on the circle (5 marks)

Find the equation of the tangent to the circle $(x-1)^2+(y+2)^2=25$ at the point $(4,2)$, in the form $ax+by+c=0$.

**Solution:**

1. Centre is $(1,-2)$. Check the point lies on the circle: $(4-1)^2+(2+2)^2=9+16=25$. (B1)
2. Gradient of radius from $(1,-2)$ to $(4,2)$: $\frac{2-(-2)}{4-1}=\frac43$. (M1)
3. Tangent is perpendicular to the radius, so its gradient is $-\frac34$ (since $\frac43\times(-\frac34)=-1$). (M1)
4. Use $y-2=-\frac34(x-4)$. (M1)
5. Multiply by 4: $4y-8=-3x+12$, so $3x+4y-20=0$. (A1)

Check: $(4,2)$ gives $12+8-20=0$. Correct.

## Exam technique and mark-scheme wording

- If a circle equation is expanded, always complete the square before you answer anything about the centre, radius or tangents. The centre is not $(a,b)$ from the coefficients directly: for $x^2+y^2+2gx+2fy+c=0$, the centre is $(-g,-f)$.
- "Show that" questions about tangency are usually discriminant questions. State "discriminant $=0$ because the line is a tangent" or "the line meets the circle once".
- For a tangent at a known point, write the sentence "the tangent is perpendicular to the radius", then use $m_1m_2=-1$. The explanation mark often depends on that sentence.
- For a diameter $AB$, find the centre as the midpoint of $A$ and $B$, then find $r^2$ from the distance to either end point.
- "Find the coordinates of the points where" means solve the simultaneous equations and give both coordinates, not just $x$.
- When a question says "give your answer in exact form", leave surds such as $\pm2\sqrt5$; do not round.
- Check your point: substitute the point into your final equation, and check the tangent gradient against the radius gradient.

## Common examiner mistakes

1. Forgetting to square the radius: writing $(x-2)^2+(y+3)^2=5$ when the radius is $5$. Use $r^2$ on the right-hand side.
2. Reading the centre from $x^2+y^2-6x+8y-11=0$ as $(6,-8)$ or $(3,4)$. Complete the square: $x^2-6x=(x-3)^2-9$ and $y^2+8y=(y+4)^2-16$.
3. Dropping a sign when completing the square with a positive linear term: $y^2+6y=(y+3)^2-9$, not $(y-3)^2$.
4. Using the gradient of the radius itself as the tangent gradient. The tangent gradient is the negative reciprocal.
5. Treating $b^2-4ac>0$ as the tangency condition. Tangency needs $b^2-4ac=0$.
6. Finding a negative radius, or writing $r=\pm6$. The radius is positive.
7. Forgetting that a perpendicular pair of lines that includes a horizontal line has a vertical partner, where the rule $m_1m_2=-1$ cannot be used directly.
8. Mixing up $x^2+y^2=r^2$ with centre $(0,0)$ and the general form $(x-a)^2+(y-b)^2=r^2$, then forgetting to shift the centre.

## Self-check quiz

1. Write down the centre and radius of the circle $(x-2)^2+(y+5)^2=16$.
2. Find the centre and radius of $x^2+y^2+4x-2y-4=0$.
3. Show that $(6,3)$ lies on the circle with centre $(2,6)$ and radius $5$.
4. The circle $x^2+y^2=25$ has a point $(3,4)$ on it. Find the gradient of the tangent at that point.
5. Express the equation of the circle with centre $(-1,3)$ and radius $4$ in the form $x^2+y^2+ax+by+c=0$.
6. Find the equation of the tangent to $(x-2)^2+(y-1)^2=10$ at the point $(5,2)$.
7. The line $y=2x+c$ is a tangent to $x^2+y^2=20$. Find the possible values of $c$.
8. The points $A(-2,1)$ and $B(4,9)$ are the ends of a diameter of a circle. Find the centre and radius squared of the circle.

```youtube
id: G6C0lbELl2Y
title: A-Level Maths: C2-01 [Circles: Introducing the Equation of the Circle]
channel: TLMaths
```

```youtube
id: yL1SjHHp1vc
title: A-Level Maths: C2-14 [Circles: Finding Tangents & Normals]
channel: TLMaths
```

## Self-check answers

1. Centre $(2,-5)$, radius $4$. (2 marks)
2. $x^2+4x=(x+2)^2-4$ and $y^2-2y=(y-1)^2-1$, so $(x+2)^2+(y-1)^2=9$. Centre $(-2,1)$, radius $3$. (3 marks)
3. Distance squared $=(6-2)^2+(3-6)^2=16+9=25=5^2$. Correct. (2 marks)
4. Radius gradient from $(0,0)$ to $(3,4)$ is $\frac43$, so tangent gradient is $-\frac34$. (2 marks)
5. $(x+1)^2+(y-3)^2=16$, so $x^2+2x+1+y^2-6y+9=16$ and $x^2+y^2+2x-6y-6=0$. (2 marks)
6. Centre $(2,1)$; radius gradient $\frac{2-1}{5-2}=\frac13$; tangent gradient $-3$. $y-2=-3(x-5)$, so $y=-3x+17$. (3 marks)
7. Substitute: $x^2+(2x+c)^2=20$, so $5x^2+4cx+c^2-20=0$. Discriminant $16c^2-20(c^2-20)=400-4c^2=0$, so $c^2=100$ and $c=\pm10$. (3 marks)
8. Centre is midpoint $\left(\frac{-2+4}{2},\frac{1+9}{2}\right)=(1,5)$; radius squared $=(1-(-2))^2+(5-1)^2=9+16=25$. (3 marks)
