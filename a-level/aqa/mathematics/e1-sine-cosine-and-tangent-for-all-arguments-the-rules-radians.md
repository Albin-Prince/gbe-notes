**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, E1.

## What you need to know

**Analogy:** Think of a clock face with a handle of length 1 pivoting at the centre. As the handle turns, its tip traces a circle. Sine and cosine simply read off the height and the sideways position of the tip, so they make sense for every angle, not only for angles in a triangle.

At GCSE you met sine, cosine and tangent in right-angled triangles: $\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}}$, $\cos\theta=\frac{\text{adjacent}}{\text{hypotenuse}}$, $\tan\theta=\frac{\text{opposite}}{\text{adjacent}}$. That only works for angles between $0^\circ$ and $90^\circ$. At A-level the functions are extended to all angles, and angles can be measured in radians.

### 1. Sine, cosine and tangent for all angles

Draw a unit circle (radius 1) with its centre at the origin. Start on the positive $x$-axis and rotate anticlockwise by an angle $\theta$. If the point reached is $(x,y)$, then
$$\cos\theta=x,\qquad \sin\theta=y,\qquad \tan\theta=\frac{\sin\theta}{\cos\theta}.$$
This is the **unit circle definition**. It agrees with the right-triangle ratios when $\theta$ is acute, and it defines the functions for every angle, including negative angles (clockwise rotation) and angles larger than $360^\circ$.

The signs follow the quadrants:

| Quadrant | Angle range | $\sin$ | $\cos$ | $\tan$ |
| --- | --- | --- | --- | --- |
| 1st | $0^\circ$ to $90^\circ$ | + | + | + |
| 2nd | $90^\circ$ to $180^\circ$ | + | $-$ | $-$ |
| 3rd | $180^\circ$ to $270^\circ$ | $-$ | $-$ | + |
| 4th | $270^\circ$ to $360^\circ$ | $-$ | + | $-$ |

The memory aid is **CAST** (or ASTC): Cosine, All, Sine, Tangent are positive in the 4th, 1st, 2nd, 3rd quadrants respectively.

Key properties:

1. $\sin$ and $\cos$ have period $360^\circ$; $\tan$ has period $180^\circ$.
2. $\sin(- \theta)=-\sin\theta$, $\cos(-\theta)=\cos\theta$, $\tan(-\theta)=-\tan\theta$.
3. $\sin(180^\circ-\theta)=\sin\theta$, $\cos(180^\circ-\theta)=-\cos\theta$, $\tan(180^\circ-\theta)=-\tan\theta$.
4. $\sin\theta$ and $\cos\theta$ lie between $-1$ and $1$; $\tan\theta$ is undefined at $90^\circ,270^\circ,\dots$ where $\cos\theta=0$.

Exact values to know by heart:

| $\theta$ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ |
| --- | --- | --- | --- | --- | --- |
| $\sin\theta$ | $0$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ | $1$ |
| $\cos\theta$ | $1$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ | $0$ |
| $\tan\theta$ | $0$ | $\frac{1}{\sqrt3}$ | $1$ | $\sqrt3$ | undefined |

### 2. The triangle rules

For any triangle $ABC$, the side opposite angle $A$ is called $a$, and similarly $b$ and $c$.

**Sine rule:** $\frac{a}{\sin A}=\frac{b}{\sin B}=\frac{c}{\sin C}$. Use it when you know a side and its opposite angle, plus one more side or angle.

**Cosine rule:** $a^2=b^2+c^2-2bc\cos A$, or rearranged $\cos A=\frac{b^2+c^2-a^2}{2bc}$. Use it when you know two sides and the angle between them, or all three sides.

**Area:** area $=\frac12ab\sin C$, using two sides and the angle between them (the included angle).

If you use the sine rule to find an angle from two sides and a non-included angle, there can be two possible triangles (the **ambiguous case**): check whether the obtuse angle also fits.

### 3. Radians

A **radian** is the angle at the centre of a circle that cuts off an arc equal in length to the radius. There are $2\pi$ radians in a full turn, so
$$\pi\text{ radians}=180^\circ,\qquad \text{radians}=\text{degrees}\times\frac{\pi}{180},\qquad \text{degrees}=\text{radians}\times\frac{180}{\pi}.$$
Some useful conversions: $30^\circ=\frac{\pi}{6}$, $45^\circ=\frac{\pi}{4}$, $60^\circ=\frac{\pi}{3}$, $90^\circ=\frac{\pi}{2}$, $180^\circ=\pi$, $360^\circ=2\pi$.

Set your calculator to radian mode (RAD) whenever an angle is in radians, or you will get the wrong answer.

### 4. Arcs and sectors in radians

For a circle of radius $r$ and an angle $\theta$ in radians at the centre:

1. **Arc length:** $s=r\theta$ (the angle must be in radians).
2. **Sector area:** $A=\frac12r^2\theta$.
3. **Perimeter of a sector:** $s+2r=r\theta+2r$.
4. **Area of a triangle** with sides $a$, $b$ and included angle $\theta$: $\frac12ab\sin\theta$, the same formula as before.

These are in the AQA formulae booklet (Appendix B), but only work in radians. In degrees the arc length would be $\frac{\theta}{360}\times2\pi r$, which is clumsier; this is why radians are used in calculus.

**Check:** a full circle uses $\theta=2\pi$, giving arc length $2\pi r$ and area $\frac12r^2(2\pi)=\pi r^2$, as expected.

## Key terms

| Term | Meaning |
| --- | --- |
| Unit circle | Circle of radius 1 centred at the origin, used to define $\sin$, $\cos$ and $\tan$ for all angles |
| Radian | Angle that cuts off an arc equal in length to the radius; $2\pi$ radians = $360^\circ$ |
| Period | Angle after which a trig function repeats; $360^\circ$ for $\sin$ and $\cos$, $180^\circ$ for $\tan$ |
| Sine rule | $\frac{a}{\sin A}=\frac{b}{\sin B}=\frac{c}{\sin C}$ for any triangle |
| Cosine rule | $a^2=b^2+c^2-2bc\cos A$ for any triangle |
| Included angle | The angle between two given sides |
| Arc length | Length of a piece of the circumference; $s=r\theta$ in radians |
| Sector | Region between two radii and an arc; area $\frac12r^2\theta$ |
| Subtended angle | The angle an arc or chord makes at the centre |
| Ambiguous case | Two possible triangles when the sine rule finds an angle from two sides and a non-included angle |
| CAST | Sign rule: $\cos$ positive in the 4th quadrant, all in the 1st, $\sin$ in the 2nd, $\tan$ in the 3rd |

## Worked examples

### Example 1: cosine rule and area (5 marks)

In triangle $ABC$, $AB=7$ cm, $AC=9$ cm and angle $BAC=120^\circ$. Find (a) the length $BC$, (b) the area of the triangle.

1. Cosine rule with $b=9$, $c=7$ and $A=120^\circ$: $a^2=9^2+7^2-2(9)(7)\cos120^\circ$. (M1)
2. $\cos120^\circ=-\frac12$, so $a^2=81+49+63=193$. (A1)
3. $BC=\sqrt{193}=13.9$ cm to 3 s.f. (A1)
4. Area $=\frac12(9)(7)\sin120^\circ=\frac12(9)(7)\times\frac{\sqrt3}{2}=\frac{63\sqrt3}{4}$. (M1)
5. Area $=27.3$ cm$^2$ to 3 s.f. (A1)

### Example 2: sine rule (3 marks)

In triangle $ABC$, $BC=10$ cm, angle $A=40^\circ$ and angle $B=75^\circ$. Find $AC$.

1. Angle $C=180^\circ-40^\circ-75^\circ=65^\circ$. Sine rule: $\frac{AC}{\sin75^\circ}=\frac{10}{\sin40^\circ}$. (M1)
2. $AC=\frac{10\sin75^\circ}{\sin40^\circ}=\frac{10\times0.9659}{0.6428}$. (M1)
3. $AC=15.0$ cm to 3 s.f. (A1)

### Example 3: sector arc, area and perimeter (4 marks)

A sector of a circle of radius 6 cm has angle 1.2 radians at the centre. Find (a) the arc length, (b) the sector area, (c) the perimeter of the sector.

1. Arc length $s=r\theta=6\times1.2=7.2$ cm. (M1 A1)
2. Area $=\frac12r^2\theta=\frac12(36)(1.2)=21.6$ cm$^2$. (M1 A1)
3. Perimeter $=s+2r=7.2+12=19.2$ cm.

### Example 4: finding an angle from an area (4 marks)

A sector of a circle of radius 5 cm has area 20 cm$^2$. Find (a) the angle in radians and in degrees, (b) the arc length.

1. $\frac12(25)\theta=20$, so $\theta=\frac{40}{25}=1.6$ radians. (M1 A1)
2. In degrees: $1.6\times\frac{180}{\pi}=91.7^\circ$ to 3 s.f. (M1)
3. Arc length $=5\times1.6=8$ cm. (A1)

## Exam technique and mark-scheme wording

- Decide which rule first: write down "sine rule" or "cosine rule" and the letters you will use. The method mark is for choosing the right rule and substituting correctly.
- In the cosine rule, watch the sign of $\cos A$: an obtuse angle has a negative cosine, which turns the last term into a plus. Substituting $\cos120^\circ=-\frac12$ with the bracket shown earns the accuracy mark.
- "Give your answer in radians" or "in exact form": leave answers such as $\frac{2\pi}{3}$ or $\frac{63\sqrt3}{4}$ exact unless told to round.
- In radians questions, write "$\theta$ must be in radians for $s=r\theta$". Method marks are for $r\theta$ and $\frac12r^2\theta$ with the correct angle.
- The perimeter of a sector includes the two radii; a common slip is to give only the arc length.
- Give units and round to 3 significant figures unless the question says otherwise. Do not round a length you will use again.
- With an inverse trig function, the calculator gives one value only. Find the other values in the interval from symmetry, as covered in E7.

## Common examiner mistakes

1. Using degrees in $s=r\theta$ or $\frac12r^2\theta$, for example $s=6\times1.2^\circ$. Correct: the angle must be in radians, and the calculator must be in RAD mode.
2. Using the sine rule when the cosine rule is needed: with two sides and the included angle, use the cosine rule.
3. Getting the signs wrong in the 2nd quadrant, for example writing $\sin120^\circ=-\frac{\sqrt3}{2}$ or $\cos120^\circ=\frac12$. Correct: $\sin120^\circ=+\frac{\sqrt3}{2}$ and $\cos120^\circ=-\frac12$.
4. Giving the arc length as the perimeter of a sector. Correct: perimeter is $r\theta+2r$.
5. Rounding the angle or a side too early and then using the rounded value in $\frac12ab\sin C$. Correct: keep full accuracy to the final answer.
6. Writing $\frac{a}{\sin A}=\frac{\sin B}{b}$, which mixes sides and sines. Correct: every term is a side over the sine of its opposite angle.
7. Using the right-triangle definitions for angles above $90^\circ$ and getting a positive answer where the sign should be negative.
8. Forgetting the ambiguous case: the sine rule for an angle can give two values, $\theta$ and $180^\circ-\theta$. Check both against the triangle.

## Self-check quiz

1. State the sign of $\sin200^\circ$, $\cos200^\circ$ and $\tan200^\circ$.
2. Convert $\frac{5\pi}{6}$ radians to degrees and $135^\circ$ to radians.
3. A sector of radius 9 cm has angle $\frac{2\pi}{3}$ radians. Find its arc length and area exactly.
4. In triangle $ABC$, $a=8$ cm, $b=11$ cm and angle $C=50^\circ$. Find $c$ and the area.
5. In triangle $ABC$, $a=12$ cm, angle $A=80^\circ$ and angle $B=45^\circ$. Find $b$.
6. A sector of radius 4 cm has arc length 10 cm. Find the angle in radians and the sector area.
7. Write down the exact value of $\cos\frac{\pi}{4}$ and $\tan\frac{\pi}{3}$.
8. A sector has perimeter 24 cm and radius 8 cm. Find the angle in radians and the area.

```youtube
id: nzGDeZS2FF0
title: A-Level Maths: E1-15 Trigonometry: Introducing Radians
channel: TLMaths
```

```youtube
id: Kvxoa97K1GQ
title: A-Level Maths: E1-08 [Trigonometry: Using the Sine Rule]
channel: TLMaths
```

## Self-check answers

1. $200^\circ$ is in the 3rd quadrant: $\sin$ is negative, $\cos$ is negative and $\tan$ is positive. (2 marks)
2. $\frac{5\pi}{6}=150^\circ$; $135^\circ=135\times\frac{\pi}{180}=\frac{3\pi}{4}$. (2 marks)
3. $s=9\times\frac{2\pi}{3}=6\pi$ cm; area $=\frac12(81)\times\frac{2\pi}{3}=27\pi$ cm$^2$. (2 marks)
4. $c^2=8^2+11^2-2(8)(11)\cos50^\circ=64+121-176\times0.6428=71.87$, so $c=8.48$ cm. Area $=\frac12(8)(11)\sin50^\circ=33.7$ cm$^2$. (3 marks)
5. $C$ is not needed: $\frac{b}{\sin45^\circ}=\frac{12}{\sin80^\circ}$, so $b=\frac{12\sin45^\circ}{\sin80^\circ}=8.62$ cm. (2 marks)
6. $\theta=\frac{s}{r}=\frac{10}{4}=2.5$ radians; area $=\frac12(16)(2.5)=20$ cm$^2$. (2 marks)
7. $\cos\frac{\pi}{4}=\frac{\sqrt2}{2}$ and $\tan\frac{\pi}{3}=\sqrt3$. (2 marks)
8. Arc $=24-16=8$ cm, so $\theta=\frac{8}{8}=1$ radian; area $=\frac12(64)(1)=32$ cm$^2$. (3 marks)
