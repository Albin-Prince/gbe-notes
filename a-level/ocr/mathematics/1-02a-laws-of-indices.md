**Specification:** OCR A Level Mathematics A H240 — 1.02a Laws of indices (Algebra and functions).

## What you need to know

An **index** (also called a **power** or **exponent**) is the small number written above and to the right of a number or letter. In $a^n$, the letter $a$ is the **base** and $n$ is the index: $a^n$ means $a$ multiplied by itself $n$ times. At A level the index does not have to be a positive whole number: it can be zero, negative, or a fraction such as $\frac{2}{3}$. The laws below let you rewrite such expressions quickly and are used in every algebra, calculus and logarithms question.

**Analogy:** index laws are bookkeeping for repeated multiplication. Multiplying powers of the same base is just adding up how many copies of the base appear, so you add the indices. A negative index is a label that says "this factor belongs on the other side of the fraction bar".

### 1. What the notation means

- $a^1=a$, $a^2=a\times a$, $a^3=a\times a\times a$, and so on.
- $a$ is the **base**; the index $n$ counts how many copies of $a$ are multiplied together.
- The index laws are valid for any rational indices $m$ and $n$ for which the expressions are defined.

### 2. The laws of indices, with conditions

1. **Multiplication (same base):** $a^m\times a^n=a^{m+n}$.
2. **Division (same base):** $\dfrac{a^m}{a^n}=a^{m-n}$ for $a\neq0$.
3. **Power of a power:** $(a^m)^n=a^{mn}$.
4. **Power of a product or quotient:** $(ab)^n=a^nb^n$ and $\left(\dfrac{a}{b}\right)^n=\dfrac{a^n}{b^n}$ for $b\neq0$.
5. **Zero index:** $a^0=1$ for $a\neq0$. Reason: $a^n\div a^n=1$ and the division law gives $a^{n-n}=a^0$.
6. **Negative index:** $a^{-n}=\dfrac{1}{a^n}$ for $a\neq0$, and $\left(\dfrac{a}{b}\right)^{-n}=\left(\dfrac{b}{a}\right)^n$.
7. **Fractional index:** $a^{1/n}=\sqrt[n]{a}$, and $a^{m/n}=\left(\sqrt[n]{a}\right)^m=\sqrt[n]{a^m}$.
   For real values, if $n$ is even then $a\ge0$ is required; if $n$ is odd, $a$ may be negative (for example $(-8)^{1/3}=-2$).

Two special cases you will meet constantly are $a^{1/2}=\sqrt{a}$ and $a^{-1}=\dfrac{1}{a}$.

### 3. Why the laws work

- **Multiplication:** $a^m a^n$ writes $m$ copies of $a$ followed by $n$ more copies, so there are $m+n$ copies: $a^{m+n}$.
- **Power of a power:** $(a^m)^n$ means $n$ brackets, each holding $m$ copies of $a$, so $mn$ copies in total.
- **Negative index:** $a^{-n}$ combined with $a^n$ gives $a^{n-n}=a^0=1$, so $a^{-n}$ and $a^n$ multiply to $1$; that is why $a^{-n}$ is the reciprocal of $a^n$.

### 4. Using indices in algebra

Work through an expression in this order:

1. Deal with the numbers (coefficients) separately from the letters.
2. Apply the product, quotient and power laws to each letter, adding or subtracting indices.
3. Rewrite any negative index as a positive one in a fraction, unless the question asks for a particular form.

Example: $\dfrac{6x^5y^3}{2x^2y^5}=3x^{5-2}y^{3-5}=3x^3y^{-2}=\dfrac{3x^3}{y^2}$.

Example: $(2x^2)^3=2^3(x^2)^3=8x^6$. The coefficient is raised to the power as well as the letter.

### 5. Solving equations that involve indices

1. Write each side as a power of the **same** base (for example $8=2^3$, $9=3^2$, $\frac{1}{8}=2^{-3}$, $\sqrt[3]{x}=x^{1/3}$).
2. Use the rule: if $a^X=a^Y$ with $a>0$ and $a\neq1$, then $X=Y$.
3. Solve the resulting equation in the index.
4. Check the answer in the original equation.

Example: $2^x=\frac{1}{8}$ becomes $2^x=2^{-3}$, so $x=-3$.

Example: $4^{x+1}=8^{x-1}$ becomes $2^{2x+2}=2^{3x-3}$, so $2x+2=3x-3$ and $x=5$. Check: $4^6=4096$ and $8^4=4096$.

Example: $9^x=\frac{1}{3}$ becomes $3^{2x}=3^{-1}$, so $2x=-1$ and $x=-\frac12$.

### 6. Indices and surds

The fractional-index form and the surd form are two ways of writing the same thing:

- $x^{1/2}=\sqrt{x}$, $x^{3/2}=x\sqrt{x}$, $x^{-1/2}=\dfrac{1}{\sqrt{x}}$.
- In general $x^{p/q}=\sqrt[q]{x^p}$; taking the root first usually keeps the numbers small, so $8^{2/3}=(2^3)^{2/3}=2^2=4$.

## Key terms

| Term | Meaning |
| --- | --- |
| Base | The number or letter being raised to a power, as $a$ in $a^n$ |
| Index (power, exponent) | The number that says how many times the base is multiplied by itself |
| Reciprocal | $a^{-n}$ is the reciprocal of $a^n$; $a^{-n}=\frac{1}{a^n}$ |
| Rational index | An index written as a fraction, $m/n$; equals $\sqrt[n]{a^m}$ |
| Root | The number that gives $a$ when raised to the power $n$, written $\sqrt[n]{a}$ |
| Coefficient | The number in front of a letter term, as $6$ in $6x^5$ |
| Equivalent expressions | Different index forms with the same value, e.g. $x^{1/2}=\sqrt{x}$ |
| Domain restriction | A value the base cannot take, such as $a\neq0$ for $a^0$ and $a\ge0$ for $\sqrt{a}$ |

## Worked examples

### Example 1: simplifying a fractional power (2 marks)

Evaluate $27^{-2/3}$ without a calculator.

1. Write $27=3^3$, so $27^{-2/3}=(3^3)^{-2/3}=3^{-2}$ (M1).
2. $3^{-2}=\dfrac{1}{9}$ (A1).

### Example 2: simplifying an algebraic expression (3 marks)

Simplify $\dfrac{8x^7}{4x^3}\times(x^2)^3$, giving your answer with positive indices.

1. Divide the numbers and subtract the indices: $\frac{8}{4}x^{7-3}=2x^4$ (M1).
2. $(x^2)^3=x^6$, so the product is $2x^4\times x^6$ (M1).
3. $=2x^{10}$ (A1).

### Example 3: solving an equation with indices (3 marks)

Solve $3^{2x+1}=9^{x-1}$.

1. $9=3^2$, so the right side is $(3^2)^{x-1}=3^{2x-2}$ (M1).
2. Equate indices: $2x+1=2x-2$ (M1).
3. This gives $1=-2$, which is impossible, so there is no solution (A1).

### Example 4: negative indices with a fraction (2 marks)

Simplify $\left(\dfrac{16}{81}\right)^{-3/4}$.

1. Take the reciprocal and use $16=2^4$, $81=3^4$: $\left(\frac{81}{16}\right)^{3/4}=\frac{(3^4)^{3/4}}{(2^4)^{3/4}}$ (M1).
2. $=\dfrac{3^3}{2^3}=\dfrac{27}{8}$ (A1).

## Exam technique and mark-scheme wording

- Show the index law you use in a line of working; method marks (M1) are given for the law applied correctly, even if the arithmetic slips.
- When a question says "give your answer in the form $a^k$" or "with positive indices", do not stop before you reach that form.
- "Without a calculator" means write the base as a power of a small prime first, then apply the fractional and negative laws.
- "Solve" needs a numerical value of $x$ (or the stated variable), not just a simplified index expression. "Show that" needs every intermediate line.
- For "explain why $a^0=1$", refer to $a^n/a^n=1$ and the subtraction law; a statement alone does not earn the reasoning mark.
- Check by substitution where the equation is simple: $2^{-3}=\frac18$ confirms $x=-3$.

## Common examiner mistakes

1. Writing $(2x)^3=2x^3$. Correct: the power applies to the coefficient too, so $(2x)^3=8x^3$.
2. Adding the bases as well as the indices: saying $2^3\times2^4=4^7$. Correct: only the indices add, so $2^3\times2^4=2^7$.
3. Using the negative-index law on a sum: writing $(a+b)^{-1}=a^{-1}+b^{-1}$. Correct: $a^{-n}=\frac{1}{a^n}$ applies to a product or a whole bracket: $(a+b)^{-1}=\frac{1}{a+b}$.
4. Putting a fractional power as $\sqrt[m]{a^n}$ with $m$ and $n$ swapped: writing $8^{2/3}=\sqrt[2]{8^3}$. Correct: $a^{m/n}=\sqrt[n]{a^m}$, so $8^{2/3}=\sqrt[3]{8^2}$.
5. Causing a sign error in a fractional index of a negative base: $(-8)^{2/3}$. Correct: the cube root of $-8$ exists, $(-8)^{2/3}=4$, but $(-4)^{1/2}$ has no real value.
6. Forgetting that $a^0=1$ only when $a\neq0$; $0^0$ is undefined.
7. Writing $x^{-1}=-x$. Correct: $x^{-1}=\frac{1}{x}$; the minus sign in the index means reciprocal, not a negative value.
8. Squaring to remove a square root, then not checking: extra roots can appear. Correct: check every candidate in the original equation.

## Self-check quiz

1. Evaluate $16^{3/4}$.
2. Simplify $\dfrac{(3x^2)^2}{9x^3}$.
3. Write $\dfrac{2}{x^3}$ using a negative index.
4. Solve $5^{2x}=\frac{1}{25}$.
5. Solve $2^{x+1}=8^{x-2}$.
6. Express $\sqrt[3]{x^2}$ in index form.
7. Evaluate $\left(\dfrac{4}{25}\right)^{-1/2}$.
8. Explain why $a^0=1$ for $a\neq0$.

```youtube
id: HlPnLOPmapE
title: A-Level Maths: B1-01 [Indices: The Laws of Indices]
channel: TLMaths
```

## Self-check answers

1. $16^{3/4}=(2^4)^{3/4}=2^3=8$ (M1 for $2^4$, A1).
2. $(3x^2)^2=9x^4$, so $\frac{9x^4}{9x^3}=x$ (M1 for $9x^4$, A1).
3. $\frac{2}{x^3}=2x^{-3}$ (1 mark).
4. $5^{2x}=5^{-2}$, so $2x=-2$ and $x=-1$ (M1 for $5^{-2}$, A1).
5. $2^{x+1}=2^{3x-6}$, so $x+1=3x-6$, $2x=7$, $x=\frac{7}{2}$ (M1 for same base, A1).
6. $\sqrt[3]{x^2}=x^{2/3}$ (1 mark).
7. $\left(\frac{4}{25}\right)^{-1/2}=\left(\frac{25}{4}\right)^{1/2}=\frac{5}{2}$ (M1 for reciprocal, A1).
8. For $a\neq0$, $a^n\div a^n=1$; the division law gives $a^{n-n}=a^0$, so $a^0=1$ (1 mark for the two equal expressions, 1 mark for the law).
