**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, G2.

## What you need to know

**Analogy:** a derivative table is like a dictionary for a language: you look up each word (each function) and write down its meaning (its derivative). For functions added together, translate word by word; for a constant times a function, keep the constant in front of the translation. The skill is first rewriting a function so that each piece appears in the dictionary.

### 1. The power rule

For any rational number $n$ (positive, negative or fractional),

$$\frac{d}{dx}(x^n)=nx^{n-1}.$$

Multiply by the power, then reduce the power by one. This is in the AQA formulae booklet. It needs $x^n$ to be defined near the point (so $\frac{d}{dx}(x^{1/2})=\frac12x^{-1/2}$ for $x>0$ only).

Before differentiating, always rewrite in the form $x^n$:

- Roots: $\sqrt x=x^{1/2}$, $\sqrt[3]{x^2}=x^{2/3}$, $\frac{1}{\sqrt x}=x^{-1/2}$.
- Fractions: $\frac{1}{x}=x^{-1}$, $\frac{5}{x^3}=5x^{-3}$.
- Bracket powers of $x$: $\frac{x^4+2x^2}{x^2}=x^2+2$ (split first, then differentiate).

### 2. Sums, differences and constant multiples

If $k$ is a constant and $f,g$ are differentiable:

$$\frac{d}{dx}(kx^n)=knx^{n-1},\qquad \frac{d}{dx}(f(x)+g(x))=f'(x)+g'(x).$$

So differentiate term by term. Constants alone (like $7$) differentiate to $0$, because a horizontal line has gradient $0$.

### 3. Exponential functions

$$\frac{d}{dx}(e^{kx})=ke^{kx},\qquad \frac{d}{dx}(e^x)=e^x.$$

The function $e^x$ is the one function whose gradient equals its own value: its slope at any point is the height there. For any positive base $a$,

$$\frac{d}{dx}(a^x)=a^x\ln a,\qquad \frac{d}{dx}(a^{kx})=k(\ln a)a^{kx}.$$

This follows by writing $a^{kx}=e^{kx\ln a}$ and using the chain rule (note G4). It is not printed as a standard result, so learn it or derive it.

### 4. Trigonometric functions

All angles must be in **radians** for these rules:

$$\frac{d}{dx}(\sin kx)=k\cos kx,\qquad \frac{d}{dx}(\cos kx)=-k\sin kx,$$

$$\frac{d}{dx}(\tan kx)=k\sec^2 kx.$$

The minus sign in the cosine derivative is easy to forget. The three results are in the booklet, and the derivatives of $\sec x$, $\operatorname{cosec} x$ and $\cot x$ are printed there too (these functions are covered in note E4).

### 5. The natural logarithm

$$\frac{d}{dx}(\ln x)=\frac{1}{x}\quad (x>0).$$

The absolute value version $\frac{d}{dx}\ln\lvert x\rvert=\frac{1}{x}$ works for all $x\ne0$. For $\ln(kx)$ with $k>0$: $\frac{d}{dx}\ln(kx)=\frac{1}{x}$ too, because $\ln(kx)=\ln k+\ln x$ and $\ln k$ is a constant.

### 6. What is in the booklet

The AQA formulae booklet prints: $x^n$, $\sin kx$, $\cos kx$, $e^{kx}$, $\ln x$, $f+g$, $fg$, $f(g(x))$, the quotient rule and the derivatives of $\tan x$, $\sec x$, $\operatorname{cosec} x$, $\cot x$. You must know that they apply, write them correctly and combine them with the product, quotient and chain rules (note G4).

## Key terms

| Term | Meaning |
| --- | --- |
| Power rule | $\frac{d}{dx}(x^n)=nx^{n-1}$ for rational $n$ |
| Rational exponent | Power written as a fraction, such as $x^{2/3}$ |
| Power form | Rewriting roots and fractions as powers, e.g. $\frac{1}{\sqrt x}=x^{-1/2}$ |
| Constant multiple | Number multiplying a function, e.g. the $5$ in $5e^{2x}$ |
| Term-by-term | Differentiating a sum by differentiating each term separately |
| $e$ | The number about $2.718$; base of the natural exponential, $e^x$ |
| Exponential function | $a^x$ with constant base $a>0$, or $e^{kx}$ |
| Radian | Unit of angle where the rules for $\sin kx$ hold |
| $\ln x$ | Natural logarithm, the inverse of $e^x$ |
| $\sec x$ | $\frac{1}{\cos x}$ |
| Differentiating | Finding the derivative of a given expression |
| Gradient function | The derivative $f'(x)$ viewed as a function giving slope |
| Natural base | $e$, the base for which $\frac{d}{dx}(e^x)=e^x$ |

## Worked examples

### Example 1 (4 marks)

Differentiate $y=3x^4-2\sqrt x+\frac{5}{x}$.

Rewrite: $y=3x^4-2x^{1/2}+5x^{-1}$ (B1).
Then $\frac{dy}{dx}=12x^3-2\cdot\frac12x^{-1/2}-5x^{-2}$ (M1 for multiplying by the power, A1 for the first two terms).
So $\frac{dy}{dx}=12x^3-\frac{1}{\sqrt x}-\frac{5}{x^2}$ (A1). **(4 marks)**

### Example 2 (4 marks)

Differentiate $y=4\sin 2x-3e^{5x}+\ln x$.

$\frac{dy}{dx}=4(2\cos 2x)-3(5e^{5x})+\frac1x$ (M1 for $k$ factors, M1 for signs and terms).
So $\frac{dy}{dx}=8\cos 2x-15e^{5x}+\frac1x$ (A1, A1). **(4 marks)**

### Example 3 (4 marks)

Differentiate $y=2\tan x+3^x-x^{3/2}$.

The derivatives are $2\sec^2 x$ (from $\tan x$), $3^x\ln 3$ (base $a$ rule) and $\frac32x^{1/2}$ (M1 for derivative of $3^x$, M1 for power rule).
So $\frac{dy}{dx}=2\sec^2 x+3^x\ln 3-\frac32\sqrt x$ (A1, A1). **(4 marks)**

### Example 4 (6 marks)

The curve $y=3x^2-2\sqrt x+5e^{-x}$ passes through the point where $x=1$. Find the gradient there and the equation of the tangent.

$y=3x^2-2x^{1/2}+5e^{-x}$ (B1).
$\frac{dy}{dx}=6x-\frac{1}{\sqrt x}-5e^{-x}$ (M1 for derivative, A1).
At $x=1$: $y=3-2+5e^{-1}=1+\frac5e\approx2.839$ (A1 for value), and gradient $m=6-1-5e^{-1}=5-\frac5e\approx3.161$ (A1).
Tangent: $y-\left(1+\frac5e\right)=\left(5-\frac5e\right)(x-1)$, or approximately $y=3.16x-0.32$ (B1). **(5 marks)**

## Exam technique and mark-scheme wording

- Rewrite roots and fractions with negative/fractional exponents first. This is often a free B1 and prevents errors.
- Method marks (M1) are for "multiply by the power and subtract one" applied to each term, and for bringing out the $k$ in $\sin kx$, $\cos kx$, $e^{kx}$. Accuracy marks (A1) are for correct coefficients, correct powers and correct signs, often one A1 per pair of terms.
- One differentiable error carries forward: a wrong derivative of one term does not normally lose marks in later parts if the method is right (follow-through).
- "Give the answer in the form $ax^3+bx^{-1}$" means simplify the powers and leave exact values; do not convert to decimals unless asked.
- Trigonometric derivatives: state "in radians" if you quote them. If a calculator is in degrees you will still get the calculus formula wrong: the derivative rules only hold in radians.
- "Find the gradient of the curve at $x=a$" means substitute $x=a$ into $\frac{dy}{dx}$, not into $y$.
- For $a^x$ questions, show $a^x=e^{x\ln a}$ or quote $\frac{d}{dx}(a^x)=a^x\ln a$; this earns the method mark if the booklet formula is not used.

## Common examiner mistakes

1. Forgetting the minus sign: $\frac{d}{dx}(\cos x)=-\sin x$, not $\sin x$. Correct: differentiate cosine gives minus sine.
2. Differentiating $\sqrt x$ as $\frac12\sqrt x$ or $\sqrt x$. Correct: $\sqrt x=x^{1/2}\to\frac12x^{-1/2}=\frac{1}{2\sqrt x}$.
3. Leaving $\frac{1}{x}$ as a fraction and getting lost. Correct: rewrite as $x^{-1}$ and differentiate to $-x^{-2}$.
4. Missing the $k$: writing $\frac{d}{dx}(e^{5x})=e^{5x}$ instead of $5e^{5x}$; similarly $\frac{d}{dx}(\sin 3x)=3\cos 3x$.
5. Using $\frac{d}{dx}(a^x)=a^x$ with no $\ln a$; for example $\frac{d}{dx}(2^x)=2^x\ln 2$.
6. Differentiating $\ln x$ as $x^{-1}$ wrongly (for example $\frac{d}{dx}\ln x=-x^{-2}$); it is $\frac1x$.
7. Treating a constant like $5$ or $\ln 2$ as a term to differentiate to something non-zero. Correct: a constant differentiates to $0$.
8. Dropping the $\frac12$ or flipping the sign in $-\frac{1}{\sqrt x}$ when the original term was $-2\sqrt x$.

## Self-check quiz

1. Rewrite $\frac{2}{x^3}+\sqrt[3]{x}$ in the form $ax^n+bx^m$.
2. Differentiate $y=5x^3-4x^{-2}$.
3. Differentiate $y=3\cos 2x+2e^{-3x}$.
4. Differentiate $y=4\tan x-\ln x$.
5. Differentiate $y=2x^{3/2}-x^{1/2}$.
6. Find the gradient of $y=e^{2x}+\sin x$ at $x=0$.
7. Differentiate $y=5^{x}$ and $y=3\cdot2^{-x}$.
8. Give the derivative of $\frac{1}{\sqrt x}$.

```youtube
id: uOWfqksZAF8
title: A-Level Maths: G2-03 [Differentiation: Differentiating Polynomials]
channel: TLMaths
```

```youtube
id: b9ysGHf0otE
title: Differentiation - e and ln
channel: Maths Genie
```

## Self-check answers

1. $2x^{-3}+x^{1/3}$. (1 mark)
2. $\frac{dy}{dx}=15x^2+8x^{-3}$. (2 marks)
3. $\frac{dy}{dx}=-6\sin 2x-6e^{-3x}$. (2 marks)
4. $\frac{dy}{dx}=4\sec^2 x-\frac1x$. (2 marks)
5. $\frac{dy}{dx}=3x^{1/2}-\frac12x^{-1/2}=3\sqrt x-\frac{1}{2\sqrt x}$. (2 marks)
6. $\frac{dy}{dx}=2e^{2x}+\cos x$, so at $x=0$: $2(1)+1=3$. (2 marks)
7. $\frac{d}{dx}(5^x)=5^x\ln 5$; $\frac{d}{dx}(3\cdot2^{-x})=3\cdot2^{-x}\ln 2\cdot(-1)=-3\cdot2^{-x}\ln2$. (2 marks)
8. $\frac{1}{\sqrt x}=x^{-1/2}\to-\frac12x^{-3/2}=-\frac{1}{2x^{3/2}}$. (2 marks)
