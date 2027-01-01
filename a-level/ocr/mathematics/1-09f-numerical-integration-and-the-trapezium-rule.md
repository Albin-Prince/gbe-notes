**Specification:** OCR A Level Mathematics A H240 — 1.09f Numerical integration and the trapezium rule (Numerical methods).

## What you need to know

A **definite integral** $\int_a^b y\,dx$ measures the (signed) area between the curve $y=f(x)$, the $x$-axis and the lines $x=a$ and $x=b$. When no exact antiderivative is available (for example $\int_0^1 e^{-x^2}\,dx$), or when the function is known only from data, we approximate the area numerically. The **trapezium rule** does this by cutting the area into equal-width strips and approximating each strip by a trapezium.

**Analogy:** imagine measuring the area of a curved flower bed with straight planks of equal width laid side by side across it. Each plank's top edge is straight, so it slightly over- or under-fills the curved edge, but the sum of the plank areas is a good estimate. Use thinner planks (more strips) and the straight edges follow the curve more closely.

### 1. The trapezium rule

Divide $[a,b]$ into $n$ strips of equal width

$$h=\frac{b-a}{n}.$$

The strip edges are at $x_0=a,\ x_1=a+h,\ \ldots,\ x_n=b$, and their heights are $y_0=f(a),\ y_1=f(x_1),\ \ldots,\ y_n=f(b)$. There are $n$ strips and $n+1$ **ordinates** (heights). Each strip is a trapezium of area $\frac h2(y_i+y_{i+1})$, so adding them gives the **trapezium rule**:

$$\int_a^b y\,dx\approx\frac h2\left[y_0+y_n+2\left(y_1+y_2+\cdots+y_{n-1}\right)\right].$$

- $y_0$ and $y_n$ (the first and last ordinates) are taken **once**.
- Every interior ordinate $y_1,\ldots,y_{n-1}$ is **doubled**.
- The result is the approximate area; its unit is the unit of $y$ times the unit of $x$.

### 2. Method steps

1. Write down $n$, $a$, $b$ and compute $h=\dfrac{b-a}{n}$. Check: $n$ strips give $n+1$ ordinates.
2. Make a table of $x$ and $y$: list $x_0=a$, then add $h$ each time until $x_n=b$; evaluate $y=f(x)$ at each to at least 4 d.p. (more than the final accuracy). Use radians if $f$ involves trigonometric functions.
3. Write the bracket: $y_0+y_n+2(y_1+\cdots+y_{n-1})$.
4. Multiply by $\dfrac h2$.
5. Round the final answer to the required accuracy (usually 3 d.p. or 3 s.f.) and give it with a statement of what it estimates.
6. State whether the estimate is an **overestimate** or an **underestimate** and give a reason (Section 3).

### 3. Overestimates and underestimates

The trapezium rule joins consecutive points on the curve with **straight chords**:

- If the curve is **convex** (concave upwards, $f''(x)>0$) on the interval, each chord lies **above** the curve, so the trapezium rule **overestimates** the integral.
- If the curve is **concave** (concave downwards, $f''(x)<0$), each chord lies **below** the curve, so the rule **underestimates**.
- If the curve is a straight line, the chords lie exactly on the curve and the rule gives the exact value.

Show the sign of $f''$ or describe the shape ("the curve is concave down on $[0,\frac{\pi}{2}]$") to justify the direction of the error. This is a reasoning mark.

### 4. Improving the estimate and error

- More strips (smaller $h$) makes the chords shorter, so the estimate generally gets closer to the true value; the estimate is exact for straight-line functions for any $n$.
- You can compare estimates with $n$ and $2n$ strips: the differences give a rough idea of the error.
- If the true value is known (by exact integration), the error is $|\text{estimate}-\text{true}|$, and the percentage error is $\frac{|\text{error}|}{\text{true}}\times 100\%$.
- Rounding error from too few decimal places in the table can also affect the answer; keep 4 d.p. or more in the table.

### 5. Bounds using rectangles

For a **monotonic** function on $[a,b]$, sums of rectangles give **bounds** on the integral:

- If $f$ is **increasing** on $[a,b]$: the sum of left-endpoint rectangles $\sum h\,y_{i-1}$ is a **lower bound**, and the sum of right-endpoint rectangles $\sum h\,y_i$ is an **upper bound**.
- If $f$ is **decreasing** on $[a,b]$: the left-endpoint sum is an upper bound and the right-endpoint sum is a lower bound.

The trapezium rule estimate lies between these two rectangle sums (it is their average), so it is closer to the true value than either.

## Key terms

| Term | Meaning |
| --- | --- |
| Trapezium rule | Estimate of $\int_a^b y\,dx$ by summing trapezium strips: $\frac h2[y_0+y_n+2(\text{interior }y\text{s})]$ |
| Strip | One trapezium of the approximation, width $h$ |
| Strip width $h$ | $\frac{b-a}{n}$ for $n$ equal strips |
| Ordinate | A function value $y_i$ at a strip edge; $n+1$ ordinates for $n$ strips |
| Overestimate | Estimate greater than the true value (convex curve) |
| Underestimate | Estimate less than the true value (concave curve) |
| Convex | Curving upwards, $f''(x)>0$ |
| Concave | Curving downwards, $f''(x)<0$ |
| Chord | Straight line joining two points on the curve |
| Lower/upper bound | Values known to be below/above the true integral (rectangle sums) |
| Percentage error | $|\text{estimate}-\text{true}|/\text{true}\times100\%$ |
| Discretisation error | Error caused by replacing the curve by straight chords |

## Worked examples

### Example 1: trapezium rule with 4 strips (6 marks)

Use the trapezium rule with 4 strips to estimate $\int_0^2\sqrt{x+1}\,dx$. Give your answer to 3 decimal places and state whether it is an overestimate or underestimate.

1. $h=\dfrac{2-0}{4}=0.5$ (B1).
2. Table to 4 d.p.:

| $x$ | 0 | 0.5 | 1 | 1.5 | 2 |
| --- | --- | --- | --- | --- | --- |
| $y=\sqrt{x+1}$ | 1 | 1.2247 | 1.4142 | 1.5811 | 1.7321 |

3. Bracket: $y_0+y_4+2(y_1+y_2+y_3)=1+1.7321+2(1.2247+1.4142+1.5811)=2.7321+8.4400=11.1721$ (M1).
4. Estimate $=\dfrac{0.5}{2}\times 11.1721=2.793$ (3 d.p.) (M1 A1).
5. $y=(x+1)^{1/2}$ has $y''=-\tfrac14(x+1)^{-3/2}<0$ on $[0,2]$ (M1), so the curve is concave (down) and each chord lies below it: the estimate is an **underestimate** (A1).
6. Check: exact value $=\frac23(3\sqrt3-1)=2.797$ (3 d.p.), indeed slightly above 2.793.

### Example 2: overestimate for a convex curve (4 marks)

Use the trapezium rule with $n=2$ strips to estimate $\int_0^1x^2\,dx$, and show that the estimate is an overestimate.

1. $h=\frac{1-0}{2}=0.5$; $y_0=0$, $y_1=0.25$, $y_2=1$ (M1).
2. Estimate $=\frac{0.5}{2}[0+1+2(0.25)]=0.25\times1.5=0.375$ (M1 A1).
3. Exact value $=\left[\frac{x^3}{3}\right]_0^1=\frac13=0.333\ldots$; and $y''=2>0$ (convex, curving upwards), so the chords lie above the curve and the estimate is an overestimate (A1).

### Example 3: reciprocal function (5 marks)

Use the trapezium rule with 4 strips to estimate $\int_1^3\dfrac1x\,dx$, giving the answer to 3 d.p. Compare with the exact value $\ln 3$.

1. $h=\frac{3-1}{4}=0.5$; $y$ values at $x=1,1.5,2,2.5,3$: $1,\ 0.6667,\ 0.5,\ 0.4,\ 0.3333$ (M1).
2. Bracket $=1+0.3333+2(0.6667+0.5+0.4)=1.3333+3.1333=4.4667$ (M1).
3. Estimate $=\frac{0.5}{2}\times4.4667=1.1167\approx1.117$ (3 d.p.) (A1).
4. Exact value $\ln 3=1.0986$ (3 d.p.); error $=1.1167-1.0986=0.0181$, a percentage error of about $1.65\%$ (M1 A1).
5. The estimate is above the exact value because $y=1/x$ is convex on $[1,3]$ ($y''=2/x^3>0$). More strips would reduce the error.

### Example 4: explaining a difference (2 marks)

A student uses the trapezium rule with 2 strips to estimate $\int_0^{\pi/2}\sin x\,dx$ and gets $0.948$. The exact value is $1$. Explain why the estimate is lower.

1. On $[0,\frac{\pi}{2}]$ the sine curve is concave downwards ($y''=-\sin x<0$) (M1), so the straight chords lie below the curve, making the trapezium estimate an underestimate (A1).
2. (To improve it, use more strips; the error comes from the straight-line approximation, not from rounding.)

## Exam technique and mark-scheme wording

- "Use the trapezium rule with $n$ strips": show $h$, the ordinate values (a table is clearest), the bracket with interior ordinates doubled, and the final answer. M1 for the correct structure with $h$, A1 for the answer.
- "Give your answer to 3 decimal places / 3 significant figures": keep at least 4 decimal places in the table values, then round the final answer as asked.
- "State, with a reason, whether your answer is an overestimate or underestimate": write "overestimate because the curve is convex ($y''>0$) on the interval, so the chords lie above the curve". Give the shape and the link to the chords/area; "it is an overestimate because it is too big" earns nothing.
- "Explain how to improve the estimate": more strips (smaller $h$), because shorter chords follow the curve more closely. Do not accept "use a better calculator" or "use more accurate values" as the improvement asked for.
- Units: if $y$ and $x$ are real quantities, give the integral's units (for example m/s × s = m) and state what the integral represents.
- Trigonometric functions must be evaluated in radians when the limits are in radians; check the calculator mode.

## Common examiner mistakes

1. Using the wrong number of ordinates: $n$ strips need $n+1$ values of $y$; a common slip is $n$ values for $n$ strips.
2. Forgetting to double the interior ordinates, or doubling the first and last as well. Correct: $\frac h2[y_0+y_n+2(y_1+\cdots+y_{n-1})]$.
3. Computing $h$ wrongly as $\frac{b-a}{n-1}$ or multiplying the bracket by $h$ instead of $\frac h2$.
4. Evaluating $y$ to 2–3 d.p. before adding, causing errors in the answer; keep 4 d.p. or more.
5. Saying "overestimate" when the curve is concave down (it is then an underestimate), or giving the wrong reason without linking the chords to the curve.
6. Using degrees in the calculator when the limits are radians (or the reverse).
7. Giving the answer with no accuracy statement, or giving too many figures.
8. Claiming that a bigger answer is always an overestimate: the sign of the error depends on convexity, not on the size of $h$ alone.

## Self-check quiz

1. State the trapezium rule formula with $n$ strips of width $h$ for $\int_a^b y\,dx$.
2. For $\int_0^2\sqrt{x+1}\,dx$ with 4 strips, write down $h$ and the five ordinates to 4 d.p.
3. Calculate the trapezium rule estimate for $\int_0^1x^2\,dx$ with 2 strips, and say whether it is an overestimate or underestimate.
4. A curve is concave downwards on $[a,b]$. Is the trapezium estimate an overestimate or underestimate? Give a reason.
5. Why is the trapezium rule exact for a straight-line function, whatever $n$ is?
6. For an increasing function $f$ on $[a,b]$, which rectangle sum gives an upper bound on $\int_a^b f\,dx$?
7. State two ways to make a trapezium rule estimate more accurate.

```youtube
id: 3zueEN_CSOQ
title: A-Level Maths: I3-03 Numerical Integration: Introducing the Trapezium Rule
channel: TLMaths
```

## Self-check answers

1. $\int_a^b y\,dx\approx\dfrac h2[y_0+y_n+2(y_1+\cdots+y_{n-1})]$ with $h=\dfrac{b-a}{n}$ (B1 B1).
2. $h=0.5$ (B1); $y_0=1$, $y_1=1.2247$, $y_2=1.4142$, $y_3=1.5811$, $y_4=1.7321$ (M1 A1).
3. $h=0.5$, estimate $=\frac{0.5}{2}[0+1+2(0.25)]=0.375$ (M1 A1); overestimate since $x^2$ is convex and chords lie above the curve (B1).
4. Underestimate (B1); chords lie below a concave-down curve (B1).
5. The chords join points on a straight line and lie exactly on it, so each trapezium is exactly the area of the strip (B1 B1).
6. The right-endpoint rectangle sum $\sum h\,y_i$ (with $y_i=f(x_i)$, right edges of strips) (B1).
7. Use more strips (smaller $h$) and/or reduce rounding by keeping more decimal places in the table; (allow: compare with the exact value to check) (B1 B1).
