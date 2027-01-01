**Specification:** OCR A Level Mathematics A H240 — 1.08i Integration by parts (Integration).

## What you need to know

**Integration by parts** reverses the product rule of differentiation. It turns the integral of a product into a different integral, which is sometimes much easier to do. The formula is

$$\int u\,\frac{dv}{dx}\,dx = uv - \int v\,\frac{du}{dx}\,dx$$

or, in the shorter form,

$$\int u\,dv = uv - \int v\,du$$

**Analogy:** integration by parts is like moving house. You cannot lift the whole sofa up the stairs at once, so you take off the cushions (differentiate one part) and carry the frame (integrate the other part) separately. The job becomes two small carries instead of one impossible lift.

### Where it comes from

The product rule says $\frac{d}{dx}(uv)=\frac{du}{dx}v+u\frac{dv}{dx}$. Integrating both sides and rearranging gives the formula above. Every product rule you differentiated can be "undone" this way.

### Choosing $u$ and $\frac{dv}{dx}$

You want $u$ to become **simpler when differentiated**, and $\frac{dv}{dx}$ to be something you can **integrate**. A useful order of preference for $u$:

1. $\ln x$ (differentiating removes the logarithm),
2. powers of $x$ such as $x$, $x^2$ (each differentiation lowers the power),
3. single exponentials and trig functions (these make good $\frac{dv}{dx}$ as well).

Never choose $u$ to be the part that becomes harder when differentiated, and never choose $\frac{dv}{dx}$ that you cannot integrate.

### Steps for an indefinite integral

1. Write the integrand as a product $u\cdot\frac{dv}{dx}$; state $u$ and $\frac{dv}{dx}$.
2. Differentiate $u$ to get $\frac{du}{dx}$; write it down.
3. Integrate $\frac{dv}{dx}$ to get $v$ (no constant needed here).
4. Substitute into $\int u\frac{dv}{dx}\,dx=uv-\int v\frac{du}{dx}\,dx$.
5. Check whether the new integral is easier; if not, swap the choices before continuing.
6. Integrate the new integral, if necessary by parts again.
7. Add $+c$.

### Definite integrals

$$\int_a^b u\,\frac{dv}{dx}\,dx = \left[uv\right]_a^b - \int_a^b v\,\frac{du}{dx}\,dx$$

Evaluate $\left[uv\right]_a^b$ at the same time as the final integral. Keep the limits on both integrals until the end.

### Repeated parts and the "reappearing" trick

- For $\int x^2 e^x\,dx$, apply parts twice: the power of $x$ drops $2\to1\to0$.
- For $\int e^x\cos x\,dx$ or $\int e^x\sin x\,dx$, apply parts twice and the original integral appears again on the right. Collect it on the left and divide by the constant coefficient. No constant is added until the final rearrangement: e.g. $I=e^x(\sin x+\cos x)-I$, so $I=\frac12e^x(\sin x+\cos x)+c$.
- For $\int \ln x\,dx$ use $u=\ln x$, $\frac{dv}{dx}=1$: $\int \ln x\,dx=x\ln x-x+c$.
- Constants can be included in $v$ to make the next integral simpler, but only add $+c$ at the end.

### Common standard results

$$\int \ln x\,dx=x\ln x-x+c, \qquad \int x e^x\,dx=(x-1)e^x+c$$

$$\int x\sin x\,dx=-x\cos x+\sin x+c, \qquad \int x\cos x\,dx=x\sin x+\cos x+c$$

## Key terms

| Term | Meaning |
| --- | --- |
| Integration by parts | A method for integrating products: $\int u\,dv=uv-\int v\,du$ |
| $u$ and $dv/dx$ | The two factors you choose to differentiate and integrate |
| Product rule | The differentiation rule that integration by parts reverses |
| $\frac{du}{dx}$ | The derivative of the chosen $u$ |
| $v$ | An antiderivative of $\frac{dv}{dx}$ |
| Repeated parts | Applying the formula more than once for $\int x^2 e^x\,dx$ |
| Reappearing integral | When the original integral returns on the right and is collected |
| Definite parts | $\left[uv\right]_a^b-\int_a^b v\frac{du}{dx}dx$ |
| $\ln x$ choice | Taking $u=\ln x$ when the integrand has a logarithm |
| $dv=1$ trick | Writing $\ln x=(\ln x)\cdot1$ to integrate $\ln x$ |
| Constant of integration | Added once at the final step |
| Product | An integrand written as one function times another |

## Worked examples

### Example 1: $x$ times an exponential (4 marks)

Find $\displaystyle \int x e^x\,dx$.

1. Let $u=x$ and $\frac{dv}{dx}=e^x$, so $\frac{du}{dx}=1$ and $v=e^x$ (M1).
2. $\int x e^x\,dx = x e^x-\int e^x\,dx$ (M1).
3. $=xe^x-e^x+c$ (M1).
4. $=(x-1)e^x+c$ (A1).

### Example 2: $x\cos x$ (4 marks)

Find $\displaystyle \int x\cos x\,dx$.

1. Let $u=x$, $\frac{dv}{dx}=\cos x$: $\frac{du}{dx}=1$, $v=\sin x$ (M1).
2. $\int x\cos x\,dx=x\sin x-\int \sin x\,dx$ (M1).
3. $=x\sin x-(-\cos x)+c=x\sin x+\cos x+c$ (M1, A1).

### Example 3: a definite integral (4 marks)

Evaluate $\displaystyle \int_0^1 x e^{2x}\,dx$.

1. Let $u=x$, $\frac{dv}{dx}=e^{2x}$: $\frac{du}{dx}=1$, $v=\frac12e^{2x}$ (M1).
2. $\displaystyle \int_0^1 x e^{2x}\,dx=\left[\frac12 x e^{2x}\right]_0^1-\int_0^1 \frac12e^{2x}\,dx$ (M1).
3. First bracket: $\frac12e^2-\frac12(0)=\frac12e^2$. Second: $\left[\frac14e^{2x}\right]_0^1=\frac14(e^2-1)$ (M1).
4. Answer: $\frac12e^2-\frac14e^2+\frac14=\frac{e^2+1}{4}\approx 2.10$ (A1).

### Example 4: parts twice (4 marks)

Find $\displaystyle \int x^2 e^x\,dx$.

1. First parts: $u=x^2$, $\frac{dv}{dx}=e^x$ gives $x^2e^x-2\int x e^x\,dx$ (M1).
2. Second parts: $\int x e^x\,dx=(x-1)e^x$ (M1).
3. So the integral is $x^2e^x-2(x-1)e^x+c$ (M1).
4. $=(x^2-2x+2)e^x+c$ (A1).

### Example 5: the reappearing integral (4 marks)

Find $\displaystyle I=\int e^x\cos x\,dx$.

1. Let $u=\cos x$, $\frac{dv}{dx}=e^x$: $\frac{du}{dx}=-\sin x$, $v=e^x$, so $I=e^x\cos x+\int e^x\sin x\,dx$ (M1).
2. Parts again on $\int e^x\sin x\,dx$ with $u=\sin x$: $e^x\sin x-\int e^x\cos x\,dx=e^x\sin x-I$ (M1).
3. So $I=e^x\cos x+e^x\sin x-I$, giving $2I=e^x(\sin x+\cos x)$ (M1).
4. $I=\frac12e^x(\sin x+\cos x)+c$ (A1).

## Exam technique and mark-scheme wording

- Always write "Let $u=\dots$, $\frac{dv}{dx}=\dots$, so $\frac{du}{dx}=\dots$, $v=\dots$" before applying the formula. Marks are awarded for correct $u,v$ even if the later algebra slips.
- For definite integrals write the bracket and the limits together: $\left[uv\right]_a^b-\int_a^b v\frac{du}{dx}\,dx$. Marks are lost when the limits are dropped from the second term.
- If the first choice gives a harder integral (e.g. $\int e^x\sin x\,dx$ choosing $u=e^x$ and $\frac{dv}{dx}=\sin x$ works too, but $\int x\ln x\,dx$ needs $u=\ln x$), change the choices and say so.
- For the reappearing integral, state clearly "let $I=\dots$", substitute, solve for $I$, and only then add $+c$.
- "**By differentiating your answer**, show that…" is a common check: it earns marks for the correct derivative, so do it carefully.
- Exact answers are expected: $\frac{e^2+1}{4}$, $x\sin x+\cos x+c$; decimals only when asked.
- Trig functions use radians.

## Common examiner mistakes

1. Choosing $u$ and $\frac{dv}{dx}$ the wrong way round. Correct: let $u$ be the part that simplifies when differentiated, e.g. $u=x$ for $\int x\sin x\,dx$.
2. Getting the sign wrong in $-\int v\frac{du}{dx}\,dx$. Correct: write the minus sign and the integral together, then substitute $v$ and $\frac{du}{dx}$ in brackets.
3. Missing the minus sign when integrating $\sin x$, e.g. $\int \sin x\,dx=-\cos x$, so $-\int \sin x\,dx=+\cos x$.
4. Forgetting the limits on the second integral in a definite integral. Correct: keep $\int_a^b$ on both terms.
5. Applying parts once for $\int x^2 e^x\,dx$. Correct: apply twice; the power must reach zero.
6. Adding $+c$ in the middle of the reappearing-integral method, or dividing the constant by 2. Correct: solve $2I=\dots$ first, then $I$ with a single $+c$.
7. Choosing $v$ with a wrong factor, e.g. integrating $e^{2x}$ as $e^{2x}$ instead of $\frac12e^{2x}$.
8. Leaving an indefinite integral without $+c$.

## Self-check quiz

1. Find $\displaystyle \int x e^{3x}\,dx$.
2. Find $\displaystyle \int x\sin x\,dx$.
3. Evaluate $\displaystyle \int_0^{\pi} x\cos x\,dx$ using radians.
4. Find $\displaystyle \int x^2\cos x\,dx$.
5. Find $\displaystyle \int \ln x\,dx$ using $u=\ln x$.
6. Find $\displaystyle \int x\ln x\,dx$ (use $u=\ln x$, $\frac{dv}{dx}=x$).
7. Evaluate $\displaystyle \int_0^1 x e^{-x}\,dx$.

```youtube
id: ueWWMLrR4Ow
title: Integration by Parts
channel: Maths Genie
```

## Self-check answers

1. $u=x$, $\frac{dv}{dx}=e^{3x}$: $\frac{1}{3}xe^{3x}-\int\frac13e^{3x}dx=\frac{1}{3}xe^{3x}-\frac{1}{9}e^{3x}+c=\frac{e^{3x}}{9}(3x-1)+c$.

2. $u=x$, $\frac{dv}{dx}=\sin x$: $-x\cos x+\int\cos x\,dx=-x\cos x+\sin x+c$.

3. $\left[x\sin x\right]_0^{\pi}-\int_0^{\pi}\sin x\,dx = (\pi\sin\pi-0)-[-\cos x]_0^{\pi}=0+(\cos\pi-\cos 0)=-1-1=-2$.

4. Parts twice: $x^2\sin x-\int 2x\sin x\,dx=x^2\sin x-2(-x\cos x+\sin x)+c=(x^2-2)\sin x+2x\cos x+c$.

5. $u=\ln x$, $\frac{dv}{dx}=1$, so $\frac{du}{dx}=\frac1x$, $v=x$: $x\ln x-\int 1\,dx=x\ln x-x+c$.

6. $u=\ln x$, $\frac{dv}{dx}=x$: $\frac{du}{dx}=\frac1x$, $v=\frac{x^2}{2}$; integral $=\frac{x^2}{2}\ln x-\int \frac{x}{2}\,dx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+c=\frac{x^2}{4}(2\ln x-1)+c$.

7. $u=x$, $\frac{dv}{dx}=e^{-x}$: $-xe^{-x}+\int e^{-x}\,dx=-xe^{-x}-e^{-x}$; from $0$ to $1$: $\left[-xe^{-x}-e^{-x}\right]_0^1=(-e^{-1}-e^{-1})-(-0-1)=1-2e^{-1}\approx 0.264$.
