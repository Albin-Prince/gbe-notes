**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H3.

## What you need to know

A **definite integral** is a number. It is written
$$\int_a^b f(x)\,dx$$
and it measures the **signed area** between the curve $y=f(x)$ and the $x$-axis from $x=a$ to $x=b$. Area above the axis counts as positive; area below the axis counts as negative. The numbers $a$ and $b$ are the **limits**: $a$ is the lower limit and $b$ is the upper limit.

**Analogy:** a definite integral is like a bank statement for a car's journey. Distance travelled forward adds to the total and distance driven backward is recorded as negative. If you want the total distance (area) you must treat each reversal separately.

### 1. Evaluating a definite integral

The **Fundamental Theorem of Calculus** says: if $F'(x)=f(x)$, then
$$\int_a^b f(x)\,dx = F(b)-F(a).$$
Steps:

1. Find an antiderivative $F(x)$ of $f(x)$ using the standard integrals, for example $\int x^n\,dx=\frac{x^{n+1}}{n+1}$ for $n\ne -1$, $\int e^{kx}\,dx=\frac1k e^{kx}$, $\int \sin kx\,dx=-\frac1k\cos kx$ and $\int \cos kx\,dx=\frac1k\sin kx$.
2. Write $F(x)$ in square brackets with the limits, for example $\left[\frac{x^3}{3}\right]_1^2$.
3. Substitute the upper limit, then subtract the value at the lower limit: $F(b)-F(a)$.
4. Do **not** write $+c$: the same constant appears in $F(b)$ and $F(a)$ and cancels.

### 2. Useful properties

- $\int_a^a f(x)\,dx=0$.
- Reversing the limits changes the sign: $\int_b^a f(x)\,dx=-\int_a^b f(x)\,dx$.
- Splitting the interval: $\int_a^c f(x)\,dx=\int_a^b f(x)\,dx+\int_b^c f(x)\,dx$.
- Constant multiples and sums can be split: $\int_a^b \bigl(3f(x)+g(x)\bigr)\,dx=3\int_a^b f(x)\,dx+\int_a^b g(x)\,dx$.

### 3. Area under a curve

- If $f(x)\ge 0$ on $[a,b]$, the area is $\int_a^b f(x)\,dx$.
- If $f(x)\le 0$ on $[a,b]$, the integral is negative, so the area is $-\int_a^b f(x)\,dx$.
- If the curve crosses the $x$-axis inside the interval, find the roots, integrate each piece separately and take the size of each piece. Never integrate straight across a root and add the signed answers.

### 4. Area between two curves

If $f(x)\ge g(x)$ on $[a,b]$, the region between the graphs has area
$$A=\int_a^b \bigl(f(x)-g(x)\bigr)\,dx.$$
Steps:

1. Find where the curves meet by solving $f(x)=g(x)$; these give the limits.
2. Sketch both graphs to see which is above.
3. Integrate upper minus lower between the limits.
4. If the curves cross inside the region, split at each crossing point and add the sizes.

There is no formula sheet in AQA 7357, so the standard integrals and these area facts must be recalled.

## Key terms

| Term | Meaning |
| --- | --- |
| Definite integral | The number $\int_a^b f(x)\,dx$, the signed area between the curve and the $x$-axis |
| Limits | The values $a$ (lower) and $b$ (upper) marking the ends of the interval |
| Integrand | The function $f(x)$ being integrated |
| Antiderivative | A function $F$ with $F'(x)=f(x)$ |
| Fundamental Theorem of Calculus | The rule $\int_a^b f(x)\,dx=F(b)-F(a)$ |
| Signed area | Area counted positive above the $x$-axis and negative below it |
| Area under a curve | The positive area between the curve and an axis, found by integrating and taking the size |
| Area between curves | $\int_a^b (f-g)\,dx$ for the region bounded by $y=f(x)$ and $y=g(x)$ with $f\ge g$ |
| Region | The area enclosed between two curves or between a curve and a line |
| Intersection points | Points where two graphs meet; they give the limits for an enclosed area |
| Modulus | The size of a number, written $|x|$; used to turn a negative integral into a positive area |
| Root | A value of $x$ where $y=0$; a crossing point on the $x$-axis |

## Worked examples

### Example 1: evaluating a definite integral (4 marks)

Evaluate $\int_1^3 (x^2-2x)\,dx$.

1. Integrate term by term: $\int (x^2-2x)\,dx=\frac{x^3}{3}-x^2$ (M1).
2. Write the limits: $\left[\frac{x^3}{3}-x^2\right]_1^3$ (M1).
3. At $x=3$: $\frac{27}{3}-9=9-9=0$. At $x=1$: $\frac13-1=-\frac23$ (A1).
4. Subtract: $0-\left(-\frac23\right)=\frac23$ (A1).

### Example 2: area below the axis (4 marks)

Find the area enclosed by the curve $y=x^2-3x$ and the $x$-axis between $x=0$ and $x=3$.

1. Roots are $x=0$ and $x=3$. Between them $x^2-3x$ is negative, so the integral gives a negative balance (B1).
2. Integrate: $\int_0^3 (x^2-3x)\,dx=\left[\frac{x^3}{3}-\frac{3x^2}{2}\right]_0^3$ (M1).
3. Evaluate: $\frac{27}{3}-\frac{27}{2}=9-13.5=-4.5$ (A1).
4. The area is positive: area $=|-4.5|=4.5$ square units (A1).

### Example 3: area between two curves (5 marks)

Find the area of the region enclosed by $y=x^2$ and $y=2x$.

1. Solve $x^2=2x$: $x^2-2x=0$, so $x=0$ and $x=2$. Limits are $0$ and $2$ (M1).
2. Between $0$ and $2$ the line is above the parabola, for example at $x=1$: $2>1$. So integrate $2x-x^2$ (M1).
3. $\int_0^2 (2x-x^2)\,dx=\left[x^2-\frac{x^3}{3}\right]_0^2$ (M1).
4. At $x=2$: $4-\frac83=\frac43$. At $x=0$: $0$ (A1).
5. Area $=\frac43$ square units (A1).

### Example 4: splitting at a sign change (5 marks)

Find the total area enclosed between $y=x^3-4x$ and the $x$-axis.

1. Roots: $x(x^2-4)=0$, so $x=-2,0,2$ (M1).
2. Antiderivative: $\frac{x^4}{4}-2x^2$ (M1).
3. From $-2$ to $0$: value at $0$ is $0$; value at $-2$ is $4-8=-4$. Integral $=0-(-4)=4$ (A1).
4. From $0$ to $2$: value at $2$ is $4-8=-4$; integral $=-4-0=-4$ (A1).
5. Total area $=|4|+|-4|=8$ square units (A1).

## Exam technique and mark-scheme wording

- Show the bracket with the limits, e.g. $\left[\frac{x^3}{3}\right]_0^2$. The first method mark M1 is for an antiderivative; the A1 is for correct evaluation.
- Write "area $=\left|\int_a^b f(x)\,dx\right|$" or "the integral is negative, so the area is $4.5$". A bare negative number given as an area loses the final mark.
- For an enclosed region, state "the curves meet where $f(x)=g(x)$" and solve to get the limits. The mark scheme gives a mark for correct limits.
- When a curve crosses the axis inside the interval, say "split at $x=0$" and show both integrals. Integrating straight across gives zero and no area mark.
- Keep an eye on accuracy: give an exact fraction or surd unless the question asks for a decimal. If a decimal is asked for, give it to the stated number of decimal places or significant figures.
- Units: areas are in square units. Write "square units" or the given context unit.
- Check the sign: for a single curve above the axis the answer must be positive. A negative result is a warning that the curve is below the axis or the limits are reversed.
- The command word "evaluate" means show the integration and the substitution of limits; "find the area" means give a positive area with correct limits.

## Common examiner mistakes

1. Writing $+c$ in a definite integral. Correct: $c$ cancels, so leave it out.
2. Reversing the limits or subtracting upper from lower. Correct: $F(b)-F(a)$, upper limit first.
3. Giving a negative value as an area. Correct: take the modulus, or split at the root and add the positive pieces.
4. Integrating straight across a root and adding the signed results. Correct: split at each root and take the size of each piece.
5. Forgetting to find the intersection points before an area between curves, and using the wrong limits. Correct: solve $f(x)=g(x)$ first.
6. Integrating upper minus lower in the wrong order. Correct: sketch, check a test point, and integrate the curve that is higher minus the curve that is lower.
7. Mis-integrating a power: writing $\int x^2\,dx=\frac{x^2}{2}$. Correct: $\frac{x^{n+1}}{n+1}$, so $\frac{x^3}{3}$.
8. Leaving roots as $x^{1/2}$ and mis-integrating. Correct: rewrite as a power first, $\int x^{1/2}\,dx=\frac23 x^{3/2}$.

## Self-check quiz

1. Evaluate $\int_0^2 (3x^2+2x)\,dx$.
2. Evaluate $\int_1^2 \frac1x\,dx$.
3. Find the area between $y=x^2$, the $x$-axis, and the lines $x=0$ and $x=3$.
4. Find the area enclosed between $y=4-x^2$ and the $x$-axis.
5. Find the area enclosed by $y=x^2$ and $y=x$ between $x=0$ and $x=1$.
6. Find the area enclosed between $y=x^2$ and $y=4$.
7. A curve has $y=x^2-4$ on $0\le x\le 3$. Find the total area between the curve and the $x$-axis.
8. Given $\int_0^3 f(x)\,dx=10$ and $\int_3^5 f(x)\,dx=-4$, find $\int_0^5 f(x)\,dx$ and the total area between the graph of $f$ and the $x$-axis if $f$ has no other sign change.

```youtube
id: CLfl_qbzckg
title: A-Level Maths: H3-02 [Integration: Finding the Exact Area under a Curve]
channel: TLMaths
```

```youtube
id: T3McJeGuAiw
title: Area under and between Curves by Integration | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\left[x^3+x^2\right]_0^2=(8+4)-0=12$. (2 marks)
2. $\left[\ln x\right]_1^2=\ln2-\ln1=\ln2$. (2 marks)
3. $\left[\frac{x^3}{3}\right]_0^3=9$. Area $=9$ square units. (2 marks)
4. Roots $x=\pm2$; $\int_{-2}^2 (4-x^2)\,dx=\left[4x-\frac{x^3}{3}\right]_{-2}^2$. Upper: $8-\frac83=\frac{16}{3}$; lower: $-8+\frac83=-\frac{16}{3}$; difference $\frac{32}{3}$. Area $=\frac{32}{3}$ square units. (3 marks)
5. On $[0,1]$, $x\ge x^2$; $\int_0^1 (x-x^2)\,dx=\frac12-\frac13=\frac16$. (3 marks)
6. Curves meet at $x=\pm2$; the line is above: $\int_{-2}^2 (4-x^2)\,dx=\frac{32}{3}$. (3 marks)
7. Root at $x=2$. On $[0,2]$: $\int_0^2(x^2-4)\,dx=\left[\frac{x^3}{3}-4x\right]_0^2=\frac83-8=-\frac{16}{3}$. On $[2,3]$: at $3$, $9-12=-3$; at $2$, $-\frac{16}{3}$; integral $=-3+\frac{16}{3}=\frac73$. Total area $=\frac{16}{3}+\frac73=\frac{23}{3}$. (4 marks)
8. $\int_0^5 f\,dx=10+(-4)=6$. If there is one sign change at $x=3$, the total area is $|10|+|-4|=14$. (2 marks)
