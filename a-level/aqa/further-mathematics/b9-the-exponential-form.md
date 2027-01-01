**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B9.

## What you need to know

Before you start: a **complex number** is $z=x+iy$ with $i^2=-1$, modulus $\lvert z\rvert=\sqrt{x^2+y^2}$ and principal argument $\theta$ in $(-\pi,\pi]$ measured anticlockwise from the positive real axis. In radians, $\cos\theta$ and $\sin\theta$ have the Maclaurin series you met in D5. This note builds the **exponential form** $z=re^{i\theta}$, Euler's formula, and the rules for multiplying, dividing and taking powers in that form.

**Analogy:** the formula for $e^x$ is a recipe: $1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots$. Feed it $x=i\theta$ and the pieces with even powers of $i$ collect into $\cos\theta$ while the pieces with odd powers collect into $\sin\theta$. The exponential "bends" into a point moving round the unit circle at angle $\theta$.

### 1. Deriving Euler's formula

The Maclaurin series, valid for all real $x$ and all $\theta$ (in radians), are:
$$e^x=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\frac{x^4}{4!}+\cdots, \qquad \cos\theta=1-\frac{\theta^2}{2!}+\frac{\theta^4}{4!}-\cdots, \qquad \sin\theta=\theta-\frac{\theta^3}{3!}+\frac{\theta^5}{5!}-\cdots.$$
Substitute $x=i\theta$ into the series for $e^x$, using $i^2=-1$, $i^3=-i$, $i^4=1$:
$$e^{i\theta}=1+i\theta-\frac{\theta^2}{2!}-i\frac{\theta^3}{3!}+\frac{\theta^4}{4!}+i\frac{\theta^5}{5!}-\cdots.$$
Collect the terms without $i$ and the terms with $i$:
$$e^{i\theta}=\left(1-\frac{\theta^2}{2!}+\frac{\theta^4}{4!}-\cdots\right)+i\left(\theta-\frac{\theta^3}{3!}+\frac{\theta^5}{5!}-\cdots\right)=\cos\theta+i\sin\theta.$$
This is **Euler's formula**:
$$e^{i\theta}=\cos\theta+i\sin\theta \qquad (\theta \text{ in radians}).$$

### 2. Exponential form of a complex number

Any complex number $z$ with modulus $r$ and argument $\theta$ can be written
$$z=r(\cos\theta+i\sin\theta)=re^{i\theta}.$$
Use the principal argument $-\pi<\theta\le\pi$ unless the question says otherwise. Special values:
$$1=e^{0}=1, \qquad i=e^{i\pi/2}, \qquad -1=e^{i\pi}, \qquad -i=e^{-i\pi/2}.$$
Euler's identity $e^{i\pi}+1=0$ is the special case $\theta=\pi$.

### 3. Rules in exponential form

For $r_1,r_2>0$ and real angles $\theta_1,\theta_2$:
1. **Multiply:** $r_1e^{i\theta_1}\cdot r_2e^{i\theta_2}=r_1r_2\,e^{i(\theta_1+\theta_2)}$. Moduli multiply, arguments add.
2. **Divide:** $\dfrac{r_1e^{i\theta_1}}{r_2e^{i\theta_2}}=\dfrac{r_1}{r_2}\,e^{i(\theta_1-\theta_2)}$. Moduli divide, arguments subtract.
3. **Power:** $(re^{i\theta})^n=r^ne^{in\theta}$ for every integer $n$ (this is De Moivre's theorem in disguise, note B8).
4. **Conjugate:** $\overline{re^{i\theta}}=re^{-i\theta}$, and $z\bar z=r^2$.
5. **Modulus and argument of a product:** $\lvert z_1z_2\rvert=\lvert z_1\rvert\lvert z_2\rvert$ and $\arg(z_1z_2)=\arg z_1+\arg z_2$ reduced modulo $2\pi$.
6. **Roots:** if $z^n=re^{i\theta}$ then the $n$ distinct $n$th roots are $z_k=r^{1/n}e^{i(\theta+2k\pi)/n}$ for $k=0,1,\ldots,n-1$ (note B10).

**Geometric meaning.** Multiplying by $re^{i\theta}$ enlarges the Argand diagram by scale factor $r$ about the origin and then rotates by angle $\theta$ anticlockwise. For example, multiplying by $i=e^{i\pi/2}$ is a quarter turn.

### 4. Two useful consequences

**Trigonometric functions from exponentials.** Adding and subtracting $e^{i\theta}=\cos\theta+i\sin\theta$ and $e^{-i\theta}=\cos\theta-i\sin\theta$:
$$\cos\theta=\frac{e^{i\theta}+e^{-i\theta}}{2}, \qquad \sin\theta=\frac{e^{i\theta}-e^{-i\theta}}{2i}.$$
These turn powers of $\cos$ and $\sin$ into sums of complex exponentials (note B8).

**Sums and roots of unity by symmetry.** If $\omega=e^{2\pi i/3}$ then $\omega^3=e^{2\pi i}=1$, and since $\omega\ne1$, $\omega^2+\omega+1=0$. Multiplying by $e^{i\theta}$ gives a neat proof that $\cos\theta+\cos\left(\theta+\frac{2\pi}{3}\right)+\cos\left(\theta+\frac{4\pi}{3}\right)=0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Euler's formula | $e^{i\theta}=\cos\theta+i\sin\theta$ for a real angle $\theta$ in radians. |
| Exponential form | $z=re^{i\theta}$, with $r=\lvert z\rvert$ and $\theta=\arg z$ (principal argument). |
| Euler's identity | $e^{i\pi}+1=0$, the case $\theta=\pi$ of Euler's formula. |
| Maclaurin series | $f(x)=f(0)+f'(0)x+\frac{f''(0)}{2!}x^2+\cdots$, used to derive Euler's formula. |
| Modulus | $\lvert re^{i\theta}\rvert=r$, the distance from the origin. |
| Argument | The angle $\theta$ in $re^{i\theta}$, defined modulo $2\pi$; principal value in $(-\pi,\pi]$. |
| Conjugate | $\overline{re^{i\theta}}=re^{-i\theta}$, reflection in the real axis. |
| Product rule | Multiply moduli and add arguments. |
| Quotient rule | Divide moduli and subtract arguments. |
| De Moivre's theorem | $(e^{i\theta})^n=e^{in\theta}$ for integer $n$; the power rule in exponential form. |
| Rotation | Multiplying by $e^{i\alpha}$ rotates a point about the origin by angle $\alpha$ anticlockwise. |
| $n$th roots | $z_k=r^{1/n}e^{i(\theta+2k\pi)/n}$ for $k=0,\ldots,n-1$; $n$ distinct values spaced by $\frac{2\pi}{n}$. |
| Roots of unity | The solutions of $z^n=1$, namely $e^{2k\pi i/n}$; they form a regular $n$-gon on the unit circle. |

## Worked examples

### Example 1 — converting and raising to a power

Write $z=-\sqrt3+i$ in the form $re^{i\theta}$ with $-\pi<\theta\le\pi$, and hence find $z^3$ in Cartesian form. (4 marks)

1. Modulus: $r=\sqrt{(-\sqrt3)^2+1^2}=\sqrt{3+1}=2$. (M1)
2. $z$ lies in the second quadrant, so $\theta=\pi-\arctan\frac{1}{\sqrt3}=\pi-\frac{\pi}{6}=\frac{5\pi}{6}$. (M1)
3. Hence $z=2e^{5i\pi/6}$. (A1)
4. $z^3=2^3e^{5i\pi/2}=8e^{i(\pi/2+2\pi)}=8e^{i\pi/2}=8i$. (A1)

Check by direct multiplication: $(-\sqrt3+i)^2=3-2\sqrt3\,i-1=2-2\sqrt3\,i$; then $(2-2\sqrt3\,i)(-\sqrt3+i)=-2\sqrt3+2i+6i+2\sqrt3=8i$.

### Example 2 — simplifying a quotient

Simplify $\dfrac{(1+i)^4}{(\sqrt3+i)^2}$, giving the answer in Cartesian form. (5 marks)

1. $1+i=\sqrt2\,e^{i\pi/4}$, so $(1+i)^4=(\sqrt2)^4e^{i\pi}=4e^{i\pi}=-4$. (M1)
2. $\sqrt3+i=2e^{i\pi/6}$, so $(\sqrt3+i)^2=4e^{i\pi/3}$. (M1)
3. Quotient: $\dfrac{-4}{4e^{i\pi/3}}=-e^{-i\pi/3}=e^{i\pi}e^{-i\pi/3}=e^{2i\pi/3}$. (M1)
4. Convert: $e^{2i\pi/3}=\cos\frac{2\pi}{3}+i\sin\frac{2\pi}{3}$. (M1)
5. Answer: $-\frac12+\frac{\sqrt3}{2}i$. (A1)

Check: $(1+i)^2=2i$, so $(1+i)^4=(2i)^2=-4$; and $-e^{-i\pi/3}=-\left(\frac12-\frac{\sqrt3}{2}i\right)=-\frac12+\frac{\sqrt3}{2}i$.

### Example 3 — solving an equation with exponentials

Solve $z^4=-16$, giving the roots in exponential form with principal arguments and in Cartesian form. (4 marks)

1. $-16=16e^{i\pi}$. (M1)
2. $z=16^{1/4}e^{i(\pi+2k\pi)/4}=2e^{i(2k+1)\pi/4}$ for $k=0,1,2,3$. (M1)
3. Roots: $2e^{i\pi/4}$, $2e^{3i\pi/4}$, $2e^{-3i\pi/4}$ and $2e^{-i\pi/4}$ (principal arguments). (A1)
4. Cartesian form: $\sqrt2+\sqrt2 i$, $-\sqrt2+\sqrt2 i$, $-\sqrt2-\sqrt2 i$, $\sqrt2-\sqrt2 i$. (A1)

Check: $(\sqrt2+\sqrt2 i)^2=2+4i-2=4i$, so $(\sqrt2+\sqrt2 i)^4=(4i)^2=-16$.

### Example 4 — a symmetry proof with roots of unity

Show that $1+e^{2\pi i/3}+e^{4\pi i/3}=0$, and deduce that $\cos\theta+\cos\left(\theta+\frac{2\pi}{3}\right)+\cos\left(\theta+\frac{4\pi}{3}\right)=0$. (4 marks)

1. Let $\omega=e^{2\pi i/3}$. Then $\omega^2=e^{4\pi i/3}$ and $\omega^3=e^{2\pi i}=1$. (M1)
2. So $0=\omega^3-1=(\omega-1)(\omega^2+\omega+1)$. Since $\omega\ne1$, $1+\omega+\omega^2=0$. (A1)
3. Multiply by $e^{i\theta}$: $e^{i\theta}+e^{i(\theta+2\pi/3)}+e^{i(\theta+4\pi/3)}=0$. (M1)
4. Take real parts: $\cos\theta+\cos\left(\theta+\frac{2\pi}{3}\right)+\cos\left(\theta+\frac{4\pi}{3}\right)=0$. (A1)

## Exam technique and mark-scheme wording

- "**Write $z$ in the form $re^{i\theta}$**": the M1 is for the modulus, the M1 (or A1) for the argument in the correct quadrant, and a final A1 for the full form. Always give the argument in the stated range; a wrong quadrant loses the accuracy mark.
- "**Give your answer in the form $e^{i\theta}$**" or "in exponential form": leave the answer as $re^{i\theta}$ with a simplified modulus (a surd or power) and a simplified angle as a multiple of $\pi$.
- "**Use the fact that $e^{i\theta}=\cos\theta+i\sin\theta$**": show one exponential step and one real/imaginary comparison step. For "deduce" parts, state clearly "taking real parts" or "taking imaginary parts".
- "**Solve $z^n=w$**": first write $w=re^{i\theta}$, then include the $+2k\pi$ term, then list exactly $n$ roots with $k=0,\ldots,n-1$. State the number of distinct roots; roots that differ by $2\pi$ are the same root.
- Show $r$ and $\theta$ separately before combining. For products and quotients, writing "moduli multiply and arguments add" earns the reasoning mark and guards against sign errors.
- AO2 marks come from interpreting the geometry (rotation, enlargement, regular polygon on a circle). AO3 marks come from choosing exponential form to simplify a large power such as $(1+i)^{20}$ instead of expanding.

## Common examiner mistakes

1. Using degrees in $e^{i\theta}$. Correct: the derivation uses the Maclaurin series in radians; $e^{i\pi}=-1$, not $e^{i180}=-1$.
2. Choosing the wrong quadrant for the argument. Correct: sketch the Argand diagram; for $-\sqrt3+i$ the argument is $\pi-\frac{\pi}{6}=\frac{5\pi}{6}$, not $-\frac{\pi}{6}$.
3. Leaving the argument outside the principal range. Correct: reduce by $2\pi$, for example $e^{5i\pi/2}=e^{i\pi/2}$.
4. Writing $\lvert e^{i\theta}\rvert=\theta$ or forgetting it is $1$. Correct: $\lvert e^{i\theta}\rvert=1$, so $e^{i\theta}$ lies on the unit circle.
5. Confusing the conjugate with the reciprocal: $\overline{re^{i\theta}}=re^{-i\theta}$ while $\frac{1}{re^{i\theta}}=\frac1r e^{-i\theta}$. Correct: same angle change, different modulus; they are equal only when $r=1$.
6. Losing a sign in $e^{-i\pi/2}$. Correct: $-i=e^{-i\pi/2}$, so $1/i=e^{-i\pi/2}\cdot e^{-i\pi/2}$ is wrong; $1/i=-i=e^{-i\pi/2}$ directly.
7. Listing repeated roots in $z^n=w$. Correct: take $k=0,1,\ldots,n-1$ only; there are exactly $n$ distinct roots.
8. Dropping the $2k\pi$ term before dividing by $n$. Correct: divide $(\theta+2k\pi)$ by $n$, giving roots spaced by $\frac{2\pi}{n}$.

## Self-check quiz

1. Write $1-i$ in exponential form $re^{i\theta}$ with $-\pi<\theta\le\pi$.
2. Evaluate $\left(e^{i\pi/5}\right)^{10}$.
3. Write $e^{2\pi i/3}$ in Cartesian form.
4. Multiply $2e^{i\pi/6}$ by $3e^{i\pi/4}$, giving the answer in exponential form.
5. Simplify $\dfrac{6e^{2\pi i/3}}{2e^{\pi i/6}}$, giving the answer in Cartesian form.
6. Show that $\lvert e^{i\theta}\rvert=1$ and describe the locus of the point $e^{i\theta}$ as $\theta$ runs from $0$ to $2\pi$.
7. Solve $z^2=-9$, giving the roots in exponential form with principal arguments.

```youtube
id: e4KM13j2wgw
title: Complex Numbers - Exponential Form or Euler's Form | ExamSolutions Maths Revision Tutorials
channel: ExamSolutions
```

## Self-check answers

1. $r=\sqrt{1^2+(-1)^2}=\sqrt2$ (M1); fourth quadrant, $\theta=-\frac{\pi}{4}$, so $1-i=\sqrt2\,e^{-i\pi/4}$ (A1).
2. $\left(e^{i\pi/5}\right)^{10}=e^{10i\pi/5}=e^{2\pi i}=1$ (M1, A1).
3. $e^{2\pi i/3}=\cos\frac{2\pi}{3}+i\sin\frac{2\pi}{3}=-\frac12+\frac{\sqrt3}{2}i$ (M1, A1).
4. $2\cdot3\,e^{i(\pi/6+\pi/4)}=6e^{i(2\pi/12+3\pi/12)}=6e^{5\pi i/12}$ (M1, A1).
5. $\frac62 e^{i(2\pi/3-\pi/6)}=3e^{i(4\pi/6-\pi/6)}=3e^{i\pi/2}=3i$ (M1, A1).
6. $\lvert e^{i\theta}\rvert=\lvert\cos\theta+i\sin\theta\rvert=\sqrt{\cos^2\theta+\sin^2\theta}=1$ (M1, A1). The locus is the unit circle centred at the origin, traced anticlockwise once as $\theta$ goes from $0$ to $2\pi$ (A1).
7. $-9=9e^{i\pi}$ (M1), so $z=9^{1/2}e^{i(\pi+2k\pi)/2}=3e^{i(\pi/2+k\pi)}$ for $k=0,1$ (M1); roots $3e^{i\pi/2}=3i$ and $3e^{-i\pi/2}=-3i$ (A1).
