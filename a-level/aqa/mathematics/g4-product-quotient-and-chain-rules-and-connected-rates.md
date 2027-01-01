**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, G4.

## What you need to know

**Analogy:** most functions are machines built from simpler ones: two functions multiplied, one divided by another, or one function fed into another. The three rules in this note are the instructions for opening each kind of machine: you do not need to invent new derivatives, you break the function into parts whose derivatives you know and fit them together. Connected rates are the same chain rule with time as the thread.

### 1. The product rule

If $y=uv$, where $u$ and $v$ are functions of $x$, then

$$\frac{dy}{dx}=u\frac{dv}{dx}+v\frac{du}{dx}.$$

Say: "differentiate the first times the second, plus the first times the derivative of the second." Differentiate one factor at a time and leave the other alone, then add the two results. The product rule is printed in the AQA formulae booklet (as $\frac{d}{dx}f(x)g(x)=f'(x)g(x)+f(x)g'(x)$), but you must be able to use it fluently.

Example: $y=x^2\sin x$ with $u=x^2$, $v=\sin x$ gives $\frac{dy}{dx}=2x\sin x+x^2\cos x$.

For three factors $y=uvw$: differentiate one factor at a time and add: $\frac{dy}{dx}=u'vw+uv'w+uvw'$.

### 2. The quotient rule

If $y=\frac{u}{v}$ with $v\ne0$, then

$$\frac{dy}{dx}=\frac{v\frac{du}{dx}-u\frac{dv}{dx}}{v^2}.$$

Say: "bottom times derivative of top, minus top times derivative of bottom, all over bottom squared." The order of the subtraction matters. The quotient rule is printed in the formulae booklet. Two things to check: the denominator is the ORIGINAL $v$ squared (not its derivative), and $v^2$ is always positive.

Special case: $y=\frac{1}{v}$ gives $-\frac{v'}{v^2}$. For example $\frac{d}{dx}\tan x=\frac{d}{dx}\frac{\sin x}{\cos x}=\frac{\cos^2x+\sin^2x}{\cos^2x}=\sec^2x$.

### 3. The chain rule

If $y$ is a function of $u$, and $u$ is a function of $x$, then

$$\frac{dy}{dx}=\frac{dy}{du}\times\frac{du}{dx}.$$

In function notation: $\frac{d}{dx}f(g(x))=f'(g(x))\,g'(x)$: differentiate the outer function, leave the inside alone, then multiply by the derivative of the inside. The chain rule is printed in the booklet. It is the most used rule of all:

- $y=(3x+1)^5$: outer "power 5", inside $3x+1$: $\frac{dy}{dx}=5(3x+1)^4\times3=15(3x+1)^4$.
- $y=e^{x^2}$: $\frac{dy}{dx}=e^{x^2}\times2x$.
- $y=\sin(2x^2)$: $\frac{dy}{dx}=\cos(2x^2)\times4x$.
- $y=\ln(5x-2)$: $\frac{dy}{dx}=\frac{1}{5x-2}\times5$.
- $y=\sqrt{4x+1}$: rewrite as $(4x+1)^{1/2}$: $\frac{dy}{dx}=\frac12(4x+1)^{-1/2}\times4=\frac{2}{\sqrt{4x+1}}$.
- $y=\ln\lvert x\rvert$: $\frac{dy}{dx}=\frac1x$.

### 4. Inverse functions

If $y=f(x)$ has an inverse and $\frac{dx}{dy}\ne0$, then

$$\frac{dy}{dx}=\frac{1}{\frac{dx}{dy}}.$$

Example: $y=\ln x$ is the inverse of $x=e^y$, so $\frac{dy}{dx}=\frac{1}{dx/dy}=\frac{1}{e^y}=\frac1x$.

### 5. Connected rates of change

If two quantities depend on time $t$, the chain rule links their rates:

$$\frac{dV}{dt}=\frac{dV}{dr}\times\frac{dr}{dt}.$$

Method:

1. Write down the rate you are given and the rate you want, with units.
2. Find a formula linking the two quantities (for example $V=\frac43\pi r^3$).
3. Differentiate the formula with respect to the linking variable ($\frac{dV}{dr}=4\pi r^2$).
4. Split the wanted rate into known rates using the chain rule.
5. Substitute the values at the instant asked for, with units.

### 6. Choosing the right rule

Look at the overall structure of the function last. A product $uv$: product rule. A fraction: quotient rule. Something "inside" a function (brackets, powers of brackets, $\sin(ax+b)$, $e^{g(x)}$, $\ln(g(x))$): chain rule. Combinations are common, for example $y=x^2e^{3x}$ (product, with chain for $e^{3x}$) or $y=\frac{\sin 2x}{x}$ (quotient, with chain in the numerator).

## Key terms

| Term | Meaning |
| --- | --- |
| Product rule | $\frac{d}{dx}(uv)=u\frac{dv}{dx}+v\frac{du}{dx}$ |
| Quotient rule | $\frac{d}{dx}\left(\frac uv\right)=\frac{v\frac{du}{dx}-u\frac{dv}{dx}}{v^2}$ |
| Chain rule | $\frac{dy}{dx}=\frac{dy}{du}\cdot\frac{du}{dx}$ |
| Composite function | Function of a function, $f(g(x))$ |
| Inner derivative | $g'(x)$, the derivative of the inside function |
| Connected rates | Rates of change of two quantities linked by time |
| Rate of change | $\frac{dQ}{dt}$: how fast quantity $Q$ changes with time |
| $\frac{dV}{dt}$ | Rate of change of volume with time (e.g. cm$^3$ s$^{-1}$) |
| Inverse function | Function that reverses another; $\frac{dy}{dx}=1/\frac{dx}{dy}$ |
| Differentiating one factor | Leaving the other factor unchanged in the product rule |
| With respect to $x$ | Differentiating with $x$ as the variable |
| Chain rule with time | $\frac{dA}{dt}=\frac{dA}{dB}\times\frac{dB}{dt}$ |

## Worked examples

### Example 1 (4 marks)

Differentiate $y=x^2e^{3x}$.

Take $u=x^2$, $v=e^{3x}$. Then $u'=2x$ (B1) and $v'=3e^{3x}$ (B1, chain rule).
Product rule: $\frac{dy}{dx}=2x e^{3x}+x^2(3e^{3x})$ (M1).
So $\frac{dy}{dx}=xe^{3x}(2+3x)$. (A1) **(4 marks)**

### Example 2 (4 marks)

Differentiate $y=\frac{\sin 3x}{x}$.

With $u=\sin 3x$ ($u'=3\cos 3x$) and $v=x$ ($v'=1$) (M1):
$\frac{dy}{dx}=\frac{x(3\cos 3x)-(\sin 3x)(1)}{x^2}$ (M1, A1).
So $\frac{dy}{dx}=\frac{3x\cos 3x-\sin 3x}{x^2}$. (A1) **(4 marks)**

### Example 3 (4 marks)

Differentiate $y=(2x^3-5)^4$ and $y=\ln(4x^2+1)$.

First: chain rule with inside $u=2x^3-5$, $u'=6x^2$. So $\frac{dy}{dx}=4(2x^3-5)^3\times6x^2=24x^2(2x^3-5)^3$ (M1, A1).
Second: $\frac{dy}{dx}=\frac{1}{4x^2+1}\times8x=\frac{8x}{4x^2+1}$ (M1, A1). **(4 marks)**

### Example 4 (5 marks)

Air is pumped into a spherical balloon so that its volume increases at $20$ cm$^3$ s$^{-1}$. Find the rate at which the radius is increasing when the radius is $5$ cm. Give the answer to 3 significant figures.

Volume of a sphere: $V=\frac43\pi r^3$ (B1).
Differentiate: $\frac{dV}{dr}=4\pi r^2$ (M1).
Chain rule: $\frac{dV}{dt}=\frac{dV}{dr}\times\frac{dr}{dt}$, so $\frac{dr}{dt}=\frac{dV/dt}{4\pi r^2}$ (M1).
At $r=5$: $\frac{dV}{dr}=4\pi(25)=100\pi$, so $\frac{dr}{dt}=\frac{20}{100\pi}=\frac{1}{5\pi}$ (A1).
$\frac{dr}{dt}\approx0.0637$ cm s$^{-1}$ (3 significant figures) (A1). **(5 marks)**

## Exam technique and mark-scheme wording

- Method marks (M1) go to the correct rule written or used with the right structure; the accuracy marks (A1) need the correct inner derivative, signs and simplification. Even if the final answer is wrong, a correct product-rule set-up usually scores the method mark.
- Do not expand products before differentiating unless it is easier: $x^2e^{3x}$ cannot be expanded, so use the rule. For a product like $(x+1)(x-2)$ expanding is often faster and valid.
- Quotient rule numerator order: "bottom times derivative of top minus top times derivative of bottom". Reversing the signs loses the accuracy mark.
- For connected rates: define the symbols ("let $r$ cm be the radius and $V$ cm$^3$ the volume at time $t$ seconds"), state the chain-rule equation with $\frac{dV}{dt}$, and give units with the final answer.
- If a rate is decreasing, the derivative is negative (for example $\frac{dV}{dt}=-15$); keep the sign until the end, then say "decreasing at …".
- "Leave your answer in an exact form" means keep $\pi$, $e$, $\ln$ or surds; do not give decimals.
- Chain rule answers can be left factorised: $xe^{3x}(2+3x)$ is fully correct and often preferred to $2xe^{3x}+3x^2e^{3x}$.
- The chain rule with $\ln(g(x))$ gives $\frac{g'(x)}{g(x)}$; write this form for a quick accuracy mark.

## Common examiner mistakes

1. In the product rule, leaving out the second term or differentiating both factors at once: $\frac{d}{dx}(uv)$ is NOT $u'v'$. Correct: $u'v+uv'$.
2. In the quotient rule, writing $\frac{u'v-uv'}{v^2}$ or dividing by $v'^2$ instead of $v^2$. Correct order: $vu'-uv'$ over $v^2$.
3. In the chain rule, forgetting the inner derivative: $\frac{d}{dx}(3x+1)^5=5(3x+1)^4$ is missing the factor $3$.
4. Applying the power rule to brackets without the chain rule, or applying the product rule where the chain rule is needed: $xe^{3x}$ is a product; $e^{3x}$ alone needs the chain rule.
5. In connected rates, inverting the chain rule: $\frac{dr}{dt}=\frac{dV}{dt}\cdot\frac{dV}{dr}$ instead of dividing by $\frac{dV}{dr}$.
6. Forgetting units or sign in a rate question: state cm s$^{-1}$ and say increasing or decreasing.
7. Treating $\ln(3x)$ as $\frac{1}{3x}$ without the inner derivative: correct is $\frac{1}{3x}\times3=\frac1x$.
8. Differentiating $\sin 3x$ as $3\sin 3x$ or $\cos 3x$ without the factor $3$; correct $\frac{d}{dx}\sin 3x=3\cos 3x$.

## Self-check quiz

1. State the product rule for $\frac{d}{dx}(uv)$.
2. Differentiate $y=x^3\ln x$.
3. Differentiate $y=\frac{x^2}{2x+1}$.
4. Differentiate $y=e^{x^2-3x}$.
5. Differentiate $y=\sqrt{3x+4}$.
6. Differentiate $y=\sin^2 x$ (that is $(\sin x)^2$).
7. The radius of a circle grows at $0.5$ cm s$^{-1}$. Find the rate of increase of the area when $r=10$ cm.
8. The volume of a cone is $V=\frac13\pi r^2h$ with $h$ fixed at $6$ cm. Given $\frac{dV}{dt}=12\pi$ cm$^3$ s$^{-1}$, find $\frac{dr}{dt}$ when $r=3$ cm.

```youtube
id: eeXTgSniNiI
title: A-Level Maths: G4-10 Differentiation: Introducing the Product Rule
channel: TLMaths
```

```youtube
id: BIu0m2DObAA
title: A-Level Maths: G4-01 Differentiation: Introducing the Chain Rule
channel: TLMaths
```

## Self-check answers

1. $\frac{d}{dx}(uv)=u\frac{dv}{dx}+v\frac{du}{dx}$. (1 mark)
2. $u=x^3$, $v=\ln x$: $\frac{dy}{dx}=3x^2\ln x+x^3\cdot\frac1x=3x^2\ln x+x^2$. (2 marks)
3. $\frac{dy}{dx}=\frac{(2x+1)(2x)-x^2(2)}{(2x+1)^2}=\frac{4x^2+2x-2x^2}{(2x+1)^2}=\frac{2x^2+2x}{(2x+1)^2}$. (3 marks)
4. Chain rule: $\frac{dy}{dx}=e^{x^2-3x}(2x-3)$. (1 mark)
5. $y=(3x+4)^{1/2}$: $\frac{dy}{dx}=\frac12(3x+4)^{-1/2}\times3=\frac{3}{2\sqrt{3x+4}}$. (2 marks)
6. Chain rule: $\frac{dy}{dx}=2\sin x\cos x=\sin 2x$. (2 marks)
7. $A=\pi r^2$, $\frac{dA}{dr}=2\pi r$, so $\frac{dA}{dt}=2\pi r\frac{dr}{dt}=2\pi(10)(0.5)=10\pi\approx31.4$ cm$^2$ s$^{-1}$. (3 marks)
8. With $h=6$: $V=2\pi r^2$, so $\frac{dV}{dr}=4\pi r$. Then $\frac{dr}{dt}=\frac{dV/dt}{4\pi r}=\frac{12\pi}{12\pi}=1$ cm s$^{-1}$. (3 marks)
