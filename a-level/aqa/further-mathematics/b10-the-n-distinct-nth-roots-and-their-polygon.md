**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B10.

## What you need to know

**Analogy:** finding the $n$th roots of a complex number is like finding every spoke of a wheel that lands on the same mark after one full turn: the hub is the origin, the spokes are equally spaced and there are exactly $n$ of them.

### 1. Starting point: modulus–argument form and De Moivre's theorem

A **complex number** is a number $z=x+iy$ with $x,y\in\mathbb{R}$ and $i^2=-1$. Its **modulus** is $|z|=\sqrt{x^2+y^2}$ and its **argument** $\arg z$ is the angle from the positive real axis, measured anticlockwise.

Every non-zero complex number can be written in **modulus–argument (polar) form** and in **exponential form**:

$$z=r(\cos\theta+i\sin\theta)=re^{i\theta},$$

where $r=|z|>0$ and $\theta=\arg z$. Euler's formula is $e^{i\theta}=\cos\theta+i\sin\theta$.

**De Moivre's theorem** says that for every integer $n$:

$$(r e^{i\theta})^n=r^n e^{in\theta}.$$

In words: raising to a power raises the modulus to that power and multiplies the argument by that power. This is the tool that makes $n$th roots possible.

### 2. The problem: solve $z^n=w$

Here $n$ is a positive integer, $w$ is a given non-zero complex number, and we want **every** complex number $z$ with $z^n=w$. Such a $z$ is called an **$n$th root** of $w$.

**Method (numbered steps):**

1. Write $w$ in exponential form: $w=re^{i\theta}$, where $r=|w|$ and $\theta=\arg w$ in radians. If $w$ is given as $x+iy$, first compute $r=\sqrt{x^2+y^2}$ and then $\theta$ from $\tan\theta=y/x$ with the correct quadrant.
2. Write the unknown root as $z=\rho e^{i\varphi}$, with $\rho>0$ and $\varphi$ a real angle in radians.
3. Apply De Moivre: $z^n=\rho^n e^{in\varphi}$.
4. Equate moduli: $\rho^n=r$, so $\rho=r^{1/n}$ (the positive real $n$th root).
5. Equate arguments. Two arguments describe the same point when they differ by a whole number of turns, so $n\varphi=\theta+2k\pi$, where $k$ is any integer. Hence $\varphi=\dfrac{\theta+2k\pi}{n}$.
6. List the distinct roots. Replacing $k$ by $k+n$ adds $2\pi$ to $\varphi$, which gives the same point. So exactly $n$ distinct roots occur, for $k=0,1,2,\dots,n-1$:

$$z_k=r^{1/n}\left(\cos\frac{\theta+2k\pi}{n}+i\sin\frac{\theta+2k\pi}{n}\right)=r^{1/n}e^{i\frac{\theta+2k\pi}{n}}.$$

7. State the roots in the form the question asks for: exponential form $r^{1/n}e^{i\alpha}$, modulus–argument form, or $a+ib$ using exact values ($\sqrt2$, $\sqrt3$, etc.) or 3 significant figures.

**Why there are no others:** the equation $z^n-w=0$ is a polynomial equation of degree $n$, so it has at most $n$ roots. We have found $n$ distinct ones, so these are all of them.

### 3. The roots form a regular $n$-gon

Look at the formula $z_k=r^{1/n}e^{i(\theta+2k\pi)/n}$:

- Every root has the same modulus $r^{1/n}$, so all $n$ roots lie on the circle centred at the origin with radius $r^{1/n}$.
- Going from $z_k$ to $z_{k+1}$ adds $\dfrac{2\pi}{n}$ to the argument, so each root is a rotation of the previous one about the origin through $\dfrac{2\pi}{n}$ radians (that is $\dfrac{360^\circ}{n}$).

A set of $n$ equally spaced points on a circle is a **regular $n$-gon**. So the $n$th roots of $w$ are the vertices of a regular $n$-gon centred at the origin, with the first vertex $z_0=r^{1/n}e^{i\theta/n}$.

Useful consequences for any $n\ge 2$:

$$\sum_{k=0}^{n-1}z_k=0,\qquad \prod_{k=0}^{n-1}z_k=(-1)^{n+1}w.$$

The sum is zero because the coefficient of $z^{n-1}$ in $z^n-w$ is $0$. The product follows from $z^n-w=\prod_{k=0}^{n-1}(z-z_k)$: putting $z=0$ gives $-w=(-1)^n\prod z_k$.

### 4. Factorising $z^n-w$

The same factorisation is often asked:

$$z^n-w=\prod_{k=0}^{n-1}\left(z-z_k\right).$$

For example $z^3-8=(z-2)(z^2+2z+4)$, and the quadratic gives the two non-real cube roots.

### 5. Checklist for the method

1. Convert $w$ to $re^{i\theta}$; check the quadrant of $\theta$.
2. Take the positive real $n$th root of $r$ for the modulus.
3. Write arguments as $\dfrac{\theta+2k\pi}{n}$ and list $k=0,1,\dots,n-1$.
4. If asked for principal arguments, subtract $2\pi$ from any argument above $\pi$.
5. If exact values are needed, use the special triangles and the unit circle; if a decimal is acceptable, round to 3 significant figures.
6. Check one root by raising it to the power $n$: the modulus must give $r$ and the argument must give $\theta$ modulo $2\pi$.

## Key terms

| Term | Meaning |
| --- | --- |
| Complex number | A number $z=x+iy$, with $x,y\in\mathbb{R}$ and $i^2=-1$ |
| Modulus | $\lvert z\rvert=\sqrt{x^2+y^2}$, the distance of $z$ from the origin |
| Argument | The angle $\theta$ from the positive real axis to the line from the origin to $z$ |
| Modulus–argument form | $z=r(\cos\theta+i\sin\theta)$ |
| Exponential form | $z=re^{i\theta}$ (Euler's formula) |
| De Moivre's theorem | $(re^{i\theta})^n=r^ne^{in\theta}$ for integer $n$ |
| $n$th root of $w$ | A complex number $z$ with $z^n=w$ |
| Radical part | $r^{1/n}$, the positive real $n$th root of the modulus of $w$ |
| Regular $n$-gon | $n$ equally spaced points on a circle |
| Sum of the roots | $\sum z_k=0$ for $n\ge2$ |
| Product of the roots | $\prod z_k=(-1)^{n+1}w$ |
| Principal root | $z_0=r^{1/n}e^{i\theta/n}$, the root with argument $\theta/n$ |
| Whole turns | Adding $2k\pi$ to an argument gives the same point |

## Worked examples

### Example 1 (3 marks)

Find the cube roots of $8e^{i\pi/2}$ in the form $a+ib$.

1. Modulus and argument of $w=8e^{i\pi/2}$: $r=8$, $\theta=\pi/2$ (M1).
2. Root modulus: $\rho=8^{1/3}=2$. Root arguments: $\dfrac{\pi/2+2k\pi}{3}=\dfrac{\pi}{6},\dfrac{5\pi}{6},\dfrac{3\pi}{2}$ for $k=0,1,2$ (M1).
3. Convert to $a+ib$: $2(\cos\frac{\pi}{6}+i\sin\frac{\pi}{6})=\sqrt3+i$; $2(\cos\frac{5\pi}{6}+i\sin\frac{5\pi}{6})=-\sqrt3+i$; $2(\cos\frac{3\pi}{2}+i\sin\frac{3\pi}{2})=-2i$ (A1).

Roots: $\sqrt3+i$, $-\sqrt3+i$, $-2i$. They form an equilateral triangle on the circle $|z|=2$. Check: $(\sqrt3+i)^3=8e^{i\pi/2}$. ✓

### Example 2 (4 marks)

Solve $z^4=-16$, giving roots in the form $a+ib$.

1. Write $-16=16e^{i\pi}$: $r=16$, $\theta=\pi$ (B1).
2. Modulus $=16^{1/4}=2$; arguments $\dfrac{\pi+2k\pi}{4}=\dfrac{\pi}{4},\dfrac{3\pi}{4},\dfrac{5\pi}{4},\dfrac{7\pi}{4}$ (M1).
3. Convert: $2e^{i\pi/4}=\sqrt2+i\sqrt2$, $2e^{i3\pi/4}=-\sqrt2+i\sqrt2$, $2e^{i5\pi/4}=-\sqrt2-i\sqrt2$, $2e^{i7\pi/4}=\sqrt2-i\sqrt2$ (M1, A1).

Roots: $\pm\sqrt2\pm i\sqrt2$ (all four sign combinations). They form a square of side $2\sqrt2$ centred at the origin.

### Example 3 (5 marks)

Solve $z^3=2-2i$, giving arguments in radians correct to 3 significant figures in $(-\pi,\pi]$.

1. $|w|=\sqrt{2^2+(-2)^2}=\sqrt8=2\sqrt2$ and $\arg w=-\dfrac{\pi}{4}$ (fourth quadrant) (M1).
2. Modulus of each root: $(2\sqrt2)^{1/3}=2^{1/2}=\sqrt2$ (since $(\sqrt2)^3=2\sqrt2$) (M1).
3. Arguments: $\dfrac{-\pi/4+2k\pi}{3}$ gives $k=0$: $-\dfrac{\pi}{12}$; $k=1$: $\dfrac{7\pi}{12}$; $k=2$: $\dfrac{15\pi}{12}=\dfrac{5\pi}{4}$, which is $-\dfrac{3\pi}{4}$ in the principal range (M1, A1).
4. State the roots: $\sqrt2e^{-i\pi/12}$, $\sqrt2e^{7\pi i/12}$, $\sqrt2e^{-3\pi i/4}$. Numerically: $1.37-0.366i$, $-0.366+1.37i$, $-1-1i$ (A1).

## Exam technique and mark-scheme wording

- "**Find the $n$th roots**" means find all $n$ of them. A method mark (M1) is usually for using $r^{1/n}$ and $(\theta+2k\pi)/n$; an accuracy mark (A1) is for the correct list of roots.
- Show the step $n\varphi=\theta+2k\pi$ explicitly. Examiners look for the $2k\pi$ term; roots found from $\theta/n$ alone usually lose marks.
- Draw a small Argand diagram, even when it is not asked for. It shows the regular polygon, helps you list roots in order and can earn an accuracy or explanation mark.
- "'**Give your answers in the form $re^{i\theta}$**'" wants $r$ positive and $\theta$ in radians. "'**In the form $a+ib$**'" wants exact surds where possible.
- "**Deduce**" or "**Hence**" after finding roots: use the roots you just found, for example to factorise $z^n-w$ or to sum a series of roots.
- For AO2/AO3 questions on the polygon, say why the points lie on a circle (equal modulus) and why they are equally spaced (arguments differ by $2\pi/n$).
- Do not accept degrees in a question that specifies radians; the $2k\pi$ formula uses radians.

## Common examiner mistakes

1. Using only $\theta/n$ and missing roots. Always add $2k\pi$ before dividing by $n$.
2. Listing $n+1$ roots, for example $k=0$ to $n$. Stop at $k=n-1$.
3. Taking the wrong real root of $r$: $\rho$ must be positive, so $\rho=r^{1/n}$ is the positive real root.
4. Getting the quadrant of $\theta$ wrong when $w$ is given as $x+iy$; for example writing $\arg(-2+2i)=\pi/4$ instead of $3\pi/4$.
5. Writing arguments outside $(-\pi,\pi]$ when the question requires principal arguments: subtract $2\pi$ where needed.
6. Mixing degrees and radians, for example writing $2k\pi$ and then giving answers in degrees.
7. Forgetting that the roots are equally spaced about the origin, which leads to wrong polygons for the sum or product of roots.

## Self-check quiz

1. Find the two square roots of $9e^{i\pi}$ in the form $a+ib$.
2. Solve $z^3=1$, giving all three roots in the form $a+ib$.
3. How many distinct fifth roots has $32e^{i\pi/5}$, and what polygon do they form?
4. Show that the sum of the $n$ roots of $z^n=w$ is $0$ for $n\ge2$.
5. Solve $z^4=16$, giving roots in the form $a+ib$.
6. Solve $z^2=1+i\sqrt3$, giving answers in exponential form with principal arguments.
7. Find the fifth root of $32e^{i\pi/2}$ with the largest argument in $(-\pi,\pi]$, in the form $a+ib$ to 3 significant figures.
8. Factorise $z^3-8$ into a real linear factor and two linear factors with non-real coefficients, and give the two non-real roots in the form $a+ib$.

```youtube
id: 8P71909LlCw
title: A-Level Further Maths B10-04 Complex Numbers: The nth Roots of any Complex Number
channel: TLMaths
```

## Self-check answers

1. Modulus $9^{1/2}=3$; arguments $(\pi+2k\pi)/2=\pi/2,\,3\pi/2$ (M1). Roots $3e^{i\pi/2}=3i$ and $3e^{i3\pi/2}=-3i$ (A1).
2. $1=1e^{i0}$; modulus $1$; arguments $0,\,2\pi/3,\,4\pi/3$ (M1). Roots $1$, $-\dfrac12+\dfrac{\sqrt3}{2}i$, $-\dfrac12-\dfrac{\sqrt3}{2}i$ (A1).
3. Exactly $5$ roots (modulus $2$, arguments $\dfrac{\pi/5+2k\pi}{5}$ for $k=0,\dots,4$) (B1); they form a regular pentagon centred at the origin on the circle $|z|=2$ (B1).
4. $z^n-w=0$ has coefficient $0$ for $z^{n-1}$, and the sum of the roots equals minus that coefficient divided by the leading coefficient, so the sum is $0$ (B1, B1). Alternatively the roots are rotations of each other through $2\pi/n$ and centre at the origin.
5. $16=16e^{i0}$; modulus $2$; arguments $0,\pi/2,\pi,3\pi/2$ (M1). Roots $2,\,2i,\,-2,\,-2i$ (A1).
6. $|w|=2$, $\arg w=\pi/3$; roots $\sqrt2e^{i\pi/6}$ and $\sqrt2e^{i(\pi/3+2\pi)/2}=\sqrt2e^{i7\pi/6}$ (M1, A1).
7. Arguments $\dfrac{\pi/2+2k\pi}{5}=\dfrac{\pi}{10},\dfrac{\pi}{2},\dfrac{9\pi}{10},\dfrac{13\pi}{10},\dfrac{17\pi}{10}$; in $(-\pi,\pi]$ these are $\dfrac{\pi}{10},\dfrac{\pi}{2},\dfrac{9\pi}{10},-\dfrac{7\pi}{10},-\dfrac{3\pi}{10}$, so the largest is $\dfrac{9\pi}{10}$ (M1). Root $2e^{9\pi i/10}=2(\cos162^\circ+i\sin162^\circ)\approx-1.90+0.618i$ (A1).
8. $z^3-2^3=(z-2)(z^2+2z+4)$ (M1); $z^2+2z+4=0$ gives $z=-1\pm\sqrt3\,i$ (A1). Product: $(z-2)(z+1-\sqrt3\,i)(z+1+\sqrt3\,i)$ (A1).
