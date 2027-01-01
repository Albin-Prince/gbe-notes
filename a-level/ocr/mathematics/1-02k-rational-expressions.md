**Specification:** OCR A Level Mathematics A H240 — 1.02k Rational expressions (Algebra and functions).

## What you need to know

A **rational expression** (or algebraic fraction) is a fraction with a polynomial on the top and a polynomial on the bottom, such as $\dfrac{x^2 - 9}{x^2 + 4x + 3}$ or $\dfrac{2x^3 + 1}{x - 2}$. It behaves like a number fraction, except that some values of $x$ make the denominator zero, and those values must be excluded. This note shows how to simplify, combine, divide and rewrite rational expressions.

**Analogy:** a rational expression is like a fraction such as $\frac{6}{8}$: before you cancel anything you must factorise the top and the bottom, and you can only cancel whole factors, never single terms. The "no entry" signs are the values that make the bottom zero.

### 1. Domain and excluded values

A rational expression is **undefined** where its denominator is zero. The set of allowed values is its **domain**.

Steps to find excluded values:
1. Factorise the denominator completely.
2. Set each factor equal to zero and solve.
3. State the excluded values, e.g. "for $x \ne -3$".
4. Check for any other denominator created later (for example after subtracting fractions).

Example: $\dfrac{x^2 - 9}{x^2 + 4x + 3}$ has denominator $(x + 3)(x + 1)$, so it is undefined at $x = -3$ and $x = -1$.

### 2. Simplifying rational expressions

1. Factorise the numerator completely.
2. Factorise the denominator completely.
3. Cancel whole factors that appear on both the top and the bottom.
4. Record the excluded values.

Example: $\dfrac{x^2 - 9}{x^2 + 4x + 3} = \dfrac{(x - 3)(x + 3)}{(x + 3)(x + 1)} = \dfrac{x - 3}{x + 1}$ for $x \ne -3$.

You may cancel a factor, never a term. $\dfrac{x + 3}{x + 1}$ cannot be simplified: the $x$ on top and bottom are terms in a sum, not factors.

### 3. Multiplying and dividing

To multiply, factorise each part and cancel common factors:
$$\frac{a}{b} \times \frac{c}{d} = \frac{ac}{bd}.$$

To divide, multiply by the reciprocal of the second fraction:
$$\frac{a}{b} \div \frac{c}{d} = \frac{a}{b} \times \frac{d}{c}.$$

Example: $\dfrac{x^2 - 4}{x + 2} \times \dfrac{x}{x - 2} = \dfrac{(x - 2)(x + 2)}{x + 2} \cdot \dfrac{x}{x - 2} = x$ for $x \ne \pm 2$.

### 4. Adding and subtracting

1. Factorise each denominator.
2. Find the **lowest common denominator (LCD)**: the product of all distinct factors, taken to the highest power that appears.
3. Rewrite each fraction with the LCD as its denominator.
4. Add or subtract the numerators and simplify.
5. State excluded values.

Example: $\dfrac{3}{x - 1} - \dfrac{2}{x + 2}$. The LCD is $(x - 1)(x + 2)$:
$$\frac{3(x + 2) - 2(x - 1)}{(x - 1)(x + 2)} = \frac{3x + 6 - 2x + 2}{(x - 1)(x + 2)} = \frac{x + 8}{(x - 1)(x + 2)}.$$

### 5. Algebraic division and rewriting a rational expression

An **improper** rational expression has a numerator of degree at least the denominator. Dividing gives a **quotient** plus a **proper remainder**:
$$\frac{f(x)}{d(x)} = q(x) + \frac{r(x)}{d(x)}.$$

Use long division (or synthetic division for $x - a$) with these steps:
1. Divide the leading term of the numerator by the leading term of the denominator; write the result in the quotient.
2. Multiply and subtract, exactly as in polynomial division.
3. Repeat until the remaining numerator has lower degree than the denominator.
4. Write the expression as quotient plus remainder over denominator.

Example: $x^3 - 3x^2 + 4$ divided by $(x - 2)$ gives quotient $x^2 - x - 2$ and remainder $0$, so the rational expression is simply $x^2 - x - 2$ (for $x \ne 2$).

Example: $(x^2 + 1) \div (x - 1)$ gives quotient $x + 1$ and remainder $2$, so $\dfrac{x^2 + 1}{x - 1} = x + 1 + \dfrac{2}{x - 1}$.

### 6. Solving equations with rational expressions

1. Factorise all denominators and note the excluded values.
2. Multiply through by the LCD (safe once the excluded values are known).
3. Solve the resulting polynomial equation.
4. Check each solution against the excluded values; reject any that make a denominator zero.

Example: $\dfrac{2}{x} + \dfrac{3}{x + 1} = 2$. LCD $x(x + 1)$: $2(x + 1) + 3x = 2x(x + 1)$, so $5x + 2 = 2x^2 + 2x$, $2x^2 - 3x - 2 = 0$, $(2x + 1)(x - 2) = 0$, giving $x = -\frac{1}{2}$ or $x = 2$. Neither is excluded.

### 7. Checking your answer

Substitute back one value, or multiply the quotient by the divisor and add the remainder to recover the numerator. Both checks confirm the algebra.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational expression | A fraction whose numerator and denominator are polynomials |
| Algebraic fraction | Same as a rational expression |
| Domain | The set of values of $x$ for which the expression is defined |
| Excluded value | A value making the denominator zero |
| Lowest common denominator | Product of distinct factors to their highest powers |
| Proper expression | Numerator degree lower than denominator degree |
| Improper expression | Numerator degree at least the denominator degree |
| Quotient | Result of the division, ignoring the remainder |
| Remainder | Expression left over after division |
| Reciprocal | The fraction turned upside down, $\frac{d}{c}$ |
| Cancelling | Dividing top and bottom by a common factor |
| Mixed form | Quotient plus remainder over divisor |

## Worked examples

### Example 1: simplifying (3 marks)

Simplify $\dfrac{x^2 + 2x - 15}{x^2 - 9}$ and state any excluded values.

1. Factorise: numerator $(x + 5)(x - 3)$, denominator $(x - 3)(x + 3)$. (M1)
2. Cancel the common factor $(x - 3)$: $\dfrac{x + 5}{x + 3}$. (A1)
3. Excluded values: $x = 3$ and $x = -3$ from the original denominator. (A1)

### Example 2: adding fractions (3 marks)

Write $\dfrac{3}{x - 1} - \dfrac{2}{x + 2}$ as a single fraction.

1. LCD is $(x - 1)(x + 2)$; rewrite each fraction. (M1)
2. Numerator $= 3(x + 2) - 2(x - 1) = 3x + 6 - 2x + 2 = x + 8$. (M1)
3. Result $\dfrac{x + 8}{(x - 1)(x + 2)}$, valid for $x \ne 1, -2$. (A1)

### Example 3: division with a remainder (4 marks)

Express $\dfrac{x^2 + 1}{x - 1}$ in the form $q(x) + \dfrac{r}{x - 1}$.

1. Divide $x^2 + 1$ by $x - 1$. First quotient term $x$; $x^2 + 0x + 1 - x(x - 1)$ leaves $x + 1$. (M1)
2. Next quotient term $+1$; $x + 1 - (x - 1)$ leaves $2$. (M1)
3. Quotient $x + 1$, remainder $2$. (A1)
4. $\dfrac{x^2 + 1}{x - 1} = x + 1 + \dfrac{2}{x - 1}$ for $x \ne 1$. (A1)

### Example 4: solving a rational equation (4 marks)

Solve $\dfrac{2}{x} + \dfrac{3}{x + 1} = 2$.

1. Excluded values $x = 0, -1$; multiply through by $x(x + 1)$: $2(x + 1) + 3x = 2x(x + 1)$. (M1)
2. Expand and collect: $5x + 2 = 2x^2 + 2x$, so $2x^2 - 3x - 2 = 0$. (M1)
3. Factorise $(2x + 1)(x - 2) = 0$, giving $x = -\frac{1}{2}$ or $x = 2$. (A1)
4. Neither value is excluded, so both are valid solutions. (A1)

## Exam technique and mark-scheme wording

- "Simplify" — show the factorised forms before cancelling. One mark is usually for factorising, one for the cancelled answer.
- "State the values of $x$ for which the expression is undefined" — solve denominator $= 0$; list every excluded value.
- When you cancel, write "$x \ne a$" beside the answer if the question asks for the domain or for equivalent expressions.
- For "write as a single fraction", always factorise denominators first, then use the LCD; do not expand the denominator unless asked.
- "Express in the form $a + \frac{b}{x - c}$" — divide to get the quotient, then the remainder over the divisor; check by multiplying back.
- In equations, the method mark comes from multiplying through by the LCD and forming a polynomial; the accuracy marks come from the correct roots and discarding any excluded value.
- When a question says "show that", start from one side and reach the other; keep the excluded values in view.
- AO2 reasoning: explain why a root must be rejected if it makes a denominator zero.

## Common examiner mistakes

1. Cancelling a term instead of a factor: writing $\frac{x^2 + 4}{x^2} = 4$. Correct: cancel only factors; here nothing cancels.
2. Forgetting excluded values after cancelling. Correct: state $x \ne -3$ even though $(x + 3)$ cancelled.
3. Using the wrong sign when subtracting the second numerator. Correct: $-2(x - 1) = -2x + 2$.
4. Finding the LCD as the product and then expanding unnecessarily, causing arithmetic slips. Correct: keep the denominator factorised unless asked otherwise.
5. Multiplying through by the LCD without excluding values that make it zero. Correct: list excluded values first and reject them at the end.
6. Getting the remainder sign wrong in division. Correct: check by (quotient)(divisor) + remainder.
7. Writing $\frac{a}{b} \div \frac{c}{d} = \frac{ad}{bc}$. Correct: dividing by $\frac{c}{d}$ multiplies by $\frac{d}{c}$.
8. Leaving a quadratic over a linear factor when asked for a simplified quotient plus remainder. Correct: divide first.

## Self-check quiz

1. State the excluded values for $\dfrac{x + 1}{(x - 2)(x + 5)}$.
2. Simplify $\dfrac{x^2 - 16}{x^2 + 4x}$.
3. Write $\dfrac{1}{x + 1} + \dfrac{2}{x - 3}$ as a single fraction.
4. Express $\dfrac{x^2 + 3x + 5}{x + 1}$ in the form $x + A + \dfrac{B}{x + 1}$.
5. Multiply $\dfrac{x^2 - 1}{x} \times \dfrac{x^2}{x + 1}$ and give any excluded values.
6. Solve $\dfrac{3}{x - 2} = 5$.
7. Solve $\dfrac{1}{x} + \dfrac{1}{x - 2} = 1$, rejecting any invalid root.
8. Explain the difference between cancelling a factor and cancelling a term, with an example.

```youtube
id: JLueXZuWYP0
title: A-Level Maths: B6-16 Rational Expressions: Introducing Simplifying Algebraic Fractions
channel: TLMaths
```

## Self-check answers

1. $x = 2$ and $x = -5$ (denominator zero).
2. $\dfrac{(x - 4)(x + 4)}{x(x + 4)} = \dfrac{x - 4}{x}$ for $x \ne -4$ and $x \ne 0$.
3. LCD $(x + 1)(x - 3)$: numerator $(x - 3) + 2(x + 1) = 3x - 1$, so $\dfrac{3x - 1}{(x + 1)(x - 3)}$.
4. Divide: $(x + 1)(x + 2) = x^2 + 3x + 2$, remainder $3$; so $x + 2 + \dfrac{3}{x + 1}$.
5. $\dfrac{(x - 1)(x + 1)}{x} \cdot \dfrac{x^2}{x + 1} = x(x - 1) = x^2 - x$, for $x \ne 0, -1$ (and $x = 1$ is allowed).
6. $3 = 5(x - 2)$ gives $3 = 5x - 10$, so $x = \frac{13}{5}$ (excluded value $x = 2$ does not arise).
7. LCD $x(x - 2)$: $(x - 2) + x = x(x - 2)$, so $2x - 2 = x^2 - 2x$, $x^2 - 4x + 2 = 0$, $x = 2 \pm \sqrt{2}$. The value $2 + \sqrt{2}$ is valid; $2 - \sqrt{2} \ne 0$ and is valid too. (Both allowed; neither makes the denominator zero.)
8. A factor is multiplied by the whole top or bottom, e.g. in $\frac{2(x+1)}{3(x+1)}$ the $(x+1)$ is a factor and cancels; a term is part of a sum, e.g. $\frac{x^2 + 4}{x^2}$ has top terms $x^2$ and $4$, and neither cancels with the denominator.
