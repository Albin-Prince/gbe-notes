**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, G1.

## What you need to know

**Analogy:** a ship's radar shows a target as "so far away, in this direction". Polar coordinates record a point as a distance $r$ from a fixed origin and an angle $\theta$ from a fixed direction.

Ordinary coordinates $(x,y)$ say how far right and how far up to go. **Polar coordinates** $(r,\theta)$ say how far to turn and how far to walk.

- The fixed origin $O$ is called the **pole**.
- The fixed direction is the **initial line** (it is the positive $x$-axis, and the ray $\theta=0$ is the polar axis).
- $r$ is the distance from the pole to the point, usually taken as $r\ge0$.
- $\theta$ is the angle measured **anticlockwise** from the initial line, and in this course it is measured in **radians**.

So the point with polar coordinates $(r,\theta)$ is the point reached by turning through $\theta$ from the initial line (anticlockwise for positive $\theta$, clockwise for negative $\theta$) and then moving $r$ away from the pole.

### Converting between polar and Cartesian coordinates

Draw a line of length $r$ at angle $\theta$ from the positive $x$-axis. The right-angled triangle gives:

$$x=r\cos\theta,\qquad y=r\sin\theta.$$

Going the other way, use Pythagoras and the tangent:

$$r^2=x^2+y^2,\qquad \tan\theta=\frac{y}{x}.$$

$\tan\theta=y/x$ alone is not enough: $\tan$ repeats every $\pi$, so two different angles have the same tangent. Always choose the quadrant from the signs of $x$ and $y$:

| Point $(x,y)$ | Quadrant | How to find $\theta$ from $\alpha=\arctan\lvert y/x\rvert$ with $0<\alpha<\frac{\pi}{2}$ |
| --- | --- | --- |
| $x>0,\ y>0$ | first | $\theta=\alpha$ |
| $x<0,\ y>0$ | second | $\theta=\pi-\alpha$ |
| $x<0,\ y<0$ | third | $\theta=\pi+\alpha$ (or $\theta=-\pi+\alpha$) |
| $x>0,\ y<0$ | fourth | $\theta=-\alpha$ |

If the question says "give $\theta$ in the interval $(-\pi,\pi]$" (the **principal argument** interval) or in $[0,2\pi)$, pick the matching value.

### Step-by-step method: converting coordinates

1. **Polar to Cartesian.** Write down $x=r\cos\theta$ and $y=r\sin\theta$. Put the calculator in radian mode, substitute $r$ and $\theta$, and if an exact value is wanted use the standard exact trig values (for example $\cos\frac{2\pi}{3}=-\frac12$, $\sin\frac{2\pi}{3}=\frac{\sqrt3}{2}$).
2. **Cartesian to polar.** Compute $r=\sqrt{x^2+y^2}$ (take the positive root). Sketch the point, find $\alpha=\arctan\lvert y/x\rvert$ in the right-angled triangle, then choose the quadrant from the table above.
3. **Check.** The signs of $r\cos\theta$ and $r\sin\theta$ must match the signs of $x$ and $y$.

### The same point has many polar coordinates

The angle is measured in full turns of $2\pi$, so adding any multiple of $2\pi$ leaves the point unchanged:

$$(r,\theta)=(r,\theta+2k\pi),\qquad k\in\mathbb{Z}.$$

A negative distance means "face the other way", so walking backwards by $r$ lands on the point in the opposite direction:

$$(r,\theta)=(-r,\theta+(2k+1)\pi),\qquad k\in\mathbb{Z}.$$

For example $(2,\frac{\pi}{6})$ is also $(2,\frac{\pi}{6}+2\pi)=(2,\frac{13\pi}{6})$ and $(-2,\frac{\pi}{6}+\pi)=(-2,\frac{7\pi}{6})$. When a curve is given as $r=f(\theta)$ and $r$ turns out negative, the point is plotted at distance $\lvert r\rvert$ in the opposite direction, which is why negative $r$ values appear in sketches.

### Step-by-step method: converting equations

1. Replace $x$ by $r\cos\theta$ and $y$ by $r\sin\theta$ to turn a Cartesian equation into a polar one.
2. Replace $x^2+y^2$ by $r^2$ when it appears.
3. Simplify, then divide by $r$ only if you are prepared to note that $r=0$ (the pole) may be lost as a special case.
4. To go from polar to Cartesian, use $r^2=x^2+y^2$ and $r\cos\theta=x$, $r\sin\theta=y$; multiply through by $r$ first if needed. For example $r=6\cos\theta$ becomes $r^2=6r\cos\theta$, so $x^2+y^2=6x$, then $(x-3)^2+y^2=9$: a circle with centre $(3,0)$ and radius $3$.

Some standard polar equations and their shapes:

| Polar equation | Curve |
| --- | --- |
| $r=a$ ($a>0$) | circle, centre the pole $O$, radius $a$ |
| $\theta=c$ (with $r\ge0$) | half-line (ray) from the pole at angle $c$ |
| $r=2a\cos\theta$ | circle through the pole, centre $(a,0)$, radius $a$ |
| $r=2a\sin\theta$ | circle through the pole, centre $(0,a)$, radius $a$ |
| $r=a\sec\theta$ | the vertical line $x=a$ |
| $r=a\operatorname{cosec}\theta$ | the horizontal line $y=a$ |

### Distance between two polar points

For $A(r_1,\theta_1)$ and $B(r_2,\theta_2)$, the triangle $OAB$ has sides $r_1$, $r_2$ with included angle $\theta_1-\theta_2$, so the cosine rule gives

$$AB^2=r_1^2+r_2^2-2r_1r_2\cos(\theta_1-\theta_2).$$

## Key terms

| Term | Meaning |
| --- | --- |
| Pole | The fixed origin $O$ from which $r$ is measured |
| Initial line | The fixed ray $\theta=0$, drawn along the positive $x$-axis |
| Polar coordinates | The pair $(r,\theta)$: distance from the pole and anticlockwise angle in radians |
| Polar axis | Another name for the initial line, the ray $\theta=0$ |
| Radian | The angle unit where $\pi$ rad $=180^\circ$; $\theta$ is always in radians here |
| Principal argument interval | $(-\pi,\pi]$, the required range for $\theta$ in many questions |
| Negative $r$ | A point plotted at distance $\lvert r\rvert$ in the direction $\theta+\pi$ |
| Polar equation | An equation such as $r=f(\theta)$ or $\theta=g(r)$ describing a curve |
| Half-line | The set of points with fixed $\theta=c$ and $r\ge0$ |
| Polar form of a circle | $r=2a\cos\theta$ or $r=2a\sin\theta$: circles through the pole |

## Worked examples

### Example 1: polar to Cartesian (2 marks)

Find the Cartesian coordinates of the point with polar coordinates $(4,\frac{2\pi}{3})$.

**Solution.** $x=r\cos\theta=4\cos\frac{2\pi}{3}=4\times\left(-\frac12\right)=-2$ (M1). $y=r\sin\theta=4\sin\frac{2\pi}{3}=4\times\frac{\sqrt3}{2}=2\sqrt3$ (A1). The point is $(-2,\,2\sqrt3)$: second quadrant, as expected for $\frac{2\pi}{3}$.

### Example 2: Cartesian to polar (3 marks)

Find the polar coordinates of $(-3,3)$, with $r>0$ and $0\le\theta<2\pi$.

**Solution.** $r=\sqrt{(-3)^2+3^2}=\sqrt{18}=3\sqrt2$ (M1). The point $(-3,3)$ lies in the second quadrant, so $\alpha=\arctan\frac{3}{3}=\frac{\pi}{4}$ and $\theta=\pi-\frac{\pi}{4}=\frac{3\pi}{4}$ (M1, A1). Check: $3\sqrt2\cos\frac{3\pi}{4}=3\sqrt2\times\left(-\frac{1}{\sqrt2}\right)=-3$ and $3\sqrt2\sin\frac{3\pi}{4}=3$.

### Example 3: converting equations (4 marks)

Find the polar equation of the circle $(x-5)^2+y^2=25$, and the Cartesian equation of $r=2\sin\theta$.

**Solution.** Expand: $x^2-10x+25+y^2=25$, so $x^2+y^2=10x$ (M1). Put $x=r\cos\theta$ and $x^2+y^2=r^2$: $r^2=10r\cos\theta$ (M1). Since $r=0$ is the pole, which lies on the circle, divide by $r$: $r=10\cos\theta$ (A1). The circle has centre $(5,0)$ and radius $5$, so it passes through the pole. For $r=2\sin\theta$, multiply by $r$: $r^2=2r\sin\theta$, so $x^2+y^2=2y$, then $x^2+(y-1)^2=1$ (M1): a circle with centre $(0,1)$ and radius $1$, passing through the pole.

### Example 4: distance between two polar points (3 marks)

The points $A$ and $B$ have polar coordinates $(3,\frac{\pi}{6})$ and $(5,\frac{2\pi}{3})$. Find the distance $AB$.

**Solution.** The angle between $OA$ and $OB$ is $\frac{2\pi}{3}-\frac{\pi}{6}=\frac{\pi}{2}$ (B1). By the cosine rule, $AB^2=3^2+5^2-2(3)(5)\cos\frac{\pi}{2}=9+25-0=34$ (M1), so $AB=\sqrt{34}\approx5.83$ (A1).

## Exam technique and mark-scheme wording

- "Find the polar coordinates of the point" means give both $r$ and $\theta$; check the required interval for $\theta$ (often $0\le\theta<2\pi$ or $-\pi<\theta\le\pi$) and whether $r$ must be positive.
- Radians are expected unless the question states degrees. Set the calculator to radians and give exact values with $\pi$ and surds where possible.
- "Show that the polar equation of the curve is $r=10\cos\theta$" needs the expansion of the Cartesian equation, the substitution $x=r\cos\theta$, $r^2=x^2+y^2$, and the division by $r$: three steps, typically M1, M1, A1.
- If you divide by $r$ or by a trig factor, note the solution you remove (often $r=0$ or $\sin\theta=0$). That earns the reasoning mark when the question says "explain" or "hence".
- To give other polar forms of a point, use $(r,\theta+2k\pi)$ or $(-r,\theta+(2k+1)\pi)$ and say $k$ is an integer. An answer such as $(4,\frac{2\pi}{3}+2\pi)$ is accepted; a wrong quadrant is not.
- For distance questions, quoting the cosine rule with the angle difference earns the method mark even if the final arithmetic slips.

## Common examiner mistakes

1. **Using $\tan\theta=y/x$ without checking the quadrant.** For $(-3,3)$ the calculator gives $\arctan(-1)=-\frac{\pi}{4}$; the correct angle in the second quadrant is $\frac{3\pi}{4}$. Correct version: sketch the point and use the quadrant table.
2. **Degrees mixed with radians.** Writing $\theta=60$ for $(-3,3)$ instead of $\theta=\frac{3\pi}{4}$ loses the accuracy mark. Work in radians throughout.
3. **Thinking $(r,\theta)$ is unique.** $(4,\frac{2\pi}{3}+2k\pi)$ and $(-4,\frac{2\pi}{3}+\pi)$ give the same point; the exam may ask for a specific interval.
4. **Dropping the negative-$r$ interpretation.** A negative $r$ is not "impossible"; it plots in the opposite direction. For example $(-2,\frac{\pi}{6})$ is the point $(2,\frac{7\pi}{6})$.
5. **Confusing $r=6\cos\theta$ with $r=6$.** The first is a circle of radius $3$ through the pole; the second is a circle of radius $6$ centred at the pole. Multiply by $r$ and complete the square to check.
6. **Cancelling $r$ and losing the pole.** $r^2=10r\cos\theta$ has the solution $r=0$; after dividing, $r=0$ occurs at $\theta=\frac{\pi}{2}$, so the pole is still on $r=10\cos\theta$. Say so if asked.
7. **Using $\theta=c$ for a whole line.** $\theta=\frac{\pi}{4}$ with $r\ge0$ is only a half-line; the line $y=x$ needs $\theta=\frac{\pi}{4}$ and $\theta=\frac{5\pi}{4}$ (or $r\in\mathbb{R}$).
8. **Rounding $r$ before finding $\theta$.** Keep exact values such as $3\sqrt2$ until the final answer.

## Self-check quiz

1. Convert $(6,\frac{5\pi}{6})$ to Cartesian coordinates.
2. Find polar coordinates of $(2,-2)$ with $r>0$ and $-\pi<\theta\le\pi$.
3. Find the polar equation of the circle $x^2+y^2=6x$.
4. Find the polar equation of the line $y=x$ (give both angles that make the full line).
5. Find polar coordinates of the point with Cartesian coordinates $(-1,\sqrt3)$, with $r>0$ and $0\le\theta<2\pi$.
6. Find the distance between the points with polar coordinates $(2,0)$ and $(3,\frac{\pi}{2})$.
7. Write two other polar coordinate pairs of the point $(5,\frac{\pi}{3})$: one with $r>0$ and one with $r<0$.
8. Show that $r=4\sin\theta$ is a circle through the pole, and give its centre and radius.

```youtube
id: oKMkfL0rLc4
title: A-Level Further Maths G1-01 Polar Coordinates: Introducing Polar Coordinates
channel: TLMaths
```

```youtube
id: oqupRX6QJjg
title: A-Level Further Maths G1-02 Polar Coordinates: Converting between Polar and Cartesian Coordinates
channel: TLMaths
```

## Self-check answers

1. $x=6\cos\frac{5\pi}{6}=6\times\left(-\frac{\sqrt3}{2}\right)=-3\sqrt3$ (M1); $y=6\sin\frac{5\pi}{6}=6\times\frac12=3$ (A1). Answer $(-3\sqrt3,\,3)$.
2. $r=\sqrt{4+4}=2\sqrt2$ (M1). Fourth quadrant, so $\theta=-\arctan\frac{2}{2}=-\frac{\pi}{4}$ (A1). Answer $(2\sqrt2,-\frac{\pi}{4})$.
3. $x^2+y^2=6x$ becomes $r^2=6r\cos\theta$, so $r=6\cos\theta$ (M1, A1). This is a circle through the pole with centre $(3,0)$, radius $3$.
4. $y=x$ gives $r\sin\theta=r\cos\theta$, so $\tan\theta=1$ (M1), giving $\theta=\frac{\pi}{4}$ or $\theta=\frac{\pi}{4}+\pi=\frac{5\pi}{4}$ (A1). Both rays together make the full line through the pole.
5. $r=\sqrt{1+3}=2$ (M1). The point $(-1,\sqrt3)$ is in the second quadrant and $\arctan\frac{\sqrt3}{1}=\frac{\pi}{3}$, so $\theta=\pi-\frac{\pi}{3}=\frac{2\pi}{3}$ (A1). Answer $(2,\frac{2\pi}{3})$.
6. The angle between them is $\frac{\pi}{2}$, so $AB^2=2^2+3^2-2(2)(3)\cos\frac{\pi}{2}=4+9=13$ (M1), $AB=\sqrt{13}\approx3.61$ (A1).
7. With $r>0$: $(5,\frac{\pi}{3}+2\pi)=(5,\frac{7\pi}{3})$. With $r<0$: $(-5,\frac{\pi}{3}+\pi)=(-5,\frac{4\pi}{3})$ (each A1).
8. Multiply by $r$: $r^2=4r\sin\theta$ (M1), so $x^2+y^2=4y$, $x^2+(y-2)^2=4$ (M1). Centre $(0,2)$, radius $2$ (A1); the pole $(0,0)$ satisfies the equation, so the circle passes through the pole.
