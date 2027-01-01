**Specification:** OCR A Level Mathematics A H240 — 3.03e Resolving forces for Newton's second law (Forces and Newton's laws).

## What you need to know

**Analogy:** pushing a wheelbarrow up a ramp: not all your push goes into speeding the barrow up the ramp. Part of the weight pulls it back down the slope, and part presses it into the ramp. You split the weight into those two parts before you can say how fast the barrow speeds up.

### Why resolve?

Newton's second law, $F_{\text{net}}=ma$, works along a straight line. On a slope, forces act along the slope, perpendicular to the slope, and at angles in between. **Resolving** splits every force into two perpendicular directions so you can apply $F=ma$ in each direction. Use axes that match the motion:

- **Along** the plane (parallel to the slope),
- **Perpendicular** to the plane.

### Resolving the weight on a slope

A body of mass $m$ on a plane inclined at angle $\theta$ to the horizontal has weight $mg$ acting vertically downwards. Relative to the slope:

| Component | Size | Direction |
|---|---|---|
| Along the slope | $mg\sin\theta$ | down the line of greatest slope |
| Perpendicular to the slope | $mg\cos\theta$ | into the slope |

Here $m$ is the mass in kg, $g=9.8\ \text{m/s}^2$ unless a question states another value, and $\theta$ is the angle of the slope to the horizontal. Notice that $\sin\theta$ gives the part along the slope: a steeper slope has a larger $\sin\theta$ and a larger pull down the slope.

On the smooth plane the normal reaction is $R=mg\cos\theta$ (the perpendicular components balance, as there is no acceleration off the surface).

### Resolving any slanted force

A force $F$ at angle $\alpha$ to the horizontal has components

$$F\cos\alpha \quad \text{horizontally}, \qquad F\sin\alpha \quad \text{vertically}.$$

If a rope pulls a block on horizontal ground at $\alpha$ above the horizontal, the block's driving force is $F\cos\alpha$, and the normal reaction is reduced: $R+F\sin\alpha=mg$.

### Method

1. Draw the force diagram, including the weight.
2. Mark the slope angle $\theta$ and the line of greatest slope (the steepest straight line down the plane, the line motion follows if the body moves).
3. Resolve along the slope.
4. Write $F_{\text{net}}=ma$ along the slope, with down-the-slope as positive if the body is accelerating down it, and up-the-slope as positive if accelerating up.
5. Separately resolve perpendicular to the slope to find $R$ or to check contact.
6. Keep signs consistent: forces in the chosen positive direction are positive.

### Motion up or down the line of greatest slope

- **Accelerating up the slope** (pulled or pushed up): $P-mg\sin\theta=ma$ for a smooth plane, where $P$ is the applied force up the slope.
- **Accelerating down the slope**: $mg\sin\theta-P=ma$.
- **No applied force along the slope**: $a=g\sin\theta$ when the plane is smooth, and the mass cancels.

### Comments on the model

- A smooth plane ignores friction; with friction the equation gains a term $\mu R$ opposing motion (covered in the friction notes).
- A particle model ignores the body's rotation and any resistance of the air.
- When a body is released from rest on a smooth slope, the acceleration is $g\sin\theta$, independent of the mass.

## Key terms

| Term | Meaning |
|---|---|
| Inclined plane | A flat surface slanting at angle $\theta$ to the horizontal. |
| Line of greatest slope | The steepest straight path down the plane; the direction of sliding. |
| Resolve | Split a force into perpendicular components. |
| Component | The part of a force along a chosen direction. |
| $mg\sin\theta$ | Component of weight down the slope. |
| $mg\cos\theta$ | Component of weight perpendicular to the slope. |
| Normal reaction $R$ | Contact force perpendicular to the surface. |
| Smooth | No friction. |
| $F=ma$ | Resultant force in a direction equals mass times acceleration in that direction. |
| Perpendicular direction | At $90^\circ$ to the slope; here $a=0$ for a body staying on the plane. |
| Applied force | A pull or push such as a rope's tension $P$. |
| Particle model | Treat the body as a point mass, ignoring rotation. |

## Worked examples

### Example 1: block pulled up a smooth slope

A block of mass $5\ \text{kg}$ on a smooth plane inclined at $30^\circ$ is pulled up the slope by a force of $50\ \text{N}$ parallel to the slope. Find its acceleration and the normal reaction. Use $g=9.8\ \text{m/s}^2$.

1. Along the slope, up positive: $50-5g\sin30^\circ=5a$ (M1, A1).
2. $5g\sin30^\circ=24.5\ \text{N}$ (M1).
3. $50-24.5=25.5=5a$, so $a=5.1\ \text{m/s}^2$ to 2 s.f. (A1).
4. Perpendicular to the slope: $R=5g\cos30^\circ=49\times 0.86603=42.4\ \text{N}$ (M1, A1).

### Example 2: block sliding down with a force up the slope

A block of mass $4\ \text{kg}$ slides down a smooth plane inclined at $25^\circ$. A string pulls it up the slope with a force of $8\ \text{N}$ parallel to the slope. Find its acceleration down the slope.

1. Down the slope positive: $4g\sin25^\circ-8=4a$ (M1, A1).
2. $4g\sin25^\circ=39.2\times 0.42262=16.57\ \text{N}$ (M1).
3. $16.57-8=8.57=4a$, so $a=2.14\ \text{m/s}^2$ to 3 s.f. (A1).

### Example 3: slanted rope on horizontal ground

A $10\ \text{kg}$ block on smooth horizontal ground is pulled by a rope at $30^\circ$ above the horizontal with tension $40\ \text{N}$. Find its acceleration and the normal reaction. Use $g=9.8\ \text{m/s}^2$.

1. Horizontal component of tension: $40\cos30^\circ$ (M1).
2. $40\cos30^\circ=34.641\ \text{N}$, so $34.641=10a$ and $a=3.46\ \text{m/s}^2$ to 3 s.f. (A1).
3. Vertically: $R+40\sin30^\circ=10g$ (M1).
4. $R=98-20=78\ \text{N}$ (A1).

### Example 4: projected up a smooth slope

A block of mass $2\ \text{kg}$ is projected up a smooth plane inclined at $20^\circ$ to the horizontal. Find its deceleration while it moves up the slope.

1. While moving up, no force pulls it up the slope; the only along-slope force is the weight component $2g\sin20^\circ$ down the slope (M1).
2. $2g\sin20^\circ=2\times 9.8\times 0.34202=6.704\ \text{N}$ (A1).
3. $ma=6.704$ with $m=2$, so $a=3.35\ \text{m/s}^2$ down the slope (M1, A1).
4. Check: $a=g\sin20^\circ$; the mass cancels, as expected.

## Exam technique and mark-scheme wording

- "Find the acceleration" on an incline: M1 for $F=ma$ along the slope with $mg\sin\theta$ correctly resolved; A1 for the value with $\text{m/s}^2$.
- Mark-scheme wording: "allow $ma=mg\sin\theta\pm P$"; "do not accept $mg\cos\theta$ along the plane".
- If a force is given perpendicular to the slope while the body moves along it, it changes $R$ but has no component along the slope: state that.
- For "find the normal reaction", resolve perpendicular to the plane and use $a=0$ in that direction: $R=mg\cos\theta$ plus any other perpendicular component.
- When the question says "smooth", do not include friction. When it says "rough", friction is included.
- Give the direction of the acceleration in words, for example "down the slope".
- AO3: "criticise the smooth model" or "comment on the assumption of a particle": name the missing force (friction), say the real acceleration is smaller, and note that rotation is ignored.

## Common examiner mistakes

1. Resolving with $mg\cos\theta$ along the slope instead of $mg\sin\theta$. Correct: the component down the slope is $mg\sin\theta$.
2. Using $R=mg$ on an incline. Correct: $R=mg\cos\theta$ on a smooth incline.
3. Forgetting to include the applied force's component along the slope when it is not parallel to the slope. Correct: resolve it as well.
4. Forgetting that a body projected up a slope decelerates because the weight component acts down the slope. Correct: $a=g\sin\theta$ down the slope (smooth plane).
5. Adding the whole weight $mg$ along the slope instead of its component. Correct: only $mg\sin\theta$ acts along the slope.
6. Using $F=ma$ perpendicular to the slope with $a\ne 0$ for a body that stays on the surface. Correct: the perpendicular acceleration is zero.
7. Omitting the unit or giving a negative acceleration without explaining its direction. Correct: state the size and the direction, for example "3.35 m/s² down the slope".

## Self-check quiz

1. State the two components of the weight of a particle of mass $m$ on a plane inclined at $\theta$ to the horizontal.
2. A $3\ \text{kg}$ block on a smooth plane inclined at $30^\circ$ is released from rest. Find its acceleration along the slope ($g=9.8\ \text{m/s}^2$).
3. A $2\ \text{kg}$ block on a smooth plane at $25^\circ$ is pulled up the slope by a tension of $20\ \text{N}$ parallel to the slope. Find its acceleration.
4. A $6\ \text{kg}$ block slides down a smooth plane at $15^\circ$ while a force of $5\ \text{N}$ acts up the slope. Find its acceleration down the slope.
5. A $5\ \text{kg}$ block on smooth horizontal ground is pulled by a rope at $40^\circ$ above the horizontal with tension $25\ \text{N}$. Find its acceleration.
6. For the block in Question 5, find the normal reaction ($g=9.8\ \text{m/s}^2$).
7. Explain why the acceleration of a body on a smooth slope does not depend on its mass.
8. A $4\ \text{kg}$ block on a smooth plane at $35^\circ$ is pulled up the slope by a force of $40\ \text{N}$ parallel to the slope. Find its acceleration and the normal reaction.

```youtube
id: Kx2sE1wpWnw
title: Newton's Law of Motion, F=ma on a smooth inclined plane : example 1 : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Along the slope: $mg\sin\theta$ down the slope; perpendicular to the slope: $mg\cos\theta$ into the slope (2 marks).
2. $3g\sin30^\circ=3a$ (M1): $a=g\sin30^\circ=4.9\ \text{m/s}^2$ (A1).
3. $20-2g\sin25^\circ=2a$ (M1): $20-8.285=2a$, $a=5.86\ \text{m/s}^2$ (A1, 3 s.f.).
4. $6g\sin15^\circ-5=6a$ (M1): $15.227-5=6a$, $a=1.70\ \text{m/s}^2$ (A1, 3 s.f.).
5. $25\cos40^\circ=5a$ (M1): $19.151=5a$, $a=3.83\ \text{m/s}^2$ (A1, 3 s.f.).
6. $R+25\sin40^\circ=5g$ (M1): $R=49-16.070=32.9\ \text{N}$ (A1, 3 s.f.).
7. Along the slope the only force is the component of weight $mg\sin\theta$ (1). $ma=mg\sin\theta$ gives $a=g\sin\theta$, and $m$ cancels (1).
8. Along the slope: $40-4g\sin35^\circ=4a$ (M1) gives $40-22.487=4a$, $a=4.38\ \text{m/s}^2$ (A1). Perpendicular: $R=4g\cos35^\circ=32.1\ \text{N}$ (M1, A1).
