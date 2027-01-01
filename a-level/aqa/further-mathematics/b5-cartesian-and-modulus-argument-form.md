**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, B5.

## What you need to know

Every complex number $z=x+iy$ can be described in two ways. The **Cartesian form** $z=x+iy$ gives the real part $x$ and the imaginary part $y$: the "steps" along the real and imaginary axes. The **modulus–argument form** gives the distance $r=|z|$ from the origin and the angle $\theta=\arg z$. Both describe the same point; converting between them is just switching between coordinates along the axes and polar coordinates.

For $z=x+iy\ne0$, with $r=|z|=\sqrt{x^2+y^2}$ and $\theta$ the argument:

$$x=r\cos\theta,\qquad y=r\sin\theta,$$

$$z=r(\cos\theta+i\sin\theta).$$

Here $r>0$, and $\theta$ is in radians (in A-level Further Maths). Using the principal argument $-\pi<\theta\le\pi$ makes the form unique, except that angles can always be changed by whole multiples of $2\pi$.

**Analogy:** the Cartesian form says "walk 3 steps east and 2 steps north". The modulus–argument form says "you are 3.61 steps from the start, at an angle of 0.588 radians above east". Both are directions to the same place; one is better for adding, the other for multiplying.

### 1. From Cartesian form to modulus–argument form

For $z=x+iy\ne0$:

1. Find the modulus: $r=|z|=\sqrt{x^2+y^2}$ (always positive).
2. Sketch the point and find the quadrant.
3. Find the acute angle $\alpha=\arctan\left(\dfrac{|y|}{|x|}\right)$, using the axis values when $x=0$ or $y=0$.
4. Adjust to the principal argument using the quadrant:
   - first quadrant: $\theta=\alpha$;
   - second quadrant: $\theta=\pi-\alpha$;
   - third quadrant: $\theta=-\pi+\alpha$;
   - fourth quadrant: $\theta=-\alpha$.
5. Write $z=r(\cos\theta+i\sin\theta)$.

Example: $z=1+i$ has $r=\sqrt{2}$ and $\theta=\dfrac{\pi}{4}$, so $z=\sqrt{2}\left(\cos\dfrac{\pi}{4}+i\sin\dfrac{\pi}{4}\right)$.

Example: $z=-3+4i$ has $r=5$ and is in the second quadrant with $\alpha=\arctan\left(\dfrac{4}{3}\right)$, so $\theta=\pi-\arctan\left(\dfrac{4}{3}\right)\approx2.21$ rad and $z=5(\cos2.21+i\sin2.21)$ to 3 s.f.

### 2. From modulus–argument form to Cartesian form

Given $z=r(\cos\theta+i\sin\theta)$:

1. Read off $r$ and $\theta$. If $\theta$ is outside $(-\pi,\pi]$, add or subtract $2\pi$ to reduce it.
2. Evaluate $\cos\theta$ and $\sin\theta$ exactly using the standard angles ($\dfrac{\pi}{6},\dfrac{\pi}{4},\dfrac{\pi}{3}$, and their multiples) or to 3 s.f.
3. Multiply out: $z=r\cos\theta+i\,r\sin\theta$.
4. Write $x=r\cos\theta$ and $y=r\sin\theta$ separately, then give the answer as $x+iy$.

Example: $z=4\left(\cos\dfrac{\pi}{6}+i\sin\dfrac{\pi}{6}\right)$ gives
$x=4\cdot\dfrac{\sqrt{3}}{2}=2\sqrt{3}$ and $y=4\cdot\dfrac{1}{2}=2$, so $z=2\sqrt{3}+2i$.

### 3. Multiplication and division in modulus–argument form

Let $z_1=r_1(\cos\theta_1+i\sin\theta_1)$ and $z_2=r_2(\cos\theta_2+i\sin\theta_2)$. Then:

$$|z_1z_2|=|z_1|\,|z_2|=r_1r_2,\qquad \arg(z_1z_2)=\theta_1+\theta_2,$$

$$|z_1/z_2|=\dfrac{|z_1|}{|z_2|}=\dfrac{r_1}{r_2},\qquad \arg\left(\dfrac{z_1}{z_2}\right)=\theta_1-\theta_2,$$

with the angle reduced to the principal range $(-\pi,\pi]$ when needed. In words: **moduli multiply or divide; arguments add or subtract.** The reason is the addition formulae for sine and cosine:

$(c_1+is_1)(c_2+is_2)=c_1c_2-s_1s_2+i(s_1c_2+c_1s_2)=\cos(\theta_1+\theta_2)+i\sin(\theta_1+\theta_2)$,

where $c_k=\cos\theta_k$ and $s_k=\sin\theta_k$.

Geometrically, multiplying by $w=r(\cos\theta+i\sin\theta)$ **scales** the picture by $r$ and **rotates** it anticlockwise by $\theta$ about the origin. Dividing by $w$ divides the lengths by $r$ and rotates by $-\theta$.

### 4. Conjugate, inverse and powers

- Conjugate: $\overline{r(\cos\theta+i\sin\theta)}=r(\cos\theta-i\sin\theta)=r(\cos(-\theta)+i\sin(-\theta))$. The modulus is unchanged and the argument changes sign.
- Reciprocal: $\dfrac{1}{z}=\dfrac{1}{r(\cos\theta+i\sin\theta)}=\dfrac{1}{r}(\cos(-\theta)+i\sin(-\theta))$, since $z\bar z=r^2$.
- Powers: $z^n=r^n(\cos n\theta+i\sin n\theta)$ for a positive integer $n$ (proof by induction from the product rule; De Moivre's theorem is covered in B8).
- Powers of the conjugate and negative powers: $\bar z=r(\cos(-\theta)+i\sin(-\theta))$ and $z^{-1}=\dfrac{1}{r}(\cos(-\theta)+i\sin(-\theta))$.
- Equality: $r_1(\cos\theta_1+i\sin\theta_1)=r_2(\cos\theta_2+i\sin\theta_2)$ with $r_1,r_2>0$ exactly when $r_1=r_2$ and $\theta_1=\theta_2+2k\pi$ for some integer $k$.
- The exponential form $re^{i\theta}$ is introduced in B9.

### 5. Using modulus–argument form to simplify a calculation

1. Convert each number to modulus–argument form, with principal arguments.
2. Multiply or divide the moduli.
3. Add or subtract the arguments.
4. Reduce the resulting angle to $(-\pi,\pi]$.
5. If the answer must be Cartesian, convert back: $x=r\cos\theta$, $y=r\sin\theta$.
6. Check with the Cartesian route where possible, for example on a calculator.

## Key terms

| Term | Meaning |
| --- | --- |
| Cartesian form | $z=x+iy$, with $x=\operatorname{Re}z$ and $y=\operatorname{Im}z$ |
| Modulus–argument form | $z=r(\cos\theta+i\sin\theta)$, with $r=\lvert z\rvert$ and $\theta=\arg z$ |
| Modulus | $r=\lvert z\rvert=\sqrt{x^2+y^2}$; always positive for $z\ne0$ |
| Argument | $\theta=\arg z$, the anticlockwise angle from the positive real axis |
| Principal argument | The argument $\theta$ with $-\pi<\theta\le\pi$ |
| Conversion | $x=r\cos\theta$, $y=r\sin\theta$; and $r=\sqrt{x^2+y^2}$, $\tan\theta=y/x$ with quadrant |
| Moduli multiply | $\lvert z_1z_2\rvert=\lvert z_1\rvert\lvert z_2\rvert$ |
| Arguments add | $\arg(z_1z_2)=\arg z_1+\arg z_2 \pmod{2\pi}$ |
| Scaling and rotation | Multiplying by $r(\cos\theta+i\sin\theta)$ scales by $r$ and rotates by $\theta$ |
| Conjugate | Reflection in the real axis: same modulus, negated argument |
| Reciprocal | $\dfrac{1}{z}=\dfrac{1}{r}(\cos(-\theta)+i\sin(-\theta))$ |
| De Moivre's theorem | $z^n=r^n(\cos n\theta+i\sin n\theta)$ for integer $n$ |

## Worked examples

### Example 1: Cartesian to modulus–argument form (4 marks)

Write $z=-1+\sqrt{3}i$ in the form $r(\cos\theta+i\sin\theta)$, where $-\pi<\theta\le\pi$ and $\theta$ is in radians.

1. $r=\sqrt{(-1)^2+(\sqrt{3})^2}=\sqrt{1+3}=\sqrt{4}=2$ (M1, A1).
2. The point $(-1,\sqrt{3})$ is in the second quadrant. $\alpha=\arctan\left(\dfrac{\sqrt{3}}{1}\right)=\dfrac{\pi}{3}$ (M1).
3. $\theta=\pi-\dfrac{\pi}{3}=\dfrac{2\pi}{3}$ (A1).
4. So $z=2\left(\cos\dfrac{2\pi}{3}+i\sin\dfrac{2\pi}{3}\right)$.

### Example 2: modulus–argument form to Cartesian form (3 marks)

Express $z=6\left(\cos\dfrac{2\pi}{3}+i\sin\dfrac{2\pi}{3}\right)$ in the form $x+iy$.

1. $\cos\dfrac{2\pi}{3}=-\dfrac{1}{2}$ and $\sin\dfrac{2\pi}{3}=\dfrac{\sqrt{3}}{2}$ (M1 for correct values).
2. $x=6\cdot\left(-\dfrac{1}{2}\right)=-3$ and $y=6\cdot\dfrac{\sqrt{3}}{2}=3\sqrt{3}$ (M1, A1).
3. $z=-3+3\sqrt{3}i$.

### Example 3: product and quotient (5 marks)

Given $z_1=2\left(\cos\dfrac{\pi}{3}+i\sin\dfrac{\pi}{3}\right)$ and $z_2=3\left(\cos\dfrac{\pi}{6}+i\sin\dfrac{\pi}{6}\right)$, find $z_1z_2$ and $\dfrac{z_1}{z_2}$ in modulus–argument form with principal arguments.

1. $|z_1z_2|=2\cdot3=6$ and $\arg(z_1z_2)=\dfrac{\pi}{3}+\dfrac{\pi}{6}=\dfrac{\pi}{2}$ (M1, A1).
2. $z_1z_2=6\left(\cos\dfrac{\pi}{2}+i\sin\dfrac{\pi}{2}\right)=6i$ (A1).
3. $\left|\dfrac{z_1}{z_2}\right|=\dfrac{2}{3}$ and $\arg\left(\dfrac{z_1}{z_2}\right)=\dfrac{\pi}{3}-\dfrac{\pi}{6}=\dfrac{\pi}{6}$ (M1, A1).
4. $\dfrac{z_1}{z_2}=\dfrac{2}{3}\left(\cos\dfrac{\pi}{6}+i\sin\dfrac{\pi}{6}\right)$, which is $\dfrac{\sqrt{3}}{3}+\dfrac{1}{3}i$ in Cartesian form.

### Example 4: product with exact angles outside the first quadrant (4 marks)

Find $zw$ where $z=1+i$ and $w=\sqrt{3}-i$, giving the answer in the form $x+iy$ with exact values.

1. $z=\sqrt{2}\left(\cos\dfrac{\pi}{4}+i\sin\dfrac{\pi}{4}\right)$ and $w=2\left(\cos\left(-\dfrac{\pi}{6}\right)+i\sin\left(-\dfrac{\pi}{6}\right)\right)$ (M1, M1).
2. $zw=2\sqrt{2}\left(\cos\left(\dfrac{\pi}{4}-\dfrac{\pi}{6}\right)+i\sin\left(\dfrac{\pi}{4}-\dfrac{\pi}{6}\right)\right)=2\sqrt{2}\left(\cos\dfrac{\pi}{12}+i\sin\dfrac{\pi}{12}\right)$ (M1, A1).
3. Using $\cos\dfrac{\pi}{12}=\dfrac{\sqrt{6}+\sqrt{2}}{4}$ and $\sin\dfrac{\pi}{12}=\dfrac{\sqrt{6}-\sqrt{2}}{4}$: $x=2\sqrt{2}\cdot\dfrac{\sqrt{6}+\sqrt{2}}{4}=\sqrt{3}+1$, $y=2\sqrt{2}\cdot\dfrac{\sqrt{6}-\sqrt{2}}{4}=\sqrt{3}-1$.
4. Check by expanding: $(1+i)(\sqrt{3}-i)=\sqrt{3}-i+i\sqrt{3}-i^2=(\sqrt{3}+1)+(\sqrt{3}-1)i$. ✓

## Exam technique and mark-scheme wording

- **"Write in the form $r(\cos\theta+i\sin\theta)$"** wants $r>0$ and a real angle $\theta$. Both parts are marked: M1 for $r$, A1 for $\theta$ in the correct quadrant.
- **Exact values.** For multiples of $\dfrac{\pi}{6}$ and $\dfrac{\pi}{4}$ the mark scheme expects exact values such as $\dfrac{\sqrt{3}}{2}$ or $\dfrac{\sqrt{2}}{2}$, not decimals.
- **Arguments.** Reduce to $-\pi<\theta\le\pi$ unless the question says otherwise. State "principal argument" when you give a value in that range.
- **"Hence" and "by considering moduli and arguments".** A method mark is earned for stating that $|z_1z_2|=|z_1||z_2|$ and $\arg(z_1z_2)=\arg z_1+\arg z_2$ and using them; do not abandon this method for long Cartesian expansions.
- **AO2 explanation marks.** "Multiplying by $w$ scales the point by $|w|$ and rotates it by $\arg w$ anticlockwise about the origin" is the wording that earns the reasoning mark.
- **Command word "show that".** All steps must appear, including the quadrant reasoning for the argument.
- **Check.** Where time allows, verify a product or quotient by the Cartesian method or with a calculator.

## Common examiner mistakes

1. **Using degrees in a radians question.** Give $\theta$ as a multiple of $\pi$ or a value such as $2.21$ rad, not $126.9^\circ$.
2. **Quoting $\tan\theta=\dfrac{y}{x}$ as $\theta=\arctan\left(\dfrac{y}{x}\right)$ without the quadrant check.** For $-3+4i$ this would give an angle in the fourth quadrant instead of the second.
3. **A negative modulus.** Write $r=|z|>0$; a negative sign belongs to the angle, for example $-2\left(\cos\dfrac{\pi}{3}+i\sin\dfrac{\pi}{3}\right)=2\left(\cos\left(-\dfrac{2\pi}{3}\right)+i\sin\left(-\dfrac{2\pi}{3}\right)\right)$.
4. **Writing $\cos\theta+i\sin\theta$ incorrectly.** Expressions such as $\cos\theta-i\sin\theta$ or $\cos(i\theta)$ are not in modulus–argument form. Use $\cos\theta-i\sin\theta=\cos(-\theta)+i\sin(-\theta)$.
5. **Forgetting to reduce the argument.** $\arg(z_1z_2)=\dfrac{\pi}{3}+\dfrac{3\pi}{4}=\dfrac{13\pi}{12}$ must be reduced to $-\dfrac{11\pi}{12}$.
6. **Mixing up the rules for product and quotient.** Arguments add for a product and subtract for a quotient; moduli still multiply and divide.
7. **Using $x^2+y^2$ as the modulus.** The modulus is $r=\sqrt{x^2+y^2}$; $x^2+y^2=z\bar z=r^2$.
8. **Dropping brackets when converting back.** $r\cos\theta+i\,r\sin\theta$ needs $\sin\theta$ multiplied by $r$ as well: $y=r\sin\theta$, not $y=\sin\theta$.

## Self-check quiz

1. Write $z=-2+2i$ in the form $r(\cos\theta+i\sin\theta)$ with $-\pi<\theta\le\pi$.
2. Write $z=1-\sqrt{3}i$ in modulus–argument form with the principal argument.
3. Express $6\left(\cos\dfrac{2\pi}{3}+i\sin\dfrac{2\pi}{3}\right)$ in the form $x+iy$.
4. Given $z=5\left(\cos\dfrac{\pi}{5}+i\sin\dfrac{\pi}{5}\right)$ and $w=2\left(\cos\dfrac{3\pi}{10}+i\sin\dfrac{3\pi}{10}\right)$, find $zw$ and $\dfrac{z}{w}$ in modulus–argument form.
5. Find the principal argument of $z_1z_2$ when $\arg z_1=\dfrac{2\pi}{3}$ and $\arg z_2=\dfrac{3\pi}{4}$.
6. A complex number has modulus $4$ and argument $\dfrac{3\pi}{4}$. Write it in the form $x+iy$ with exact values.
7. Use De Moivre's theorem to find $\left(2\left(\cos\dfrac{\pi}{3}+i\sin\dfrac{\pi}{3}\right)\right)^3$, and check the result by expanding $(1+\sqrt{3}i)^3$.
8. Explain why $2\left(\cos\dfrac{\pi}{3}-i\sin\dfrac{\pi}{3}\right)$ is not in modulus–argument form, and rewrite it correctly.

```youtube
id: Hh3SDIjpL4U
title: A-Level Further Maths B5-03 Complex Numbers: Introducing Modulus-Argument Form
channel: TLMaths
```

## Self-check answers

1. $r=\sqrt{(-2)^2+2^2}=\sqrt{8}=2\sqrt{2}$. Second quadrant: $\alpha=\arctan(1)=\dfrac{\pi}{4}$, so $\theta=\pi-\dfrac{\pi}{4}=\dfrac{3\pi}{4}$. $z=2\sqrt{2}\left(\cos\dfrac{3\pi}{4}+i\sin\dfrac{3\pi}{4}\right)$. (4 marks)
2. $r=\sqrt{1^2+(-\sqrt{3})^2}=\sqrt{1+3}=2$. Fourth quadrant: $\alpha=\arctan\left(\dfrac{\sqrt{3}}{1}\right)=\dfrac{\pi}{3}$, so $\theta=-\dfrac{\pi}{3}$. $z=2\left(\cos\left(-\dfrac{\pi}{3}\right)+i\sin\left(-\dfrac{\pi}{3}\right)\right)$. (4 marks)
3. $\cos\dfrac{2\pi}{3}=-\dfrac{1}{2}$, $\sin\dfrac{2\pi}{3}=\dfrac{\sqrt{3}}{2}$, so $z=6\left(-\dfrac{1}{2}\right)+6\left(\dfrac{\sqrt{3}}{2}\right)i=-3+3\sqrt{3}i$. (3 marks)
4. $|zw|=5\cdot2=10$, $\arg(zw)=\dfrac{\pi}{5}+\dfrac{3\pi}{10}=\dfrac{5\pi}{10}=\dfrac{\pi}{2}$, so $zw=10\left(\cos\dfrac{\pi}{2}+i\sin\dfrac{\pi}{2}\right)=10i$. $\left|\dfrac{z}{w}\right|=\dfrac{5}{2}$, $\arg\left(\dfrac{z}{w}\right)=\dfrac{\pi}{5}-\dfrac{3\pi}{10}=-\dfrac{\pi}{10}$, so $\dfrac{z}{w}=2.5\left(\cos\left(-\dfrac{\pi}{10}\right)+i\sin\left(-\dfrac{\pi}{10}\right)\right)$. (4 marks)
5. $\dfrac{2\pi}{3}+\dfrac{3\pi}{4}=\dfrac{8\pi+9\pi}{12}=\dfrac{17\pi}{12}$. Subtract $2\pi$: $\dfrac{17\pi}{12}-\dfrac{24\pi}{12}=-\dfrac{7\pi}{12}$, which lies in $(-\pi,\pi]$. (2 marks)
6. $x=4\cos\dfrac{3\pi}{4}=4\cdot\left(-\dfrac{\sqrt{2}}{2}\right)=-2\sqrt{2}$, $y=4\sin\dfrac{3\pi}{4}=4\cdot\dfrac{\sqrt{2}}{2}=2\sqrt{2}$, so $z=-2\sqrt{2}+2\sqrt{2}i$. (2 marks)
7. De Moivre: $z^3=2^3\left(\cos\left(3\cdot\dfrac{\pi}{3}\right)+i\sin\left(3\cdot\dfrac{\pi}{3}\right)\right)=8(\cos\pi+i\sin\pi)=8(-1+0i)=-8$. Check: $2\left(\cos\dfrac{\pi}{3}+i\sin\dfrac{\pi}{3}\right)=1+\sqrt{3}i$; $(1+\sqrt{3}i)^2=1+2\sqrt{3}i-3=-2+2\sqrt{3}i$; $(1+\sqrt{3}i)^3=(-2+2\sqrt{3}i)(1+\sqrt{3}i)=-2-2\sqrt{3}i+2\sqrt{3}i+6i^2=-2-6=-8$. ✓ (4 marks)
8. In modulus–argument form the imaginary part must be $+\sin\theta$. Using $\cos\left(-\dfrac{\pi}{3}\right)=\cos\dfrac{\pi}{3}$ and $\sin\left(-\dfrac{\pi}{3}\right)=-\sin\dfrac{\pi}{3}$, the correct form is $2\left(\cos\left(-\dfrac{\pi}{3}\right)+i\sin\left(-\dfrac{\pi}{3}\right)\right)$. (2 marks)
