**Specification:** OCR A Level Mathematics A H240 — 1.07j Differentiating exponentials and logarithms (Differentiation).

## What you need to know

An exponential function has the variable in the power, such as $e^{2x}$ or $e^{x}$. The constant $e\approx2.718$ is the unique base for which the gradient of the curve $y=e^{x}$ equals the value of the curve itself at every point. The natural logarithm, written $\ln x$, is the inverse of $e^x$: it undoes it, since $\ln(e^x)=x$ and $e^{\ln x}=x$ for $x>0$. This note gives the derivatives of $e^{kx}$ and $\ln x$ and shows how they are used.

**Analogy:** $e^x$ is like a bank account that grows at a rate equal to its current balance: the more you have, the faster it grows, by exactly the same proportion. The gradient of $y=e^x$ at any point is the height of the graph there, so $\frac{d}{dx}(e^x)=e^x$.

### 1. The derivative of $e^{kx}$

For any non-zero constant $k$:

$$\frac{d}{dx}\left(e^{kx}\right)=k e^{kx}$$

The constant $k$ comes from the chain rule: the inner function $kx$ has derivative $k$. Special case $k=1$: $\frac{d}{dx}(e^x)=e^x$.

The same rule with a linear inner function gives $\frac{d}{dx}\left(e^{ax+b}\right)=a e^{ax+b}$.

### 2. The derivative of $\ln x$

For $x>0$:

$$\frac{d}{dx}(\ln x)=\frac{1}{x}$$

Read it as "one over the thing". A useful general form is $\frac{d}{dx}\ln(kx)=\frac{1}{x}$ for $k>0$: the $\ln k$ part is a constant, so it differentiates to zero, leaving $\frac{1}{x}$.

### 3. Where these derivatives come from

- If $y=e^{x}$, then $x=\ln y$, so $\frac{dx}{dy}=\frac{1}{y}$. Inverting the derivative gives $\frac{dy}{dx}=y=e^{x}$, which confirms $\frac{d}{dx}(e^x)=e^x$.
- The result for $\ln x$ is the standard inverse relationship: a function and its inverse have reciprocal derivatives at matching points.
- Both results are valid for all $x$ in the domain ($x>0$ for $\ln x$); no degree/radian issue arises here because there is no trigonometric function.

### 4. Rewriting before differentiating

- $\ln x^a=a\ln x$, so $\frac{d}{dx}\ln x^3=\frac{3}{x}$.
- $e^{2\ln x}=x^2$ for $x>0$, useful for simplifying before differentiating.
- $\ln(ab)=\ln a+\ln b$ and $\ln\frac{a}{b}=\ln a-\ln b$, valid for $a,b>0$.

### 5. Equations that use these derivatives

- To find where the gradient of $y=e^{2x}-4e^x$ is zero, solve $2e^{2x}-4e^x=0$. Let $u=e^x$: $2u^2-4u=0$, so $u=0$ (impossible) or $u=2$, giving $x=\ln 2$.
- To find the gradient of $\ln x$ at $x=4$, substitute: $\frac{1}{4}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential function | A function where the variable is in the power, such as $e^x$ |
| $e$ | The constant $2.71828\ldots$; the base for which $e^x$ has gradient equal to its value |
| Natural logarithm | $\ln x$, the logarithm to base $e$; the inverse of $e^x$ |
| Inverse function | A function that reverses the effect of another; $\ln x$ reverses $e^x$ |
| Chain rule | Rule for differentiating a function of a function: multiply by the derivative of the inner function |
| Domain | The set of allowed input values; for $\ln x$, $x>0$ |
| Gradient function | The derivative; gives the slope of the curve at each point |
| Exponential growth | Increase in which the rate of change is proportional to the current value |
| Exponential decay | Decrease in which the rate of change is proportional to the current value |
| Reciprocal relationship | $\frac{d}{dx}\ln x=\frac{1}{x}$ links the logarithm to the reciprocal |
| Asymptote | A line the curve approaches but never touches; $y=e^x$ approaches $y=0$ for large negative $x$ |

## Worked examples

### Example 1: differentiate a mixture (3 marks)

Differentiate $y=e^{3x}+\ln x-5$.

1. $\frac{d}{dx}(e^{3x})=3e^{3x}$ (M1, A1).
2. $\frac{d}{dx}(\ln x)=\frac{1}{x}$ and the constant $-5$ goes to $0$ (M1).
3. $\frac{dy}{dx}=3e^{3x}+\frac{1}{x}$ (A1).

### Example 2: gradient at a point (3 marks)

Find the gradient of $y=e^{2x}-\ln x$ at $x=1$, in exact form.

1. $\frac{dy}{dx}=2e^{2x}-\frac{1}{x}$ (M1, A1).
2. At $x=1$: $2e^{2}-1$ (A1). This is the exact value.

### Example 3: solve for a stationary point (4 marks)

Find the value of $x$ where the gradient of $y=e^{2x}-8e^{x}$ is zero.

1. $\frac{dy}{dx}=2e^{2x}-8e^{x}$ (M1).
2. Set it to zero and factor out $e^{x}$: $2e^{x}(e^{x}-4)=0$ (M1).
3. $e^{x}>0$ always, so $e^{x}=4$ (A1).
4. $x=\ln 4$ (or $2\ln 2$) (A1).

## Exam technique and mark-scheme wording

- Quote the standard results in the form OCR gives them: $\frac{d}{dx}(e^{kx})=k e^{kx}$ and $\frac{d}{dx}(\ln x)=\frac{1}{x}$.
- For $\ln(kx)$ do not bring out $k$: $\frac{d}{dx}\ln(kx)=\frac{1}{x}$, because $\ln k$ is a constant. If the inner function is not linear, use the chain rule and the derivative of the inner function.
- "Give your answer in exact form" means keep $e$, $\ln$ and surds; do not round. "Give to 3 significant figures" means use a calculator and round at the end.
- When solving equations with exponentials, factor out the lowest power of $e^{x}$ or substitute $u=e^{x}$; remember $e^{x}>0$, so a negative or zero value of $u$ is rejected.
- For a point on $y=\ln x$, the $x$-coordinate must be positive; reject any negative solution and say why.
- If a question says "show that", rearrange the derivative step by step; the answer is given, so marks come from the method leading to it.
- Link to modelling: if $y=Ae^{kt}$, then $\frac{dy}{dx}=kAe^{kx}=ky$, the defining feature of exponential change. Say this when a question asks for the meaning of the constant.
- State units in context questions: if $y$ is population and $x$ is years, $\frac{dy}{dx}$ is measured in people per year.

## Common examiner mistakes

1. Dropping the $k$ in $\frac{d}{dx}(e^{kx})$ and writing $e^{kx}$. Correct: $k e^{kx}$.
2. Writing $\frac{d}{dx}\ln(kx)=\frac{k}{kx}$ or $\frac{k}{x}$. Correct: $\frac{1}{x}$, because $\ln(kx)=\ln k+\ln x$.
3. Using $\frac{d}{dx}\ln x=\frac{1}{x}$ with the wrong sign, as $-\frac{1}{x^2}$. Correct: $\frac{1}{x}$.
4. Differentiating $e^{x^2}$ as $e^{x^2}$ or $2xe^{x^2}$ forgotten. Correct: $2xe^{x^2}$ by the chain rule.
5. Accepting $e^{x}=-2$ as a solution. Correct: $e^{x}>0$ for all real $x$, so reject it.
6. Giving a rounded decimal when the question asks for exact form. Correct: leave answers such as $\ln 4$ or $2e^2-1$.
7. Mixing up $\ln(e^x)$ and $e^{\ln x}$ signs or domains. Correct: both equal $x$, and $e^{\ln x}$ is defined only for $x>0$.
8. Treating $\ln$ as base 10. Correct: $\ln$ is base $e$; $\log_{10}$ is different.

## Self-check quiz

1. Write down $\frac{d}{dx}(e^{kx})$ and $\frac{d}{dx}(\ln x)$.
2. Differentiate $y=e^{5x}-\ln x$.
3. Differentiate $y=\ln(3x)$ and explain why there is no factor of $3$.
4. Find the gradient of $y=e^{2x}$ at $x=\frac{1}{2}\ln 3$.
5. Solve $\frac{d}{dx}\left(e^{2x}-6e^{x}\right)=0$ for $x$.
6. For $y=\ln x^3$, show that $\frac{dy}{dx}=\frac{3}{x}$.
7. Give the derivative of $e^{x^2}$ and name the rule used.

```youtube
id: b9ysGHf0otE
title: Differentiation - e and ln
channel: Maths Genie
```

## Self-check answers

1. $\frac{d}{dx}(e^{kx})=k e^{kx}$ and $\frac{d}{dx}(\ln x)=\frac{1}{x}$ (1 mark each).
2. $\frac{dy}{dx}=5e^{5x}-\frac{1}{x}$ (M1, A1; constant none).
3. $\frac{dy}{dx}=\frac{1}{x}$ (M1, A1); $\ln(3x)=\ln 3+\ln x$ and $\ln 3$ is a constant, so it differentiates to zero.
4. $\frac{dy}{dx}=2e^{2x}$; at $x=\frac{1}{2}\ln 3$, $e^{2x}=3$, so the gradient is $6$ (M1, A1).
5. $\frac{dy}{dx}=2e^{2x}-6e^{x}=2e^{x}(e^{x}-3)=0$; $e^{x}>0$, so $e^{x}=3$ and $x=\ln 3$ (M1, M1, A1).
6. $\ln x^3=3\ln x$, so $\frac{dy}{dx}=3\cdot\frac{1}{x}=\frac{3}{x}$ (M1, A1).
7. $\frac{dy}{dx}=2x e^{x^2}$ (A1), using the chain rule (1 mark).
