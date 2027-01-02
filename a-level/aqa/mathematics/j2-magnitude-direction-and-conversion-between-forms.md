**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, J2.

## What you need to know

**Analogy:** giving someone directions as "walk 5 km at 30° east of north" and as "walk 2.5 km east and 4.33 km north" describes the same walk. One form gives length and angle; the other gives the two steps. Converting between them is the whole topic.

**1. Magnitude (recap).** For $\mathbf{a}=x\mathbf{i}+y\mathbf{j}$, the magnitude is $\lvert\mathbf{a}\rvert=\sqrt{x^2+y^2}$. For $\mathbf{a}=x\mathbf{i}+y\mathbf{j}+z\mathbf{k}$, it is $\sqrt{x^2+y^2+z^2}$. The magnitude is a positive scalar: the length of the arrow.

**2. Direction in two dimensions.** The direction is an angle $\theta$ measured **anticlockwise from the positive $x$-axis**. Draw the vector from the origin and mark the triangle: the horizontal side is $x$, the vertical side is $y$, so

$$\tan\theta=\frac{y}{x}.$$

$\tan^{-1}$ on a calculator gives an angle between $-90^\circ$ and $90^\circ$ only. Use the signs of $x$ and $y$ to put the vector in the right quadrant:

| Quadrant | Signs of $(x,y)$ | Angle $\theta$ | Example |
| --- | --- | --- | --- |
| 1st | $(+,+)$ | $\tan^{-1}(y/x)$ | $2\mathbf{i}+3\mathbf{j}$: $\theta=56.3^\circ$ |
| 2nd | $(-,+)$ | $180^\circ-\tan^{-1}(\lvert y\rvert/\lvert x\rvert)$ | $-\mathbf{i}+\mathbf{j}$: $\theta=135^\circ$ |
| 3rd | $(-,-)$ | $180^\circ+\tan^{-1}(\lvert y\rvert/\lvert x\rvert)$ | $-3\mathbf{i}-4\mathbf{j}$: $\theta=233.1^\circ$ |
| 4th | $(+,-)$ | $360^\circ-\tan^{-1}(\lvert y\rvert/\lvert x\rvert)$ | $3\mathbf{i}-4\mathbf{j}$: $\theta=306.9^\circ$ |

Always check the quadrant before writing the angle. An angle below the positive $x$-axis can also be given as a negative angle, for example $-53.1^\circ$ instead of $306.9^\circ$; both are accepted unless the question asks for a range.

**3. Component form to magnitude–direction form.** This is the conversion above.

1. Find $\lvert\mathbf{a}\rvert=\sqrt{x^2+y^2}$.
2. Find $\theta=\tan^{-1}(y/x)$ and adjust for the quadrant.
3. Write the vector as "magnitude $\lvert\mathbf{a}\rvert$, direction $\theta$ anticlockwise from the positive $x$-axis". Give units if the vector is a real quantity.

**4. Magnitude–direction form to component form.** If a vector has magnitude $r$ and direction $\theta$ from the positive $x$-axis, draw the right-angled triangle. Then

$$x=r\cos\theta,\qquad y=r\sin\theta,\qquad \mathbf{a}=r\cos\theta\,\mathbf{i}+r\sin\theta\,\mathbf{j}.$$

Your calculator must be in degree or radian mode to match $\theta$; check the signs make sense for the quadrant ($x$ negative at $150^\circ$, for example).

**5. Unit vectors.** A unit vector has length $1$: $\hat{\mathbf{a}}=\frac{\mathbf{a}}{\lvert\mathbf{a}\rvert}$. The vectors $\mathbf{i}$, $\mathbf{j}$ and $\mathbf{k}$ are the unit vectors along the coordinate axes. Any vector of magnitude $r$ in the direction of $\hat{\mathbf{a}}$ is $r\hat{\mathbf{a}}$.

**6. Three dimensions.** The magnitude uses three squares. A direction can be given by the component form (which is usually enough), or by the **direction cosines**: if $\alpha$, $\beta$, $\gamma$ are the angles the vector makes with the positive $x$, $y$ and $z$ axes, then

$$\cos\alpha=\frac{x}{r},\qquad \cos\beta=\frac{y}{r},\qquad \cos\gamma=\frac{z}{r},\qquad r=\sqrt{x^2+y^2+z^2}.$$

These always satisfy $\cos^2\alpha+\cos^2\beta+\cos^2\gamma=1$.

**7. Bearings.** A bearing is an angle measured **clockwise from north**. Take north as $+y$ and east as $+x$; a bearing $\theta$ then means

$$y=r\cos\theta\ \text{(north)},\qquad x=r\sin\theta\ \text{(east)}.$$

Bearings are written with three digits, such as $060^\circ$. A vector with bearing $060^\circ$ is in the first quadrant, so it has positive $x$ and positive $y$.

**8. Method summary.**

1. Decide which form the question starts from and which form it wants.
2. Sketch the vector and mark the angle from the positive $x$-axis (or the bearing).
3. Use Pythagoras for magnitude and $\tan$ for direction.
4. Use $\cos$ and $\sin$ for the reverse conversion.
5. Check the quadrant and round to the accuracy asked for ($3$ s.f. is typical).

No vector formula is given in the exam: recall all of these. Angles may be given in degrees or radians; use the mode your calculator is set to and state the unit.

## Key terms

| Term | Meaning |
| --- | --- |
| Magnitude | The length $\lvert\mathbf{a}\rvert$ of a vector, found from Pythagoras |
| Direction | The angle a vector makes with a fixed reference, usually the positive $x$-axis |
| Component form | A vector written as $x\mathbf{i}+y\mathbf{j}$ (or with $z\mathbf{k}$) |
| Magnitude–direction form | A vector given as "magnitude $r$ at angle $\theta$" |
| Anticlockwise angle | The standard positive angle measured from the positive $x$-axis |
| Quadrant | One of the four regions of the axes, decided by the signs of $x$ and $y$ |
| Unit vector | A vector of length $1$ in a given direction |
| $\mathbf{i}$, $\mathbf{j}$, $\mathbf{k}$ | Unit vectors along the positive $x$, $y$, $z$ axes |
| Direction cosines | The ratios $x/r$, $y/r$, $z/r$; the cosines of the angles to the axes |
| Bearing | An angle measured clockwise from north, written with three digits |
| Radian | The angle unit where $\pi$ rad $=180^\circ$; must match calculator mode |
| Quadrant check | Using the signs of the components to choose the correct direction angle |

## Worked examples

### Example 1 (4 marks)

Find the magnitude and direction of $\mathbf{a}=3\mathbf{i}-4\mathbf{j}$. Give the direction as an angle anticlockwise from the positive $x$-axis, to 3 significant figures.

**Solution:**
1. $\lvert\mathbf{a}\rvert=\sqrt{3^2+(-4)^2}=\sqrt{9+16}=5$ (M1)(A1).
2. $\tan\alpha=\frac{4}{3}$, so $\alpha=\tan^{-1}\frac{4}{3}=53.1^\circ$ to 3 s.f. (M1).
3. Here $x>0$ and $y<0$, so the vector is in the fourth quadrant: $\theta=360^\circ-53.1^\circ=306.9^\circ$ (or $-53.1^\circ$) (A1).

### Example 2 (4 marks)

A force has magnitude $12$ N and direction $150^\circ$ anticlockwise from the positive $x$-axis. Write it in component form and in $\mathbf{i},\mathbf{j}$ notation.

**Solution:**
1. $x=12\cos150^\circ=12\times\left(-\frac{\sqrt3}{2}\right)=-6\sqrt3\approx-10.4$ (M1)(A1).
2. $y=12\sin150^\circ=12\times\frac12=6$ (M1).
3. The force is $\binom{-6\sqrt3}{6}\approx\binom{-10.4}{6}$ N, that is $-6\sqrt3\,\mathbf{i}+6\mathbf{j}$ N (A1).
4. Check: the vector is in the second quadrant ($x$ negative, $y$ positive), as $150^\circ$ requires.

### Example 3 (5 marks)

The vector $\mathbf{p}=2\mathbf{i}-\mathbf{j}+2\mathbf{k}$. Find its magnitude, its unit vector, and the angles it makes with the positive $x$, $y$ and $z$ axes.

**Solution:**
1. $\lvert\mathbf{p}\rvert=\sqrt{2^2+(-1)^2+2^2}=\sqrt{9}=3$ (M1)(A1).
2. $\hat{\mathbf{p}}=\frac{2}{3}\mathbf{i}-\frac{1}{3}\mathbf{j}+\frac{2}{3}\mathbf{k}$ (M1).
3. The direction cosines are $\frac{2}{3}$, $-\frac{1}{3}$, $\frac{2}{3}$ (A1).
4. The angles are $\cos^{-1}\frac{2}{3}=48.2^\circ$, $\cos^{-1}\left(-\frac{1}{3}\right)=109.5^\circ$ and $\cos^{-1}\frac{2}{3}=48.2^\circ$, all to 1 d.p. (A1). Check: $\frac{4}{9}+\frac{1}{9}+\frac{4}{9}=1$.

### Example 4 (4 marks)

A ship sails $20$ km on a bearing of $060^\circ$. Taking $\mathbf{i}$ as east and $\mathbf{j}$ as north, write the displacement as a vector and find its $x$ and $y$ components.

**Solution:**
1. A bearing is measured clockwise from north, so north component $=r\cos\theta$ and east component $=r\sin\theta$ (M1).
2. East: $x=20\sin60^\circ=20\times\frac{\sqrt3}{2}=10\sqrt3\approx17.32$ km (M1)(A1).
3. North: $y=20\cos60^\circ=20\times\frac12=10$ km (A1).
4. The displacement is $10\sqrt3\,\mathbf{i}+10\mathbf{j}$ km, about $17.3\mathbf{i}+10\mathbf{j}$ km. Check: $\sqrt{300+100}=\sqrt{400}=20$ km.

## Exam technique and mark-scheme wording

- Show the Pythagorean line with the squares: "$\sqrt{(-6)^2+8^2}=\sqrt{100}=10$". The M1 is for the squaring and adding, the A1 for the value.
- For direction, write the equation "$\tan\theta=\frac{8}{6}$" before the value. A common method mark is for using $\tan^{-1}(y/x)$ and a separate accuracy mark for adjusting to the correct quadrant.
- Always sketch the vector. Most lost direction marks come from giving $53.1^\circ$ for $-3\mathbf{i}-4\mathbf{j}$ instead of $233.1^\circ$.
- For "write in component form" or "in the form $a\mathbf{i}+b\mathbf{j}$", give exact surds where they arise ($-6\sqrt3$) and the decimal version if accuracy is asked for.
- For bearings, state the rule you use: $\text{east}=r\sin\theta$ and $\text{north}=r\cos\theta$. Do not use $r\cos\theta$ for the east component.
- If a question asks for the direction as a bearing, give three digits, for example $045^\circ$, and say "on a bearing of".
- In 3D, the magnitude mark needs all three squares. Direction cosines are usually recalled; state $\cos^2\alpha+\cos^2\beta+\cos^2\gamma=1$ as a check.
- Room for AO2 marks: explain why $\tan^{-1}$ alone can be wrong (it only covers two quadrants) and how the signs of the components fix the quadrant.

## Common examiner mistakes

1. Using $\tan^{-1}(y/x)$ and not adjusting for the quadrant, for example giving $53.1^\circ$ for $-3\mathbf{i}-4\mathbf{j}$. Correct: add $180^\circ$ in the third quadrant, so $233.1^\circ$.
2. Swapping $\sin$ and $\cos$ when converting from magnitude–direction form. Correct: $x=r\cos\theta$ and $y=r\sin\theta$ from the positive $x$-axis.
3. Forgetting the $z\mathbf{k}$ component in a 3D magnitude. Correct: $\sqrt{x^2+y^2+z^2}$.
4. Using the wrong component for a bearing: taking the north part as $r\sin\theta$. Correct: north $=r\cos\theta$, east $=r\sin\theta$, because the bearing starts from north.
5. Leaving a calculator in the wrong angle mode. Correct: put it in degree mode for degrees and radian mode for radians, and state the unit in the answer.
6. Writing a negative magnitude, such as $\lvert\mathbf{a}\rvert=-5$. Correct: the magnitude is the positive square root; direction carries the sign information.
7. Finding the unit vector by dividing only one component. Correct: divide every component by the magnitude.
8. Confusing a vector with its magnitude in a final sentence, for example "the velocity is $5$". Correct: "the velocity has magnitude $5$ m s$^{-1}$ at $53.1^\circ$ above the positive $x$-axis".

## Self-check quiz

1. Find the magnitude and direction, anticlockwise from the positive $x$-axis, of $5\mathbf{i}+12\mathbf{j}$.
2. A vector has magnitude $8$ and direction $120^\circ$ anticlockwise from the positive $x$-axis. Write it in component form.
3. Find the unit vector in the direction of $-\mathbf{i}+\mathbf{j}$, and state the direction angle of the vector.
4. Find the direction of $-3\mathbf{i}-4\mathbf{j}$ as an angle in $[0^\circ,360^\circ)$.
5. A force of $10$ N acts at $30^\circ$ below the positive $x$-axis. Write it in component form.
6. A vector has magnitude $7$ in the direction of $3\mathbf{i}+4\mathbf{j}$. Write it in component form.
7. For $\mathbf{p}=\mathbf{i}+2\mathbf{j}+2\mathbf{k}$, find the magnitude and the angles it makes with the positive coordinate axes (1 d.p.).
8. A walker moves $6$ km on a bearing of $030^\circ$. Taking $\mathbf{i}$ east and $\mathbf{j}$ north, write the displacement in component form to 3 significant figures.

```youtube
id: DxoDAnrm4AE
title: A-Level Maths: J2-03 [Vectors: From Component Form to Magnitude - Direction Form]
channel: TLMaths
```

```youtube
id: VDrkcAaCHQQ
title: A-Level Maths: J2-05 [Vectors: From Magnitude - Direction Form to Component Form]
channel: TLMaths
```

## Self-check answers

1. $\sqrt{25+144}=13$ (M1); $\theta=\tan^{-1}\frac{12}{5}=67.4^\circ$ to 3 s.f. (both components positive, first quadrant) (A1) (2 marks).
2. $x=8\cos120^\circ=-4$ and $y=8\sin120^\circ=4\sqrt3\approx6.93$, so $\binom{-4}{4\sqrt3}$ (2 marks).
3. $\lvert-\mathbf{i}+\mathbf{j}\rvert=\sqrt2$, so the unit vector is $-\frac{1}{\sqrt2}\mathbf{i}+\frac{1}{\sqrt2}\mathbf{j}$; the direction is $135^\circ$ (2 marks).
4. $\tan^{-1}\frac{4}{3}=53.1^\circ$; both components are negative (third quadrant), so the direction is $180^\circ+53.1^\circ=233.1^\circ$ to 3 s.f. (2 marks).
5. $x=10\cos(-30^\circ)=5\sqrt3\approx8.66$ and $y=10\sin(-30^\circ)=-5$, so the force is $5\sqrt3\,\mathbf{i}-5\mathbf{j}$ N (2 marks).
6. The unit vector is $\frac{3}{5}\mathbf{i}+\frac{4}{5}\mathbf{j}$ (magnitude $5$). Multiply by $7$: $\frac{21}{5}\mathbf{i}+\frac{28}{5}\mathbf{j}$, that is $4.2\mathbf{i}+5.6\mathbf{j}$ (2 marks).
7. $\lvert\mathbf{p}\rvert=\sqrt{1+4+4}=3$. Direction cosines $\frac13,\frac23,\frac23$, giving $70.5^\circ$, $48.2^\circ$, $48.2^\circ$ to 1 d.p. (2 marks).
8. East $=6\sin30^\circ=3$ km and north $=6\cos30^\circ=3\sqrt3\approx5.20$ km, so $3\mathbf{i}+5.20\mathbf{j}$ km (2 marks).
