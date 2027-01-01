**Specification:** OCR A Level Mathematics A H240 — 3.03p Resultants and components of forces (Forces and Newton's laws).

## What you need to know

**Analogy:** two people pulling a heavy sled from different sides is not like one person pulling with the sum of their strengths. The sled behaves as if one "pretend" person pulled along a line between the two. That pretend pull is the resultant.

### 1. Forces are vectors

A **force** is a push or a pull, measured in **newtons** (N). A force is a **vector**: it has a size (magnitude) and a direction. "10 N" is not a complete force until you say which way it acts. Two 10 N forces at right angles do not act like one 20 N force.

Start every mechanics problem with a **force diagram**: a dot for the particle and one arrow for each force acting on it, labelled with its size. Draw only forces acting on the particle. A labelled diagram can earn marks by itself.

### 2. The resultant

The **resultant** of a set of forces is the single force that has the same effect as all of them together. Forces add tip to tail (as vectors), not as plain numbers.

### 3. Two forces at right angles

If forces $P$ and $Q$ act at a point at right angles, the resultant $R$ is the diagonal of a rectangle:

$$R=\sqrt{P^2+Q^2}$$

If $\theta$ is the angle between the resultant and $P$, then

$$\tan\theta=\frac{Q}{P}$$

For $P=6$ N and $Q=8$ N: $R=\sqrt{36+64}=10$ N, at $\tan^{-1}(8/6)=53.1^\circ$ from the 6 N force, tipped towards the 8 N force.

### 4. Resolving a force into components

**Resolving** is the reverse: replacing one force by two perpendicular components along chosen axes. If a force $F$ makes an angle $\theta$ with the chosen direction:

$$F_x=F\cos\theta,\qquad F_y=F\sin\theta$$

- The component **next to** the angle uses $\cos$.
- The component **opposite** the angle uses $\sin$.
- Check with $\theta=0$: $\cos0=1$ keeps the whole force along the direction; $\sin0=0$ gives no perpendicular part.

So a pull of $F$ at $\theta$ above the horizontal has horizontal part $F\cos\theta$ and upward part $F\sin\theta$.

### 5. Two forces at any angle

If $P$ and $Q$ act at a point with angle $\theta$ between them, resolve along $P$:

$$R_x=P+Q\cos\theta,\qquad R_y=Q\sin\theta,\qquad R=\sqrt{R_x^2+R_y^2}$$

This is the same as the parallelogram (cosine rule) form

$$R^2=P^2+Q^2+2PQ\cos\theta$$

The plus sign is correct because $\theta$ is the angle between the two forces drawn from the same point. The angle inside the triangle of forces is $180^\circ-\theta$, and $\cos(180^\circ-\theta)=-\cos\theta$.

### 6. Resultant of several forces: the component method

1. Choose two perpendicular axes (horizontal/vertical, or along/across a slope).
2. Resolve every force on both axes, with one positive direction per axis.
3. Add the components on each axis separately: $R_x=\sum F_x$ and $R_y=\sum F_y$.
4. Find the magnitude $R=\sqrt{R_x^2+R_y^2}$.
5. Find the direction from $\tan\theta=\frac{\lvert R_y\rvert}{\lvert R_x\rvert}$, and say clearly what the angle is measured from (for example "above the horizontal" or a bearing).

### 7. Equilibrium

If the resultant is zero, the particle is in **equilibrium**: it stays at rest or moves with constant velocity. In component form $\sum F_x=0$ and $\sum F_y=0$ together give $R=0$. A third force that balances two known forces is equal and opposite to their resultant.

### 8. Direction of motion and acceleration

By Newton's second law a particle accelerates in the direction of the resultant force. The **velocity** gives the direction of motion. These agree only when the particle started from rest.

## Key terms

| Term | Meaning |
|---|---|
| Force | A push or a pull, measured in newtons (N); a vector. |
| Newton (N) | SI unit of force: $1\ \text{N}=1\ \text{kg m/s}^2$. |
| Magnitude | The size of a vector, always positive. |
| Direction | The way a vector points; often an angle or a bearing. |
| Resultant | The single force with the same effect as all the forces acting. |
| Component | The part of a force along a chosen direction. |
| Resolve | Replace one force by two perpendicular components. |
| Equilibrium | Resultant force is zero: rest or constant velocity. |
| Force diagram | Sketch of one body with each force acting on it as a labelled arrow. |
| Parallelogram law | Two forces are added as sides of a parallelogram; the resultant is the diagonal. |
| Bearing | Direction measured clockwise from north, as three digits. |
| Perpendicular components | Components at $90^\circ$; the square root of the sum of squares gives the resultant. |

## Worked examples

### Example 1 (2 marks)
Two forces of 5 N and 12 N act at a point at right angles. Find the magnitude of the resultant.

$$R=\sqrt{5^2+12^2}=\sqrt{169}=13\ \text{N}$$

(M1 for the right-angle formula, A1 for 13 N with units.)

### Example 2 (4 marks)
Forces of 10 N and 10 N act at a point with an angle of $60^\circ$ between them. Find the magnitude and direction of the resultant.

1. Along the first force: $R_x=10+10\cos60^\circ=10+5=15$ N (M1).
2. Perpendicular to it: $R_y=10\sin60^\circ=8.66$ N (M1).
3. Magnitude: $R=\sqrt{15^2+8.66^2}=\sqrt{300}=17.3$ N (A1).
4. Direction: $\tan\theta=\frac{8.66}{15}$ gives $\theta=30^\circ$ from the first force. By symmetry the resultant bisects the $60^\circ$ angle (A1).

### Example 3 (3 marks)
A rope pulls with 80 N at $25^\circ$ above the horizontal. Find the horizontal and vertical components to 3 s.f.

Horizontal $=80\cos25^\circ=72.5$ N (M1 A1). Vertical $=80\sin25^\circ=33.8$ N upward (A1).

### Example 4 (4 marks)
Three forces act on a particle: 7 N east, 5 N north and 3 N west. Find the magnitude and direction of the resultant.

1. East–west: $R_x=7-3=4$ N (M1).
2. North–south: $R_y=5$ N (A1).
3. $R=\sqrt{4^2+5^2}=\sqrt{41}=6.40$ N (A1).
4. $\tan\theta=\frac54$ gives $\theta=51.3^\circ$ north of east. As a bearing the resultant acts on $051.3^\circ$ (A1).

## Exam technique and mark-scheme wording

- Typical wording: "Find the magnitude and direction of the resultant force" or "... giving its direction as a bearing". Give both parts. A magnitude alone loses the direction mark.
- Method marks come from a correct diagram or stated resolution; accuracy marks come from the value with units.
- "In which direction does the particle accelerate?" Answer with the direction of the resultant force (for example "due east" or "at $30^\circ$ to the horizontal").
- Write "R(east)" or "R(up the slope)" to show which direction you resolved in; keep one sign convention.
- For "show that ..." keep at least 4 significant figures until the last line so rounding does not break the answer.
- AO2: a new setting (two ropes, three forces, forces on a slope) still uses the same component method.

## Common examiner mistakes

1. Adding sizes as plain numbers: 6 N + 8 N = 14 N for perpendicular forces. Correct: $\sqrt{6^2+8^2}=10$ N.
2. Swapping sin and cos: using $F\sin\theta$ for the component next to the angle. Correct: next to the angle is $\cos$.
3. Giving an angle with no reference direction ("$53^\circ$"). Correct: "$53^\circ$ to the 6 N force" or "on a bearing of $053^\circ$".
4. Leaving out units. Correct: "10 N".
5. Picking the wrong angle in $R^2=P^2+Q^2+2PQ\cos\theta$: $\theta$ must be the angle between the forces at the point.
6. Dropping a sign for a force acting left or down.
7. Drawing the resultant as an extra force beside the forces it replaces.

## Self-check quiz

1. Forces of 9 N and 12 N act at right angles. Find the magnitude of the resultant.
2. A force of 50 N acts at $40^\circ$ to the horizontal. Find its horizontal component to 3 s.f.
3. Two forces of 7 N act at a point with an angle of $60^\circ$ between them. Find the magnitude of the resultant to 3 s.f.
4. Forces 10 N east and 6 N north act on a particle of mass 2 kg. Find the magnitude of its acceleration.
5. Find the angle between the resultant and the first 7 N force in question 3.
6. Explain why the resultant of a 60 N force and a 25 N force cannot be 20 N.
7. Three forces act on a particle in equilibrium. Two are 12 N east and 5 N north. Find the third force: magnitude and direction.
8. A 200 N force acts at $30^\circ$ above the positive x-axis and a 100 N force acts at $30^\circ$ below the negative x-axis. Find the y-component of the resultant.

```youtube
id: EoUf62UlUVw
title: Resolving Forces
channel: Maths Genie
```

## Self-check answers

1. $R=\sqrt{9^2+12^2}=\sqrt{225}=15$ N (M1, A1).
2. $50\cos40^\circ=50\times0.76604=38.3$ N (M1, A1).
3. $R_x=7+7\cos60^\circ=10.5$ N, $R_y=7\sin60^\circ=6.062$ N; $R=\sqrt{10.5^2+6.062^2}=\sqrt{147}=12.1$ N (M1, M1, A1).
4. $R=\sqrt{10^2+6^2}=\sqrt{136}=11.66$ N; $a=\frac{11.66}{2}=5.83\ \text{m/s}^2$ (M1, A1, A1).
5. $\tan\theta=\frac{6.062}{10.5}$ gives $\theta=30.0^\circ$; by symmetry it bisects the $60^\circ$ angle (A1).
6. The resultant of forces of 60 N and 25 N must lie between $60-25=35$ N (opposite) and $60+25=85$ N (same direction). Since $20<35$, it cannot equal 20 N (B1, B1).
7. Resultant of the two known forces: $R=\sqrt{12^2+5^2}=13$ N at $\tan^{-1}(5/12)=22.6^\circ$ north of east. The third force is equal and opposite: 13 N at $22.6^\circ$ south of west, that is on a bearing of $247^\circ$ (M1, A1, A1).
8. $R_y=200\sin30^\circ-100\sin30^\circ=100-50=50$ N upward (M1, A1; the second force points downward because it is below the negative x-axis).
