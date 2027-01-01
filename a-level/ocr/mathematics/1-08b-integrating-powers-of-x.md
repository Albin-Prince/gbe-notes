**Specification:** OCR A Level Mathematics A H240 — 1.08b Integrating powers of x (Integration).

## What you need to know

Integrating a power of $x$ reverses the rule for differentiating one. To differentiate $x^n$ you multiply by the power and take one off the power; to integrate you do the reverse: **add one to the power and divide by the new power**. There is one exception, at $n = -1$, because adding one would give zero on the bottom.

**Analogy:** integrating a power is like undoing "multiply by $n$ and reduce the power by one". You add one to the power and divide by the new power. The single exception is $x^{-1}$, where the rule would divide by zero; that is the one whose answer is a logarithm.

### 1. The power rule

For any constant $n \ne -1$:

$$\int x^n\,dx = \frac{x^{n+1}}{n+1} + c.$$

The constant $c$ is the **constant of integration**. For $n = -1$:

$$\int \frac{1}{x}\,dx = \ln|x| + c, \qquad x \ne 0.$$

The modulus signs matter because $\frac{1}{x}$ exists for negative $x$ too.

### 2. Linearity

Integration works term by term, and constant multiples stay outside:

$$\int \left(a f(x) + b g(x)\right) dx = a\int f(x)\,dx + b\int g(x)\,dx,$$

where $a$ and $b$ are constants. So you integrate a polynomial by integrating each term and adding one constant $c$ at the end.

### 3. Preparing the integrand first

Before integrating, rewrite every term in the form $x^n$:

- roots: $\sqrt{x} = x^{1/2}$ and $\sqrt[n]{x^m} = x^{m/n}$;
- fractions: $\frac{1}{x^2} = x^{-2}$ and $\frac{1}{x^3} = x^{-3}$;
- brackets: expand products and brackets first, for example $(x+1)^2 = x^2 + 2x + 1$;
- single powers divided by powers: $\frac{x^3}{x} = x^2$ before integrating;
- constants: $\int k\,dx = kx + c$ because $k = kx^0$.

### 4. Method in numbered steps

1. Rewrite each term as a multiple of $x^n$ (use negative or fractional indices for fractions and roots).
2. Check for any $\frac{1}{x}$ term; integrate that to $\ln|x|$ separately.
3. Add one to each power and divide by the new power.
4. Add a single $+c$ at the end.
5. Check your answer by differentiating it; you should return to the integrand.

### 5. Checking by differentiating

If $\int f(x)\,dx = F(x) + c$, then $F'(x)$ must equal $f(x)$. For example, $F(x) = \frac{4}{3}x^{3/2} + c$ has $F'(x) = \frac{4}{3} \times \frac{3}{2} x^{1/2} = 2\sqrt{x}$. Checking turns, and catches, sign and fraction slips.

## Key terms

| Term | Meaning |
| --- | --- |
| Power rule for integration | $\int x^n\,dx = \frac{x^{n+1}}{n+1} + c$ for $n \ne -1$ |
| Constant of integration | The $+c$ added to an indefinite integral |
| Indefinite integral | Result with $+c$, no limits |
| Integrand | The expression being integrated |
| Exponent (index) | The power $n$ in $x^n$ |
| Linearity | Integrating term by term, keeping constants outside |
| Modulus | $|x|$; needed in $\ln|x|$ so negative $x$ is included |
| Natural logarithm | $\ln x$, the integral of $\frac{1}{x}$ |
| Fractional index | Power such as $\frac{1}{2}$ for $\sqrt{x}$ |
| Negative index | Power such as $-2$ for $\frac{1}{x^2}$ |

## Worked examples

### Example 1: polynomial (2 marks)

Find $\int (3x^2 - 2x + 5)\,dx$.

1. Integrate term by term: $x^3 - x^2 + 5x$ (M1).
2. Add the constant: $x^3 - x^2 + 5x + c$ (A1). Check: the derivative is $3x^2 - 2x + 5$.

### Example 2: negative powers (3 marks)

Find $\int \left(3x^2 - \frac{1}{x^2}\right) dx$.

1. Rewrite: $\int (3x^2 - x^{-2})\,dx$ (M1).
2. Integrate: $x^3 - \frac{x^{-1}}{-1} = x^3 + \frac{1}{x}$ (M1).
3. Add the constant: $x^3 + \frac{1}{x} + c$ (A1).

### Example 3: roots and a logarithm (3 marks)

Find $\int \left(2\sqrt{x} + \frac{3}{x}\right) dx$.

1. Rewrite: $\int (2x^{1/2} + \frac{3}{x})\,dx$ (M1).
2. Integrate: $2 \cdot \frac{x^{3/2}}{3/2} + 3\ln|x| = \frac{4}{3}x^{3/2} + 3\ln|x| + c$ (M1, A1).

### Example 4: expand first (3 marks)

Find $\int \frac{(x+1)^2}{x}\,dx$ for $x \ne 0$.

1. Expand: $\frac{x^2 + 2x + 1}{x} = x + 2 + \frac{1}{x}$ (M1).
2. Integrate: $\frac{x^2}{2} + 2x + \ln|x|$ (M1).
3. Add the constant: $\frac{x^2}{2} + 2x + \ln|x| + c$ (A1).

### Example 5: a curve through a point (3 marks)

The gradient of a curve is $6\sqrt{x}$ and the curve passes through $(1, 10)$. Find $y$.

1. $y = \int 6x^{1/2}\,dx = 6 \cdot \frac{x^{3/2}}{3/2} + c = 4x^{3/2} + c$ (M1, A1).
2. Substitute: $10 = 4(1) + c$, so $c = 6$ (M1).
3. $y = 4x^{3/2} + 6$.

## Exam technique and mark-scheme wording

- "Find $\int \ldots dx$": the method mark is for adding one to a power and dividing by the new power; the accuracy mark is for a correct, simplified answer with $+c$.
- Always include $+c$ for an indefinite integral; omitting it loses the accuracy mark.
- Rewrite roots and fractions as powers before integrating; an answer left with $\sqrt{x}$ is acceptable only if simplified correctly, and wrong indices lose the method mark.
- Use $\ln|x|$, not just $\ln x$, for $\int \frac{1}{x}\,dx$ — unless the question states $x > 0$, both forms are usually allowed in that case.
- "Show that …": simplify fully and check by differentiating; the printed form might use fractional or negative indices.
- "Given that the curve passes through …": integrate, then substitute to find $c$; do not forget it.
- Allow equivalent forms such as $-\frac{1}{x}$ and $x^{-1}$; do not accept $\frac{x^{-1}}{-1}$ left unsimplified when a simplified result is requested.
- AO2 marks come from linking the integral to gradient functions, curves through points or areas.

## Common examiner mistakes

1. Forgetting $+c$. Correct: add the constant to every indefinite integral.
2. Integrating $x^{-2}$ as $-\frac{1}{x}$ with the wrong sign: writing $-x^{-1}$ instead of $+x^{-1}$. Correct: $\frac{x^{-2+1}}{-2+1} = -x^{-1}$, so $\int(-x^{-2})\,dx = +x^{-1}$.
3. Trying to integrate $\frac{1}{x}$ with the power rule, getting $\frac{x^0}{0}$. Correct: $\int \frac{1}{x}\,dx = \ln|x| + c$.
4. Adding one to the power but forgetting to divide by the new power. Correct: divide by $n+1$.
5. Not rewriting roots and fractions as powers before integrating. Correct: write $x^{1/2}$, $x^{-2}$ first.
6. Dropping a constant multiple, e.g. $\int 6x^2\,dx = x^3$ instead of $2x^3$. Correct: keep the coefficient and divide by $n+1$, here $6/3 = 2$.
7. Mixing up differentiation and integration rules (taking one off the power instead of adding). Correct: integration raises the power.

## Self-check quiz

1. State $\int x^n\,dx$ for $n \ne -1$.
2. Find $\int 4x^3\,dx$.
3. Find $\int \left(x^2 + \frac{1}{x}\right) dx$.
4. Find $\int \left(6x^{-2} + 5\right) dx$.
5. Find $\int \left(3\sqrt{x} - \frac{2}{x^2}\right) dx$.
6. Find $\int \frac{x^2 + 4}{x^2}\,dx$.
7. The gradient of a curve is $2x + 1$ and the curve passes through $(2, 7)$. Find $y$.

```youtube
id: g-Aym5nJheM
title: An Introduction to Integration
channel: Maths Genie
```

## Self-check answers

1. $\frac{x^{n+1}}{n+1} + c$ (1 mark).
2. $x^4 + c$ (1 mark).
3. $\frac{x^3}{3} + \ln|x| + c$ (2 marks).
4. $\int (6x^{-2} + 5)\,dx = -6x^{-1} + 5x + c = -\frac{6}{x} + 5x + c$ (2 marks).
5. $3 \cdot \frac{2}{3}x^{3/2} - \left(-2x^{-1}\right) + c = 2x^{3/2} + \frac{2}{x} + c$ (2 marks).
6. $\int \left(1 + 4x^{-2}\right) dx = x - 4x^{-1} + c = x - \frac{4}{x} + c$ (2 marks).
7. $y = x^2 + x + c$; $7 = 4 + 2 + c$, so $c = 1$ and $y = x^2 + x + 1$ (2 marks).
