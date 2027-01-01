**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B3.

## What you need to know

**Analogy:** a real polynomial equation behaves like a mirror standing on the real axis. Whatever non-real root you find above the axis, its mirror image below the axis (the conjugate) is a root too. Real roots sit on the mirror itself, so they come alone.

### 1. The complex conjugate

For $z = x + iy$ the **complex conjugate** is $\bar z = x - iy$. It is the reflection of $z$ in the real axis of the Argand diagram.

Key properties for any complex numbers $z$ and $w$:
1. $\overline{z + w} = \bar z + \bar w$,
2. $\overline{z - w} = \bar z - \bar w$,
3. $\overline{zw} = \bar z \cdot \bar w$,
4. $\overline{\left(\frac{z}{w}\right)} = \frac{\bar z}{\bar w}$ (for $w \neq 0$),
5. $\overline{\bar z} = z$,
6. $z\bar z = x^2 + y^2 = \lvert z \rvert^2$, a non-negative real number.

Also, a number equals its conjugate only when it is real: $z = \bar z \iff z \in \mathbb{R}$.

### 2. The conjugate root theorem (for real polynomials)

Let $p(z) = a_nz^n + a_{n-1}z^{n-1} + \cdots + a_0$ have **real** coefficients. Then for every complex $z$,

$$p(\bar z) = \overline{p(z)}.$$

*Why?* Each term is $\overline{a_kz^k} = a_k\bar z^k$ because $a_k$ is real, and $\overline{u+v} = \bar u + \bar v$; so replacing $z$ by $\bar z$ conjugates the whole sum.

Now suppose $\alpha$ is a root: $p(\alpha) = 0$. Then $p(\bar\alpha) = \overline{p(\alpha)} = \bar 0 = 0$. So:

**If $\alpha$ is a non-real root of a polynomial with real coefficients, then $\bar\alpha$ is also a root.**

Consequences:
1. For a quadratic with real coefficients, the two roots are either both real or a conjugate pair $\alpha \pm i\beta$. (Negative discriminant gives the conjugate pair.)
2. Non-real roots of a real polynomial always come in **conjugate pairs**. Therefore the number of non-real roots is even.
3. A real **cubic** has at least one real root (3 roots; a non-real pair uses 2, leaving 1; or all 3 are real).
4. A real **quartic** has 0, 2 or 4 real roots. A quartic with no real roots may have two conjugate pairs.
5. If $\alpha = a + ib$ is a root, then both $(z - \alpha)$ and $(z - \bar\alpha)$ are factors, so their product is a real quadratic factor:
   $$(z - \alpha)(z - \bar\alpha) = z^2 - 2az + (a^2 + b^2).$$

### 3. Method: find all roots of a real cubic or quartic

1. Check the coefficients are real. If a non-real root $\alpha$ is given, state that $\bar\alpha$ is also a root.
2. Form the real quadratic factor $z^2 - 2(\operatorname{Re}\alpha)z + \lvert\alpha\rvert^2$.
3. Divide the polynomial by this factor (by inspection, equating coefficients or long division) to get the remaining factor (a linear factor for a cubic, a quadratic for a quartic).
4. Solve the remaining factor for the last root(s).
5. Check: the sum of the roots must equal $-\frac{\text{coefficient of }z^{n-1}}{\text{coefficient of }z^n}$.

### 4. Method: find unknown real coefficients

If the polynomial is $z^3 + az^2 + bz + c$ with real $a, b, c$ and one non-real root $\alpha$ is given, use (in order):
1. Write the quadratic factor $z^2 - 2(\operatorname{Re}\alpha)z + \lvert\alpha\rvert^2$.
2. For a cubic, write $p(z) = (z^2 - 2(\operatorname{Re}\alpha)z + \lvert\alpha\rvert^2)(z - r)$ where $r$ is the real root.
3. Compare the constant term to find $r$ (constant term $= -r \cdot \lvert\alpha\rvert^2$ for this form with leading coefficient 1).
4. Expand or compare coefficients to get $a$ and $b$.
5. For quartics with two given non-real roots, multiply the two real quadratic factors.

## Key terms

| Term | Meaning |
| --- | --- |
| Complex conjugate $\bar z$ | For $z = x+iy$, the number $x - iy$ |
| Conjugate root theorem | A real polynomial with root $\alpha$ also has root $\bar\alpha$ |
| Real polynomial | A polynomial whose coefficients are all real numbers |
| Conjugate pair | Two roots of the form $a \pm ib$ with $b \neq 0$ |
| Conjugate quadratic factor | $(z-\alpha)(z-\bar\alpha) = z^2 - 2az + a^2+b^2$ |
| Real root | A root that is a real number (sits on the real axis) |
| Factor theorem | $z = c$ is a root of $p(z)$ iff $(z-c)$ is a factor |
| Leading coefficient | The coefficient of the highest power of $z$ |
| Sum of roots | For $a_nz^n + \cdots$, the sum is $-a_{n-1}/a_n$ |
| Pairwise product of roots | For a cubic $z^3 + az^2 + bz + c$, the sum of pairwise products is $b$ |
| Polynomial division | Splitting a polynomial by a factor to find the remaining factor(s) |
| Multiplicity | How many times a root repeats (a root counted twice) |

## Worked examples

### Example 1: solving a cubic with one complex root

The cubic $p(z) = z^3 - 3z^2 + 7z - 5$ has a root $z = 1 + 2i$. Find all the roots.

1. The coefficients are real, so $1 - 2i$ is also a root (B1 / explanation mark).
2. Quadratic factor: $z^2 - 2(1)z + (1^2 + 2^2) = z^2 - 2z + 5$ (M1).
3. Divide: try a real root $z = 1$: $p(1) = 1 - 3 + 7 - 5 = 0$, so $(z - 1)$ is a factor (M1).
4. Check the product: $(z^2 - 2z + 5)(z - 1) = z^3 - z^2 - 2z^2 + 2z + 5z - 5 = z^3 - 3z^2 + 7z - 5$ (A1).
5. Roots: $z = 1$, $z = 1 + 2i$, $z = 1 - 2i$. Sum $= 1 + 2 = 3 = -\frac{-3}{1}$, which checks.

### Example 2: find the real coefficients

The cubic $q(z) = z^3 + az^2 + bz + 10$ has real coefficients and $z = -1 + 2i$ is a root. Find $a$, $b$ and all the roots.

1. Conjugate root: $-1 - 2i$ (B1).
2. Quadratic factor: $z^2 - 2(-1)z + ((-1)^2 + 2^2) = z^2 + 2z + 5$ (M1).
3. Write $q(z) = (z^2 + 2z + 5)(z - r)$ for some real root $r$. Comparing constant terms: $5 \times (-r) = 10$, so $r = -2$ (M1).
4. Expand: $(z^2 + 2z + 5)(z + 2) = z^3 + 2z^2 + 2z^2 + 4z + 5z + 10 = z^3 + 4z^2 + 9z + 10$ (M1).
5. So $a = 4$, $b = 9$, roots $z = -2$, $z = -1 \pm 2i$ (A1, A1).

### Example 3: quartic with two conjugate pairs

Find the quartic with real coefficients whose roots are $2 \pm i$ and $1 \pm 3i$, with leading coefficient 1.

1. First pair gives $z^2 - 4z + (2^2 + 1^2) = z^2 - 4z + 5$ (M1).
2. Second pair gives $z^2 - 2z + (1^2 + 3^2) = z^2 - 2z + 10$ (M1).
3. Multiply: $(z^2 - 4z + 5)(z^2 - 2z + 10)$
   $= z^4 - 2z^3 + 10z^2 - 4z^3 + 8z^2 - 40z + 5z^2 - 10z + 50$ (M1).
4. Collect: $z^4 - 6z^3 + 23z^2 - 50z + 50$ (A1).

Check: sum of roots $= 6$, coefficient of $z^3$ is $-6$. Constant $= 5 \times 10 = 50$.

### Example 4: solve a quadratic with conjugate roots

Solve $z^2 + 8z + 25 = 0$.

1. Complete the square: $(z + 4)^2 - 16 + 25 = 0$, so $(z+4)^2 = -9$ (M1).
2. $z + 4 = \pm 3i$ (M1).
3. $z = -4 \pm 3i$ (A1). The roots are a conjugate pair, consistent with real coefficients.

### Example 5: prove a property

Prove that if $z = a + ib$ ($b \neq 0$) is a root of a polynomial with real coefficients, then $z\bar z$ and $z + \bar z$ are real.

1. $z + \bar z = (a+ib) + (a-ib) = 2a$, which is real (M1).
2. $z\bar z = (a+ib)(a-ib) = a^2 + b^2$, which is real (M1).
3. This is why the quadratic factor $(z-z_0)(z-\bar z_0) = z^2 - (z_0+\bar z_0)z + z_0\bar z_0$ has real coefficients (A1).

## Exam technique and mark-scheme wording

- When a non-real root of a real polynomial is given, always start by stating "conjugate is also a root" or by writing the quadratic factor directly. This is usually a B1 mark or part of M1.
- "Find the other roots" of a real cubic given one complex root: the marks are for the conjugate, the quadratic factor $z^2 - 2az + (a^2+b^2)$ with correct signs, the remaining factor/root, and the final list.
- "Given that $z = \alpha$ is a root of $z^3 + az^2 + bz + c = 0$ where $a, b, c$ are real": show the conjugate pair, form the quadratic factor, use the constant term (or coefficient of $z$) to find the real root, then expand to get the unknowns. The words "where $a$ and $b$ are real" are the signal that the conjugate root theorem applies.
- Use exact forms: $-1 \pm 2i$, not $-1 \pm 2.0i$.
- If asked to "show that" a polynomial has a given factor, expand the product and compare term by term; the final line must be the given expression.
- AO2/AO3 wording: "Explain why a cubic with a non-real root must have a real root" — answer: non-real roots occur in conjugate pairs, so they use up an even number of roots; a cubic has an odd number (3), so at least one must be real.
- A quartic with real coefficients can have 0, 2 or 4 real roots; do not assume it must have a real root.

## Common examiner mistakes

1. Giving only the quadratic factor and forgetting to state or find the remaining real root(s). A cubic has 3 roots; a quartic has 4.
2. Getting the sign of the middle term wrong: the factor from $a \pm ib$ is $z^2 - 2az + (a^2+b^2)$, with $-2a$ not $+2a$. For $-1 \pm 2i$ it is $z^2 + 2z + 5$.
3. Writing the constant term as $a^2 - b^2$ instead of $a^2 + b^2$. Check: $(a+ib)(a-ib) = a^2 + b^2$.
4. Using the conjugate root theorem when coefficients are not all real. The theorem needs real coefficients; check the question says "real coefficients" or "where $a, b$ are real".
5. Assuming that if $z$ is a root then $\bar z$ is a root of any equation containing complex numbers, e.g. $z^2 - (1+i)z + i = 0$. Not true here: this equation has coefficient $1+i$ which is not real.
6. Forgetting that a repeated non-real root still counts as a conjugate pair (multiplicity), e.g. $(z^2 - 2z + 2)^2$.
7. Mixing up "root" and "factor": $z = 1 + 2i$ is a root, $(z - 1 - 2i)$ is a factor, $z^2 - 2z + 5$ is the real quadratic factor.
8. Leaving the final answer as a cubic expression when the question asks for the roots as a list.

## Self-check quiz

1. Write down the complex conjugate of $4 - 3i$ and find its product with $4 - 3i$.
2. A cubic has real coefficients and one root $1 - 2i$. Write down the complex conjugate root, and state how many real roots the cubic could have.
3. Solve $z^2 + 8z + 25 = 0$.
4. The cubic $p(z) = z^3 - 5z^2 + 9z - 5$ has root $z = 2 + i$. Find all its roots.
5. Find the quadratic equation with real coefficients whose roots are $2 \pm 5i$.
6. The cubic $z^3 + az^2 + bz + 10 = 0$ has real coefficients and $z = -1 + 2i$ is a root. Find $a$, $b$ and the third root.
7. Find the quartic with real coefficients and leading coefficient 1 whose roots are $1 \pm 2i$ and $2 \pm i$.
8. Explain why a real quartic cannot have exactly one non-real root.

```youtube
id: eXSYnY6jJl4
title: A-Level Further Maths B3-01 Complex Numbers: Introducing the Complex Conjugate
channel: TLMaths
```

## Self-check answers

1. Conjugate $4 + 3i$ (1 mark). Product $= 4^2 + 3^2 = 25$ (1 mark).
2. Conjugate $1 + 2i$ (1 mark). One real root, because 3 roots minus a non-real pair leaves 1 real root (1 mark).
3. $(z+4)^2 = -9$, so $z = -4 \pm 3i$ (M1, A1).
4. Conjugate $2 - i$; quadratic factor $z^2 - 4z + 5$ (M1). $p(1) = 1 - 5 + 9 - 5 = 0$, so $(z - 1)$ is a factor (M1). Check: $(z^2 - 4z + 5)(z - 1) = z^3 - 5z^2 + 9z - 5$ (A1). Roots: $1$, $2 + i$, $2 - i$.
5. Sum $= 4$, product $= 2^2 + 5^2 = 29$, so $z^2 - 4z + 29 = 0$ (M1, A1).
6. Factor $z^2 + 2z + 5$ (M1). Write $(z^2 + 2z + 5)(z - r)$: constant $-5r = 10$, so $r = -2$ (M1). Expand $(z^2+2z+5)(z+2) = z^3 + 4z^2 + 9z + 10$, so $a = 4$, $b = 9$ (A1, A1), third root $-2$.
7. Factors $z^2 - 2z + 5$ and $z^2 - 4z + 5$ (M1). Product: $z^4 - 6z^3 + 18z^2 - 30z + 25$ (M1, A1). Check: constant $5 \times 5 = 25$ and sum of roots $= 6$.
8. Non-real roots of a real polynomial occur in conjugate pairs, so they come in twos (M1). A quartic has 4 roots; with exactly 1 non-real root there would be no partner for it, which is impossible (A1). So the number of non-real roots is 0, 2 or 4.
