**Specification:** OCR A Level Mathematics A H240 — 1.08a The fundamental theorem of calculus (Integration).

## What you need to know

**Integration** is the reverse of differentiation. The **fundamental theorem of calculus** makes that link precise: it says that adding up small pieces (an integral) and finding a gradient (a derivative) undo each other, and it gives a practical way to calculate the area under a curve.

**Analogy:** differentiation is like reading a car's speedometer: it tells you the speed at every instant. Integration is like reading the odometer: it adds up the small distances travelled (speed × tiny time) to give the total distance. The two undo each other — if you know the speed at every moment, you can recover the total distance moved.

### 1. Integration as the reverse of differentiation

An **antiderivative** of $f(x)$ is a function whose derivative is $f(x)$. The **indefinite integral** of $f(x)$ is the family of all antiderivatives:

$$\int f(x)\,dx = F(x) + c, \qquad \text{where } F'(x) = f(x).$$

The constant $c$ is the **constant of integration**: because the derivative of a constant is zero, many different functions have the same derivative (their graphs are vertical translations of each other). The symbol $\int$ means "integrate", $f(x)$ is the **integrand**, and $dx$ tells you the variable of integration.

### 2. The fundamental theorem of calculus

Let $f$ be a continuous function. Define the **area function** $A(x) = \int_a^x f(t)\,dt$, the signed area under the curve from $a$ to $x$. Then

$$\frac{dA}{dx} = \frac{d}{dx}\int_a^x f(t)\,dt = f(x).$$

In words: the rate at which the area grows as $x$ moves right is the height of the curve at that point. The variable $t$ is a **dummy variable** (its name does not matter). Applying this to $F(x)$ an antiderivative of $f$ gives the working form:

$$\int_a^b f'(x)\,dx = F(b) - F(a).$$

The number $a$ is the **lower limit** and $b$ the **upper limit**. Write $\left[F(x)\right]_a^b$ for $F(b) - F(a)$.

### 3. Definite integrals and signed area

The **definite integral** $\int_a^b f(x)\,dx$ is a number. It equals the **signed area** between the curve and the $x$-axis from $a$ to $b$: regions above the axis count positive, regions below count negative. Its units are the square of the $y$-units times the $x$-units (for example m² when $y$ is in m and $x$ in m).

### 4. Method for evaluating a definite integral

1. Find an antiderivative $F(x)$ of the integrand term by term.
2. Write $c$ only for an indefinite integral; for a definite integral any $c$ cancels, so leave it out.
3. Substitute the upper limit: find $F(b)$.
4. Substitute the lower limit: find $F(a)$.
5. Subtract: answer $= F(b) - F(a)$.
6. Check the sign against a sketch: a region mainly below the axis should give a negative value.

### 5. Finding the constant from given information

If you know $\frac{dy}{dx}$, integrate to get $y$ with $+c$, then use a given point to find $c$. For example, if $\frac{dy}{dx} = 3x^2$ and $y = 5$ when $x = 1$, then $y = x^3 + c$ and $5 = 1 + c$, so $c = 4$ and $y = x^3 + 4$.

## Key terms

| Term | Meaning |
| --- | --- |
| Integration | The reverse process of differentiation |
| Antiderivative | A function whose derivative is the given function |
| Indefinite integral | $\int f(x)\,dx = F(x) + c$, a family of functions |
| Definite integral | $\int_a^b f(x)\,dx$, a number equal to the signed area |
| Integrand | The function being integrated, $f(x)$ |
| Limits of integration | The lower limit $a$ and upper limit $b$ |
| Constant of integration | $c$, added to an indefinite integral |
| Area function | $A(x) = \int_a^x f(t)\,dt$; its derivative is $f(x)$ |
| Signed area | Area above the $x$-axis positive, below negative |
| Dummy variable | The integration variable $t$ that disappears after evaluating |

## Worked examples

### Example 1: a simple definite integral (2 marks)

Evaluate $\int_1^3 2x\,dx$.

1. An antiderivative of $2x$ is $x^2$, so $\int_1^3 2x\,dx = [x^2]_1^3$ (M1).
2. $= 3^2 - 1^2 = 9 - 1 = 8$ (A1).

### Example 2: a polynomial (3 marks)

Evaluate $\int_0^2 (3x^2 + 1)\,dx$.

1. Antiderivative: $x^3 + x$ (M1).
2. At the upper limit $x = 2$: $8 + 2 = 10$; at the lower limit $x = 0$: $0$ (M1).
3. Difference: $10 - 0 = 10$ (A1).

### Example 3: differentiating an area function (2 marks)

Find $\frac{d}{dx}\int_0^x \sin(t^2)\,dt$.

1. By the fundamental theorem of calculus the derivative is the integrand with $t$ replaced by the upper limit $x$ (M1).
2. Answer: $\sin(x^2)$ (A1).

### Example 4: finding the constant of integration (3 marks)

The gradient of a curve is $\frac{dy}{dx} = 3x^2 + 2$ and the curve passes through $(1, 5)$. Find the equation of the curve.

1. Integrate: $y = x^3 + 2x + c$ (M1).
2. Substitute $(1, 5)$: $5 = 1 + 2 + c$, so $c = 2$ (M1).
3. $y = x^3 + 2x + 2$ (A1).

### Example 5: a signed area (3 marks)

Evaluate $\int_0^2 (x^2 - 2x)\,dx$ and explain the result.

1. Antiderivative: $\frac{x^3}{3} - x^2$ (M1).
2. Value at $2$: $\frac{8}{3} - 4 = -\frac{4}{3}$; value at $0$: $0$ (M1).
3. Integral $= -\frac{4}{3}$. The negative answer is correct because the curve lies below the $x$-axis between $0$ and $2$ (A1).

## Exam technique and mark-scheme wording

- "Evaluate": show the antiderivative with the limits, then substitute. Method marks are for a correct antiderivative and correct substitution; the accuracy mark is for the final number (exact or to the stated accuracy).
- "Show that …": you must show the integrated expression in brackets with limits and the substitution; the printed answer tells you the value you should reach.
- "Find the exact value": leave answers in terms of $\ln$, $e$, $\pi$ or surds; do not give a rounded decimal.
- "Find the area of the finite region bounded by …": area means a positive geometric quantity. If part of the region lies below the axis, split the integral and change the sign of the negative part, or use symmetry.
- For "find $y$ given $\frac{dy}{dx}$ and a point": include $+c$, show the substitution and state $c$ clearly; losing $c$ loses marks in both integration and accuracy.
- Allow bounds written as $[\,]$, or with an arrow; do not accept limits substituted in the wrong order (A1 depends on upper minus lower).
- AO2 marks come from linking the integral to an area, a total or a rate accumulated over time.

## Common examiner mistakes

1. Leaving out the constant $+c$ for an indefinite integral. Correct: always add $+c$ when there are no limits.
2. Adding $c$ to a definite integral and treating it as part of the answer. Correct: constants cancel in a definite integral.
3. Subtracting the limits the wrong way round, $F(a) - F(b)$. Correct: upper minus lower, $F(b) - F(a)$.
4. Forgetting that a definite integral gives signed area. Correct: sketch the graph; a region below the axis gives a negative integral.
5. Integrating an area function incorrectly, e.g. leaving $t$ in place of the upper limit $x$. Correct: replace $t$ by the upper limit $b$ or $x$.
6. Using $\Delta y$ or $f(b) - f(a)$ without integration, or integrating a derivative that was not checked. Correct: integrate carefully and check by differentiating back.
7. Forgetting to find $c$ when a point is given. Correct: substitute the point to evaluate $c$.
8. Mixing letters: integrating with respect to $x$ but writing $dt$. Correct: match the $dx$ to the variable.

## Self-check quiz

1. State the fundamental theorem of calculus in the form $\int_a^b f'(x)\,dx = \ldots$
2. Evaluate $\int_0^1 3x^2\,dx$.
3. Evaluate $\int_1^4 2\sqrt{x}\,dx$.
4. Find $\frac{d}{dx}\int_0^x e^{t^2}\,dt$.
5. Find $y$ if $\frac{dy}{dx} = 4x + 1$ and $y = 3$ when $x = 0$.
6. Evaluate $\int_{-1}^1 x\,dx$ and explain your answer.
7. Evaluate $\int_1^2 \frac{1}{x}\,dx$, giving the exact value.

```youtube
id: h5kWi4IiYiE
title: A-Level Maths: H1-01 [Integration: Introducing the Fundamental Theorem of Calculus]
channel: TLMaths
```

## Self-check answers

1. $f(b) - f(a)$ (1 mark).
2. $\left[x^3\right]_0^1 = 1 - 0 = 1$ (1 mark).
3. $\int_1^4 2x^{1/2}\,dx = \left[\frac{4}{3}x^{3/2}\right]_1^4 = \frac{4}{3}(8) - \frac{4}{3} = \frac{28}{3}$ (2 marks).
4. By the fundamental theorem, replace $t$ by the upper limit: $e^{x^2}$ (1 mark).
5. $y = 2x^2 + x + c$; $3 = 0 + 0 + c$, so $y = 2x^2 + x + 3$ (2 marks).
6. $\left[\frac{x^2}{2}\right]_{-1}^1 = \frac{1}{2} - \frac{1}{2} = 0$. The region between 0 and 1 above the axis cancels the equal region below the axis (2 marks).
7. $\left[\ln|x|\right]_1^2 = \ln 2 - \ln 1 = \ln 2$ (1 mark).
