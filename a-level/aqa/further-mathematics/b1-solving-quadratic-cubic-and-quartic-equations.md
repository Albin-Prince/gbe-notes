**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B1.

## What you need to know

A **polynomial equation** of degree $n$ has $n$ roots (counting repeats) when you allow complex numbers. Solving quadratic, cubic and quartic equations means finding all those roots, usually by using one root to reduce the degree. For polynomials with **real coefficients**, non-real roots always come in conjugate pairs, and that fact is the key to every question of this type.

**Analogy:** the roots of a real polynomial stand as mirror twins across the real axis of the Argand diagram. If $2+3i$ is a root, its reflection $2-3i$ must be there too. Find one twin and the other comes free.

### 1. Quadratics with real coefficients

A quadratic $az^2+bz+c=0$ with real $a,b,c$ has two roots. Its discriminant is
$$\Delta=b^2-4ac.$$
- If $\Delta>0$: two distinct real roots.
- If $\Delta=0$: one repeated real root, $z=-\frac{b}{2a}$.
- If $\Delta<0$: a complex conjugate pair, $z=\alpha\pm i\beta$ with $\beta\ne0$.

The roots are given by the quadratic formula
$$z=\frac{-b\pm\sqrt{\Delta}}{2a}=\frac{-b\pm i\sqrt{-\Delta}}{2a}\quad\text{when }\Delta<0.$$
Completing the square is often quicker: $(z-2)^2=-9$ gives $z-2=\pm3i$, so $z=2\pm3i$.

### 2. Conjugate roots of real polynomials

Let $p(z)=a_nz^n+\dots+a_1z+a_0$ with all coefficients real. If $z_0=\alpha+i\beta$ is a root, then $\bar z_0=\alpha-i\beta$ is also a root.

Reason: taking the complex conjugate of a sum or product of real numbers leaves them unchanged, so $\overline{p(z_0)}=p(\bar z_0)$. If $p(z_0)=0$, then $\overline{p(z_0)}=0$, so $p(\bar z_0)=0$.

Consequences for the number of real roots:

| Degree | Number of roots | Possible patterns |
| --- | --- | --- |
| 2 | 2 | two real, or one conjugate pair |
| 3 | 3 | three real (or repeats), or one real and one conjugate pair |
| 4 | 4 | four real, two real and one conjugate pair, or two conjugate pairs |

A cubic always has at least one real root, because a conjugate pair uses up two roots and there are three in total.

### 3. The quadratic factor from a complex root

If $\alpha+i\beta$ is a root of a real polynomial, then both $\alpha+i\beta$ and $\alpha-i\beta$ are roots, so the polynomial has the real quadratic factor
$$(z-\alpha-i\beta)(z-\alpha+i\beta)=(z-\alpha)^2+\beta^2=z^2-2\alpha z+(\alpha^2+\beta^2).$$
Useful checks: the coefficient of $z$ is minus the sum of the pair, $-2\alpha$, and the constant term is the product $\alpha^2+\beta^2$.

### 4. Reducing a cubic

1. Given one complex root $\alpha+i\beta$, write the quadratic factor $z^2-2\alpha z+(\alpha^2+\beta^2)$ and say the conjugate $\alpha-i\beta$ is also a root.
2. Write the cubic as (quadratic factor)(linear factor) and find the linear factor by comparing coefficients, or by long division.
3. Solve the linear factor to get the third root.
4. List all three roots and check by expanding.

### 5. Reducing a quartic

1. From a complex root, form its quadratic factor as in section 3.
2. Divide the quartic by that factor. Write $p(z)=(\text{quadratic factor})(z^2+qz+r)$ and compare the coefficients of $z^3$, $z^2$, $z$ and the constant.
3. Solve the quotient quadratic: it gives either two real roots or a second conjugate pair.
4. If the question gives a second complex root, form its quadratic factor too and check the product of the two factors equals the quartic.
5. State all four roots.

### 6. Roots on an Argand diagram

Plot a root $z=\alpha+i\beta$ as the point $(\alpha,\beta)$. Conjugate roots are mirror images in the real axis. Its **modulus** is $|z|=\sqrt{\alpha^2+\beta^2}$ (the distance from the origin) and its **argument** is the angle from the positive real axis, anticlockwise: for a point in the first quadrant, $\arg(\alpha+i\beta)=\arctan(\beta/\alpha)$. Check the quadrant before writing the argument, and give radians or degrees as the question asks.

### 7. Checking your answer

Expand your factors and compare with the original polynomial: the constant term, coefficient sums and the number of roots all give quick checks.

## Key terms

| Term | Meaning |
| --- | --- |
| Root of $p(z)$ | A number $z_0$ with $p(z_0)=0$ |
| Degree | The highest power of $z$ with a non-zero coefficient |
| Discriminant | $\Delta=b^2-4ac$ for $az^2+bz+c$, which tells you the type of roots |
| Real coefficients | Every coefficient of the polynomial is a real number |
| Conjugate root theorem | For real coefficients, non-real roots come in pairs $\alpha+i\beta$, $\alpha-i\beta$ |
| Complex conjugate | $\bar z=\alpha-i\beta$ when $z=\alpha+i\beta$ |
| Quadratic factor | The real factor $z^2-2\alpha z+(\alpha^2+\beta^2)$ from a conjugate pair |
| Comparing coefficients | Matching coefficients of equal powers of $z$ on both sides of an identity |
| Repeated root | A root that occurs twice, e.g. $(z-1)^2=0$ gives $z=1$ twice |
| Argand diagram | A plot of complex numbers as points $(\alpha,\beta)$ |
| Modulus $\lvert z\rvert$ | $\sqrt{\alpha^2+\beta^2}$, the distance from the origin |
| Argument $\arg z$ | The angle from the positive real axis to the point (anticlockwise) |

## Worked examples

### Example 1 — a quadratic with a complex pair (3 marks)

Solve $z^2-4z+13=0$, and state the modulus and argument of each root.

Complete the square:
$$z^2-4z+13=(z-2)^2+9=0$$ (M1)
so $(z-2)^2=-9$, giving $z-2=\pm3i$ and
$$z=2\pm3i$$ (A1)
For $z=2+3i$: $|z|=\sqrt{2^2+3^2}=\sqrt{13}$ and $\arg z=\arctan(3/2)=0.983$ rad, or $56.3^\circ$ (first quadrant). (A1)
For $z=2-3i$: $|z|=\sqrt{13}$ and $\arg z=-0.983$ rad, or $-56.3^\circ$; these are mirror images in the real axis.

### Example 2 — a cubic given one complex root (5 marks)

The polynomial $p(z)=z^3-7z^2+17z-15$ has real coefficients and $2+i$ is a root. Find all roots of $p(z)=0$.

Since the coefficients are real, $2-i$ is also a root. (B1)
Its quadratic factor is $(z-2)^2+1=z^2-4z+5$. (M1)
Write $z^3-7z^2+17z-15=(z^2-4z+5)(z+k)$. Comparing the $z^2$ terms: $-4+k=-7$, so $k=-3$, and the constant term is $5(-3)=-15$, which agrees. (M1 A1)
The linear factor is $z-3$, giving the third root $z=3$.
The roots are $z=2+i$, $z=2-i$ and $z=3$. (A1)

### Example 3 — a quartic with two conjugate pairs (5 marks)

Solve $z^4+3z^2+6z+10=0$, given that $1+2i$ is a root.

Then $1-2i$ is also a root, with quadratic factor $(z-1)^2+4=z^2-2z+5$. (B1 M1)
Write $z^4+3z^2+6z+10=(z^2-2z+5)(z^2+qz+r)$.
- $z^3$ term: $q-2=0$, so $q=2$.
- constant term: $5r=10$, so $r=2$. (M1)
Check the $z^2$ term: $r-2q+5=2-4+5=3$, correct; $z$ term: $-2r+5q=-4+10=6$, correct.
So the quotient is $z^2+2z+2=0$, giving $(z+1)^2=-1$, so $z=-1\pm i$. (A1)
The four roots are $z=1+2i$, $z=1-2i$, $z=-1+i$ and $z=-1-i$. (A1)

## Exam technique and mark-scheme wording

- "Given that $2+i$ is a root of the real polynomial $p(z)$, find all the roots": the first mark is usually for stating "since the coefficients are real, $2-i$ is also a root".
- Form the quadratic factor explicitly: $z^2-2\alpha z+(\alpha^2+\beta^2)$. This earns a method mark before any division.
- Divide by comparing coefficients or use long division. Show the equation for at least the coefficient you use, then state the quotient.
- Give answers in exact form ($a\pm bi$, surds, fractions) unless told otherwise. "Find all roots" means list every one, including the real ones.
- For Argand-diagram parts, mark conjugate points symmetrically, and give the argument with the correct sign and unit. For "show on an Argand diagram", plot points, not lines.
- Accuracy marks are lost for a missing conjugate root or an arithmetic slip; check by expanding your factors.

## Common examiner mistakes

1. **Forgetting the conjugate.** Giving only $2+i$ as a root of a real cubic; state $2-i$ explicitly.
2. **Wrong-sign quadratic factor.** Writing $(z-\alpha)^2-\beta^2$ instead of $(z-\alpha)^2+\beta^2$. Expand $(z-\alpha-i\beta)(z-\alpha+i\beta)$ to confirm the plus sign.
3. **Assuming the coefficients are real.** The conjugate pairing only holds for real coefficients; say that you are using the fact that they are real.
4. **Wrong number of roots.** A cubic has three roots; a quartic has four. Do not stop after finding the conjugate pair.
5. **Comparing-coefficients slip.** Forgetting to divide the constant term by the constant of the quadratic factor, or a sign error when matching coefficients.
6. **Argument error.** Using $\arctan(\beta/\alpha)$ without checking the quadrant, or writing the wrong sign for the conjugate's argument.
7. **Using $i^2=1$.** Keep $i^2=-1$ throughout, including in $(z-2)^2=-9$.
8. **No check.** Expand the factors to confirm the product is the original polynomial.

## Self-check quiz

1. Solve $z^2-2z+5=0$.
2. Find the quadratic with real coefficients whose roots are $3+i$ and $3-i$.
3. Solve $z^3-z^2+4z-4=0$, given that $2i$ is a root.
4. Solve $z^4-4z^3+6z^2-4z+5=0$, given that $i$ is a root.
5. State $\lvert z\rvert$ and $\arg z$ for $z=2-2i$.
6. Explain why a quartic with real coefficients cannot have exactly three non-real roots.
7. Solve $z^4+z^2-2=0$.
8. A quartic with real coefficients has roots $2+i$, $2-i$ and $i$. Find the fourth root and write the polynomial in expanded form.

```youtube
id: tA1ECDVM4R4
title: A-Level Further Maths: B1-03 Complex Numbers: Solving Cubic Equations with Real Coefficients
channel: TLMaths
```

## Self-check answers

1. $(z-1)^2+4=0$, so $(z-1)^2=-4$ and $z=1\pm2i$. (M1, A1.)
2. Sum of roots $=6$, product $=(3+i)(3-i)=9+1=10$, so $z^2-6z+10=0$. (M1, A1.)
3. Conjugate $-2i$ is also a root, factor $z^2+4$. Then $z^3-z^2+4z-4=(z^2+4)(z-1)$, so $z=1$, $z=2i$, $z=-2i$. (M1, A1.)
4. Conjugate $-i$ is also a root, factor $z^2+1$. Comparing coefficients gives $z^4-4z^3+6z^2-4z+5=(z^2+1)(z^2-4z+5)$. Then $z^2-4z+5=(z-2)^2+1$, so $z=2\pm i$. Roots: $z=i$, $z=-i$, $z=2+i$, $z=2-i$. (M1, A1, A1.)
5. $\lvert z\rvert=\sqrt{4+4}=2\sqrt2$; the point $(2,-2)$ is in the fourth quadrant, so $\arg z=-\frac{\pi}{4}$ (or $-45^\circ$). (B1, B1.)
6. Non-real roots of a real polynomial come in conjugate pairs, so the number of non-real roots is even (0, 2 or 4). Three is odd, so it is impossible.
7. Let $w=z^2$: $w^2+w-2=(w+2)(w-1)=0$, so $w=1$ or $w=-2$. Hence $z=\pm1$ or $z=\pm i\sqrt2$. (M1, A1, A1.)
8. Non-real roots come in pairs, so the fourth root is $-i$. The factors are $(z^2+1)$ and $(z-2)^2+1=z^2-4z+5$. Their product is $z^4-4z^3+6z^2-4z+5$. (M1 for factors, A1 for the fourth root, A1 for the expansion.)
