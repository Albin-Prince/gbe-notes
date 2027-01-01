**Specification:** OCR A Level Mathematics A H240 — 1.08c Indefinite integrals and standard results (Integration).

## What you need to know

An **indefinite integral** is an integral with no limits. Its answer is a family of functions, written with $+c$. Besides the power rule, you must know a small set of **standard integrals**: the reverse of the standard derivatives for exponentials, logarithms and trigonometric functions. Together with **linearity**, they let you integrate any sum of these terms.

**Analogy:** standard integrals are like a small vocabulary you learn for a language. Once you know the "words" ($e^{kx}$, $\frac{1}{x}$, $\sin kx$, $\cos kx$), you build any "sentence" by integrating term by term and keeping constant multiples outside — the grammar is linearity.

### 1. Standard results (reverse of the derivative table)

| Integral | Result | Why (check by differentiating) |
| --- | --- | --- |
| $\int \mathrm{e}^{x}\,dx$ | $\mathrm{e}^{x} + c$ | derivative of $\mathrm{e}^x$ is $\mathrm{e}^x$ |
| $\int \mathrm{e}^{kx}\,dx$ | $\frac{1}{k}\mathrm{e}^{kx} + c$ | derivative gives $k \cdot \frac{1}{k}\mathrm{e}^{kx}$ |
| $\int \frac{1}{x}\,dx$ | $\ln|x| + c$ | derivative of $\ln|x|$ is $\frac{1}{x}$ |
| $\int \sin kx\,dx$ | $-\frac{1}{k}\cos kx + c$ | derivative gives $-k \cdot \frac{1}{k}\sin kx$ |
| $\int \cos kx\,dx$ | $\frac{1}{k}\sin kx + c$ | derivative gives $k \cdot \frac{1}{k}\cos kx$ |
| $\int k\,dx$ | $kx + c$ | derivative of $kx$ is $k$ |

Here $k$ is a non-zero constant. Trigonometric results require **radians**: only in radians is the derivative of $\sin x$ equal to $\cos x$.

### 2. Inspection results (reverse chain rule)

The chain rule produces a factor that is the derivative of the inside function. Reversing it gives:

$$\int f'(x)\,\mathrm{e}^{f(x)}\,dx = \mathrm{e}^{f(x)} + c, \qquad \int \frac{f'(x)}{f(x)}\,dx = \ln|f(x)| + c,$$

and for powers $\int f'(x)(f(x))^n\,dx = \frac{(f(x))^{n+1}}{n+1} + c$ for $n \ne -1$. For example $\int 2x\mathrm{e}^{x^2}\,dx = \mathrm{e}^{x^2} + c$ and $\int \frac{2x}{x^2+1}\,dx = \ln(x^2+1) + c$ (valid since $x^2+1>0$).

### 3. Linearity

Integrals split over sums and differences, and constant multiples come outside:

$$\int \left(A\,f(x) + B\,g(x)\right) dx = A\int f(x)\,dx + B\int g(x)\,dx,$$

where $A$ and $B$ are constants. Add a single $+c$ at the end, never one per term.

### 4. Method in numbered steps

1. Split the expression into separate terms and bring constant multiples outside.
2. Identify each term: is it a power, $1/x$, $e^{kx}$, $\sin kx$ or $\cos kx$?
3. Integrate each term using the matching standard result, remembering any factor $\frac{1}{k}$ or the minus sign for $\sin$.
4. If a term looks like $f'(x)e^{f(x)}$ or $f'(x)/f(x)$, check the derivative of the inside and use the inspection result.
5. Combine like terms and add one constant $+c$.
6. Check by differentiating your answer to recover the original integrand.

### 5. Finding the particular function

When a point is given, integrate to get $F(x) + c$, substitute to find $c$, then write the final function. For example, if $f'(x) = \mathrm{e}^{2x} + 1$ and $f(0) = 3$, then $f(x) = \frac{1}{2}\mathrm{e}^{2x} + x + c$ and $3 = \frac{1}{2} + 0 + c$, so $c = \frac{5}{2}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Indefinite integral | Integral without limits; answer includes $+c$ |
| Standard result | Known integral whose derivative gives the integrand |
| Linearity | Integrate term by term, constants outside the integral |
| Constant of integration | The arbitrary constant $+c$ |
| Exponential function | $\mathrm{e}^{kx}$; integral is $\frac{1}{k}\mathrm{e}^{kx} + c$ |
| Natural logarithm | $\ln|x|$, the integral of $\frac{1}{x}$ |
| Inspection (reverse chain rule) | Recognising $f'(x)e^{f(x)}$ or $f'(x)/f(x)$ and writing the answer directly |
| Phase factor | The $\frac{1}{k}$ (or $-\frac{1}{k}$) produced by integrating with $kx$ |
| Radians | The angle unit needed for trigonometric integrals |
| Particular solution | The one function chosen from the family by a given point |

## Worked examples

### Example 1: exponential and cosine (2 marks)

Find $\int \left(2\mathrm{e}^{3x} + \cos x\right) dx$.

1. $\int 2\mathrm{e}^{3x}\,dx = \frac{2}{3}\mathrm{e}^{3x}$ and $\int \cos x\,dx = \sin x$ (M1).
2. Answer: $\frac{2}{3}\mathrm{e}^{3x} + \sin x + c$ (A1).

### Example 2: a trigonometric difference (3 marks)

Find $\int (4\cos 2x - 3\sin 3x)\,dx$.

1. $\int 4\cos 2x\,dx = 4 \cdot \frac{1}{2}\sin 2x = 2\sin 2x$ (M1).
2. $\int -3\sin 3x\,dx = -3 \cdot \left(-\frac{1}{3}\cos 3x\right) = +\cos 3x$ (M1).
3. Answer: $2\sin 2x + \cos 3x + c$ (A1).

### Example 3: negative exponent exponential and reciprocal (3 marks)

Find $\int \left(3\mathrm{e}^{-2x} + \frac{1}{x}\right) dx$.

1. $\int 3\mathrm{e}^{-2x}\,dx = 3 \cdot \frac{1}{-2}\mathrm{e}^{-2x} = -\frac{3}{2}\mathrm{e}^{-2x}$ (M1).
2. $\int \frac{1}{x}\,dx = \ln|x|$ (M1).
3. Answer: $-\frac{3}{2}\mathrm{e}^{-2x} + \ln|x| + c$ (A1).

### Example 4: inspection (3 marks)

Find $\int \left(2x\mathrm{e}^{x^2} + \frac{2x}{x^2+1}\right) dx$.

1. For $2x\mathrm{e}^{x^2}$, the inside is $x^2$ with derivative $2x$: the integral is $\mathrm{e}^{x^2}$ (M1).
2. For $\frac{2x}{x^2+1}$, the numerator is the derivative of the denominator: the integral is $\ln(x^2+1)$ (M1).
3. Answer: $\mathrm{e}^{x^2} + \ln(x^2+1) + c$ (A1).

### Example 5: finding the particular function (3 marks)

Given $f'(x) = \mathrm{e}^{2x} + 1$ and $f(0) = 3$, find $f(x)$.

1. $f(x) = \frac{1}{2}\mathrm{e}^{2x} + x + c$ (M1, A1).
2. $f(0) = \frac{1}{2} + 0 + c = 3$, so $c = \frac{5}{2}$ (M1).
3. $f(x) = \frac{1}{2}\mathrm{e}^{2x} + x + \frac{5}{2}$.

## Exam technique and mark-scheme wording

- "Find $\int \ldots dx$": the method mark is for the correct standard result with the right $\frac{1}{k}$ factor or sign; the accuracy mark for a correct answer with $+c$.
- "Show that …" or "Write in the form …": simplify your answer and match the required form exactly.
- Remember $+c$ on every indefinite integral; it is usually an accuracy mark.
- For $\int \frac{1}{x}\,dx$ write $\ln|x|$; $\ln x$ alone is accepted only when the domain is stated as $x > 0$.
- For trigonometric integrals, work in radians; $k$ in $\sin kx$ or $\cos kx$ produces the factor $\frac{1}{k}$, and the minus sign for $\sin$.
- "Given that $f(0) = \ldots$": find $c$ and present the particular function; leaving $c$ unsolved loses the final marks.
- Allow equivalent exact forms (for example $\frac{1}{2}\mathrm{e}^{2x}$ and $\mathrm{e}^{2x}/2$); do not accept a missing minus sign, a missing $\frac{1}{k}$, or a term differentiated instead of integrated.
- AO2 marks come from using the integral to find a function from its gradient or rate of change.

## Common examiner mistakes

1. Forgetting the factor $\frac{1}{k}$ when integrating $\mathrm{e}^{kx}$, $\sin kx$ or $\cos kx$. Correct: $k$ in the integrand produces $\frac{1}{k}$ in the answer.
2. Getting the sign of $\int \sin kx\,dx$ wrong (writing $+\frac{1}{k}\cos kx$). Correct: $\int \sin kx\,dx = -\frac{1}{k}\cos kx + c$.
3. Forgetting $+c$, or writing a separate $+c$ for every term. Correct: one constant at the end.
4. Writing $\ln x$ when $x$ can be negative. Correct: use $\ln|x|$.
5. Applying the power rule to $\frac{1}{x}$ or to $\mathrm{e}^{kx}$. Correct: these have their own standard results ($\ln|x|$ and $\frac{1}{k}\mathrm{e}^{kx}$).
6. Differentiating instead of integrating (writing $2\mathrm{e}^{2x}$ for $\int \mathrm{e}^{2x}\,dx$). Correct: the answer must differentiate back to the integrand.
7. Missing the chain-rule reverse in inspection: writing $\ln(x^2+1)$ without checking the numerator is the derivative of the denominator. Correct: adjust the constant so the numerator matches $f'(x)$.
8. Using degrees with trigonometric functions. Correct: use radians.

## Self-check quiz

1. Write down $\int \mathrm{e}^{kx}\,dx$.
2. Find $\int \left(\mathrm{e}^{x} + \frac{1}{x}\right) dx$.
3. Find $\int \left(3\cos 2x\right) dx$.
4. Find $\int \left(\sin 4x - \mathrm{e}^{-x}\right) dx$.
5. Find $\int \frac{2x}{x^2+3}\,dx$.
6. Given $f'(x) = 2\mathrm{e}^{2x}$ and $f(0) = 5$, find $f(x)$.
7. Find $\int \left(4\mathrm{e}^{3x} - \frac{2}{x}\right) dx$.

```youtube
id: NDH4Ho4R1LE
title: What is Integration? Basic Types | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $\frac{1}{k}\mathrm{e}^{kx} + c$ (1 mark).
2. $\mathrm{e}^{x} + \ln|x| + c$ (2 marks).
3. $\frac{3}{2}\sin 2x + c$ (1 mark).
4. $-\frac{1}{4}\cos 4x + \mathrm{e}^{-x} + c$ (since $\int -\mathrm{e}^{-x}\,dx = +\mathrm{e}^{-x}$) (2 marks).
5. The numerator is the derivative of $x^2+3$, so $\ln(x^2+3) + c$ (2 marks).
6. $f(x) = \mathrm{e}^{2x} + c$; $5 = 1 + c$, so $c = 4$ and $f(x) = \mathrm{e}^{2x} + 4$ (2 marks).
7. $\frac{4}{3}\mathrm{e}^{3x} - 2\ln|x| + c$ (2 marks).
