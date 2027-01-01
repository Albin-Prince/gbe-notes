**Specification:** OCR A Level Mathematics A H240 — 1.07s Implicit and parametric differentiation (Differentiation).

## What you need to know

Sometimes a relationship between $x$ and $y$ is not written as "$y = $ something in $x$".

- **Implicit differentiation** handles an equation such as $x^2 + y^2 = 25$, where $x$ and $y$ are mixed together. You differentiate every term with respect to $x$, treating $y$ as a function of $x$.
- **Parametric differentiation** handles curves given by two equations, $x = f(t)$ and $y = g(t)$, where $t$ is a **parameter** (a third variable that controls both $x$ and $y$).

**Analogy:** for implicit equations, imagine a recipe written with the answer hidden inside the mixture: you differentiate the whole mixture as it stands, then "unknot" the algebra to make $\frac{dy}{dx}$ the subject. For parametric equations, imagine tracking a walker: $x(t)$ is the distance east and $y(t)$ the distance north as time $t$ passes, so the slope $\frac{dy}{dx}$ is the northward speed divided by the eastward speed.

### 1. Implicit differentiation

The key idea is the **chain rule**. When you differentiate a term containing $y$ with respect to $x$, you get an extra factor $\frac{dy}{dx}$:

$$\frac{d}{dx}(y^n) = n y^{n-1}\frac{dy}{dx}.$$

For a product such as $xy$, use the product rule: $\frac{d}{dx}(xy) = x\frac{dy}{dx} + y$. Constants differentiate to zero. For $\sin y$, $\frac{d}{dx}(\sin y) = \cos y \frac{dy}{dx}$.

**Method:**
1. Differentiate both sides term by term with respect to $x$.
2. Every derivative of a $y$-term gets multiplied by $\frac{dy}{dx}$.
3. Collect all the terms containing $\frac{dy}{dx}$ on one side, and move the other terms to the other side.
4. Factorise $\frac{dy}{dx}$ out.
5. Divide to make $\frac{dy}{dx}$ the subject.
6. To find the gradient at a point, substitute both $x$ and $y$ after differentiating (substituting early usually makes the algebra harder).

### 2. Parametric differentiation

For $x = f(t)$ and $y = g(t)$:

$$\frac{dy}{dx} = \frac{dy/dt}{dx/dt}, \qquad \frac{dx}{dt} \ne 0.$$

The gradient is the rate at which $y$ changes with $t$ divided by the rate at which $x$ changes with $t$ (the chain rule, $\frac{dy}{dt} = \frac{dy}{dx}\frac{dx}{dt}$, rearranged). Keep the answer in terms of $t$ unless told otherwise.

For the second derivative:

$$\frac{d^2y}{dx^2} = \frac{\frac{d}{dt}\left(\frac{dy}{dx}\right)}{\frac{dx}{dt}},$$

that is, differentiate $\frac{dy}{dx}$ with respect to $t$ and then divide by $\frac{dx}{dt}$ again.

### 3. Method for parametric curves

1. Differentiate $x$ with respect to $t$ to get $\frac{dx}{dt}$.
2. Differentiate $y$ with respect to $t$ to get $\frac{dy}{dt}$.
3. Divide: $\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$, cancelling any common factors.
4. For the gradient at a particular point, substitute the value of $t$.
5. For $\frac{d^2y}{dx^2}$, differentiate your expression for $\frac{dy}{dx}$ with respect to $t$, then divide by $\frac{dx}{dt}$.
6. Trigonometric derivatives use radians.

## Key terms

| Term | Meaning |
| --- | --- |
| Implicit equation | Equation linking $x$ and $y$ that is not written as $y = f(x)$ |
| Implicit differentiation | Differentiating both sides of an equation with respect to $x$ |
| Parametric equations | A pair $x = f(t)$, $y = g(t)$ defining a curve using parameter $t$ |
| Parameter | The third variable $t$ that determines both $x$ and $y$ |
| $\frac{dy}{dx}$ | Gradient of the curve at a point |
| Chain rule | $\frac{dy}{dt} = \frac{dy}{dx}\frac{dx}{dt}$; the reason for the extra $\frac{dy}{dx}$ factor |
| Product rule | Used for terms such as $xy$ in implicit differentiation |
| $\frac{d^2y}{dx^2}$ | Rate of change of the gradient with respect to $x$ |
| Gradient at a point | Value of $\frac{dy}{dx}$ after substituting the coordinates or the value of $t$ |
| Radians | Angle measure required for calculus of trigonometric functions |

## Worked examples

### Example 1: implicit differentiation of a circle (3 marks)

For $x^2 + y^2 = 25$, find $\frac{dy}{dx}$ and the gradient at $(3, 4)$.

1. Differentiate term by term: $2x + 2y\frac{dy}{dx} = 0$ (M1, A1).
2. Rearrange: $\frac{dy}{dx} = -\frac{x}{y}$ (for $y \ne 0$).
3. At $(3,4)$: $\frac{dy}{dx} = -\frac{3}{4}$ (A1).

### Example 2: implicit differentiation with a product (4 marks)

Find $\frac{dy}{dx}$ for $x^3 + y^2 = 2xy$.

1. Differentiate: $3x^2 + 2y\frac{dy}{dx} = 2y + 2x\frac{dy}{dx}$ (M1 for each side, A1 for the product rule on $xy$).
2. Collect terms: $2y\frac{dy}{dx} - 2x\frac{dy}{dx} = 2y - 3x^2$ (M1).
3. Factorise and divide: $\frac{dy}{dx} = \frac{2y - 3x^2}{2y - 2x}$, $y \ne x$ (A1).

### Example 3: parametric gradient and second derivative (4 marks)

A curve has $x = t^2$, $y = t^3$, $t \ne 0$. Find $\frac{dy}{dx}$ and $\frac{d^2y}{dx^2}$.

1. $\frac{dx}{dt} = 2t$ and $\frac{dy}{dt} = 3t^2$ (M1).
2. $\frac{dy}{dx} = \frac{3t^2}{2t} = \frac{3}{2}t$ (M1, A1).
3. $\frac{d}{dt}\left(\frac{dy}{dx}\right) = \frac{3}{2}$, so $\frac{d^2y}{dx^2} = \frac{3/2}{2t} = \frac{3}{4t}$ (A1).

### Example 4: parametric curve with trigonometry (3 marks)

For $x = 2\cos t$, $y = 3\sin t$, find $\frac{dy}{dx}$.

1. $\frac{dx}{dt} = -2\sin t$ and $\frac{dy}{dt} = 3\cos t$ (M1).
2. $\frac{dy}{dx} = \frac{3\cos t}{-2\sin t} = -\frac{3}{2}\cot t$, where $\sin t \ne 0$ (M1, A1).
3. At $t = \frac{\pi}{4}$ the gradient is $-\frac{3}{2}$ (optional evaluation).

### Example 5: implicit with exponential (3 marks)

Find $\frac{dy}{dx}$ for $\mathrm{e}^{y} = x^2 + 1$.

1. Differentiate: $\mathrm{e}^{y}\frac{dy}{dx} = 2x$ (M1, A1).
2. So $\frac{dy}{dx} = \frac{2x}{\mathrm{e}^y} = \frac{2x}{x^2+1}$ (A1).

## Exam technique and mark-scheme wording

- "Find $\frac{dy}{dx}$ in terms of $x$ and $y$": differentiate the equation, collect the $\frac{dy}{dx}$ terms and factorise. The method mark is for differentiating every term, including the $\frac{dy}{dx}$ factor on $y$-terms; the accuracy mark is for a correct rearranged answer.
- "Find the gradient of the curve at the point …": substitute the coordinates into $\frac{dy}{dx}$ after differentiating, and give the exact value.
- "Find the equation of the tangent" or "normal": find the gradient first, then use $y - y_1 = m(x - x_1)$; the normal gradient is $-\frac{1}{m}$ where $m \ne 0$.
- "Show that …": the printed answer tells you the form; simplify fully and show the intermediate line with $\frac{dy}{dx}$ collected or factorised.
- For parametric questions, "in terms of $t$" means leave the answer in $t$; write $\frac{dx}{dt}$ and $\frac{dy}{dt}$ explicitly to earn the method marks.
- Allow equivalent forms of $\frac{dy}{dx}$ (for example $-\frac{x}{y}$ and $\frac{-x}{y}$); do not accept an unsimplified fraction where a cancelled single term is expected.
- AO2 marks are given for using the gradient to form tangents, normals or stationary points, or for interpreting $\frac{dy}{dx}$ in context.

## Common examiner mistakes

1. Treating $y$ as a constant when differentiating implicitly (writing $\frac{d}{dx}(y^2) = 2y$). Correct: $\frac{d}{dx}(y^2) = 2y\frac{dy}{dx}$.
2. Forgetting $\frac{dy}{dx}$ on terms like $\sin y$ or $\mathrm{e}^y$. Correct: they give $\cos y\frac{dy}{dx}$ and $\mathrm{e}^y\frac{dy}{dx}$.
3. Not using the product rule for $xy$. Correct: $\frac{d}{dx}(xy) = x\frac{dy}{dx} + y$.
4. Inverting parametric derivatives, getting $\frac{dx/dt}{dy/dt}$. Correct: $\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$.
5. Forgetting to divide by $\frac{dx}{dt}$ when finding $\frac{d^2y}{dx^2}$. Correct: differentiate $\frac{dy}{dx}$ with respect to $t$, then divide by $\frac{dx}{dt}$.
6. Substituting the point before differentiating, which removes the derivative. Correct: differentiate first, substitute afterwards.
7. Forgetting to use radians for trigonometric parametric curves. Correct: use radians throughout.

## Self-check quiz

1. State $\frac{d}{dx}(y^3)$ when $y$ is a function of $x$.
2. Find $\frac{dy}{dx}$ for $x^2 + y^2 = 49$.
3. Find $\frac{dy}{dx}$ for $y^2 = x^3 + 1$ in terms of $x$ and $y$.
4. Find the gradient of $x^2 + y^2 = 25$ at $(-4, 3)$.
5. For $x = t^2$, $y = 2t^3$, find $\frac{dy}{dx}$ and $\frac{d^2y}{dx^2}$.
6. For $x = 3t^2$, $y = t^4$, find $\frac{dy}{dx}$ in terms of $t$.
7. Differentiate $x y = 4$ implicitly to find $\frac{dy}{dx}$.

```youtube
id: O1IGQY2pd7g
title: Implicit Differentiation
channel: Maths Genie
```

```youtube
id: IRbddc3B-94
title: Differentiation of Parametric Equations
channel: Maths Genie
```

## Self-check answers

1. $3y^2\frac{dy}{dx}$ (1 mark).
2. $2x + 2y\frac{dy}{dx} = 0$, so $\frac{dy}{dx} = -\frac{x}{y}$ (2 marks).
3. $2y\frac{dy}{dx} = 3x^2$, so $\frac{dy}{dx} = \frac{3x^2}{2y}$ (2 marks).
4. $\frac{dy}{dx} = -\frac{x}{y} = -\frac{-4}{3} = \frac{4}{3}$ (1 mark).
5. $\frac{dx}{dt} = 2t$, $\frac{dy}{dt} = 6t^2$, so $\frac{dy}{dx} = 3t$; then $\frac{d^2y}{dx^2} = \frac{3}{2t}$ (3 marks).
6. $\frac{dx}{dt} = 6t$, $\frac{dy}{dt} = 4t^3$, so $\frac{dy}{dx} = \frac{4t^3}{6t} = \frac{2}{3}t^2$ (2 marks).
7. $x\frac{dy}{dx} + y = 0$, so $\frac{dy}{dx} = -\frac{y}{x}$ (2 marks).
