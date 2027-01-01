**Specification:** OCR A Level Mathematics A H240 — 1.02j Polynomial manipulation and the factor theorem (Algebra and functions).

## What you need to know

A **polynomial** is an expression made from a sum of terms such as $a x^n$, where each power is a whole number $\ge 0$. You must be able to expand, factorise, divide and rewrite polynomials, and to use the **factor theorem** to test whether a given linear expression is a factor without doing the division. This note teaches all of that from the beginning.

**Analogy:** the factor theorem is a quick security check at the door: plug in $x = a$; if the answer is zero, $(x - a)$ gets in as a factor. If not, it is not a factor.

### 1. What a polynomial looks like

A polynomial in $x$ has the form
$$f(x) = a_n x^n + a_{n-1}x^{n-1} + \dots + a_1 x + a_0$$
where the coefficients $a_i$ are real numbers and $n$ is a whole number called the **degree**. For example, $f(x) = 2x^3 - 5x^2 + 7$ has degree $3$, leading coefficient $2$, and constant term $7$. The terms are in descending powers of $x$.

Multiplying brackets: multiply every term in one bracket by every term in the other, then collect like terms. For example $(x - 2)(x^2 + 3x - 1) = x^3 + 3x^2 - x - 2x^2 - 6x + 2 = x^3 + x^2 - 7x + 2$.

### 2. Factorising techniques

1. Look for a **common factor** first: $3x^3 - 6x^2 = 3x^2(x - 2)$.
2. Spot special forms: $a^2 - b^2 = (a - b)(a + b)$, and $a^2 \pm 2ab + b^2 = (a \pm b)^2$.
3. For a quadratic $ax^2 + bx + c$ with integer coefficients, look for two numbers that multiply to $ac$ and add to $b$.
4. For a cubic, first find one root by trial (see the factor theorem below), take out that linear factor, then factorise the remaining quadratic.
5. Always check that the result multiplies back to the original.

### 3. Polynomial division

**Dividing** $f(x)$ by $d(x)$ means writing $f(x) = d(x)\,q(x) + r(x)$, where $q(x)$ is the **quotient** and $r(x)$ is the **remainder**, of degree less than the degree of $d(x)$.

**Method: long division.** Write the division as for numbers and follow these steps.

1. Divide the leading term of the polynomial by the leading term of the divisor: this is the first term of the quotient.
2. Multiply the whole divisor by that term and subtract from the polynomial.
3. Repeat with the new expression until its degree is less than the degree of the divisor.
4. The last expression is the remainder.

Example: divide $x^3 - 3x^2 + 4$ by $x - 2$. The first quotient term is $x^2$; subtracting $x^2(x - 2)$ from $f(x)$ leaves $-x^2 + 4$. The next term is $-x$; subtracting $-x(x - 2)$ leaves $-2x + 4$. The next term is $-2$; subtracting $-2(x - 2)$ leaves $0$. So the quotient is $x^2 - x - 2$ with remainder $0$:
$$x^3 - 3x^2 + 4 = (x - 2)(x^2 - x - 2).$$

**Method: synthetic (inspection) division** for a divisor $x - a$ is faster once you are confident: list the coefficients of $f(x)$ in descending order; bring down the leading coefficient; multiply by $a$ and add to the next coefficient; continue. For $f(x) = x^3 - 3x^2 + 0x + 4$ and $a = 2$: bring down $1$; $1 \times 2 + (-3) = -1$; $-1 \times 2 + 0 = -2$; $-2 \times 2 + 4 = 0$. The quotient is $x^2 - x - 2$ and the remainder is $0$.

### 4. The remainder theorem

If $f(x)$ is divided by $(x - a)$, the remainder is $f(a)$.

Reason: in $f(x) = (x - a)q(x) + r$, substitute $x = a$; the bracket vanishes and $f(a) = r$.

So you can find a remainder without dividing: divide $f(x) = 2x^3 - x + 5$ by $(x - 3)$ gives remainder $f(3) = 54 - 3 + 5 = 56$. For a divisor $(ax + b)$, the remainder is $f\!\left(-\frac{b}{a}\right)$: divide by $(2x - 1)$ gives remainder $f\!\left(\frac{1}{2}\right)$.

### 5. The factor theorem

**Factor theorem:** $(x - a)$ is a factor of $f(x)$ if and only if $f(a) = 0$. More generally, $(ax + b)$ is a factor of $f(x)$ if and only if $f\!\left(-\frac{b}{a}\right) = 0$.

It is the remainder theorem with remainder zero. Steps to use it:

1. Choose a value of $a$ from the factors of the constant term (for integer coefficients).
2. Evaluate $f(a)$ by substitution. Show the substitution clearly.
3. If $f(a) = 0$, state "$f(a) = 0$, so $(x - a)$ is a factor".
4. If $f(a) \ne 0$, it is not a factor (it is the remainder).
5. Once one factor is known, divide to get the quadratic factor and factorise it fully.

Example: $f(x) = x^3 - 3x^2 - 4x + 12$. Test $x = 2$: $f(2) = 8 - 12 - 8 + 12 = 0$, so $(x - 2)$ is a factor. Dividing gives $x^2 - x - 6$, so $f(x) = (x - 2)(x - 3)(x + 2)$.

### 6. Finding unknown constants

If a question says $(x - a)$ is a factor of a polynomial containing an unknown constant, set $f(a) = 0$ and solve. If it gives both a factor and a remainder, use two equations: $f(a) = 0$ and $f(b) = \text{remainder}$.

Example: $f(x) = x^3 + kx - 6$ has $(x - 2)$ as a factor. Then $f(2) = 8 + 2k - 6 = 0$, so $2k = -2$ and $k = -1$.

### 7. Solving polynomial equations

Use the factor theorem to find one linear factor, divide to get the remaining factor, then solve each factor $= 0$. A cubic with a repeated factor such as $(x - 1)^2(x + 4) = 0$ has roots $x = 1$ (repeated) and $x = -4$. Check each root by substitution when a question asks you to verify a solution.

## Key terms

| Term | Meaning |
| --- | --- |
| Polynomial | A sum of terms $a x^n$ with whole-number powers $n \ge 0$ |
| Degree | The highest power of $x$ in the polynomial |
| Coefficient | The number multiplying a power of $x$ |
| Leading coefficient | The coefficient of the highest power |
| Factor | An expression that divides the polynomial exactly |
| Quotient | The result of a polynomial division, ignoring the remainder |
| Remainder | What is left after division; has lower degree than the divisor |
| Remainder theorem | Dividing by $(x - a)$ leaves remainder $f(a)$ |
| Factor theorem | $(x - a)$ is a factor of $f(x)$ exactly when $f(a) = 0$ |
| Root | A value of $x$ with $f(x) = 0$ |
| Repeated factor | A factor appearing more than once, e.g. $(x - 1)^2$ |
| Synthetic division | Short division method for a linear divisor $x - a$ |

## Worked examples

### Example 1: factor theorem and full factorisation (4 marks)

Show that $(x - 2)$ is a factor of $f(x) = x^3 - 3x^2 - 4x + 12$ and hence factorise $f(x)$ completely.

1. Substitute $x = 2$: $f(2) = 8 - 12 - 8 + 12 = 0$. (M1)
2. Since $f(2) = 0$, $(x - 2)$ is a factor by the factor theorem. (A1)
3. Divide: $f(x) = (x - 2)(x^2 - x - 6)$. (M1)
4. Factorise the quadratic: $x^2 - x - 6 = (x - 3)(x + 2)$, so $f(x) = (x - 2)(x - 3)(x + 2)$. (A1)

### Example 2: remainder without dividing (2 marks)

Find the remainder when $f(x) = 2x^3 - x + 5$ is divided by $(x - 3)$.

1. Remainder theorem: the remainder is $f(3)$. (M1)
2. $f(3) = 2(27) - 3 + 5 = 56$. (A1)

### Example 3: finding an unknown constant (3 marks)

The polynomial $f(x) = x^3 + kx^2 - 4x + 6$ has $(x + 1)$ as a factor. Find $k$ and the other factor.

1. $(x + 1) = (x - (-1))$ a factor means $f(-1) = 0$. (B1)
2. $f(-1) = -1 + k + 4 + 6 = k + 9 = 0$, so $k = -9$. (M1, A1)
3. $f(x) = x^3 - 9x^2 - 4x + 6 = (x + 1)(x^2 - 10x + 6)$.

### Example 4: solving a cubic (3 marks)

Solve $x^3 - 2x^2 - 5x + 6 = 0$.

1. Try $x = 1$: $1 - 2 - 5 + 6 = 0$, so $(x - 1)$ is a factor. (M1)
2. Divide: $x^3 - 2x^2 - 5x + 6 = (x - 1)(x^2 - x - 6)$. (M1)
3. $x^2 - x - 6 = (x - 3)(x + 2)$, so the roots are $x = 1$, $x = 3$, $x = -2$. (A1)

## Exam technique and mark-scheme wording

- "Show that $(x - a)$ is a factor" — write the substitution and the value: "$f(2) = 8 - 12 - 8 + 12 = 0$, so $(x - 2)$ is a factor". The final sentence is needed for the mark.
- "Hence…" means use the result just found. For a cubic, take out the factor you were given, then factorise the quadratic. Do not restart with a new method.
- "Find the remainder when $f(x)$ is divided by $(ax + b)$" — substitute $x = -\frac{b}{a}$; show the substitution.
- "Fully factorise" means give linear factors where possible, not a linear factor times a quadratic that still factorises.
- If a cubic has a repeated root, state it as a repeated factor, e.g. $(x - 1)^2(x + 4)$.
- For "find the values of the constants", set up one equation per piece of information (factor gives $f(a) = 0$; remainder gives $f(b) = r$) and solve simultaneously.
- When checking a division, multiply back: $(x - 2)(x^2 - x - 2) = x^3 - 3x^2 + 4$.
- A "show that" question gives the answer, so all the marks are in the working; do not just state the answer.

## Common examiner mistakes

1. Writing "$f(2) = 0$" without showing the substitution. Correct: show every term, e.g. $8 - 12 - 8 + 12 = 0$.
2. Sign slip when the factor is $(x + 1)$: substituting $x = +1$ instead of $x = -1$. Correct: $(x + 1) = (x - (-1))$, so test $x = -1$.
3. Using the factor theorem for $(2x - 1)$ with $x = 1$. Correct: test $x = \frac{1}{2}$.
4. Stopping at $(x - 2)(x^2 - x - 6)$ for "fully factorise". Correct: $(x - 2)(x - 3)(x + 2)$.
5. Wrong sign on the remainder theorem for $(ax + b)$. Correct: remainder is $f(-b/a)$, e.g. $f(1/2)$ for $2x - 1$.
6. Forgetting that a repeated root counts twice (e.g. $(x - 1)^2(x + 4)$ has double root $x = 1$).
7. Dividing incorrectly by not subtracting the whole product in long division. Correct: subtract the full product, change all signs.
8. Assuming a polynomial of degree 3 always has three distinct real roots. Correct: it may have a repeated root or only one real root.

## Self-check quiz

1. State the degree, leading coefficient and constant term of $f(x) = 4x^3 - x^2 + 7$.
2. Expand $(x + 3)(x^2 - 2x + 1)$ and collect like terms.
3. Find the remainder when $x^3 + 2x^2 - 5x + 1$ is divided by $(x - 2)$.
4. Show that $(x - 3)$ is a factor of $x^3 - 4x^2 - 3x + 18$, and factorise the cubic fully.
5. $f(x) = x^3 + ax^2 + 3x - 10$ has $(x - 1)$ as a factor. Find $a$.
6. Find the remainder when $f(x) = 9x^2 - 4x + 2$ is divided by $(3x + 1)$.
7. Divide $2x^3 + x^2 - 8x + 5$ by $(x - 1)$ and state the quotient and remainder.
8. Explain why the factor theorem is a special case of the remainder theorem.

```youtube
id: lyMwX8_QZIc
title: A-Level Maths: B6-11 [Polynomials: Introducing the Factor Theorem]
channel: TLMaths
```

## Self-check answers

1. Degree $3$; leading coefficient $4$; constant term $7$.
2. $x(x^2 - 2x + 1) + 3(x^2 - 2x + 1) = x^3 - 2x^2 + x + 3x^2 - 6x + 3 = x^3 + x^2 - 5x + 3$.
3. Remainder $= f(2) = 8 + 8 - 10 + 1 = 7$.
4. $f(3) = 27 - 36 - 9 + 18 = 0$, so $(x - 3)$ is a factor (M1, A1). Dividing gives $x^2 - x - 6 = (x - 3)(x + 2)$, so $f(x) = (x - 3)^2(x + 2)$.
5. $f(1) = 1 + a + 3 - 10 = a - 6 = 0$, so $a = 6$.
6. Remainder $= f(-\frac{1}{3}) = 9(\frac{1}{9}) - 4(-\frac{1}{3}) + 2 = 1 + \frac{4}{3} + 2 = \frac{13}{3}$.
7. $f(1) = 2 + 1 - 8 + 5 = 0$, so $(x - 1)$ is a factor; $2x^3 + x^2 - 8x + 5 = (x - 1)(2x^2 + 3x - 5)$, so quotient $2x^2 + 3x - 5$ and remainder $0$.
8. The remainder theorem says the remainder on dividing by $(x - a)$ is $f(a)$. If $f(a) = 0$, the remainder is $0$, which means the division is exact and $(x - a)$ is a factor.
