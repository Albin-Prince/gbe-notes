**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H4.

## What you need to know

The **inverse hyperbolic functions** $\operatorname{arsinh}x$, $\operatorname{arcosh}x$ and $\operatorname{artanh}x$ (note H3) can each be written using the natural logarithm $\ln$. These **logarithmic forms** turn a hyperbolic question into an ordinary logarithm, so you can give exact answers, solve equations and integrate standard fractions. In this note you learn where each logarithmic form comes from, when it is valid, and how it gives three standard integrals.

**Analogy:** an inverse hyperbolic function is like a locked box with a special key; the logarithmic form is the spare key cut in a shape your calculator already knows. The box is the same, but the logarithm lets you open it with the $\ln$ button and write exact answers.

### 1. Logarithmic form of $\operatorname{arsinh}x$

Start with $y=\operatorname{arsinh}x$, which means $x=\sinh y$.

1. Use the definition: $x=\frac{e^y-e^{-y}}{2}$.
2. Let $u=e^y$. Then $e^{-y}=\frac1u$, so $\frac{u-\frac1u}{2}=x$.
3. Multiply by $2u$: $u^2-2xu-1=0$.
4. Solve the quadratic: $u=x\pm\sqrt{x^2+1}$.
5. Choose the root. $\sqrt{x^2+1}>x$ always, so $x-\sqrt{x^2+1}<0$ and cannot equal $u=e^y>0$. Hence $u=x+\sqrt{x^2+1}$.
6. Take logarithms:

$$\operatorname{arsinh}x=\ln\left(x+\sqrt{x^2+1}\right),\qquad x\in\mathbb{R}.$$

The input $x+\sqrt{x^2+1}$ is always positive, because $\sqrt{x^2+1}>x$ even when $x$ is negative. So the formula works for positive, zero and negative $x$.

### 2. Logarithmic form of $\operatorname{arcosh}x$

Start with $y=\operatorname{arcosh}x$ with $x\ge1$ and $y\ge0$, so $x=\cosh y$.

1. Use the definition: $x=\frac{e^y+e^{-y}}{2}$.
2. Let $u=e^y\ge1$. Then $\frac{u+\frac1u}{2}=x$.
3. Multiply by $2u$: $u^2-2xu+1=0$.
4. Solve: $u=x\pm\sqrt{x^2-1}$.
5. Choose the root. Here $0\le x-\sqrt{x^2-1}\le1$, and $x+\sqrt{x^2-1}\ge1$. Since $u=e^y\ge1$, we take $u=x+\sqrt{x^2-1}$ (the two roots are reciprocals, and the minus root would give $y\le0$).
6. Take logarithms:

$$\operatorname{arcosh}x=\ln\left(x+\sqrt{x^2-1}\right),\qquad x\ge1.$$

At $x=1$ this gives $\ln(1+0)=\ln1=0$, as expected.

### 3. Logarithmic form of $\operatorname{artanh}x$

Start with $y=\operatorname{artanh}x$ with $-1<x<1$, so $x=\tanh y$.

1. Use $\tanh y=\frac{\sinh y}{\cosh y}=\frac{e^y-e^{-y}}{e^y+e^{-y}}$.
2. Multiply top and bottom by $e^y$: $\tanh y=\frac{e^{2y}-1}{e^{2y}+1}$.
3. Write $x=\frac{e^{2y}-1}{e^{2y}+1}$ and multiply by $e^{2y}+1$: $x(e^{2y}+1)=e^{2y}-1$.
4. Collect the $e^{2y}$ terms: $e^{2y}(1-x)=1+x$.
5. Divide: $e^{2y}=\frac{1+x}{1-x}$. This needs $1-x>0$, that is $x<1$, and the left side is positive only if $1+x>0$, that is $x>-1$. Hence $-1<x<1$.
6. Take logarithms and halve:

$$\operatorname{artanh}x=\frac12\ln\frac{1+x}{1-x},\qquad -1<x<1.$$

### 4. Summary table

| Function | Logarithmic form | Valid for |
| --- | --- | --- |
| $\operatorname{arsinh}x$ | $\ln\left(x+\sqrt{x^2+1}\right)$ | all real $x$ |
| $\operatorname{arcosh}x$ | $\ln\left(x+\sqrt{x^2-1}\right)$ | $x\ge1$ |
| $\operatorname{artanh}x$ | $\frac12\ln\frac{1+x}{1-x}$ | $-1<x<1$ |

Quick checks: $\operatorname{arsinh}0=\ln1=0$; $\operatorname{arcosh}1=\ln1=0$; $\operatorname{artanh}0=\frac12\ln1=0$.

### 5. Standard integrals from the logarithmic forms

Differentiating the log form gives the standard integrals. For example, with $a>0$:

1. $\frac{d}{dx}\ln\left(x+\sqrt{x^2+a^2}\right)=\frac{1+\frac{x}{\sqrt{x^2+a^2}}}{x+\sqrt{x^2+a^2}}=\frac{\sqrt{x^2+a^2}+x}{(x+\sqrt{x^2+a^2})\sqrt{x^2+a^2}}=\frac{1}{\sqrt{x^2+a^2}}$.
2. Differentiating $\ln\left(x+\sqrt{x^2-a^2}\right)$ with respect to $x$ in the same way gives $\frac{1}{\sqrt{x^2-a^2}}$ for $x>a$.

So, for $a>0$:

$$\int\frac{dx}{\sqrt{x^2+a^2}}=\operatorname{arsinh}\frac xa+C=\ln\left(x+\sqrt{x^2+a^2}\right)+C,$$

$$\int\frac{dx}{\sqrt{x^2-a^2}}=\operatorname{arcosh}\frac xa+C=\ln\left(x+\sqrt{x^2-a^2}\right)+C\quad(x>a),$$

$$\int\frac{dx}{a^2-x^2}=\frac1a\operatorname{artanh}\frac xa+C\quad(\lvert x\rvert<a).$$

Each result is checked by differentiating the right-hand side. Notice the factor $\frac1a$ in the third result: differentiating $\frac1a\operatorname{artanh}\frac xa$ gives $\frac1a\cdot\frac{\frac1a}{1-\frac{x^2}{a^2}}=\frac1{a^2}\cdot\frac{a^2}{a^2-x^2}=\frac1{a^2-x^2}$, which is the integrand. With the logarithmic form, the third result can also be written $\frac{1}{2a}\ln\frac{a+x}{a-x}+C$.

For $\lvert x\rvert>a$, the related integral $\int\frac{dx}{x^2-a^2}=\frac{1}{2a}\ln\left\lvert\frac{x-a}{x+a}\right\rvert+C$ uses the difference of two logs; this is the partial-fraction form, not $\operatorname{artanh}$.

### 6. Using the forms in equations

1. Rewrite each inverse hyperbolic as its logarithm, or work directly with the definition.
2. If the equation contains $\cosh x=c$ with $c>1$, remember there are two solutions, $x=\pm\operatorname{arcosh}c$; $\operatorname{arcosh}c$ itself gives only the positive one.
3. Solve for $e^x$ or $e^{2x}$ when that is simpler, then take logarithms.
4. Check the answer lies in the domain of every function in the equation.

## Key terms

| Term | Meaning |
| --- | --- |
| Logarithmic form | A way of writing an inverse hyperbolic function using $\ln$ |
| $\operatorname{arsinh}x$ | $\ln\left(x+\sqrt{x^2+1}\right)$; valid for all real $x$ |
| $\operatorname{arcosh}x$ | $\ln\left(x+\sqrt{x^2-1}\right)$; valid for $x\ge1$ |
| $\operatorname{artanh}x$ | $\frac12\ln\frac{1+x}{1-x}$; valid for $-1<x<1$ |
| Natural logarithm $\ln$ | The logarithm to base $e$, the inverse of $e^x$ |
| Exponential definition | $\sinh x=\frac{e^x-e^{-x}}{2}$, $\cosh x=\frac{e^x+e^{-x}}{2}$ |
| Quadratic in $u=e^y$ | The equation obtained when solving $\sinh y=c$ or $\cosh y=c$ |
| Rejected root | The negative (or below $1$) root that does not fit $u=e^y>0$ or $u=e^y\ge1$ |
| Standard integral | A result you may quote: the three forms above |
| $\lvert x\rvert<a$ | The condition $-a<x<a$ for the $\operatorname{artanh}$ integral |
| Partial fractions | Splitting $\frac{1}{x^2-a^2}$ into $\frac{1}{2a}\left(\frac{1}{x-a}-\frac{1}{x+a}\right)$ |
| Exact form | An answer written with logarithms or surds, not rounded |
| Domain check | Testing that a solution satisfies every condition such as $x\ge1$ |
| $a>0$ | The positive constant in the standard integral formulas |

## Worked examples

### Example 1: deriving the logarithmic form (5 marks)

Show that $\operatorname{artanh}x=\frac12\ln\frac{1+x}{1-x}$ for $-1<x<1$.

1. Let $y=\operatorname{artanh}x$, so $x=\tanh y$ and $-1<x<1$ (B1).
2. Use $x=\frac{e^{2y}-1}{e^{2y}+1}$ (M1).
3. Multiply: $x(e^{2y}+1)=e^{2y}-1$, so $e^{2y}(1-x)=1+x$ (M1).
4. Divide: $e^{2y}=\frac{1+x}{1-x}$, which needs $\frac{1+x}{1-x}>0$, that is $-1<x<1$ (A1).
5. Take logarithms and halve: $y=\frac12\ln\frac{1+x}{1-x}$ (A1).

### Example 2: solving an equation (4 marks)

Solve $2\cosh x=5$, giving the answers in exact logarithmic form.

1. $\cosh x=\frac52$ (M1).
2. Since $\cosh$ is even and $\frac52>1$, the two solutions are $x=\pm\operatorname{arcosh}\frac52$ (M1).
3. Logarithmic form: $\operatorname{arcosh}\frac52=\ln\left(\frac52+\sqrt{\frac{25}{4}-1}\right)=\ln\left(\frac52+\frac{\sqrt{21}}{2}\right)=\ln\frac{5+\sqrt{21}}{2}$ (A1).
4. So $x=\pm\ln\frac{5+\sqrt{21}}{2}$ (A1).

### Example 3: a standard integral with a surd (5 marks)

Evaluate $\int_0^1\frac{dx}{\sqrt{x^2+4}}$.

1. This is the $\operatorname{arsinh}$ form with $a=2$ (B1).
2. Antiderivative: $\operatorname{arsinh}\frac x2=\ln\left(x+\sqrt{x^2+4}\right)-\ln2$ (M1).
3. At $x=1$: $\ln\left(1+\sqrt5\right)-\ln2$. At $x=0$: $\ln2-\ln2=0$. Subtract: $\ln\frac{1+\sqrt5}{2}$ (M1, A1).
4. Decimal check: $\frac{1+\sqrt5}{2}\approx1.618$, so the value is $\ln1.618\approx0.481$ (A1). Note $\ln\left(1+\sqrt5\right)-\ln2=\ln\frac{1+\sqrt5}{2}$ by the log law $\ln a-\ln b=\ln\frac ab$.

### Example 4: a standard integral with the artanh form (5 marks)

Evaluate $\int_0^1\frac{dx}{4-x^2}$.

1. This matches $\int\frac{dx}{a^2-x^2}$ with $a=2$ (B1).
2. Antiderivative: $\frac12\operatorname{artanh}\frac x2$ (M1).
3. Limits: $\frac12\operatorname{artanh}\frac12-\frac12\operatorname{artanh}0=\frac12\cdot\frac12\ln\frac{1+\frac12}{1-\frac12}=\frac14\ln3$ (A1, A1).
4. Decimal check: $\ln3\approx1.099$, so the value is $\approx0.275$ (A1).

## Exam technique and mark-scheme wording

- "**Show that** $\operatorname{arsinh}x=\ln\left(x+\sqrt{x^2+1}\right)$": start from $x=\sinh y$, form the quadratic in $u=e^y$, solve both roots, then reject the negative root with a reason. Dropping the rejection loses the final mark.
- "**Give your answer in exact form**": leave logarithms and surds. Writing only $0.481$ for $\ln\frac{1+\sqrt5}{2}$ loses the last mark.
- For an integral with $\sqrt{x^2+a^2}$ say "using the standard result" and quote $\operatorname{arsinh}\frac xa+C$; you do not have to derive it unless the question says "from first principles".
- In the $\operatorname{artanh}$ integral, the factor is $\frac1a$. The common slip is to omit it.
- For "**solve**" an equation with $\cosh$, give both $x=\pm$ values when the equation is even. For $\operatorname{arsinh}$ or $\operatorname{artanh}$, the function is one-to-one, so there is a single value.
- "**Give your answer to 3 significant figures**": show the exact form first, then the rounded value. Round only at the end.
- AO2 reasoning: explaining that the quadratic root is rejected because $e^y>0$ or $e^y\ge1$ is a reasoning mark; write the reason, not just the choice.
- If the question gives $\lvert x\rvert>a$ in an integral of $\frac{1}{x^2-a^2}$, use partial fractions (or the log with absolute value), not $\operatorname{artanh}\frac xa$, which is undefined there.

## Common examiner mistakes

1. **Wrong sign inside the root for $\operatorname{arsinh}$:** it is $\ln\left(x+\sqrt{x^2+1}\right)$ with a plus sign, while $\operatorname{arcosh}$ has $x^2-1$.
2. **Using $\operatorname{arcosh}x=\ln\left(x+\sqrt{x^2-1}\right)$ for $x<1$.** It is only valid for $x\ge1$.
3. **Forgetting the factor $\frac12$ in $\operatorname{artanh}$:** it is $\frac12\ln\frac{1+x}{1-x}$, not $\ln\frac{1+x}{1-x}$.
4. **Dropping the $\frac1a$ in $\int\frac{dx}{a^2-x^2}$.** It is $\frac1a\operatorname{artanh}\frac xa+C$.
5. **Using $\operatorname{artanh}$ when $\lvert x\rvert>a$.** For $x>a>0$, use $\frac{1}{2a}\ln\left\lvert\frac{x-a}{x+a}\right\rvert+C$ or partial fractions.
6. **Giving only the positive solution of $\cosh x=c$.** Both $\pm\operatorname{arcosh}c$ solve it.
7. **Rejecting the wrong root in the quadratic.** For $\operatorname{arsinh}$, reject $x-\sqrt{x^2+1}$ because it is negative; for $\operatorname{arcosh}$, reject $x-\sqrt{x^2-1}$ because it is at most $1$, below the needed $u\ge1$ (except $x=1$, where both roots equal $1$).
8. **Confusing $\ln$ with $\log_{10}$:** all logarithmic forms use the natural logarithm, base $e$; write $\ln$.

## Self-check quiz

1. Write down the logarithmic form of $\operatorname{arsinh}x$ and state its domain.
2. Write down the logarithmic form of $\operatorname{artanh}x$ and state its domain.
3. Solve $\cosh x=3$, giving exact values.
4. Solve $\sinh x=\frac54$, giving $x$ in exact logarithmic form.
5. Find the exact value of $\operatorname{artanh}\frac12$.
6. Find the exact value of $\operatorname{arsinh}\frac34$.
7. Find $\int\frac{dx}{\sqrt{x^2+9}}$.
8. Evaluate $\int_0^{1/2}\frac{dx}{1-x^2}$.

```youtube
id: nmE4PNAok9U
title: A-Level Further Maths H4-01 Hyperbolic Inverse: Logarithmic Form of y=arsinh(x)
channel: TLMaths
```

```youtube
id: p_fj_3-lFuE
title: A-Level Further Maths H4-04 Hyperbolic Inverse: Logarithmic Form of y=artanh(x)
channel: TLMaths
```

## Self-check answers

1. $\operatorname{arsinh}x=\ln\left(x+\sqrt{x^2+1}\right)$, for all real $x$ (B1, B1).
2. $\operatorname{artanh}x=\frac12\ln\frac{1+x}{1-x}$, for $-1<x<1$ (B1, B1).
3. $x=\pm\operatorname{arcosh}3$ (M1) $=\pm\ln\left(3+\sqrt{9-1}\right)=\pm\ln(3+2\sqrt2)$ (A1, B1).
4. Let $u=e^y$: $u-\frac1u=\frac52$ (M1), $2u^2-5u-2=0$ (M1), $u=\frac{5+\sqrt{41}}{4}$ since $u>0$ (A1), so $x=\ln\frac{5+\sqrt{41}}{4}$ (A1).
5. $\frac12\ln\frac{1+\frac12}{1-\frac12}$ (M1) $=\frac12\ln\frac{3/2}{1/2}=\frac12\ln3$ (A1).
6. $\ln\left(\frac34+\sqrt{\frac9{16}+1}\right)$ (M1) $=\ln\left(\frac34+\frac54\right)=\ln2$ (A1).
7. $\operatorname{arsinh}\frac x3+C$ (M1) $=\ln\left(x+\sqrt{x^2+9}\right)+C$ (A1, dropping the constant $-\ln3$ into $C$).
8. $\left[\operatorname{artanh}x\right]_0^{1/2}$ (M1) $=\operatorname{artanh}\frac12-\operatorname{artanh}0$ (M1) $=\frac12\ln3$ (A1).
