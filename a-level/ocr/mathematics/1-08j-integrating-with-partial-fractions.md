**Specification:** OCR A Level Mathematics A H240 — 1.08j Integrating with partial fractions (Integration).

## What you need to know

A **rational function** is a fraction of two polynomials, such as $\frac{5x+1}{(x-1)(x+2)}$. Splitting it into **partial fractions** writes it as a sum of simpler fractions whose denominators are the factors. Each simple fraction can then be integrated using the logarithm or a power rule.

**Analogy:** a rational function with a complicated denominator is like an awkward parcel. Partial fractions unpack it into several simple boxes: each box has one linear factor on the bottom, and each is easy to carry on its own. Integrating the simple boxes one by one is far easier than integrating the whole parcel.

### The integration results you need

For a linear factor $ax+b$:

$$\int \frac{A}{ax+b}\,dx = \frac{A}{a}\ln|ax+b|+c$$

For a repeated linear factor:

$$\int \frac{B}{(ax+b)^n}\,dx = \frac{B}{a(1-n)}(ax+b)^{1-n}+c \quad (n\ne1)$$

For a fraction with $(ax+b)^2$ on the bottom you split it into $\frac{A}{ax+b}+\frac{B}{(ax+b)^2}$; the first term gives a logarithm and the second gives a $(-1)$ power.

### Decomposition forms

- **Distinct linear factors**: $\dfrac{px+q}{(x-r)(x-s)}=\dfrac{A}{x-r}+\dfrac{B}{x-s}$.
- **Repeated linear factor**: $\dfrac{px+q}{(x-r)^2}=\dfrac{A}{x-r}+\dfrac{B}{(x-r)^2}$; for a cubic denominator with $(x-r)^2(x-s)$, include both $\frac{A}{x-r}+\frac{B}{(x-r)^2}+\frac{C}{x-s}$.
- **Improper fraction** (degree of the top $\ge$ degree of the bottom): divide first to get a polynomial plus a proper fraction, then split the proper fraction. E.g. $\dfrac{x^2}{x+1}=x-1+\dfrac{1}{x+1}$.

### Steps for integrating with partial fractions

1. If the fraction is improper (top degree $\ge$ bottom degree), divide first.
2. Factor the denominator fully over the real numbers.
3. Write the correct partial-fraction form with unknown constants $A$, $B$, $C$, \dots.
4. Find the constants: multiply by the denominator and compare coefficients, or substitute convenient values of $x$ (cover-up).
5. Check by recombining over a common denominator.
6. Integrate each simple fraction separately: a constant over a linear factor gives a log; over a squared factor gives a power; any polynomial part integrates as powers.
7. Add $+c$. Use modulus signs in logarithms; combine logs if the answer needs a single log.
8. For a definite integral, keep the limits through all integrals and give the exact value (often a $\ln$).

## Key terms

| Term | Meaning |
| --- | --- |
| Rational function | A fraction of two polynomials |
| Partial fractions | Writing a rational function as a sum of simpler fractions |
| Linear factor | A factor $ax+b$ on the denominator |
| Repeated factor | A factor $(ax+b)^2$ or higher, needing extra terms |
| $A, B, C$ | Unknown constants found by comparing coefficients or substituting |
| Improper fraction | One where the degree of the numerator $\ge$ degree of the denominator |
| Cover-up method | Substituting values of $x$ that zero one factor to find a constant |
| $\ln|ax+b|$ | Integral of $\frac{A}{ax+b}$, giving $\frac{A}{a}\ln|ax+b|+c$ |
| Modulus | Needed in $\ln|ax+b|$ because the factor can be negative |
| Power term | Result of integrating $\frac{B}{(ax+b)^2}$ |
| Constant of integration | Written once after all the partial fractions are integrated |
| Definite integral | Keeps limits to the end and gives an exact value |

## Worked examples

### Example 1: distinct linear factors (4 marks)

Find $\displaystyle \int \frac{5x+1}{(x-1)(x+2)}\,dx$.

1. Write $\dfrac{5x+1}{(x-1)(x+2)}=\dfrac{A}{x-1}+\dfrac{B}{x+2}$ (M1).
2. $5x+1=A(x+2)+B(x-1)$: $x=1$ gives $6=3A$, so $A=2$; $x=-2$ gives $-9=-3B$, so $B=3$ (M1).
3. $\displaystyle \int \left(\frac{2}{x-1}+\frac{3}{x+2}\right)dx=2\ln|x-1|+3\ln|x+2|+c$ (M1, A1).

### Example 2: a definite integral (4 marks)

Evaluate $\displaystyle \int_1^2 \frac{1}{x(x+1)}\,dx$.

1. $\dfrac{1}{x(x+1)}=\dfrac{A}{x}+\dfrac{B}{x+1}$ with $1=A(x+1)+Bx$, so $A=1$, $B=-1$ (M1).
2. Integral $=\displaystyle \int_1^2\left(\frac{1}{x}-\frac{1}{x+1}\right)dx=\left[\ln x-\ln|x+1|\right]_1^2$ (M1).
3. At $2$: $\ln 2-\ln 3$; at $1$: $\ln 1-\ln 2=0-\ln 2$ (M1).
4. Value $=(\ln 2-\ln 3)+\ln 2=2\ln 2-\ln 3=\ln\frac43\approx0.288$ (A1).

### Example 3: a repeated factor (4 marks)

Find $\displaystyle \int \frac{3x+2}{(x+1)^2}\,dx$.

1. Write $\dfrac{3x+2}{(x+1)^2}=\dfrac{A}{x+1}+\dfrac{B}{(x+1)^2}$ (M1).
2. $3x+2=A(x+1)+B$, so $A=3$ (compare $x$) and $B=-1$ (constant: $2=A+B$) (M1).
3. Integral $\displaystyle=\int\left(\frac{3}{x+1}-\frac{1}{(x+1)^2}\right)dx=3\ln|x+1|+\frac{1}{x+1}+c$ (M1, A1).

Check the second term by differentiating $\frac{1}{x+1}$: it gives $-\frac{1}{(x+1)^2}$.

### Example 4: an improper fraction (4 marks)

Find $\displaystyle \int \frac{x^2}{x+1}\,dx$.

1. Divide: $x^2=(x+1)(x-1)+1$, so $\dfrac{x^2}{x+1}=x-1+\dfrac{1}{x+1}$ (M1).
2. Integral $\displaystyle=\int\left(x-1+\frac{1}{x+1}\right)dx$ (M1).
3. $=\dfrac{x^2}{2}-x+\ln|x+1|+c$ (M1, A1).

### Example 5: a fraction that needs combining logs (3 marks)

Evaluate $\displaystyle \int_0^1 \frac{2}{(x+1)(x+3)}\,dx$ in the form $k\ln\frac{m}{n}$.

1. $\dfrac{2}{(x+1)(x+3)}=\dfrac{1}{x+1}-\dfrac{1}{x+3}$ (M1).
2. $\left[\ln|x+1|-\ln|x+3|\right]_0^1=\left(\ln2-\ln4\right)-\left(\ln1-\ln3\right)$ (M1).
3. $=\ln2-\ln4+\ln3=\ln\frac{6}{4}=\ln\frac32$ (A1).

## Exam technique and mark-scheme wording

- Show the partial-fraction form with the correct number of constants: a repeated factor needs a term over both $(x-r)$ and $(x-r)^2$. Missing the squared term loses marks.
- Write the equation before comparing coefficients or substituting: $5x+1=A(x+2)+B(x-1)$. The constants $A,B$ and the integral are usually separate marks.
- For an **improper** fraction, the first mark is commonly for the algebraic division. Do not start partial fractions until you have divided.
- "**Express** $\frac{\dots}{\dots}$ **in partial fractions**" is a stand-alone question: no integration, just the decomposition. "**Hence** find $\int\dots dx$" must use the decomposition.
- For definite integrals keep the limits on every term: $\left[\ln|x+1|-\ln|x+3|\right]_0^1$; dropping the limits on one log loses an accuracy mark.
- Use modulus signs: $\ln|x-1|$, not $\ln(x-1)$, and combine logs when asked for a single logarithm ($\ln\frac43$).
- Remember the factor $\frac{1}{a}$ for $\frac{A}{ax+b}$: $\int\frac{1}{2x+3}dx=\frac12\ln|2x+3|+c$.
- Exact values are expected; give a decimal only if asked.

## Common examiner mistakes

1. Forgetting the $\frac{1}{a}$ factor, e.g. $\int\frac{3}{2x+1}dx$ written as $3\ln|2x+1|$ instead of $\frac32\ln|2x+1|$.
2. Missing the squared term in a repeated-factor decomposition, e.g. writing only $\frac{A}{x+1}$ for $\frac{3x+2}{(x+1)^2}$.
3. Not dividing an improper fraction first. Correct: divide to get a polynomial plus a proper fraction.
4. Dropping the modulus signs in $\ln|x+1|$. Correct: apart from a positive linear factor, write $\ln|ax+b|$.
5. Applying the power rule instead of the log rule for $\frac{1}{ax+b}$ (writing $(ax+b)^0$). Correct: $\frac1a\ln|ax+b|+c$.
6. Getting the sign wrong when integrating $\frac{B}{(ax+b)^2}$: the result is $-\frac{B}{a(ax+b)}+c$, not positive.
7. Leaving the answer with two logs when the question asks for a single logarithm or a value such as $\ln\frac43$.
8. Forgetting $+c$ on an indefinite integral.

## Self-check quiz

1. Express $\dfrac{7}{(x+2)(x-5)}$ as partial fractions and integrate it.
2. Find $\displaystyle \int \frac{1}{x^2-1}\,dx$.
3. Find $\displaystyle \int \frac{2x+5}{(x+1)(x+2)}\,dx$.
4. Find $\displaystyle \int \frac{x+3}{(x-2)^2}\,dx$.
5. Find $\displaystyle \int \frac{x^2+1}{x+2}\,dx$.
6. Evaluate $\displaystyle \int_1^2 \frac{1}{(x+1)(x+2)}\,dx$ in exact form.
7. Find $\displaystyle \int \frac{1}{4-x^2}\,dx$.

```youtube
id: jxhyQ6ytVLk
title: Integration Using Partial Fractions
channel: Maths Genie
```

## Self-check answers

1. $\dfrac{7}{(x+2)(x-5)}=\dfrac{1}{x-5}-\dfrac{1}{x+2}$ (since $7=A(x-5)+B(x+2)$ gives $A=1$, $B=-1$), so the integral is $\ln|x-5|-\ln|x+2|+c\ (=\ln\left|\frac{x-5}{x+2}\right|+c)$.

2. $\dfrac{1}{(x-1)(x+1)}=\dfrac{1/2}{x-1}-\dfrac{1/2}{x+1}$, so $\frac12\ln\left|\frac{x-1}{x+1}\right|+c$.

3. $\dfrac{2x+5}{(x+1)(x+2)}=\dfrac{3}{x+1}-\dfrac{1}{x+2}$ ($A+B=2$, $2A+B=5$), so $3\ln|x+1|-\ln|x+2|+c$.

4. $\dfrac{x+3}{(x-2)^2}=\dfrac{1}{x-2}+\dfrac{5}{(x-2)^2}$, so $\ln|x-2|-\dfrac{5}{x-2}+c$.

5. Divide: $\dfrac{x^2+1}{x+2}=x-2+\dfrac{5}{x+2}$, so $\frac{x^2}{2}-2x+5\ln|x+2|+c$.

6. $\dfrac{1}{(x+1)(x+2)}=\dfrac{1}{x+1}-\dfrac{1}{x+2}$; integral $=\left[\ln\frac{x+1}{x+2}\right]_1^2=\ln\frac34-\ln\frac23=\ln\frac98$.

7. $\dfrac{1}{(2-x)(2+x)}=\dfrac{1}{4}\left(\dfrac{1}{2-x}+\dfrac{1}{2+x}\right)$, so the integral is $\frac14\ln\left|\frac{2+x}{2-x}\right|+c$.
