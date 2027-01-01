**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, H5.

## What you need to know

**Analogy:** A hyperbolic substitution is a change of clothes. The integral $\int\frac{dx}{\sqrt{x^2+a^2}}$ looks hard in $x$-clothes, but once you dress $x$ as $a\sinh u$ the square root simplifies to $a\cosh u$ and the integral becomes easy. Afterwards you change back into $x$.

This note does three jobs. It derives the logarithmic forms of the inverse hyperbolic functions, states the three standard integrals that follow from them, and shows how to use a hyperbolic substitution when a quadratic surd or a $a^2-x^2$ denominator appears.

### 1. Where the logarithmic forms come from

Start with $y=\sinh x=\dfrac{e^x-e^{-x}}{2}$. Multiply by $2e^x$:

$$2y e^x = e^{2x}-1 \quad\Rightarrow\quad (e^x)^2-2y e^x-1=0.$$

This is a quadratic in $e^x$. The quadratic formula gives

$$e^x=\frac{2y\pm\sqrt{4y^2+4}}{2}=y\pm\sqrt{y^2+1}.$$

Because $\sqrt{y^2+1}>y$ when $y<0$ and $e^x>0$ always, the minus sign is impossible. So $e^x=y+\sqrt{y^2+1}$ and

$$\operatorname{arsinh}x=\ln\left(x+\sqrt{x^2+1}\right)\quad\text{for all real }x.$$

Repeat the same steps for $y=\cosh x$ (with $x\ge0$): $(e^x)^2-2y e^x+1=0$, so $e^x=y\pm\sqrt{y^2-1}$. Since $\cosh$ is defined on $[1,\infty)$ and $e^x\ge1$, the plus sign gives the value $\ge1$. Hence

$$\operatorname{arcosh}x=\ln\left(x+\sqrt{x^2-1}\right)\quad\text{for }x\ge1.$$

For $y=\tanh x=\dfrac{e^x-e^{-x}}{e^x+e^{-x}}$, multiply out: $y(e^x+e^{-x})=e^x-e^{-x}$, so $e^{2x}(1-y)=1+y$ and

$$\operatorname{artanh}x=\tfrac12\ln\frac{1+x}{1-x}\quad\text{for }|x|<1.$$

The domain $|x|<1$ matters: $\frac{1+x}{1-x}$ must be positive, and $\tanh x$ never reaches $\pm1$.

### 2. The standard integrals

Each inverse hyperbolic function has a derivative. Differentiating the inverse (or the log form) gives the three standard integrals:

$$\int\frac{dx}{\sqrt{x^2+a^2}}=\operatorname{arsinh}\frac{x}{a}+C=\ln\left(x+\sqrt{x^2+a^2}\right)+C,$$

$$\int\frac{dx}{\sqrt{x^2-a^2}}=\operatorname{arcosh}\frac{x}{a}+C=\ln\left(x+\sqrt{x^2-a^2}\right)+C\quad(x>a),$$

$$\int\frac{dx}{a^2-x^2}=\frac1a\operatorname{artanh}\frac{x}{a}+C=\frac{1}{2a}\ln\frac{a+x}{a-x}+C\quad(|x|<a).$$

Symbols: $a>0$ is a constant, $x$ is the variable, $C$ is the constant of integration. The second result needs $x>a$ (so the square root is real and positive); the third needs $|x|<a$ (so the log argument is positive). The third integral can also be done by partial fractions, $\frac{1}{a^2-x^2}=\frac{1}{2a}\left(\frac{1}{a+x}+\frac{1}{a-x}\right)$, which gives the same log answer.

Check the first result by differentiation: if $y=\ln\left(x+\sqrt{x^2+a^2}\right)$ then by the chain rule

$$\frac{dy}{dx}=\frac{1}{x+\sqrt{x^2+a^2}}\left(1+\frac{x}{\sqrt{x^2+a^2}}\right)=\frac{1}{\sqrt{x^2+a^2}}.$$

### 3. Hyperbolic substitutions

When the integral contains $\sqrt{x^2+a^2}$, $\sqrt{x^2-a^2}$ or $a^2-x^2$ in a more complicated way, substitute so that the identity $\cosh^2u-\sinh^2u=1$ simplifies the root.

| Root in the integral | Substitution | Root becomes | $dx$ |
| --- | --- | --- | --- |
| $\sqrt{x^2+a^2}$ | $x=a\sinh u$ | $a\cosh u$ | $a\cosh u\,du$ |
| $\sqrt{x^2-a^2}$ | $x=a\cosh u$ | $a\sinh u$ | $a\sinh u\,du$ |
| $\sqrt{a^2-x^2}$ | $x=a\tanh u$ | $a\operatorname{sech}u$ | $a\operatorname{sech}^2u\,du$ |

Why the first row works: $x^2+a^2=a^2\sinh^2u+a^2=a^2(\sinh^2u+1)=a^2\cosh^2u$, so the root is $a\cosh u$ (positive). The second row uses $\cosh^2u-1=\sinh^2u$.

### 4. Method for a hyperbolic substitution

1. Choose the substitution that matches the root (table above).
2. Differentiate it to get $dx$ in terms of $du$.
3. Replace every $x$ and $dx$, and simplify the root with $\cosh^2u-\sinh^2u=1$.
4. If the integral is definite, change the limits: when $x=x_1$, $u=\operatorname{arsinh}(x_1/a)$ and so on. Never mix $x$-limits with $u$ expressions.
5. Integrate in $u$ using standard hyperbolic results, for example $\int\cosh u\,du=\sinh u+C$ and $\int\operatorname{sech}^2u\,du=\tanh u+C$.
6. For an indefinite integral, change back to $x$ using the inverse function, or use $\sqrt{x^2+a^2}=a\cosh u$ to write $\sinh u=\frac{\sqrt{x^2+a^2}}{a}$.

### 5. Choosing between the log form and a substitution

If the integrand is exactly one of the three standard forms, quote the standard result. If it is a product or power such as $x^2\sqrt{x^2+a^2}$ or $\sqrt{x^2-a^2}/x$, use the substitution. If the quadratic is not in standard form, complete the square first: $x^2+4x+13=(x+2)^2+9$ and then substitute $u=x+2$.

## Key terms

| Term | Meaning |
| --- | --- |
| Inverse hyperbolic function | The function that undoes a hyperbolic function, e.g. $\operatorname{arsinh}$ undoes $\sinh$ |
| $\operatorname{arsinh}x$ | $\ln\left(x+\sqrt{x^2+1}\right)$, defined for all real $x$ |
| $\operatorname{arcosh}x$ | $\ln\left(x+\sqrt{x^2-1}\right)$, defined for $x\ge1$, taking values $\ge0$ |
| $\operatorname{artanh}x$ | $\frac12\ln\frac{1+x}{1-x}$, defined for $\lvert x\rvert<1$ |
| Standard integral | A result you may quote directly in an exam |
| Hyperbolic substitution | Replacing $x$ by $a\sinh u$, $a\cosh u$ or $a\tanh u$ to simplify a root |
| Quadratic surd | An expression of the form $\sqrt{x^2\pm a^2}$ |
| Constant of integration | The $+C$ added to every indefinite integral |
| Completing the square | Rewriting $x^2+bx+c$ as $(x+p)^2+q$ to expose $a$ |
| Limits of integration | The values of the variable at the ends of a definite integral |
| Domain | The set of inputs for which a function is defined |
| Natural logarithm | $\ln x$, the inverse of $e^x$ |

## Worked examples

### Example 1: a standard integral with a coefficient (3 marks)

Evaluate $\displaystyle\int_0^2\frac{dx}{\sqrt{x^2+4}}$.

1. Here $a^2=4$, so $a=2$ (M1). The integrand is the standard form $\frac{1}{\sqrt{x^2+a^2}}$ with $a=2$.
2. So the integral is $\left[\operatorname{arsinh}\frac{x}{2}\right]_0^2$ (A1).
3. At $x=2$: $\operatorname{arsinh}1=\ln(1+\sqrt2)$. At $x=0$: $\operatorname{arsinh}0=\ln 1=0$. So the value is $\ln(1+\sqrt2)$ (A1).

### Example 2: completing the square first (5 marks)

Find $\displaystyle\int\frac{dx}{\sqrt{x^2+4x+5}}$.

1. Complete the square: $x^2+4x+5=(x+2)^2+1$ (M1).
2. Substitute $u=x+2$, $du=dx$: the integral is $\int\frac{du}{\sqrt{u^2+1}}$ (M1).
3. This is the standard form with $a=1$: $\operatorname{arsinh}u+C$ (M1).
4. So the answer is $\operatorname{arsinh}(x+2)+C=\ln\left(x+2+\sqrt{(x+2)^2+1}\right)+C$ (A1), valid for all real $x$ (A1).

### Example 3: hyperbolic substitution (6 marks)

Use $x=2\sinh u$ to evaluate $\displaystyle\int_0^{2\sqrt3}\sqrt{x^2+4}\,dx$.

1. $dx=2\cosh u\,du$ and $\sqrt{x^2+4}=\sqrt{4\sinh^2u+4}=2\cosh u$ (M1).
2. Limits: $x=0$ gives $\sinh u=0$, $u=0$; $x=2\sqrt3$ gives $\sinh u=\sqrt3$, so $u=\operatorname{arsinh}\sqrt3=\ln(\sqrt3+2)$ (M1).
3. The integral becomes $\int_0^{\operatorname{arsinh}\sqrt3}(2\cosh u)(2\cosh u)\,du=4\int_0^{\operatorname{arsinh}\sqrt3}\cosh^2u\,du$ (M1).
4. Use $\cosh^2u=\frac12(\cosh 2u+1)$: the integral is $2\left[\frac12\sinh 2u+u\right]_0^{\operatorname{arsinh}\sqrt3}=\left[\sinh 2u+2u\right]_0^{\operatorname{arsinh}\sqrt3}$ (M1).
5. At $u_1=\operatorname{arsinh}\sqrt3$: $\sinh u_1=\sqrt3$, $\cosh u_1=2$, so $\sinh 2u_1=2\sinh u_1\cosh u_1=4\sqrt3$. Hence the value is $4\sqrt3+2\ln(2+\sqrt3)$ (A1).
6. Check the size: $4\sqrt3\approx6.93$ and $2\ln(3.732)\approx2.63$, total $\approx9.56$, which is plausible for area under a curve between $2$ and $3.46$ over width $3.46$ (A1).

### Example 4: the $\operatorname{artanh}$ form (3 marks)

Find $\displaystyle\int_0^1\frac{dx}{9-x^2}$.

1. Standard form with $a=3$: $\frac13\operatorname{artanh}\frac x3+C$ (M1).
2. Evaluate from $0$ to $1$: $\frac13\left[\operatorname{artanh}\frac13-\operatorname{artanh}0\right]$ (A1).
3. $\operatorname{artanh}\frac13=\frac12\ln\frac{1+1/3}{1-1/3}=\frac12\ln 2$. So the value is $\frac16\ln 2$ (A1).

## Exam technique and mark-scheme wording

- Quote the standard integral in one line; the method mark is for matching it to the correct form with the correct $a$ (including any factor $1/a$).
- When you use a substitution, explicitly write $dx=\dots\,du$ and show the new limits. Mark schemes give a method mark for the substitution and a separate one for changing limits in a definite integral.
- "Evaluate" means give an exact value or a value to the accuracy asked for. Leave answers as exact logs or inverse hyperbolic values when the question does not ask for a decimal, e.g. $\ln(1+\sqrt2)$, not $0.881$.
- If the mark scheme names $\operatorname{arsinh}$, $\operatorname{arcosh}$ or $\operatorname{artanh}$, you may give either that form or its log form; but be consistent and state the domain if it is restricted.
- "Show that" integrals: work forwards from the substitution and show the algebra that changes the root, because that step carries the marks.
- For AO2/AO3 questions (a model or an area), state what the integral represents and give a sentence of interpretation with units where they exist.

## Common examiner mistakes

1. **Missing the factor $\frac1a$.** $\int\frac{dx}{a^2-x^2}$ is $\frac1a\operatorname{artanh}\frac xa$, not $\operatorname{artanh}\frac xa$. Check by differentiating.
2. **Using $\arctan$ instead of $\operatorname{artanh}$.** $\int\frac{dx}{a^2+x^2}=\frac1a\arctan\frac xa$ has $a^2+x^2$; $\int\frac{dx}{a^2-x^2}=\frac1a\operatorname{artanh}\frac xa$ has a minus. Look at the sign.
3. **Forgetting to change limits.** If you substitute $x=2\sinh u$, the limits must become $u$-values, and the answer is already in $x$ at the end.
4. **Wrong sign in the $\operatorname{arcosh}$ log form.** It is $\ln\left(x+\sqrt{x^2-a^2}\right)$ for $x\ge a$; the expression under the root is $x^2-a^2$, not $x^2+a^2$.
5. **Writing $\operatorname{artanh}$ for $\lvert x\rvert>a$.** $\operatorname{artanh}(x/a)$ is only real for $\lvert x\rvert<a$; outside that range $\int\frac{dx}{a^2-x^2}$ must be done as $\frac{1}{2a}\ln\left\lvert\frac{a+x}{a-x}\right\rvert$.
6. **Forgetting $+C$** in an indefinite integral, or dropping $du$ and mixing $x$ and $u$ in the same expression.
7. **Not simplifying the root.** After $x=a\sinh u$, write $\sqrt{x^2+a^2}=a\cosh u$ before integrating; leaving it unsimplified loses the method mark.
8. **Quoting the log form without its domain.** State $x\ge a$ for $\operatorname{arcosh}$ and $\lvert x\rvert<a$ for $\operatorname{artanh}$ when the question asks about validity.

## Self-check quiz

1. State the log form of $\operatorname{arsinh}x$ and its domain.
2. Evaluate $\int_0^3\frac{dx}{\sqrt{x^2+9}}$, giving an exact value.
3. Find $\int\frac{dx}{\sqrt{x^2-16}}$ for $x>4$.
4. Find $\int\frac{dx}{25-x^2}$.
5. Evaluate $\int_0^{\ln 2}\frac{dx}{4-x^2}$.
6. Use $x=3\sinh u$ to find $\int\sqrt{x^2+9}\,dx$ as a function of $x$.
7. Complete the square and evaluate $\int\frac{dx}{\sqrt{x^2-6x+8}}$ for $x>4$.
8. Differentiate $\operatorname{arcosh}\frac x3$ and use the result to state $\int\frac{dx}{\sqrt{x^2-9}}$.

```youtube
id: C5yCrJwmMsY
title: A-Level Further Maths H5-01 Hyperbolic Integration: Differentiating y=arsinh(x/a) & y=arcosh(x/a)
channel: TLMaths
```

```youtube
id: gEZFtgLjfiQ
title: A-Level Further Maths H5-04 Hyperbolic Integration: Definite Integral Examples
channel: TLMaths
```

## Self-check answers

1. $\operatorname{arsinh}x=\ln\left(x+\sqrt{x^2+1}\right)$, defined for all real $x$. (2 marks)
2. $a=3$: $\left[\operatorname{arsinh}\frac x3\right]_0^3=\operatorname{arsinh}1-\operatorname{arsinh}0=\ln(1+\sqrt2)$. (M1, A1)
3. $a=4$: $\operatorname{arcosh}\frac x4+C=\ln\left(x+\sqrt{x^2-16}\right)+C$ for $x>4$. (M1, A1)
4. $a=5$: $\frac15\operatorname{artanh}\frac x5+C$ for $\lvert x\rvert<5$. (M1, A1)
5. Put $a=2$ and use $\frac{1}{4-x^2}=\frac14\left(\frac{1}{2+x}+\frac{1}{2-x}\right)$, so the integral is $\frac14\left[\ln\frac{2+x}{2-x}\right]_0^{\ln2}=\frac14\ln\frac{2+\ln2}{2-\ln2}$ (M1, A1). Since $\frac{2+\ln2}{2-\ln2}\approx2.0607$, the value is $\approx\frac14(0.7232)\approx0.181$ (A1). This avoids writing $\operatorname{artanh}(\ln2)$, which is awkward because $\ln2$ is not a simple argument.
6. $dx=3\cosh u\,du$, root $=3\cosh u$: $\int 9\cosh^2u\,du=\frac92\left(u+\sinh u\cosh u\right)+C$. With $\sinh u=\frac x3$ and $\cosh u=\frac{\sqrt{x^2+9}}{3}$: $\frac92\operatorname{arsinh}\frac x3+\frac12x\sqrt{x^2+9}+C$. (M1, M1, A1, A1)
7. $x^2-6x+8=(x-3)^2-1$; with $u=x-3$, integral is $\operatorname{arcosh}(x-3)+C=\ln\left(x-3+\sqrt{x^2-6x+8}\right)+C$ for $x>4$. (M1, M1, A1, A1)
8. $\frac{d}{dx}\operatorname{arcosh}\frac x3=\frac{1/3}{\sqrt{(x/3)^2-1}}=\frac{1}{\sqrt{x^2-9}}$ for $x>3$, so $\int\frac{dx}{\sqrt{x^2-9}}=\operatorname{arcosh}\frac x3+C=\ln\left(x+\sqrt{x^2-9}\right)+C$. (M1, A1, A1)
