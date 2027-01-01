**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B2.

## What you need to know

**Analogy:** a complex number is like a point on a map with two directions: an east–west distance $x$ and a north–south distance $y$. You cannot add the two distances into one number, so you keep them as a pair and give the whole pair one label $z$.

### 1. What a complex number is

The ordinary real numbers have no square root of a negative number. We fix this by introducing the **imaginary unit** $i$, defined by

$$i^2 = -1.$$

A **complex number** is a number of the form $z = x + iy$, where $x$ and $y$ are real numbers.
- $x$ is the **real part**, written $\operatorname{Re} z = x$.
- $y$ is the **imaginary part**, written $\operatorname{Im} z = y$. Note that $\operatorname{Im} z$ is a real number (it is the coefficient of $i$, not $i$ itself).

Two complex numbers are **equal** only when their real parts are equal and their imaginary parts are equal:

$$a + bi = c + di \iff a = c \text{ and } b = d.$$

The real numbers sit inside the complex numbers: $3$ is $3 + 0i$. The set of all complex numbers is written $\mathbb{C}$.

### 2. Powers of $i$

From $i^2 = -1$:
- $i^3 = i^2 \cdot i = -i$,
- $i^4 = (i^2)^2 = (-1)^2 = 1$.

So the powers of $i$ repeat every four: $i, -1, -i, 1, \ldots$ To simplify $i^n$, write $n = 4k + r$ with remainder $r = 0,1,2,3$; then $i^n = i^r$.

### 3. Adding and subtracting

Collect real parts and imaginary parts separately:

$$(a + bi) + (c + di) = (a+c) + (b+d)i,$$

$$(a + bi) - (c + di) = (a-c) + (b-d)i.$$

### 4. Multiplying

Expand the brackets as usual, then replace every $i^2$ by $-1$:

$$(a + bi)(c + di) = ac + adi + bci + bdi^2 = (ac - bd) + (ad + bc)i.$$

### 5. The conjugate and dividing

The **complex conjugate** of $z = x + iy$ is $\bar z = x - iy$ (change the sign of the imaginary part). The key fact is

$$z\bar z = (x+iy)(x-iy) = x^2 - i^2y^2 = x^2 + y^2,$$

which is a real, positive number (zero only when $z = 0$).

To divide by a complex number, multiply top and bottom by the conjugate of the denominator so the denominator becomes real:

$$\frac{a+bi}{c+di} = \frac{(a+bi)(c-di)}{(c+di)(c-di)} = \frac{(ac+bd) + (bc-ad)i}{c^2+d^2}.$$

This is the standard method; the formula itself does not need to be memorised, only the method "multiply by the conjugate".

### 6. Solving quadratic equations

For a quadratic $z^2 + pz + q = 0$ with real coefficients and negative discriminant, complete the square (or use the formula) and write the negative square root using $i$:

$$(z + \tfrac{p}{2})^2 = \tfrac{p^2}{4} - q < 0 \implies z = -\tfrac{p}{2} \pm i\sqrt{q - \tfrac{p^2}{4}}.$$

For example $z^2 - 4z + 13 = 0$: $(z-2)^2 = -9$, so $z - 2 = \pm 3i$ and $z = 2 \pm 3i$.

### 7. Finding unknown real numbers

If an equation such as $(a+bi)(3-i) = 7+11i$ has real unknowns $a$ and $b$, expand, use $i^2=-1$, then equate real parts and equate imaginary parts. This gives two simultaneous equations in $a$ and $b$.

## Key terms

| Term | Meaning |
| --- | --- |
| Complex number | A number of the form $x+iy$ with $x, y$ real |
| Imaginary unit $i$ | The number with $i^2 = -1$ |
| $\operatorname{Re} z$ | Real part of $z = x+iy$, equal to $x$ |
| $\operatorname{Im} z$ | Imaginary part of $z = x+iy$, equal to $y$ |
| $\mathbb{C}$ | The set of all complex numbers |
| Complex conjugate $\bar z$ | For $z = x+iy$, the number $\bar z = x-iy$ |
| Modulus $\lvert z \rvert$ | Distance from the origin, $\sqrt{x^2+y^2}$ |
| Purely imaginary | A complex number with real part $0$, e.g. $3i$ |
| Equating real and imaginary parts | Setting real parts equal and imaginary parts equal in an identity |
| Root of an equation | A value of $z$ that makes the equation true |

## Worked examples

### Example 1: multiply two complex numbers

Expand and simplify $(3 + 2i)(4 - 5i)$, giving the answer in the form $x + iy$.

1. Expand the brackets: $3 \times 4 + 3 \times (-5i) + 2i \times 4 + 2i \times (-5i)$ (M1).
2. This gives $12 - 15i + 8i - 10i^2$.
3. Use $i^2 = -1$, so $-10i^2 = +10$ (M1).
4. Collect real and imaginary parts: $(12 + 10) + (-15 + 8)i = 22 - 7i$ (A1).

Answer: $22 - 7i$.

### Example 2: divide two complex numbers

Express $\dfrac{7 + i}{2 - 3i}$ in the form $x + iy$.

1. The conjugate of $2 - 3i$ is $2 + 3i$. Multiply top and bottom by it (M1):
   $$\frac{(7+i)(2+3i)}{(2-3i)(2+3i)}.$$
2. Denominator: $(2-3i)(2+3i) = 2^2 + 3^2 = 13$ (M1).
3. Numerator: $14 + 21i + 2i + 3i^2 = 14 + 23i - 3 = 11 + 23i$ (M1).
4. Write as two fractions (A1): $\dfrac{11}{13} + \dfrac{23}{13}i$.

Answer: $\dfrac{11}{13} + \dfrac{23}{13}i$ (about $0.846 + 1.769i$).

### Example 3: solve a quadratic equation

Solve $z^2 - 4z + 13 = 0$, giving your answers in the form $x \pm iy$.

1. Complete the square: $(z - 2)^2 - 4 + 13 = 0$, so $(z-2)^2 = -9$ (M1).
2. Take square roots, writing $\sqrt{-9} = 3i$: $z - 2 = \pm 3i$ (M1).
3. So $z = 2 \pm 3i$ (A1).

Check: $(2+3i)^2 - 4(2+3i) + 13 = (4 + 12i - 9) - 8 - 12i + 13 = 0$. The two roots are conjugates.

### Example 4: find real unknowns

Given that $(a + bi)(3 - i) = 7 + 11i$, where $a$ and $b$ are real, find $a$ and $b$.

1. Expand the left side (M1): $3a - ai + 3bi - bi^2 = (3a + b) + (3b - a)i$.
2. Equate real parts: $3a + b = 7$ (M1).
3. Equate imaginary parts: $-a + 3b = 11$ (M1).
4. From the first equation $b = 7 - 3a$. Substitute: $-a + 3(7-3a) = 11$, so $-10a + 21 = 11$ and $a = 1$ (M1).
5. Then $b = 7 - 3 = 4$ (A1).

Check: $(1 + 4i)(3 - i) = 3 - i + 12i - 4i^2 = 7 + 11i$. Answer: $a = 1$, $b = 4$.

### Example 5: simplify a power of $i$

Simplify $i^{23}$.

1. Divide 23 by 4: $23 = 4 \times 5 + 3$ (M1).
2. So $i^{23} = (i^4)^5 \cdot i^3 = 1^5 \cdot (-i) = -i$ (A1).

Answer: $-i$.

## Exam technique and mark-scheme wording

- "Write in the form $x + iy$" or "Find $z$ in the form $a + bi$" means the final answer must be split into its real and imaginary parts with $i$ separate. Do not leave an answer as a single unsimplified fraction such as $\frac{11+23i}{13}$ when the form is demanded: split it into $\frac{11}{13} + \frac{23}{13}i$.
- Dividing: the method mark is for multiplying numerator and denominator by the conjugate. Write the conjugate explicitly. Using the formula $\frac{ac+bd}{c^2+d^2} + \frac{bc-ad}{c^2+d^2}i$ without showing the conjugate is allowed if it is clearly applied correctly.
- Solving quadratics with no real roots: method marks come from completing the square (or correct use of the formula) and from writing $\sqrt{\text{negative}} = i\sqrt{\text{positive}}$. Leave the answer exact in the form $x \pm iy$.
- "Given that ... where $a$ and $b$ are real" signals that you must equate real and imaginary parts and form two equations. Show both equations for the method mark.
- Use "$\operatorname{Re}$" and "$\operatorname{Im}$" or state "real part" and "imaginary part" in words. AQA accepts both.
- "Hence" means use the previous part; "show that" means every step must be justified and the final line must match the given result exactly.
- AO2 marks often come from explaining why the two roots of a real quadratic are conjugates, or from checking a value by substitution.

## Common examiner mistakes

1. Writing $\operatorname{Im}(5 - 2i) = -2i$. The imaginary part is the real number $-2$; the $-2i$ is the imaginary term.
2. Treating $i^2$ as $+1$ when expanding, e.g. writing $(2+i)(3+i) = 7 + 5i$. Correct: $6 + 2i + 3i + i^2 = 6 + 5i - 1 = 5 + 5i$. Always replace $i^2$ by $-1$ and keep track of its sign.
3. Forgetting to multiply the denominator by the same conjugate as the numerator. Both must be multiplied, or the value changes.
4. Writing $\sqrt{-9} = -3$ or leaving $\sqrt{-9}$ unsimplified. Correct: $\sqrt{-9} = 3i$.
5. Equating coefficients of $i$ incorrectly, e.g. writing $3a + b = 7$ and $3b + a = 11$ (sign error). From $-a + 3b = 11$ the coefficient of $i$ on the left is $3b - a$, not $3b + a$.
6. Writing a repeated root or a real answer where two complex roots exist. A real quadratic with negative discriminant has two conjugate non-real roots.
7. Using a decimal approximation when the question asks for an exact answer. Keep surds and fractions.
8. Confusing $z$ with $\bar z$ when dividing: the conjugate of $c + di$ is $c - di$ (change the sign of the imaginary term only, never the real one).

## Self-check quiz

1. Simplify $(5 - 2i) + (3 + 7i)$.
2. Multiply $(2 + 5i)(3 - 4i)$, giving your answer in the form $x + iy$.
3. Simplify $i^7$.
4. Express $\dfrac{4 + 2i}{1 - 2i}$ in the form $x + iy$.
5. Solve $z^2 - 6z + 13 = 0$.
6. Given $z = 5 - 2i$, find (a) $z + \bar z$ and (b) $z\bar z$.
7. Given that $(a + bi)(3 - i) = 7 + 11i$ with $a, b$ real, find $a$ and $b$.
8. Find the quadratic equation with real coefficients whose roots are $1 \pm 2i$.

```youtube
id: 3Yw--3L7bCg
title: Complex Numbers : Addition, Subtraction and Multiplication : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $(5 + 3) + (-2 + 7)i = 8 + 5i$ (1 mark).
2. $6 - 8i + 15i - 20i^2 = 6 - 8i + 15i + 20 = 26 + 7i$ (M1 for expansion, A1 for answer).
3. $7 = 4 \times 1 + 3$, so $i^7 = i^3 = -i$ (1 mark).
4. $\dfrac{(4+2i)(1+2i)}{(1-2i)(1+2i)} = \dfrac{4 + 8i + 2i + 4i^2}{1 + 4} = \dfrac{0 + 10i}{5} = 0 + 2i$ (M1 conjugate, M1 numerator, A1 answer $= 2i$).
5. $(z-3)^2 = -4$, so $z - 3 = \pm 2i$ and $z = 3 \pm 2i$ (M1, A1).
6. (a) $\bar z = 5 + 2i$, so $z + \bar z = 10$ (1 mark). (b) $z\bar z = 5^2 + 2^2 = 29$ (1 mark).
7. $(3a + b) + (3b - a)i = 7 + 11i$, so $3a + b = 7$ and $-a + 3b = 11$ (M1). Solving gives $a = 1$, $b = 4$ (A1, A1).
8. Sum of roots $= 2$, product $= (1)^2 + 2^2 = 5$, so $z^2 - 2z + 5 = 0$ (M1, A1).
