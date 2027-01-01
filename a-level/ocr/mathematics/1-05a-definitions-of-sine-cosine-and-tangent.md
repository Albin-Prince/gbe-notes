**Specification:** OCR A Level Mathematics A H240 — 1.05a Definitions of sine, cosine and tangent (Trigonometry).

## What you need to know

**Trigonometry** links the angles of a triangle to its side lengths. At A-level you move from "opposite over hypotenuse" to a general definition that works for any angle, using the **unit circle**.

**Analogy:** the unit circle is a clock face with the radius set to 1. As the hand sweeps round, its height above the centre is $\sin\theta$ and its distance along the centre is $\cos\theta$. The clock shows how sine and cosine repeat for ever.

### 1. Right-angled triangles (the starting point)

For an acute angle $\theta$ in a right-angled triangle, with **hypotenuse** the longest side (opposite the right angle), **opposite** the side facing $\theta$ and **adjacent** the side next to $\theta$:

$$\sin\theta = \frac{\text{opposite}}{\text{hypotenuse}}, \qquad \cos\theta = \frac{\text{adjacent}}{\text{hypotenuse}}, \qquad \tan\theta = \frac{\text{opposite}}{\text{adjacent}}$$

Remember **SOH CAH TOA**. Also $\tan\theta = \dfrac{\sin\theta}{\cos\theta}$ (when $\cos\theta \ne 0$). This triangle definition only works for $0^\circ < \theta < 90^\circ$, which is too limited, so we extend it.

### 2. The unit circle definition

Draw a circle of radius $1$ centred on the origin. Start on the positive $x$-axis and rotate **anticlockwise** through an angle $\theta$. Let the point on the circle be $P$. Then:

$$P = (\cos\theta, \sin\theta)$$

so **cosine is the $x$-coordinate** and **sine is the $y$-coordinate** of $P$. The angle is measured from the positive $x$-axis, positive anticlockwise, negative clockwise.

1. Rotating $\theta$ anticlockwise from $(1, 0)$ gives $P(\cos\theta, \sin\theta)$.
2. After a full turn, $P$ is back at $(1, 0)$, so $\sin(\theta + 360^\circ) = \sin\theta$ and $\cos(\theta + 360^\circ) = \cos\theta$.
3. The radius is 1, so the coordinates always satisfy $-1 \le \sin\theta \le 1$ and $-1 \le \cos\theta \le 1$ (Pythagoras gives $\sin^2\theta + \cos^2\theta = 1$).

### 3. Signs in the four quadrants (CAST)

The axes divide the plane into four quadrants, and the signs of $x$ and $y$ give the signs of cosine and sine:

| Quadrant | Angle range | $\cos\theta$ ($x$) | $\sin\theta$ ($y$) | $\tan\theta$ | CAST letter |
| --- | --- | --- | --- | --- | --- |
| 1st | $0^\circ$–$90^\circ$ | $+$ | $+$ | $+$ | A (all) |
| 2nd | $90^\circ$–$180^\circ$ | $-$ | $+$ | $-$ | S (sine) |
| 3rd | $180^\circ$–$270^\circ$ | $-$ | $-$ | $+$ | T (tan) |
| 4th | $270^\circ$–$360^\circ$ | $+$ | $-$ | $-$ | C (cos) |

$\tan\theta = \frac{\sin\theta}{\cos\theta}$ is the **gradient** of the line $OP$: positive when the line slopes up to the right.

### 4. Tangent, and where it is undefined

On the unit circle, $\tan\theta = \dfrac{\sin\theta}{\cos\theta}$ is the gradient of $OP$. When $\theta = 90^\circ$, $P = (0, 1)$ and $\cos\theta = 0$, so $\tan\theta$ is **undefined**. This repeats every $180^\circ$: $\tan\theta$ is undefined at $90^\circ, 270^\circ, 450^\circ, \dots$ (odd multiples of $90^\circ$). The tangent repeats every $180^\circ$: $\tan(\theta + 180^\circ) = \tan\theta$.

### 5. Exact values from the unit circle

Use the special triangles: a $30^\circ$–$60^\circ$–$90^\circ$ triangle with sides $1, \sqrt3, 2$, and an isosceles right-angled triangle with sides $1, 1, \sqrt2$.

| $\theta$ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ |
| --- | --- | --- | --- | --- | --- |
| $\sin\theta$ | $0$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ | $1$ |
| $\cos\theta$ | $1$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ | $0$ |
| $\tan\theta$ | $0$ | $\frac{\sqrt3}{3}$ | $1$ | $\sqrt3$ | undefined |

### 6. Radians

Angles are also measured in **radians**: $\pi$ radians $= 180^\circ$. On the unit circle, the angle in radians equals the length of the arc between $(1,0)$ and $P$. So $\sin\frac{\pi}{2} = 1$, $\cos\pi = -1$ and $\tan\frac{\pi}{4} = 1$. Radian measure is explained in note 1.05d.

## Key terms

| Term | Meaning |
| --- | --- |
| Sine ($\sin\theta$) | The $y$-coordinate on the unit circle at angle $\theta$ |
| Cosine ($\cos\theta$) | The $x$-coordinate on the unit circle at angle $\theta$ |
| Tangent ($\tan\theta$) | $\sin\theta/\cos\theta$, the gradient of the radius line at angle $\theta$ |
| Unit circle | Circle of radius 1 centred on the origin |
| Hypotenuse | The longest side of a right-angled triangle, opposite the right angle |
| Opposite / adjacent | Sides facing the angle / next to the angle |
| Quadrant | Region between two axes: 1st, 2nd, 3rd or 4th |
| CAST diagram | Sign rule: All positive in 1st, Sine in 2nd, Tan in 3rd, Cos in 4th |
| Radian | Angle unit where $\pi$ rad $= 180^\circ$ |
| Periodicity | $\sin$ and $\cos$ repeat every $360^\circ$; $\tan$ repeats every $180^\circ$ |
| Undefined | A value with no answer, e.g. $\tan 90^\circ$ because $\cos 90^\circ = 0$ |

## Worked examples

### Example 1: finding the other ratios (3 marks)

Given $\sin\theta = \tfrac35$ and $\theta$ is acute, find $\cos\theta$ and $\tan\theta$.

1. $\sin^2\theta + \cos^2\theta = 1$, so $\cos^2\theta = 1 - \tfrac{9}{25} = \tfrac{16}{25}$. (M1)
2. $\theta$ acute means $\cos\theta > 0$, so $\cos\theta = \tfrac45$. (A1)
3. $\tan\theta = \dfrac{\sin\theta}{\cos\theta} = \dfrac{3/5}{4/5} = \tfrac34$. (A1)

### Example 2: using the unit circle (3 marks)

Find the exact values of $\sin 120^\circ$, $\cos 120^\circ$ and $\tan 120^\circ$.

1. $120^\circ$ is in the second quadrant, with reference angle $180^\circ - 120^\circ = 60^\circ$. (M1)
2. $\sin 120^\circ = \sin 60^\circ = \tfrac{\sqrt3}{2}$ (positive in Q2); $\cos 120^\circ = -\cos 60^\circ = -\tfrac12$. (M1 A1)
3. $\tan 120^\circ = \dfrac{\sqrt3/2}{-1/2} = -\sqrt3$. (A1)

### Example 3: solving a simple trig equation (3 marks)

Find all $\theta$ with $0^\circ \le \theta < 360^\circ$ such that $\cos\theta = -\tfrac12$.

1. The reference angle is $60^\circ$ (since $\cos 60^\circ = \tfrac12$). (M1)
2. Cosine is negative in the second and third quadrants. (M1)
3. $\theta = 180^\circ - 60^\circ = 120^\circ$ or $\theta = 180^\circ + 60^\circ = 240^\circ$. (A1 A1)

### Example 4: a right-angled triangle (2 marks)

In a right-angled triangle the hypotenuse is 10 cm and an acute angle is $35^\circ$. Find the opposite side to the nearest 0.1 cm.

1. $\sin 35^\circ = \dfrac{\text{opp}}{10}$. (M1)
2. $\text{opp} = 10\sin 35^\circ = 5.7$ cm (1 d.p.). (A1)

## Exam technique and mark-scheme wording

- When asked for "sin, cos or tan of an obtuse angle", draw the unit circle, mark the quadrant and write the sign down; then use the reference angle with $30^\circ, 45^\circ$ or $60^\circ$ for an exact answer.
- "Find all values of $\theta$ in $0 \le \theta < 360$" needs every solution in the range; the number of solutions is set by the trig function (two for sin and cos, one or two for tan in a full turn, depending on the shifts).
- Exact values must be given as surds and fractions, not decimals such as $0.866$.
- Use CAST or a sketch in the working: "cos is negative in Q2 and Q3" earns the sign mark even if a slip follows.
- If a question says "show that", use $\sin^2\theta + \cos^2\theta = 1$ and state the sign choice from the quadrant.
- Keep your calculator in the right mode (degrees or radians). Check the mode before an exam paper; questions that mix radians and degrees state which to use.

## Common examiner mistakes

1. Using the triangle definition for obtuse angles, so giving a positive sine or cosine. Correct: use the unit circle and the quadrant sign.
2. Forgetting the sign: $\cos 120^\circ$ is $-\tfrac12$, not $\tfrac12$. Correct: use CAST.
3. Writing $\tan 90^\circ = 0$ or a large number. Correct: $\tan 90^\circ$ is undefined because $\cos 90^\circ = 0$.
4. Mixing degrees and radians, e.g. evaluating $\sin 30$ with the calculator in radian mode. Correct: check the mode in the display.
5. Using $\tfrac{\sqrt3}{3}$ for $\tan 60^\circ$. Correct: $\tan 60^\circ = \sqrt3$ and $\tan 30^\circ = \tfrac{\sqrt3}{3}$.
6. Giving $\sin^{-1}$ answers only, missing the second solution in the range. Correct: use symmetry of the unit circle to get all solutions.
7. Thinking $\sin\theta + \cos\theta = 1$. Correct: $\sin^2\theta + \cos^2\theta = 1$; the values do not add simply.

## Self-check quiz

1. In a right-angled triangle the opposite side is 7 cm and the adjacent side is 24 cm. Find the hypotenuse and $\sin\theta$.
2. State the signs of $\sin 210^\circ$, $\cos 210^\circ$ and $\tan 210^\circ$.
3. Find the exact value of $\sin 135^\circ + \cos 135^\circ$.
4. $\cos\theta = -\tfrac{2}{3}$ and $\theta$ is obtuse. Find $\tan\theta$ exactly.
5. Find all $\theta$ in $0^\circ \le \theta < 360^\circ$ with $\sin\theta = -\tfrac{\sqrt3}{2}$.
6. Explain why $\tan\theta$ has period $180^\circ$ but $\sin\theta$ has period $360^\circ$.
7. Write $\tan\frac{\pi}{3}$ as an exact value.

```youtube
id: PHARBTwF89k
title: A-Level Maths: E3-01 [Trig Graphs: Sketching sin(x), cos(x) & tan(x) from the Unit Circle]
channel: TLMaths
```

## Self-check answers

1. Hypotenuse $= \sqrt{7^2 + 24^2} = \sqrt{625} = 25$ cm; $\sin\theta = \tfrac{7}{25}$. (2 marks)
2. $210^\circ$ is in Q3: $\sin$ negative, $\cos$ negative; $\tan = \frac{-}{-}$ positive. (2 marks)
3. $\sin 135^\circ = \tfrac{\sqrt2}{2}$; $\cos 135^\circ = -\tfrac{\sqrt2}{2}$; sum $= 0$. (2 marks)
4. $\sin^2\theta = 1 - \tfrac49 = \tfrac59$, so $\sin\theta = \tfrac{\sqrt5}{3}$ (positive since obtuse). $\tan\theta = \dfrac{\sqrt5/3}{-2/3} = -\tfrac{\sqrt5}{2}$. (3 marks)
5. Reference angle $60^\circ$; sine negative in Q3 and Q4: $\theta = 240^\circ$ or $300^\circ$. (2 marks)
6. $\tan\theta$ is the gradient of $OP$; rotating $180^\circ$ gives the same line direction, so the gradient repeats. Sine is the $y$-coordinate and only repeats after a full $360^\circ$ turn. (2 marks)
7. $\tfrac{\pi}{3} = 60^\circ$, so $\tan\frac{\pi}{3} = \sqrt3$. (1 mark)
