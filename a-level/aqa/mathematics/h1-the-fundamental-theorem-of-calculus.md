**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H1.

## What you need to know

**Analogy:** imagine measuring the area under a curve by sliding a vertical line from left to right. The speed at which the area grows as the line moves is exactly the height of the curve there. Integration is the reverse of differentiation, and the Fundamental Theorem of Calculus makes that link precise.

### 1. Integration reverses differentiation

You already know how to differentiate. **Integration** asks the opposite question: which function, when differentiated, gives this function?

If $F'(x)=f(x)$, then $F$ is an **antiderivative** of $f$. Every antiderivative has the form $F(x)+c$, because the derivative of a constant is zero. We write
$$\int f(x)\,dx=F(x)+c.$$
The symbol $\int$ is the integral sign, $f(x)$ is the integrand and $dx$ tells you that the variable is $x$.

- Since $\frac{d}{dx}(x^3)=3x^2$, an antiderivative of $3x^2$ is $x^3$.
- Since $\frac{d}{dx}(x^3+7)=3x^2$ too, the general antiderivative is $x^3+c$.
- Always add $+c$ for an indefinite integral (one with no limits).

### 2. The Fundamental Theorem of Calculus

Let $y=f(x)$ be a continuous curve above the $x$-axis, and let $A(x)$ be the area under the curve from a fixed point $a$ to $x$. Increase $x$ by a small amount $h$. The extra area is a thin strip of height $f(x)$ and width $h$:
$$A(x+h)-A(x)\approx f(x)\,h.$$
Divide by $h$ and let $h\to0$: the average rate of change of the area is $\frac{A(x+h)-A(x)}{h}\to f(x)$. So
$$A'(x)=f(x).$$
The area function is an antiderivative of $f$. This is the **Fundamental Theorem of Calculus**: for a continuous $f$ on $[a,b]$ with antiderivative $F$,
$$\int_a^b f(x)\,dx=F(b)-F(a).$$
The answer is written using square brackets:
$$\int_a^b f(x)\,dx=\Bigl[F(x)\Bigr]_a^b=F(b)-F(a).$$
The constant $c$ cancels, so any antiderivative works: $(F(b)+c)-(F(a)+c)=F(b)-F(a)$.

### 3. What the definite integral means

- $\int_a^b f(x)\,dx$ is the **signed area** between the curve and the $x$-axis from $x=a$ to $x=b$: area above the axis counts positive, area below counts negative.
- $a$ is the lower limit and $b$ the upper limit; the lower limit is written at the bottom of the integral sign.
- If $f$ is above the axis, the integral equals the actual area.
- If $f$ goes below the axis, the integral is the area above minus the area below. To get total area, split at the roots.
- Swap the limits changes the sign: $\int_b^a f(x)\,dx=-\int_a^b f(x)\,dx$.
- If the limits are equal the integral is zero: $\int_a^a f(x)\,dx=0$.

### 4. Properties you may use

For constants $\lambda$ and $\mu$:
$$\int_a^b \bigl(\lambda f(x)+\mu g(x)\bigr)\,dx=\lambda\int_a^b f(x)\,dx+\mu\int_a^b g(x)\,dx.$$
Splitting at a point $c$ between $a$ and $b$:
$$\int_a^b f(x)\,dx=\int_a^c f(x)\,dx+\int_c^b f(x)\,dx.$$
Differentiating an integral with a variable upper limit returns the integrand:
$$\frac{d}{dx}\int_a^x f(t)\,dt=f(x).$$
This is the theorem in its other form: differentiation and integration undo each other.

### 5. Integration as the limit of a sum

Divide the interval $[a,b]$ into $n$ strips of equal width $h=\frac{b-a}{n}$. In strip $i$, take the height $f(x_i)$ at the left of the strip. The strip area is about $f(x_i)h$, so the total area is roughly $\sum_{i=1}^n f(x_i)h$. As $n\to\infty$ and $h\to0$, the strips become exact and
$$\lim_{n\to\infty}\sum_{i=1}^n f(x_i)\,\frac{b-a}{n}=\int_a^b f(x)\,dx.$$
This is why integration gives area. The trapezium rule (I3) uses the same idea with trapezium-shaped strips.

### 6. What is given in the exam

The Fundamental Theorem and the limit-of-a-sum definition are not printed in the exam; you must know them. Appendix B gives the standard derivative rules needed to check an antiderivative.

## Key terms

| Term | Meaning |
| --- | --- |
| Integration | The process of finding a function from its derivative |
| Antiderivative | A function $F$ such that $F'(x)=f(x)$ |
| Indefinite integral | $\int f(x)\,dx=F(x)+c$, the family of all antiderivatives |
| Definite integral | $\int_a^b f(x)\,dx$, a number found from two limits |
| Integrand | The function $f(x)$ being integrated |
| Limits of integration | The lower limit $a$ and upper limit $b$ |
| Fundamental Theorem of Calculus | $\int_a^b f(x)\,dx=F(b)-F(a)$ where $F'=f$ |
| $\Bigl[F(x)\Bigr]_a^b$ | Notation for $F(b)-F(a)$ |
| Signed area | Area above the $x$-axis minus area below it |
| Constant of integration | The $+c$ added to an indefinite integral |
| Limit of a sum | The integral as the limit of $\sum f(x_i)h$ as $h\to0$ |
| Continuous function | A curve with no breaks or jumps on the interval |

## Worked examples

### Example 1: using the Fundamental Theorem (3 marks)

Evaluate $\int_1^3 (x^2+1)\,dx$.

Solution: an antiderivative is $\frac{x^3}{3}+x$ (M1). Evaluate at the limits: $\left[\frac{x^3}{3}+x\right]_1^3=\left(\frac{27}{3}+3\right)-\left(\frac{1}{3}+1\right)$ (M1) $=12-\frac{4}{3}=\frac{32}{3}$ (A1).

### Example 2: differentiating an integral (2 marks)

Find $\frac{d}{dx}\int_0^x (t^2+1)\,dt$.

Solution: the integrand is continuous and the upper limit is $x$, so the Fundamental Theorem gives $\frac{d}{dx}\int_0^x (t^2+1)\,dt=t^2+1$ evaluated at $t=x$, which is $x^2+1$ (M1 A1).

### Example 3: using properties of definite integrals (3 marks)

Given $\int_0^3 f(x)\,dx=5$ and $\int_3^4 f(x)\,dx=-2$, find $\int_0^4 f(x)\,dx$ and $\int_4^0 f(x)\,dx$.

Solution: $\int_0^4 f(x)\,dx=\int_0^3 f(x)\,dx+\int_3^4 f(x)\,dx=5+(-2)=3$ (M1 A1). Reversing the limits changes the sign, so $\int_4^0 f(x)\,dx=-3$ (A1).

### Example 4: a limit of a sum (4 marks)

Find $\lim_{n\to\infty}\sum_{i=1}^{n}\left(2+\frac{i}{n}\right)\frac{1}{n}$.

Solution: this is a right-end sum with $h=\frac{1}{n}$ on $[0,1]$ (M1), so the limit is $\int_0^1 (2+x)\,dx$ (M1). An antiderivative is $2x+\frac{x^2}{2}$ (M1). Evaluate: $\left[2x+\frac{x^2}{2}\right]_0^1=2+\frac{1}{2}=\frac{5}{2}$ (A1).

## Exam technique and mark-scheme wording

- Show the antiderivative in square brackets with the limits, for example $\left[\frac{x^3}{3}\right]_1^2$. The method mark is often for the antiderivative and a separate one for substituting the limits.
- Write the upper limit value minus the lower limit value in that order; a sign error here loses the accuracy mark.
- Give exact values as fractions or with roots unless told to round. If a decimal is asked for, give 3 significant figures unless another accuracy is stated.
- When the question says "evaluate", the answer is a number. When it says "find", give the expression with $+c$ for an indefinite integral.
- For "limit of a sum" questions, first identify $h$ and the function, then replace the limit by $\int_0^1$ or $\int_a^b$; a short statement of the mapping earns the method mark.
- Use the Fundamental Theorem to explain why differentiating an integral with upper limit $x$ returns $f(x)$; the answer is the integrand with the dummy variable replaced by $x$.

## Common examiner mistakes

1. Writing $+c$ on a definite integral. The constant cancels, so a definite integral is a number.
2. Substituting the limits the wrong way round, lower minus upper, giving the negative of the correct answer.
3. Forgetting the antiderivative and integrating the limits directly, for example writing $F(3-1)$.
4. Confusing $\int_a^b$ with the total area when the curve dips below the axis; the integral is a signed area.
5. Writing $\frac{d}{dx}\int_a^x f(t)\,dt=f(t)$ with the wrong variable; replace the dummy variable $t$ by $x$.
6. Leaving the sum in limit-of-a-sum questions as $\int f(n)$ instead of identifying the function of $x$ and the interval.
7. Adding limits incorrectly: $\int_0^4=\int_0^3+\int_3^4$ only when the middle point lies between the outer limits.
8. Forgetting that reversing the limits multiplies the integral by $-1$.

## Self-check quiz

1. State the Fundamental Theorem of Calculus for a continuous $f$ on $[a,b]$.
2. Find $\frac{d}{dx}\int_2^x (t^3+t)\,dt$.
3. Evaluate $\int_0^3 x^2\,dx$.
4. Evaluate $\int_1^2 (2x+1)\,dx$.
5. Evaluate $\int_2^1 x^3\,dx$.
6. Given $F(x)=\int_0^x (4t+1)\,dt$, find $F'(x)$ and $F(1)$.
7. Find $\lim_{n\to\infty}\sum_{i=1}^{n}\left(\frac{i}{n}\right)^2\frac{1}{n}$.
8. Evaluate $\int_0^2 (3x^2+4x)\,dx$.

```youtube
id: h5kWi4IiYiE
title: A-Level Maths: H1-01 [Integration: Introducing the Fundamental Theorem of Calculus]
channel: TLMaths
```

## Self-check answers

1. If $F'(x)=f(x)$ and $f$ is continuous on $[a,b]$, then $\int_a^b f(x)\,dx=F(b)-F(a)$. (1 mark)
2. $x^3+x$, by the Fundamental Theorem with the dummy variable replaced by $x$. (1 mark)
3. $\left[\frac{x^3}{3}\right]_0^3=9-0=9$. (1 mark)
4. $\left[x^2+x\right]_1^2=(4+2)-(1+1)=4$. (2 marks)
5. $\left[\frac{x^4}{4}\right]_2^1=\frac{1}{4}-4=-\frac{15}{4}$. (2 marks)
6. $F'(x)=4x+1$, and $F(1)=\left[2t^2+t\right]_0^1=3$. (2 marks)
7. The sum is a right-end sum on $[0,1]$, so the limit is $\int_0^1 x^2\,dx=\frac{1}{3}$. (2 marks)
8. $\left[x^3+2x^2\right]_0^2=8+8=16$. (2 marks)
