**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B11.

## What you need to know

**Analogy:** the $n$th roots of unity are the corners of a regular $n$-sided clock face with the centre at the origin and one corner fixed at 1; turning the clock by $\frac{2\pi}{n}$ maps the corners onto each other.

### 1. What a root of unity is

A **root of unity** is a complex number $z$ with $z^n=1$ for some positive integer $n$. Using the $n$th-root formula with $r=1$ and $\theta=0$:

$$z_k=e^{i\frac{2k\pi}{n}}=\cos\frac{2k\pi}{n}+i\sin\frac{2k\pi}{n},\qquad k=0,1,\dots,n-1.$$

So $z^4-1=0$ has roots $1,i,-1,-i$. There are exactly $n$ distinct $n$th roots of unity because $z^n-1$ has degree $n$.

### 2. The roots form a regular $n$-gon on the unit circle

1. Every root has modulus $1$, so each root lies on the unit circle $|z|=1$.
2. Consecutive roots differ in argument by $\dfrac{2\pi}{n}$ ($\dfrac{360^\circ}{n}$), so they are equally spaced.
3. So the $n$ roots of unity are the vertices of a regular $n$-gon **inscribed in the unit circle**, with one vertex at $1$.
4. In particular, the side length of this polygon is $\left|1-e^{2\pi i/n}\right|=2\sin\dfrac{\pi}{n}$ (see section 4), and its area is $\dfrac{n}{2}\sin\dfrac{2\pi}{n}$.

For a general circle $|z|=R$, the $n$ points $R e^{2k\pi i/n}$ form a regular $n$-gon of circumradius $R$, side $2R\sin\dfrac{\pi}{n}$ and area $\dfrac{nR^2}{2}\sin\dfrac{2\pi}{n}$.

### 3. The primitive root $\omega$ and the key identities

Let $\omega=e^{2\pi i/n}$ (so $\omega=\cos\frac{2\pi}{n}+i\sin\frac{2\pi}{n}$). Then the roots of unity are $1,\omega,\omega^2,\dots,\omega^{n-1}$: the $k$th root is $\omega^k$. The number $\omega$ is a **primitive** $n$th root of unity because its powers produce all $n$ roots.

Three identities hold for every $n\ge2$:

1. $\omega^n=1$ (one full turn).
2. $1+\omega+\omega^2+\dots+\omega^{n-1}=0$. Proof: for $\omega\ne1$ the left side is the geometric series $\dfrac{\omega^n-1}{\omega-1}=\dfrac{1-1}{\omega-1}=0$. Equivalently the sum of the roots of $z^n-1$ is $0$ (the coefficient of $z^{n-1}$ is $0$).
3. $z^n-1=(z-1)(1+z+z^2+\dots+z^{n-1})$, so $1+z+z^2+\dots+z^{n-1}=\prod_{k=1}^{n-1}(z-\omega^k)$.

Further properties used in geometry:

- Conjugate symmetry: $\overline{\omega^k}=\omega^{-k}=\omega^{n-k}$, so the roots off the real axis come in conjugate pairs.
- Product: $\prod_{k=0}^{n-1}\omega^k=(-1)^{n+1}$ (it is $1$ for odd $n$ and $-1$ for even $n$). For even $n$ the root $-1$ is present; for odd $n$ the only real root is $1$.
- For odd $n$, pairing each root with its conjugate gives the real identity $1+2\displaystyle\sum_{k=1}^{(n-1)/2}\cos\dfrac{2k\pi}{n}=0$.
- For even $n$, pairing gives $1+(-1)+2\displaystyle\sum_{k=1}^{n/2-1}\cos\dfrac{2k\pi}{n}=0$, so $\displaystyle\sum_{k=1}^{n/2-1}\cos\dfrac{2k\pi}{n}=0$.

### 4. Geometric tools: chord length

For two points $z_1=R e^{i\alpha}$ and $z_2=R e^{i\beta}$ on a circle of radius $R$, the angle at the centre is $|\alpha-\beta|$ and the chord is

$$|z_1-z_2|=R\,|e^{i\alpha}-e^{i\beta}|=2R\sin\frac{|\alpha-\beta|}{2}.$$

Derivation: $|1-e^{i\theta}|^2=(1-\cos\theta)^2+\sin^2\theta=2-2\cos\theta=4\sin^2\dfrac{\theta}{2}$.

Taking $\theta=\dfrac{2\pi}{n}$ gives the side length $2R\sin\dfrac{\pi}{n}$ of the regular $n$-gon. Taking $\theta=\dfrac{2m\pi}{n}$ gives the length of the chord that skips $m$ vertices.

### 5. Using roots of unity in geometric problems (numbered method)

1. Put the regular polygon's centre at the origin; allow the circumradius $R$ as a scale factor.
2. Label the vertices as $R\omega^k$ for suitable $k$, or rotate the polygon by multiplying by $e^{i\phi}$.
3. Use equal moduli ($|R\omega^k|=R$) and equal angular spacing ($\frac{2\pi}{n}$) before doing any algebra.
4. Translate lengths into modulus expressions, angles into arguments, and areas into $\frac12 ab\sin C$.
5. Use $1+\omega+\dots+\omega^{n-1}=0$ and conjugate pairs to simplify sums.
6. Check the answer against a sketch: side lengths and angles must match the regular polygon.

A common geometric fact: the points $z_1,z_2,z_3$ form an equilateral triangle if and only if $z_1+\omega z_2+\omega^2 z_3=0$ for a cube root of unity $\omega\ne1$ (after a suitable choice of ordering). This is the rotation-by-$60^\circ$ condition in disguise.

## Key terms

| Term | Meaning |
| --- | --- |
| Root of unity | A complex number $z$ with $z^n=1$ |
| Primitive $n$th root | $\omega=e^{2\pi i/n}$, whose powers give all $n$ roots |
| Regular $n$-gon | Polygon with $n$ equal sides and $n$ equal angles |
| Inscribed in the unit circle | All vertices lie on $\lvert z\rvert=1$ |
| Conjugate pair | Two roots $\omega^k$ and $\omega^{n-k}$ that are mirror images in the real axis |
| Chord | Straight line joining two points of a circle |
| Circumradius | Radius of the circle through all vertices of the polygon |
| Centroid | Centre of the polygon; for roots of unity it is the origin |
| Product of roots | $\prod_{k=0}^{n-1}\omega^k=(-1)^{n+1}$ |
| Sum of roots | $0$ for $n\ge2$ |
| Cyclotomic factorisation | $z^n-1=(z-1)(1+z+\dots+z^{n-1})$ |
| Equilateral condition | $z_1+\omega z_2+\omega^2z_3=0$ with $\omega=e^{\pm2\pi i/3}$ |

## Worked examples

### Example 1 (4 marks)

The cube roots of unity are $1,\omega,\omega^2$ with $\omega=e^{2\pi i/3}$. Show that they form an equilateral triangle and find its area.

1. $\omega=\cos\frac{2\pi}{3}+i\sin\frac{2\pi}{3}=-\frac12+\frac{\sqrt3}{2}i$ and $\omega^2=\frac{-1-\sqrt3 i}{2}$ (B1).
2. All three have modulus $1$, and the arguments $0,\frac{2\pi}{3},\frac{4\pi}{3}$ are spaced by $\frac{2\pi}{3}$, so the triangle is equilateral on the unit circle (M1).
3. Side $=|1-\omega|=2\sin\frac{\pi}{3}=2\cdot\frac{\sqrt3}{2}=\sqrt3$ (M1).
4. Area $=\frac{\sqrt3}{4}\times(\text{side})^2=\frac{\sqrt3}{4}\times3=\dfrac{3\sqrt3}{4}$ (A1).

Check with the polygon area formula: $\frac{n}{2}\sin\frac{2\pi}{n}=\frac32\sin\frac{2\pi}{3}=\frac{3\sqrt3}{4}$. ✓

### Example 2 (6 marks)

Let $\omega=e^{2\pi i/5}$. Show that $1+2\cos\frac{2\pi}{5}+2\cos\frac{4\pi}{5}=0$ and deduce the exact value of $\cos\frac{2\pi}{5}$.

1. The roots of $z^5-1$ are $1,\omega,\omega^2,\omega^3,\omega^4$, and their sum is $0$ (B1).
2. Pair conjugates: $\omega^4=\overline{\omega}$ and $\omega^3=\overline{\omega^2}$, so $\omega+\omega^4=2\cos\frac{2\pi}{5}$ and $\omega^2+\omega^3=2\cos\frac{4\pi}{5}$ (M1).
3. Hence $1+2\cos\frac{2\pi}{5}+2\cos\frac{4\pi}{5}=0$ (A1).
4. Let $c=\cos\frac{2\pi}{5}$. Then $\cos\frac{4\pi}{5}=2c^2-1$ (double angle), so $1+2c+2(2c^2-1)=0$, that is $4c^2+2c-1=0$ (M1, A1).
5. $c=\dfrac{-2\pm\sqrt{4+16}}{8}=\dfrac{-1\pm\sqrt5}{4}$. Since $\frac{2\pi}{5}=72^\circ$ is acute, $c>0$, so $c=\dfrac{\sqrt5-1}{4}\approx0.309$ (A1).
6. Also $\cos\frac{4\pi}{5}=2c^2-1=-\dfrac{\sqrt5+1}{4}\approx-0.809$.

### Example 3 (5 marks)

The points $A$ and $B$ represent adjacent vertices of the regular hexagon formed by the sixth roots of unity. Find the side length and the area of the hexagon.

1. The sixth roots are $e^{2k\pi i/6}=e^{k\pi i/3}$, $k=0,\dots,5$: $1$, $e^{i\pi/3}$, $e^{2i\pi/3}$, $-1$, $e^{4i\pi/3}$, $e^{5i\pi/3}$ (B1).
2. They lie on the unit circle and are spaced by $\frac{\pi}{3}$ (M1).
3. Side $=|1-e^{i\pi/3}|=2\sin\frac{\pi}{6}=2\times\frac12=1$. So the hexagon is regular with side $1$, and its opposite vertices are joined by diameter $2$ (M1, A1).
4. Area $=\frac{6}{2}\sin\frac{2\pi}{6}=3\sin\frac{\pi}{3}=\dfrac{3\sqrt3}{2}$ (A1).

### Example 4 (4 marks)

Given $\omega=e^{2\pi i/7}$, evaluate $S=\omega+\omega^2+\omega^3+\omega^4+\omega^5+\omega^6$.

1. Sum of all seven roots of $z^7-1$ is $0$ (M1).
2. So $1+S=0$ (M1).
3. $S=-1$ (A1).
4. Equivalently $S=2\cos\frac{2\pi}{7}+2\cos\frac{4\pi}{7}+2\cos\frac{6\pi}{7}=-1$, which gives $\cos\frac{2\pi}{7}+\cos\frac{4\pi}{7}+\cos\frac{6\pi}{7}=-\frac12$ (A1).

## Exam technique and mark-scheme wording

- "**Show that**" identities with $\omega$: start from the sum or product of the roots of $z^n-1$, or from the geometric series $\frac{\omega^n-1}{\omega-1}$. Do not just state the answer.
- "**Deduce**" exact cosines: form a real equation from conjugate pairs, then solve the quadratic and justify the sign with the size of the angle ($72^\circ$ is acute, $144^\circ$ is obtuse).
- Geometry answers earn marks for saying "equal modulus, so on a circle centred at the origin" and "equal angular spacing of $2\pi/n$, so regular". Do not assume the regular polygon; state why.
- "**Give your answer in exact form**" means surds and fractions: for example $\frac{\sqrt5-1}{4}$ or $\frac{3\sqrt3}{2}$.
- For chord or side lengths, show $|z_1-z_2|=2R\sin\frac{\theta}{2}$ or compute from coordinates; the method mark is for the correct modulus expression.
- For an equilateral-triangle condition, choose the root $\omega=e^{2\pi i/3}$ or its conjugate to match the orientation, and say which order of vertices you used.
- AO2 questions combine roots of unity with geometry (areas, lengths, angles) or with series; state the link to $z^n-1$ explicitly.

## Common examiner mistakes

1. Writing the roots as $\cos\frac{k\pi}{n}+i\sin\frac{k\pi}{n}$. The argument is $\frac{2k\pi}{n}$.
2. Forgetting the vertex at $1$: the list is $k=0,\dots,n-1$, so it starts with $1$.
3. Confusing the roots of unity with the roots of $z^n=-1$ or $z^n=i$.
4. Treating conjugate pairs wrongly: $\omega^{n-k}=\overline{\omega^k}$, and the real parts are cosines, not sines.
5. Solving the quadratic for $\cos\frac{2\pi}{5}$ and keeping the negative root; $72^\circ$ is acute so the cosine is positive.
6. Using degrees in $\omega=e^{2\pi i/n}$; the exponential form uses radians.
7. Reporting the hexagon's area as $\frac{3\sqrt3}{4}$ (that is the equilateral-triangle area) instead of $\frac{3\sqrt3}{2}$.
8. Claiming that a set of roots forms a regular polygon without checking equal spacing: the roots of $z^n=w$ do, but arbitrary points on a circle do not.

## Self-check quiz

1. Write down the four fourth roots of unity in exponential form and show that their sum is $0$.
2. Let $\omega=e^{2\pi i/3}$. Simplify $\omega^2+\omega^4$.
3. For $\omega=e^{2\pi i/5}$, find $|1-\omega|$ correct to 3 significant figures.
4. Show that the product of the $n$th roots of unity is $(-1)^{n+1}$.
5. Write $z^4-1$ as a product of four linear factors with complex coefficients.
6. For $\omega=e^{2\pi i/3}$, find $|\omega^2-\omega|$.
7. Given $\cos\frac{2\pi}{5}=\frac{\sqrt5-1}{4}$, use a double-angle formula to show that $\cos\frac{\pi}{5}=\frac{\sqrt5+1}{4}$.
8. Show that the area of the regular hexagon whose vertices are the sixth roots of unity is $\frac{3\sqrt3}{2}$, and find the length of the chord joining two vertices with one vertex between them.

```youtube
id: v7gbhYxr1NA
title: A-Level Further Maths B11-01 Complex Numbers: Geometrical Problem 1
channel: TLMaths
```

## Self-check answers

1. $e^{0}$, $e^{i\pi/2}$, $e^{i\pi}$, $e^{3i\pi/2}$, that is $1,\,i,\,-1,\,-i$ (B1). Sum $=(1-1)+i-i=0$ (B1).
2. $\omega^4=\omega^3\cdot\omega=\omega$ (M1), so $\omega^2+\omega^4=\omega^2+\omega=-1$, using $1+\omega+\omega^2=0$ (A1).
3. $|1-e^{2\pi i/5}|=2\sin\frac{\pi}{5}=2\sin36^\circ\approx1.176$ (M1), so $1.18$ to 3 s.f. (A1).
4. $z^n-1=\prod_{k=0}^{n-1}(z-\omega^k)$; putting $z=0$ gives $-1=(-1)^n\prod\omega^k$, so $\prod\omega^k=(-1)^{n+1}$ (M1, A1).
5. $z^4-1=(z-1)(z-i)(z+1)(z+i)$ (M1, A1).
6. $|\omega^2-\omega|=|e^{4\pi i/3}-e^{2\pi i/3}|=2\sin\frac{\pi}{3}=\sqrt3$, using the chord formula with $\theta=\frac{2\pi}{3}$ (M1, A1).
7. $\cos\frac{2\pi}{5}=2\cos^2\frac{\pi}{5}-1$, so $\cos^2\frac{\pi}{5}=\frac{1+\frac{\sqrt5-1}{4}}{2}=\frac{3+\sqrt5}{8}$ (M1); $\cos\frac{\pi}{5}>0$, so $\cos\frac{\pi}{5}=\frac{\sqrt5+1}{4}$ since $\left(\frac{\sqrt5+1}{4}\right)^2=\frac{6+2\sqrt5}{16}=\frac{3+\sqrt5}{8}$ (A1).
8. Area $=\frac{6}{2}\sin\frac{2\pi}{6}=3\sin\frac{\pi}{3}=\frac{3\sqrt3}{2}$ (M1, A1). One vertex between the endpoints: angle $=2\times\frac{\pi}{3}=\frac{2\pi}{3}$; chord $=2\sin\frac{\pi}{3}=\sqrt3$ (A1).
