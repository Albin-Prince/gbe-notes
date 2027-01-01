**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H2.

## What you need to know

**Analogy:** integration is "undoing" a derivative, like working backwards along a path. If you know the speed at every moment, you work backwards to the distance; the table below tells you which function differentiates to give the one you have.

### 1. The idea: reverse the derivative

A function $F$ is an antiderivative of $f$ if $F'(x)=f(x)$. Then
$$\int f(x)\,dx=F(x)+c,$$
where $c$ is the **constant of integration**. Because differentiating a constant gives zero, all antiderivatives differ by a constant, and every indefinite integral must end with $+c$.

Check every integral by differentiating your answer: the result must be the original function.

### 2. Integrating powers

For any rational $n\ne-1$:
$$\int x^n\,dx=\frac{x^{n+1}}{n+1}+c.$$
The rule is: add one to the power, then divide by the new power. Check: differentiating $\frac{x^{n+1}}{n+1}$ gives $x^n$.

The rule fails when $n=-1$, because dividing by $n+1=0$ is impossible. That case has its own result:
$$\int \frac{1}{x}\,dx=\ln\lvert x\rvert+c.$$
The modulus signs make the logarithm valid for negative $x$ too. Check: $\frac{d}{dx}\ln\lvert x\rvert=\frac{1}{x}$.

### 3. Rewrite before you integrate

The power rule only works on single powers of $x$. Rewrite roots, fractions and brackets into that form first:

- $\sqrt{x}=x^{1/2}$, so $\int\sqrt{x}\,dx=\frac{x^{3/2}}{3/2}+c=\frac{2}{3}x^{3/2}+c$.
- $\frac{1}{x^3}=x^{-3}$, so $\int\frac{1}{x^3}\,dx=\frac{x^{-2}}{-2}+c=-\frac{1}{2x^2}+c$.
- $\frac{1}{\sqrt{x}}=x^{-1/2}$, so $\int\frac{1}{\sqrt{x}}\,dx=2\sqrt{x}+c$.
- Expand brackets: $\int x(x+2)\,dx=\int (x^2+2x)\,dx=\frac{x^3}{3}+x^2+c$.
- Split a fraction: $\frac{x^3+2x}{x}=\ x^2+2$, so $\int\frac{x^3+2x}{x}\,dx=\frac{x^3}{3}+2x+c$.

### 4. Standard functions

For a constant $k\ne0$:
$$\int \mathrm{e}^{kx}\,dx=\frac{1}{k}\mathrm{e}^{kx}+c,$$
$$\int \sin kx\,dx=-\frac{1}{k}\cos kx+c,\qquad \int \cos kx\,dx=\frac{1}{k}\sin kx+c,$$
$$\int \sec^2 kx\,dx=\frac{1}{k}\tan kx+c.$$
The same pattern works for a linear argument $kx+m$: divide by the coefficient $k$ of $x$. For example $\int\sin(2x+1)\,dx=-\frac{1}{2}\cos(2x+1)+c$. The number $m$ does not change the integral; only the coefficient of $x$ matters.

Other useful cases with a linear argument:
$$\int \mathrm{e}^{kx+m}\,dx=\frac{1}{k}\mathrm{e}^{kx+m}+c,\qquad \int \frac{1}{kx+m}\,dx=\frac{1}{k}\ln\lvert kx+m\rvert+c.$$
Remember the minus sign for $\sin$: differentiating $\cos$ gives $-\sin$, so integrating $\sin$ gives $-\cos$.

### 5. Sums, differences and multiples

Integration is linear: you can integrate each term separately and keep constant multiples unchanged:
$$\int \bigl(a f(x)+b g(x)\bigr)\,dx=a\int f(x)\,dx+b\int g(x)\,dx.$$
Add only one $+c$ at the end, not one per term.

### 6. Method

1. Rewrite each term as a power $x^n$, a standard function, or a linear-argument form.
2. Split sums and differences into separate integrals.
3. Integrate each term using the rules above.
4. Add the single constant $c$.
5. Differentiate your answer to check.

### 7. What must be recalled

The standard results in this note are not given in the exam. Appendix B lists the derivative rules, so you can derive any integral you forget by asking "what differentiates to give this?".

## Key terms

| Term | Meaning |
| --- | --- |
| Integral | The result of integrating, $\int f(x)\,dx$ |
| Integrand | The function inside the integral sign |
| Antiderivative | A function whose derivative is the integrand |
| Constant of integration | The $+c$ in an indefinite integral |
| Power rule | $\int x^n\,dx=\frac{x^{n+1}}{n+1}+c$ for $n\ne-1$ |
| Linear argument | An expression $kx+m$ with the variable to the first power only |
| Logarithmic integral | $\int\frac{1}{x}\,dx=\ln\lvert x\rvert+c$ |
| Modulus | The $\lvert x\rvert$ signs that allow $\ln$ of a negative input |
| Standard integral | A known result such as $\int\cos kx\,dx=\frac{1}{k}\sin kx+c$ |
| Linearity | Integrating term by term and keeping constant multiples |
| $\mathrm{e}^{kx}$ | Exponential with base $\mathrm{e}$ and constant $k$ |
| $\sec^2 kx$ | The square of the secant, whose integral is $\frac{1}{k}\tan kx$ |

## Worked examples

### Example 1: powers and a root (4 marks)

Find $\int (4x^3-6\sqrt{x}+5)\,dx$.

Solution: write $6\sqrt{x}=6x^{1/2}$ (M1). Integrate term by term: $\frac{4x^4}{4}-\frac{6x^{3/2}}{3/2}+5x$ (A1 for $x^4$, A1 for $-4x^{3/2}$). So the answer is $x^4-4x^{3/2}+5x+c$ (A1).

### Example 2: dividing first (4 marks)

Find $\int \frac{3x^4+x}{x^2}\,dx$.

Solution: divide each term by $x^2$: $\frac{3x^4+x}{x^2}=3x^2+\frac{1}{x}$ (M1). Integrate: $\int 3x^2\,dx=x^3$ and $\int\frac{1}{x}\,dx=\ln\lvert x\rvert$ (A1, A1). So the answer is $x^3+\ln\lvert x\rvert+c$ (A1 for the constant).

### Example 3: exponential and sine (4 marks)

Find $\int \bigl(2\mathrm{e}^{3x}+4\sin 2x\bigr)\,dx$.

Solution: $\int 2\mathrm{e}^{3x}\,dx=\frac{2}{3}\mathrm{e}^{3x}$ (M1, A1) and $\int 4\sin 2x\,dx=-\frac{4}{2}\cos 2x=-2\cos 2x$ (M1, A1). So the answer is $\frac{2}{3}\mathrm{e}^{3x}-2\cos 2x+c$.

### Example 4: cosine, negative exponential and reciprocal (5 marks)

Find $\int \left(6\cos 3x-2\mathrm{e}^{-x}+\frac{1}{x}\right)\,dx$.

Solution: $\int 6\cos 3x\,dx=\frac{6}{3}\sin 3x=2\sin 3x$ (M1, A1). $\int -2\mathrm{e}^{-x}\,dx=+2\mathrm{e}^{-x}$ because dividing by $-1$ changes the sign (M1, A1). $\int\frac{1}{x}\,dx=\ln\lvert x\rvert$, so the answer is $2\sin 3x+2\mathrm{e}^{-x}+\ln\lvert x\rvert+c$ (A1, which includes $+c$).

## Exam technique and mark-scheme wording

- Show the rewrite step before integrating: write $\sqrt{x}=x^{1/2}$ or $\frac{1}{x^3}=x^{-3}$. Mark schemes award a method mark for the correct index.
- Do not write "$+c$" on every term. One $+c$ at the end is enough; extra constants cost time and can look careless.
- Check your answer by differentiating it in rough work. If the derivative is not the integrand, the sign or the factor $\frac{1}{k}$ is wrong.
- For a linear argument $kx+m$, divide by the coefficient of $x$ only, not by $m$: $\int\cos(4x+1)\,dx=\frac{1}{4}\sin(4x+1)+c$.
- The exam rubric expects exact forms: use $\ln$ and $\mathrm{e}$, not decimal approximations, unless told to round.
- If the question gives a value of the function at a point (an initial condition), substitute it after integrating to find $c$.

## Common examiner mistakes

1. Using the power rule on $x^{-1}$: $\int\frac{1}{x}\,dx$ is $\ln\lvert x\rvert+c$, never $\frac{x^0}{0}$.
2. Forgetting the minus sign: $\int\sin kx\,dx=-\frac{1}{k}\cos kx+c$, not $+\frac{1}{k}\cos kx$.
3. Dividing by $m$ instead of $k$ in a linear argument: $\int\mathrm{e}^{3x+2}\,dx=\frac{1}{3}\mathrm{e}^{3x+2}+c$, not $\frac{1}{2}\mathrm{e}^{3x+2}$.
4. Forgetting the factor $\frac{1}{k}$ altogether: $\int\cos 4x\,dx=\frac{1}{4}\sin 4x+c$, not $\sin 4x+c$.
5. Trying to integrate a product or quotient of powers directly; expand or divide first, then use the power rule on each term.
6. Leaving out $+c$ in an indefinite integral.
7. Writing $\ln x$ where $\ln\lvert x\rvert$ is needed, especially in $\int\frac{1}{ax+b}\,dx$.
8. Losing a sign in an exponential such as $\mathrm{e}^{-x}$: its integral is $-\mathrm{e}^{-x}+c$, so $\int -2\mathrm{e}^{-x}\,dx=+2\mathrm{e}^{-x}+c$.

## Self-check quiz

1. Find $\int x^5\,dx$.
2. Find $\int \frac{1}{\sqrt{x}}\,dx$.
3. Find $\int \frac{1}{x^3}\,dx$.
4. Find $\int 3\mathrm{e}^{2x}\,dx$.
5. Find $\int 4\sin 2x\,dx$.
6. Find $\int \sec^2 3x\,dx$.
7. Find $\int \frac{2}{x}\,dx$.
8. Find $\int \frac{x^2+3}{x}\,dx$.

```youtube
id: ZFz5ybkKVIY
title: A-Level Maths: H2-01 [Integration: Integrating ax^n]
channel: TLMaths
```

```youtube
id: B2ENY38hoOg
title: A-Level Maths: H2-06 Integration: Integrating e^(kx)
channel: TLMaths
```

## Self-check answers

1. $\frac{x^6}{6}+c$. (1 mark)
2. $\int x^{-1/2}\,dx=\frac{x^{1/2}}{1/2}+c=2\sqrt{x}+c$. (1 mark)
3. $\int x^{-3}\,dx=\frac{x^{-2}}{-2}+c=-\frac{1}{2x^2}+c$. (1 mark)
4. $\frac{3}{2}\mathrm{e}^{2x}+c$. (1 mark)
5. $-\frac{4}{2}\cos 2x+c=-2\cos 2x+c$. (1 mark)
6. $\frac{1}{3}\tan 3x+c$. (1 mark)
7. $2\ln\lvert x\rvert+c$. (1 mark)
8. $\frac{x^2+3}{x}=x+\frac{3}{x}$, so the integral is $\frac{x^2}{2}+3\ln\lvert x\rvert+c$. (2 marks)
