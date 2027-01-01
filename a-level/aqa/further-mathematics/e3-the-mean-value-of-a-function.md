**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E3.

## What you need to know

**Analogy:** imagine pouring the water under a wavy curve into a rectangular tank of the same width; the water levels out to one flat height. That height is the mean value of the function.

The **mean value** of a function on an interval is the average height of its graph over that interval. For a constant function the average height is obvious. For a curve it is the single height whose rectangle has the same **area** as the region between the curve and the $x$-axis.

### 1. The formula

For a function $f(x)$ that is continuous on $[a,b]$:

$$\bar f=\frac{1}{b-a}\int_a^b f(x)\,dx$$

Here $[a,b]$ is the interval (with $a<b$), $\int_a^b f(x)\,dx$ is the signed area under the curve, and $b-a$ is the width of the interval. Dividing area by width gives a height. That is why the answer has the same units as $f$.

Write the $b-a$ as a division, not a midpoint of the interval.

### 2. Method (numbered steps)

1. Write down the interval $[a,b]$ and the formula.
2. Find the antiderivative $F(x)$ of $f(x)$ and apply the limits: $\int_a^b f(x)\,dx=F(b)-F(a)$.
3. Subtract the lower limit value from the upper limit value. If the region is below the $x$-axis this integral is negative.
4. Divide by $b-a$.
5. Simplify, and give the answer exactly or to the accuracy asked.

### 3. Reading the answer

- If the curve is mostly above the $x$-axis, $\bar f$ is positive; if it is mostly below, $\bar f$ is negative.
- The mean value can equal a value that $f(x)$ never takes (for example a discontinuous function), but for a **continuous** function there is always at least one point $c$ in $[a,b]$ where $f(c)=\bar f$. This is the **mean value theorem for integrals**.
- Do not confuse the mean value of the function with the mean of a finite list of numbers. You are averaging infinitely many values using integration.
- If $f$ is a speed in m/s and $x$ is time in s, the mean value is a speed in m/s, not a distance.

### 4. Trigonometric functions

- Over a full period, the signed area of $\sin x$ or $\cos x$ is zero, so the mean value of $\sin x$ or $\cos x$ over a full period is **0**.
- Over a half-period the region stays above (or below) the axis, so the mean value is not zero. For $\sin x$ on $[0,\pi]$ the mean is $\frac{2}{\pi}$.
- For $\sin^2 x$ or $\cos^2 x$ use $\sin^2 x=\frac{1}{2}(1-\cos 2x)$; the mean over a full period is $\frac{1}{2}$.
- Always check that the interval length matches (or is a whole number of) periods before saying the mean is zero.

### 5. Link to improper integrals

If the interval is infinite, replace it by a limit, for example the mean over $[1,b]$ is $\frac{1}{b-1}\int_1^b f(x)\,dx$, then let $b\to\infty$ if the question asks. Work with the limit before evaluating.

## Key terms

| Term | Meaning |
| --- | --- |
| Mean value | $\bar f=\frac{1}{b-a}\int_a^b f(x)\,dx$: the average height of a curve on $[a,b]$ |
| Signed area | The definite integral $\int_a^b f(x)\,dx$, negative where the curve is below the axis |
| Interval | The closed interval $[a,b]$ with width $b-a$ |
| Continuous function | A function with no breaks or jumps on the interval |
| Mean value theorem for integrals | A continuous $f$ takes its mean value at some point $c$ in $[a,b]$ |
| Antiderivative | A function $F$ with $F'(x)=f(x)$, used to evaluate the integral |
| Full period | For $\sin x$ and $\cos x$ this is $2\pi$ radians (or $360^\circ$) |
| Half-period | For $\sin x$ this is $[0,\pi]$, where the curve stays above the axis |
| Limit of an interval | Taking $b\to\infty$ when the region is unbounded |
| Average speed | An example of a mean value: $\frac{1}{T}\int_0^T v(t)\,dt$ |
| Rectangle of equal area | Width $b-a$, height $\bar f$: area equals the region under the curve |
| Exact form | An answer left as a fraction, surd or multiple of $\pi$ rather than a decimal |

## Worked examples

### Example 1

Find the mean value of $f(x)=x^2$ on $[0,3]$.

1. $[a,b]=[0,3]$, so $b-a=3$, and $\bar f=\frac{1}{3}\int_0^3 x^2\,dx$. (M1)
2. $\int_0^3 x^2\,dx=\left[\frac{x^3}{3}\right]_0^3=\frac{27}{3}-0=9$. (M1 A1)
3. $\bar f=\frac{1}{3}\times 9=3$. (A1)

**Answer:** the mean value is $3$.

### Example 2

Find the mean value of $f(x)=\sqrt{x}$ on $[0,4]$, and find the value of $x$ in $[0,4]$ where $f(x)$ equals this mean.

1. Write $\sqrt{x}=x^{1/2}$. Then $\bar f=\frac{1}{4}\int_0^4 x^{1/2}\,dx$. (M1)
2. $\int_0^4 x^{1/2}\,dx=\left[\frac{2}{3}x^{3/2}\right]_0^4=\frac{2}{3}\times 8=\frac{16}{3}$. (M1 A1)
3. $\bar f=\frac{1}{4}\times\frac{16}{3}=\frac{4}{3}$. (A1)
4. Set $\sqrt{c}=\frac{4}{3}$ and square: $c=\frac{16}{9}\approx 1.78$, which lies in $[0,4]$. (M1 A1)

**Answer:** mean value $\frac{4}{3}$; it is reached at $x=\frac{16}{9}$.

### Example 3

Find the mean value of $f(x)=2\sin x$ on $[0,\pi]$. Give the exact answer.

1. $\bar f=\frac{1}{\pi-0}\int_0^\pi 2\sin x\,dx=\frac{1}{\pi}\int_0^\pi 2\sin x\,dx$. (M1)
2. The antiderivative of $2\sin x$ is $-2\cos x$, so the integral is $\left[-2\cos x\right]_0^\pi=-2\cos\pi-(-2\cos 0)$. (M1)
3. $\cos\pi=-1$ and $\cos 0=1$, so the integral is $-2(-1)+2=2+2=4$. (A1)
4. $\bar f=\frac{4}{\pi}\approx 1.27$. (A1)

**Answer:** the mean value is $\frac{4}{\pi}$.

### Example 4

Find the mean value of $f(x)=\frac{1}{x}$ on $[1,e]$. Give the exact answer and a decimal to 3 significant figures.

1. The interval width is $e-1$, so $\bar f=\frac{1}{e-1}\int_1^e\frac{1}{x}\,dx$. (M1)
2. $\int_1^e\frac{1}{x}\,dx=\left[\ln x\right]_1^e=\ln e-\ln 1=1-0=1$. (M1 A1)
3. $\bar f=\frac{1}{e-1}\approx 0.582$. (A1)

**Answer:** $\frac{1}{e-1}\approx 0.582$.

## Exam technique and mark-scheme wording

- "Find the mean value of $f(x)$ on the interval $[a,b]$" is a standard 3- or 4-mark question: one mark for the integral, one for the antiderivative with limits, one for dividing by $b-a$, one for the final answer.
- Show the division by $b-a$ explicitly, for example $\bar f=\frac{1}{4}\int_0^4\ldots$; do not just quote the integral and drop the factor.
- If the question says "give your answer in exact form", leave fractions, $\ln$, $e$ or $\pi$ in the answer. If it says "to 3 significant figures", give one decimal value.
- "Show that the mean value is $k$" questions: work through the integral and division, then state the result matches.
- AO2 questions ask for interpretation: for example "the mean speed over the journey" is the mean value of $v(t)$ over the time interval.
- AO3 questions may link to improper integrals: write the upper limit as a variable and take the limit, and say "the integral converges to ..." when the limit is finite.

## Common examiner mistakes

1. **Forgetting to divide by $b-a$** and giving the integral itself as the mean. Divide by the width every time.
2. **Using the wrong width**: $b-a$ is the interval length, not $b$ and not the midpoint.
3. **Saying the mean of $\sin x$ is always zero**: it is zero only over a whole number of full periods on a symmetric interval. On $[0,\pi]$ it is $\frac{2}{\pi}$.
4. **Dropping a negative sign for regions below the axis**: the signed area is negative there, so the mean value is negative too.
5. **Giving the antiderivative of $\sqrt{x}$ as $\frac{1}{2}x^{1/2}$ or $2x^{3/2}$**: it is $\frac{2}{3}x^{3/2}$.
6. **Mixing degrees and radians**: in calculus with trig functions the angle is in radians, so $\pi$ is used for the period.
7. **Confusing the mean value with the average rate of change**: the average rate of change uses $f'(x)$ or the ratio $\frac{f(b)-f(a)}{b-a}$; the mean value uses the integral.

## Self-check quiz

1. Find the mean value of $f(x)=x^2$ on $[0,3]$.
2. Find the mean value of $f(x)=\sin x$ on $[0,2\pi]$.
3. Find the mean value of $f(x)=\sin x$ on $[0,\pi]$, in exact form.
4. Find the mean value of $f(x)=\frac{1}{x}$ on $[1,e]$, to 3 significant figures.
5. Find the mean value of $f(x)=2\sin x$ on $[0,\pi]$, in exact form.
6. For $f(x)=x^2$ on $[0,3]$, find the value of $c$ in $[0,3]$ where $f(c)$ equals the mean value.
7. Find the mean value of $f(x)=\sin^2 x$ on $[0,2\pi]$.
8. Find the mean value of $f(x)=e^{2x}$ on $[0,1]$, to 3 significant figures.

```youtube
id: OxNTH8c_1nY
title: A-Level Further Maths E3-01 Mean Value: Introducing the Mean Value of a Function
channel: TLMaths
```

## Self-check answers

1. $\frac{1}{3}\int_0^3 x^2\,dx=\frac{1}{3}\left[\frac{x^3}{3}\right]_0^3=\frac{1}{3}\times 9=3$. (M1 A1 A1)
2. Over a full period $\int_0^{2\pi}\sin x\,dx=[-\cos x]_0^{2\pi}=-1-(-1)=0$, so the mean is $\frac{0}{2\pi}=0$. (M1 A1)
3. $\frac{1}{\pi}\int_0^\pi\sin x\,dx=\frac{1}{\pi}[-\cos x]_0^\pi=\frac{1}{\pi}(1+1)=\frac{2}{\pi}$. (M1 A1 A1)
4. $\frac{1}{e-1}\int_1^e\frac{1}{x}\,dx=\frac{1}{e-1}[\ln x]_1^e=\frac{1}{e-1}\approx 0.582$. (M1 A1 A1)
5. $\frac{1}{\pi}\int_0^\pi 2\sin x\,dx=\frac{1}{\pi}[-2\cos x]_0^\pi=\frac{1}{\pi}(2+2)=\frac{4}{\pi}$. (M1 A1 A1)
6. Mean value is $3$ (from question 1), so $c^2=3$ and $c=\sqrt3\approx 1.73$, which lies in $[0,3]$. (M1 A1)
7. Use $\sin^2 x=\frac{1}{2}(1-\cos 2x)$: $\int_0^{2\pi}\frac{1}{2}(1-\cos 2x)\,dx=\left[\frac{x}{2}-\frac{\sin 2x}{4}\right]_0^{2\pi}=\pi$. Mean $=\frac{\pi}{2\pi}=\frac{1}{2}$. (M1 A1 A1)
8. $\frac{1}{1-0}\int_0^1 e^{2x}\,dx=\left[\frac{e^{2x}}{2}\right]_0^1=\frac{e^2-1}{2}\approx 3.19$. (M1 A1 A1)
