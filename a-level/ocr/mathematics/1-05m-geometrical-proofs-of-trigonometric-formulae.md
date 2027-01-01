**Specification:** OCR A Level Mathematics A H240 — 1.05m Geometrical proofs of trigonometric formulae (Trigonometry).

## What you need to know

A **geometrical proof** of a trigonometric formula starts from a picture — usually a unit circle or a triangle — and uses lengths, angles and Pythagoras or the cosine rule to show that the algebraic formula must be true. The main results proved this way are the addition formulae, the double angle formulae, and the area formula $\frac{1}{2}ab\sin C$.

**Analogy:** a geometrical proof is like checking that a folding chair really works by unfolding it step by step. You draw the shape, label every length, and follow the geometry until the formula appears. The picture is the evidence; the algebra is the conclusion.

### 1. Tools you will use

- The **unit circle**: a circle of radius 1 centred at the origin $(0,0)$. The point at angle $\theta$ anticlockwise from the positive $x$-axis is $(\cos\theta, \sin\theta)$.
- **Pythagoras' theorem**: in a right-angled triangle with legs $p, q$ and hypotenuse $r$, $p^2 + q^2 = r^2$.
- **Distance between two points**: $d^2 = (x_1 - x_2)^2 + (y_1 - y_2)^2$.
- **Cosine rule**: in a triangle with sides $a, b, c$ and angle $C$ opposite $c$, $c^2 = a^2 + b^2 - 2ab\cos C$.
- **Even and odd properties**: $\cos(-\theta) = \cos\theta$ and $\sin(-\theta) = -\sin\theta$.
- **Complementary angles**: $\sin\theta = \cos(90^\circ - \theta)$ and $\cos\theta = \sin(90^\circ - \theta)$ (in radians, $90^\circ = \frac{\pi}{2}$).
- **Area of a triangle**: area $= \frac{1}{2} \times \text{base} \times \text{perpendicular height}$.

### 2. Proof of $\cos(A - B) = \cos A\cos B + \sin A\sin B$

1. Draw the unit circle. Mark $P(\cos A, \sin A)$ at angle $A$ and $Q(\cos B, \sin B)$ at angle $B$, with $A > B$.
2. The angle $POQ$ at the centre is $A - B$.
3. In triangle $OPQ$, $OP = OQ = 1$. The cosine rule gives $PQ^2 = 1^2 + 1^2 - 2(1)(1)\cos(A - B) = 2 - 2\cos(A - B)$.
4. The distance formula gives $PQ^2 = (\cos A - \cos B)^2 + (\sin A - \sin B)^2$.
5. Expand: $\cos^2 A - 2\cos A\cos B + \cos^2 B + \sin^2 A - 2\sin A\sin B + \sin^2 B$.
6. Group using $\cos^2 A + \sin^2 A = 1$ and $\cos^2 B + \sin^2 B = 1$: $PQ^2 = 2 - 2\cos A\cos B - 2\sin A\sin B$.
7. Equate the two expressions for $PQ^2$: $2 - 2\cos(A - B) = 2 - 2\cos A\cos B - 2\sin A\sin B$.
8. Divide by $-2$: $\cos(A - B) = \cos A\cos B + \sin A\sin B$.

### 3. Deducing the other addition formulae

**$\cos(A + B)$**: replace $B$ by $-B$ in the result above. Since $\cos(-B) = \cos B$ and $\sin(-B) = -\sin B$:

$$\cos(A + B) = \cos A\cos B - \sin A\sin B$$

**$\sin(A + B)$**: write $\sin(A + B) = \cos\left(\frac{\pi}{2} - (A + B)\right) = \cos\left(\left(\frac{\pi}{2} - A\right) - B\right)$, then apply the $\cos$ difference formula:

$$\sin(A + B) = \cos\left(\frac{\pi}{2} - A\right)\cos B + \sin\left(\frac{\pi}{2} - A\right)\sin B = \sin A\cos B + \cos A\sin B$$

**$\sin(A - B)$**: replace $B$ by $-B$ in the $\sin$ sum formula: $\sin(A - B) = \sin A\cos B - \cos A\sin B$.

**$\tan(A + B)$**: divide the sine result by the cosine result and divide top and bottom by $\cos A\cos B$:

$$\tan(A + B) = \frac{\sin A\cos B + \cos A\sin B}{\cos A\cos B - \sin A\sin B} = \frac{\tan A + \tan B}{1 - \tan A\tan B}$$

Replacing $B$ by $-B$ gives $\tan(A - B) = \frac{\tan A - \tan B}{1 + \tan A\tan B}$.

### 4. Double angle formulae from the addition formulae

Put $A = B = \theta$:

- $\sin 2\theta = \sin(\theta + \theta) = \sin\theta\cos\theta + \cos\theta\sin\theta = 2\sin\theta\cos\theta$.
- $\cos 2\theta = \cos(\theta + \theta) = \cos^2\theta - \sin^2\theta$. Using $\sin^2\theta = 1 - \cos^2\theta$ gives $2\cos^2\theta - 1$; using $\cos^2\theta = 1 - \sin^2\theta$ gives $1 - 2\sin^2\theta$.
- $\tan 2\theta = \frac{2\tan\theta}{1 - \tan^2\theta}$.

### 5. Proof of the area formula $\text{Area} = \frac{1}{2}ab\sin C$

1. Draw triangle $ABC$ with sides marked $a = BC$, $b = CA$ and angle $C$ between them.
2. Drop the perpendicular from $B$ to the line $AC$. Let its length be $h$, the height of the triangle.
3. In the right-angled triangle formed at $B$, the hypotenuse is $BC = a$ and the angle at $C$ is $C$, so $\sin C = \frac{h}{a}$, giving $h = a\sin C$.
4. Area $= \frac{1}{2} \times \text{base} \times \text{height} = \frac{1}{2} \times b \times a\sin C = \frac{1}{2}ab\sin C$.

### 6. Writing a geometrical proof that earns credit

1. Draw a clear, labelled diagram and define every point and angle.
2. State the known results you use (cosine rule, Pythagoras, coordinates of a point on the unit circle).
3. Show the algebra step by step.
4. End with the formula you were asked to prove, and say that the proof is complete.
5. Note any hidden assumption, for example using acute angles in the diagram but stating that the result holds for all angles by symmetry or by the $\cos(-x)$ and $\sin(-x)$ properties.

## Key terms

| Term | Meaning |
| --- | --- |
| Unit circle | Circle of radius 1 centred at the origin; point at angle $\theta$ is $(\cos\theta, \sin\theta)$ |
| Geometrical proof | Proof that starts from a diagram and known geometry results |
| Addition formula | Formula for $\sin(A\pm B)$, $\cos(A\pm B)$ or $\tan(A\pm B)$ |
| Double angle formula | Addition formula with $A = B = \theta$ |
| Cosine rule | $c^2 = a^2 + b^2 - 2ab\cos C$ in a triangle |
| Distance formula | $d^2 = (x_1 - x_2)^2 + (y_1 - y_2)^2$ between two points |
| Even function | Function with $f(-x) = f(x)$; $\cos(-x) = \cos x$ |
| Odd function | Function with $f(-x) = -f(x)$; $\sin(-x) = -\sin x$ |
| Complementary angle | Two angles adding to $90^\circ$ ($\frac{\pi}{2}$ rad) |
| Perpendicular height | The height measured at right angles to the chosen base |
| $\sin^2\theta + \cos^2\theta = 1$ | Pythagoras on the unit circle |
| General angle | Any angle, including obtuse and reflex angles |

## Worked examples

### Example 1: proving the cosine difference formula (4 marks)

Using the unit circle and the cosine rule, prove that $\cos(A - B) = \cos A\cos B + \sin A\sin B$ for $0 < B < A < 2\pi$.

1. Let $P(\cos A, \sin A)$ and $Q(\cos B, \sin B)$ be points on the unit circle, with angle $POQ = A - B$ (M1 for correct coordinates and angle; A1 for the diagram stated).
2. Cosine rule in triangle $OPQ$: $PQ^2 = 1 + 1 - 2\cos(A - B)$ (M1).
3. Distance formula: $PQ^2 = (\cos A - \cos B)^2 + (\sin A - \sin B)^2 = \cos^2 A + \cos^2 B - 2\cos A\cos B + \sin^2 A + \sin^2 B - 2\sin A\sin B$ (M1).
4. Using $\sin^2 A + \cos^2 A = 1$ and $\sin^2 B + \cos^2 B = 1$: $PQ^2 = 2 - 2\cos A\cos B - 2\sin A\sin B$.
5. Equate and divide by $-2$: $\cos(A - B) = \cos A\cos B + \sin A\sin B$ (A1).

### Example 2: deducing $\sin(A + B)$ (3 marks)

Use the result $\cos(A - B) = \cos A\cos B + \sin A\sin B$ and the complementary angle property to show that $\sin(A + B) = \sin A\cos B + \cos A\sin B$.

1. $\sin(A + B) = \cos\left(\frac{\pi}{2} - (A + B)\right) = \cos\left(\left(\frac{\pi}{2} - A\right) - B\right)$ (M1).
2. Apply the cosine difference formula with $A' = \frac{\pi}{2} - A$ and $B' = B$: $\cos\left(\frac{\pi}{2} - A\right)\cos B + \sin\left(\frac{\pi}{2} - A\right)\sin B$ (M1).
3. $\cos\left(\frac{\pi}{2} - A\right) = \sin A$ and $\sin\left(\frac{\pi}{2} - A\right) = \cos A$, so the expression is $\sin A\cos B + \cos A\sin B$ (A1).

### Example 3: deriving the double angle formulae (3 marks)

Using the addition formulae, show that $\sin 2\theta = 2\sin\theta\cos\theta$ and $\cos 2\theta = 1 - 2\sin^2\theta$.

1. $\sin 2\theta = \sin(\theta + \theta) = \sin\theta\cos\theta + \cos\theta\sin\theta = 2\sin\theta\cos\theta$ (M1, A1).
2. $\cos 2\theta = \cos(\theta + \theta) = \cos^2\theta - \sin^2\theta$ (M1).
3. Replace $\cos^2\theta$ by $1 - \sin^2\theta$: $1 - \sin^2\theta - \sin^2\theta = 1 - 2\sin^2\theta$ (A1).

### Example 4: area of a triangle (3 marks)

Prove that the area of triangle $ABC$ with sides $a = BC$, $b = CA$ and included angle $C$ is $\frac{1}{2}ab\sin C$.

1. Drop the perpendicular from $B$ to $AC$; call its length $h$ (M1).
2. In the right-angled triangle at $C$: $\sin C = \frac{h}{a}$, so $h = a\sin C$ (M1).
3. Area $= \frac{1}{2} \times \text{base} \times \text{height} = \frac{1}{2} \times b \times a\sin C = \frac{1}{2}ab\sin C$ (A1).

## Exam technique and mark-scheme wording

- "**Prove geometrically**" or "**Using the diagram**" means show the diagram-based reasoning; quoting the formula from memory earns no marks. Label the points you use.
- "**Hence**" or "**Deduce**" means use the previous result; name the substitution (for example "put $B = -B$").
- Method marks are given for a correct coordinate set-up or a correct application of the cosine rule; accuracy marks for a clean finish with the identity stated.
- For "**show that**" questions where the answer is given, write the left-hand side and transform it step by step; do not write "RHS = ..." first.
- State the properties you use: "$\cos(-B) = \cos B$ and $\sin(-B) = -\sin B$" earns explanation credit.
- If the proof uses a diagram with acute angles, say the result extends to other angles; examiners accept the standard sine and cosine symmetry arguments.
- The area formula $\frac{1}{2}ab\sin C$ is not in the formulae booklet in every form — be ready to derive or quote it correctly. Do not accept $\frac{1}{2}ab\cos C$.

## Common examiner mistakes

1. Quoting the result without geometry. Correct: show the unit circle or triangle construction and the algebra that follows.
2. Using $\cos(A - B) = \cos A\cos B - \sin A\sin B$. Correct: the minus version is for $\cos(A + B)$.
3. Forgetting the cosine rule factor of 2. Correct: $c^2 = a^2 + b^2 - 2ab\cos C$.
4. Mixing degrees and radians in the same proof (for example $\sin(A+B) = \cos(90^\circ - (A+B))$ when working in radians). Correct: use $\frac{\pi}{2}$ in radians.
5. Forgetting $\sin(-B) = -\sin B$ and getting the sign wrong when replacing $B$ by $-B$. Correct: cosine is even, sine is odd.
6. Not stating which side is the base and which the perpendicular height in the area proof. Correct: mark the altitude and say $h = a\sin C$.
7. Using the wrong side with the angle in $\frac{1}{2}ab\sin C$. Correct: $a$ and $b$ must be the two sides that MEET at angle $C$.
8. Writing "$\sin A = \sin(90^\circ - A)$". Correct: $\sin A = \cos(90^\circ - A)$ and $\cos A = \sin(90^\circ - A)$.

## Self-check quiz

1. State the coordinates of a point on the unit circle at angle $\theta$, and the identity that follows from Pythagoras.
2. In the proof of $\cos(A - B)$, which two ways of writing $PQ^2$ are equated?
3. Use the cosine addition result to obtain $\cos(A + B)$.
4. Derive $\tan(A + B)$ from $\sin(A + B)$ and $\cos(A + B)$.
5. Derive the three forms of $\cos 2\theta$ from the addition formula.
6. Prove that the area of a triangle with sides $a$ and $b$ meeting at angle $C$ is $\frac{1}{2}ab\sin C$.
7. Starting from $\sin(A - B) = \sin A\cos B - \cos A\sin B$, find $\sin(A + B)$.
8. Explain why a diagram drawn with acute angles can still prove a result for all angles.

```youtube
id: KaxRZkO0aPY
title: A-Level Maths: E6-01 Compound Angles: Proving the Compound Angle Formulae
channel: TLMaths
```

## Self-check answers

1. $(\cos\theta, \sin\theta)$; Pythagoras gives $\cos^2\theta + \sin^2\theta = 1$ (2 marks).
2. $PQ^2 = 2 - 2\cos(A - B)$ from the cosine rule on $OPQ$, and $PQ^2 = (\cos A - \cos B)^2 + (\sin A - \sin B)^2$ from the distance formula (2 marks).
3. Replace $B$ by $-B$: $\cos(A - (-B)) = \cos A\cos(-B) + \sin A\sin(-B) = \cos A\cos B - \sin A\sin B$ (2 marks).
4. $\tan(A+B) = \frac{\sin(A+B)}{\cos(A+B)} = \frac{\sin A\cos B + \cos A\sin B}{\cos A\cos B - \sin A\sin B}$; divide top and bottom by $\cos A\cos B$ to get $\frac{\tan A + \tan B}{1 - \tan A\tan B}$ (2 marks).
5. Put $A = B = \theta$: $\cos 2\theta = \cos^2\theta - \sin^2\theta$; substitute $\sin^2\theta = 1 - \cos^2\theta$ for $2\cos^2\theta - 1$; substitute $\cos^2\theta = 1 - \sin^2\theta$ for $1 - 2\sin^2\theta$ (3 marks).
6. Drop the perpendicular $h$ from the end of side $a$ to side $b$: $h = a\sin C$; area $= \frac{1}{2}bh = \frac{1}{2}ab\sin C$ (2 marks).
7. Replace $B$ by $-B$: $\sin(A - (-B)) = \sin A\cos(-B) - \cos A\sin(-B) = \sin A\cos B + \cos A\sin B$ (2 marks).
8. Every step uses identities ($\cos(-x) = \cos x$, $\sin(-x) = -\sin x$) and the cosine rule and Pythagoras, which hold for all angles; the acute case shows the algebraic structure, and symmetry extends it (1 mark).
