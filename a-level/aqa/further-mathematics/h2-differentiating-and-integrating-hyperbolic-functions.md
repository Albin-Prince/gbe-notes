**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H2.

## What you need to know

In H1 the six hyperbolic functions were defined from $e^x$ and $e^{-x}$. Because $e^x$ is its own derivative and $\frac d{dx}e^{-x}=-e^{-x}$, the derivatives of $\sinh x$ and $\cosh x$ come out with no minus sign at all. That makes this the friendliest calculus in the course: differentiating and integrating the hyperbolic functions is close to the same job as with $\sin x$ and $\cos x$, but without the annoying sign changes. This note gives the derivatives, the standard integrals, and the rules for functions of the form $\sinh(kx)$ or $\cosh(kx)$.

**Analogy:** the hyperbolic functions and the trig functions are cousins who look alike but keep different sign books. For trig functions every two derivatives bring a minus sign; for hyperbolic functions every derivative stays positive, like a bank account that gains value each month and never loses it.

### 1. The three core derivatives

Differentiate the definitions directly:

1. For $y=\sinh x=\frac{e^x-e^{-x}}{2}$, $\frac{dy}{dx}=\frac{e^x+e^{-x}}{2}=\cosh x$.
2. For $y=\cosh x=\frac{e^x+e^{-x}}{2}$, $\frac{dy}{dx}=\frac{e^x-e^{-x}}{2}=\sinh x$.
3. For $y=\tanh x=\frac{\sinh x}{\cosh x}$, use the quotient rule:
$$\frac{dy}{dx}=\frac{\cosh x\cosh x-\sinh x\sinh x}{\cosh^2x}=\frac{\cosh^2x-\sinh^2x}{\cosh^2x}=\frac{1}{\cosh^2x}=\operatorname{sech}^2x.$$

So, for every real $x$:

$$\frac d{dx}\sinh x=\cosh x,\qquad \frac d{dx}\cosh x=\sinh x,\qquad \frac d{dx}\tanh x=\operatorname{sech}^2x.$$

### 2. The three reciprocal derivatives

Write the reciprocal function as a power and use the chain rule.

1. $\frac d{dx}\operatorname{sech}x=\frac d{dx}(\cosh x)^{-1}=-(\cosh x)^{-2}\sinh x=-\frac{\sinh x}{\cosh^2x}=-\operatorname{sech}x\tanh x$.
2. $\frac d{dx}\operatorname{cosech}x=\frac d{dx}(\sinh x)^{-1}=-(\sinh x)^{-2}\cosh x=-\operatorname{cosech}x\coth x$.
3. $\frac d{dx}\coth x=\frac d{dx}\left(\frac{\cosh x}{\sinh x}\right)=\frac{\sinh^2x-\cosh^2x}{\sinh^2x}=-\frac{1}{\sinh^2x}=-\operatorname{cosech}^2x$.

So:

$$\frac d{dx}\operatorname{sech}x=-\operatorname{sech}x\tanh x,\qquad \frac d{dx}\operatorname{cosech}x=-\operatorname{cosech}x\coth x,\qquad \frac d{dx}\coth x=-\operatorname{cosech}^2x.$$

### 3. Chain-rule forms (linear arguments)

For any constant $k$:

$$\frac d{dx}\sinh kx=k\cosh kx,\qquad \frac d{dx}\cosh kx=k\sinh kx,\qquad \frac d{dx}\tanh kx=k\operatorname{sech}^2kx.$$

More generally, for a function $u(x)$: $\frac d{dx}\sinh u=\cosh u\,\frac{du}{dx}$ and $\frac d{dx}\cosh u=\sinh u\,\frac{du}{dx}$. Always multiply by the derivative of the inside, and never write a minus sign for $\cosh$.

### 4. Standard integrals

Each line is the reverse of a derivative above.

| Integral | Result |
| --- | --- |
| $\int\sinh x\,dx$ | $\cosh x+C$ |
| $\int\cosh x\,dx$ | $\sinh x+C$ |
| $\int\tanh x\,dx$ | $\ln(\cosh x)+C$ |
| $\int\coth x\,dx$ | $\ln\lvert\sinh x\rvert+C$ for $x\ne0$ |
| $\int\operatorname{sech}^2x\,dx$ | $\tanh x+C$ |
| $\int\operatorname{sech}x\tanh x\,dx$ | $-\operatorname{sech}x+C$ |
| $\int\operatorname{cosech}^2x\,dx$ | $-\coth x+C$ for $x\ne0$ |
| $\int\operatorname{cosech}x\coth x\,dx$ | $-\operatorname{cosech}x+C$ for $x\ne0$ |

Two comments on the logs. First, $\frac d{dx}\ln(\cosh x)=\frac{\sinh x}{\cosh x}=\tanh x$, and no absolute value is needed because $\cosh x\ge1>0$. Second, $\frac d{dx}\ln\lvert\sinh x\rvert=\frac{\cosh x}{\sinh x}=\coth x$; here the absolute value is essential because $\sinh x$ is negative for $x<0$.

### 5. Integrals with a linear argument

Reverse the chain-rule forms:

$$\int\sinh kx\,dx=\frac1k\cosh kx+C,\qquad \int\cosh kx\,dx=\frac1k\sinh kx+C,$$

$$\int\tanh kx\,dx=\frac1k\ln(\cosh kx)+C,\qquad \int\operatorname{sech}^2kx\,dx=\frac1k\tanh kx+C.$$

### 6. Method for an integration question

1. Check whether the integrand is one of the standard forms (possibly after a constant factor).
2. If every term is a power of $\sinh$ or $\cosh$, try a substitution using $\cosh^2x-\sinh^2x=1$ (see Example 4).
3. If a product appears, look for a function and its derivative: $\sinh x\cosh x$ is the derivative of $\frac12\sinh^2x$ or of $\frac12\cosh^2x$; $\operatorname{sech}^2x\tanh x$ is the derivative of $\frac12\tanh^2x$.
4. If the integrand is $x\sinh x$ or $x\cosh x$, use integration by parts with the polynomial as $u$.
5. For a definite integral with a log answer, evaluate the log at both limits and simplify: $\ln(\cosh b)-\ln(\cosh a)=\ln\frac{\cosh b}{\cosh a}$.
6. Remember the constant $+C$ for every indefinite integral.

## Key terms

| Term | Meaning |
| --- | --- |
| $\frac d{dx}\sinh x=\cosh x$ | The derivative of hyperbolic sine; no sign change |
| $\frac d{dx}\cosh x=\sinh x$ | The derivative of hyperbolic cosine; positive, unlike $\cos x$ |
| $\operatorname{sech}^2x$ | The derivative of $\tanh x$; also written $1/\cosh^2x$ |
| Chain rule | $\frac d{dx}f(g(x))=f'(g(x))g'(x)$, giving the factor $k$ for $\sinh kx$ |
| Quotient rule | Used to differentiate $\tanh x$ and $\coth x$ |
| Standard integral | A result you may quote: for example $\int\tanh x\,dx=\ln(\cosh x)+C$ |
| Log form | $\int\tanh x\,dx$ and $\int\coth x\,dx$ give natural logarithms |
| Absolute value sign | Needed in $\ln\lvert\sinh x\rvert$ because $\sinh x$ can be negative |
| Integration by parts | $\int u\frac{dv}{dx}\,dx=uv-\int v\frac{du}{dx}\,dx$; used with $x\sinh x$ |
| Definite integral | Evaluated between two limits; the constant $C$ cancels |
| Gradient | Value of the derivative at a point; for $y=\cosh x$ it is $\sinh x$ |
| Normal | Line perpendicular to the tangent at a point; gradient is the negative reciprocal |

## Worked examples

### Example 1: differentiate a composite function (4 marks)

Differentiate $y=\cosh^2(3x)$.

1. Let $u=\cosh 3x$, so $y=u^2$ and $\frac{dy}{du}=2u$. (M1)
2. Differentiate the inside: $\frac{du}{dx}=3\sinh 3x$. (M1)
3. Chain rule: $\frac{dy}{dx}=2\cosh 3x\cdot3\sinh 3x=6\sinh 3x\cosh 3x$. (A1)
4. Use $\sinh 2\theta=2\sinh\theta\cosh\theta$ with $\theta=3x$: $\frac{dy}{dx}=3\sinh 6x$. (A1)

### Example 2: differentiate a product (3 marks)

Differentiate $y=x\tanh x$.

1. Product rule with $u=x$, $v=\tanh x$: $\frac{dy}{dx}=1\cdot\tanh x+x\frac d{dx}\tanh x$. (M1)
2. $\frac d{dx}\tanh x=\operatorname{sech}^2x$. (A1)
3. So $\frac{dy}{dx}=\tanh x+x\operatorname{sech}^2x$. (A1)

### Example 3: evaluate a definite integral with a log answer (3 marks)

Evaluate $\int_0^1\tanh x\,dx$, giving the exact value and its value to 3 s.f.

1. $\int\tanh x\,dx=\ln(\cosh x)+C$. (M1)
2. Limits: $\ln(\cosh1)-\ln(\cosh0)=\ln(\cosh1)-\ln1=\ln(\cosh1)$. (A1)
3. $\cosh1\approx1.543$, so $\ln(\cosh1)\approx0.434$ to 3 s.f. (A1)

### Example 4: integrate an odd power of sinh (6 marks)

Find $\int\sinh^3x\,dx$ and hence evaluate $\int_0^{\ln2}\sinh^3x\,dx$ exactly.

1. Write $\sinh^3x=\sinh x(\sinh^2x)=\sinh x(\cosh^2x-1)$, using $\cosh^2x-\sinh^2x=1$. (M1)
2. Split: $\int\sinh x\cosh^2x\,dx-\int\sinh x\,dx$. (M1)
3. Since $\frac d{dx}\cosh x=\sinh x$, both parts integrate by recognising $\int u^2\,du$ with $u=\cosh x$: $\int\sinh^3x\,dx=\frac{\cosh^3x}{3}-\cosh x+C$. (A1, A1)
4. At $x=\ln2$: $\cosh(\ln2)=\frac{2+\frac12}{2}=\frac54$, so the bracket is $\frac{(5/4)^3}{3}-\frac54=\frac{125}{192}-\frac{240}{192}=-\frac{115}{192}$. At $x=0$: $\frac13-1=-\frac23=-\frac{128}{192}$. (M1)
5. Difference: $-\frac{115}{192}+\frac{128}{192}=\frac{13}{192}\approx0.0677$. (A1)

### Example 5: tangent to a cosh curve (4 marks)

Find the equation of the tangent to $y=\cosh x$ at the point where $x=\ln2$.

1. At $x=\ln2$: $y=\cosh(\ln2)=\frac{e^{\ln2}+e^{-\ln2}}{2}=\frac{2+\frac12}{2}=\frac54$. (M1)
2. Gradient: $\frac{dy}{dx}=\sinh x$, so at $x=\ln2$ the gradient is $\sinh(\ln2)=\frac{2-\frac12}{2}=\frac34$. (M1, A1)
3. Tangent: $y-\frac54=\frac34(x-\ln2)$, so $y=\frac34x-\frac34\ln2+\frac54$. (A1)

## Exam technique and mark-scheme wording

- **"Differentiate"**: AQA awards M1 for the correct rule structure (chain, product or quotient), A1 for each correct term. Show the chain-rule factor $k$ explicitly before simplifying; the simplified form ($3\sinh6x$ rather than $6\sinh3x\cosh3x$) is expected when the question says "in its simplest form".
- **Do not lose the minus sign** on $\operatorname{sech}x$ or $\operatorname{cosech}x$; those three reciprocal derivatives are the only ones with a minus.
- **Integrals**: writing the standard result earns M1 when a log is involved; the A1 is for the correct limit evaluation and simplification.
- **"Show that"** or **"Hence"**: in "hence evaluate" questions, use the result just found; a fresh method can lose the method mark.
- **Definite integrals**: always substitute the upper limit first and subtract the lower limit. Leave the answer exact and then give a decimal only if asked.
- **Logs in answers**: $\ln(\cosh1)$ is an acceptable exact answer; $\ln1=0$ should be removed.
- Every answer that involves a gradient must state the point as well; a tangent question earns a mark for the point and a mark for the gradient.

## Common examiner mistakes

1. Writing $\frac d{dx}\cosh x=-\sinh x$. The minus sign belongs to $\cos x$, not $\cosh x$.
2. Writing $\frac d{dx}\tanh x=\operatorname{sech}^2x$ but then forgetting the chain factor for $\tanh(kx)$: it is $k\operatorname{sech}^2kx$.
3. Dropping the minus sign in $\frac d{dx}\operatorname{sech}x=-\operatorname{sech}x\tanh x$.
4. Writing $\int\tanh x\,dx=\ln(\sinh x)+C$. The correct integral is $\ln(\cosh x)+C$; the derivative of $\ln(\sinh x)$ is $\coth x$.
5. Forgetting $+C$ in an indefinite integral, or adding $+C$ to a definite integral.
6. Writing $\int\sinh kx\,dx=k\cosh kx+C$. Dividing by $k$ is needed: $\frac1k\cosh kx+C$.
7. Evaluating limits the wrong way round: the definite integral is (value at top limit) minus (value at bottom limit), not the reverse.
8. Using the trig identity $\cos^2+\sin^2=1$ instead of $\cosh^2-\sinh^2=1$ when rewriting $\sinh^3x$.

## Self-check quiz

1. Differentiate $y=\sinh 4x$.
2. Differentiate $y=\ln(\cosh 3x)$.
3. Differentiate $y=\operatorname{sech}x$.
4. Evaluate $\int_0^{\ln2}\sinh x\,dx$.
5. Find $\int x\cosh x\,dx$.
6. Evaluate $\int_0^{\ln3}\tanh x\,dx$, giving the exact value and its value to 3 s.f.
7. Find the gradient of $y=\cosh x$ at the point where $x=\ln2$.
8. Differentiate $y=e^x\cosh x$.

```youtube
id: kKNhH1yc4t8
title: A-Level Further Maths H2-01 Hyperbolic Calculus: Differentiating & Integrating sinh(x) and cosh(x)
channel: TLMaths
```

```youtube
id: FUK6R4fWMCs
title: A-Level Further Maths H2-05 Hyperbolic Calculus: Integration Examples
channel: TLMaths
```

## Self-check answers

1. $\frac{dy}{dx}=4\cosh4x$. (M1 chain factor, A1)
2. $\frac{dy}{dx}=\frac{3\sinh3x}{\cosh3x}=3\tanh3x$. (M1 log rule, M1 chain factor, A1)
3. $\frac{dy}{dx}=-\operatorname{sech}x\tanh x$. (M1, A1)
4. $\int\sinh x\,dx=\cosh x$, so $\cosh(\ln2)-\cosh0=\frac54-1=\frac14$. (M1, A1, A1)
5. Integration by parts with $u=x$, $\frac{dv}{dx}=\cosh x$: $\int x\cosh x\,dx=x\sinh x-\int\sinh x\,dx=x\sinh x-\cosh x+C$. (M1, M1, A1)
6. $\int\tanh x\,dx=\ln(\cosh x)$; $\cosh(\ln3)=\frac{3+\frac13}{2}=\frac53$, so the integral is $\ln\frac53\approx0.511$ to 3 s.f. (M1, A1, A1)
7. $\frac{dy}{dx}=\sinh x$; $\sinh(\ln2)=\frac{2-\frac12}{2}=\frac34$. (M1, A1)
8. $\frac{dy}{dx}=e^x\cosh x+e^x\sinh x=e^x(\cosh x+\sinh x)$. Since $\cosh x+\sinh x=e^x$, this is $e^{2x}$. (M1, M1, A1)
