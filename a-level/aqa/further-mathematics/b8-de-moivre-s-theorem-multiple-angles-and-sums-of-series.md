**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B8.

## What you need to know

Before you start: a **complex number** is a number $z=x+iy$ with $x,y$ real and $i^2=-1$. From A-level Maths you know that $z$ has a **modulus–argument form** $z=r(\cos\theta+i\sin\theta)$: the **modulus** $r=\lvert z\rvert=\sqrt{x^2+y^2}$ is the distance from the origin on an Argand diagram, and the **argument** $\theta$ (in radians) is the angle measured anticlockwise from the positive real axis. This note turns that form into a machine for multiplying angles and summing trigonometric series.

**Analogy:** picture a clock hand of fixed length that turns through angle $\theta$ at every step. Turning through $\theta$ exactly $n$ times turns the hand through $n\theta$. De Moivre's theorem says the same for complex numbers: raising to a power $n$ multiplies the angle by $n$.

### 1. De Moivre's theorem

For every real angle $\theta$ and every integer $n$:
$$(\cos\theta+i\sin\theta)^n=\cos n\theta+i\sin n\theta.$$

**Where it comes from.** Multiplying two unit complex numbers adds their angles:
$$(\cos\alpha+i\sin\alpha)(\cos\beta+i\sin\beta)=\cos(\alpha+\beta)+i\sin(\alpha+\beta).$$
That is just the angle-addition formula for cosine and sine. Taking $n$ equal factors with $\alpha=\beta=\theta$ adds $\theta$ to itself $n$ times, which gives the theorem for positive integers $n$; the formal proof is induction on $n$. For $n=0$ both sides equal $1$. For a negative integer $n=-m$, use $\cos(-m\theta)=\cos m\theta$ and $\sin(-m\theta)=-\sin m\theta$; the theorem still holds.

**Condition.** $n$ must be an integer. For a non-integer power the theorem is not valid in general, because a complex number has many arguments (its argument is only defined up to multiples of $2\pi$). This is why roots need the $+2k\pi$ step in B10.

### 2. Multiple-angle identities from the binomial theorem

Expand $(\cos\theta+i\sin\theta)^n$ by the binomial theorem, then compare real parts with $\cos n\theta$ and imaginary parts with $\sin n\theta$.

**Case $n=3$.** Write $c=\cos\theta$ and $s=\sin\theta$. Then
$$(c+is)^3=c^3+3ic^2s+3i^2cs^2+i^3s^3=(c^3-3cs^2)+i(3c^2s-s^3).$$
Comparing with $\cos3\theta+i\sin3\theta$:
$$\cos3\theta=c^3-3cs^2=4c^3-3c, \qquad \sin3\theta=3c^2s-s^3=3s-4s^3.$$
For $\cos3\theta$ use $s^2=1-c^2$; for $\sin3\theta$ use $c^2=1-s^2$.

### 3. Powers of $z$ and linearising $\cos^n\theta$, $\sin^n\theta$

Let $z=\cos\theta+i\sin\theta$. De Moivre gives $z^n=\cos n\theta+i\sin n\theta$ and $z^{-n}=\cos n\theta-i\sin n\theta$. Adding and subtracting:
$$z^n+z^{-n}=2\cos n\theta, \qquad z^n-z^{-n}=2i\sin n\theta.$$
So $\cos\theta=\frac{z+z^{-1}}{2}$ and $\sin\theta=\frac{z-z^{-1}}{2i}$.

To write $\cos^n\theta$ or $\sin^n\theta$ as a sum of $\cos k\theta$ or $\sin k\theta$ terms ("linearising"):
1. Replace $\cos\theta$ or $\sin\theta$ by its $z$ expression.
2. Raise to the power $n$ with the binomial theorem.
3. Pair each $z^k$ with $z^{-k}$ and use $z^k+z^{-k}=2\cos k\theta$ (or $z^k-z^{-k}=2i\sin k\theta$).
4. Replace $z^0$ by $1$ and simplify the constant.

This is used to integrate powers of sine and cosine, because single-angle terms are easy to integrate.

### 4. Sums of series with De Moivre's theorem

Let
$$C=1+\cos\theta+\cos2\theta+\cdots+\cos n\theta, \qquad S=\sin\theta+\sin2\theta+\cdots+\sin n\theta.$$
Form the single complex sum $C+iS$:
$$C+iS=1+e^{i\theta}+e^{2i\theta}+\cdots+e^{in\theta},$$
using $e^{ik\theta}=\cos k\theta+i\sin k\theta$ (note B9). This is a geometric series with first term $1$, common ratio $e^{i\theta}$ and $n+1$ terms. If $\theta$ is not a multiple of $2\pi$ so that $e^{i\theta}\ne1$:
$$C+iS=\frac{1-e^{i(n+1)\theta}}{1-e^{i\theta}}.$$
Use the half-angle factorisation $1-e^{i\phi}=-2i\,e^{i\phi/2}\sin\frac{\phi}{2}$ on top and bottom:
$$C+iS=\frac{-2i\,e^{i(n+1)\theta/2}\sin\frac{(n+1)\theta}{2}}{-2i\,e^{i\theta/2}\sin\frac{\theta}{2}}=e^{in\theta/2}\,\frac{\sin\frac{(n+1)\theta}{2}}{\sin\frac{\theta}{2}}.$$
Expand the exponential and compare real and imaginary parts:
$$C=\frac{\sin\frac{(n+1)\theta}{2}\cos\frac{n\theta}{2}}{\sin\frac{\theta}{2}}, \qquad S=\frac{\sin\frac{(n+1)\theta}{2}\sin\frac{n\theta}{2}}{\sin\frac{\theta}{2}}.$$
If the series starts at $\sin\alpha$ or $\cos\alpha$ instead of $0$, multiply the complex sum by $e^{i\alpha}$; if it omits the first $1$, subtract $1$ from $C$.

## Key terms

| Term | Meaning |
| --- | --- |
| Complex number | A number $z=x+iy$ with $x,y$ real and $i^2=-1$. |
| Modulus $\lvert z\rvert$ | The distance of $z$ from the origin, $\sqrt{x^2+y^2}$. |
| Argument $\arg z$ | The angle in radians from the positive real axis to $z$, measured anticlockwise; principal argument lies in $(-\pi,\pi]$. |
| Modulus–argument form | $z=r(\cos\theta+i\sin\theta)$ with $r=\lvert z\rvert$ and $\theta=\arg z$. |
| De Moivre's theorem | $(\cos\theta+i\sin\theta)^n=\cos n\theta+i\sin n\theta$ for integer $n$. |
| Multiple-angle identity | An identity such as $\cos3\theta=4\cos^3\theta-3\cos\theta$ linking $\cos n\theta$ or $\sin n\theta$ to powers of $\cos\theta$, $\sin\theta$. |
| Linearising | Writing a power such as $\cos^4\theta$ as a sum of $\cos k\theta$ terms. |
| Geometric series | A sum with constant ratio; here ratio $e^{i\theta}$ and $n+1$ terms. |
| Exponential form | $e^{i\theta}=\cos\theta+i\sin\theta$, so $z=re^{i\theta}$; proved in B9. |
| Half-angle factorisation | $1-e^{i\phi}=-2i\,e^{i\phi/2}\sin\frac{\phi}{2}$, used to simplify geometric sums. |
| Argument convention | The argument of a product is the sum of arguments, reduced modulo $2\pi$ into the principal range. |

## Worked examples

### Example 1 — linearising a fourth power

Express $\cos^4\theta$ in terms of cosines of multiple angles. (4 marks)

1. Write $\cos\theta=\frac{z+z^{-1}}{2}$, so $\cos^4\theta=\frac{1}{16}(z+z^{-1})^4$. (M1)
2. Expand by the binomial theorem: $(z+z^{-1})^4=z^4+4z^3z^{-1}+6z^2z^{-2}+4zz^{-3}+z^{-4}=z^4+4z^2+6+4z^{-2}+z^{-4}$. (A1)
3. Pair terms: $(z^4+z^{-4})+4(z^2+z^{-2})+6=2\cos4\theta+8\cos2\theta+6$. (M1)
4. Divide by $16$: $\cos^4\theta=\frac{1}{8}\cos4\theta+\frac{1}{2}\cos2\theta+\frac{3}{8}$. (A1)

Check at $\theta=0$: $\frac18+\frac12+\frac38=1$, the correct value of $\cos^40$.

### Example 2 — linearising a cube of sine

Show that $\sin^3\theta=\frac{3\sin\theta-\sin3\theta}{4}$. (3 marks)

1. Write $\sin\theta=\frac{z-z^{-1}}{2i}$, so $\sin^3\theta=\frac{(z-z^{-1})^3}{(2i)^3}$. (M1)
2. Expand: $(z-z^{-1})^3=z^3-3z+3z^{-1}-z^{-3}=(z^3-z^{-3})-3(z-z^{-1})$. (M1)
3. Use $z^3-z^{-3}=2i\sin3\theta$ and $z-z^{-1}=2i\sin\theta$, and $(2i)^3=8i^3=-8i$:
$$\sin^3\theta=\frac{2i\sin3\theta-6i\sin\theta}{-8i}=\frac{3\sin\theta-\sin3\theta}{4}.$$ (A1)

Check at $\theta=\frac{\pi}{2}$: left side $1$; right side $\frac{3-\sin\frac{3\pi}{2}}{4}=\frac{3+1}{4}=1$.

### Example 3 — a cosine series

Find the exact value of $1+\cos\frac{\pi}{3}+\cos\frac{2\pi}{3}+\cos\frac{3\pi}{3}+\cos\frac{4\pi}{3}$. (4 marks)

1. Use $C=\frac{\sin\frac{(n+1)\theta}{2}\cos\frac{n\theta}{2}}{\sin\frac{\theta}{2}}$ with $\theta=\frac{\pi}{3}$ and $n=4$. (M1)
2. Then $\frac{(n+1)\theta}{2}=\frac{5\pi}{6}$, $\frac{n\theta}{2}=\frac{2\pi}{3}$ and $\frac{\theta}{2}=\frac{\pi}{6}$. (M1)
3. Substitute: $\frac{\sin\frac{5\pi}{6}\cos\frac{2\pi}{3}}{\sin\frac{\pi}{6}}=\frac{\left(\frac12\right)\left(-\frac12\right)}{\frac12}$. (M1)
4. Answer: $-\frac{1}{2}$. (A1)

Check by direct addition: $1+0.5-0.5-1-0.5=-0.5$.

### Example 4 — proving a triple-angle identity

Using De Moivre's theorem and the binomial theorem, show that $\cos3\theta=4\cos^3\theta-3\cos\theta$. (4 marks)

1. $(\cos\theta+i\sin\theta)^3=\cos3\theta+i\sin3\theta$ by De Moivre. (M1)
2. Expand with $c=\cos\theta$, $s=\sin\theta$: $(c+is)^3=c^3+3ic^2s-3cs^2-is^3$. (M1)
3. Real part: $\cos3\theta=c^3-3cs^2$. (A1)
4. Replace $s^2$ by $1-c^2$: $\cos3\theta=c^3-3c(1-c^2)=4c^3-3c$. (A1)

## Exam technique and mark-scheme wording

- "**Use De Moivre's theorem**" means show the form $r^n(\cos n\theta+i\sin n\theta)$ before converting. State $r$ and $\theta$, then apply the power. The M1 is for the correct modulus raised to the power and the angle multiplied.
- "**Express $\cos^n\theta$ in terms of cosines of multiple angles**": the M1 is for replacing $\cos\theta$ by $\frac{z+z^{-1}}{2}$ and the A1 for the final simplified coefficients. Leave the answer as a sum, with fractions simplified.
- "**Show that**" identities: start from the left side, compare real or imaginary parts after expansion, and say which part you are equating ("comparing real parts"). An unexplained final answer loses the reasoning mark.
- "**Prove**" a sum formula: state the geometric series, its first term, ratio and number of terms, then the half-angle simplification. A final unsimplified complex fraction usually loses the last A1.
- Give angles in radians unless the question states degrees. Give arguments in the principal range if the question asks for "principal argument".
- For "**hence**" parts, use the result just proved (for example the linearised form of $\cos^4\theta$ to integrate); for "**otherwise**", any valid method is allowed.
- AO2 marks come from justifying each step (quoting the condition $\theta\ne2k\pi$, or the reason a term vanishes). AO3 marks come from choosing the complex sum when a trigonometric series is asked for.

## Common examiner mistakes

1. Writing $(\cos\theta+i\sin\theta)^n=\cos n\theta+i\sin n\theta$ for a non-integer $n$. Correct: only for integer $n$; for roots use $+2k\pi$ (B10).
2. Using degrees and radians in the same calculation. Correct: use radians throughout when the question involves $e^{i\theta}$ or multiple angles in terms of $\pi$.
3. Sign error in $\sin^3\theta$: $(2i)^3=8i^3=-8i$, not $8i$. Correct: $(2i)^3=-8i$ and $\sin^3\theta=\frac{3\sin\theta-\sin3\theta}{4}$.
4. Forgetting to halve the angles in the sum formula. Correct: the fractions are $\frac{(n+1)\theta}{2}$, $\frac{n\theta}{2}$ and $\frac{\theta}{2}$.
5. Omitting the condition for the geometric sum. Correct: the formula fails when $\sin\frac{\theta}{2}=0$, that is $\theta$ a multiple of $2\pi$; then each term is $1$ and $C=n+1$.
6. Forgetting that $z^0=1$ in the binomial expansion. Correct: the constant term $6$ in Example 1 must be kept.
7. Mixing up $z^k+z^{-k}=2\cos k\theta$ and $z^k-z^{-k}=2i\sin k\theta$. Correct: the plus sign gives cosine, the minus sign gives $2i$ times sine.
8. Giving $\arg(z)$ in the wrong quadrant for the linearised terms. Correct: the formula uses angles directly; do not reduce intermediate angles to the principal range while pairing terms.

## Self-check quiz

1. Use De Moivre's theorem to evaluate $(1+i)^8$ in Cartesian form.
2. Express $\cos^2\theta$ in terms of $\cos2\theta$.
3. Use De Moivre's theorem and the binomial theorem to show that $\cos4\theta=8\cos^4\theta-8\cos^2\theta+1$.
4. Express $\sin^2\theta\cos^2\theta$ in the form $A+B\cos4\theta$.
5. Evaluate $(1+i\sqrt3)^6$ in Cartesian form.
6. Using De Moivre's theorem, show that $\tan2\theta=\frac{2\tan\theta}{1-\tan^2\theta}$.
7. Find the exact value of $\sin\frac{\pi}{4}+\sin\frac{\pi}{2}+\sin\frac{3\pi}{4}+\sin\pi$.

```youtube
id: AACqEXPqe8E
title: A-Level Further Maths B8-01 De Moivre’s Theorem: Introduction
channel: TLMaths
```

## Self-check answers

1. $1+i=\sqrt2\left(\cos\frac{\pi}{4}+i\sin\frac{\pi}{4}\right)$ (M1), so $(1+i)^8=(\sqrt2)^8\left(\cos2\pi+i\sin2\pi\right)=16(1+0i)=16$ (A1).
2. $\cos^2\theta=\frac{(z+z^{-1})^2}{4}=\frac{z^2+2+z^{-2}}{4}=\frac{2\cos2\theta+2}{4}=\frac{1+\cos2\theta}{2}$ (M1, A1).
3. Real part of $(c+is)^4$ is $c^4-6c^2s^2+s^4$ (M1). With $s^2=1-c^2$: $c^4-6c^2(1-c^2)+(1-c^2)^2=c^4-6c^2+6c^4+1-2c^2+c^4=8c^4-8c^2+1$ (A1, A1).
4. $\sin^2\theta\cos^2\theta=\frac{1}{4}\sin^22\theta=\frac{1}{4}\cdot\frac{1-\cos4\theta}{2}=\frac18-\frac18\cos4\theta$ (M1, A1). So $A=\frac18$ and $B=-\frac18$.
5. $1+i\sqrt3=2\left(\cos\frac{\pi}{3}+i\sin\frac{\pi}{3}\right)$ (M1), so $(1+i\sqrt3)^6=2^6\left(\cos2\pi+i\sin2\pi\right)=64$ (A1).
6. $(c+is)^2=c^2-s^2+2ics$ (M1); comparing real and imaginary parts, $\cos2\theta=c^2-s^2$ and $\sin2\theta=2cs$ (M1). So $\tan2\theta=\frac{2cs}{c^2-s^2}=\frac{2\frac{s}{c}}{1-\frac{s^2}{c^2}}=\frac{2\tan\theta}{1-\tan^2\theta}$, dividing top and bottom by $c^2$ (A1).
7. Use $S=\frac{\sin\frac{(n+1)\theta}{2}\sin\frac{n\theta}{2}}{\sin\frac{\theta}{2}}$ with $\theta=\frac{\pi}{4}$, $n=3$: $S=\frac{\sin\frac{\pi}{2}\sin\frac{3\pi}{8}}{\sin\frac{\pi}{8}}$ (M1). This equals $\frac{\cos\frac{\pi}{8}}{\sin\frac{\pi}{8}}$ since $\sin\frac{3\pi}{8}=\cos\frac{\pi}{8}$ (M1). Numerically $\frac{0.92388}{0.38268}=2.41421$, so $S=1+\sqrt2$ (A1). Direct check: $\frac{\sqrt2}{2}+1+\frac{\sqrt2}{2}+0=1+\sqrt2$.
