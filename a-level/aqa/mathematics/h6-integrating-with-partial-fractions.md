**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, H6.

## What you need to know

A **rational function** is a fraction of two polynomials, such as $\frac{5x+1}{(x-1)(x+2)}$. When the denominator factorises into linear factors, **partial fractions** split the fraction into simpler pieces. Each piece can then be integrated using logarithms or the power rule. You must already be able to write partial fractions (B10); this note uses them to integrate.

**Analogy:** a single awkward fraction is like a heavy suitcase. Partial fractions unpack it into lighter bags that each fit through the standard integration rules easily.

AQA 7357 has no formula sheet in the exam. The standard result $\int\frac1{ax+b}\,dx=\frac1a\ln\lvert ax+b\rvert+c$ must be recalled.

### 1. The two integrals you need

$$\int \frac{1}{x-a}\,dx=\ln\lvert x-a\rvert+c,\qquad \int \frac{1}{(x-a)^2}\,dx=-\frac{1}{x-a}+c.$$

In the first, the derivative of $\ln\lvert x-a\rvert$ is $\frac{1}{x-a}$. In the second, $\frac{d}{dx}\left(-(x-a)^{-1}\right)=-(x-a)^{-2}$ times $-1$, which is $+(x-a)^{-2}$. The modulus signs matter: the log is defined only for positive inputs.

### 2. Method for a proper fraction

A fraction is **proper** when the degree of the numerator is less than the degree of the denominator.

1. Factorise the denominator completely.
2. Write the partial-fraction form: distinct linear factors use $\frac{A}{x-a}+\frac{B}{x-b}$; a repeated factor uses $\frac{A}{x-a}+\frac{B}{(x-a)^2}$.
3. Find $A$, $B$, $\ldots$ by substituting roots or comparing coefficients.
4. Integrate each term separately.
5. Combine logs if the answer is simpler, and add $+c$.

### 3. Improper fractions

If the numerator degree is **equal to or greater than** the denominator degree, divide first using polynomial long division. For example,

$$\frac{x^2+1}{x-1}=x+1+\frac{2}{x-1}.$$

Then integrate the polynomial part and the fraction part separately: $\frac{x^2}{2}+x+2\ln\lvert x-1\rvert+c$.

### 4. Repeated and three-factor cases

- **Repeated linear factor:** $\frac{px+q}{(x-a)^2}=\frac{A}{x-a}+\frac{B}{(x-a)^2}$. The numerator of the squared term is a constant $B$, not $Bx+C$. Integrate $\frac{B}{(x-a)^2}$ to $-\frac{B}{x-a}$.
- **Three distinct factors:** use $\frac{A}{x-a}+\frac{B}{x-b}+\frac{C}{x-c}$.
- **Definite integrals:** find the limits in $x$ and evaluate the log terms directly, for example $\left[\ln\lvert x-1\rvert\right]_3^4=\ln3$.

### 5. Recognising a log without splitting

If the numerator is the derivative of the denominator (or a multiple of it), the integral is already a log: $\int\frac{f'(x)}{f(x)}\,dx=\ln\lvert f(x)\rvert+c$. For example, $\frac{2x+3}{x^2+3x+2}$ has derivative $2x+3$ on the bottom, so the integral is $\ln\lvert x^2+3x+2\rvert+c$. Splitting gives the same answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational function | A fraction with a polynomial on top and bottom |
| Proper fraction | No polynomial part: the numerator has smaller degree than the denominator |
| Improper fraction | The numerator has degree at least that of the denominator |
| Partial fractions | A sum of simpler fractions with linear-factor denominators |
| Repeated factor | A linear factor such as $(x-1)^2$ in the denominator |
| Partial-fraction form | The pattern with unknown constants $A$, $B$, $\ldots$ set up before finding them |
| $\ln\lvert ax+b\rvert$ | The integral of $\frac{1}{ax+b}$ (up to the factor $\frac1a$) |
| Modulus signs | The bars in $\ln\lvert x-a\rvert$, needed because the input may be negative |
| Polynomial long division | The method of writing an improper fraction as a quotient plus a proper remainder |
| $\int\frac{f'(x)}{f(x)}\,dx$ | A standard form whose integral is $\ln\lvert f(x)\rvert+c$ |
| Definite integral | The value $F(b)-F(a)$ of an antiderivative between limits |
| Constant of integration | The constant $+c$ added to every indefinite integral |

## Worked examples

### Example 1: distinct linear factors (4 marks)

Calculate $\int \frac{5x+1}{(x-1)(x+2)}\,dx$.

1. Write $\frac{5x+1}{(x-1)(x+2)}=\frac{A}{x-1}+\frac{B}{x+2}$, so $5x+1=A(x+2)+B(x-1)$ (M1).
2. $x=1$: $6=3A$, so $A=2$. $x=-2$: $-9=-3B$, so $B=3$ (A1).
3. Integrate: $\int\left(\frac{2}{x-1}+\frac{3}{x+2}\right)dx=2\ln\lvert x-1\rvert+3\ln\lvert x+2\rvert+c$ (M1)(A1).

### Example 2: a definite integral (4 marks)

Evaluate $\int_3^4 \frac{1}{(x-1)(x-2)}\,dx$.

1. $\frac{1}{(x-1)(x-2)}=\frac{A}{x-1}+\frac{B}{x-2}$ gives $1=A(x-2)+B(x-1)$. $x=1$: $A=-1$; $x=2$: $B=1$ (M1).
2. So the integral is $\int_3^4\left(-\frac{1}{x-1}+\frac{1}{x-2}\right)dx=\left[-\ln\lvert x-1\rvert+\ln\lvert x-2\rvert\right]_3^4$ (A1).
3. At $x=4$: $-\ln3+\ln2$. At $x=3$: $-\ln2+\ln1=-\ln2$ (M1).
4. Value $=-\ln3+\ln2+\ln2=2\ln2-\ln3=\ln\frac43$ (A1).

### Example 3: a repeated linear factor (5 marks)

Find $\int \frac{x+5}{(x-1)^2}\,dx$.

1. Write $\frac{x+5}{(x-1)^2}=\frac{A}{x-1}+\frac{B}{(x-1)^2}$, so $x+5=A(x-1)+B$ (M1).
2. $x=1$: $6=B$. Comparing coefficients: $A=1$ (A1).
3. Integrate: $\int\left(\frac{1}{x-1}+\frac{6}{(x-1)^2}\right)dx=\ln\lvert x-1\rvert-\frac{6}{x-1}+c$ (M1)(A1)(A1).

### Example 4: an improper fraction (5 marks)

Find $\int \frac{x^2+1}{x-1}\,dx$.

1. Divide: $x^2+1=(x-1)(x+1)+2$, so $\frac{x^2+1}{x-1}=x+1+\frac{2}{x-1}$ (M1)(A1).
2. Integrate term by term: $\int\left(x+1+\frac{2}{x-1}\right)dx$ (M1).
3. $=\frac{x^2}{2}+x+2\ln\lvert x-1\rvert+c$ (A1)(A1).

## Exam technique and mark-scheme wording

- Show the partial-fraction decomposition explicitly. The method mark is for the correct form with constants $A$, $B$; the accuracy mark is for their values.
- When a question says "using partial fractions", a solution that guesses $\ln$ of the whole denominator earns no marks.
- For a repeated factor, write the constant numerator over the squared term: $\frac{B}{(x-a)^2}$. A form $\frac{Bx+C}{(x-a)^2}$ is wrong and wastes time.
- For an improper fraction, say "by division" and show the quotient. Dividing first is the method mark; integrating the parts earns the rest.
- Always write $\ln\lvert\ \rvert$ for antiderivatives. Marks are lost when the modulus is omitted, even if the final evaluation is positive.
- In a definite integral, evaluating $\ln$ accurately (exact form or 3 s.f. as asked) earns the final mark. Do not substitute back to partial fractions after evaluation.
- Combine logarithms only when asked for a single log; a correct unsimplified sum of logs earns the accuracy mark unless the question says "in the form $\ln k$".

## Common examiner mistakes

1. Forgetting the modulus signs in $\ln\lvert x-a\rvert$. Correct: keep $\lvert\ \rvert$ throughout.
2. Missing the constant factor in $\int\frac{1}{ax+b}\,dx$. Correct: $\frac1a\ln\lvert ax+b\rvert+c$.
3. Using $\frac{Bx+C}{(x-a)^2}$ for a repeated linear factor. Correct: $\frac{A}{x-a}+\frac{B}{(x-a)^2}$.
4. Integrating $\frac{1}{(x-a)^2}$ as a logarithm. Correct: $-\frac{1}{x-a}+c$.
5. Failing to divide an improper fraction first. Correct: long division, then partial fractions for the remainder.
6. Sign errors when subtracting the lower limit. Correct: upper value minus lower value, with brackets.
7. Losing the $+c$ on an indefinite integral. Correct: always add $+c$.
8. Writing $\ln(x-a)$ where $x<a$. Correct: $\ln\lvert x-a\rvert$, for example $\ln\lvert x-1\rvert$ at $x=0$ is $\ln1=0$.

## Self-check quiz

1. Write $\frac{3}{(x-1)(x+2)}$ in partial fractions.
2. Find $\int \frac{1}{x-5}\,dx$.
3. Find $\int \frac{4}{2x+1}\,dx$.
4. Find $\int \frac{3}{(x-2)^2}\,dx$.
5. Find $\int \frac{4x+2}{(x+1)(x+3)}\,dx$.
6. Evaluate $\int_0^1 \frac{x}{x+1}\,dx$.
7. Find $\int \frac{x^2+4}{x+1}\,dx$.
8. Evaluate $\int_1^2 \frac{1}{(x+1)(x+2)}\,dx$.

```youtube
id: jxhyQ6ytVLk
title: Integration Using Partial Fractions
channel: Maths Genie
```

## Self-check answers

1. $3=A(x+2)+B(x-1)$; $x=1$: $A=1$; $x=-2$: $B=-1$. So $\frac{1}{x-1}-\frac{1}{x+2}$. (2 marks)
2. $\ln\lvert x-5\rvert+c$. (1 mark)
3. $\int\frac{4}{2x+1}\,dx=\frac{4}{2}\ln\lvert 2x+1\rvert+c=2\ln\lvert 2x+1\rvert+c$. (2 marks)
4. $3\int (x-2)^{-2}\,dx=3\cdot\frac{(x-2)^{-1}}{-1}+c=-\frac{3}{x-2}+c$. (2 marks)
5. $4x+2=A(x+3)+B(x+1)$; $x=-1$: $-2=2A$, $A=-1$; $x=-3$: $-10=-2B$, $B=5$. So $-\ln\lvert x+1\rvert+5\ln\lvert x+3\rvert+c$. (3 marks)
6. $\frac{x}{x+1}=1-\frac{1}{x+1}$. Integral $=\left[x-\ln\lvert x+1\rvert\right]_0^1=(1-\ln2)-0=1-\ln2$. (3 marks)
7. $x^2+4=(x+1)(x-1)+5$, so the integrand is $x-1+\frac{5}{x+1}$. Integral $=\frac{x^2}{2}-x+5\ln\lvert x+1\rvert+c$. (3 marks)
8. $\frac{1}{(x+1)(x+2)}=\frac{1}{x+1}-\frac{1}{x+2}$. Integral $=\left[\ln\lvert x+1\rvert-\ln\lvert x+2\rvert\right]_1^2=(\ln3-\ln4)-(\ln2-\ln3)=2\ln3-\ln8=\ln\frac98$. (3 marks)
