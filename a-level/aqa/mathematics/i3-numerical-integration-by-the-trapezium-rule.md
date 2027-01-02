**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, I3.

## What you need to know

**Analogy:** integration finds the exact area of a curved shape. The trapezium rule covers the same shape with a row of straight-sided strips. The answer is not exact, but the strips are easy to add up.

**1. Why a numerical method?** A definite integral $\int_a^b y\,dx$ is the area under a curve. You can find it exactly by integrating. Some functions have no simple integral (for example $e^{x^2}$), and sometimes you only have a table of measured values. Then you estimate the area by adding the areas of simpler shapes.

**2. The trapezium.** A trapezium has two parallel sides and straight top and bottom edges. Its area is
$$\text{area}=\frac{a+b}{2}\times h,$$
where $a$ and $b$ are the lengths of the parallel sides and $h$ is the distance between them. Split the interval from $x=a$ to $x=b$ into $n$ strips of equal width $h$. Each strip is a trapezium whose parallel sides are the heights of the curve at its two ends.

**3. The trapezium rule.** Let $y_0$ be the height at the lower limit, $y_n$ the height at the upper limit, and $y_1,\dots,y_{n-1}$ the heights at the interior dividing lines. Then
$$\int_a^b y\,dx\approx\frac{h}{2}\Bigl[y_0+y_n+2\left(y_1+y_2+\cdots+y_{n-1}\right)\Bigr],\qquad h=\frac{b-a}{n}.$$
The formula is **not** given in the exam. The first and last ordinates (the end heights) are counted once. Every interior ordinate is counted twice, because each interior height is a side of two neighbouring strips.

**4. Method.**

1. Find $h=\dfrac{b-a}{n}$. Change the number of strips only by changing $n$.
2. Make a table of $x$ and $y$ from $x=a$ to $x=b$ in steps of $h$. Use radians for any trigonometric function.
3. Keep at least 4 significant figures in every ordinate.
4. Substitute into the formula, doubling every interior ordinate.
5. Give the answer to the accuracy asked for and, if asked, say whether it is an over-estimate or an under-estimate.

**5. Over- and under-estimates.** Each strip replaces the curve by the straight chord joining its two ends. A curve that bends upwards (concave up) lies below its chords, so the strips stick out above the curve: the rule **over-estimates**. A curve that bends downwards (concave down) lies above its chords, so the rule **under-estimates**. This comes from the second derivative: $y''>0$ means concave up, and $y''<0$ means concave down on the interval. If the concavity changes, you cannot tell in advance; compare with a sketch or an exact value.

**6. Improving accuracy.** More strips give a better estimate, because each chord follows the curve for a shorter distance. For a smooth curve, doubling $n$ roughly quarters the error. Keep the arithmetic exact for as long as you can, and round only the final answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Numerical integration | Estimating a definite integral without finding an antiderivative |
| Trapezium rule | Estimate of $\int_a^b y\,dx$ from the sum of $n$ trapezium areas |
| Strip width $h$ | Step between neighbouring ordinates, $h=\frac{b-a}{n}$ |
| Ordinate | A height $y_i$ of the curve at one dividing line $x_i$ |
| Interior ordinate | An ordinate between the two ends, $y_1,\dots,y_{n-1}$, which is doubled in the formula |
| End ordinate | $y_0$ or $y_n$, the height at $a$ or $b$, counted once |
| Concave up | $y''>0$ on the interval; chords lie above the curve, so the rule over-estimates |
| Concave down | $y''<0$ on the interval; chords lie below the curve, so the rule under-estimates |
| Over-estimate | A numerical answer that is larger than the exact value |
| Under-estimate | A numerical answer that is smaller than the exact value |
| Radians | The angle unit to use with trigonometric functions in this rule |
| Trapezium | Quadrilateral with one pair of parallel sides; area $\frac{a+b}{2}h$ |

## Worked examples

### Example 1 (4 marks)

Use the trapezium rule with four strips to estimate $\displaystyle\int_0^2 \frac{1}{1+x^2}\,dx$. Give the answer to 3 decimal places.

**Solution:**
1. $h=\dfrac{2-0}{4}=0.5$ (M1).
2. Ordinates:
   - $x=0$: $y_0=1$
   - $x=0.5$: $y_1=\dfrac{1}{1+0.25}=0.8$
   - $x=1$: $y_2=\dfrac{1}{2}=0.5$
   - $x=1.5$: $y_3=\dfrac{1}{3.25}=0.3077$
   - $x=2$: $y_4=\dfrac{1}{5}=0.2$

   Writing all five ordinates correctly earns (A1).
3. Substitute:
   $$\int_0^2 \frac{1}{1+x^2}\,dx\approx\frac{0.5}{2}\bigl[1+0.2+2(0.8+0.5+0.3077)\bigr]$$ (M1).
4. $=0.25\bigl[1.2+2(1.6077)\bigr]=0.25(4.4154)=1.104$ to 3 decimal places (A1).

### Example 2 (5 marks)

Use the trapezium rule with (a) 2 strips and (b) 4 strips to estimate $\displaystyle\int_0^{\pi}\sin x\,dx$. State whether each estimate is an over-estimate or an under-estimate.

**Solution:**
(a) With $n=2$, $h=\frac{\pi}{2}$ and the ordinates are $y_0=\sin 0=0$, $y_1=\sin\frac{\pi}{2}=1$, $y_2=\sin\pi=0$ (M1).
$$\int_0^{\pi}\sin x\,dx\approx\frac{\pi/2}{2}\bigl[0+0+2(1)\bigr]=\frac{\pi}{2}\approx1.571$$ (A1).

(b) With $n=4$, $h=\frac{\pi}{4}$ and the ordinates are $0$, $\sin\frac{\pi}{4}=0.7071$, $1$, $0.7071$, $0$ (M1).
$$\int_0^{\pi}\sin x\,dx\approx\frac{\pi/4}{2}\bigl[0+0+2(0.7071+1+0.7071)\bigr]=\frac{\pi}{8}(4.8284)\approx1.896$$ (A1).

On $0\le x\le\pi$, $\sin x$ is concave down, so every chord lies below the curve. Both answers are under-estimates, and the 4-strip answer is closer to the exact value $2$ (B1).

### Example 3 (4 marks)

A car's speed $v$ m s$^{-1}$ is recorded every 2 seconds.

| $t$ (s) | 0 | 2 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- | --- |
| $v$ (m s$^{-1}$) | 0 | 5.2 | 9.1 | 12.0 | 14.5 |

Use the trapezium rule to estimate the distance travelled in the 8 seconds.

**Solution:**
1. There are 4 strips, so $h=2$ and the ordinates are the recorded speeds (M1).
2. Distance $=\int_0^8 v\,dt\approx\frac{2}{2}\bigl[0+14.5+2(5.2+9.1+12.0)\bigr]$ (M1).
3. $=1\bigl[14.5+2(26.3)\bigr]=14.5+52.6=67.1$ (A1).
4. The estimated distance is $67.1$ m (A1, units in context).

### Example 4 (4 marks)

Use the trapezium rule with $h=0.25$ to estimate $\displaystyle\int_1^2\sqrt{x^3+1}\,dx$, giving the answer to 3 decimal places. State, with a reason, whether it is an over-estimate or an under-estimate.

**Solution:**
1. The ordinates at $x=1,1.25,1.5,1.75,2$ are $1.41421$, $1.71847$, $2.09165$, $2.52178$, $3$ (M1, rounded to at least 4 s.f.).
2. $$\int_1^2\sqrt{x^3+1}\,dx\approx\frac{0.25}{2}\bigl[1.41421+3+2(1.71847+2.09165+2.52178)\bigr]$$ (M1).
3. $=0.125\bigl[4.41421+12.66380\bigr]=0.125(17.07801)=2.135$ (A1).
4. For $f(x)=(x^3+1)^{1/2}$, $f''(x)=\dfrac{0.75x^4+3x}{(x^3+1)^{3/2}}>0$ on $[1,2]$, so the curve is concave up; the chords lie above the curve and the estimate is an over-estimate (B1).

## Exam technique and mark-scheme wording

- Show the formula or the substitution with the numbers filled in. A common mark scheme gives M1 for $\frac{h}{2}[\dots]$ with the correct doubling pattern, even if a later slip changes the final value.
- State $h$ clearly. Write "With $n=4$, $h=\frac{2-0}{4}=0.5$" rather than only listing a table.
- A table of ordinates is accepted as working. Show at least 4 significant figures in every $y$ value; rounding to 1 or 2 decimal places can lose the accuracy mark.
- For an over- or under-estimate question, the mark is for the **reason**: name the concavity ($y''>0$ or $y''<0$) or say "the chords lie above/below the curve". The words "over-estimate" or "under-estimate" alone may earn nothing extra.
- If the question says "give the answer to 3 decimal places", round at the end only.
- Use radians for expressions such as $\sin x$, $\cos x$ or $\tan x$; check that your calculator is in radian mode.
- When the data is given in a table (as in Example 3), just use the recorded heights as the ordinates. Do not invent extra values.
- Marks for "use the trapezium rule" questions are usually: M1 for $h$ or the ordinate list, M1 for the correct structure with ends once and interior values doubled, A1 for the numerical answer.

## Common examiner mistakes

1. Using $h=b-a$ instead of $h=\frac{b-a}{n}$. Correct: divide the interval width by the number of strips.
2. Doubling the end ordinates as well as the interior ones. Correct: $y_0$ and $y_n$ appear once; only $y_1,\dots,y_{n-1}$ are doubled.
3. Adding one strip too many or too few. Correct: $n$ strips need $n+1$ ordinates.
4. Rounding ordinates to 1 or 2 decimal places before summing. Correct: keep at least 4 significant figures, round only the final answer.
5. Using degrees for a trigonometric ordinate such as $\sin\frac{\pi}{4}$. Correct: use radian mode.
6. Claiming "over-estimate" for a concave down curve. Correct: concave down means chords lie below the curve, so the rule under-estimates.
7. Calling an estimate exact. Correct: the trapezium rule is an approximation, unless the curve is a straight line.
8. Forgetting units in a context question. Correct: state the answer with the units of the integral, such as metres for a distance from a speed–time graph.

## Self-check quiz

1. State the strip width $h$ for $\int_1^5 f(x)\,dx$ using 8 strips.
2. Write out the trapezium rule formula for 6 strips in terms of $y_0,\dots,y_6$.
3. Use the trapezium rule with 2 strips to estimate $\int_0^2 \frac{1}{1+x^2}\,dx$.
4. A curve is concave down on $[a,b]$. Is the trapezium rule an over-estimate or an under-estimate?
5. Use the trapezium rule with 2 strips to estimate $\int_0^{\pi}\sin x\,dx$, and say whether it is over or under the exact value.
6. The values of $y$ at $x=0,1,2,3$ are $2,5,4,1$. Estimate $\int_0^3 y\,dx$ using the trapezium rule.
7. Why does doubling the number of strips usually improve the estimate?
8. Use the trapezium rule with 4 strips to estimate $\int_0^1 e^x\,dx$, and state whether the estimate is too high or too low.

```youtube
id: 3zueEN_CSOQ
title: A-Level Maths: I3-03 Numerical Integration: Introducing the Trapezium Rule
channel: TLMaths
```

```youtube
id: wn-ZhDtAVS0
title: A-Level Maths: I3-04 Numerical Integration: Examples of Using the Trapezium Rule
channel: TLMaths
```

## Self-check answers

1. $h=\frac{5-1}{8}=0.5$ (1 mark).
2. $\int_a^b y\,dx\approx\frac{h}{2}\bigl[y_0+y_6+2(y_1+y_2+y_3+y_4+y_5)\bigr]$ (2 marks).
3. $h=1$, ordinates $1$, $0.5$, $0.2$: $\frac{1}{2}[1+0.2+2(0.5)]=1.1$ (2 marks).
4. Under-estimate: the chords lie below a concave down curve (1 mark).
5. $h=\frac{\pi}{2}$, ordinates $0,1,0$: $\frac{\pi}{4}[0+0+2(1)]=\frac{\pi}{2}\approx1.571$. It is an under-estimate (concave down curve; exact value 2) (2 marks).
6. $h=1$: $\frac{1}{2}[2+1+2(5+4)]=\frac{1}{2}(21)=10.5$ (2 marks).
7. With more strips each chord follows the curve over a shorter distance, so the area error is smaller (roughly quarters when $n$ doubles for a smooth curve) (1 mark).
8. $h=0.25$; ordinates $1$, $1.28403$, $1.64872$, $2.11700$, $2.71828$. Estimate $=\frac{0.25}{2}[1+2.71828+2(1.28403+1.64872+2.11700)]=0.125(13.81778)=1.727$. The curve is concave up, so the estimate is too high (exact $e-1=1.718$) (3 marks).
