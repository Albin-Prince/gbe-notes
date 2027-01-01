**Specification:** OCR A Level Mathematics A H240 — 1.07l Differentiating standard functions with the chain rule (Differentiation).

## What you need to know

The chain rule is the rule for differentiating a function of a function, written $f(g(x))$: an "outer" function applied to an "inner" function. You differentiate the outer function, leave the inner function alone, then multiply by the derivative of the inner function. This note applies it to powers, exponentials, logarithms and trigonometric functions so that you can differentiate expressions such as $e^{x^2}$, $\ln(3x+1)$ and $\sin(5x)$ at speed.

**Analogy:** the chain rule is like converting currency through two banks. To find how fast your money grows in pounds when the exchange rate depends on dollars, you multiply the rate in dollars by the dollars-per-pound rate — one "rate" multiplies the other. Here the two rates are the derivative of the outer function and the derivative of the inner function.

### 1. The chain rule in three forms

1. Function notation: if $y=f(g(x))$, then $\frac{dy}{dx}=f'(g(x))\,g'(x)$.
2. Leibniz notation: if $y=f(u)$ and $u=g(x)$, then $\frac{dy}{dx}=\frac{dy}{du}\cdot\frac{du}{dx}$.
3. Words: derivative of the outside, times derivative of the inside.

### 2. The method for any composite function

1. Identify the inner function $u=g(x)$ — the part inside the bracket, the power, the log or the trig function's argument.
2. Differentiate the outer function with respect to $u$, keeping $u$ in place.
3. Differentiate the inner function with respect to $x$.
4. Multiply the two results together.
5. Simplify and write in the original variable.

### 3. Standard results with an inner function

For a differentiable function $u$ of $x$:

$$\frac{d}{dx}\left(u^n\right)=n u^{n-1}\frac{du}{dx} \qquad \frac{d}{dx}\left(e^{u}\right)=e^{u}\frac{du}{dx}$$

$$\frac{d}{dx}\left(\ln u\right)=\frac{1}{u}\frac{du}{dx} \qquad \frac{d}{dx}\left(\sin u\right)=\cos u\frac{du}{dx}$$

$$\frac{d}{dx}\left(\cos u\right)=-\sin u\frac{du}{dx} \qquad \frac{d}{dx}\left(\tan u\right)=\sec^2 u\frac{du}{dx}$$

Here $\frac{du}{dx}$ is the derivative of the inside. When $u$ is linear, $u=ax+b$, $\frac{du}{dx}=a$, which recovers the rules for $e^{ax+b}$, $\sin ax$ and so on.

### 4. Common inner functions and their derivatives

| Inner function $u$ | $\frac{du}{dx}$ |
| --- | --- |
| $3x+1$ | $3$ |
| $x^2$ | $2x$ |
| $x^2+4x$ | $2x+4$ |
| $\sin x$ | $\cos x$ |
| $\ln x$ | $\frac{1}{x}$ |

### 5. Where it is needed

- Powers: $(2x+3)^5$, $\sqrt{x^2+1}=(x^2+1)^{1/2}$, $\frac{1}{(3x-1)^2}=(3x-1)^{-2}$.
- Exponentials: $e^{3x^2}$, $e^{\sin x}$.
- Logarithms: $\ln(4x-1)$, $\ln(x^2+1)$, $\ln(\cos x)$ where the inside is positive.
- Trigonometry: $\sin(2x^2)$, $\cos^3 x = (\cos x)^3$, $\tan(4x-1)$.
- Rates of change: if $V$ depends on $r$ and $r$ depends on $t$, then $\frac{dV}{dt}=\frac{dV}{dr}\cdot\frac{dr}{dt}$ — the same chain rule, used with time.

### 6. What can go wrong

The two commonest slips are forgetting the inner derivative and applying the rule inside-out (differentiating the inside and leaving the outside alone). Always write the inner function down separately as $u$ before you start; it makes the structure visible and earns method marks.

## Key terms

| Term | Meaning |
| --- | --- |
| Chain rule | Rule for differentiating a composite function $f(g(x))$ |
| Composite function | A function where one function is substituted into another |
| Inner function | The function inside the bracket, power or argument, $g(x)$ |
| Outer function | The function applied to the inner function, $f$ |
| Leibniz notation | Notation $\frac{dy}{dx}$ that shows the derivative as a ratio of changes |
| Differentiable | Having a well-defined derivative at a point or on an interval |
| Connected rates of change | Two or more quantities changing with time, linked by the chain rule |
| Standard derivative | Derivative of a basic function such as $\sin u$, $e^u$ or $\ln u$ |
| Domain restriction | A condition on $x$ for the function to exist, e.g. $u>0$ for $\ln u$ |
| Rate of change | Derivative with respect to time, such as $\frac{dV}{dt}$ |

## Worked examples

### Example 1: power with a quadratic inside (3 marks)

Differentiate $y=(3x^2+1)^4$.

1. Inner $u=3x^2+1$, so $\frac{du}{dx}=6x$ (M1).
2. Outer $u^4$ differentiates to $4u^3$ (M1).
3. $\frac{dy}{dx}=4(3x^2+1)^3\cdot6x=24x(3x^2+1)^3$ (M1, A1).

### Example 2: exponential and logarithm (4 marks)

Differentiate $y=e^{x^2}+\ln(4x-1)$.

1. For $e^{x^2}$, the inner derivative is $2x$, so $\frac{d}{dx}(e^{x^2})=2x e^{x^2}$ (M1, A1).
2. For $\ln(4x-1)$, the inner derivative is $4$, so $\frac{d}{dx}\ln(4x-1)=\frac{4}{4x-1}$ (M1, A1).
3. Total: $\frac{dy}{dx}=2x e^{x^2}+\frac{4}{4x-1}$ (A1).

### Example 3: trigonometry with a square inner function (3 marks)

Differentiate $y=\sin(2x^2)$.

1. Inner $u=2x^2$ has $\frac{du}{dx}=4x$ (M1).
2. Outer sin differentiates to $\cos u$ (M1).
3. $\frac{dy}{dx}=4x\cos(2x^2)$ (A1).

### Example 4: connected rates of change (3 marks)

The radius of a circle grows at $0.2$ cm/s. Find the rate of increase of the area when the radius is $5$ cm.

1. $A=\pi r^2$, so $\frac{dA}{dr}=2\pi r$ (M1).
2. Chain rule: $\frac{dA}{dt}=\frac{dA}{dr}\cdot\frac{dr}{dt}=2\pi r\cdot0.2$ (M1).
3. At $r=5$: $\frac{dA}{dt}=2\pi(5)(0.2)=2\pi\approx6.3$ cm²/s (A1).

## Exam technique and mark-scheme wording

- Write down the inner function and its derivative; this is usually a method mark and protects against slips.
- For "differentiate with respect to $x$", leave the answer in the original variable, not in $u$.
- With $e^{f(x)}$, $\sin f(x)$, $\cos f(x)$, $\ln f(x)$, quote the general chain-rule form then substitute $f(x)$.
- "Show that the derivative is..." means the target is given; show the inner derivative and the multiplication explicitly.
- In connected-rates questions, write the chain rule formula with the required rate as the subject before substituting numbers, and give units in the answer.
- Give units from the context: if $A$ is in cm² and $t$ in s, $\frac{dA}{dt}$ is in cm²/s.
- When a logarithm appears, state any condition on the domain ($u>0$) only if the question asks for it; otherwise compute normally.
- Fractional and negative powers inside the chain rule still follow the same rule: $e.g.$ $\frac{d}{dx}\sqrt{x^2+1}=\frac{1}{2}(x^2+1)^{-1/2}\cdot2x=\frac{x}{\sqrt{x^2+1}}$.

## Common examiner mistakes

1. Forgetting the inner derivative. Correct: multiply by $\frac{du}{dx}$ every time.
2. Differentiating the inside and forgetting to differentiate the outside. Correct: outside first with inside unchanged, then times the inner derivative.
3. Applying the power rule to $e^{x^2}$ as if it were $x^2e$. Correct: $2x e^{x^2}$.
4. Writing $\frac{d}{dx}\ln(3x+5)=\frac{3}{3x+5}$ as $\frac{1}{3x+5}$ or vice versa. Correct: the inner derivative is $3$, so the answer is $\frac{3}{3x+5}$.
5. In connected rates, inverting the chain rule: using $\frac{dr}{dt}=\frac{dV}{dt}\frac{dV}{dr}$ instead of $\frac{dV}{dt}=\frac{dV}{dr}\frac{dr}{dt}$. Correct: multiply by the two derivatives so the units cancel correctly.
6. Losing the minus sign for $\cos u$. Correct: $\frac{d}{dx}(\cos u)=-\sin u\cdot\frac{du}{dx}$.
7. Substituting the inner derivative at a point too early in a "find the value" question. Correct: differentiate first, then substitute.
8. Forgetting that $\ln u$ requires $u>0$ when the question involves a restricted domain.

## Self-check quiz

1. State the chain rule in function notation and in Leibniz notation.
2. Differentiate $y=(5x-2)^3$.
3. Differentiate $y=e^{4x^2}$.
4. Differentiate $y=\ln(x^2+3)$.
5. Differentiate $y=\cos(3x)$ and $y=\tan(2x^2)$.
6. The volume of a sphere is $V=\frac{4}{3}\pi r^3$. Given $\frac{dr}{dt}=0.1$ cm/s, find $\frac{dV}{dt}$ when $r=2$ cm.
7. Explain the order of operations in the chain rule in words.

```youtube
id: Ri2RAkZb0qg
title: Differentiation - The Chain Rule
channel: Maths Genie
```

## Self-check answers

1. $y=f(g(x))\Rightarrow \frac{dy}{dx}=f'(g(x))g'(x)$; and $\frac{dy}{dx}=\frac{dy}{du}\cdot\frac{du}{dx}$ (1 mark each).
2. Inner $5x-2$, derivative $5$; $\frac{dy}{dx}=3(5x-2)^2\cdot5=15(5x-2)^2$ (M1, A1).
3. Inner derivative $8x$; $\frac{dy}{dx}=8x e^{4x^2}$ (M1, A1).
4. $\frac{dy}{dx}=\frac{2x}{x^2+3}$ (M1, A1).
5. $\frac{d}{dx}\cos(3x)=-3\sin(3x)$ (M1, A1); for $\tan(2x^2)$ the inner derivative is $4x$, so $\frac{dy}{dx}=4x\sec^2(2x^2)$ (M1, A1).
6. $\frac{dV}{dr}=4\pi r^2$ (M1); $\frac{dV}{dt}=4\pi r^2\cdot0.1$ (M1); at $r=2$, $\frac{dV}{dt}=4\pi(4)(0.1)=1.6\pi\approx5.0$ cm³/s (A1).
7. Differentiate the outside function with the inside unchanged, then multiply by the derivative of the inside (1 mark).
