**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H5.

## What you need to know

Some functions cannot be integrated by the standard rules alone. Two techniques extend the list: **integration by substitution** (which reverses the chain rule) and **integration by parts** (which reverses the product rule). Both turn a hard integral into a simpler one.

**Analogy:** integration by substitution is like changing the label on a parcel before you weigh it. You choose a new name $u$ for part of the expression, rewrite everything in terms of $u$, and the same integral becomes one you already know. Integration by parts works like a trade: you swap an integral you cannot do for one you can.

AQA 7357 has no formula sheet in the exam. The two rules below, and the standard integrals, must be recalled.

### 1. Integration by substitution

The chain rule says $\frac{d}{dx}F(g(x))=F'(g(x))g'(x)$. Reversing it gives:

$$\int f(g(x))\,g'(x)\,dx=\int f(u)\,du\qquad\text{where }u=g(x).$$

Method for an indefinite integral:

1. Choose $u=g(x)$, usually the inside function, the denominator, the exponent or the argument of a trig function.
2. Differentiate: $\frac{du}{dx}=g'(x)$, so $du=g'(x)\,dx$. Rearrange if a constant factor is needed.
3. Replace every $x$ and $dx$ by $u$ and $du$. No $x$ may remain.
4. Integrate in $u$.
5. Substitute back $u=g(x)$ and add $+c$.

For a **definite** integral, also change the limits: when $x=a$, $u=g(a)$; when $x=b$, $u=g(b)$. Evaluate in $u$ and never substitute back.

Common patterns to recognise:

| Pattern | Substitution | Result |
| --- | --- | --- |
| $\int (ax+b)^n\,dx$ | $u=ax+b$ | $\frac{1}{a}\cdot\frac{(ax+b)^{n+1}}{n+1}+c$ |
| $\int f'(x)f(x)^n\,dx$ | $u=f(x)$ | $\frac{f(x)^{n+1}}{n+1}+c$ |
| $\int \frac{f'(x)}{f(x)}\,dx$ | $u=f(x)$ | $\ln\lvert f(x)\rvert+c$ |
| $\int f'(x)e^{f(x)}\,dx$ | $u=f(x)$ | $e^{f(x)}+c$ |
| $\int f'(x)\cos f(x)\,dx$ | $u=f(x)$ | $\sin f(x)+c$ |

### 2. Integration by parts

The product rule says $\frac{d}{dx}(uv)=u\frac{dv}{dx}+v\frac{du}{dx}$. Integrating both sides and rearranging gives:

$$\int u\frac{dv}{dx}\,dx=uv-\int v\frac{du}{dx}\,dx.$$

This is **integration by parts**. Method:

1. Split the integrand into $u$ (a factor to differentiate) and $\frac{dv}{dx}$ (a factor to integrate).
2. Choose $u$ from products or logs first: the priority is **logarithm, inverse trig, algebraic, trig, exponential** (LATE). The aim is a simpler second integral.
3. Find $\frac{du}{dx}$ and integrate $\frac{dv}{dx}$ to get $v$. Drop the constant here.
4. Substitute into the formula, keeping the minus sign.
5. If the new integral is still a product, apply parts again. Stop when it is standard.

For a definite integral, put limits on the whole expression: $\left[uv\right]_a^b-\int_a^b v\frac{du}{dx}\,dx$.

## Key terms

| Term | Meaning |
| --- | --- |
| Substitution | Replacing part of an integrand by a new variable $u$ to reverse the chain rule |
| $du=g'(x)\,dx$ | The differential relation that converts $dx$ into $du$ |
| Limits in $u$ | The values of $u=g(x)$ at $x=a$ and $x=b$, used for a definite integral |
| Integrand | The function being integrated |
| Integration by parts | The rule $\int u\frac{dv}{dx}\,dx=uv-\int v\frac{du}{dx}\,dx$ |
| LATE | Priority order for choosing $u$: log, algebraic, trig, exponential |
| $\frac{dv}{dx}$ | The part of the integrand chosen to be integrated to find $v$ |
| Antiderivative | A function whose derivative is the integrand |
| Constant of integration $c$ | The unknown constant added to every indefinite integral |
| $\ln\lvert x\rvert$ | The natural logarithm of the modulus of $x$; used for $\int\frac1x\,dx$ |
| Definite integral | The number $\int_a^b f(x)\,dx=F(b)-F(a)$ |
| Standard integral | A known result such as $\int\frac1x\,dx=\ln\lvert x\rvert+c$ |

## Worked examples

### Example 1: substitution with an inside function (3 marks)

Find $\int 2x(x^2+1)^3\,dx$.

1. Let $u=x^2+1$, so $du=2x\,dx$ (M1).
2. Replace: $\int u^3\,du$ (M1).
3. Integrate: $\frac{u^4}{4}+c=\frac{(x^2+1)^4}{4}+c$ (A1).

### Example 2: substitution with changed limits (5 marks)

Evaluate $\int_0^2 x(x^2+3)^2\,dx$.

1. Let $u=x^2+3$, so $du=2x\,dx$, that is $x\,dx=\frac12\,du$ (M1).
2. Change the limits: $x=0$ gives $u=3$; $x=2$ gives $u=7$ (M1).
3. So the integral is $\frac12\int_3^7 u^2\,du$ (M1).
4. Integrate: $\frac12\left[\frac{u^3}{3}\right]_3^7=\frac12\left(\frac{343}{3}-9\right)$ (A1).
5. $\frac12\cdot\frac{316}{3}=\frac{158}{3}$ (about 52.7) (A1).

### Example 3: integration by parts (4 marks)

Find $\int x e^{2x}\,dx$.

1. Take $u=x$ and $\frac{dv}{dx}=e^{2x}$, so $\frac{du}{dx}=1$ and $v=\frac12e^{2x}$ (M1).
2. Apply the rule: $\int x e^{2x}\,dx=\frac12 x e^{2x}-\int \frac12 e^{2x}\,dx$ (M1).
3. The second integral is $\frac12\cdot\frac12e^{2x}=\frac14e^{2x}$ (A1).
4. So the answer is $\frac12 x e^{2x}-\frac14 e^{2x}+c$ (A1).

### Example 4: integration by parts with limits (5 marks)

Evaluate $\int_1^{e} \ln x\,dx$.

1. Take $u=\ln x$ and $\frac{dv}{dx}=1$, so $\frac{du}{dx}=\frac1x$ and $v=x$ (M1).
2. Parts: $\int\ln x\,dx=x\ln x-\int x\cdot\frac1x\,dx=x\ln x-\int 1\,dx$ (M1).
3. So $\int\ln x\,dx=x\ln x-x$ (A1).
4. At $x=e$: $e\ln e-e=e-e=0$. At $x=1$: $0-1=-1$ (M1).
5. Value $=0-(-1)=1$ (A1).

## Exam technique and mark-scheme wording

- For substitution, write the choice of $u$ and the derivative line explicitly: "Let $u=x^2+1$, $du=2x\,dx$". This earns the first method mark.
- Show that every $x$ has been removed before you integrate. A mixture of $x$ and $u$ in one line loses marks.
- For a definite integral by substitution, change the limits and say so: "$x=0\to u=3$, $x=2\to u=7$". Do not substitute back to $x$.
- For parts, state $u$, $\frac{dv}{dx}$, $\frac{du}{dx}$ and $v$ clearly. The method marks are for the correct choice and the correct formula; the accuracy mark is for the evaluated integral.
- Keep the minus sign: $\int u\frac{dv}{dx}\,dx=uv-\int v\frac{du}{dx}\,dx$. The second integral includes the minus.
- "Hence" means use the previous part. For example, a part (a) that proves a substitution or finds a standard integral must be quoted.
- Give exact values (fractions, $\ln$, $e$, $\pi$) unless a decimal accuracy is asked for.
- For "show that" questions, the answer is given: you must show each algebraic step and the change of limits.

## Common examiner mistakes

1. Leaving a mixture of $x$ and $u$ in the integrand. Correct: replace every $x$ and $dx$ before integrating.
2. Forgetting to change the limits for a definite integral. Correct: $u=g(a)$ and $u=g(b)$.
3. Substituting back to $x$ and then also using the $u$-limits. Correct: evaluate in $u$, or substitute back and use the original $x$-limits, never a mix.
4. Dropping the constant factor when $du=k\,dx$. Correct: $dx=\frac1k\,du$, for example $x\,dx=\frac12\,du$ when $u=x^2$.
5. Choosing the wrong $u$ for parts, for example $u=e^{2x}$ in $\int x e^{2x}\,dx$. Correct: $u=x$, so the algebraic factor is differentiated.
6. Missing the minus sign in the parts formula. Correct: $uv-\int v\frac{du}{dx}\,dx$.
7. Forgetting $+c$ in an indefinite integral, or adding $+c$ to a definite one. Correct: $+c$ for indefinite only.
8. Writing $\ln x$ where the input can be negative. Correct: $\ln\lvert f(x)\rvert+c$, for example $\int\frac{2x}{x^2+1}\,dx=\ln(x^2+1)+c$ but $\int\frac1{x-1}\,dx=\ln\lvert x-1\rvert+c$.

## Self-check quiz

1. State $du$ in terms of $dx$ when $u=x^2+5$.
2. Find $\int 6x(x^2+1)^2\,dx$.
3. Use the substitution $u=3x+1$ to find $\int (3x+1)^4\,dx$.
4. Evaluate $\int_0^1 2x e^{x^2}\,dx$.
5. Find $\int x\cos x\,dx$.
6. Find $\int x\ln x\,dx$.
7. Evaluate $\int_0^{\pi/2} x\sin x\,dx$.
8. Evaluate $\int_1^2 \frac{2x}{x^2+1}\,dx$.

```youtube
id: GzEx5x_ph2g
title: A-Level Maths: H5-12 Further Integration: Introducing Integration by Substitution
channel: TLMaths
```

```youtube
id: MeHuy4OAuus
title: A-Level Maths: H5-26 Further Integration: Introducing Integration by Parts & LATE
channel: TLMaths
```

## Self-check answers

1. $u=x^2+5$ gives $\frac{du}{dx}=2x$, so $du=2x\,dx$. (1 mark)
2. Let $u=x^2+1$, $du=2x\,dx$; then $6x\,dx=3\,du$ and the integral is $3\int u^2\,du=u^3+c=(x^2+1)^3+c$. (3 marks)
3. $u=3x+1$, $du=3\,dx$, so $\int u^4\cdot\frac13\,du=\frac{u^5}{15}+c=\frac{(3x+1)^5}{15}+c$. (3 marks)
4. $u=x^2$, $du=2x\,dx$; limits $x=0\to u=0$, $x=1\to u=1$; the integral is $\int_0^1 e^u\,du=\left[e^u\right]_0^1=e-1$. (3 marks)
5. $u=x$, $\frac{dv}{dx}=\cos x$: $\frac{du}{dx}=1$, $v=\sin x$; the integral is $x\sin x-\int\sin x\,dx=x\sin x+\cos x+c$. (3 marks)
6. $u=\ln x$, $\frac{dv}{dx}=x$: $\frac{du}{dx}=\frac1x$, $v=\frac{x^2}{2}$; the integral is $\frac{x^2}{2}\ln x-\int\frac x2\,dx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+c$. (3 marks)
7. $u=x$, $\frac{dv}{dx}=\sin x$: $\frac{du}{dx}=1$, $v=-\cos x$; so $\int x\sin x\,dx=-x\cos x+\int\cos x\,dx=-x\cos x+\sin x$. At $\frac{\pi}{2}$: $0+1=1$; at $0$: $0+0=0$; value $=1$. (4 marks)
8. Let $u=x^2+1$, $du=2x\,dx$; limits $x=1\to u=2$, $x=2\to u=5$; the integral is $\int_2^5\frac1u\,du=\left[\ln u\right]_2^5=\ln5-\ln2=\ln\frac52$. (3 marks)
