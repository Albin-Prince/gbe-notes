**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, G3.

## What you need to know

**Analogy:** imagine dividing a fan-shaped slice of cake into many thin wedges. Each wedge is almost a triangle with sides equal to the radius $r$ and a tiny angle $d\theta$. Adding the wedge areas as the wedges get thinner turns into an integral, and the $\frac12$ comes from the triangle area formula.

### Where the formula comes from

In polar coordinates a **sector** of radius $r$ and angle $\delta\theta$ has area about $\frac12r^2\,\delta\theta$ (the triangle formula $\frac12 ab\sin C$ with $a=b=r$ and a small angle). Now split the region between $\theta=\alpha$ and $\theta=\beta$ into many thin sectors. Adding their areas and letting $\delta\theta\to0$ gives the area enclosed by a polar curve:

$$A=\frac12\int_{\alpha}^{\beta} r^2\,d\theta,$$

where $r=f(\theta)$, $\alpha$ and $\beta$ are in **radians**, and the curve must not go through the pole between $\alpha$ and $\beta$ (it may meet the pole at the limits).

### Step-by-step method: area enclosed by a polar curve

1. **Sketch the curve** ($r$ against $\theta$ in polar form). Find where the curve meets the pole ($r=0$) and the angles of any symmetry.
2. **Find the limits** $\alpha$ and $\beta$: usually the angles where $r=0$, or where a ray cuts the curve, or the interval that draws the curve once.
3. **Use symmetry if you can.** If the region is symmetric about the initial line, integrate over half the range and double the answer.
4. **Square $r$** and expand. For $r=a(1+\cos\theta)$, $r^2=a^2(1+2\cos\theta+\cos^2\theta)$.
5. **Replace squares of trig functions by double angles:**
   $$\cos^2\theta=\frac{1+\cos2\theta}{2},\qquad \sin^2\theta=\frac{1-\cos2\theta}{2},\qquad 2\sin\theta\cos\theta=\sin2\theta.$$
6. **Integrate** term by term, then substitute the limits. Keep the answer exact (with $\pi$ and surds) unless a decimal is requested.
7. **Check the answer is sensible:** the area must be positive, and for a circle $r=a$ it must come out as $\pi a^2$.

### Key standard results

| Curve | Limits that trace it once | Area enclosed |
| --- | --- | --- |
| Circle $r=a$ | $0\le\theta\le2\pi$ | $\pi a^2$ |
| Circle through the pole $r=2a\cos\theta$ | $-\frac{\pi}{2}\le\theta\le\frac{\pi}{2}$ | $\pi a^2$ |
| Circle through the pole $r=2a\sin\theta$ | $0\le\theta\le\pi$ | $\pi a^2$ |
| Cardioid $r=a(1+\cos\theta)$ | $-\pi\le\theta\le\pi$ (or $0$ to $2\pi$) | $\frac32\pi a^2$ |
| Rose $r=a\sin n\theta$, $n$ odd | $0\le\theta\le\pi$ | $\frac{\pi a^2}{4}$ |
| Sector of $r=a$ between $\theta=\alpha$ and $\theta=\beta$ | $\alpha\le\theta\le\beta$ | $\frac12a^2(\beta-\alpha)$ |

For a **rose** $r=a\sin n\theta$ with $n$ odd there are $n$ equal petals, so one petal has area $\frac{\pi a^2}{4n}$: for $r=a\sin3\theta$ one petal is $\frac{\pi a^2}{12}$ over $0\le\theta\le\frac{\pi}{3}$.

### Areas between two polar curves

If a region is bounded by an outer curve $r_1(\theta)$ and an inner curve $r_2(\theta)$ over the same angle range, subtract the inner area from the outer one:

$$A=\frac12\int_{\alpha}^{\beta}\left(r_1^2-r_2^2\right)d\theta.$$

To find $\alpha$ and $\beta$, solve $r_1=r_2$ to find where the curves cross, and sketch to see which curve is outside on each part of the range. Split the integral at any crossing angle if the outer curve changes.

### Area between a curve and a ray

A region bounded by a polar curve and two rays $\theta=\alpha$, $\theta=\beta$ uses the same formula with limits $\alpha$ and $\beta$. For example the region inside $r=4$ between $\theta=0$ and $\theta=\frac{\pi}{3}$ has area $\frac12\int_0^{\pi/3}16\,d\theta=8\cdot\frac{\pi}{3}=\frac{8\pi}{3}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Polar sector | The region swept by $r$ as $\theta$ increases by a small amount $\delta\theta$; area about $\frac12r^2\delta\theta$ |
| Area formula | $A=\frac12\int_{\alpha}^{\beta}r^2\,d\theta$ for a polar curve $r=f(\theta)$ between two ray angles |
| Limits | The angles $\alpha,\beta$ bounding the region; found from where $r=0$, crossing points, or the given rays |
| Tracing interval | The range of $\theta$ for which the curve is drawn once |
| Double-angle identity | $\cos^2\theta=\frac{1+\cos2\theta}{2}$ and $\sin^2\theta=\frac{1-\cos2\theta}{2}$, used to integrate squares |
| Symmetry | If the region is symmetric, integrate over half and double |
| Cardioid | $r=a(1+\cos\theta)$; area $\frac32\pi a^2$ |
| Rose curve | $r=a\sin n\theta$; $n$ petals for odd $n$ |
| Point of intersection | An angle where two polar curves have the same $r$; used as an integration limit |
| Outer minus inner | The area between two curves uses $r_{\text{outer}}^2-r_{\text{inner}}^2$ |
| Radian measure | Angles in the integral must be in radians |
| Exact form | The answer written with $\pi$ and surds, as AQA usually expects |

## Worked examples

### Example 1: area of a cardioid (5 marks)

Find the area enclosed by $r=a(1+\cos\theta)$, where $a>0$.

**Solution.** The curve is symmetric about the initial line and traced once for $-\pi\le\theta\le\pi$ (B1). So
$$A=2\cdot\frac12\int_0^{\pi}a^2(1+\cos\theta)^2\,d\theta.$$
Expand: $(1+\cos\theta)^2=1+2\cos\theta+\cos^2\theta$ (M1), and $\cos^2\theta=\frac{1+\cos2\theta}{2}$ (M1), so
$$A=a^2\int_0^{\pi}\left(1+2\cos\theta+\frac12+\frac{\cos2\theta}{2}\right)d\theta=a^2\int_0^{\pi}\left(\frac32+2\cos\theta+\frac{\cos2\theta}{2}\right)d\theta.$$
Integrate: $A=a^2\left[\frac32\theta+2\sin\theta+\frac{\sin2\theta}{4}\right]_0^{\pi}=a^2\left(\frac{3\pi}{2}+0+0-0\right)=\frac32\pi a^2$ (A1, A1).

### Example 2: rose curve (4 marks)

Find the total area enclosed by $r=a\sin3\theta$, $a>0$.

**Solution.** For odd $n=3$ the curve is traced once for $0\le\theta\le\pi$ (B1), so
$$A=\frac12\int_0^{\pi}a^2\sin^2 3\theta\,d\theta=\frac{a^2}{2}\int_0^{\pi}\frac{1-\cos6\theta}{2}\,d\theta\quad\text{(M1)}$$
$$=\frac{a^2}{4}\left[\theta-\frac{\sin6\theta}{6}\right]_0^{\pi}=\frac{a^2}{4}\left(\pi-0-0+0\right)=\frac{\pi a^2}{4}\quad\text{(M1, A1).}$$
Check: $3$ petals, each of area $\frac{\pi a^2}{12}$, giving $\frac{3\pi a^2}{12}=\frac{\pi a^2}{4}$.

### Example 3: overlap of two circles (6 marks)

Find the area of the region that lies inside both $r=2$ and $r=4\cos\theta$.

**Solution.** The curves meet where $2=4\cos\theta$, so $\cos\theta=\frac12$ and $\theta=\pm\frac{\pi}{3}$ (M1). By symmetry about the initial line the region is twice the part with $\theta\ge0$; for $0\le\theta\le\frac{\pi}{3}$ the boundary is $r=2$, and for $\frac{\pi}{3}\le\theta\le\frac{\pi}{2}$ the boundary is $r=4\cos\theta$ (B1, M1).
$$A=2\left[\frac12\int_0^{\pi/3}4\,d\theta+\frac12\int_{\pi/3}^{\pi/2}16\cos^2\theta\,d\theta\right].$$
First part: $\frac12\int_0^{\pi/3}4\,d\theta=2\cdot\frac{\pi}{3}=\frac{2\pi}{3}$. Second part: $8\int_{\pi/3}^{\pi/2}\frac{1+\cos2\theta}{2}\,d\theta=4\left[\theta+\frac{\sin2\theta}{2}\right]_{\pi/3}^{\pi/2}=4\left(\frac{\pi}{2}+0-\frac{\pi}{3}-\frac{\sin\frac{2\pi}{3}}{2}\right)=4\left(\frac{\pi}{6}-\frac{\sqrt3}{4}\right)=\frac{2\pi}{3}-\sqrt3$ (M1, A1).
Total: $A=2\left(\frac{2\pi}{3}+\frac{2\pi}{3}-\sqrt3\right)=\frac{8\pi}{3}-2\sqrt3\approx4.91$ (A1).

### Example 4: inside one curve and outside another (5 marks)

Find the area inside $r=4\cos\theta$ but outside $r=2$.

**Solution.** The circle $r=4\cos\theta$ (radius $2$, centre $(2,0)$) has area $\pi(2)^2=4\pi$ (B1). Its overlap with $r=2$ was found in Example 3: $\frac{8\pi}{3}-2\sqrt3$ (M1). Subtract: $A=4\pi-\left(\frac{8\pi}{3}-2\sqrt3\right)=\frac{4\pi}{3}+2\sqrt3\approx7.65$ (M1, A1, A1).

## Exam technique and mark-scheme wording

- Write down the formula $A=\frac12\int r^2\,d\theta$ with the limits stated. A correct formula with correct limits earns the method mark even if the algebra later slips.
- Show the expansion of $r^2$ and the double-angle step explicitly. AQA mark schemes give separate marks for squaring correctly (M1) and for using $\cos^2\theta=\frac{1+\cos2\theta}{2}$ (M1).
- "Find the area enclosed by the curve" means the whole area enclosed once; use the tracing interval or symmetry, and do not double count.
- Give exact answers, with $\pi$ and surds. A decimal answer without exact work loses the accuracy marks unless the question asks for a decimal.
- For "area between" questions, state which curve is outer and which is inner, and show the crossing calculation $r_1=r_2$.
- If the limits are not obvious, write "The curve meets the pole when $r=0$, that is $\theta=\dots$" to earn the reasoning mark.
- AO2/AO3 wording: "Verify that the area is $\dots$" requires you to reach the printed value; show every step, because the method marks come from the algebra shown, not from the final number.

## Common examiner mistakes

1. **Forgetting the $\frac12$.** The formula is $\frac12\int r^2\,d\theta$, not $\int r^2\,d\theta$; forgetting it doubles the answer.
2. **Integrating $r$ instead of $r^2$.** Writing $\frac12\int r\,d\theta$ is wrong; the sector area uses $r^2$.
3. **Using degrees for the limits.** Limits must be in radians: for a full circle use $0$ to $2\pi$, not $0$ to $360$.
4. **Squaring a sum incorrectly.** $(1+\cos\theta)^2=1+2\cos\theta+\cos^2\theta$, not $1+\cos^2\theta$.
5. **Integrating $\cos^2\theta$ as $\frac13\cos^3\theta$.** Correct version: replace it by $\frac{1+\cos2\theta}{2}$ first.
6. **Wrong limits for a rose curve.** For $r=a\sin3\theta$, $0\le\theta\le\pi$ traces all $3$ petals; using $0\le\theta\le2\pi$ counts the whole area twice.
7. **Subtracting radii rather than squares.** Area between curves needs $r_{\text{outer}}^2-r_{\text{inner}}^2$, not $(r_{\text{outer}}-r_{\text{inner}})^2$ and not $r_{\text{outer}}-r_{\text{inner}}$.
8. **Dropping negative areas or sign slips.** Check the answer is positive and sensible (for a circle of radius $a$ it should be $\pi a^2$).

## Self-check quiz

1. Write down the area formula for a polar curve $r=f(\theta)$ between $\theta=\alpha$ and $\theta=\beta$.
2. Find the area enclosed by the circle $r=5$.
3. Find the area enclosed by the cardioid $r=3(1+\cos\theta)$.
4. Find the total area enclosed by the rose $r=4\sin3\theta$.
5. Find the area inside $r=2a\sin\theta$, where $a>0$.
6. Find the area enclosed by $r=6$ between the rays $\theta=0$ and $\theta=\frac{\pi}{3}$.
7. Find the area inside the cardioid $r=2(1+\cos\theta)$ but outside the circle $r=2$.
8. Find the area inside both $r=6$ and $r=12\cos\theta$.

```youtube
id: 1iYEQYXmkoE
title: A-Level Further Maths G3-01 Polar Integration: Finding the Area enclosed by a Polar Curve
channel: TLMaths
```

## Self-check answers

1. $A=\frac12\int_{\alpha}^{\beta}r^2\,d\theta$ with $\theta$ in radians (B1).
2. $A=\frac12\int_0^{2\pi}25\,d\theta=\frac{25}{2}\cdot2\pi=25\pi$.
3. $\frac32\pi a^2$ with $a=3$: $\frac32\pi(9)=\frac{27\pi}{2}$ (M1, A1).
4. $\frac{\pi a^2}{4}$ with $a=4$: $\frac{16\pi}{4}=4\pi$ (M1, A1).
5. Circle through the pole with radius $a$, area $\pi a^2$: $\frac12\int_0^{\pi}4a^2\sin^2\theta\,d\theta=2a^2\cdot\frac{\pi}{2}=\pi a^2$ (M1, A1).
6. $\frac12\int_0^{\pi/3}36\,d\theta=18\cdot\frac{\pi}{3}=6\pi$ (M1, A1).
7. Area of cardioid with $a=2$: $\frac32\pi(4)=6\pi$ (B1); area of circle $r=2$: $\pi(2)^2=4\pi$ (B1); difference $6\pi-4\pi=2\pi$ (M1, A1).
8. Curves meet where $6=12\cos\theta$, so $\cos\theta=\frac12$ and $\theta=\pm\frac{\pi}{3}$ (M1). By symmetry, twice the part with $\theta\ge0$: $A=2\left[\frac12\int_0^{\pi/3}36\,d\theta+\frac12\int_{\pi/3}^{\pi/2}144\cos^2\theta\,d\theta\right]$ (M1). First part $=18\cdot\frac{\pi}{3}=6\pi$; second part $=36\left[\frac{\theta}{2}+\frac{\sin2\theta}{4}\right]_{\pi/3}^{\pi/2}=36\left(\frac{\pi}{4}-\frac{\pi}{6}-\frac{\sqrt3}{8}\right)=36\left(\frac{\pi}{12}-\frac{\sqrt3}{8}\right)=3\pi-\frac{9\sqrt3}{2}$ (M1). Total $A=2\left(6\pi+3\pi-\frac{9\sqrt3}{2}\right)=18\pi-9\sqrt3\approx40.96$ (A1).
