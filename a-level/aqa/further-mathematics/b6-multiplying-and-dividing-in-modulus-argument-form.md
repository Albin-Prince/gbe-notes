**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B6.

## What you need to know

**Analogy:** Multiplying by a complex number written as $r(\cos\theta+i\sin\theta)$ is a stretch and a turn: the lengths multiply and the angles add, like zooming a camera and twisting it at the same time. Dividing does the reverse: lengths divide and the turn is taken back off.

### 1. Modulus–argument form

A complex number is a number $z=x+iy$, where $x$ and $y$ are real and $i^2=-1$. On an Argand diagram, $z$ is the point $(x,y)$, with the real part on the horizontal axis and the imaginary part on the vertical axis.

The same point is also fixed by two numbers:

- the **modulus** $r=\lvert z\rvert=\sqrt{x^2+y^2}$, its distance from the origin ($r>0$ for $z\ne0$);
- the **argument** $\theta=\arg z$, the angle measured anticlockwise from the positive real axis. The **principal argument** is the value in $(-\pi,\pi]$, that is $-180^\circ<\theta\le180^\circ$.

From the right-angled triangle, $x=r\cos\theta$ and $y=r\sin\theta$. So

$$z=r(\cos\theta+i\sin\theta)=re^{i\theta}.$$

This is the **modulus–argument form**. The $re^{i\theta}$ version uses the exponential form of a complex number (Euler's result, see note B9).

### 2. Converting $x+iy$ to $r(\cos\theta+i\sin\theta)$

1. Find the modulus: $r=\sqrt{x^2+y^2}$.
2. Find the argument from the quadrant, using $\alpha=\arctan\lvert y/x\rvert$ as a reference angle:
   - $x>0$: $\theta=\alpha$;
   - $x<0$, $y\ge0$: $\theta=\pi-\alpha$;
   - $x<0$, $y<0$: $\theta=-\pi+\alpha$;
   - $x=0$: $\theta=\pi/2$ if $y>0$, $\theta=-\pi/2$ if $y<0$.
3. Write $z=r(\cos\theta+i\sin\theta)$ and check with a quick sketch.

To go back to $a+bi$, use $x=r\cos\theta$, $y=r\sin\theta$ and the exact values of $\cos$ and $\sin$.

### 3. Multiplying in modulus–argument form

Let $z_1=r_1(\cos\theta_1+i\sin\theta_1)$ and $z_2=r_2(\cos\theta_2+i\sin\theta_2)$. Multiply out:

$$z_1z_2=r_1r_2\left[(\cos\theta_1\cos\theta_2-\sin\theta_1\sin\theta_2)+i(\sin\theta_1\cos\theta_2+\cos\theta_1\sin\theta_2)\right].$$

The brackets are exactly $\cos(\theta_1+\theta_2)$ and $\sin(\theta_1+\theta_2)$, so

$$z_1z_2=r_1r_2\left[\cos(\theta_1+\theta_2)+i\sin(\theta_1+\theta_2)\right].$$

Therefore:

- $\lvert z_1z_2\rvert=r_1r_2=\lvert z_1\rvert\lvert z_2\rvert$: **moduli multiply**;
- $\arg(z_1z_2)=\theta_1+\theta_2$: **arguments add**, then adjust by a multiple of $2\pi$ to land in $(-\pi,\pi]$.

Geometrically, multiplication by $z_2$ turns the point $z_1$ through $\arg z_2$ and stretches it by $\lvert z_2\rvert$. For example, multiplying by $i$ (modulus $1$, argument $\pi/2$) turns a point $90^\circ$ anticlockwise.

### 4. Dividing in modulus–argument form

First, for a single number, $z_2\cdot\bar z_2=\lvert z_2\rvert^2$, where $\bar z_2=r_2(\cos\theta_2-i\sin\theta_2)$. Hence

$$\frac{1}{z_2}=\frac{\bar z_2}{\lvert z_2\rvert^2}=\frac{1}{r_2}\left[\cos(-\theta_2)+i\sin(-\theta_2)\right].$$

Multiplying the two results:

$$\frac{z_1}{z_2}=\frac{r_1}{r_2}\left[\cos(\theta_1-\theta_2)+i\sin(\theta_1-\theta_2)\right].$$

Therefore:

- $\left\lvert \dfrac{z_1}{z_2}\right\rvert=\dfrac{r_1}{r_2}$: **moduli divide**;
- $\arg\left(\dfrac{z_1}{z_2}\right)=\theta_1-\theta_2$: **arguments subtract** (the bottom argument is taken from the top one).

Method for a quotient such as $\dfrac{1+i}{\sqrt3-i}$:

1. Write the top number in mod–arg form: find $r_1,\theta_1$.
2. Write the bottom number in mod–arg form: find $r_2,\theta_2$ (take care with its quadrant).
3. Divide the moduli: $r_1/r_2$.
4. Subtract the arguments: $\theta_1-\theta_2$, then bring the answer into $(-\pi,\pi]$.
5. Convert to $a+bi$ only if the question asks for that form.

### 5. Integer powers, conjugates and reciprocals

Applying the multiplication rule $n$ times (De Moivre's theorem, developed in note B8):

$$z^n=r^n\left[\cos(n\theta)+i\sin(n\theta)\right]\quad\text{for any integer }n.$$

- Conjugate: $\bar z=r\left[\cos(-\theta)+i\sin(-\theta)\right]$, the reflection in the real axis.
- Reciprocal: $z^{-1}=\dfrac{1}{r}\left[\cos(-\theta)+i\sin(-\theta)\right]$.

Exact values you will need: $\cos\frac{\pi}{6}=\frac{\sqrt3}{2}$, $\sin\frac{\pi}{6}=\frac12$, $\cos\frac{\pi}{4}=\sin\frac{\pi}{4}=\frac{\sqrt2}{2}$, $\cos\frac{\pi}{3}=\frac12$, $\sin\frac{\pi}{3}=\frac{\sqrt3}{2}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Complex number | A number $z=x+iy$ with $x,y\in\mathbb{R}$ and $i^2=-1$. |
| Real part | $\operatorname{Re}z=x$, the horizontal coordinate on an Argand diagram. |
| Imaginary part | $\operatorname{Im}z=y$, the vertical coordinate on an Argand diagram. |
| Argand diagram | A diagram that plots $z=x+iy$ as the point $(x,y)$. |
| Modulus | $r=\lvert z\rvert=\sqrt{x^2+y^2}$, the distance of $z$ from the origin. |
| Argument | The angle $\theta=\arg z$ from the positive real axis to the line $Oz$, anticlockwise positive. |
| Principal argument | The value of $\arg z$ in $(-\pi,\pi]$. |
| Modulus–argument form | $z=r(\cos\theta+i\sin\theta)$, also written $re^{i\theta}$. |
| Conjugate | $\bar z=x-iy=r(\cos\theta-i\sin\theta)$. |
| Product rule | $\lvert z_1z_2\rvert=\lvert z_1\rvert\lvert z_2\rvert$ and $\arg(z_1z_2)=\arg z_1+\arg z_2$ (modulo $2\pi$). |
| Quotient rule | $\left\lvert z_1/z_2\right\rvert=\lvert z_1\rvert/\lvert z_2\rvert$ and $\arg(z_1/z_2)=\arg z_1-\arg z_2$ (modulo $2\pi$). |
| Integer power rule | $z^n=r^n(\cos n\theta+i\sin n\theta)$ for integer $n$. |

## Worked examples

### Example 1 (6 marks)
$z_1=2\left(\cos\frac{\pi}{3}+i\sin\frac{\pi}{3}\right)$ and $z_2=4\left(\cos\frac{\pi}{6}+i\sin\frac{\pi}{6}\right)$. Find $z_1z_2$ and $z_1/z_2$ in the form $r(\cos\theta+i\sin\theta)$ with $-\pi<\theta\le\pi$, and give $z_1/z_2$ in the form $a+bi$.

**Solution**
1. $z_1z_2$: multiply moduli, add arguments. $\lvert z_1z_2\rvert=2\times4=8$ (M1). $\arg(z_1z_2)=\frac{\pi}{3}+\frac{\pi}{6}=\frac{\pi}{2}$ (M1), which is already in $(-\pi,\pi]$.
$$z_1z_2=8\left(\cos\frac{\pi}{2}+i\sin\frac{\pi}{2}\right)=8i.$$ (A1)
2. $z_1/z_2$: divide moduli, subtract arguments. $\lvert z_1/z_2\rvert=\frac{2}{4}=\frac12$ (M1). $\arg(z_1/z_2)=\frac{\pi}{3}-\frac{\pi}{6}=\frac{\pi}{6}$.
$$z_1/z_2=\frac12\left(\cos\frac{\pi}{6}+i\sin\frac{\pi}{6}\right).$$ (A1)
3. Convert: $\frac12\left(\frac{\sqrt3}{2}+\frac{i}{2}\right)=\frac{\sqrt3}{4}+\frac14 i$ (A1).

### Example 2 (5 marks)
Express $z=\dfrac{1+i}{\sqrt3-i}$ in the form $r(\cos\theta+i\sin\theta)$ with $r>0$ and $-\pi<\theta\le\pi$, and in the form $a+bi$ with exact $a$ and $b$.

**Solution**
1. Top number: $1+i$ has modulus $\sqrt2$ and argument $\frac{\pi}{4}$ (M1).
2. Bottom number: $\sqrt3-i$ lies in the fourth quadrant, modulus $\sqrt{3+1}=2$ (M1), argument $-\frac{\pi}{6}$ (A1).
3. Quotient: modulus $\frac{\sqrt2}{2}$ and argument $\frac{\pi}{4}-\left(-\frac{\pi}{6}\right)=\frac{\pi}{4}+\frac{\pi}{6}=\frac{5\pi}{12}$ (M1), in range.
$$z=\frac{\sqrt2}{2}\left(\cos\frac{5\pi}{12}+i\sin\frac{5\pi}{12}\right).$$ (A1)
4. Exact $a+bi$: multiply top and bottom by the conjugate $\sqrt3+i$: $(1+i)(\sqrt3+i)=(\sqrt3-1)+i(1+\sqrt3)$ and $(\sqrt3-i)(\sqrt3+i)=3+1=4$. So
$$z=\frac{\sqrt3-1}{4}+\frac{\sqrt3+1}{4}i.$$
5. Check: $\frac{\sqrt3-1}{4}=\frac{0.732}{4}=0.183$ and $\frac{\sqrt3+1}{4}=\frac{2.732}{4}=0.683$, which match $\frac{\sqrt2}{2}\cos\frac{5\pi}{12}\approx0.183$ and $\frac{\sqrt2}{2}\sin\frac{5\pi}{12}\approx0.683$.

### Example 3 (3 marks)
Evaluate $(\sqrt3+i)^6$.

**Solution**
1. Write $\sqrt3+i$ in mod–arg form: $r=\sqrt{3+1}=2$ and $\theta=\arctan\frac{1}{\sqrt3}=\frac{\pi}{6}$ (M1).
2. Raise to the sixth power: modulus $2^6=64$, argument $6\times\frac{\pi}{6}=\pi$ (M1).
$$(\sqrt3+i)^6=64(\cos\pi+i\sin\pi)=64(-1+0i)=-64.$$ (A1)

### Example 4 (3 marks)
Given $\lvert z\rvert=3$ and $\arg z=-\frac{2\pi}{3}$ (principal value), find $z$ in the form $a+bi$ with exact values.

**Solution**
1. $x=r\cos\theta=3\cos\left(-\frac{2\pi}{3}\right)=3\times\left(-\frac12\right)=-\frac32$ (M1).
2. $y=r\sin\theta=3\sin\left(-\frac{2\pi}{3}\right)=3\times\left(-\frac{\sqrt3}{2}\right)=-\frac{3\sqrt3}{2}$ (M1).
$$z=-\frac32-\frac{3\sqrt3}{2}i.$$ (A1)
3. Check: the point is in the third quadrant, matching $-\frac{2\pi}{3}$, and $x^2+y^2=\frac94+\frac{27}{4}=9$, so $\lvert z\rvert=3$.

## Exam technique and mark-scheme wording

- **Command words.** *Express in the form* $r(\cos\theta+i\sin\theta)$ means give both $r>0$ and $\theta$ with $-\pi<\theta\le\pi$ (or the stated range). *Evaluate* means simplify to a single exact number. *Hence* means use the result just found; *otherwise* means any valid method.
- **Radians or degrees.** If the question uses $\pi$ or gives no unit, work in radians and write $\theta=\frac{5\pi}{12}$. If the range is given in degrees, use degrees with the symbol, e.g. $75^\circ$.
- **Method marks.** M1 is given for using $\lvert z_1z_2\rvert=r_1r_2$ or $\arg(z_1z_2)=\theta_1+\theta_2$ (or for a correct trig expansion). A1 is given for each correct modulus and argument. In division, a sign error in $\theta_1-\theta_2$ loses the argument accuracy mark but the modulus mark is still earned.
- **Accuracy.** Unless told to approximate, give exact forms: $\frac{\sqrt3}{4}$, $\frac{\pi}{6}$, $64$. A decimal answer such as $0.183+0.683i$ only earns the marks when the question asks for an answer to a given number of significant figures.
- **Mark-scheme wording.** "Accept $z=re^{i\theta}$ in place of $r(\cos\theta+i\sin\theta)$." "Do not accept $\arg=\frac{5\pi}{12}$ written outside the required range" (e.g. $\frac{17\pi}{12}$ is wrong when the principal range is demanded). "Allow argument given as $\frac{\pi}{2}$ or equivalent in degrees only if the question is in degrees."
- **Reasoning (AO2).** A question may ask you to describe what multiplying by a particular complex number does, e.g. "multiplication by $1+i$ is a rotation through $\frac{\pi}{4}$ anticlockwise about the origin and an enlargement of scale factor $\sqrt2$". Name both the turn and the scale factor.
- **Show working.** Even for three-mark questions, write a line with $r$ and $\theta$ separately. A bare final answer gets no method mark if it is wrong, and you lose the chance of follow-through accuracy marks.

## Common examiner mistakes

1. **Adding moduli when multiplying.** $\lvert z_1z_2\rvert=4\times2=8$, not $4+2=6$. Moduli multiply when numbers multiply.
2. **Adding arguments when dividing.** In $\frac{z_1}{z_2}$ the argument is $\theta_1-\theta_2$ (top minus bottom), not $\theta_1+\theta_2$ or $\theta_2-\theta_1$.
3. **Leaving an argument outside the range.** $\frac{2\pi}{3}+\frac{2\pi}{3}=\frac{4\pi}{3}$ is outside $(-\pi,\pi]$; subtract $2\pi$ to get $-\frac{2\pi}{3}$. State this adjustment.
4. **Mixing degrees and radians.** Do not write $z=2(\cos 60^\circ+i\sin 60^\circ)$ when the range for $\theta$ is given in radians; write $\frac{\pi}{3}$. Also do not write $\frac{\pi}{3}^\circ$.
5. **Taking the calculator's inverse tan as the argument.** For $-1+i$, $\arctan(1/-1)=-\frac{\pi}{4}$ from a calculator, but the point is in the second quadrant, so $\theta=\pi-\frac{\pi}{4}=\frac{3\pi}{4}$.
6. **Forgetting the modulus condition.** In $r(\cos\theta+i\sin\theta)$ you must have $r>0$. Writing $r=-2$ with a shifted angle is not accepted.
7. **Computing $r^2$ instead of $r^n$.** For $z^n$ the modulus is $r^n$, e.g. for $(\sqrt3+i)^6$ it is $2^6=64$, not $2\times6=12$.
8. **Dropping a minus in $x=r\cos\theta$.** With $\theta=-\frac{2\pi}{3}$, $\cos\theta=-\frac12$ is negative; keep the signs from the quadrant.

## Self-check quiz

1. Write $z=3\left(\cos\frac{\pi}{6}+i\sin\frac{\pi}{6}\right)$ in the form $a+bi$ with exact values.
2. $z_1=5\left(\cos\frac{2\pi}{3}+i\sin\frac{2\pi}{3}\right)$ and $z_2=2\left(\cos\left(-\frac{\pi}{6}\right)+i\sin\left(-\frac{\pi}{6}\right)\right)$. Find $z_1z_2$ in the form $r(\cos\theta+i\sin\theta)$ and in the form $a+bi$.
3. For the same $z_1$ and $z_2$, find $z_1/z_2$ in the form $r(\cos\theta+i\sin\theta)$ and in the form $a+bi$.
4. Evaluate $(1-\sqrt3\,i)^5$ in the form $a+bi$ with exact values.
5. $z=2e^{3\pi i/4}$. State its modulus and principal argument, and write $z$ in the form $a+bi$ with exact values.
6. $\lvert z_1\rvert=4$ with $\arg z_1=\frac{3\pi}{4}$, and $\lvert z_2\rvert=2$ with $\arg z_2=-\frac{\pi}{2}$. Find $\lvert z_1z_2\rvert$ and the principal value of $\arg(z_1z_2)$.
7. Using modulus–argument form, find $z^3$ in the form $a+bi$ when $z=2-2i$.

```youtube
id: v3VVwL1tYKY
title: A-Level Further Maths B6-02 Complex Numbers: Multiplying Complex Numbers in Modulus-Argument Form
channel: TLMaths
```

```youtube
id: 5Vi_a3NHMQQ
title: Division Rule for the Mod-Arg of two Complex Numbers : ExamSolutions Maths Tutorials
channel: ExamSolutions
```

## Self-check answers

1. $3\left(\frac{\sqrt3}{2}+\frac{i}{2}\right)=\frac{3\sqrt3}{2}+\frac32 i$ (A1 for each part).
2. Modulus $5\times2=10$ (M1); argument $\frac{2\pi}{3}+\left(-\frac{\pi}{6}\right)=\frac{4\pi}{6}-\frac{\pi}{6}=\frac{\pi}{2}$ (M1, A1). So $z_1z_2=10\left(\cos\frac{\pi}{2}+i\sin\frac{\pi}{2}\right)=10i$ (A1).
3. Modulus $\frac{5}{2}$ (M1); argument $\frac{2\pi}{3}-\left(-\frac{\pi}{6}\right)=\frac{4\pi}{6}+\frac{\pi}{6}=\frac{5\pi}{6}$ (M1, A1). So $z_1/z_2=\frac52\left(\cos\frac{5\pi}{6}+i\sin\frac{5\pi}{6}\right)=\frac52\left(-\frac{\sqrt3}{2}+\frac{i}{2}\right)=-\frac{5\sqrt3}{4}+\frac54 i$ (A1).
4. $1-\sqrt3\,i$ has modulus $2$ and argument $-\frac{\pi}{3}$ (M1). Fifth power: $2^5=32$ and $5\times\left(-\frac{\pi}{3}\right)=-\frac{5\pi}{3}\equiv\frac{\pi}{3}$ (M1). So $32\left(\cos\frac{\pi}{3}+i\sin\frac{\pi}{3}\right)=16+16\sqrt3\,i$ (A1, A1).
5. Modulus $2$, principal argument $\frac{3\pi}{4}$ (B1, B1). $z=2\left(\cos\frac{3\pi}{4}+i\sin\frac{3\pi}{4}\right)=2\left(-\frac{\sqrt2}{2}+\frac{\sqrt2}{2}i\right)=-\sqrt2+\sqrt2\,i$ (M1, A1).
6. $\lvert z_1z_2\rvert=4\times2=8$ (A1). $\arg(z_1z_2)=\frac{3\pi}{4}-\frac{\pi}{2}=\frac{\pi}{4}$ (M1, A1).
7. $z=2-2i$ has modulus $\sqrt{4+4}=2\sqrt2$ and argument $-\frac{\pi}{4}$ (M1). Cube: $(2\sqrt2)^3=16\sqrt2$ and $3\times\left(-\frac{\pi}{4}\right)=-\frac{3\pi}{4}$ (M1). So $16\sqrt2\left(-\frac{\sqrt2}{2}-\frac{\sqrt2}{2}i\right)=-16-16i$ (A1). Check directly: $(2-2i)^2=-8i$ and $(-8i)(2-2i)=-16i+16i^2=-16-16i$.
