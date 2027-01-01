**Specification:** OCR A Level Mathematics A H240 — 3.03i Normal reaction force (Forces and Newton's laws).

## What you need to know

**Analogy:** a book lying on a table pushes down on the table, so the table pushes back up on the book. The push from the table is the normal reaction. If you lift the book a little, the table stops pushing at once: no contact, no reaction.

### What the normal reaction is

When two solid surfaces touch, each pushes the other. The **normal reaction** (symbol $R$, or $N$) is the contact force from a surface on a body, acting **perpendicular to the surface at the point of contact**, pointing away from the surface. "Normal" means perpendicular: the normal to a surface is the line at $90^\circ$ to it.

Key properties:

1. It is a **push**, never a pull.
2. It acts **perpendicular** to the surface. On horizontal ground it is vertical. On a slope it is at $90^\circ$ to the slope, not vertical.
3. It is measured in **newtons (N)**.
4. Its size adjusts to whatever is needed to stop the body sinking into the surface, so it can be smaller or larger than the weight.
5. It can become **zero**. When $R=0$ the body has lost contact with the surface.
6. It is one force of a Newton's third law pair: the body pushes the surface with an equal force in the opposite direction.

The symbol $R$ may be negative only as a warning sign in algebra. In a real contact problem you must get $R\ge 0$; if your equation gives $R<0$, the body has left the surface and the model has broken down.

### Method: finding a normal reaction

1. Draw a large force diagram and mark every force on the body.
2. Choose a direction **perpendicular to the surface**. For horizontal ground this is vertical.
3. Resolve every force in that direction. A force at angle $\theta$ to the direction has component $F\cos\theta$.
4. Write $F=ma$ in that direction ($F$ is the resultant, $m$ the mass, $a$ the acceleration in that direction). A body that stays in contact with a fixed surface has $a=0$ perpendicular to the surface.
5. Solve for $R$, then check that $R\ge 0$.

The same method works for two touching bodies: the reaction between them is equal and opposite by Newton's third law.

### Standard results

| Situation | Normal reaction $R$ |
|---|---|
| Resting on horizontal ground, no other vertical force | $mg$ |
| Horizontal ground, string pulls at $\theta$ above the horizontal, tension $T$ | $mg-T\sin\theta$ |
| Horizontal ground, force $P$ pushes at $\theta$ below the horizontal | $mg+P\sin\theta$ |
| Smooth plane inclined at $\theta$ to the horizontal | $mg\cos\theta$ |
| Lift accelerating upwards at $a$ | $m(g+a)$ |
| Lift accelerating downwards at $a$ | $m(g-a)$ |
| Bead on a smooth rod | perpendicular to the rod, either side |

Here $m$ is the mass in kg, $g=9.8\ \text{m/s}^2$ unless a question says otherwise, and $\theta$ is in degrees. On an incline the weight is resolved into $mg\sin\theta$ along the slope and $mg\cos\theta$ perpendicular to it; $R$ balances the perpendicular part only.

### Losing contact

If an upward pull has vertical component $T\sin\theta\ge mg$, the equation $R+T\sin\theta=mg$ gives $R\le 0$. The body then leaves the ground, $R=0$, and the body accelerates upwards under the remaining resultant force. A lift whose cable breaks is a $R=0$ situation for everything inside.

### Bodies in contact with each other

For a block resting on a crate, the block pushes down on the crate and the crate pushes up on the block. Those two contact forces are equal in size and opposite in direction, but they act on **different** bodies, so they never cancel in a single equation. Each body gets its own force diagram.

## Key terms

| Term | Meaning |
|---|---|
| Force | A push or a pull on a body, in newtons (N); a vector. |
| Newton (N) | The SI unit of force; $1\ \text{N}=1\ \text{kg m/s}^2$. |
| Normal | Perpendicular to a surface, at $90^\circ$ to it. |
| Normal reaction $R$ | The contact force from a surface on a body, perpendicular to the surface and away from it. |
| Contact force | Any force between touching bodies; for a smooth surface it is the normal reaction only. |
| Weight | The gravitational force on a body, $W=mg$, acting vertically downwards. |
| Mass | The amount of matter in kg, unchanged by location. |
| Resolve | Split a force into perpendicular components, $F\cos\theta$ and $F\sin\theta$. |
| Resultant | The single force that has the same effect as all the forces together. |
| $F=ma$ | Newton's second law: resultant force = mass $\times$ acceleration, in the direction of the resultant. |
| Lift-off | Contact is lost, so $R=0$. |
| Newton's third law | If A pushes B, B pushes A with an equal force in the opposite direction. |

## Worked examples

### Example 1: box on a floor with a slanted pull

A box of mass 5 kg rests on horizontal ground. A string pulls it with tension $20\ \text{N}$ at $30^\circ$ above the horizontal. The box stays on the ground. Find the normal reaction. Use $g=9.8\ \text{m/s}^2$.

1. Take vertically upwards as positive. The box has no vertical acceleration, so resultant vertical force $=0$. (M1)
2. Vertical forces: $R$ up, $T\sin30^\circ$ up, $mg$ down. So $R+20\sin30^\circ=5\times 9.8$. (M1 for resolving $T$; A1 for the equation)
3. $R+10=49$, so $R=39\ \text{N}$. (A1)
4. Check: $39>0$, so the box is still in contact. (not needed for the mark, but good practice)

### Example 2: block on a smooth slope

A particle of mass 2 kg is in contact with a smooth plane inclined at $25^\circ$ to the horizontal. Find the normal reaction.

1. Perpendicular to the plane the acceleration is zero, so $R=mg\cos\theta$. (M1)
2. $R=2\times 9.8\times\cos25^\circ$ (M1 substituting)
3. $R=19.6\times 0.90631=17.8\ \text{N}$ to 3 s.f. (A1)

### Example 3: person in an accelerating lift

A person of mass 60 kg stands on the floor of a lift that accelerates upwards at $2.5\ \text{m/s}^2$. Find the normal reaction from the floor.

1. Vertically upwards: $R-60g=60\times 2.5$. (M1; A1 for signs and $ma$)
2. $R=588+150=738\ \text{N}$. (A1)
3. The reaction is larger than the weight $588\ \text{N}$, which is why a passenger feels heavier. (E1 for interpretation)

### Example 4: when does the box lift off?

A 3 kg box on horizontal ground is pulled by a string with tension $T$ at $60^\circ$ above the horizontal. Find the smallest $T$ for the box to leave the ground.

1. Vertical equilibrium while in contact: $R+T\sin60^\circ=3g$. (M1)
2. Lift-off happens at $R=0$, so $T\sin60^\circ=3\times 9.8=29.4$. (M1)
3. $T=\dfrac{29.4}{\sin60^\circ}=33.95\approx 34.0\ \text{N}$ to 3 s.f. (A1)

## Exam technique and mark-scheme wording

- "Draw a force diagram" or "show the forces on the body": every force must be labelled, with an arrow. A missing force or a wrong direction loses the diagram mark.
- Mark the normal reaction **perpendicular** to the surface. On a slope, a vertical upward arrow labelled $R$ scores nothing.
- "Find the normal reaction": usually M1 for resolving perpendicular to the surface and A1 for the value with units. The scheme often says "allow $R=mg\cos\theta$" and "accept $R=mg$ on a horizontal surface".
- When a string or a pushing force is at an angle, examiners look for the vertical component: $T\sin\theta$ or $P\sin\theta$. Leaving it out loses the method mark.
- Use $g=9.8$ unless told otherwise. Keep 3 significant figures, or more, and give the unit N.
- AO3 questions ask you to "explain why the normal reaction changes" or "deduce whether the body remains in contact": quote $R\ge 0$ and say what $R=0$ means.
- "Show that" questions give the answer: show each step of the algebra and finish with the printed value.

## Common examiner mistakes

1. Drawing $R$ vertically upwards on a slope. Correct: $R$ is perpendicular to the slope.
2. Writing $R=mg$ when another force has a vertical component. Correct: include $T\sin\theta$ or $P\sin\theta$ in the vertical equation.
3. Confusing mass and weight: a 5 kg box has weight $5g=49\ \text{N}$. Correct: use $W=mg$.
4. Using $R=mg\cos\theta$ on an incline when a string pulls the body up the slope at an angle to the slope. Correct: add that force's perpendicular component to the resolution.
5. Accepting a negative normal reaction. Correct: a negative answer means the body has left the surface.
6. Using $F=ma$ perpendicular to the surface with $a\ne 0$ for a body that stays in contact with the ground. Correct: $a=0$ in that direction.
7. Forgetting that the reaction from a floor is measured in newtons and rounding to 2 s.f. Correct: give 3 s.f. with unit N.

## Self-check quiz

1. State the direction in which the normal reaction from a surface acts.
2. A 4 kg block rests on horizontal ground. Find the normal reaction ($g=9.8\ \text{m/s}^2$).
3. A 3 kg box rests on horizontal ground with a string pulling upwards at $40^\circ$ above the horizontal with tension $15\ \text{N}$. Find the normal reaction.
4. A 5 kg particle is on a smooth plane inclined at $35^\circ$. Find the normal reaction.
5. A 70 kg person stands in a lift. The normal reaction is $630\ \text{N}$. Find the acceleration of the lift and state its direction ($g=9.8\ \text{m/s}^2$).
6. Explain why $R=0$ means that contact has been lost.
7. A 2 kg block on a table is pushed by force $10\ \text{N}$ at $30^\circ$ below the horizontal. Find the normal reaction.
8. A crate of mass 20 kg rests on a smooth slope of $20^\circ$ and is held by a rope parallel to the slope. State, with a reason, whether the normal reaction depends on the tension in the rope.

```youtube
id: iGjdumOxrj4
title: Static Forces (3 examples) | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Perpendicular to the surface at the point of contact, pointing away from the surface. (1 mark)
2. $R=mg=4\times 9.8=39.2\ \text{N}$. (M1, A1)
3. $R+15\sin40^\circ=3\times 9.8$ (M1); $R=29.4-9.642=19.8\ \text{N}$ (A1, 3 s.f.).
4. $R=5\times 9.8\times\cos35^\circ$ (M1) $=49\times 0.81915=40.1\ \text{N}$ (A1, 3 s.f.).
5. $R-mg=ma$ (M1): $630-686=70a$, so $a=-0.8\ \text{m/s}^2$ (A1). The lift accelerates downwards at $0.8\ \text{m/s}^2$, or accelerates upwards at $0.8\ \text{m/s}^2$ while slowing down. (A1)
6. The normal reaction is a push from the surface and needs contact (1). $R=0$ is the moment the bodies stop touching, so the body leaves the surface (1).
7. $R=mg+P\sin30^\circ$ (M1) $=19.6+5=24.6\ \text{N}$ (A1).
8. No (1). Perpendicular to the slope, $R=20g\cos20^\circ$; the rope is parallel to the slope, so it has no perpendicular component (1). $R=184\ \text{N}$ to 3 s.f. (allow 184 N).
