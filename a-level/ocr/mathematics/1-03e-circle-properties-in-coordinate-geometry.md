**Specification:** OCR A Level Mathematics A H240 — 1.03e Circle properties in coordinate geometry (Coordinate geometry in the x-y plane).

## What you need to know

A circle is the set of points a fixed distance (the **radius**) from a fixed point (the **centre**). Note 1.03d gave the equation (x-a)^2+(y-b)^2=r^2. This note uses circle geometry — the angle, chord and tangent rules you meet in geometry — to solve coordinate problems.

**Analogy:** circle theorems are like clues from a compass: the centre, a chord and a tangent each leave a "right-angle footprint", and once you spot that footprint you know exactly where to put your ruler.

### 1. Geometric language in coordinates

- **Chord**: a straight line segment joining two points on the circle.
- **Diameter**: a chord that passes through the centre; it is the longest chord, length 2r.
- **Tangent**: a straight line that touches the circle at exactly one point, the **point of contact**.
- **Perpendicular**: at right angles (gradients multiply to -1 for non-vertical lines).

### 2. The three circle facts used in coordinate geometry

1. **Angle in a semicircle is a right angle.** If AB is a diameter and P is on the circle, angle APB = 90°. So the diameter subtends a right angle at every other point of the circle.
2. **Perpendicular from the centre to a chord bisects the chord.** If M is the foot of the perpendicular from the centre C to chord PQ, then PM = MQ and CM is perpendicular to PQ. So the midpoint M of a chord and the centre C lie on a line at right angles to the chord.
3. **Radius is perpendicular to the tangent at the point of contact.** The radius drawn to T is at right angles to the tangent line at T. Equivalently, the tangent at T is the line through T with gradient the negative reciprocal of the radius gradient.

Two useful consequences: equal-length chords are the same distance from the centre, and the perpendicular bisector of any chord passes through the centre (so two chords give the centre as the intersection of their perpendicular bisectors).

### 3. Gradients and distances you need

- Gradient between $(x_1,y_1)$ and $(x_2,y_2)$: $m=\dfrac{y_2-y_1}{x_2-x_1}$.
- Perpendicular gradients: $m_1m_2=-1$, so $m_2=-\dfrac{1}{m_1}$, provided $m_1\ne 0$.
- Distance: $d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}$.
- Midpoint: $\left(\dfrac{x_1+x_2}{2},\dfrac{y_1+y_2}{2}\right)$.

### 4. Method: finding a tangent at a given point (numbered)

1. Check the point lies on the circle by substituting its coordinates.
2. Find the centre from the circle equation.
3. Find the gradient of the radius from the centre to the point.
4. Take the negative reciprocal to get the tangent gradient $m_T$.
5. Use $y-y_1=m_T(x-x_1)$ and simplify to the requested form.

### 5. Method: using a chord with the centre (numbered)

1. Find the midpoint M of the chord.
2. The line CM is perpendicular to the chord, so its gradient is the negative reciprocal of the chord's gradient.
3. The distance CM squared plus half the chord squared equals $r^2$ (Pythagoras on triangle CMP, where P is an end of the chord).
4. This gives the radius, or the centre, or an unknown endpoint.

### 6. Method: circle with a diameter (numbered)

1. Given diameter endpoints A and B, the centre is the midpoint of AB.
2. The radius is half the distance AB, or the distance from the centre to A.
3. For a point P on the circle, angle APB = 90°, so AP is perpendicular to BP: use this to find an unknown point, or to prove a given point is on the circle with AB as diameter.

## Key terms

| Term | Meaning |
| --- | --- |
| Chord | Segment joining two points on the circle |
| Diameter | Chord through the centre; length 2r |
| Tangent | Line touching the circle at one point only |
| Point of contact | The single point where a tangent touches the circle |
| Normal to a circle | The line through the point of contact and the centre (the radius) |
| Perpendicular bisector | Line at right angles to a segment through its midpoint |
| Angle in a semicircle | Angle subtended by a diameter at the circumference; it is 90° |
| Perpendicular from centre to chord | Bisects the chord |
| Gradient | Slope of a line, change in y divided by change in x |
| Negative reciprocal | -1 divided by the gradient; gives the perpendicular gradient |
| Midpoint | Point halfway between two points |
| Circumcircle | Circle through all three vertices of a triangle; its centre is the circumcentre |

## Worked examples

### Example 1: tangent at a point (4 marks)

The circle has equation $(x-2)^2+y^2=25$. Find the equation of the tangent at the point $T(5,4)$.

1. Centre is $(2,0)$ and the radius is 5; check $T$: $(5-2)^2+4^2=9+16=25$ ✓ (1 mark).
2. Radius gradient $=\dfrac{4-0}{5-2}=\dfrac{4}{3}$ (M1).
3. Tangent gradient $=-\dfrac{3}{4}$ (M1, negative reciprocal).
4. $y-4=-\dfrac{3}{4}(x-5)$ gives $3x+4y=31$ (A1).

### Example 2: chord bisected by the centre (4 marks)

A circle has centre $C(3,-1)$. The chord $AB$ has endpoints $A(3,6)$ and $B(7,-3)$. Find the radius of the circle.

1. Midpoint of $AB$: $M=\left(\dfrac{3+7}{2},\dfrac{6-3}{2}\right)=(5,1.5)$ (M1).
2. Distance $CM=\sqrt{(5-3)^2+(1.5+1)^2}=\sqrt{4+6.25}=\sqrt{10.25}$ (M1).
3. Half chord $AM=\sqrt{(5-3)^2+(1.5-6)^2}=\sqrt{4+20.25}=\sqrt{24.25}$ (M1).
4. $r^2=CM^2+AM^2=10.25+24.25=34.5$, so $r=\sqrt{34.5}\approx5.87$ (A1).

### Example 3: circle with a diameter (4 marks)

$A(-1,2)$ and $B(5,10)$ are ends of a diameter of a circle. Show that $P(5,2)$ lies on the circle.

1. Centre is the midpoint: $C=(2,6)$ (M1).
2. Radius: $CA=\sqrt{(-1-2)^2+(2-6)^2}=\sqrt{9+16}=5$, so $r^2=25$ (M1).
3. Circle equation: $(x-2)^2+(y-6)^2=25$ (A1).
4. At $P$: $(5-2)^2+(2-6)^2=9+16=25$, so $P$ lies on the circle (A1).
   Alternative: gradient $AP$ is vertical (undefined) and gradient $BP=0$, so angle $APB=90°$.

### Example 4: finding the centre from two chords (Separate skill, 4 marks)

Chords $AB$ and $CD$ of a circle have perpendicular bisectors $y=x+1$ and $y=-2x+7$. Find the centre.

1. The perpendicular bisector of a chord passes through the centre (B1).
2. Solve the two lines together: $x+1=-2x+7$ (M1).
3. $3x=6$, so $x=2$ (M1) and $y=3$ (A1).
4. Centre is $(2,3)$.

## Exam technique and mark-scheme wording

- "Show that…" means work towards the given statement; end with a clear concluding line such as "which is the required result".
- In tangent questions, method marks are for finding the radius gradient and then the perpendicular gradient. Write "gradient of radius $=\ldots$, so gradient of tangent $=-1/(\ldots)$" so the negative reciprocal is explicit.
- When asked to "explain" or "give a reason", name the circle fact: "the radius is perpendicular to the tangent at the point of contact" or "the perpendicular from the centre to a chord bisects the chord". A reason without the words "radius", "tangent", "perpendicular", "centre" or "chord" rarely earns the mark.
- Use exact surds ($\sqrt{10.25}$ or $\frac{\sqrt{41}}{2}$) and give a decimal only if asked. Do not round mid-calculation.
- A sketch is not required but helps you decide which theorem applies; label the centre, radius and chord.
- If the gradient is infinite (a vertical radius), the tangent is horizontal: $y =$ constant. Do not say "negative reciprocal of infinity".
- When finding the equation, the mark scheme usually accepts any correct simplified form, but always give the final line as requested (for example $3x+4y=31$ or $y=-\frac34x+\frac{31}{4}$).

## Common examiner mistakes

1. Using the radius itself as the tangent gradient. Correct: the tangent gradient is the negative reciprocal of the radius gradient.
2. Saying perpendicular gradients multiply to 1. Correct: $m_1m_2=-1$.
3. Treating a chord as a diameter. Correct: a diameter passes through the centre; a chord need not.
4. Using the wrong sign for the centre in $(x-a)^2+(y-b)^2=r^2$. Correct: the centre is $(a,b)$, so signs flip when you read from brackets like $(x+3)^2$.
5. Giving a reason without naming the circle theorem. Correct: "angle in a semicircle is a right angle" or "radius is perpendicular to the tangent".
6. Taking the diameter as the radius. Correct: divide by 2, or square the radius (distance from centre to a point), not the diameter.
7. For a vertical radius, trying to compute $-1/0$. Correct: the tangent is horizontal, $y=$ constant.

## Self-check quiz

1. State the gradient of the tangent to a circle at a point where the radius has gradient $\frac{2}{5}$.
2. $AB$ is a diameter of a circle and $P$ is a point on the circle. Write down the size of angle $APB$ and name the theorem.
3. The chord $PQ$ has midpoint $M(4,1)$ and a circle has centre $C(6,5)$. State the gradient of $PQ$.
4. A circle has centre $C(1,2)$ and passes through $T(4,6)$. Find the gradient of the tangent at $T$.
5. A(2,1) and B(8,9) are the ends of a diameter. Find the centre and radius.
6. A chord of length 10 is 12 units from the centre of its circle. Find the radius.
7. The tangent to a circle at $T(0,3)$ is horizontal. State the y-coordinate of the centre and explain why.
8. Two chords of a circle have perpendicular bisectors $x=1$ and $y=x-2$. Find the centre.

```youtube
id: YrNvvc0k4Ac
title: A-Level Maths: C2-04 [Circles: Different Forms of the Equation of a Circle]
channel: TLMaths
```

## Self-check answers

1. $-\dfrac{5}{2}$ (negative reciprocal) (1 mark).
2. 90°; angle in a semicircle is a right angle (1 mark).
3. $CM$ has gradient $\dfrac{5-1}{6-4}=2$, so $PQ$ has gradient $-\dfrac12$ (1 mark).
4. Radius gradient $=\dfrac{6-2}{4-1}=\dfrac43$, so tangent gradient $=-\dfrac34$ (1 mark).
5. Centre $\left(\dfrac{2+8}{2},\dfrac{1+9}{2}\right)=(5,5)$ (1 mark); $r=\sqrt{(5-2)^2+(5-1)^2}=\sqrt{25}=5$ (1 mark).
6. Half chord is 5, so $r=\sqrt{12^2+5^2}=\sqrt{169}=13$ (1 mark).
7. Centre has y-coordinate 3, because the radius at $T$ is perpendicular to the horizontal tangent, so the radius is vertical and the centre lies directly above or below $T$ on $y=3$ (1 mark).
8. $x=1$ gives $y=1-2=-1$, so centre $(1,-1)$ (1 mark).
