**Specification:** OCR A Level Mathematics A H240 — 1.02y Partial fractions (Algebra and functions).

## What you need to know

A **rational function** is a fraction with polynomials on top and bottom, such as $\frac{5x+1}{(x-1)(x+2)}$. **Partial fractions** means splitting one complicated fraction into a sum of simpler fractions whose denominators are the factors of the original denominator.

**Analogy:** partial fractions are like splitting a bill between friends. One combined total (the single fraction) is rewritten as separate shares (the partial fractions) that add back to the same total. Each share is simpler to handle on its own.

### When you can split a fraction

First check the **degree**: the highest power of $x$ on top and on the bottom.

- **Proper**: the numerator's degree is lower than the denominator's. Split directly.
- **Improper** (top degree $\ge$ bottom degree): do algebraic division first, then split the remainder.
  Example: $\frac{x^2+3}{x-1}=x+1+\frac{4}{x-1}$.

The OCR specification limits denominators to at most **three linear factors** (some possibly repeated), with numerators that are constant or linear after any division.

### The three shapes

1. **Distinct linear factors**: $\dfrac{px+q}{(ax+b)(cx+d)}=\dfrac{A}{ax+b}+\dfrac{B}{cx+d}$.
2. **Repeated linear factor**: $\dfrac{px+q}{(ax+b)^2}=\dfrac{A}{ax+b}+\dfrac{B}{(ax+b)^2}$, and with a third factor: $\dfrac{px+q}{(ax+b)^2(cx+d)}=\dfrac{A}{ax+b}+\dfrac{B}{(ax+b)^2}+\dfrac{C}{cx+d}$.
   Every power of the repeated factor from 1 up to its highest power must appear.
3. **Three distinct linear factors**: one constant over each factor, e.g. $\dfrac{A}{x-1}+\dfrac{B}{x}+\dfrac{C}{x+2}$.

### Method: distinct linear factors

1. Write the decomposition with unknown constants $A$, $B$ (and $C$).
2. Multiply both sides by the whole denominator to get a polynomial identity.
3. Substitute values of $x$ that make each factor zero (the **cover-up** method). Each substitution finds one constant.
4. Or compare coefficients of $x^2$, $x$ and the constant term; use whichever is quicker.
5. Check by recombining the fractions, or by substituting one extra value of $x$.

### Method: repeated linear factors

1. Write every power of the repeated factor plus the other factors, each with its own constant.
2. Multiply through by the denominator.
3. Substitute the root of each distinct factor to get the constants for the highest powers.
4. Compare coefficients (for example the $x^2$ term) to get the remaining constant.
5. Check with a further value of $x$.

Worked pattern: $\dfrac{5x+1}{(x-1)(x+2)}$. Multiply out: $5x+1=A(x+2)+B(x-1)$.
- Put $x=1$: $6=3A$, so $A=2$.
- Put $x=-2$: $-9=-3B$, so $B=3$.
So $\dfrac{5x+1}{(x-1)(x+2)}=\dfrac{2}{x-1}+\dfrac{3}{x+2}$.

Repeated pattern: $\dfrac{4x+1}{(x+2)^2}$. Write $\dfrac{A}{x+2}+\dfrac{B}{(x+2)^2}$. Multiply out: $4x+1=A(x+2)+B$.
- Put $x=-2$: $-7=B$.
- Compare the $x$-coefficients: $A=4$.
So $\dfrac{4x+1}{(x+2)^2}=\dfrac{4}{x+2}-\dfrac{7}{(x+2)^2}$.

### Why it is useful

Partial fractions turn a fraction you cannot integrate or expand directly into simple pieces:

- For a binomial expansion, $\frac{5x+1}{(x-1)(x+2)}$ becomes $-\frac{2}{1-x}+\frac{3}{2+x}$, and each piece can be expanded for $|x|<1$.
- For integration (later in the course), pieces of the form $\frac{A}{x+a}$ integrate to $A\ln|x+a|$.
- For any identity check, recombine the partial fractions and confirm you return to the original numerator.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational function | A fraction with polynomial numerator and denominator |
| Proper fraction | Numerator degree lower than denominator degree |
| Improper fraction | Numerator degree at least the denominator degree |
| Partial fraction | A simpler fraction in the decomposition |
| Identity | An equation true for all values of $x$ (use $\equiv$) |
| Cover-up method | Substituting the root of a factor to find the constant above it |
| Repeated linear factor | A factor such as $(x+2)^2$ needing two terms |
| Comparing coefficients | Equating the $x^2$, $x$ and constant terms on both sides |
| Unknown constants | $A$, $B$, $C$ determined from the identity |
| Algebraic division | Rewriting an improper fraction as quotient plus remainder |
| Degree | The highest power of $x$ with a non-zero coefficient |
| Recombine | Add the partial fractions back to check the answer |

## Worked examples

### Example 1: two distinct linear factors (4 marks)

Express $\dfrac{7x-1}{(x+1)(x-3)}$ in partial fractions.

1. Write $\dfrac{7x-1}{(x+1)(x-3)}=\dfrac{A}{x+1}+\dfrac{B}{x-3}$ (M1).
2. Multiply out: $7x-1=A(x-3)+B(x+1)$ (M1).
3. Put $x=3$: $20=4B$, so $B=5$ (A1).
4. Put $x=-1$: $-8=-4A$, so $A=2$. Answer: $\dfrac{2}{x+1}+\dfrac{5}{x-3}$ (A1).

### Example 2: three linear factors (4 marks)

Express $\dfrac{2}{(x+1)(x-2)(x+3)}$ in partial fractions.

1. Write $\dfrac{A}{x+1}+\dfrac{B}{x-2}+\dfrac{C}{x+3}$ (M1).
2. Multiply out: $2=A(x-2)(x+3)+B(x+1)(x+3)+C(x+1)(x-2)$ (M1).
3. $x=-1$: $2=A(-3)(2)\Rightarrow A=-\frac13$ (A1).
4. $x=2$: $2=B(3)(5)\Rightarrow B=\frac{2}{15}$; $x=-3$: $2=C(-2)(-5)\Rightarrow C=\frac{1}{5}$ (A1).

### Example 3: repeated factor (5 marks)

Express $\dfrac{3x+2}{(x+1)^2(x-2)}$ in partial fractions.

1. Write $\dfrac{A}{x+1}+\dfrac{B}{(x+1)^2}+\dfrac{C}{x-2}$ (M1).
2. Multiply out: $3x+2=A(x+1)(x-2)+B(x-2)+C(x+1)^2$ (M1).
3. $x=2$: $8=9C$, so $C=\frac89$ (A1).
4. $x=-1$: $-1=-3B$, so $B=\frac13$ (A1).
5. Compare $x^2$: $0=A+C$, so $A=-\frac89$. Answer: $-\dfrac{8}{9(x+1)}+\dfrac{1}{3(x+1)^2}+\dfrac{8}{9(x-2)}$ (A1).

### Example 4: improper fraction first (3 marks)

Express $\dfrac{x^2+3}{(x-1)(x+2)}$ in partial fractions.

1. Divide: $(x-1)(x+2)=x^2+x-2$, so $\dfrac{x^2+3}{(x-1)(x+2)}=1+\dfrac{-x+5}{(x-1)(x+2)}$ (M1).
2. Split the remainder: $-x+5=A(x+2)+B(x-1)$; $x=1$: $4=3A$, $A=\frac43$; $x=-2$: $7=-3B$, $B=-\frac73$ (M1).
3. Answer: $1+\dfrac{4}{3(x-1)}-\dfrac{7}{3(x+2)}$ (A1).

## Exam technique and mark-scheme wording

- "Express in partial fractions" gives marks for the correct form with constants (M1), multiplying out (M1), each constant (A1), and the final statement.
- Write the identity with $\equiv$ or "for all $x$" to show it holds for every value, not just one solution of an equation.
- For a repeated factor, the form mark is lost if the squared denominator term is missing.
- For an improper fraction, algebraic division must be shown before splitting the remainder.
- "Hence" questions use the partial fractions you found; do not redo the algebra from scratch.
- If the question gives a value of $x$ and asks for the "values of $A$ and $B$", still show the multiplied-out identity.
- Using cover-up: write the working clearly (substitution shown) so the method mark is visible.

## Common examiner mistakes

1. Leaving a repeated factor out: $\frac{A}{x+1}+\frac{C}{x-2}$ for a denominator with $(x+1)^2$. Correct: include $\frac{B}{(x+1)^2}$ as well.
2. Splitting an improper fraction without dividing first. Correct: divide, then split only the remainder.
3. Writing the decomposition as an equation and cancelling $x$: treat it as an identity valid for all $x$.
4. Arithmetic slip in the cover-up substitution. Correct: substitute back or compare one coefficient to check.
5. Putting a linear numerator over each factor when the denominator is linear. Correct: for linear factors each numerator is a constant.
6. Giving the answer with the constants swapped: recombine the fractions to check.
7. Forgetting "for $x \ne$ the excluded values" when stating the domain of the identity.

## Self-check quiz

1. Express $\dfrac{5x+1}{(x-1)(x+2)}$ in partial fractions.
2. Express $\dfrac{4x+1}{(x+2)^2}$ in partial fractions.
3. Express $\dfrac{1}{(x-1)(x+1)}$ in partial fractions.
4. What form should the decomposition take for $\dfrac{2x-3}{(x-1)^2(x+4)}$?
5. Express $\dfrac{x^2+1}{x-1}$ in the form quotient plus remainder.
6. Express $\dfrac{3}{(x-2)(x+1)(x+3)}$ in partial fractions.
7. Explain how partial fractions help to expand $\dfrac{5x+1}{(x-1)(x+2)}$.

```youtube
id: 0Qdf8lYpWng
title: A-Level Maths: B10-03 Algebraic Fractions: Introducing Partial Fractions via Substitution
channel: TLMaths
```

## Self-check answers

1. $\dfrac{A}{x-1}+\dfrac{B}{x+2}$; $5x+1=A(x+2)+B(x-1)$; $A=2$, $B=3$ (M1, A1 each). Answer: $\dfrac{2}{x-1}+\dfrac{3}{x+2}$ (A1).
2. $\dfrac{A}{x+2}+\dfrac{B}{(x+2)^2}$; $4x+1=A(x+2)+B$; $B=-7$, $A=4$ (M1, A1 each). Answer: $\dfrac{4}{x+2}-\dfrac{7}{(x+2)^2}$.
3. $\dfrac{A}{x-1}+\dfrac{B}{x+1}$; $1=A(x+1)+B(x-1)$; $A=\frac12$, $B=-\frac12$. Answer: $\dfrac{1}{2(x-1)}-\dfrac{1}{2(x+1)}$.
4. $\dfrac{A}{x-1}+\dfrac{B}{(x-1)^2}+\dfrac{C}{x+4}$ (1 mark for every term present).
5. Dividing: $\dfrac{x^2+1}{x-1}=x+1+\dfrac{2}{x-1}$ (M1, A1).
6. $\dfrac{A}{x-2}+\dfrac{B}{x+1}+\dfrac{C}{x+3}$; $3=A(x+1)(x+3)+B(x-2)(x+3)+C(x-2)(x+1)$; $x=2$: $3=15A$, $A=\frac15$; $x=-1$: $3=-6B$, $B=-\frac12$; $x=-3$: $3=10C$, $C=\frac{3}{10}$ (M1, A1 each). Answer: $\dfrac{1}{5(x-2)}-\dfrac{1}{2(x+1)}+\dfrac{3}{10(x+3)}$.
7. $\dfrac{5x+1}{(x-1)(x+2)}=-\dfrac{2}{1-x}+\dfrac{3}{2+x}$ (1 mark); each term is of the form $k(1\pm cx)^{-1}$ or $k(1+\frac{x}{2})^{-1}$ and can be expanded by the binomial series for $\left|\frac{x}{2}\right|<1$ and $|x|<1$, i.e. $|x|<1$ (2 marks).
