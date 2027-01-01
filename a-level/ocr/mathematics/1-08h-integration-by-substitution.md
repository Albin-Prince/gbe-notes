**Specification:** OCR A Level Mathematics A H240 — 1.08h Integration by substitution (Integration).

## What you need to know

**Integration by substitution** reverses the chain rule of differentiation. It is used when the integrand contains a function together with a multiple of its derivative, for example $2x\cos(x^2)$ or $\sin^3x\cos x$. You replace a complicated part of the integrand by a new letter, usually $u$, so that the integral becomes a standard one in $u$.

**Analogy:** substitution is like travelling with a change of currency. The prices are all in pounds (in $x$), which makes the sums messy. You convert everything to euros (in $u$) at the proper exchange rate ($du = g'(x)\,dx$), do the easy arithmetic, and convert the answer back at the end. In a definite integral you also convert the "dates" (the limits) into the new currency.

### Why it works

If $u=g(x)$ then differentiating gives

$$\frac{du}{dx}=g'(x) \qquad \text{so} \qquad du=g'(x)\,dx$$

The expression $g'(x)\,dx$ appears in the integral, so it is replaced by $du$.

$$\int f(g(x))\,g'(x)\,dx = \int f(u)\,du$$

### Steps for an indefinite integral

1. Choose $u=g(x)$: take the **inner function** (inside a bracket, power, root, exponential, log or trig function), or its derivative if that is present as a factor.
2. Differentiate: $\frac{du}{dx}=g'(x)$ and write $du=g'(x)\,dx$.
3. Replace $g(x)$ by $u$ and $g'(x)\,dx$ by $du$. Any leftover $x$ must also be rewritten in terms of $u$ (using $x=g^{-1}(u)$), or the choice of $u$ was wrong.
4. Integrate in $u$: a standard result should now apply.
5. Substitute back $u=g(x)$ so the answer is in $x$. Add $+c$.

### Steps for a definite integral

1. Do the same substitution and convert $dx$ to $du$.
2. **Change the limits**: when $x=a$, $u=g(a)$; when $x=b$, $u=g(b)$.
3. Integrate in $u$ between the new $u$-limits and evaluate there. Do not substitute $x$ back.

### Useful standard results

$$\int u^n\,du=\frac{u^{n+1}}{n+1}+c \quad (n\ne-1), \qquad \int \frac{1}{u}\,du=\ln|u|+c$$

$$\int e^u\,du=e^u+c, \qquad \int \cos u\,du=\sin u+c, \qquad \int \sin u\,du=-\cos u+c$$

All trig functions use radians.

### Recognising the pattern

Look for one of these shapes:

- $\int g'(x)\big(g(x)\big)^n\,dx$ with $u=g(x)$: e.g. $\int 2x(x^2+1)^3\,dx$.
- $\int \frac{g'(x)}{g(x)}\,dx$ with $u=g(x)$: the answer is $\ln|g(x)|+c$.
- $\int k\,g'(x)e^{g(x)}\,dx$: the answer is $k e^{g(x)}+c$.
- $\int g'(x)\sin(g(x))\,dx$ or $g'(x)\cos(g(x))\,dx$: use $u=g(x)$.
- A linear inner function, $u=ax+b$: $du=a\,dx$, so $dx=\frac{du}{a}$; e.g. $\int \sin(3x+1)\,dx=-\frac13\cos(3x+1)+c$.
- If the derivative is present only up to a constant factor, adjust the constant: $x\,dx=\frac12 du$ when $u=x^2$.

If a leftover factor of $x$ remains that cannot be written in terms of $u$ and $du$, the substitution does not work — try another choice or another method.

## Key terms

| Term | Meaning |
| --- | --- |
| Substitution | Replacing part of the integrand by a new variable $u=g(x)$ |
| $du$ | The differential $g'(x)\,dx$, replacing the $dx$ part |
| Inner function | The function inside another, chosen for $u$ |
| Linear substitution | $u=ax+b$, giving $dx=\frac{du}{a}$ |
| Limits | For a definite integral, converted to $u=g(a)$ and $u=g(b)$ |
| Back-substitution | Replacing $u$ by $g(x)$ in an indefinite integral |
| Chain rule | The differentiation rule that substitution reverses |
| Standard integral | A known result such as $\int u^n\,du$ |
| Constant factor | A number you may move in or out to match $g'(x)$ |
| $\ln|u|$ | The integral of $\frac{1}{u}$, valid for $u\neq0$ |
| Radians | The angle unit for trig integrals in $u$ |
| Constant of integration | The $+c$ added to an indefinite integral |

## Worked examples

### Example 1: inner function is $x^2$ (3 marks)

Find $\displaystyle \int 2x\cos(x^2)\,dx$.

1. Let $u=x^2$, so $du=2x\,dx$ (M1).
2. The integral becomes $\int \cos u\,du$ (M1).
3. $=\sin u+c=\sin(x^2)+c$ (A1).

### Example 2: definite integral with changed limits (4 marks)

Evaluate $\displaystyle \int_0^1 x(x^2+1)^3\,dx$.

1. Let $u=x^2+1$, so $du=2x\,dx$ and $x\,dx=\frac12 du$ (M1).
2. Limits: $x=0\Rightarrow u=1$; $x=1\Rightarrow u=2$ (M1).
3. Integral $=\dfrac12\displaystyle \int_1^2 u^3\,du=\frac12\left[\frac{u^4}{4}\right]_1^2$ (M1).
4. $=\dfrac12\cdot\dfrac{16-1}{4}=\dfrac{15}{8}$ (A1).

### Example 3: a square root with a leftover $x$ (4 marks)

Find $\displaystyle \int x\sqrt{x+1}\,dx$.

1. Let $u=x+1$, so $dx=du$ and $x=u-1$ (M1).
2. Integrand becomes $(u-1)u^{1/2}=u^{3/2}-u^{1/2}$ (M1).
3. Integrate: $\dfrac{2}{5}u^{5/2}-\dfrac{2}{3}u^{3/2}+c$ (M1).
4. Back-substitute: $\dfrac25(x+1)^{5/2}-\dfrac23(x+1)^{3/2}+c$ (A1).

### Example 4: the logarithmic pattern (3 marks)

Find $\displaystyle \int \frac{\cos x}{\sin x}\,dx$.

1. Let $u=\sin x$, so $du=\cos x\,dx$ (M1).
2. Integral becomes $\displaystyle \int \frac{1}{u}\,du=\ln|u|+c$ (M1).
3. $=\ln|\sin x|+c$ (A1).

## Exam technique and mark-scheme wording

- Write "Let $u=\dots$" and "$\frac{du}{dx}=\dots$, so $du=\dots dx$" as separate lines. The first method mark is usually for the correct $u$ and derivative, the second for the substitution itself.
- For a definite integral, write the new limits explicitly ("when $x=0$, $u=1$; when $x=1$, $u=2$"). Marks are lost when the original limits are kept with $u$, or when $x$ is substituted back after changing limits.
- "Using the substitution $u=\dots$" means you must use that substitution, even if another method would work; it also makes the allowed method explicit.
- Show the adjustment of constants clearly: "$x\,dx=\frac12 du$", not just "$du=2x\,dx$" with the $\frac12$ appearing from nowhere.
- If the substitution fails because of a leftover $x$, say so and choose another substitution. Do not invent a result.
- For an indefinite integral, return to the original variable and add "$+c$"; for a definite integral, give the number (exact form unless asked for a decimal).
- Trig arguments in radians; $u=\sin x$ and similar follow the radian results.

## Common examiner mistakes

1. Not replacing $dx$ by $du$ correctly, e.g. writing $du=2x\,dx$ but leaving $2x\,dx$ in the integral. Correct: replace the whole $2x\,dx$ by $du$.
2. Forgetting to change the limits in a definite integral. Correct: limits become $u=g(a)$ and $u=g(b)$.
3. Leaving a mixture of $x$ and $u$ in the integrand. Correct: write every $x$ in terms of $u$.
4. Missing the constant factor, e.g. writing $\int x e^{x^2}\,dx=e^{x^2}+c$. Correct: $x\,dx=\frac12du$, giving $\frac12e^{x^2}+c$.
5. Substituting back $x$ after changing limits and then using the old limits. Correct: evaluate directly in $u$ between the new limits.
6. Forgetting $+c$ or the modulus in $\ln|u|$. Correct: $\int \frac{du}{u}=\ln|u|+c$.
7. Choosing $u$ so that the new integrand is worse, e.g. $u=\cos x$ in $\int \cos x\sin^2x\,dx$ without adjusting the sign of $du$. Correct: choose the inner function, and track the sign: $du=-\sin x\,dx$.
8. Treating $\int \frac{\cos x}{\sin x}\,dx$ as $\ln|\cos x|+c$. Correct: $u=\sin x$, giving $\ln|\sin x|+c$.

## Self-check quiz

1. Find $\displaystyle \int 2x e^{x^2}\,dx$.
2. Evaluate $\displaystyle \int_0^1 3x^2(x^3+1)^2\,dx$ using $u=x^3+1$.
3. Find $\displaystyle \int \sin^3x\cos x\,dx$.
4. Find $\displaystyle \int \frac{2x}{x^2+4}\,dx$.
5. Evaluate $\displaystyle \int_1^4 \frac{1}{\sqrt{x}}\,dx$ using $u=\sqrt{x}$.
6. Find $\displaystyle \int \sin(5x)\,dx$.
7. Find $\displaystyle \int x(x^2-3)^4\,dx$.
8. Explain why the substitution $u=x^2$ does not help with $\displaystyle \int x^2 e^{x^2}\,dx$.

```youtube
id: dfEkXkEPYkQ
title: Integration by u Substitution
channel: Maths Genie
```

## Self-check answers

1. $u=x^2$, $du=2x\,dx$: $\int e^u\,du=e^u+c=e^{x^2}+c$.

2. $u=x^3+1$, $du=3x^2\,dx$; limits $1\to2$: $\int_1^2 u^2\,du=\left[\frac{u^3}{3}\right]_1^2=\frac{8-1}{3}=\frac73$.

3. $u=\sin x$, $du=\cos x\,dx$: $\int u^3\,du=\frac14u^4+c=\frac14\sin^4x+c$.

4. $u=x^2+4$, $du=2x\,dx$: $\int \frac{du}{u}=\ln(x^2+4)+c$ (the input is positive, so no modulus is needed).

5. $u=\sqrt{x}$, so $du=\frac{1}{2\sqrt{x}}\,dx$ and $\frac{1}{\sqrt{x}}\,dx=2\,du$; limits $x=1\to u=1$, $x=4\to u=2$: $\int_1^2 2\,du=2(2-1)=2$.

6. Linear inner function: $\int \sin(5x)\,dx=-\frac15\cos(5x)+c$.

7. $u=x^2-3$, $du=2x\,dx$, $x\,dx=\frac12du$: $\frac12\int u^4\,du=\frac{1}{10}(x^2-3)^5+c$.

8. With $u=x^2$, $du=2x\,dx$, but the integrand has $x^2e^{x^2}$: the leftover $x^2$ becomes $u$ and there is no $x\,dx$ factor left, giving $\int \frac{u e^u}{2x}du$ with an $x$ still present. The integrand is not of the form $g'(x)f(g(x))$.
