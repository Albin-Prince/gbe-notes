**Specification:** OCR A Level Mathematics A H240 — 1.08d Definite integrals (Integration).

## What you need to know

A **definite integral** is a number. It is the **signed area** between the curve $y=f(x)$ and the $x$-axis from $x=a$ to $x=b$. "Signed" means area above the axis counts positive and area below the axis counts negative. We write it as

$$\int_a^b f(x)\,dx$$

The numbers $a$ and $b$ are the **limits**: $a$ is the lower limit and $b$ is the upper limit.

The key link to differentiation is the **fundamental theorem of calculus**. If $F$ is any function with $F'(x)=f(x)$ (an **antiderivative** of $f$), then

$$\int_a^b f(x)\,dx = F(b) - F(a)$$

In shorthand we write this as $\left[F(x)\right]_a^b$, which means "write $F$ with $b$, write $F$ with $a$, then subtract".

**Analogy:** a definite integral works like a trip meter in a car. The antiderivative $F$ is like the reading on an odometer (total distance travelled so far), and the integral is like the trip reading for one journey: end reading minus start reading. It does not matter where you say the odometer started counting (the $+c$); subtracting the two readings cancels it.

### Why there is no $+c$

The indefinite integral $\int f(x)\,dx$ is a family $F(x)+c$, because many functions have the same derivative. In a definite integral the constant cancels:

$$\big(F(b)+c\big) - \big(F(a)+c\big) = F(b) - F(a)$$

So a definite integral is a single number, and you do not write "$+c$".

### Standard antiderivatives you need

For $n \ne -1$:

$$\int x^n\,dx = \frac{x^{n+1}}{n+1} + c$$

The other results are

$$\int e^{kx}\,dx = \frac{1}{k}e^{kx} + c, \qquad \int \frac{1}{x}\,dx = \ln|x| + c$$

$$\int \sin kx\,dx = -\frac{1}{k}\cos kx + c, \qquad \int \cos kx\,dx = \frac{1}{k}\sin kx + c$$

All angles in these trigonometric results must be in **radians**.

### Steps to evaluate a definite integral

1. Rewrite the integrand so every term is a power of $x$, or a standard form in the table above (split a fraction into separate terms, expand brackets).
2. Find one antiderivative $F(x)$ term by term. Do not add $+c$.
3. Put the antiderivative in square brackets with the limits: $\left[F(x)\right]_a^b$.
4. Substitute the upper limit $b$ first, then subtract the value at the lower limit $a$: $F(b)-F(a)$. Keep brackets around the lower value.
5. Simplify. Give an exact answer unless a degree of accuracy is asked for.

### Signed area and properties

- If the curve is **below** the $x$-axis the integral is negative. That is expected: it is the signed area, not the length of a region.
- Swapping the limits changes the sign: $\displaystyle \int_a^b f(x)\,dx = -\int_b^a f(x)\,dx$.
- Splitting at a point $c$ is allowed: $\displaystyle \int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx$.
- Identical limits give zero: $\displaystyle \int_a^a f(x)\,dx = 0$.
- Integration is linear: constants can be pulled out and sums split, e.g. $\int_a^b (3f(x)+2g(x))\,dx = 3\int_a^b f(x)\,dx + 2\int_a^b g(x)\,dx$.
- $f$ must be continuous on the interval and its derivative must exist there; a graph with a vertical asymptote between the limits cannot be treated this way.

## Key terms

| Term | Meaning |
| --- | --- |
| Definite integral | The signed area $\int_a^b f(x)\,dx$, a single number |
| Limits | The values $a$ (lower) and $b$ (upper) of the integration |
| Integrand | The function $f(x)$ being integrated |
| Antiderivative | A function $F$ with $F'(x)=f(x)$ |
| Fundamental theorem of calculus | Area is found as $F(b)-F(a)$ for an antiderivative $F$ |
| Signed area | Area above the $x$-axis positive, below negative |
| Square-bracket notation | $\left[F(x)\right]_a^b$ means $F(b)-F(a)$ |
| Lower/upper value | $F(a)$ and $F(b)$ substituted into the antiderivative |
| Constant of integration | The $+c$ that cancels in a definite integral |
| Radians | The angle unit needed for the trigonometric integrals |
| Continuous | A curve with no break or asymptote in the interval |
| Linearity | $\int (3f+2g) = 3\int f + 2\int g$ |

## Worked examples

### Example 1: a polynomial (3 marks)

Evaluate $\displaystyle \int_1^3 (x^2+2x)\,dx$.

1. Antiderivative: $F(x)=\dfrac{x^3}{3}+x^2$ (M1 for integrating both terms).
2. At the upper limit: $F(3)=\dfrac{27}{3}+9=18$ (M1).
3. At the lower limit: $F(1)=\dfrac{1}{3}+1=\dfrac{4}{3}$ (A1 for correct limit use).
4. Subtract: $18-\dfrac{4}{3}=\dfrac{54-4}{3}=\dfrac{50}{3}$.

So the integral is $\dfrac{50}{3}\approx 16.7$ (to 3 s.f.).

### Example 2: a trigonometric integral (3 marks)

Evaluate $\displaystyle \int_0^{\pi/2}\cos x\,dx$.

1. Use radians: the antiderivative of $\cos x$ is $\sin x$ (M1).
2. $\left[\sin x\right]_0^{\pi/2}=\sin\dfrac{\pi}{2}-\sin 0$ (M1).
3. $\sin\dfrac{\pi}{2}=1$ and $\sin 0=0$, so the answer is $1$ (A1).

Check with radians on the calculator, not degrees.

### Example 3: signed area below the axis (3 marks)

Evaluate $\displaystyle \int_0^2 (x^2-3x)\,dx$ and explain why the answer is negative.

1. Antiderivative: $F(x)=\dfrac{x^3}{3}-\dfrac{3x^2}{2}$ (M1).
2. $F(2)=\dfrac{8}{3}-6=-\dfrac{10}{3}$; $F(0)=0$ (M1).
3. Integral $=-\dfrac{10}{3}$. On $0<x<2$, $x^2-3x=x(x-3)<0$, so the curve lies below the $x$-axis and the signed area is negative (A1).

### Example 4: splitting a sum and a reciprocal (3 marks)

Evaluate $\displaystyle \int_1^2 \left(3x^2+\frac{1}{x}\right)dx$.

1. Antiderivative: $F(x)=x^3+\ln|x|$ (M1). One antiderivative is enough; no $c$.
2. $F(2)=8+\ln 2$, $F(1)=1+\ln 1=1$ (M1).
3. Answer: $8+\ln 2-1=7+\ln 2$ (A1), exactly $7+\ln 2 \approx 7.69$ to 3 s.f.

## Exam technique and mark-scheme wording

- "**Evaluate**" or "**Find** $\int_a^b \dots dx$" wants the number, not a formula with $+c$. Writing "$+c$" in a definite integral can cost an accuracy mark if it is left in the final answer.
- "**Show that** $\int_a^b f(x)\,dx=\frac{p}{q}$" means work from the integral towards the given answer. Show the antiderivative and the substitution of both limits: the M1 is for the antiderivative, A1 for the final value.
- Write the square brackets and the limits explicitly in your working, e.g. $\left[\frac{x^3}{3}\right]_1^2$. The step "upper value minus lower value" is a visible method mark.
- "**Give your answer in exact form**" means leave $\pi$, $e$ and $\ln$ answers exact (e.g. $7+\ln 2$); only convert to a decimal if asked for "3 significant figures" or "a degree of accuracy".
- For trig functions the mark scheme assumes **radians**. Check the calculator is in radian mode; if the question uses degrees it will say so.
- A negative value is not a mistake unless the question asks for an **area**. "Evaluate the integral" accepts a negative number when the region is below the axis; "find the area" needs the positive value.
- Do not write "$F(a)-F(b)$": the order is upper limit value minus lower limit value.
- If a term is not integrable in one line (e.g. a product), Simplify or use a later technique first — an incorrect split of $\frac{1}{x(x+1)}$ as $\frac{1}{x}-\frac{1}{x+1}$ needs a proper check by recombining the fractions.

## Common examiner mistakes

1. Writing $+c$ in the answer to a definite integral. Correct: a definite integral is a number, so no $+c$.
2. Substituting the limits the wrong way round. Correct: $F(b)-F(a)$, upper limit first.
3. Forgetting the factor $\frac{1}{k}$ when integrating $e^{kx}$, $\sin kx$ or $\cos kx$. Correct: $\int e^{2x}\,dx=\frac12 e^{2x}+c$.
4. Working in degrees for trig integrals. Correct: use radians; $\sin\frac{\pi}{2}=1$ comes from radian input.
5. Treating a negative integral as an error. Correct: state that the curve is below the axis, so the signed area is negative.
6. Splitting $\frac{1}{x^2}$ wrongly. Correct: write $x^{-2}$, and its antiderivative is $-x^{-1}=-\frac{1}{x}$.
7. Forgetting $|x|$ in $\ln|x|$ when the limits are negative, or writing $\ln(-2)$ and claiming an error. Correct: $\ln|x|$ handles negative inputs; the antiderivative of $\frac1x$ is undefined at $x=0$, so $0$ must not lie between the limits.
8. Cancelling an $x$ that is added to a number, e.g. treating $\frac{x+1}{x}$ as $1+1$. Correct: $\frac{x+1}{x}=1+\frac{1}{x}$ before integrating.

## Self-check quiz

1. Evaluate $\displaystyle \int_0^1 (3x^2+2)\,dx$.
2. Evaluate $\displaystyle \int_1^2 \frac{1}{x}\,dx$, giving the exact value.
3. Evaluate $\displaystyle \int_0^{\pi}\sin x\,dx$.
4. Evaluate $\displaystyle \int_0^2 (x^3-2x)\,dx$ and say whether the region is above or below the $x$-axis.
5. Given $\displaystyle \int_1^5 f(x)\,dx=12$, write down the value of $\displaystyle \int_5^1 f(x)\,dx$.
6. Evaluate $\displaystyle \int_0^1 \left(e^{2x}+\frac{1}{x+1}\right)dx$ in exact form.
7. A student writes $\displaystyle \int_1^3 2x\,dx = \left[x^2+c\right]_1^3 = 9+c-(1+c)$. Explain why the $c$ does not matter, and finish the calculation.

```youtube
id: TiaeowRIw68
title: Definite Integration | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\left[x^3+2x\right]_0^1 = (1+2)-0 = 3$.

2. $\left[\ln|x|\right]_1^2 = \ln 2-\ln 1 = \ln 2$ (exact).

3. $\left[-\cos x\right]_0^{\pi} = -\cos\pi -(-\cos 0) = 1+1 = 2$ (radians).

4. Antiderivative $\frac{x^4}{4}-x^2$; value at $2$ is $4-4=0$, at $0$ is $0$, so the integral is $0$. On $0<x<2$, $x^3-2x=x(x^2-2)$ is negative for $0<x<\sqrt2$ and positive for $\sqrt2<x<2$; the two signed areas cancel.

5. $\displaystyle \int_5^1 f(x)\,dx = -\int_1^5 f(x)\,dx = -12$.

6. $\left[\frac12 e^{2x}+\ln|x+1|\right]_0^1 = \left(\frac12 e^2+\ln 2\right)-\left(\frac12+\ln 1\right) = \frac12(e^2-1)+\ln 2$.

7. The same constant $c$ is added to both $F(3)$ and $F(1)$, so it cancels when the two values are subtracted: $9+c-(1+c)=8$. The value is $8$.
