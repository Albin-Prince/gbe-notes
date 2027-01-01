**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E4.

## What you need to know

**Analogy:** one large bill is easier to pay if it is split into a few small items. Partial fractions split one complicated algebraic fraction into simple pieces that can each be integrated with a standard rule.

A **rational function** is a fraction $\frac{P(x)}{Q(x)}$ where $P$ and $Q$ are polynomials. Many rational functions cannot be integrated directly, but once written as a sum of simpler fractions each piece matches a standard integral (a logarithm or an inverse tangent).

### 1. Partial fractions from zero

A fraction is **proper** when the degree of the numerator is less than the degree of the denominator, for example $\frac{3x+1}{(x-1)(x^2+4)}$. It is **improper** when the degree of the numerator is greater than or equal to the degree of the denominator, for example $\frac{x^2+1}{x+1}$.

For a proper fraction, factorise the denominator completely and write one partial fraction for each factor:

| Factor in the denominator | Partial fraction to include |
| --- | --- |
| A distinct linear factor $(x-a)$ | $\dfrac{A}{x-a}$ |
| A repeated linear factor $(x-a)^2$ | $\dfrac{A}{x-a}+\dfrac{B}{(x-a)^2}$ |
| An irreducible quadratic $(x^2+q)$ or $(ax^2+bx+c)$ | $\dfrac{Bx+C}{ax^2+bx+c}$ |

An **irreducible quadratic** has no real linear factors: its discriminant $b^2-4ac$ is negative, for example $x^2+4$ or $x^2+2x+5$. Its numerator in the partial fraction must be **linear** ($Bx+C$), not just a constant.

If the fraction is **improper**, divide first with polynomial long division, then apply partial fractions to the remainder.

### 2. Method (numbered steps)

1. Factorise the denominator completely over the reals.
2. Check the degrees. If improper, do long division; write $f(x)=\text{quotient}+\frac{\text{remainder}}{Q(x)}$.
3. Write the correct partial-fraction form with unknown constants $A$, $B$, $C$, \ldots.
4. Multiply both sides by the denominator to get a polynomial identity.
5. Find the constants: substitute convenient values of $x$ (the roots of the linear factors) and/or equate coefficients of $x^2$, $x$ and the constant term.
6. Check by substituting one extra value of $x$ into the identity.
7. Integrate each piece.

### 3. Standard integrals you need

- $\int \dfrac{1}{x-a}\,dx=\ln\lvert x-a\rvert+C$
- $\int \dfrac{f'(x)}{f(x)}\,dx=\ln\lvert f(x)\rvert+C$
- $\int \dfrac{1}{x^2+a^2}\,dx=\dfrac{1}{a}\arctan\dfrac{x}{a}+C$
- $\int \dfrac{dx}{\sqrt{a^2-x^2}}=\arcsin\dfrac{x}{a}+C$

### 4. Integrating a quadratic-factor term

To integrate $\dfrac{Bx+C}{ax^2+bx+c}$:

1. If the quadratic has an $x$-term, complete the square: $ax^2+bx+c=a(x+p)^2+q$.
2. If the numerator is a multiple of the derivative $2ax+b$, integrate to a logarithm.
3. Otherwise split the numerator into the derivative part plus a constant part, for example $\dfrac{Bx+C}{x^2+4}=\dfrac{B}{2}\cdot\dfrac{2x}{x^2+4}+\dfrac{C}{x^2+4}$.
4. Integrate the two parts: the first gives $\dfrac{B}{2}\ln(x^2+4)$, the second gives $\dfrac{C}{2}\arctan\dfrac{x}{2}$.
5. For definite integrals, evaluate at both limits and simplify to exact form where asked.

Remember to include the factor $\dfrac{1}{a}$ when the quadratic is $(x+p)^2+a^2$. For $x^2+4$ the constant $a=2$, so $\int\frac{dx}{x^2+4}=\frac{1}{2}\arctan\frac{x}{2}+C$.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational function | A fraction $\frac{P(x)}{Q(x)}$ of two polynomials |
| Proper fraction | Degree of numerator less than degree of denominator |
| Improper fraction | Degree of numerator greater than or equal to degree of denominator |
| Partial fraction | One simple fraction in the sum that replaces a complicated fraction |
| Irreducible quadratic | A quadratic such as $x^2+4$ with no real roots, $b^2-4ac<0$ |
| Linear numerator | The $Bx+C$ form needed above an irreducible quadratic |
| Repeated factor | A factor such as $(x-1)^2$; it needs two partial fractions |
| Long division | Used first when the fraction is improper |
| Polynomial identity | An equation true for all $x$; coefficients of equal powers can be compared |
| Cover-up method | Substituting the root of a linear factor to find its constant quickly |
| Completing the square | Writing $x^2+bx+c=(x+p)^2+q$ to fit the $\arctan$ rule |
| $\arctan$ rule | $\int\frac{dx}{x^2+a^2}=\frac{1}{a}\arctan\frac{x}{a}+C$ |
| Logarithm rule | $\int\frac{f'(x)}{f(x)}\,dx=\ln\lvert f(x)\rvert+C$ |

## Worked examples

### Example 1

Find $\int\dfrac{1}{(x+1)(x^2+1)}\,dx$.

1. The denominator has a linear factor $(x+1)$ and an irreducible quadratic $(x^2+1)$, so write $\dfrac{1}{(x+1)(x^2+1)}=\dfrac{A}{x+1}+\dfrac{Bx+C}{x^2+1}$. (M1)
2. Multiply by the denominator: $1=A(x^2+1)+(Bx+C)(x+1)$. (M1)
3. Put $x=-1$: $1=A(2)$, so $A=\frac{1}{2}$. (A1)
4. Compare coefficients of $x^2$: $0=A+B$, so $B=-\frac{1}{2}$. Compare coefficients of $x$: $0=B+C$, so $C=\frac{1}{2}$. (M1 A1 A1)
5. Check the constant: $A+C=\frac{1}{2}+\frac{1}{2}=1$. It matches.
6. Split the quadratic term: $\dfrac{-\frac12 x+\frac12}{x^2+1}=-\dfrac14\cdot\dfrac{2x}{x^2+1}+\dfrac12\cdot\dfrac{1}{x^2+1}$. (M1)
7. Integrate: $\int\left(\dfrac{1/2}{x+1}-\dfrac{1}{4}\cdot\dfrac{2x}{x^2+1}+\dfrac{1}{2}\cdot\dfrac{1}{x^2+1}\right)dx$. (M1)
8. $\int\frac{dx}{x+1}=\ln\lvert x+1\rvert$, $\int\frac{2x}{x^2+1}\,dx=\ln(x^2+1)$, $\int\frac{dx}{x^2+1}=\arctan x$. (A1)

**Answer:** $\frac{1}{2}\ln\lvert x+1\rvert-\frac{1}{4}\ln(x^2+1)+\frac{1}{2}\arctan x+C$.

### Example 2

Hence evaluate $\int_0^1\dfrac{dx}{(x+1)(x^2+1)}$, giving your answer in the form $\frac{\pi}{8}+\frac{1}{4}\ln 2$.

1. Use the antiderivative from Example 1 with the limits $x=1$ and $x=0$. (M1)
2. At $x=1$: $\frac{1}{2}\ln 2-\frac{1}{4}\ln 2+\frac{1}{2}\arctan 1$. (M1)
3. At $x=0$: $\frac{1}{2}\ln 1-\frac{1}{4}\ln 1+\frac{1}{2}\arctan 0=0$. (M1)
4. Combine the logs: $\frac{1}{2}\ln 2-\frac{1}{4}\ln 2=\frac{1}{4}\ln 2$, and $\arctan 1=\frac{\pi}{4}$, so $\frac{1}{2}\cdot\frac{\pi}{4}=\frac{\pi}{8}$. (A1 A1)

**Answer:** $\frac{\pi}{8}+\frac{1}{4}\ln 2$ (about $0.566$).

### Example 3

Find $\int\dfrac{3x+1}{(x-1)(x^2+4)}\,dx$.

1. Write $\dfrac{3x+1}{(x-1)(x^2+4)}=\dfrac{A}{x-1}+\dfrac{Bx+C}{x^2+4}$. (M1)
2. Multiply out: $3x+1=A(x^2+4)+(Bx+C)(x-1)$. (M1)
3. Put $x=1$: $4=5A$, so $A=\frac{4}{5}$. (A1)
4. Compare $x^2$: $0=A+B$, so $B=-\frac{4}{5}$. Compare $x$: $3=-B+C$, so $C=3-\frac{4}{5}=\frac{11}{5}$. (M1 A1 A1)
5. Check the constant term: $4A-C=\frac{16}{5}-\frac{11}{5}=1$. It matches.
6. Split the quadratic term: $\dfrac{-\frac45 x+\frac{11}{5}}{x^2+4}=-\dfrac{2}{5}\cdot\dfrac{2x}{x^2+4}+\dfrac{11}{5}\cdot\dfrac{1}{x^2+4}$. (M1)
7. Integrate each part, with $a=2$ in the $\arctan$ rule: $\frac{11}{5}\cdot\frac{1}{2}\arctan\frac{x}{2}$. (M1)

**Answer:** $\frac{4}{5}\ln\lvert x-1\rvert-\frac{2}{5}\ln(x^2+4)+\frac{11}{10}\arctan\dfrac{x}{2}+C$.

### Example 4

Find $\int\dfrac{x^2+1}{x+1}\,dx$.

1. The numerator has degree 2 and the denominator degree 1, so the fraction is improper. Divide: $x^2+1=(x+1)(x-1)+2$. (M1)
2. So $\dfrac{x^2+1}{x+1}=x-1+\dfrac{2}{x+1}$. (A1)
3. Integrate term by term: $\int(x-1)\,dx=\frac{x^2}{2}-x$ and $\int\frac{2}{x+1}\,dx=2\ln\lvert x+1\rvert$. (M1 A1)

**Answer:** $\frac{x^2}{2}-x+2\ln\lvert x+1\rvert+C$.

## Exam technique and mark-scheme wording

- "Express $\dfrac{\ldots}{\ldots}$ in partial fractions" carries the form mark (M1) for writing the correct shape, including $Bx+C$ over an irreducible quadratic. Never write just a constant over a quadratic.
- "Hence find $\int\ldots\,dx$" means use the partial fractions just found; quote them and integrate each term, showing the logarithm and $\arctan$ results. A "hence" mark is only available if you use the previous part.
- For definite integrals, write the limits on the antiderivative or evaluate at both ends with a bracket; a missing lower limit loses the accuracy mark.
- "Give your answer in the form $a\ln 2+b\pi$" or "in exact form": simplify logs with $\ln 1=0$, $\ln a-\ln b=\ln\frac{a}{b}$, and use exact values such as $\arctan 1=\frac{\pi}{4}$.
- Method marks come from the decomposition and the derivative split; accuracy marks come from correct constants and correct coefficients in the final answer. Always add $+C$ for an indefinite integral.
- For an improper fraction, the first mark is usually for the division; skip it and the remaining marks are hard to earn.

## Common examiner mistakes

1. **Using a constant numerator over an irreducible quadratic** instead of $Bx+C$. Use a linear numerator.
2. **Not dividing first when the fraction is improper**: $\frac{x^2+1}{x+1}$ is not proper; divide it before writing partial fractions.
3. **Forgetting the factor $\frac{1}{a}$** in $\int\frac{dx}{(x+p)^2+a^2}=\frac{1}{a}\arctan\frac{x+p}{a}+C$. For $x^2+4$, $a=2$.
4. **Missing the factor of $\frac{1}{2}$ when splitting the numerator**: $\frac{x}{x^2+4}=\frac{1}{2}\cdot\frac{2x}{x^2+4}$, not $\frac{2x}{x^2+4}$.
5. **Using $\ln(x^2+4)$ as $\ln$ of a negative quantity**: $x^2+4$ is always positive, so no modulus is needed there, but $\ln\lvert x-1\rvert$ does need the modulus.
6. **Dropping the $+C$** in an indefinite integral, or dropping zero terms such as $\arctan 0=0$ incorrectly (write them out).
7. **Making a sign error when comparing coefficients**: for example taking $C=3+\frac{4}{5}$ instead of $C=3-\frac{4}{5}$. Check with the constant term afterwards.
8. **Forgetting to factorise the denominator fully**; a repeated factor such as $(x-1)^2$ needs two terms $\frac{A}{x-1}+\frac{B}{(x-1)^2}$.

## Self-check quiz

1. Write the partial-fraction form for $\dfrac{x+3}{(x-2)(x^2+1)}$.
2. Find the constants $A$, $B$ and $C$ in $\dfrac{5}{(x-1)(x^2+4)}=\dfrac{A}{x-1}+\dfrac{Bx+C}{x^2+4}$.
3. Find $\int\dfrac{2x+3}{x^2+4}\,dx$.
4. Find $\int\dfrac{dx}{x^2+6x+13}$.
5. Evaluate $\int_0^1\dfrac{dx}{(x+1)(x^2+1)}$, in exact form.
6. Find $\int\dfrac{3x+1}{(x-1)(x^2+4)}\,dx$.
7. Find $\int\dfrac{x^2+1}{x+1}\,dx$.
8. Find $\int\dfrac{dx}{(x-1)(x-2)}$.

```youtube
id: a5UuzNDrOQA
title: A-Level Further Maths E4-02 Partial Fractions: Quadratic Factors in the Denominator
channel: TLMaths
```

```youtube
id: BdnBQifaSIg
title: A-Level Further Maths E4-05 Partial Fractions: Integration Example 1
channel: TLMaths
```

## Self-check answers

1. $\dfrac{A}{x-2}+\dfrac{Bx+C}{x^2+1}$. (M1)
2. $5=A(x^2+4)+(Bx+C)(x-1)$. Put $x=1$: $5=5A$, so $A=1$. Compare $x^2$: $0=A+B$, so $B=-1$. Compare $x$: $0=-B+C$, so $C=-1$. Check constant: $4A-C=4+1=5$. (M1 A1 A1)
3. $\int\left(\dfrac{2x}{x^2+4}+\dfrac{3}{x^2+4}\right)dx=\ln(x^2+4)+\dfrac{3}{2}\arctan\dfrac{x}{2}+C$. (M1: split; A1: $\ln$; A1: $\arctan$ term)
4. $x^2+6x+13=(x+3)^2+4$, so the integral is $\dfrac{1}{2}\arctan\dfrac{x+3}{2}+C$. (M1: complete square; A1: answer)
5. $\left[\frac{1}{2}\ln\lvert x+1\rvert-\frac{1}{4}\ln(x^2+1)+\frac{1}{2}\arctan x\right]_0^1=\left(\frac{1}{2}\ln 2-\frac{1}{4}\ln 2+\frac{\pi}{8}\right)-0=\frac{\pi}{8}+\frac{1}{4}\ln 2\approx 0.566$. (M1 A1 A1)
6. From Example 3: $\dfrac45\ln\lvert x-1\rvert-\dfrac25\ln(x^2+4)+\dfrac{11}{10}\arctan\dfrac{x}{2}+C$. (M1 A1 A1)
7. $\dfrac{x^2+1}{x+1}=x-1+\dfrac{2}{x+1}$, so $\int=\dfrac{x^2}{2}-x+2\ln\lvert x+1\rvert+C$. (M1: divide; A1 A1)
8. $\dfrac{1}{(x-1)(x-2)}=\dfrac{A}{x-1}+\dfrac{B}{x-2}$; $x=1$ gives $A=-1$, $x=2$ gives $B=1$. So $\int=-\ln\lvert x-1\rvert+\ln\lvert x-2\rvert+C=\ln\left\lvert\dfrac{x-2}{x-1}\right\rvert+C$. (M1 A1 A1)
