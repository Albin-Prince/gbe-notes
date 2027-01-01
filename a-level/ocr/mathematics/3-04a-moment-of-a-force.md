**Specification:** OCR A Level Mathematics A H240 — 3.04a Moment of a force (Moments).

## What you need to know

A **force** is a push or a pull, measured in newtons (N). When a force acts on a body that can turn about a point, it has a turning effect. This turning effect is called the **moment** of the force. The point the body turns about is called the **pivot**. A moment depends on two things: how big the force is, and how far from the pivot it acts.

**Analogy:** a moment is like the effort needed to open a stiff door. Push hard near the hinge (small distance) and the door barely moves. Push with the same force at the handle (large distance) and it swings open easily.

### 1. The moment of a force

The moment of a force about a point is:

$$M = F \times d$$

- $M$ is the moment, measured in newton metres ($\text{N m}$).
- $F$ is the magnitude of the force in newtons (N).
- $d$ is the **perpendicular distance** in metres (m) from the pivot to the **line of action** of the force.

The line of action is the straight line through the force in its direction. The perpendicular distance is the shortest distance from the pivot to that line, so the two lines meet at $90^\circ$.

**Units.** A moment is a force times a distance, so its unit is $\text{N} \times \text{m} = \text{N m}$. It is not the same as a joule: work and energy use N m too, but a moment is a turning effect, not energy. A force of 1 N at 1 m from the pivot gives a moment of $1\,\text{N m}$.

**Rearrangements.**

$$F = \frac{M}{d}, \qquad d = \frac{M}{F}$$

Use $d = \frac{M}{F}$ when you know the moment and need the distance; use $F = \frac{M}{d}$ when you need the force that produces a given moment.

**Direction.** A moment turns the body either **clockwise** or **anticlockwise** about the pivot. Choose one direction as positive and give every moment a sign, for example anticlockwise positive:

$$\text{resultant moment} = \sum (\text{anticlockwise moments}) - \sum (\text{clockwise moments})$$

A resultant of zero means the turning effects balance.

### 2. When the force is not perpendicular to the rod

If a force of magnitude $F$ acts at an angle $\theta$ to a rod of length $L$ at the end of the rod, its moment about the other end is found in two equivalent ways.

1. **Use the perpendicular component of the force:**
$$M = (F \sin\theta) \times L$$
2. **Use the perpendicular distance to the line of action:**
$$M = F \times (L \sin\theta)$$

Both give $M = F L \sin\theta$. The component $F \cos\theta$ along the rod has line of action through the pivot, so its perpendicular distance is zero and it gives no moment. Check the angle: if the force is perpendicular already, $\theta = 90^\circ$ and $\sin 90^\circ = 1$, so $M = FL$ as before.

### 3. The moment of the weight of a rod

A **rod** modelled as **uniform** has the same mass per unit length everywhere, so its weight acts at its **midpoint** (its centre of mass). A uniform rod of length $3\,\text{m}$ and weight $W\,\text{N}$, pivoted at one end, has its weight acting $1.5\,\text{m}$ from the pivot, so its moment is $1.5W\,\text{N m}$.

A **non-uniform** rod has its weight acting at an unknown point. Chapter 3.04c uses moments to find where that point is. A **rectangular lamina** modelled as uniform has its weight acting at the centre of the rectangle, where the two diagonals cross.

### 4. Converting units before you calculate

All distances must be in metres. Convert first:

- $1\,\text{m} = 100\,\text{cm}$, so $25\,\text{cm} = 0.25\,\text{m}$.
- A moment of $250\,\text{N cm} = 250 \times 0.01\,\text{N m} = 2.5\,\text{N m}$.
- A moment of $45\,\text{N m} = 45 \div 0.01 = 4500\,\text{N cm}$.

### 5. Method for a moment calculation

1. Sketch the rod or body and mark the pivot.
2. Mark each force and draw its line of action.
3. Measure the perpendicular distance from the pivot to that line.
4. Compute $M = Fd$ for each force and write C (clockwise) or AC (anticlockwise).
5. Add the moments with signs to get the resultant moment, in N m.

## Key terms

| Term | Meaning |
| --- | --- |
| Force | A push or a pull, measured in newtons (N) |
| Moment | The turning effect of a force about a point, $M = Fd$, in N m |
| Pivot | The point that a body turns about |
| Line of action | The straight line through a force in the direction the force acts |
| Perpendicular distance | The shortest distance from the pivot to the line of action |
| Newton metre | The unit of a moment, $\text{N m}$ |
| Clockwise moment | A moment that turns the body clockwise |
| Anticlockwise moment | A moment that turns the body anticlockwise |
| Resultant moment | The net turning effect after adding moments with signs |
| Uniform rod | A rod with constant mass per unit length, weight at its midpoint |
| Centre of mass | The single point where the whole weight of a body can be taken to act |
| Rigid body | A body that does not bend or change shape under the forces on it |

## Worked examples

### Example 1: a simple moment (2 marks)

A force of $12\,\text{N}$ acts perpendicularly to a spanner at a distance of $0.5\,\text{m}$ from a nut. Find the moment of the force about the nut.

1. $M = F \times d$. (M1)
2. $M = 12 \times 0.5 = 6\,\text{N m}$. (A1)

### Example 2: a force at an angle (3 marks)

A rod $PQ$ has length $2\,\text{m}$. A force of $20\,\text{N}$ acts at $Q$ at $30^\circ$ to the rod. Find the moment of this force about $P$.

1. Perpendicular distance from $P$ to the line of action: $d = 2 \sin 30^\circ = 2 \times 0.5 = 1\,\text{m}$. (M1)
2. $M = F d = 20 \times 1 = 20\,\text{N m}$. (M1)
3. The force tends to turn the rod one way about $P$, with magnitude $20\,\text{N m}$. (A1)
(Equivalently, the component $20\sin 30^\circ = 10\,\text{N}$ acts perpendicularly at $2\,\text{m}$: $10 \times 2 = 20\,\text{N m}$.)

### Example 3: finding a distance (2 marks)

The moment of a $15\,\text{N}$ force about a point $P$ is $45\,\text{N m}$. Find the perpendicular distance from $P$ to the line of action of the force.

1. $d = \frac{M}{F} = \frac{45}{15}$. (M1)
2. $d = 3\,\text{m}$. (A1)

### Example 4: resultant moment of two forces (3 marks)

Two forces act on a beam that can turn about $O$. A force of $8\,\text{N}$ acts at $0.4\,\text{m}$ from $O$ and turns the beam clockwise. A force of $6\,\text{N}$ acts at $0.5\,\text{m}$ from $O$ and turns it anticlockwise. Find the resultant moment about $O$.

1. Clockwise: $8 \times 0.4 = 3.2\,\text{N m}$. Anticlockwise: $6 \times 0.5 = 3.0\,\text{N m}$. (M1)
2. Resultant $= 3.2 - 3.0 = 0.2\,\text{N m}$. (M1)
3. The resultant moment is $0.2\,\text{N m}$ clockwise. (A1)

## Exam technique and mark-scheme wording

- "Taking moments about $P$" means the pivot is $P$. Choose the point that removes the unknown force you do not want, because a force acting through the point has zero moment about it.
- Method marks (M1) are for writing $M = Fd$ with the perpendicular distance substituted; accuracy marks (A1) are for the value with the unit $\text{N m}$.
- With a force at an angle, examiners look for either $F\sin\theta \times L$ or $F \times L\sin\theta$. "Show that" questions on an angle need the $\sin$ clearly visible; $F\cos\theta$ scores 0.
- "State the moment of the weight about $A$": you must use the distance from $A$ to the midpoint for a uniform rod, for example $W \times 0.8$ for a $1.6\,\text{m}$ rod.
- Give the direction ("clockwise" or "anticlockwise") when the question asks for a turning effect; the mark scheme often accepts a sign with a stated convention.
- If lengths are given in cm, convert to m before calculating the moment in N m; an answer in N cm is accepted only if the question asks for it or works in cm throughout.
- AO2 questions in context (a spanner, a door, a crane arm) expect the calculation to be followed by a sentence saying what the moment means: "the force tends to turn the arm clockwise about the pivot".

## Common examiner mistakes

1. Using the length of a sloping rod instead of the perpendicular distance. Correct: $d = L\sin\theta$ when the force acts at the far end at angle $\theta$ to the rod.
2. Using the component $F\cos\theta$ along the rod. Correct: the perpendicular component is $F\sin\theta$.
3. Mixing centimetres and metres in one calculation. Correct: convert every length to metres first, so the answer is in N m.
4. Forgetting the weight of a uniform rod, or putting it at one end. Correct: weight acts at the midpoint.
5. Adding moments in the same direction as if they opposed each other. Correct: give clockwise and anticlockwise moments opposite signs.
6. Omitting units or writing N/m or J. Correct: the unit of a moment is N m.
7. Rounding before the final answer, for example using $\sin 30^\circ \approx 0.5$ only if exact. Correct: keep exact values until the final line.
8. Saying a force has "no turning effect" when it acts perpendicularly. Correct: it has the maximum moment $FL$; a force has zero moment only when its line of action passes through the pivot.

## Self-check quiz

1. State the formula for the moment of a force about a point and give the unit.
2. A force of $25\,\text{N}$ acts perpendicularly at $0.8\,\text{m}$ from a pivot. Find the moment about the pivot.
3. A force of $40\,\text{N}$ acts at the end of a $1.5\,\text{m}$ rod at $60^\circ$ to the rod. Find the moment about the other end.
4. The moment of a force about $P$ is $36\,\text{N m}$ and the perpendicular distance is $0.9\,\text{m}$. Find the force.
5. Convert $320\,\text{N cm}$ to N m.
6. A uniform beam of length $2.4\,\text{m}$ is pivoted at one end. A force of $50\,\text{N}$ acts perpendicularly at the other end and tends to turn the beam anticlockwise. Find the moment of the weight of the beam about the pivot.
7. Explain why a force whose line of action passes through the pivot has zero moment.
8. A $10\,\text{N}$ force at $0.6\,\text{m}$ clockwise and a $15\,\text{N}$ force at $0.3\,\text{m}$ anticlockwise act about $O$. Find the resultant moment about $O$.

```youtube
id: izbxpjNg7Q8
title: Moment of a Force
channel: ExamSolutions
```

## Self-check answers

1. $M = Fd$, where $d$ is the perpendicular distance from the pivot to the line of action; unit N m. (2 marks)
2. $M = 25 \times 0.8 = 20\,\text{N m}$. (1 mark)
3. $d = 1.5\sin 60^\circ = 1.5 \times \frac{\sqrt3}{2} \approx 1.299\,\text{m}$; $M = 40 \times 1.299 \approx 52.0\,\text{N m}$ (or $M = 40 \times 1.5 \times \frac{\sqrt3}{2} = 30\sqrt3\,\text{N m}$). (2 marks)
4. $F = \frac{M}{d} = \frac{36}{0.9} = 40\,\text{N}$. (1 mark)
5. $320 \times 0.01 = 3.2\,\text{N m}$. (1 mark)
6. Weight acts at the midpoint, $1.2\,\text{m}$ from the pivot, so its moment is $W \times 1.2 = 1.2W\,\text{N m}$; the anticlockwise moment of the applied force is $50 \times 2.4 = 120\,\text{N m}$. (2 marks)
7. The perpendicular distance from the pivot to a line through the pivot is zero, so $M = F \times 0 = 0$. (1 mark)
8. Clockwise $10 \times 0.6 = 6\,\text{N m}$; anticlockwise $15 \times 0.3 = 4.5\,\text{N m}$; resultant $6 - 4.5 = 1.5\,\text{N m}$ clockwise. (2 marks)
