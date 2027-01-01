**Specification:** OCR A Level Mathematics A H240 — 1.08e Area between a curve and the x-axis (Integration).

## What you need to know

A definite integral $\displaystyle \int_a^b f(x)\,dx$ measures the **signed area** between the curve $y=f(x)$ and the $x$-axis from $x=a$ to $x=b$. When the question asks for an **area** (a geometric quantity), the answer is positive. When the curve dips below the $x$-axis, the integral comes out negative, so the true area is the size of that number.

**Analogy:** think of the $x$-axis as sea level and the curve as the ground. A definite integral adds up the ground above sea level with a plus sign and the ground below sea level with a minus sign. The area you can see on a map is the size of each piece added up positively, no matter whether it is above or below sea level.

### Area above the axis

If $f(x)\ge 0$ on $a\le x\le b$ (the curve is on or above the axis), then

$$\text{Area} = \int_a^b f(x)\,dx$$

### Area below the axis

If $f(x)\le 0$ on the interval, the integral is negative, so

$$\text{Area} = -\int_a^b f(x)\,dx = \left|\int_a^b f(x)\,dx\right|$$

### Curve crossing the axis: split at the root

When the curve crosses the $x$-axis between $a$ and $b$, the integral above the axis and the integral below the axis partly cancel. To find the total area you must:

1. Find where the curve cuts the $x$-axis: solve $f(x)=0$.
2. Check which roots lie strictly between $a$ and $b$; these are the **splitting points**.
3. Integrate over each piece separately: from $a$ to the first root, then between roots, then from the last root to $b$.
4. Take the **modulus** of each piece's value.
5. Add the positive values: $\text{Total area}=|I_1|+|I_2|+\cdots$

You can also sketch the curve first to decide whether each piece is above or below the axis, and then integrate "upper minus lower" (curve minus axis, or axis minus curve) to keep each piece positive.

### Steps for an area problem

1. Sketch $y=f(x)$ between the limits. Note any roots between the limits.
2. Split the interval at those roots.
3. Find an antiderivative $F(x)$ (no $+c$ needed).
4. Evaluate $F(b)-F(a)$ on each piece.
5. Take the modulus of any negative piece and add.
6. Give the answer as an exact value or to the accuracy asked for, with units if area units are given.

### When the region is not a function of $x$

If the boundary is $x=g(y)$, integrate with respect to $y$: $\displaystyle \int_c^d x\,dy$. The same signed-area rules apply, with the $y$-axis as the reference line.

## Key terms

| Term | Meaning |
| --- | --- |
| Signed area | The integral; negative where the curve is below the $x$-axis |
| Geometric area | The positive size of a region, found by taking moduli |
| Root | A point where $f(x)=0$, i.e. where the curve cuts the $x$-axis |
| Splitting point | A root inside the interval at which the integral must be split |
| Modulus | $|I|$, the positive size of a negative integral |
| Enclosed region | A region bounded by the curve and the axes or lines $x=a$, $x=b$ |
| Integrand | The function $f(x)$ being integrated |
| Antiderivative | A function $F$ with $F'(x)=f(x)$ |
| Limits | Lower limit $a$ and upper limit $b$ of the region |
| Continuous | No break or asymptote in the interval (required for the integral) |
| Total area | The sum of the positive areas of the split pieces |
| $x=g(y)$ | A curve written with $x$ as a function of $y$, integrated with respect to $y$ |

## Worked examples

### Example 1: area below the axis (3 marks)

Find the area between the curve $y=x^2-2x$ and the $x$-axis for $0\le x\le 3$.

1. Roots: $x(x-2)=0$ gives $x=0$ and $x=2$, so split at $x=2$ (M1).
2. On $0\le x\le2$: $\displaystyle \int_0^2 (x^2-2x)\,dx=\left[\frac{x^3}{3}-x^2\right]_0^2=\frac{8}{3}-4=-\frac{4}{3}$ (M1), so the area is $\frac{4}{3}$ (A1 for modulus).
3. On $2\le x\le3$: $\displaystyle \int_2^3 (x^2-2x)\,dx=\left[\frac{x^3}{3}-x^2\right]_2^3=0-\left(-\frac{4}{3}\right)=\frac{4}{3}$ (M1).
4. Total area $=\frac{4}{3}+\frac{4}{3}=\frac{8}{3}$ (A1).

### Example 2: a region entirely above the axis (3 marks)

Find the area between $y=4-x^2$ and the $x$-axis from $x=-2$ to $x=2$.

1. The curve is above the axis between its roots $x=\pm2$ (B1).
2. $\displaystyle \int_{-2}^{2}(4-x^2)\,dx=\left[4x-\frac{x^3}{3}\right]_{-2}^{2}$ (M1).
3. Upper value: $8-\frac83=\frac{16}{3}$; lower value: $-8+\frac83=-\frac{16}{3}$ (M1).
4. Area $=\frac{16}{3}-\left(-\frac{16}{3}\right)=\frac{32}{3}$ (A1).

### Example 3: a fractional power (3 marks)

Find the area between $y=\sqrt{x}$ and the $x$-axis for $0\le x\le 9$.

1. Write $\sqrt{x}=x^{1/2}$ (B1).
2. $\displaystyle \int_0^9 x^{1/2}\,dx=\left[\frac{2}{3}x^{3/2}\right]_0^9$ (M1).
3. $x^{3/2}=(\sqrt9)^3=27$, so area $=\frac{2}{3}\times 27=18$ (A1).

### Example 4: argue about a zero integral (2 marks)

A curve cuts the $x$-axis at $x=0$ and is symmetric about that point, with one half above the axis and one half below between $x=-1$ and $x=1$. Explain why $\int_{-1}^{1}f(x)\,dx=0$ but the total area is not zero.

1. The parts above and below the axis have equal size, so the signed areas cancel: the integral is $0$ (B1).
2. Total area is found by splitting at $x=0$ and taking moduli, giving twice the area of one part, which is positive (B1).

## Exam technique and mark-scheme wording

- "**Find the area** of the region enclosed by $\dots$" always demands a **positive** answer. "**Evaluate** $\int\dots$" allows a negative answer. Read the command word carefully.
- If the curve crosses the axis inside the interval, you must split. Mark schemes give a method mark for finding the root and then marks for each piece; a single evaluation across the root loses accuracy marks.
- Write the split clearly: "$\int_0^2 \dots$ gives $-\frac43$, so the area of that part is $\frac43$". Saying "take the modulus" is worth a mark when the question says "explain".
- When the limits are not given, find them from the intersection points of the curves or from where the curve meets the axis, and say so.
- Integration with respect to $y$: the area between a curve $x=g(y)$ and the $y$-axis is $\int x\,dy$ between the $y$-limits; use $y$ as the variable and do not mix it with $dx$.
- Exact answers are preferred: leave fractions, $\ln$ and $\pi$ exact unless a decimal accuracy is requested.
- An area cannot be negative. If your answer is negative, add "so the area is $\dots$" with the positive value.

## Common examiner mistakes

1. Giving a negative answer to a "find the area" question. Correct: take the modulus and state the area as positive.
2. Not splitting at the root where the curve crosses the axis. Correct: solve $f(x)=0$, split there, and add the positive pieces.
3. Adding signed integrals and thinking negative pieces cancel in an area calculation. Correct: only the evaluation of an integral cancels; total geometric area adds moduli.
4. Forgetting to convert $\sqrt{x}$ to $x^{1/2}$ before integrating. Correct: $\int \sqrt{x}\,dx=\frac23 x^{3/2}$.
5. Substituting the limits into $x$ instead of into the antiderivative. Correct: evaluate $F(b)-F(a)$.
6. Mixing up $dx$ and $dy$ in a region between a curve and the $y$-axis. Correct: for $x=g(y)$, integrate $x$ with respect to $y$ between the $y$-limits.
7. Dropping a factor from the antiderivative, e.g. $\int 4-x^2$ written as $4x-x^3$ instead of $4x-\frac{x^3}{3}$.
8. Leaving an area as a signed value when the question says "total area" or "area of the region". Correct: total area is the sum of positive parts.

## Self-check quiz

1. Find the area between $y=x^2$ and the $x$-axis from $x=0$ to $x=2$.
2. Find the area between $y=x^2-4$ and the $x$-axis from $x=-2$ to $x=2$.
3. Find the total area between $y=x(x-1)$ and the $x$-axis from $x=0$ to $x=2$.
4. Evaluate $\displaystyle \int_{-1}^1 x^3\,dx$ and explain what the result says about the two halves of the region.
5. Find the area between $y=\sqrt{x}$ and the $x$-axis from $x=1$ to $x=4$.
6. Find the area between $y=2-x$ and the $x$-axis from $x=0$ to $x=4$.
7. A region is bounded by $x=y^2$ and the $y$-axis between $y=0$ and $y=3$. Find its area.

```youtube
id: umiUmq5e05o
title: Area bounded by a curve above and below the x-axis (tutorial 3) : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\left[\frac{x^3}{3}\right]_0^2=\frac{8}{3}$.

2. The curve lies below the axis for $-2<x<2$: $\int_{-2}^2 (x^2-4)\,dx=\left[\frac{x^3}{3}-4x\right]_{-2}^2 = \left(\frac83-8\right)-\left(-\frac83+8\right)=-\frac{32}{3}$, so the area is $\frac{32}{3}$.

3. Root at $x=1$: $\int_0^1 (x^2-x)\,dx=\left[\frac{x^3}{3}-\frac{x^2}{2}\right]_0^1=\frac13-\frac12=-\frac16$, area $\frac16$; $\int_1^2 (x^2-x)\,dx=\left(\frac83-2\right)-\left(-\frac16\right)=\frac23+\frac16=\frac56$. Total $=\frac16+\frac56=1$.

4. $\left[\frac{x^4}{4}\right]_{-1}^1=\frac14-\frac14=0$. The two halves are equal in size; one is below the axis and one above, so the signed areas cancel.

5. $\left[\frac23 x^{3/2}\right]_1^4=\frac23(8-1)=\frac{14}{3}$.

6. The curve cuts the axis at $x=2$. $\int_0^2 (2-x)\,dx=\left[2x-\frac{x^2}{2}\right]_0^2=2$, and for $2$ to $4$ the integral is $0-(4-2)= -2$, area $2$. Total area $=4$.

7. With $x=y^2$: $\int_0^3 y^2\,dy=\left[\frac{y^3}{3}\right]_0^3=9$.
