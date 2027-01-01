**Specification:** OCR A Level Mathematics A H240 — 1.03f Tangents, intersections and circles (Coordinate geometry in the x-y plane).

## What you need to know

A line and a circle can meet in two points (a **secant**), in one point (a **tangent**), or not at all. Algebra decides which: substitute the line into the circle and look at the discriminant of the resulting quadratic. Two circles can also meet in two points, one point (they touch) or not at all.

**Analogy:** a line sliding across a circle is like a ruler moved up across a page through a coin: it cuts the coin in two places, then just grazes it once, then misses it entirely. The discriminant is the "does it cut, graze or miss?" detector.

### 1. Circles and lines: the dictionary

Circle: $(x-a)^2+(y-b)^2=r^2$. Line: $y=mx+c$ (or $x=k$ for a vertical line).

Substitute so the quadratic $Ax^2+Bx+C=0$ appears. The **discriminant** is $\Delta=B^2-4AC$:

| Discriminant | Roots | Geometry |
| --- | --- | --- |
| $\Delta>0$ | Two distinct real roots | Line is a secant: two intersection points |
| $\Delta=0$ | One repeated root | Line is a tangent (touches once) |
| $\Delta<0$ | No real roots | Line misses the circle |

### 2. Method: line meets circle (numbered)

1. Make $y$ (or $x$) the subject of the line equation.
2. Substitute into the circle equation.
3. Expand and collect into $Ax^2+Bx+C=0$.
4. Find $\Delta=B^2-4AC$: two roots, one repeated root or none.
5. If points are wanted, solve the quadratic and substitute back into the line for the matching coordinate.

### 3. Distance-and-radius check (a second way to see it)

Complete the line to $ax+by+c=0$. The perpendicular distance from the centre $(a_0,b_0)$ to the line is

$$d=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}.$$

Then $d<r$ means secant, $d=r$ means tangent, $d>r$ means misses. This is quicker for "show the line is a tangent" or "find $k$ so the line is a tangent", but the substitution and discriminant is the standard method when intersection points are needed.

### 4. Finding the tangent from a point on the circle

Use the radius–tangent fact: the radius to $T$ is perpendicular to the tangent at $T$. Find the gradient of the radius from the centre to $T$, take the negative reciprocal, then use $y-y_1=m(x-x_1)$.

### 5. Finding the tangent from an external point

1. Let the tangent touch the circle at $T(x,y)$.
2. Impose two conditions: $T$ lies on the circle, and the radius $CT$ is perpendicular to the tangent, so $\overrightarrow{CT}\cdot\overrightarrow{TP}=0$ (where $P$ is the external point) — the dot product is zero for perpendicular vectors.
3. Solve the two simultaneous equations for $T$; there may be two tangency points.
4. Write the tangent line through $P$ and each $T$.

### 6. Intersections of two circles

Expand both equations, then subtract one from the other. The $x^2$ and $y^2$ terms cancel, leaving the equation of the **common chord** (the radical axis): the straight line through the two intersection points. Substitute this line back into one circle to find the points. If the circles do not meet, the common chord is still a line but gives no real intersection points.

### 7. Tangents and equal tangents

Two circles that touch externally share one tangent at the point of contact. The centres and the touch point lie on one straight line, and the distance between the centres equals $r_1+r_2$. If they touch internally, the distance between centres is $|r_1-r_2|$.

## Key terms

| Term | Meaning |
| --- | --- |
| Secant | Line that cuts a circle at two points |
| Tangent | Line that touches a circle at exactly one point |
| Discriminant | $B^2-4AC$ of a quadratic; decides the number of roots |
| Repeated root | The single solution when $\Delta=0$ |
| Perpendicular distance | Shortest distance from a point to a line, measured along the normal |
| Normal to a circle | Radius at the point of contact, perpendicular to the tangent |
| Common chord | Line through the two intersection points of two circles |
| Radical axis | Another name for the common-chord line: the difference of the two circle equations |
| Internally tangent circles | Circles touching with one inside the other |
| Externally tangent circles | Circles touching from outside |
| Dot product | $x_1x_2+y_1y_2$; it is zero when two vectors are perpendicular |
| Point of contact | The single shared point of a tangent and circle |

## Worked examples

### Example 1: line and circle (4 marks)

Find the coordinates of the points where the line $y=x$ meets the circle $x^2+y^2=25$.

1. Substitute: $x^2+x^2=25$, so $2x^2=25$ (M1).
2. $x^2=\dfrac{25}{2}$, so $x=\pm\dfrac{5}{\sqrt2}=\pm\dfrac{5\sqrt2}{2}$ (M1).
3. $y=x$, so the points are $\left(\dfrac{5\sqrt2}{2},\dfrac{5\sqrt2}{2}\right)$ and $\left(-\dfrac{5\sqrt2}{2},-\dfrac{5\sqrt2}{2}\right)$ (A1, A1).
4. Check: each point satisfies both equations.

### Example 2: show a line is a tangent (3 marks)

Show that the line $y=2x+10$ is a tangent to the circle $x^2+y^2=20$.

1. Substitute: $x^2+(2x+10)^2=20$, so $5x^2+40x+80=0$ (M1).
2. Divide by 5: $x^2+8x+16=0$ (M1).
3. $\Delta=8^2-4(1)(16)=64-64=0$, so there is one repeated root: the line is a tangent (A1). The repeated root is $x=-4$, giving the point $(-4,2)$.

### Example 3: find k for a tangent (4 marks)

The line $y=x+k$ is a tangent to the circle $x^2+y^2=8$. Find the possible values of $k$.

1. Substitute: $x^2+(x+k)^2=8$, so $2x^2+2kx+k^2-8=0$ (M1).
2. Tangency: $\Delta=(2k)^2-4(2)(k^2-8)=0$ (M1).
3. $4k^2-8k^2+64=0$, so $4k^2=64$, $k^2=16$ (M1).
4. $k=\pm4$ (A1).
   Check with distance: centre $(0,0)$, distance to $x-y+k=0$ is $|k|/\sqrt2=\sqrt8$, so $|k|=4$ ✓.

### Example 4: two circles (4 marks)

Find the coordinates of the points where $x^2+y^2=25$ and $(x-8)^2+y^2=9$ meet.

1. Expand the second: $x^2-16x+64+y^2=9$ (M1).
2. Subtract the first ($x^2+y^2=25$): $-16x+64=9-25$ gives $x=5$ (M1).
3. Substitute in the first: $25+y^2=25$, so $y=0$ (M1).
4. The circles touch at $(5,0)$ only (the common chord degenerates to the tangent through this point) (A1).

## Exam technique and mark-scheme wording

- "Show that the line is a tangent" needs the repeated root or $\Delta=0$ shown explicitly; writing "it touches" without the discriminant earns nothing.
- When asked for "coordinates of the points of intersection", give both coordinates of every point, in exact form unless decimals are requested.
- For "find the value(s) of k", state the condition (tangent: $\Delta=0$) before solving; M1 is for forming the discriminant equation, M1 for solving it, A1 for both values with correct signs.
- If a quadratic has no real roots, say what this means geometrically: "the line does not meet the circle".
- "Hence" means use the previous result; "show that" means the answer is given and you must give the reasoning.
- Diagrams: sketch the circle and the line so that the sign of the gradient and the positions of the points are plausible.
- If a question says the line is a tangent at a named point, prefer the radius-perpendicular method from note 1.03e — it is usually faster than the discriminant.

## Common examiner mistakes

1. Forgetting that a tangent needs a repeated root, so setting $\Delta=0$ is the condition. Correct: tangency $\iff \Delta=0$.
2. Expanding $(2x+10)^2$ as $4x^2+100$ and losing the middle term. Correct: $(2x+10)^2=4x^2+40x+100$.
3. Giving only the x-coordinates of intersection points. Correct: give both coordinates.
4. Taking the negative root without reason when only one point is wanted. Correct: solve fully, then give the answers requested.
5. Using the radius gradient as the tangent gradient. Correct: take the negative reciprocal.
6. Saying "no roots" when $\Delta=0$; that is a repeated root. Correct: $\Delta=0$ gives one (repeated) root.
7. Dividing by $x$ or $y$ during substitution and losing a point (for example dividing by $x$ when $x=0$ is a solution). Correct: factorise and keep all roots.
8. For two circles, substituting without subtracting and getting a quartic. Correct: subtract the equations to get the common chord first.

## Self-check quiz

1. State the condition on the discriminant for a line to be a tangent to a circle.
2. The line $y=3x-2$ and the circle $x^2+y^2=5$: show how many times they meet.
3. Find the discriminant of $x^2+6x+9=0$ and say what this means geometrically if it came from a line–circle substitution.
4. For the line $y=2x+c$ and the circle $x^2+y^2=5$, find the values of $c$ for which the line is a tangent.
5. Show that the point $(1,2)$ lies on $x^2+y^2=5$ and find the tangent there.
6. Two circles have equations $x^2+y^2=25$ and $(x-8)^2+y^2=9$. Find the equation of their common chord.
7. State the condition on the distance $d$ from a centre to a line for the line to miss the circle.
8. The line $y=x+k$ is a tangent to $(x-2)^2+(y-1)^2=8$. Find $k$.

```youtube
id: q6SX-MHdc4M
title: The Equation of a Circle and the Equation of a Tangent
channel: Maths Genie
```

## Self-check answers

1. $\Delta=0$ (repeated root) (1 mark).
2. Substitute: $x^2+(3x-2)^2=5 \Rightarrow 10x^2-12x-1=0$; $\Delta=144+40=184>0$, so two intersections (2 marks).
3. $\Delta=6^2-4\cdot1\cdot9=0$; one repeated root, so the line would be a tangent (1 mark).
4. $x^2+(2x+c)^2=5 \Rightarrow 5x^2+4cx+c^2-5=0$; $\Delta=16c^2-20(c^2-5)=0$ gives $c^2=25$, $c=\pm5$ (2 marks).
5. $1^2+2^2=5$ ✓; radius gradient $=2$, tangent gradient $=-\frac12$, so $y-2=-\frac12(x-1)$, i.e. $x+2y=5$ (2 marks).
6. Expanding and subtracting gives $-16x+64=9-25$, so $x=5$ (1 mark).
7. $d>r$ (1 mark).
8. Distance from $(2,1)$ to $x-y+k=0$ is $\dfrac{|2-1+k|}{\sqrt2}=\sqrt8$, so $|k+1|=4$, $k=3$ or $k=-5$ (2 marks).
