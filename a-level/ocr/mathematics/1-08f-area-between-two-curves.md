**Specification:** OCR A Level Mathematics A H240 — 1.08f Area between two curves (Integration).

## What you need to know

The area between two curves $y=f(x)$ (the **upper** curve) and $y=g(x)$ (the **lower** curve) from $x=a$ to $x=b$ is

$$\text{Area}=\int_a^b \big(f(x)-g(x)\big)\,dx$$

The idea is simple: the area under the upper curve minus the area under the lower curve leaves the region between them. Equivalently, at each $x$ you add up the small vertical strip whose height is "top minus bottom".

**Analogy:** imagine two walkers on a hill, one above the other. The area between their paths is the same as the area under the top walker's path minus the area under the bottom walker's path. If they cross each other, you must swap who is on top after the crossing.

### Where the formula comes from

$$\int_a^b f(x)\,dx-\int_a^b g(x)\,dx=\int_a^b \big(f(x)-g(x)\big)\,dx$$

provided $f(x)\ge g(x)$ throughout $a\le x\le b$.

### Limits from intersection points

If the question describes the area as "**enclosed by** the curves", the limits are not given: find them from the intersection points.

1. Set $f(x)=g(x)$ and solve for $x$.
2. The solutions are the limits $a$ and $b$ (take the two adjacent ones that bound the region).
3. Decide the sign of $f-g$ between them: substitute one test value, or sketch. If $f<g$ throughout, use $\int(g-f)\,dx$ or take the modulus of the result.
4. Integrate $\int_a^b (\text{upper}-\text{lower})\,dx$.
5. Give a positive answer.

### If the curves cross inside the interval

If $f$ and $g$ swap order at some point $c$ between $a$ and $b$:

1. Find all intersection points in the interval: solve $f(x)=g(x)$.
2. Split at each crossing $c$.
3. On each piece integrate "upper minus lower" (which is positive), or integrate the difference and take the modulus of each piece.
4. Add the positive pieces.

### Curves involving $y$ and $x$ intercepts

- A region can be bounded by a curve and a **line** (e.g. $y=1$, or a tangent), or by the **$x$-axis** (take $g(x)=0$), or by the **$y$-axis**.
- If the region is easier to describe as $x=g(y)$, integrate with respect to $y$: $\int (x_{\text{right}}-x_{\text{left}})\,dy$ between the $y$-limits.
- For a region that touches the axis on one side and a line on the other, still use top minus bottom with the line as one of the functions.

### Standard results you will use

$$\int x^n\,dx=\frac{x^{n+1}}{n+1}+c \quad (n\ne-1), \qquad \int \frac{1}{x}\,dx=\ln|x|+c$$

$$\int e^{kx}\,dx=\frac{1}{k}e^{kx}+c, \qquad \int \sin kx\,dx=-\frac{1}{k}\cos kx+c, \qquad \int \cos kx\,dx=\frac{1}{k}\sin kx+c$$

with angles in radians.

## Key terms

| Term | Meaning |
| --- | --- |
| Area between two curves | $\int_a^b (f-g)\,dx$ for upper curve $f$ and lower curve $g$ |
| Upper/lower curve | Which curve is higher over the interval |
| Enclosed region | The region between curves; limits come from intersections |
| Intersection points | Solutions of $f(x)=g(x)$; they set the limits or splitting points |
| Splitting point | An intersection inside the interval where the curves swap order |
| Strip height | The vertical gap $f(x)-g(x)$ at a given $x$ |
| Modulus | Taking the positive size when a region lies on the other side |
| Integrating with respect to $y$ | Using $\int (x_{\text{right}}-x_{\text{left}})\,dy$ when $x$ is a function of $y$ |
| Bounded | The region is closed by the given curves or lines |
| Tangent | A line touching a curve at one point; can form a boundary |
| Antiderivative | A function with derivative equal to the integrand |
| Limits | Lower $a$ and upper $b$ of the region |

## Worked examples

### Example 1: two curves that meet at the origin (4 marks)

Find the area enclosed by the curves $y=x^2$ and $y=2x$.

1. Intersections: $x^2=2x$ gives $x(x-2)=0$, so $x=0$ and $x=2$ (M1).
2. Between these, $2x\ge x^2$ (test $x=1$: $2>1$) (B1).
3. Area $=\displaystyle \int_0^2 (2x-x^2)\,dx=\left[x^2-\frac{x^3}{3}\right]_0^2$ (M1).
4. $=\left(4-\frac83\right)-0=\frac43$ (A1).

### Example 2: a curve and a horizontal line (4 marks)

Find the area enclosed by $y=4-x^2$ and the line $y=1$.

1. Intersections: $4-x^2=1$ gives $x^2=3$, so $x=-\sqrt3$ and $x=\sqrt3$ (M1).
2. The curve is above the line: $4-x^2-1=3-x^2$ (B1).
3. Area $=\displaystyle \int_{-\sqrt3}^{\sqrt3}(3-x^2)\,dx=\left[3x-\frac{x^3}{3}\right]_{-\sqrt3}^{\sqrt3}$ (M1).
4. At $\sqrt3$: $3\sqrt3-\frac{3\sqrt3}{3}=3\sqrt3-\sqrt3=2\sqrt3$; by symmetry the area is $2\times 2\sqrt3=4\sqrt3$ (A1).

### Example 3: curves that cross (4 marks)

Find the area between $y=x$ and $y=x^3$ for $-1\le x\le 1$.

1. Intersections: $x^3=x$ gives $x(x-1)(x+1)=0$, so $x=-1,0,1$; split at $x=0$ (M1).
2. On $0\le x\le 1$, $x\ge x^3$ (test $x=\frac12$); on $-1\le x\le0$, $x^3\ge x$ (M1 for using top minus bottom on each piece).
3. One piece: $\displaystyle \int_0^1 (x-x^3)\,dx=\left[\frac{x^2}{2}-\frac{x^4}{4}\right]_0^1=\frac12-\frac14=\frac14$ (M1).
4. By symmetry the other piece is also $\frac14$; total area $=\frac12$ (A1).

### Example 4: a curve with $x$ as a function of $y$ (3 marks)

Find the area between the curve $x=y^2$ and the line $x=y+2$ for $0\le y\le 2$.

1. With respect to $y$, the right boundary is $x=y+2$ (check $y=1$: $3>1$) and the left is $x=y^2$ (B1).
2. Area $=\displaystyle \int_0^2 (y+2-y^2)\,dy=\left[\frac{y^2}{2}+2y-\frac{y^3}{3}\right]_0^2$ (M1).
3. $=\left(2+4-\frac83\right)-0=\frac{18-8}{3}=\frac{10}{3}$ (A1).

## Exam technique and mark-scheme wording

- "The region is **bounded by** the curves" means the limits come from their intersection points. Showing the equation $f(x)=g(x)$ and its solutions earns the first method mark.
- Always check which curve is on top. A labelled sketch or a test value ("at $x=1$, $2x > x^2$") is enough; mark schemes accept "upper minus lower" or an explicit modulus.
- Write the subtraction inside one integral: $\int (f-g)\,dx$, not $\int f\,dx-\int g\,dx$ with the second bracket dropped. A missing bracket is a very common accuracy loss.
- If the curves cross in the interval, split at every crossing and integrate each piece. Taking a single integral across a crossing loses the accuracy marks.
- For a tangent boundary, a repeated root is still an intersection point: the limits may be equal, giving zero area, so check the question actually means a region between two such boundaries.
- Answers are positive. If your integral is negative, swap the functions or take the modulus and state the area as positive.
- If the region is given in terms of $y$, use $dy$, with right minus left: $\int (x_{\text{right}}-x_{\text{left}})\,dy$.
- Exact forms (e.g. $\frac43$, $4\sqrt3$) are expected unless the question asks for a decimal.

## Common examiner mistakes

1. Integrating "lower minus upper" and reporting a negative area. Correct: top minus bottom gives the positive area, or take the modulus.
2. Not finding the intersection points when the limits are not given. Correct: solve $f(x)=g(x)$ first.
3. Forgetting to split when the curves cross inside the interval. Correct: find every crossing and add the positive pieces.
4. Dropping the bracket in $\int (f-g)\,dx$. Correct: subtract the whole lower curve over the same limits.
5. Using the wrong limits, e.g. the roots of one curve rather than the intersections of the two. Correct: the boundaries in $x$ are where the two curves meet.
6. Integrating with respect to $x$ when the region is naturally described in $y$. Correct: integrate $x_{\text{right}}-x_{\text{left}}$ with respect to $y$.
7. Forgetting to subtract the line's area when the region lies above a horizontal line. Correct: subtract the constant, $\int (f(x)-1)\,dx$.
8. Mixing up $\sqrt3$ and $3$ when simplifying $x^3/3$ at $x=\sqrt3$. Correct: $(\sqrt3)^3=3\sqrt3$.

## Self-check quiz

1. Find the area enclosed by $y=x^2$ and $y=4$.
2. Find the area between $y=x$ and $y=x^2$ from $x=0$ to $x=1$.
3. Find the area enclosed by $y=x^2$ and the line $y=x+2$.
4. Find the area between $y=x^3$ and $y=x$ for $-1\le x\le 1$.
5. Find the area between $y=e^x$, the $x$-axis, and the lines $x=0$ and $x=\ln 2$.
6. Find the area between $x=y^2$ and $x=4$ for $0\le y\le 2$.
7. The curves $y=x^2-2x$ and $y=-x^2$ meet where? Set up, but do not evaluate, the integral for the area they enclose.

```youtube
id: T3McJeGuAiw
title: Area under and between Curves by Integration | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Intersections: $x=\pm2$; $\int_{-2}^{2}(4-x^2)\,dx=\left[4x-\frac{x^3}{3}\right]_{-2}^{2}=\frac{32}{3}$.

2. On $0\le x\le1$, $x\ge x^2$: $\int_0^1 (x-x^2)\,dx=\left[\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1=\frac12-\frac13=\frac16$.

3. $x^2=x+2$ gives $x=2$ or $x=-1$; between them $x+2\ge x^2$: $\int_{-1}^2 (x+2-x^2)\,dx=\left[\frac{x^2}{2}+2x-\frac{x^3}{3}\right]_{-1}^2=\left(2+4-\frac83\right)-\left(\frac12-2+\frac13\right)=\frac{10}{3}+\frac{7}{6}=\frac{9}{2}$.

4. Split at $x=0$: each piece has area $\frac14$ (as in Example 3), so total $\frac12$.

5. $\int_0^{\ln2} e^x\,dx=\left[e^x\right]_0^{\ln2}=2-1=1$.

6. Right boundary $x=4$, left $x=y^2$: $\int_0^2 (4-y^2)\,dy=\left[4y-\frac{y^3}{3}\right]_0^2=8-\frac83=\frac{16}{3}$.

7. $x^2-2x=-x^2$ gives $2x^2-2x=0$, so $x=0$ and $x=1$. On $0<x<1$, $-x^2 > x^2-2x$? At $x=\frac12$: $-\frac14$ versus $\frac14-1=-\frac34$, so the line-like curve $-x^2$ is on top. Integral: $\int_0^1 \big(-x^2-(x^2-2x)\big)\,dx=\int_0^1 (2x-2x^2)\,dx$.
