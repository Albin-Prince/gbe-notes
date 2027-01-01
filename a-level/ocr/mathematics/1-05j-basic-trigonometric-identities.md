**Specification:** OCR A Level Mathematics A H240 — 1.05j Basic trigonometric identities (Trigonometry).

## What you need to know

An **identity** is an equation that is true for every value of the variable for which both sides are defined. The two basic trigonometric identities connect $\sin\theta$, $\cos\theta$ and $\tan\theta$ (where $\theta$ is an angle, in degrees or radians) so that you can switch between them freely.

**Analogy:** $\sin\theta$ and $\cos\theta$ are like the two legs of a right-angled triangle whose hypotenuse is always 1. However the angle changes, the legs move, but the sum of the squares of the legs always equals the square of the hypotenuse, which is 1. The identity is the rule that the legs must always obey.

### 1. The two identities

For every value of $\theta$:

$$\sin^2\theta + \cos^2\theta \equiv 1$$

$$\tan\theta \equiv \frac{\sin\theta}{\cos\theta} \qquad (\cos\theta \ne 0)$$

- The symbol $\equiv$ means "is identical to": the statement is true for all $\theta$.
- $\sin^2\theta$ is a shorthand for $(\sin\theta)^2$. It does NOT mean $\sin(\theta^2)$.
- The second identity has a condition: when $\cos\theta = 0$ (that is $\theta = 90^\circ, 270^\circ$, or $\frac{\pi}{2}, \frac{3\pi}{2}$ in radians), $\tan\theta$ is undefined and the fraction is not valid.
- The first identity holds for every $\theta$, including $\theta = 90^\circ$: $\sin^2 90^\circ + \cos^2 90^\circ = 1 + 0 = 1$.

### 2. Where $\sin^2\theta + \cos^2\theta = 1$ comes from

1. Draw a point $P$ on a circle of radius 1 centred on the origin, with $OP$ making angle $\theta$ with the positive $x$-axis.
2. Drop a perpendicular from $P$ to the $x$-axis. It meets the axis at $(\cos\theta, 0)$, so the point $P$ has coordinates $(\cos\theta, \sin\theta)$.
3. The right-angled triangle has legs $|\cos\theta|$ and $|\sin\theta|$ and hypotenuse 1.
4. Pythagoras gives $|\cos\theta|^2 + |\sin\theta|^2 = 1^2$, so $\sin^2\theta + \cos^2\theta = 1$.

Because the coordinates of a point on the unit circle can be negative, the identity covers all four quadrants, not just acute angles.

### 3. Rearrangements you will use

From $\sin^2\theta + \cos^2\theta = 1$:

- $\sin^2\theta = 1 - \cos^2\theta$ and $\cos^2\theta = 1 - \sin^2\theta$.
- $(\sin\theta + \cos\theta)^2 = \sin^2\theta + 2\sin\theta\cos\theta + \cos^2\theta = 1 + 2\sin\theta\cos\theta$.
- $(\sin\theta - \cos\theta)^2 = 1 - 2\sin\theta\cos\theta$.
- $1 + \tan^2\theta = \sec^2\theta$ (proved in 1.05k by dividing the first identity by $\cos^2\theta$).

### 4. Finding one ratio when you know another

1. Use the identity to find the square of the unknown ratio, e.g. $\sin^2\theta = 1 - \cos^2\theta$.
2. Take the square root: remember $\sin\theta = \pm\sqrt{1 - \cos^2\theta}$.
3. Choose the sign using the quadrant the angle lies in: in quadrant 1 (0° to 90°) all ratios are positive; in quadrant 2 (90° to 180°) only sine is positive; in quadrant 3 (180° to 270°) only tangent is positive; in quadrant 4 (270° to 360°) only cosine is positive.
4. Use $\tan\theta = \frac{\sin\theta}{\cos\theta}$ for the third ratio.

### 5. How to prove an identity

1. Write down the identity you must prove. Do not set the two sides equal and rearrange — that assumes what you are trying to show.
2. Start from the side that looks more complicated: usually the side with more terms, fractions or higher powers.
3. Replace any $\tan\theta$ by $\frac{\sin\theta}{\cos\theta}$ and any squared terms by $1 - \text{the other square}$.
4. Use common denominators, factorising, or multiply numerator and denominator by the same expression.
5. Keep working until you reach exactly the other side, then write a conclusion such as "therefore LHS = RHS".
6. State any restriction, such as $\cos\theta \ne 0$ or $\sin\theta \ne 0$, when you divide by it.

### 6. Solving equations with the identity

1. Substitute $1 - \sin^2\theta$ for $\cos^2\theta$ (or $1 - \cos^2\theta$ for $\sin^2\theta$) so the equation contains only ONE trigonometric ratio.
2. Rearrange to a quadratic and solve by factorising or the quadratic formula.
3. Solve each factor for the ratio. Check each value lies between $-1$ and $1$; values such as $\sin\theta = 2$ have no solution.
4. Find all angles in the given interval using symmetry of the sine or cosine graph (see 1.05o for the full method).

## Key terms

| Term | Meaning |
| --- | --- |
| Identity | An equation true for all values of the variable where both sides are defined |
| $\sin^2\theta$ | The square $(\sin\theta)^2$ of the sine of $\theta$ |
| $\cos^2\theta$ | The square $(\cos\theta)^2$ of the cosine of $\theta$ |
| Pythagorean identity | $\sin^2\theta + \cos^2\theta \equiv 1$, from Pythagoras on the unit circle |
| Tangent identity | $\tan\theta \equiv \frac{\sin\theta}{\cos\theta}$ for $\cos\theta \ne 0$ |
| Unit circle | Circle of radius 1 centred on the origin; a point on it is $(\cos\theta, \sin\theta)$ |
| Quadrant | One of the four quarters of the coordinate plane; it fixes the sign of each ratio |
| Obtuse angle | An angle between 90° and 180° (quadrant 2) |
| Principal value | The single value the inverse function returns; other solutions come from symmetry |
| Equivalent equation | An equation with the same solutions as the original |
| LHS, RHS | Left-hand side and right-hand side of an identity or equation |
| Radians | The A-level angle unit; $180^\circ = \pi$ rad |

## Worked examples

### Example 1: finding tan from cos (3 marks)

Given that $\cos\theta = -\frac{3}{5}$ and $\theta$ is obtuse, find the exact values of $\sin\theta$ and $\tan\theta$.

1. $\sin^2\theta = 1 - \cos^2\theta = 1 - \frac{9}{25} = \frac{16}{25}$ (M1).
2. $\sin\theta = \pm\frac{4}{5}$. The angle is obtuse (quadrant 2), where sine is positive, so $\sin\theta = \frac{4}{5}$ (A1; the sign must be justified).
3. $\tan\theta = \frac{\sin\theta}{\cos\theta} = \frac{4/5}{-3/5} = -\frac{4}{3}$ (A1).

### Example 2: proving an identity (3 marks)

Prove that $\frac{1 - \cos^2\theta}{\sin\theta\cos\theta} \equiv \tan\theta$.

1. LHS $= \frac{\sin^2\theta}{\sin\theta\cos\theta}$, using $\sin^2\theta = 1 - \cos^2\theta$ (M1).
2. Cancel one factor of $\sin\theta$: $= \frac{\sin\theta}{\cos\theta}$ (M1).
3. $= \tan\theta =$ RHS, using the tangent identity (A1). This is valid for $\sin\theta \ne 0$ and $\cos\theta \ne 0$.

### Example 3: solving an equation (4 marks)

Solve $2\cos^2\theta + \sin\theta = 1$ for $0^\circ \le \theta \le 360^\circ$.

1. $2(1 - \sin^2\theta) + \sin\theta = 1$ (M1).
2. $2\sin^2\theta - \sin\theta - 1 = 0$, so $(2\sin\theta + 1)(\sin\theta - 1) = 0$ (M1).
3. So $\sin\theta = -\frac{1}{2}$ or $\sin\theta = 1$ (A1).
4. $\sin\theta = -\frac{1}{2}$ gives $\theta = 180^\circ + 30^\circ = 210^\circ$ and $\theta = 360^\circ - 30^\circ = 330^\circ$; $\sin\theta = 1$ gives $\theta = 90^\circ$ (A1).
5. Solutions: $\theta = 90^\circ, 210^\circ, 330^\circ$.

### Example 4: simplifying (2 marks)

Simplify $\frac{\sin^3\theta + \sin\theta\cos^2\theta}{\cos\theta}$ for $\cos\theta \ne 0$.

1. Factor out $\sin\theta$: $\frac{\sin\theta(\sin^2\theta + \cos^2\theta)}{\cos\theta}$ (M1).
2. $\sin^2\theta + \cos^2\theta = 1$, so the expression is $\frac{\sin\theta}{\cos\theta} = \tan\theta$ (A1).

## Exam technique and mark-scheme wording

- "**Show that**" and "**Prove that**" mean write a logical chain from one side to the other. Start with LHS $=$ and end with "= RHS". Method marks reward a correct use of an identity; accuracy marks reward the correct simplified result.
- "**Given that** $\sin\theta = \dots$, find..." needs a sign justified by the quadrant. Write "since $\theta$ is obtuse, $\sin\theta > 0$" to earn the accuracy mark.
- "**Simplify**" means write the expression as a single trigonometric ratio or a number. Always quote the restriction on $\theta$ when you cancel a factor such as $\cos\theta$.
- "**Hence**" means use the result you have just found; "**hence or otherwise**" allows any valid method.
- For solutions in an interval, give every angle in the interval and no others. If the interval is in radians, write answers in radians, for example $\frac{\pi}{6}$.
- Do not accept "$\sin^2\theta = \sin(\theta^2)$" in an explanation. Write $\sin^2\theta = (\sin\theta)^2$.
- For AO2 reasoning marks, say which identity you are using ("using $\sin^2\theta + \cos^2\theta = 1$") rather than just writing the result.

## Common examiner mistakes

1. Writing $\sin^2\theta$ for $\sin(\theta^2)$. Correct: $\sin^2\theta$ means $(\sin\theta)^2$.
2. Forgetting the $\pm$ when taking a square root. Correct: $\sin\theta = \pm\sqrt{1 - \cos^2\theta}$, then choose the sign by quadrant.
3. Dividing by $\cos\theta$ or $\sin\theta$ without checking it can be zero. Correct: state the restriction, or keep the factor and solve it equal to zero.
4. "Proving" an identity by substituting $\theta = 30^\circ$ and showing both sides are equal. Correct: check a few values is not a proof; transform one side algebraically.
5. Writing $\tan\theta = \sin\theta\cos\theta$. Correct: $\tan\theta = \frac{\sin\theta}{\cos\theta}$.
6. Using $\sin^2\theta = 1 + \cos^2\theta$. Correct: $\sin^2\theta = 1 - \cos^2\theta$.
7. Using the wrong quadrant sign for an obtuse or reflex angle. Correct: decide the quadrant first, then the sign.
8. Mixing degrees and radians in the same answer. Correct: match the interval you are given.

## Self-check quiz

1. State the two basic trigonometric identities, including the condition on the tangent identity.
2. Explain in one sentence why $\sin^2\theta + \cos^2\theta = 1$ holds for every angle $\theta$.
3. Given $\sin\theta = -\frac{7}{25}$ and $180^\circ < \theta < 270^\circ$, find the exact values of $\cos\theta$ and $\tan\theta$.
4. Simplify $\sin^2\theta + \cos^2\theta + \tan^2\theta$.
5. Prove that $\frac{\sin\theta}{1 + \cos\theta} \cdot \frac{1 - \cos\theta}{1 - \cos\theta} = \frac{1 - \cos\theta}{\sin\theta}$, and explain what this shows.
6. Solve $3\sin^2\theta - 2\cos^2\theta = 1$ for $0^\circ \le \theta \le 360^\circ$, giving answers to 1 decimal place.
7. Show that $(\sin\theta + \cos\theta)^2 \equiv 1 + 2\sin\theta\cos\theta$.
8. Explain why $\tan 90^\circ$ is not defined.

```youtube
id: SifUQHn9f78
title: Trigonometric Identities
channel: 1st Class Maths
```

## Self-check answers

1. $\sin^2\theta + \cos^2\theta \equiv 1$; $\tan\theta \equiv \frac{\sin\theta}{\cos\theta}$ for $\cos\theta \ne 0$ (1 mark each).
2. A point on the unit circle at angle $\theta$ is $(\cos\theta, \sin\theta)$, and Pythagoras gives the sum of the squared coordinates as 1 (1 mark).
3. $\cos^2\theta = 1 - \frac{49}{625} = \frac{576}{625}$, so $\cos\theta = -\frac{24}{25}$ (negative in quadrant 3) (1 mark); $\tan\theta = \frac{-7/25}{-24/25} = \frac{7}{24}$ (1 mark).
4. $\sin^2\theta + \cos^2\theta = 1$, so the expression is $1 + \tan^2\theta$, which equals $\sec^2\theta$ (1 mark).
5. $\sin^2\theta = 1 - \cos^2\theta = (1 - \cos\theta)(1 + \cos\theta)$; the factor $(1 + \cos\theta)$ cancels to give $\frac{1 - \cos\theta}{\sin\theta}$. It proves the identity $\frac{\sin\theta}{1 + \cos\theta} \equiv \frac{1 - \cos\theta}{\sin\theta}$ for $1 + \cos\theta \ne 0$ (2 marks).
6. $3(1 - \cos^2\theta) - 2\cos^2\theta = 1$, so $5\cos^2\theta = 2$, $\cos\theta = \pm\sqrt{\frac{2}{5}} = \pm 0.6325$. $\theta = 50.8^\circ, 129.2^\circ, 230.8^\circ, 309.2^\circ$ to 1 d.p. (3 marks; accept 50.77° etc.).
7. LHS $= \sin^2\theta + 2\sin\theta\cos\theta + \cos^2\theta = 1 + 2\sin\theta\cos\theta$ = RHS (2 marks).
8. $\tan\theta = \frac{\sin\theta}{\cos\theta}$ and $\cos 90^\circ = 0$, so the fraction has a zero denominator and is undefined (1 mark).
