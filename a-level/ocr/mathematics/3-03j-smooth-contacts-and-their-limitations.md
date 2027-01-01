**Specification:** OCR A Level Mathematics A H240 — 3.03j Smooth contacts and their limitations (Forces and Newton's laws).

## What you need to know

**Analogy:** a smooth contact is like a polished ice slide. The slide pushes you up and out, but it never drags along your path. A real slide is never perfectly icy, so a real block slides a little slower than the model predicts.

### What "smooth" means in mechanics

A **smooth** surface has **no friction**. At a smooth contact the only contact force is the normal reaction $R$, acting perpendicular to the surface. There is no force along the surface.

Smooth is a model assumption, not a description of a real object. It lets you ignore friction so that the calculation is about the other forces only.

Related standard assumptions in OCR mechanics:

| Assumption | Meaning |
|---|---|
| Smooth | No friction at a contact. Only the normal reaction acts. |
| Rough | Friction acts along the surface, with $F\le\mu R$. |
| Light | The object has no mass, so it does not add a force. |
| Inextensible | The string or rod keeps a fixed length, so connected particles share the same acceleration. |
| Smooth pulley | The pulley has no friction on its axle, so the tension is the same on both sides. |
| Particle | The body's mass is treated as a point, so no rotation. |
| Uniform body | Its mass acts at its centre of mass. |

### Method: solving a smooth-contact problem

1. Draw the body as a particle with all forces labelled.
2. Resolve parallel and perpendicular to the contact surface, or horizontally and vertically if the surface is horizontal.
3. Perpendicular to the surface, $R$ balances the perpendicular components and $a=0$ (the body stays on the surface).
4. Along the surface there is only gravity's component $mg\sin\theta$, tension or an applied force. Write $F=ma$ along the surface.
5. Solve for the unknown force or acceleration, then check that $R\ge 0$.

For a body on a smooth plane inclined at $\theta$:

$$R=mg\cos\theta$$

$$ma=mg\sin\theta-T\ \text{(motion up the plane)}$$

or $ma=T-mg\sin\theta$ (motion down the plane), with $T$ the tension parallel to the slope. With no other force along the slope, $a=g\sin\theta$, which is smaller than $g$.

### Comparing smooth and rough: a quick calculation

A 5 kg block on a plane at $20^\circ$ is pulled up the slope by $40\ \text{N}$ parallel to the slope, with $g=9.8\ \text{m/s}^2$.

| Model | Working | Acceleration |
|---|---|---|
| Smooth ($\mu=0$) | $a=\dfrac{40-5g\sin20^\circ}{5}=\dfrac{40-16.76}{5}$ | $4.65\ \text{m/s}^2$ |
| Rough ($\mu=0.3$) | $R=5g\cos20^\circ=46.04$, $F=0.3R=13.81$, $a=\dfrac{40-16.76-13.81}{5}$ | $1.89\ \text{m/s}^2$ |

The smooth model overestimates the acceleration because it ignores friction, which opposes the motion.

### Limitations of the smooth model

1. Real surfaces always have some friction, so a real block accelerates less than the smooth prediction and may not move at all.
2. Energy is lost to heat through friction; the smooth model conserves mechanical energy.
3. A real pulley has mass and axle friction. A smooth, light pulley is an idealisation: the tension is the same on both sides only in the model.
4. Real strings stretch slightly and have some mass, so acceleration is not exactly shared.
5. Real bodies are not particles: a block can topple or rotate, which a particle model cannot show.
6. The model is still useful: when friction is small compared with other forces, it gives a good estimate and shows which forces matter.

## Key terms

| Term | Meaning |
|---|---|
| Smooth | A contact with no friction; only the normal reaction acts. |
| Rough | A contact with friction, with $F\le\mu R$. |
| Normal reaction $R$ | Contact force perpendicular to the surface. |
| Friction $F$ | Force along a rough surface opposing motion or the tendency to move. |
| Inclined plane | A flat surface slanting at angle $\theta$ to the horizontal. |
| Assumption | A simplification taken to make a model solvable. |
| Model | A simplified picture of a real situation used to make predictions. |
| Light inextensible string | A string with no mass that cannot stretch. |
| Smooth pulley | A pulley with no friction and no mass; tension is the same on both sides. |
| Particle | A model in which the whole mass is at one point. |
| Limitation | A way in which the model differs from the real world. |
| Evaluate | Judge how good a model is and name its limits (AO3). |

## Worked examples

### Example 1: block pulled up a smooth slope

A 5 kg block on a smooth plane inclined at $20^\circ$ is pulled up the slope by a string parallel to the plane with tension $40\ \text{N}$. Find its acceleration.

1. Along the slope, up the plane: $40-5g\sin20^\circ=5a$. (M1, A1)
2. $40-16.757=5a$, so $23.243=5a$. (A1)
3. $a=4.65\ \text{m/s}^2$ to 3 s.f. (A1)
4. $R=5g\cos20^\circ=46.0\ \text{N}>0$, so the block stays in contact. (Look for this check in AO3 parts.)

### Example 2: bead on a smooth rod

A bead of mass $0.5\ \text{kg}$ slides on a smooth rod inclined at $40^\circ$ to the horizontal. Find its acceleration along the rod.

1. Smooth contact: no friction along the rod. (M1)
2. Along the rod: $ma=mg\sin40^\circ$. (M1)
3. $a=g\sin40^\circ=9.8\times 0.64279=6.30\ \text{m/s}^2$ to 3 s.f. (A1) The mass cancels.

### Example 3: smooth pulley and a smooth table

Particles of mass 3 kg and 2 kg are connected by a light inextensible string. The 3 kg particle hangs freely; the 2 kg particle rests on a smooth horizontal table, with the string horizontal over a smooth pulley at the table edge. Find the acceleration and the tension.

1. Common acceleration $a$: the 3 kg particle falls and the 2 kg particle slides towards the pulley. Same tension $T$ (smooth pulley, light string). (M1)
2. 3 kg: $3g-T=3a$. 2 kg: $T=2a$. (M1 for both equations)
3. Adding: $3g=5a$, so $a=\dfrac{29.4}{5}=5.88\ \text{m/s}^2$. (A1)
4. $T=2\times 5.88=11.76\approx 11.8\ \text{N}$. (A1)

### Example 4: evaluate the smooth model

A student models the 2 kg block in Example 3 as on a smooth table. The real block has friction. Explain the effect on the acceleration of the 3 kg particle.

1. Real friction acts on the 2 kg block, along the table, away from the pulley. (B1)
2. The equation for the 2 kg block becomes $T-f=2a$, so the driving force $3g$ is shared with friction. (M1)
3. So the acceleration $a=\dfrac{3g-f}{5}$ is smaller than $5.88\ \text{m/s}^2$, and the tension $T=2a+f$ may be larger or smaller. (A1)
4. If friction is large enough that $f\ge 3g$, the system does not start moving at all. (B1)

## Exam technique and mark-scheme wording

- "Smooth" in the question is an instruction: do not put friction in your diagram or equations. Adding friction loses the accuracy mark.
- "Draw a force diagram for the particle": show $R$ perpendicular to the surface, $mg$ vertically down, and any tension or applied force. No friction arrow on a smooth surface.
- "Find the acceleration": M1 for $ma=F$ along the surface, A1 for the correct acceleration with units $\text{m/s}^2$.
- AO3 wording: "criticise the model", "state one limitation of the smooth model", "explain the effect of friction". Answer with a named assumption, the way it fails, and the direction of the effect (for example: friction has been ignored, so the real acceleration is lower).
- "Explain why the tension is the same on both sides of the pulley": the pulley is smooth (and light), so there is no friction on the axle to change the tension.
- Keep $g=9.8\ \text{m/s}^2$, give answers to 3 s.f. and include the unit.

## Common examiner mistakes

1. Adding a friction arrow on a surface labelled smooth. Correct: smooth means friction is zero.
2. Using $R=mg$ on a slope instead of $R=mg\cos\theta$. Correct: resolve weight perpendicular to the slope.
3. Saying "the acceleration is $g$" for a block on a smooth incline. Correct: $a=g\sin\theta$, the component along the slope.
4. Forgetting that the 2 kg block on the smooth horizontal table has no horizontal force other than the tension. Correct: $T=ma$.
5. Writing "the model is wrong because friction exists" without saying what effect it has. Correct: say which force is missing and that the real acceleration is smaller.
6. Confusing "light" and "smooth": light means no mass; smooth means no friction.
7. Treating a smooth pulley as one that makes the tension different. Correct: a smooth pulley keeps the tension equal on both sides.

## Self-check quiz

1. State what "smooth" means for a contact between two bodies.
2. A 4 kg block slides down a smooth slope inclined at $30^\circ$. Find its acceleration along the slope.
3. A 2 kg block on a smooth slope at $25^\circ$ is held at rest by a string parallel to the slope. Find the tension.
4. A 3 kg block is pulled up a smooth slope at $15^\circ$ by a force $20\ \text{N}$ parallel to the slope. Find its acceleration.
5. Particles of masses 4 kg and 1 kg are connected by a light string over a smooth pulley, with the 1 kg particle on a smooth horizontal table. Find the acceleration of the system.
6. The 1 kg particle in Question 5 is on a rough table instead, and the acceleration is measured as $1.2\ \text{m/s}^2$. Find the friction force on it.
7. Give two limitations of the smooth-contact model.
8. A 6 kg block is on a smooth plane at $40^\circ$ and is pulled up the slope by $50\ \text{N}$ parallel to the slope. Find its acceleration and the normal reaction.

```youtube
id: TpSdi6WwJbg
title: Connected Particles - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. No friction acts at the contact, so the only contact force is the normal reaction, perpendicular to the surface. (1 mark)
2. $a=g\sin30^\circ$ (M1) $=9.8\times 0.5=4.9\ \text{m/s}^2$ (A1).
3. $T=mg\sin25^\circ$ (M1) $=2\times 9.8\times 0.42262=8.28\ \text{N}$ (A1, 3 s.f.).
4. $20-3g\sin15^\circ=3a$ (M1): $20-7.610=3a$, $a=4.13\ \text{m/s}^2$ (A1, 3 s.f.).
5. $4g=(4+1)a$ (M1), so $a=\dfrac{39.2}{5}=7.84\ \text{m/s}^2$ (A1).
6. $4g-T=4a$ and $T-f=a$ (M1): $39.2-f=5\times 1.2=6$, so $f=39.2-6=33.2\ \text{N}$ (A1). Check: $f\le\mu R$ must hold; the table is rough.
7. Any two of: real surfaces have friction, so the real acceleration is lower (1); pulleys have mass and axle friction, so tensions are not exactly equal (1); strings stretch and have mass (1); real bodies can rotate or topple, not particles (1).
8. Along the slope: $50-6g\sin40^\circ=6a$ (M1) gives $50-37.806=6a$, $a=2.03\ \text{m/s}^2$ (A1). Perpendicular: $R=6g\cos40^\circ=45.0\ \text{N}$ (M1, A1).
