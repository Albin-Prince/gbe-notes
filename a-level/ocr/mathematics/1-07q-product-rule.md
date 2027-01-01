**Specification:** OCR A Level Mathematics A H240 — 1.07q Product rule (Differentiation).

## What you need to know

The **product rule** tells you how to differentiate a function that is written as a product of two other functions, such as $y = x^2 \sin x$ or $y = e^x \ln x$. You cannot simply multiply the two derivatives together.

**Analogy:** think of the area of a rectangle whose length $u$ and width $v$ are both growing. In a tiny time interval both sides change a little, so the extra area is "length times the change in width" plus "width times the change in length" (the tiny corner piece is negligible). The product rule is exactly that sum written with derivatives.

### 1. The rule

If $y = u v$, where $u$ and $v$ are both functions of $x$, then

$$\frac{dy}{dx} = u\frac{dv}{dx} + v\frac{du}{dx}.$$

In the dash notation $(uv)' = u v' + v u'$. In words: **first times the derivative of the second, plus second times the derivative of the first**. The order of the two terms does not matter; both terms must be present.

### 2. When to use it

Use the product rule when the expression is a product of two clearly separate factors:

- a polynomial times a trigonometric function, e.g. $x^2 \sin x$;
- a polynomial times a logarithm, e.g. $x^3 \ln x$;
- an exponential times any other function, e.g. $e^{2x} \cos x$;
- two trigonometric factors, e.g. $\sin x \cos x$;
- a product of three factors: treat it as $(uv)w$ and apply the rule twice, or use $u(vw)' + vw\,u'$.

If a factor is a constant multiple, such as $5x^2 \sin x$, leave the constant outside: $\frac{d}{dx}(5 x^2 \sin x) = 5 \times \frac{d}{dx}(x^2 \sin x)$.

### 3. Method in numbered steps

1. Write down $u$ and $v$ explicitly.
2. Differentiate each one carefully to get $\frac{du}{dx}$ and $\frac{dv}{dx}$.
3. Substitute into $u\frac{dv}{dx} + v\frac{du}{dx}$.
4. If a factor is inside another function, use the chain rule for that derivative (for example $\frac{d}{dx}\sin 3x = 3\cos 3x$).
5. Simplify: take out common factors and collect like terms.
6. Trigonometric derivatives require **radians**: $\frac{d}{dx}\sin x = \cos x$ and $\frac{d}{dx}\cos x = -\sin x$.

### 4. Useful derivatives to have ready

| Function | Derivative |
| --- | --- |
| $x^n$ | $n x^{n-1}$ |
| $e^{kx}$ | $k e^{kx}$ |
| $\ln x$ | $\frac{1}{x}$ for $x > 0$ |
| $\sin kx$ | $k\cos kx$ |
| $\cos kx$ | $-k\sin kx$ |

### 5. Using the derivative afterwards

Once you have $\frac{dy}{dx}$ you can find:

- the gradient at a point by substituting $x$;
- the equation of a tangent, using $y - y_1 = m(x - x_1)$;
- stationary points by solving $\frac{dy}{dx} = 0$, then checking their nature with the second derivative or a sign test.

## Key terms

| Term | Meaning |
| --- | --- |
| Product rule | $\frac{d}{dx}(uv) = u\frac{dv}{dx} + v\frac{du}{dx}$ |
| Factor | One of the quantities multiplied together in a product |
| u and v | The two functions chosen as the factors in the product rule |
| Derivative | The gradient function $\frac{dy}{dx}$ |
| Chain rule | Rule for differentiating a function of a function; used inside each factor |
| Common factor | A factor shared by every term, which can be taken out to simplify |
| Stationary point | A point where $\frac{dy}{dx} = 0$ |
| Tangent | Line touching the curve with the same gradient as the curve |
| Natural logarithm | $\ln x$, the inverse of $e^x$ |
| Radians | The angle unit required when differentiating trigonometric functions |

## Worked examples

### Example 1: polynomial times sine (2 marks)

Differentiate $y = x^2 \sin x$.

1. Let $u = x^2$ and $v = \sin x$, so $\frac{du}{dx} = 2x$ and $\frac{dv}{dx} = \cos x$ (M1).
2. $\frac{dy}{dx} = x^2 \cos x + 2x \sin x$ (A1).

### Example 2: polynomial times logarithm (2 marks)

Differentiate $y = x^3 \ln x$, $x > 0$.

1. $u = x^3$, $v = \ln x$, giving $u' = 3x^2$, $v' = \frac{1}{x}$ (M1).
2. $\frac{dy}{dx} = x^3 \cdot \frac{1}{x} + 3x^2 \ln x = x^2 + 3x^2 \ln x = x^2(1 + 3\ln x)$ (A1).

### Example 3: exponential times cosine (3 marks)

Find the gradient of $y = e^x \cos x$ at $x = 0$.

1. $u = e^x$, $v = \cos x$, so $u' = e^x$ and $v' = -\sin x$ (M1).
2. $\frac{dy}{dx} = e^x \cos x + e^x(-\sin x) = e^x(\cos x - \sin x)$ (A1).
3. At $x = 0$: $\frac{dy}{dx} = e^0(\cos 0 - \sin 0) = 1(1 - 0) = 1$ (A1).

### Example 4: product with a composite factor (3 marks)

Differentiate $y = x^2 (2x + 1)^4$.

1. $u = x^2$, $v = (2x+1)^4$, so $u' = 2x$ and, by the chain rule, $v' = 4(2x+1)^3 \times 2 = 8(2x+1)^3$ (M1).
2. $\frac{dy}{dx} = x^2 \cdot 8(2x+1)^3 + (2x+1)^4 \cdot 2x$ (M1).
3. Take out the common factor $2x(2x+1)^3$: $\frac{dy}{dx} = 2x(2x+1)^3\big(4x + (2x+1)\big) = 2x(2x+1)^3(6x + 1)$ (A1).

### Example 5: stationary point involving a product (4 marks)

Find the stationary point of $y = x \ln x$ for $x > 0$.

1. With $u = x$ and $v = \ln x$: $\frac{dy}{dx} = x \cdot \frac{1}{x} + 1 \cdot \ln x = 1 + \ln x$ (M1, A1).
2. Set $\frac{dy}{dx} = 0$: $\ln x = -1$, so $x = e^{-1}$ (M1).
3. Then $y = e^{-1} \ln(e^{-1}) = -e^{-1}$, so the stationary point is $(e^{-1}, -e^{-1})$ (A1). A sign test shows it is a minimum.

## Exam technique and mark-scheme wording

- "Differentiate" or "Find $\frac{dy}{dx}$": the first mark is usually for the correct product-rule structure with both terms. A missing term loses the method mark and the accuracy mark.
- Show $u$, $v$, $\frac{du}{dx}$ and $\frac{dv}{dx}$ clearly; if a factor needs the chain rule, write the inner derivative too, for example $2\cos 2x$.
- "Give your answer in the form …" or "Show that …": you must simplify, usually by taking out a common factor. An unsimplified correct derivative may still earn the method mark but can lose the final accuracy mark when a simplified form is required.
- "Find the exact gradient at $x = \ldots$": substitute after differentiating, not before, and leave answers in exact form ($\pi$, $e$, $\ln$) unless told to round.
- "Find the stationary point": solve $\frac{dy}{dx} = 0$, give both coordinates, and state the nature (minimum/maximum) if asked.
- Allow $\frac{dy}{dx} = \cos x \cdot x^2 + 2x\sin x$ and any equivalent arrangement; do not accept a single term such as $2x\cos x$.
- AO1 marks come from the correct rule; AO2 marks from linking the derivative to gradients, tangents or stationary points.

## Common examiner mistakes

1. Differentiating the product by multiplying the derivatives, writing $\frac{dv}{du} \times \frac{du}{dx}$. Correct: use $u\frac{dv}{dx} + v\frac{du}{dx}$.
2. Writing only one of the two terms. Correct: both terms are needed; check that one term has $u$ unchanged and the other has $v$ unchanged.
3. Swapping which factor is differentiated in each term (writing $u'v' + \ldots$). Correct: each term contains exactly one derivative.
4. Forgetting the inner factor from the chain rule in a factor such as $\cos 3x$ or $(2x+1)^4$. Correct: include the inner derivative, $3$ or $2$.
5. Getting the sign of the derivative of $\cos x$ wrong. Correct: $\frac{d}{dx}\cos x = -\sin x$.
6. Not simplifying when a simplified form is requested. Correct: factor out common terms and collect like terms.
7. Using degrees with trigonometric functions. Correct: calculus with trigonometry is in radians.

## Self-check quiz

1. State the product rule for $y = uv$.
2. Differentiate $y = x^2 \cos x$.
3. Differentiate $y = x^4 \ln x$, $x > 0$.
4. Differentiate $y = e^{2x} \sin x$.
5. Find $\frac{dy}{dx}$ for $y = x(3x + 1)^5$, simplified.
6. Find the stationary point of $y = x \ln x$ for $x > 0$.
7. Find the gradient of $y = x^3 \sin x$ at $x = \frac{\pi}{2}$.

```youtube
id: iOHYuBoWwTY
title: Differentiation - The Product Rule : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $\frac{dy}{dx} = u\frac{dv}{dx} + v\frac{du}{dx}$ (1 mark).
2. $u = x^2$, $v = \cos x$: $\frac{dy}{dx} = -x^2 \sin x + 2x \cos x$ (2 marks).
3. $\frac{dy}{dx} = x^4 \cdot \frac{1}{x} + 4x^3 \ln x = x^3 + 4x^3 \ln x = x^3(1 + 4\ln x)$ (2 marks).
4. $\frac{dy}{dx} = e^{2x} \cos x + 2e^{2x} \sin x = e^{2x}(\cos x + 2\sin x)$ (2 marks).
5. $u = x$, $v = (3x+1)^5$, so $\frac{dy}{dx} = x \cdot 15(3x+1)^4 + (3x+1)^5 = (3x+1)^4(15x + 3x + 1) = (3x+1)^4(18x + 1)$ (3 marks).
6. $\frac{dy}{dx} = 1 + \ln x = 0$ gives $x = e^{-1}$; $y = -e^{-1}$, so the stationary point is $(e^{-1}, -e^{-1})$ (3 marks).
7. $\frac{dy}{dx} = x^3 \cos x + 3x^2 \sin x$. At $x = \frac{\pi}{2}$: $\cos \frac{\pi}{2} = 0$, $\sin \frac{\pi}{2} = 1$, so $\frac{dy}{dx} = 3\left(\frac{\pi}{2}\right)^2 = \frac{3\pi^2}{4}$ (3 marks).
