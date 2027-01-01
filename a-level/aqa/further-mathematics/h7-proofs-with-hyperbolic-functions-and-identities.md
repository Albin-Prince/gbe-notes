**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H7.

## What you need to know

**Analogy:** A proof with hyperbolic functions is like sorting a pile of mixed coins. You have only two coins, $e^x$ and $e^{-x}$, and every hyperbolic function is a sum or difference of a few of them. Converting to those two coins and tidying up always gives the answer. The other route, using the identities you already know, is shorter when the expression is built from $\sinh$ and $\cosh$ products.

This note teaches how to prove identities, equations and calculus results involving hyperbolic functions, and how the specification links H7 to calculus, arc length and surface area.

### 1. Three proof strategies

**Strategy A: use the definitions.** Replace $\sinh x$, $\cosh x$, $\tanh x$ by their $e^x$, $e^{-x}$ forms, simplify, and rewrite the result in hyperbolic form. Every identity can be proved this way. Example: $\operatorname{sech}^2x+\tanh^2x=1$ follows from $\cosh^2x-\sinh^2x=1$ by dividing by $\cosh^2x$.

**Strategy B: start from a known identity.** Useful identities: $\cosh^2x-\sinh^2x=1$, the addition formulae, the double-angle formulae and $\cosh x\pm\sinh x=e^{\pm x}$. Work on one side until it matches the other. Mark schemes accept this provided each step is justified.

**Strategy C: use induction or calculus.** For a result about $n$ (for example $(\cosh x-\sinh x)^n=\cosh nx-\sinh nx$) use proof by induction with the addition identities. For a derivative or integral result, differentiate both sides (or the log form) and compare with the integrand.

### 2. The key rewriting facts

For all real $x$ and $y$:

$$\sinh(x+y)=\sinh x\cosh y+\cosh x\sinh y,\qquad \cosh(x+y)=\cosh x\cosh y+\sinh x\sinh y,$$

$$\cosh^2x-\sinh^2x=1,\qquad \cosh x+\sinh x=e^x,\qquad \cosh x-\sinh x=e^{-x},$$

$$\cosh 2x=\cosh^2x+\sinh^2x=2\cosh^2x-1=1+2\sinh^2x,\qquad \sinh 2x=2\sinh x\cosh x.$$

Two consequences used often in proofs:

- $(\cosh x+\sinh x)(\cosh x-\sinh x)=\cosh^2x-\sinh^2x=1$, so the two factors are reciprocals.
- $(\cosh x+\sinh x)^n=(e^x)^n=e^{nx}=\cosh nx+\sinh nx$ for every positive integer $n$, and with minus signs $(\cosh x-\sinh x)^n=\cosh nx-\sinh nx$.

### 3. Structure of a written proof

1. State the expression you are proving and say which side you start from.
2. Quote the identity you use at each step, for example "using $\cosh 2x=\cosh^2x+\sinh^2x$".
3. Do the algebra, showing the intermediate line.
4. End with the phrase "as required" or QED after reaching the target expression.
5. If the proof restricts the variable (for example dividing by $\sinh x$), state the condition $x\ne0$.

### 4. Proofs of calculus results

The two logarithmic forms follow from solving $y=\sinh x$ and $y=\cosh x$ as quadratics in $e^x$:

$$\operatorname{arsinh}x=\ln\left(x+\sqrt{x^2+1}\right)\ (x\in\mathbb{R}),\qquad \operatorname{arcosh}x=\ln\left(x+\sqrt{x^2-1}\right)\ (x\ge1).$$

Differentiating $\operatorname{arcosh}x$: let $y=\operatorname{arcosh}x$, so $\cosh y=x$. Differentiating implicitly, $\sinh y\dfrac{dy}{dx}=1$. Since $y\ge0$, $\sinh y=\sqrt{\cosh^2y-1}=\sqrt{x^2-1}$, so

$$\frac{d}{dx}\operatorname{arcosh}x=\frac{1}{\sqrt{x^2-1}}\quad(x>1).$$

The same implicit method gives $\dfrac{d}{dx}\operatorname{arsinh}x=\dfrac{1}{\sqrt{x^2+1}}$ and $\dfrac{d}{dx}\operatorname{artanh}x=\dfrac{1}{1-x^2}$ for $\lvert x\rvert<1$.

### 5. Link to arc length and surface of revolution

The arc length of $y=f(x)$ from $x=a$ to $x=b$ is

$$s=\int_a^b\sqrt{1+\left(\frac{dy}{dx}\right)^2}\,dx.$$

For $y=\cosh x$, $\dfrac{dy}{dx}=\sinh x$ and $1+\sinh^2x=\cosh^2x$, so the root is $\cosh x$ and $s=\int_a^b\cosh x\,dx=\sinh b-\sinh a$. This is why the curve is called the catenary: it is the shape of a hanging chain, and its arc length has the same simple form.

## Key terms

| Term | Meaning |
| --- | --- |
| Identity | An equation true for every value of the variable in its domain |
| Proof by induction | Base case, then assume true for $n=k$ and deduce it for $n=k+1$ |
| Implicit differentiation | Differentiating an equation linking $x$ and $y$ without making $y$ the subject |
| Catenary | The curve $y=\cosh x$ (up to scale), the shape of a hanging chain |
| Arc length | Length of a curve, $s=\int\sqrt{1+(dy/dx)^2}\,dx$ |
| Hyperbolic addition formula | Formula for $\sinh(x+y)$ or $\cosh(x+y)$ |
| Reciprocal relation | $\cosh x-\sinh x=1/(\cosh x+\sinh x)$ |
| Cosh and sinh of $x$ | $\cosh x=\frac12(e^x+e^{-x})$, $\sinh x=\frac12(e^x-e^{-x})$ |
| Domain restriction | A condition required for a step to be valid, e.g. $x>1$ for $\operatorname{arcosh}x$ |
| As required | The closing phrase that marks the end of a "show that" or proof |
| Reciprocal candidate | A value substituted back to check a root; useful when a question says "show that $x=...$ is a solution" |
| Base case | The smallest value of $n$ checked directly in an induction |

## Worked examples

### Example 1: triple-angle identity (5 marks)

Prove that $\sinh 3x=3\sinh x+4\sinh^3x$.

1. Write $3x=2x+x$ and use the addition formula: $\sinh 3x=\sinh 2x\cosh x+\cosh 2x\sinh x$ (M1).
2. Use $\sinh 2x=2\sinh x\cosh x$ and $\cosh 2x=1+2\sinh^2x$: $\sinh 3x=2\sinh x\cosh^2x+(1+2\sinh^2x)\sinh x$ (M1).
3. Replace $\cosh^2x=1+\sinh^2x$: $\sinh 3x=2\sinh x(1+\sinh^2x)+\sinh x+2\sinh^3x$ (M1).
4. Expand: $=2\sinh x+2\sinh^3x+\sinh x+2\sinh^3x$ (A1).
5. $=3\sinh x+4\sinh^3x$, as required (A1).

### Example 2: proof of the logarithmic form (4 marks)

Prove that $\operatorname{arcosh}x=\ln\left(x+\sqrt{x^2-1}\right)$ for $x\ge1$.

1. Let $y=\operatorname{arcosh}x$, so $\cosh y=x$ with $y\ge0$ (M1).
2. Write $\frac12(e^y+e^{-y})=x$ and multiply by $2e^y$: $e^{2y}-2xe^y+1=0$ (M1).
3. Quadratic formula: $e^y=x\pm\sqrt{x^2-1}$. Since $y\ge0$, $e^y\ge1$, so the plus sign is needed when $x\ge1$ and the minus sign would give a value $\le1$ (A1).
4. Taking logarithms: $y=\ln\left(x+\sqrt{x^2-1}\right)$, as required. (At $x=1$ both signs give $e^y=1$, which agrees with $y=0$.) (A1)

### Example 3: induction with hyperbolic functions (6 marks)

Prove by induction that $(\cosh x-\sinh x)^n=\cosh nx-\sinh nx$ for every positive integer $n$.

1. Base case $n=1$: $(\cosh x-\sinh x)^1=\cosh x-\sinh x$, true (B1).
2. Assume the result for $n=k$: $(\cosh x-\sinh x)^k=\cosh kx-\sinh kx$ (M1).
3. For $n=k+1$: $(\cosh x-\sinh x)^{k+1}=(\cosh kx-\sinh kx)(\cosh x-\sinh x)$ (M1).
4. Expand: $\cosh kx\cosh x-\cosh kx\sinh x-\sinh kx\cosh x+\sinh kx\sinh x$ (M1).
5. Group as $(\cosh kx\cosh x+\sinh kx\sinh x)-(\sinh kx\cosh x+\cosh kx\sinh x)=\cosh(k+1)x-\sinh(k+1)x$ (A1).
6. This is the result for $n=k+1$, so by induction it holds for all positive integers $n$ (A1). Alternatively $(\cosh x-\sinh x)^n=(e^{-x})^n=e^{-nx}$ in one line.

### Example 4: arc length (4 marks)

Show that the arc length of $y=\cosh x$ from $x=0$ to $x=1$ is $\sinh 1$.

1. $\dfrac{dy}{dx}=\sinh x$, so $1+\left(\dfrac{dy}{dx}\right)^2=1+\sinh^2x=\cosh^2x$ (M1).
2. The arc length is $\int_0^1\sqrt{\cosh^2x}\,dx=\int_0^1\cosh x\,dx$, taking the positive root because $\cosh x>0$ (M1).
3. $=\left[\sinh x\right]_0^1=\sinh 1-\sinh 0$ (A1).
4. $=\sinh 1=\dfrac{e-e^{-1}}2$, as required (A1).

## Exam technique and mark-scheme wording

- "Prove that" and "show that" questions need every step. Write the identity you use at each step; unexplained algebra loses the method mark.
- Do not start from the statement and do the same thing to both sides unless you say "which is equivalent to". The accepted form starts from one side, for example the left-hand side, and ends at the right-hand side.
- For induction, write the three parts explicitly: base case, assumption "assume true for $n=k$", and the step to $n=k+1$ with the target written out.
- "Hence show that" means the result from the previous part must be used; a method that ignores it may lose the method mark.
- When a proof divides by a hyperbolic function, note the restriction. Division by $\sinh x$ needs $x\ne0$; $\operatorname{arcosh}x$ needs $x\ge1$.
- Exact values: leave $\sinh 1$ or $\ln(1+\sqrt2)$, not a decimal, unless the question asks for a decimal.
- For AO2 marks, a short concluding sentence such as "so the arc length is $\sinh 1$" earns credit for communication.

## Common examiner mistakes

1. **Doing the same operation to both sides and calling it a proof.** Start from one side and reach the other; otherwise the argument is circular.
2. **Using $\sinh^2x+\cosh^2x=1$.** The identity is $\cosh^2x-\sinh^2x=1$; a plus sign is only correct in $\cosh 2x=\cosh^2x+\sinh^2x$.
3. **Forgetting the range condition when choosing a sign.** When solving for $e^y$ after taking logarithms, $y\ge0$ for $\operatorname{arcosh}$ fixes the sign of the root.
4. **Writing the induction base case as $n=0$** for a statement about positive integers $n$. Use $n=1$ unless the statement includes $n=0$.
5. **Dropping the absolute value in $\int\tanh x\,dx$.** It is $\ln\cosh x+C$ (cosh is positive), but $\int\coth x\,dx=\ln\lvert\sinh x\rvert+C$ needs the modulus.
6. **Forgetting the chain rule when differentiating inverse hyperbolic functions.** $\frac{d}{dx}\operatorname{arsinh}\frac{x}{a}=\frac{1}{\sqrt{x^2+a^2}}$, not $\frac{1}{\sqrt{x^2+a^2}}$ divided by anything else — check by differentiating.
7. **Using $\cosh x$ where the question is in radians only.** Hyperbolic functions need no angle measure, but when a proof also uses trigonometric functions, keep the variable in radians.
8. **Missing the positive root.** $\sqrt{\cosh^2x}=\lvert\cosh x\rvert=\cosh x$, since $\cosh x>0$; state this instead of assuming it.

## Self-check quiz

1. Prove that $\cosh^2x-\sinh^2x=1$ from the definitions.
2. Prove that $\tanh(x+y)=\frac{\tanh x+\tanh y}{1+\tanh x\tanh y}$.
3. Prove that $\cosh 3x=4\cosh^3x-3\cosh x$.
4. Prove by induction that $(\cosh x+\sinh x)^n=\cosh nx+\sinh nx$.
5. Prove that $\dfrac{d}{dx}\operatorname{arsinh}x=\dfrac{1}{\sqrt{x^2+1}}$.
6. Show that the arc length of $y=\cosh x$ from $x=0$ to $x=2$ is $\sinh 2$.
7. Show that $\int_0^a\sqrt{x^2+a^2}\,dx=\frac12\left(a^2\ln(1+\sqrt2)+a^2\sqrt2\right)$ using $x=a\sinh u$.
8. Prove that $\sinh^2x\cosh^2x=\frac14\sinh^2 2x$.

```youtube
id: e11jwlo4syM
title: AQA A-Level Further Maths H7-01 Hyperbolic Identities: Proof Example 1
channel: TLMaths
```

```youtube
id: wSFWCsCAvmc
title: AQA A-Level Further Maths H7-02 Hyperbolic Identities: Proof Example 2
channel: TLMaths
```

## Self-check answers

1. $\cosh^2x-\sinh^2x=\frac14\left[(e^x+e^{-x})^2-(e^x-e^{-x})^2\right]=\frac14(4e^xe^{-x})=1$, as required. (3 marks)
2. Divide both sides of the $\sinh(x+y)$ and $\cosh(x+y)$ formulae: $\tanh(x+y)=\frac{\sinh x\cosh y+\cosh x\sinh y}{\cosh x\cosh y+\sinh x\sinh y}$. Divide top and bottom by $\cosh x\cosh y$: $\frac{\tanh x+\tanh y}{1+\tanh x\tanh y}$. (M1, M1, A1)
3. $\cosh 3x=\cosh(2x+x)=\cosh 2x\cosh x+\sinh 2x\sinh x=(2\cosh^2x-1)\cosh x+2\sinh^2x\cosh x$ (M1). Replace $\sinh^2x=\cosh^2x-1$: $2\cosh^3x-\cosh x+2\cosh^3x-2\cosh x=4\cosh^3x-3\cosh x$ (M1, A1, A1).
4. Base case $n=1$ is $\cosh x+\sinh x$ (B1). Assume for $n=k$ (M1). Then $(\cosh x+\sinh x)^{k+1}=(\cosh kx+\sinh kx)(\cosh x+\sinh x)=\cosh(k+1)x+\sinh(k+1)x$ after expanding with the addition formulae (M1, A1, A1). Also equal to $e^{(k+1)x}$.
5. Let $y=\operatorname{arsinh}x$, so $\sinh y=x$. Differentiate implicitly: $\cosh y\frac{dy}{dx}=1$ (M1). Since $\cosh y=\sqrt{1+\sinh^2y}=\sqrt{1+x^2}$ and $\cosh y>0$, $\frac{dy}{dx}=\frac{1}{\sqrt{1+x^2}}$ (A1, A1).
6. $\sqrt{1+\sinh^2x}=\cosh x$, so $s=\int_0^2\cosh x\,dx=\sinh 2-\sinh 0=\sinh 2$, as required. (M1, A1, A1)
7. $x=a\sinh u$, $dx=a\cosh u\,du$, root $=a\cosh u$; limits $u=0$ to $\operatorname{arsinh}1=\ln(1+\sqrt2)$ (M1). Integral becomes $a^2\int\cosh^2u\,du=a^2\left[\frac u2+\frac{\sinh 2u}{4}\right]_0^{\operatorname{arsinh}1}$ (M1). At the top, $\sinh u=1$, $\cosh u=\sqrt2$, so $\sinh 2u=2\sqrt2$ (M1). Value $=a^2\left(\frac12\ln(1+\sqrt2)+\frac{\sqrt2}{2}\right)$, as required (A1, A1).
8. $\sinh x\cosh x=\frac12\sinh 2x$ from the double-angle identity (M1). Squaring both sides gives $\sinh^2x\cosh^2x=\frac14\sinh^2 2x$, as required (A1). Check at $x=1$: $\sinh 1\cosh 1\approx1.1752\times1.5431\approx1.8134$, so the left side is $\approx3.289$ and the right side is $\frac14\sinh^2 2\approx\frac14(3.6269)^2\approx3.289$ (A1).
