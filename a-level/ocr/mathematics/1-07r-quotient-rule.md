**Specification:** OCR A Level Mathematics A H240 — 1.07r Quotient rule (Differentiation).

## What you need to know

The **quotient rule** tells you how to differentiate a function that is written as one function divided by another, such as $y = \frac{x}{x+1}$ or $y = \frac{\ln x}{x}$. The top is called the numerator $u$ and the bottom the denominator $v$, so $y = \frac{u}{v}$.

**Analogy:** think of a fraction as a tug-of-war. The numerator $u$ pulls the value up and the denominator $v$ pulls it down. When both change, the rate of change has one contribution from the changing top (divided by the bottom) and a second contribution from the changing bottom (with the opposite sign, divided by the bottom squared). The quotient rule is that tug-of-war written with derivatives.

### 1. The rule

If $y = \frac{u}{v}$ with $v \ne 0$, then

$$\frac{dy}{dx} = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}.$$

In words: **(bottom × derivative of top − top × derivative of bottom) ÷ bottom squared**. The minus sign and the order matter: the term with the derivative of the top comes first.

### 2. Special cases and shortcuts

- If the denominator is a constant, $v = k$, the rule gives $\frac{dy}{dx} = \frac{k u'}{k^2} = \frac{u'}{k}$, as expected.
- For $y = \frac{1}{v}$, the rule gives $-\frac{v'}{v^2}$. For example $\frac{d}{dx}\left(\frac{1}{x}\right) = -\frac{1}{x^2}$.
- If a numerator or denominator is a product or a composite function, use the product or chain rule to get its derivative before substituting.
- Anything that simplifies to a power, such as $\frac{x^3}{x} = x^2$, should be simplified before differentiating; do not use the quotient rule on it.

### 3. Method in numbered steps

1. Write down $u$ (top) and $v$ (bottom).
2. Differentiate each: find $\frac{du}{dx}$ and $\frac{dv}{dx}$, using the chain rule if needed.
3. Substitute into $\frac{v u' - u v'}{v^2}$.
4. Expand or simplify the numerator; do not cancel terms that are added or subtracted.
5. Factorise if a simplified form is asked for, and state any restriction on $x$ ($v \ne 0$).
6. Trigonometric derivatives need radians.

### 4. Derivatives you will need

| Function | Derivative |
| --- | --- |
| $x^n$ | $n x^{n-1}$ |
| $e^{kx}$ | $k e^{kx}$ |
| $\ln x$ | $\frac{1}{x}$ for $x > 0$ |
| $\sin kx$ | $k\cos kx$ |
| $\cos kx$ | $-k\sin kx$ |

## Key terms

| Term | Meaning |
| --- | --- |
| Quotient rule | $\frac{d}{dx}\left(\frac{u}{v}\right) = \frac{v u' - u v'}{v^2}$ |
| Numerator | The top function $u$ of the fraction |
| Denominator | The bottom function $v$ of the fraction |
| Quotient | The result of dividing one quantity by another |
| Derivative | The gradient function $\frac{dy}{dx}$ |
| Chain rule | Rule for differentiating a function of a function |
| Common factor | Factor taken out to simplify an expression |
| Stationary point | Point where the gradient is zero |
| Natural logarithm | $\ln x$, inverse of $e^x$ |
| Radians | Angle unit required for calculus with trigonometry |

## Worked examples

### Example 1: a simple rational function (2 marks)

Differentiate $y = \frac{x}{x+1}$.

1. $u = x$, $v = x+1$, so $u' = 1$ and $v' = 1$ (M1).
2. $\frac{dy}{dx} = \frac{(x+1)(1) - x(1)}{(x+1)^2} = \frac{1}{(x+1)^2}$ (A1).

### Example 2: numerator and denominator both quadratic or linear (3 marks)

Differentiate $y = \frac{2x+3}{x^2-1}$, $x \ne \pm 1$.

1. $u = 2x+3$, $v = x^2-1$, so $u' = 2$, $v' = 2x$ (M1).
2. $\frac{dy}{dx} = \frac{(x^2-1)(2) - (2x+3)(2x)}{(x^2-1)^2}$ (M1).
3. Simplify the numerator: $2x^2 - 2 - 4x^2 - 6x = -2x^2 - 6x - 2 = -2(x^2 + 3x + 1)$, so $\frac{dy}{dx} = \frac{-2(x^2+3x+1)}{(x^2-1)^2}$ (A1).

### Example 3: logarithm over x and a stationary point (4 marks)

Find the stationary point of $y = \frac{\ln x}{x}$ for $x > 0$.

1. $u = \ln x$, $v = x$, so $u' = \frac{1}{x}$ and $v' = 1$ (M1).
2. $\frac{dy}{dx} = \frac{x \cdot \frac{1}{x} - \ln x \cdot 1}{x^2} = \frac{1 - \ln x}{x^2}$ (A1).
3. Set $\frac{dy}{dx} = 0$: $1 - \ln x = 0$, so $x = e$ (M1).
4. Then $y = \frac{\ln e}{e} = \frac{1}{e}$, so the stationary point is $\left(e, \frac{1}{e}\right)$ (A1).

### Example 4: exponential over a linear function (3 marks)

Differentiate $y = \frac{e^x}{x+1}$, $x \ne -1$.

1. $u = e^x$, $v = x+1$, so $u' = e^x$, $v' = 1$ (M1).
2. $\frac{dy}{dx} = \frac{(x+1)e^x - e^x \cdot 1}{(x+1)^2}$ (M1).
3. Simplify: $\frac{e^x(x+1-1)}{(x+1)^2} = \frac{x e^x}{(x+1)^2}$ (A1).

### Example 5: a trigonometric quotient (3 marks)

Differentiate $y = \frac{\sin x}{x}$ for $x \ne 0$.

1. $u = \sin x$, $v = x$, so $u' = \cos x$, $v' = 1$ (M1).
2. $\frac{dy}{dx} = \frac{x\cos x - \sin x}{x^2}$ (M1, A1), with $x$ in radians.

## Exam technique and mark-scheme wording

- "Differentiate": the first method mark is usually for the correct quotient-rule form, including the minus sign and the square on the denominator. The accuracy mark is for the simplified derivative.
- Take care with the order: watch for the "top times derivative of bottom" term being written first (a common error). Writing $\frac{v u' - u v'}{v^2}$ avoids it.
- "Show that …" questions often need you to expand the numerator and collect terms, and sometimes to factorise. An unsimplified expression usually loses the last mark.
- "Find the stationary point(s)": set the numerator equal to zero (the denominator is never zero where the function is defined), then give both coordinates.
- "Find the gradient of the curve at the point …": substitute the $x$-value into the derivative; leave exact values with $e$, $\ln$, $\pi$ unrounded unless told otherwise.
- Allow an equivalent numerator such as $-2x^2 - 6x - 2$ or $-2(x^2+3x+1)$; do not accept a missing minus sign or a denominator that is not squared.
- AO2 marks come from linking the derivative to tangents, normals and stationary points.

## Common examiner mistakes

1. Reversing the numerator subtraction, writing $u v' - v u'$. Correct: the derivative of the top comes first, $v u' - u v'$.
2. Forgetting to square the denominator. Correct: divide by $v^2$, not by $v$.
3. Cancelling terms incorrectly, for example cancelling $(x+1)$ across a sum in the numerator. Correct: factorise and cancel factors, not terms joined by $+$ or $-$.
4. Using the quotient rule on a fraction that simplifies to a single power, such as $\frac{x^3}{x^2}$. Correct: simplify first, then differentiate.
5. Mixing up the derivatives of $\ln x$ and $e^x$. Correct: $\frac{d}{dx}\ln x = \frac{1}{x}$, $\frac{d}{dx}e^x = e^x$.
6. Missing a chain-rule factor in the denominator, such as $\frac{d}{dx}e^{2x} = 2e^{2x}$. Correct: include the inner derivative.
7. Using degrees in a trigonometric derivative. Correct: use radians, so $\frac{d}{dx}\sin x = \cos x$.

## Self-check quiz

1. State the quotient rule for $y = \frac{u}{v}$.
2. Differentiate $y = \frac{x}{x-3}$.
3. Differentiate $y = \frac{x^2}{x+1}$.
4. Differentiate $y = \frac{e^x}{x}$ for $x \ne 0$.
5. Find the stationary point of $y = \frac{\ln x}{x}$ for $x > 0$.
6. Differentiate $y = \frac{3x-1}{x^2+2}$.
7. Differentiate $y = \frac{\cos x}{x^2}$.

```youtube
id: ra30soZl5zU
title: Differentiation - The Quotient Rule
channel: Maths Genie
```

## Self-check answers

1. $\frac{dy}{dx} = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}$ (1 mark).
2. $\frac{(x-3)(1) - x(1)}{(x-3)^2} = \frac{-3}{(x-3)^2}$ (2 marks).
3. $\frac{(x+1)(2x) - x^2(1)}{(x+1)^2} = \frac{2x^2 + 2x - x^2}{(x+1)^2} = \frac{x^2 + 2x}{(x+1)^2} = \frac{x(x+2)}{(x+1)^2}$ (2 marks).
4. $\frac{x e^x - e^x}{x^2} = \frac{e^x(x-1)}{x^2}$ (2 marks).
5. $\frac{dy}{dx} = \frac{1 - \ln x}{x^2} = 0$ gives $x = e$; $y = \frac{1}{e}$, so the stationary point is $\left(e, \frac{1}{e}\right)$ (3 marks).
6. $\frac{(x^2+2)(3) - (3x-1)(2x)}{(x^2+2)^2} = \frac{3x^2 + 6 - 6x^2 + 2x}{(x^2+2)^2} = \frac{-3x^2 + 2x + 6}{(x^2+2)^2}$ (3 marks).
7. $\frac{x^2(-\sin x) - \cos x (2x)}{x^4} = \frac{-x\sin x - 2\cos x}{x^3}$ (after cancelling one $x$), with $x$ in radians (2 marks).
