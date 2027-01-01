**Specification:** OCR A Level Mathematics A H240 — 1.07i Differentiating powers and polynomials (Differentiation).

## What you need to know

A polynomial is a sum of terms of the form $ax^n$, where $n$ is a non-negative integer. Once you know how to differentiate a single power $x^n$, you can differentiate any polynomial term by term. This note builds that rule, shows how to handle roots and fractions by rewriting them as powers, and covers the second derivative.

**Analogy:** differentiating a polynomial is like finding the slope of a hill made from joined ramps. Each ramp (each term) has its own slope, and the total slope at a point is just the sum of the ramp slopes there. Term by term, one rule handles them all.

### 1. The rule for a single power

For any rational number $n$ (a number that can be written as a fraction, including whole numbers and negatives):

$$\frac{d}{dx}\left(x^n\right)=n x^{n-1}$$

1. Bring the power down to the front as a multiplier.
2. Reduce the power by 1.

Examples: $\frac{d}{dx}(x^5)=5x^4$; $\frac{d}{dx}(x)=1$; $\frac{d}{dx}(x^0)=0$, so constants differentiate to zero.

For integer powers the rule follows from first principles: expand $(x+h)^n$, subtract $x^n$, divide by $h$ and let $h\to 0$. For example, $x^3$ gives $3x^2+3xh+h^2$, and as $h\to0$ this becomes $3x^2$.

### 2. Constant multiples, sums and differences

The derivative is linear: for constants $a$ and $b$,

$$\frac{d}{dx}\left(a f(x)+b g(x)\right)=a f'(x)+b g'(x)$$

So the derivative of a polynomial is found term by term. Constants disappear because their graph is a horizontal line with gradient zero.

### 3. Rewriting roots and fractions first

The rule needs a power of $x$, so rewrite before differentiating:

- $\sqrt{x}=x^{1/2}$ and $\sqrt[n]{x}=x^{1/n}$.
- $\frac{1}{x}=x^{-1}$ and $\frac{1}{x^2}=x^{-2}$.
- $\frac{a}{x^n}=a x^{-n}$ and $\frac{ax+b}{x^2}=a x^{-1}+b x^{-2}$.

Then apply the power rule to each term and write the answer back in fraction or root form if the question uses it.

### 4. The second derivative

Differentiating the derivative gives the second derivative, written $\frac{d^2y}{dx^2}$ or $f''(x)$. It measures how the gradient itself is changing (the rate of change of the gradient), and it is used to classify stationary points (see note 1-07n). For $y=x^4$, $\frac{dy}{dx}=4x^3$ and $\frac{d^2y}{dx^2}=12x^2$.

### 5. What the derivative tells you

- The gradient of the curve at $x=a$ is $f'(a)$: substitute the value into the derivative.
- A positive derivative means the curve is going up at that point; a negative derivative means it is going down; zero means the tangent is horizontal.
- A term with a fractional index $x^{n}$ needs $x>0$ for the real root to exist, so check the domain when substituting.

## Key terms

| Term | Meaning |
| --- | --- |
| Polynomial | A sum of terms $a x^n$ where $n$ is a non-negative integer |
| Power rule | $\frac{d}{dx}(x^n)=nx^{n-1}$ for any rational $n$ |
| Rational number | A number that can be written as a fraction of two integers |
| Derivative | Gradient of the curve at a point; $f'(x)$ or $\frac{dy}{dx}$ |
| Second derivative | The derivative of the derivative; $\frac{d^2y}{dx^2}$ or $f''(x)$ |
| Constant term | A term with no $x$, such as $+7$; its derivative is zero |
| Fractional index | A power such as $\frac{1}{2}$ or $\frac{2}{3}$ that represents a root |
| Negative index | A power such as $-1$ or $-2$ that represents a reciprocal |
| Linearity of differentiation | The derivative of $af(x)+bg(x)$ is $af'(x)+bg'(x)$ |
| Gradient at a point | Value of the derivative when a particular $x$-value is substituted |

## Worked examples

### Example 1: differentiate a polynomial (3 marks)

Differentiate $y=3x^4-5x^2+7x-2$.

1. Differentiate term by term: $12x^3-10x+7-0$ (M1 for each of the power terms, A1 for the constant going to zero).
2. Answer: $\frac{dy}{dx}=12x^3-10x+7$ (A1).

### Example 2: rewrite roots and fractions first (4 marks)

Differentiate $y=4\sqrt{x}-\frac{6}{x^2}+5$.

1. Rewrite: $y=4x^{1/2}-6x^{-2}+5$ (M1).
2. Differentiate each term: $4\cdot\frac{1}{2}x^{-1/2}-6(-2)x^{-3}+0$ (M1).
3. Simplify: $2x^{-1/2}+12x^{-3}$ (A1).
4. In the original style: $\frac{dy}{dx}=\frac{2}{\sqrt{x}}+\frac{12}{x^3}$ (A1).

### Example 3: find a gradient and the second derivative (3 marks)

For $y=2x^3-6x^2+4x$, find the gradient at $x=3$ and the second derivative.

1. $\frac{dy}{dx}=6x^2-12x+4$ (M1).
2. At $x=3$: $6(9)-12(3)+4=54-36+4=22$ (A1).
3. $\frac{d^2y}{dx^2}=12x-12$ (A1).

## Exam technique and mark-scheme wording

- Rewrite every root, fraction and reciprocal as a power of $x$ before differentiating; this is usually worth a method mark.
- Differentiate term by term and keep the sign in front of each term with it. Do not lose a minus sign from a negative coefficient.
- If the question gives a function in a factorised form, expand it first unless a rule such as the product rule is clearly expected (that is note 1-07l onwards).
- "Find the gradient of the curve at the point where $x=2$" means substitute $x=2$ into $\frac{dy}{dx}$, not into $y$.
- "Find the rate of change" has the same method: differentiate and substitute. Units come from the context ($y$ units per $x$ unit).
- Leave the answer in the form asked for: exact surds and fractions unless told to give a decimal to a stated accuracy.
- For "find $\frac{d^2y}{dx^2}$", differentiate twice and check you have differentiated the derivative, not the original.
- Show the unsimplified differentiated line when marks for each term may be given; a single final answer with an arithmetic slip loses more marks.

## Common examiner mistakes

1. Applying the power rule without rewriting roots or fractions first. Correct: write $\sqrt{x}=x^{1/2}$ and $\frac{1}{x^2}=x^{-2}$ before differentiating.
2. Differentiating the constant term to a non-zero value. Correct: the derivative of a constant is $0$.
3. Forgetting to multiply by the original power. Correct: $x^5$ goes to $5x^4$, not $x^4$.
4. Reducing the power by one twice or not at all. Correct: bring the power to the front and subtract one from the power.
5. Dropping the minus sign from a negative coefficient. Correct: $-5x^2$ differentiates to $-10x$.
6. Substituting the $x$-value into $y$ instead of $\frac{dy}{dx}$ to find a gradient. Correct: find $f'(x)$ first, then substitute.
7. Writing $x^{-1/2}$ as $\frac{1}{x^2}$ when converting back. Correct: $x^{-1/2}=\frac{1}{\sqrt{x}}$.
8. Confusing $f''(x)$ with $(f'(x))^2$. Correct: $f''(x)$ is the derivative of $f'(x)$.

## Self-check quiz

1. State the power rule for $\frac{d}{dx}(x^n)$ with the condition on $n$.
2. Differentiate $y=5x^3-4x^2+x-9$.
3. Differentiate $y=3\sqrt{x}$ and $y=\frac{4}{x}$.
4. Differentiate $y=2x^{-2}+3x^{1/3}$.
5. Find the gradient of $y=x^4-2x$ at $x=2$.
6. Find $\frac{d^2y}{dx^2}$ for $y=3x^5-2x^2$.
7. Explain why the derivative of a constant is zero using the idea of gradient.

```youtube
id: XWGlr-wtnf8
title: Differentiation (Power Rule)
channel: 1st Class Maths
```

## Self-check answers

1. $\frac{d}{dx}(x^n)=nx^{n-1}$ for any rational $n$ (1 mark).
2. $\frac{dy}{dx}=15x^2-8x+1$ (A1 for each term; the constant gives $0$).
3. $y=3x^{1/2}\Rightarrow \frac{dy}{dx}=\frac{3}{2}x^{-1/2}=\frac{3}{2\sqrt{x}}$ (M1, A1); $y=4x^{-1}\Rightarrow \frac{dy}{dx}=-4x^{-2}=-\frac{4}{x^2}$ (M1, A1).
4. $\frac{dy}{dx}=-4x^{-3}+x^{-2/3}$ (A1 for each term).
5. $\frac{dy}{dx}=4x^3-2$; at $x=2$, $4(8)-2=30$ (M1, A1).
6. $\frac{dy}{dx}=15x^4-4x$, then $\frac{d^2y}{dx^2}=60x^3-4$ (M1, A1).
7. The graph of $y=c$ is a horizontal line, so its gradient is zero everywhere; the derivative is $0$ (1 mark).
