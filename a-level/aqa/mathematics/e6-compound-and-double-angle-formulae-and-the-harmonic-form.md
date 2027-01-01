**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E6.

## What you need to know

**Analogy:** the compound angle formulae are a "recipe mixer": if you turn through angle $A$ and then angle $B$, the final sine and cosine are built from the sines and cosines of the two separate turns. Double angle formulae are the same recipe with both turns set equal.

### 1. The addition (compound angle) formulae

For angles $A$ and $B$:

$$\sin(A+B)=\sin A\cos B+\cos A\sin B,\qquad \sin(A-B)=\sin A\cos B-\cos A\sin B$$

$$\cos(A+B)=\cos A\cos B-\sin A\sin B,\qquad \cos(A-B)=\cos A\cos B+\sin A\sin B$$

$$\tan(A+B)=\frac{\tan A+\tan B}{1-\tan A\tan B},\qquad \tan(A-B)=\frac{\tan A-\tan B}{1+\tan A\tan B}$$

1. **Signs:** sine "keeps the sign" of the bracket; cosine "flips the sign" of the bracket; tangent keeps the top sign and flips the bottom sign.
2. The tangent formulae need $\tan A$, $\tan B$ and the denominator to be defined and non-zero.
3. These hold for all angles where both sides are defined. They are not in the formula booklet, so learn them.

### 2. The double angle formulae

Put $B=A$ in each addition formula:

$$\sin 2A=2\sin A\cos A$$

$$\cos 2A=\cos^2 A-\sin^2 A=2\cos^2 A-1=1-2\sin^2 A$$

$$\tan 2A=\frac{2\tan A}{1-\tan^2 A}$$

1. All three versions of $\cos 2A$ are the same: use $\cos^2 A+\sin^2 A=1$ to switch between them.
2. Choose the version that matches what you want to eliminate. If the rest of the question has only sines, use $1-2\sin^2 A$; if only cosines, use $2\cos^2 A-1$.
3. Rearranged forms, useful for integration later:
$$\cos^2 A=\frac{1+\cos 2A}{2},\qquad \sin^2 A=\frac{1-\cos 2A}{2}.$$
4. A direct formula for $\tan$ from $\cos 2A$: $\tan^2 A=\dfrac{1-\cos 2A}{1+\cos 2A}$.

### 3. The harmonic form $a\cos\theta+b\sin\theta$

Any expression $a\cos\theta+b\sin\theta$ can be written in one of these forms:

$$a\cos\theta+b\sin\theta=R\cos(\theta-\alpha)\qquad\text{or}\qquad R\sin(\theta+\alpha)$$

where $R=\sqrt{a^2+b^2}$ with $R>0$, and $\alpha$ is chosen to fit both $a$ and $b$.

1. Expand the target using the addition formula. For $R\cos(\theta-\alpha)=R\cos\theta\cos\alpha+R\sin\theta\sin\alpha$, compare the coefficients with $a\cos\theta+b\sin\theta$:
$$R\cos\alpha=a,\qquad R\sin\alpha=b.$$
2. Square and add: $R^2(\cos^2\alpha+\sin^2\alpha)=a^2+b^2$, so $R=\sqrt{a^2+b^2}$.
3. Divide: $\tan\alpha=\dfrac{b}{a}$. Choose $\alpha$ in the correct quadrant: it must satisfy both $R\cos\alpha=a$ and $R\sin\alpha=b$, so $\alpha$ is acute when $a,b>0$ and in the quadrant matching the signs otherwise.
4. Because $\cos(\theta-\alpha)$ ranges from $-1$ to $1$, the expression lies between $-R$ and $R$: maximum $R$ when $\cos(\theta-\alpha)=1$, that is $\theta-\alpha=360^\circ$ (or $0^\circ$); minimum $-R$ when $\cos(\theta-\alpha)=-1$.
5. For the sine form $R\sin(\theta+\alpha)=R\sin\theta\cos\alpha+R\cos\theta\sin\alpha$, compare $R\cos\alpha=b$ and $R\sin\alpha=a$.

### 4. Method for a typical exam question

1. Identify which formula links the given angles with the requested angle: for example $75^\circ=45^\circ+30^\circ$ uses $\sin(A+B)$, and $2A$ with $A$ uses a double angle formula.
2. Write the formula down and substitute the exact values.
3. If a ratio of one angle is given, draw a right-angled triangle to get its other ratios; use the quadrant to choose signs.
4. Simplify to an exact value (surds and fractions) unless a decimal is asked for.

## Key terms

| Term | Meaning |
| --- | --- |
| Compound angle | The angle $A\pm B$ built from two angles $A$ and $B$; its ratios come from the addition formulae. |
| Addition formula | A formula for $\sin(A\pm B)$, $\cos(A\pm B)$ or $\tan(A\pm B)$ in terms of $A$ and $B$ separately. |
| Double angle formula | A formula for $\sin 2A$, $\cos 2A$ or $\tan 2A$ obtained by setting $B=A$. |
| Harmonic form | The single-wave form $R\cos(\theta-\alpha)$ or $R\sin(\theta+\alpha)$ equal to $a\cos\theta+b\sin\theta$. |
| Amplitude $R$ | $\sqrt{a^2+b^2}$, the maximum value of the expression. |
| Phase (angle) $\alpha$ | The shift angle in the harmonic form; found from $\tan\alpha=\frac{b}{a}$ with the quadrant check. |
| Coefficient comparison | Matching the $\cos\theta$ and $\sin\theta$ parts of two expressions to form equations. |
| Exact value | A value written as a surd or fraction rather than a rounded decimal. |
| Reciprocal ratio | A ratio found from another, such as $\cos A$ from $\sin A$ using $\sin^2 A+\cos^2 A=1$. |
| Obtuse | An angle between $90^\circ$ and $180^\circ$ (between $\frac{\pi}{2}$ and $\pi$ radians). |
| Principal quadrant | The quadrant that fixes the sign of a ratio found from an inverse trig value. |

## Worked examples

### Example 1 (4 marks)

$A$ is obtuse with $\sin A=\dfrac35$, and $B$ is acute with $\cos B=\dfrac{12}{13}$. Find the exact value of $\sin(A+B)$.

Solution:

1. $A$ is obtuse, so $\cos A<0$: $\cos A=-\sqrt{1-\frac{9}{25}}=-\dfrac45$. (B1)
2. $B$ is acute, so $\sin B>0$: $\sin B=\sqrt{1-\frac{144}{169}}=\dfrac{5}{13}$. (B1)
3. $\sin(A+B)=\sin A\cos B+\cos A\sin B$ (M1)
$$=\frac35\cdot\frac{12}{13}+\left(-\frac45\right)\cdot\frac{5}{13}=\frac{36}{65}-\frac{20}{65}.$$
4. So $\sin(A+B)=\dfrac{16}{65}$. (A1)

### Example 2 (5 marks)

Given $\sin\theta=\dfrac13$ and $0<\theta<\dfrac{\pi}{2}$, find the exact values of $\sin 2\theta$, $\cos 2\theta$ and $\tan 2\theta$.

Solution:

1. $\cos\theta=\sqrt{1-\frac19}=\dfrac{2\sqrt2}{3}$ (positive because $\theta$ is acute). (B1)
2. $\sin 2\theta=2\sin\theta\cos\theta=2\cdot\frac13\cdot\frac{2\sqrt2}{3}=\dfrac{4\sqrt2}{9}$. (M1 A1)
3. $\cos 2\theta=1-2\sin^2\theta=1-\frac29=\dfrac79$ (the sine form is chosen because only $\sin\theta$ was given). (M1)
4. $\tan 2\theta=\dfrac{\sin 2\theta}{\cos 2\theta}=\dfrac{4\sqrt2/9}{7/9}=\dfrac{4\sqrt2}{7}$. (A1)

### Example 3 (4 marks)

Write $5\cos\theta+12\sin\theta$ in the form $R\cos(\theta-\alpha)$, where $R>0$ and $0^\circ<\alpha<90^\circ$. Hence state the maximum value of the expression and the smallest positive value of $\theta$ at which it occurs.

Solution:

1. $R=\sqrt{5^2+12^2}=\sqrt{169}=13$. (M1 A1)
2. Comparing coefficients: $R\cos\alpha=5$ and $R\sin\alpha=12$, so $\tan\alpha=\frac{12}{5}$ and $\alpha=\arctan\frac{12}{5}\approx67.4^\circ$ (acute, since both parts are positive). (M1)
3. $5\cos\theta+12\sin\theta=13\cos(\theta-67.4^\circ)$, so the maximum is $13$. (A1)
4. The maximum occurs when $\cos(\theta-67.4^\circ)=1$, that is $\theta-67.4^\circ=0^\circ$, so the smallest positive $\theta$ is $67.4^\circ$ (1 d.p.).

### Example 4 (5 marks)

Prove that $\dfrac{1-\cos 2\theta}{\sin 2\theta}=\tan\theta$ for $\sin 2\theta\ne0$.

Solution: start with the left-hand side.

1. Use the double angle form $1-\cos 2\theta=1-(1-2\sin^2\theta)=2\sin^2\theta$. (M1)
2. Use $\sin 2\theta=2\sin\theta\cos\theta$. (M1)
3. So $\text{LHS}=\dfrac{2\sin^2\theta}{2\sin\theta\cos\theta}$. (M1)
4. Cancel the common factor $2\sin\theta\ne0$: $\text{LHS}=\dfrac{\sin\theta}{\cos\theta}$. (A1)
5. By the quotient identity this equals $\tan\theta=$ RHS. (A1)

## Exam technique and mark-scheme wording

- **Quote the formula you use.** Write "using $\sin(A+B)=\sin A\cos B+\cos A\sin B$" before substituting. The method mark is for choosing the right formula and substituting in the right order.
- **Sign of cosine in the formula.** For $\cos(A+B)$ the middle sign is minus; for $\cos(A-B)$ it is plus. Getting this backwards is the most common lost mark.
- **Exact values for $15^\circ$ and $75^\circ$.** Write $15^\circ=45^\circ-30^\circ$ and $75^\circ=45^\circ+30^\circ$ or $30^\circ+45^\circ$, then substitute exact values. Show the surd arithmetic to the simplified answer.
- **Choose the right $\cos 2A$ form.** Say which form you use and why: "using $\cos 2A=1-2\sin^2 A$ since $\sin A$ is given".
- **Harmonic form: state $R$, $\alpha$ and the reason for the quadrant.** Write "$R=\sqrt{a^2+b^2}$", "$\tan\alpha=\frac{b}{a}$", and check the signs; then state the maximum $R$ and the angle at which it occurs. For "smallest positive $\theta$", solve $\theta-\alpha=0$ (or the relevant multiple of $360^\circ$).
- **Accuracy.** If $\alpha$ is not a standard angle, give it to 1 or 2 decimal places or a sensible number of significant figures unless the question asks for exact form; keep more digits during the working.

## Common examiner mistakes

1. Writing $\sin(A+B)=\sin A+\sin B$, or $\sin 2A=2\sin A$. Both are false: the formulae mix sines and cosines.
2. Sign slip in $\cos(A+B)$: it is $\cos A\cos B-\sin A\sin B$.
3. Using $\cos 2A=\cos^2A+\sin^2A$ (that is always $1$) instead of $\cos^2A-\sin^2A$.
4. Using the wrong $\cos 2A$ version and having to mix sines and cosines: choose $1-2\sin^2A$ when only $\sin A$ is known.
5. Forgetting $\tan 2A=\frac{2\tan A}{1-\tan^2A}$ has a denominator that can be zero and forgetting the double-angle restriction.
6. In harmonic form, forgetting that $\alpha$ must match both $R\cos\alpha=a$ and $R\sin\alpha=b$; for example writing $\alpha=\arctan\frac{b}{a}$ without checking if $a<0$.
7. Stating the maximum as $a+b$ rather than $R=\sqrt{a^2+b^2}$.
8. Giving the angle for the maximum as $\theta=\alpha$ when using $R\sin(\theta+\alpha)$: for the sine form the maximum occurs when $\theta+\alpha=90^\circ$.

## Self-check quiz

1. Write down $\sin 2A$ in terms of $\sin A$ and $\cos A$.
2. Write down three forms of $\cos 2A$.
3. Express $2\sin 20^\circ\cos 20^\circ$ as a single trigonometric function.
4. Write $\cos^2 A$ in terms of $\cos 2A$.
5. Write $3\cos\theta+4\sin\theta$ in the form $R\cos(\theta-\alpha)$ with $R>0$ and $0^\circ<\alpha<90^\circ$.
6. State the maximum value of $3\cos\theta+4\sin\theta$ and the smallest positive value of $\theta$ (in degrees, 1 d.p.) at which it occurs.
7. Given $\tan\theta=\frac12$ and $\theta$ is acute, find the exact value of $\tan 2\theta$.
8. Given $\sin\theta=\frac23$, find the exact value of $\cos 2\theta$.

```youtube
id: KaxRZkO0aPY
title: A-Level Maths: E6-01 Compound Angles: Proving the Compound Angle Formulae
channel: TLMaths
```

```youtube
id: Nfyfp0dP9io
title: A-Level Maths: E6-16 Equivalent Forms: Writing acosθ + bsinθ in the form rcos(θ±α) or rsin(θ±α)
channel: TLMaths
```

## Self-check answers

1. $\sin 2A=2\sin A\cos A$. (1 mark)
2. $\cos 2A=\cos^2A-\sin^2A=2\cos^2A-1=1-2\sin^2A$. (2 marks)
3. $2\sin 20^\circ\cos 20^\circ=\sin 40^\circ$. (1 mark)
4. $\cos 2A=2\cos^2A-1$, so $\cos^2A=\frac{1+\cos 2A}{2}$. (1 mark)
5. $R=\sqrt{3^2+4^2}=5$; $\tan\alpha=\frac43$, so $\alpha\approx53.1^\circ$. Hence $3\cos\theta+4\sin\theta=5\cos(\theta-53.1^\circ)$. (3 marks)
6. Maximum $=R=5$, when $\cos(\theta-53.1^\circ)=1$, that is $\theta=53.1^\circ$ (smallest positive value). (2 marks)
7. $\tan 2\theta=\frac{2\tan\theta}{1-\tan^2\theta}=\frac{2(1/2)}{1-1/4}=\frac{1}{3/4}=\frac43$. (2 marks)
8. $\cos 2\theta=1-2\sin^2\theta=1-2\cdot\frac49=1-\frac89=\frac19$ (no quadrant information needed for this form). (2 marks)
