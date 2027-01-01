**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B7.

## What you need to know

**Analogy:** Think of the Argand diagram as a field and $z$ as a person walking in it. An equation such as $\lvert z-(3+2i)\rvert=4$ does not mark one spot; it is the instruction "stay exactly 4 metres from the marker at $(3,2)$", and everyone who obeys it stands on one circle. A locus is the path made by all the points that obey one rule.

### 1. Geometric meaning of modulus and argument

A complex number $z=x+iy$ is the point $(x,y)$ on an Argand diagram. The modulus $\lvert z-w\rvert$ is the **distance** between the points $z$ and $w$: $\lvert z-w\rvert=\sqrt{(x-a)^2+(y-b)^2}$ when $w=a+bi$.

The argument $\arg(z-w)$ is the **angle** measured anticlockwise from the positive real direction to the vector from $w$ to $z$ (the line joining $w$ to $z$). The principal argument is in $(-\pi,\pi]$.

An equation or inequality in $z$ therefore describes a set of points: a curve, or a shaded region.

### 2. Circle: $\lvert z-z_0\rvert=r$

The set of points whose distance from $z_0$ is $r$ is a **circle with centre $z_0$ and radius $r$**.

- $\lvert z-(a+bi)\rvert=r$: centre $(a,b)$, radius $r$.
- $\lvert z-3\rvert=2$: centre $(3,0)$ and radius $2$, not centre $-3$: the form is $\lvert z-(\text{centre})\rvert$.
- $\lvert z\rvert=r$: centre at the origin, radius $r$.

For a circle with centre $z_0$ and radius $r$:

1. the greatest $\lvert z\rvert$ is $\lvert z_0\rvert+r$ and the least $\lvert z\rvert$ is $\lvert\lvert z_0\rvert-r\rvert$; the extreme points lie on the line through the origin and the centre;
2. the greatest and least values of $\arg z$ are found from the two tangents drawn from the origin to the circle. If $d=\lvert z_0\rvert>r$, the angle between $Oz_0$ and each tangent is $\arcsin(r/d)$, so greatest $\arg z=\arg z_0+\arcsin\frac{r}{d}$ and least $\arg z=\arg z_0-\arcsin\frac{r}{d}$.

### 3. Perpendicular bisector: $\lvert z-a\rvert=\lvert z-b\rvert$

The point $z$ is equally far from $a$ and from $b$. The set of points equidistant from two fixed points is the **perpendicular bisector** of the line segment joining $a$ and $b$, a full straight line.

Method to find its Cartesian equation:

1. Write the two fixed points as $a$ and $b$ and find the midpoint of the line segment joining them.
2. Find the gradient of the segment $ab$.
3. The bisector has gradient the negative reciprocal of that gradient (perpendicular lines multiply to $-1$).
4. Use $y-y_1=m(x-x_1)$ through the midpoint.
5. Check with a quick distance calculation at one point on the line.

### 4. Half-line: $\arg(z-z_0)=\alpha$

Let $z-z_0=re^{i\theta}$ with $\theta=\alpha$. The modulus $r>0$ is free, so the points are all $z=z_0+re^{i\alpha}$: a **half-line** starting at $z_0$ and going off at angle $\alpha$. The point $z_0$ itself is **not** on the locus, because $\arg 0$ is undefined.

Write $\arg(z-z_0)$, **not** $\arg z=\alpha$, which would be a half-line from the origin. For example, $\arg(z-2)=\frac{\pi}{3}$ is the ray from $(2,0)$ at angle $60^\circ$ to the positive real axis, with $(2,0)$ excluded.

Inequalities give sectors: $\alpha\le\arg(z-z_0)\le\beta$ is the wedge of points between the two rays from $z_0$, including the boundary rays (but still excluding $z_0$ if an inequality is strict at the vertex).

### 5. Arc of a circle: $\arg\dfrac{z-a}{z-b}=\alpha$

Since $\arg\frac{z-a}{z-b}=\arg(z-a)-\arg(z-b)$ (modulo $2\pi$), this is the angle $\alpha$ subtended by the segment $ab$ at the point $z$. By the circle theorem (the angle in a segment is constant), the locus is an **arc of a circle through $a$ and $b$**, excluding $a$ and $b$ themselves.

To sketch it:

1. Mark the points $a$ and $b$ on the Argand diagram and draw the chord $ab$.
2. Work out the circle radius $R=\frac{\lvert a-b\rvert}{2\sin\alpha}$ and place the centre on the perpendicular bisector of $ab$, on the side opposite the arc.
3. For $0<\alpha<\pi$ the arc lies on the left of the directed line from $b$ to $a$ (it is the side where the angle from $z-b$ to $z-a$ is anticlockwise); for $-\pi<\alpha<0$ the arc lies on the right.
4. Special case: $\alpha=\frac{\pi}{2}$ gives the semicircle with diameter $ab$. For example, $\arg\frac{z-1}{z+1}=\frac{\pi}{2}$ is the upper semicircle of $\lvert z\rvert=1$ with diameter from $-1$ to $1$, excluding $\pm1$.

### 6. Regions and inequalities

Replace $=$ by $\le$, $\ge$, $<$ or $>$ and the curve becomes a region. To get the sketch right:

1. Draw the boundary curve from the corresponding equation.
2. Draw it solid if the inequality allows equality ($\le,\ge$); draw it **dashed** if the inequality is strict ($<,>$).
3. Test one point not on the boundary (commonly the origin or a simple point) in the original inequality and shade the side that works, or state "shade the region inside/outside".
4. For two conditions, shade only where the shadings overlap.

Typical regions: $\lvert z-z_0\rvert\le r$ is the closed disc (circle and interior); $\lvert z-z_0\rvert>r$ is outside the circle; $\lvert z-a\rvert<\lvert z-b\rvert$ is the half-plane on the $a$ side of the perpendicular bisector; $\arg(z-z_0)>\alpha$ and $\arg(z-z_0)<\beta$ give wedges.

## Key terms

| Term | Meaning |
| --- | --- |
| Locus | The set of points on an Argand diagram that satisfy an equation or inequality in $z$. |
| Argand diagram | A diagram that plots $z=x+iy$ as the point $(x,y)$, with the real axis horizontal. |
| Modulus $\lvert z-w\rvert$ | The distance between the points $z$ and $w$. |
| Argument $\arg(z-w)$ | The anticlockwise angle from the positive real direction to the line from $w$ to $z$. |
| Circle locus | $\lvert z-z_0\rvert=r$: circle, centre $z_0$, radius $r$. |
| Perpendicular bisector | $\lvert z-a\rvert=\lvert z-b\rvert$: the full line of points equidistant from $a$ and $b$. |
| Half-line | $\arg(z-z_0)=\alpha$: the ray from $z_0$ at angle $\alpha$, with $z_0$ excluded. |
| Arc locus | $\arg\frac{z-a}{z-b}=\alpha$: arc of a circle through $a$ and $b$ (semicircle when $\alpha=\frac{\pi}{2}$). |
| Region | The set of points satisfying an inequality, shown shaded with a solid or dashed boundary. |
| Boundary | The curve where the inequality would be an equality; solid if included, dashed if not. |
| Closed disc | The region $\lvert z-z_0\rvert\le r$, boundary included. |
| Test point | A point used in the inequality to decide which side or region to shade. |

## Worked examples

### Example 1 (6 marks)
The locus of $z$ is given by $\lvert z-3\rvert=2$. Sketch the locus. Find the greatest and least values of $\lvert z\rvert$, and the greatest and least values of $\arg z$ in radians to 3 significant figures.

**Solution**
1. Rewrite as $\lvert z-(3+0i)\rvert=2$: centre $(3,0)$, radius $2$ (M1, A1). Draw a circle through $(1,0)$ and $(5,0)$.
2. Modulus: the extreme points lie on the real axis. Greatest $\lvert z\rvert=3+2=5$ at $z=5$ (M1, A1); least $\lvert z\rvert=3-2=1$ at $z=1$.
3. Argument: draw the tangent from the origin to the circle. In the right-angled triangle formed, $\sin\theta=\frac{r}{d}=\frac{2}{3}$ (M1), so $\theta=\arcsin\frac23=0.730$ rad (3 s.f.) (A1). By symmetry the greatest $\arg z=0.730$ rad and the least $\arg z=-0.730$ rad.

### Example 2 (4 marks)
Find the Cartesian equation of the locus $\lvert z-2\rvert=\lvert z-4i\rvert$ and describe the locus in words.

**Solution**
1. The fixed points are $A(2,0)$ and $B(0,4)$; the locus is the perpendicular bisector of $AB$ (B1).
2. Midpoint of $AB$: $\left(\frac{2+0}{2},\frac{0+4}{2}\right)=(1,2)$ (M1).
3. Gradient of $AB$: $\frac{4-0}{0-2}=-2$. Perpendicular gradient: $\frac12$ (M1).
4. Equation: $y-2=\frac12(x-1)$, so $2y-4=x-1$, that is
$$x-2y+3=0.$$ (A1)
5. Check at $(1,2)$: $\lvert 1+2i-2\rvert=\lvert-1+2i\rvert=\sqrt5$ and $\lvert 1+2i-4i\rvert=\lvert1-2i\rvert=\sqrt5$. Equal, so the line is correct.

### Example 3 (7 marks)
The locus of $z$ is $\arg(z-2)=\frac{\pi}{3}$.
(a) Describe the locus. (b) Find the exact point where the locus meets the circle $\lvert z\rvert=4$, giving coordinates to 3 significant figures.

**Solution**
(a) A half-line starting at the point $2$ (that is $(2,0)$), making an angle of $\frac{\pi}{3}$ with the positive real axis; the point $(2,0)$ is not included (B1, B1).
(b) 1. Parametrize the half-line: $z=2+t\left(\cos\frac{\pi}{3}+i\sin\frac{\pi}{3}\right)=\left(2+\frac t2\right)+i\frac{t\sqrt3}{2}$ with $t>0$ (M1).
2. Impose $\lvert z\rvert^2=16$: $\left(2+\frac t2\right)^2+\frac{3t^2}{4}=16$ (M1), so $4+2t+t^2=16$, that is $t^2+2t-12=0$ (A1).
3. Solve: $t=\frac{-2+\sqrt{4+48}}{2}=\frac{-2+\sqrt{52}}{2}=-1+\sqrt{13}=2.606$ (A1). The other root is negative and not on the half-line.
4. Then $z=(2+1.303)+i(2.606\times0.8660)=3.30+2.26i$ (3 s.f.) (A1). Check: $3.303^2+2.257^2=10.91+5.09=16$.

### Example 4 (3 marks)
Sketch and describe the region given by $\lvert z-1\rvert\le2$ and $0\le\arg(z-1)\le\frac{\pi}{2}$.

**Solution**
1. $\lvert z-1\rvert\le2$ is the disc, centre $(1,0)$, radius $2$, with the circle included (B1).
2. $0\le\arg(z-1)\le\frac{\pi}{2}$ is the wedge between the positive horizontal direction and the upward vertical direction starting at $(1,0)$: the first-quadrant quadrant relative to the centre (B1).
3. The overlap is a quarter-disc (a sector of angle $\frac{\pi}{2}$) of radius $2$ centred at $(1,0)$, lying above and to the right of $(1,0)$. All boundaries are solid because of the $\le$ signs; the centre $(1,0)$ is excluded because $\arg 0$ is undefined. Test point $(2,1)$: distance from $(1,0)$ is $\sqrt2\le2$ and $\arg(1+i)=\frac{\pi}{4}$ lies in the range, so the point is inside (A1).

## Exam technique and mark-scheme wording

- **Always sketch first.** For every locus question, draw axes labelled $\operatorname{Re}$ and $\operatorname{Im}$, mark the fixed points and draw the curve before doing algebra.
- **Command words.** *Describe the locus* needs words: "the circle with centre $(3,0)$ and radius $2$" — give the centre and the radius. *Sketch* needs the correct shape, the fixed points and the boundary drawn solid or dashed as appropriate. *Shade* needs a clear shading and the boundary curve labelled.
- **Method marks.** M1 is given for identifying the correct type of locus (circle, perpendicular bisector, half-line, arc) or for the correct equation. A1 is given for the correct equation or description. In "greatest/least $\lvert z\rvert$" questions, an M1 is given for using centre-to-origin distance $\pm$ radius (or for a tangent diagram); A1 for the correct value.
- **Exclusions.** Say "excluding $z_0$" for a half-line with vertex $z_0$, and "excluding $a$ and $b$" for an arc locus. An answer that includes the vertex usually loses the description mark.
- **Dashed or solid.** A strict inequality $<$ or $>$ means a dashed boundary and no boundary points; $\le$ or $\ge$ means a solid boundary included in the region.
- **Allow / do not accept.** "Do not accept 'circle' alone: the centre and radius must be identified." "Allow the half-line drawn from the shared point with a clear angle marked, even without the angle written as a fraction of $\pi$." "Do not accept shading on the wrong side of the boundary or an unshaded region."
- **Reasoning (AO2).** When asked for the connection, quote the geometric fact used: $\lvert z-w\rvert$ is a distance; $\lvert z-a\rvert=\lvert z-b\rvert$ means equidistant, hence the perpendicular bisector; the angle in a segment is constant, hence the arc. Also mention that extra points on a full line (not just the arc or half-line) would include points that fail the argument condition.

## Common examiner mistakes

1. **Wrong centre sign.** $\lvert z-3\rvert=2$ has centre $(3,0)$, not $(-3,0)$ and not the origin. Always put the locus in the form $\lvert z-z_0\rvert$.
2. **Including the vertex of a half-line.** For $\arg(z-2)=\frac{\pi}{3}$ the point $z=2$ makes $z-2=0$, which has no argument; state that it is excluded.
3. **Writing $\arg z=\alpha$ instead of $\arg(z-z_0)=\alpha$.** $\arg z=\frac{\pi}{4}$ starts at the origin; $\arg(z-2)=\frac{\pi}{4}$ starts at $(2,0)$. They are different half-lines.
4. **Giving only one ray for an arc question.** $\arg\frac{z-1}{z+1}=\frac{\pi}{2}$ is the semicircle with diameter from $-1$ to $1$, not a straight line and not the full circle.
5. **Taking the arc on the wrong side.** For $0<\alpha<\pi$ the arc lies on the left of the directed line from $b$ to $a$; check one simple point in the equation to confirm the side.
6. **Shading the wrong side of a bisector.** Use a test point: for $\lvert z-2\rvert<\lvert z-4\rvert$, test $z=3$: $\lvert3-2\rvert=1<1=\lvert3-4\rvert$ fails (it is on the boundary), so test $z=4$: $2<0$ fails, and $z=1$: $1<3$ works. The region is the side containing $2$.
7. **Forgetting the tangent circle geometry.** For greatest or least $\arg z$ on a circle, the extreme points are on the tangents from the origin, not on the nearest or furthest points of the circle. Use $\sin\theta=\frac{r}{d}$.
8. **Using degrees in a radians question.** Give $\arg$ values in radians (for example $0.730$ rad, not $41.8$ alone) unless the question works in degrees.

## Self-check quiz

1. State the centre and radius of the circle $\lvert z-1-2i\rvert=5$.
2. Find the Cartesian equation of the locus $\lvert z-3\rvert=\lvert z+1\rvert$ and name the locus.
3. Describe the locus given by $\arg(z-2)=\frac{\pi}{2}$.
4. Describe the locus given by $\arg\dfrac{z-1}{z+1}=\frac{\pi}{2}$.
5. For the circle $\lvert z-3\rvert=2$, state the greatest and least values of $\lvert z\rvert$.
6. For the circle $\lvert z-4i\rvert=3$, state the greatest and least values of $\lvert z\rvert$.
7. Describe and sketch the region $\lvert z\rvert\le2$ with $0\le\arg z\le\frac{\pi}{2}$.

```youtube
id: 1DhjdDN6FTA
title: A-Level Further Maths B7-01 Argand Diagram: Introducing Loci for Circles |z-a|=r
channel: TLMaths
```

## Self-check answers

1. $\lvert z-(1+2i)\rvert=5$: centre $(1,2)$, radius $5$ (B1, B1).
2. Fixed points are $A(3,0)$ and $B(-1,0)$. The locus is the perpendicular bisector of $AB$: the midpoint is $(1,0)$ and $AB$ is horizontal, so the bisector is the vertical line $x=1$ (M1, A1). Check: at $z=1+2i$, $\lvert1+2i-3\rvert=\lvert-2+2i\rvert=\sqrt8$ and $\lvert1+2i+1\rvert=\lvert2+2i\rvert=\sqrt8$.
3. The vertical half-line $x=2$, $y>0$, starting at $(2,0)$ and going straight up; the point $(2,0)$ is excluded (B1, B1).
4. The arc is a semicircle with diameter joining $-1$ and $1$: the upper semicircle of $\lvert z\rvert=1$ with $\operatorname{Im}z>0$, excluding the points $-1$ and $1$ (B1, B1, B1).
5. Centre $(3,0)$, radius $2$: greatest $\lvert z\rvert=3+2=5$, least $\lvert z\rvert=3-2=1$ (M1, A1, A1).
6. Centre $(0,4)$ has $\lvert z_0\rvert=4$ and radius $3$: greatest $\lvert z\rvert=4+3=7$, least $\lvert z\rvert=4-3=1$ (M1, A1, A1).
7. A quarter-disc of radius $2$ centred at the origin in the first quadrant, between the positive real axis and the positive imaginary axis; both straight boundaries and the circular arc are solid (included), and the origin is excluded because $\arg 0$ is undefined (B1, B1, B1). Test point $(1,1)$: $\lvert z\rvert=\sqrt2\le2$ and $\arg z=\frac{\pi}{4}$, which is in the range.
