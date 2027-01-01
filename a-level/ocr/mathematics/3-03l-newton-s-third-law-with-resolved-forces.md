**Specification:** OCR A Level Mathematics A H240 — 3.03l Newton's third law with resolved forces (Forces and Newton's laws).

## What you need to know

**Analogy:** stand on a skateboard and push a wall. You push the wall forwards, and the wall pushes you backwards so you roll away. Neither push exists alone: every push comes with an equal push back, on the other object.

### Newton's third law

If body $A$ exerts a force on body $B$, then body $B$ exerts a force on body $A$ that is equal in size and opposite in direction.

A **third-law pair** of forces always has these five features:

1. Equal magnitude.
2. Opposite direction (along the same line).
3. The same type (both normal reactions, both tensions, both pulls of gravity, and so on).
4. Each force acts on a different body.
5. Both forces act at the same moment.

Pairs you meet in OCR problems:

| Force | Third-law partner |
|---|---|
| The floor pushes up on a block (normal reaction $R$). | The block pushes down on the floor with size $R$. |
| The rope pulls forward on a trailer (tension $T$). | The trailer pulls backward on the car with size $T$. |
| The Earth pulls a block down with its weight $mg$. | The block pulls the Earth up with a force of size $mg$. |

The weight of a block and the normal reaction on it are **not** a third-law pair. They both act on the same body, and they are not always equal (on a slope, for example, $R=mg\cos\theta$).

### Resolving forces and third-law pairs on a slope

A block of mass $m$ rests on a smooth plane inclined at $\theta$ to the horizontal. Resolve the forces perpendicular to the plane:

1. The normal reaction $R$ points out of the plane.
2. The weight component perpendicular to the plane is $mg\cos\theta$, pointing into the plane.
3. No acceleration is perpendicular to the plane, so $R=mg\cos\theta$.
4. By the third law, the block presses on the plane with a force of size $mg\cos\theta$, perpendicular to the plane and pointing into it.

On an incline the weight is **not** perpendicular to the plane. Its components are $mg\sin\theta$ along the plane (downwards along the slope) and $mg\cos\theta$ perpendicular to the plane. These components are not new third-law forces; they are parts of the same weight.

### Internal forces in a connected system

When a car tows a trailer, the coupling pulls the trailer forward with force $T$ and pulls the car backward with force $T$ (Newton's third law). These two forces are **internal** to the car-plus-trailer system: they are equal and opposite, so they cancel when you treat the whole system as one body.

Method: whole system first, then one part.

1. Treat the connected bodies as one system with total mass $M=m_1+m_2$.
2. Add only the **external** forces along the direction of motion: driving force, resistances, and the total weight component $Mg\sin\theta$ on an incline. Ignore the internal coupling force.
3. Write $F=Ma$ for the whole system and find the acceleration $a$.
4. Draw a diagram for one part only (for example the trailer).
5. Write $F=ma$ for that part, using the same $a$, and solve for the coupling force $T$.

For a car of mass $m_1$ towing a trailer of mass $m_2$ up an incline of angle $\theta$, with driving force $D$ and resistances $R_1$, $R_2$:

Whole system: $D-R_1-R_2-(m_1+m_2)g\sin\theta=(m_1+m_2)a$.

Trailer: $T-R_2-m_2 g\sin\theta=m_2 a$.

The car equation $D-R_1-T-m_1 g\sin\theta=m_1 a$ gives the same $T$. Use it as a check.

On a curved or sloping contact, forces are resolved in the same way: each contact force is perpendicular to the surface at the point of contact, and its third-law partner is equal and opposite, on the other body.

## Key terms

| Term | Meaning |
|---|---|
| Newton's third law | If $A$ exerts a force on $B$, then $B$ exerts an equal and opposite force on $A$. |
| Third-law pair | Two equal, opposite forces of the same type acting on two different bodies. |
| Internal force | A force between two parts of the same system; it cancels for the whole system. |
| External force | A force from outside the system that changes its motion. |
| Coupling | The connection (for example a tow bar) between a car and a trailer. |
| Driving force | The forward force from the engine on the vehicle. |
| Resistance | A force opposing motion, such as air resistance or braking. |
| Normal reaction $R$ | The contact force perpendicular to a surface. |
| Component | The part of a force along a chosen direction, for example $mg\sin\theta$ along a slope. |
| Resultant force | The vector sum of all forces acting on a body. |
| Whole-system method | Treating connected bodies as one body to find the common acceleration. |
| Smooth plane | A surface with no friction. |

## Worked examples

### Example 1: car and trailer on a level road

A car of mass 1200 kg tows a trailer of mass 300 kg on a level road. The driving force on the car is 6000 N. Resistances are 1000 N on the car and 500 N on the trailer. Find the acceleration and the tension in the coupling.

1. Whole system: the coupling forces are internal and cancel. External forces along the road: $6000$, $-1000$, $-500$. (M1)
2. $6000-1000-500=(1200+300)a$, so $4500=1500a$. (A1)
3. $a=3.0\ \text{m/s}^2$. (A1)
4. Trailer only: $T-500=300(3.0)$. (M1)
5. $T=500+900=1400\ \text{N}$. (A1)
6. Check with the car: $6000-1000-1400=3600=1200(3.0)$, correct.

### Example 2: car and trailer up an incline

A car of mass 1200 kg tows a trailer of mass 300 kg up a road inclined at 5° to the horizontal. The driving force is 6000 N. Resistances are 1000 N on the car and 500 N on the trailer. Find the acceleration and the tension in the coupling. Use $g=9.8\ \text{m/s}^2$.

1. Total weight component down the slope: $(1200+300)(9.8)\sin5^\circ=1500(9.8)(0.087156)=1281.2\ \text{N}$. (M1)
2. Whole system up the slope: $6000-1000-500-1281.2=1500a$. (M1)
3. $3218.8=1500a$, so $a=2.1459\approx2.15\ \text{m/s}^2$. (A1)
4. Trailer: $T-500-300(9.8)\sin5^\circ=300a$. (M1)
5. $T=500+256.2+300(2.1459)=1400.0\ \text{N}$, so $T=1400\ \text{N}$ (3 s.f.). (A1)

### Example 3: third-law pair on a slope

A block of mass 5 kg rests on a smooth plane inclined at 30° to the horizontal and is held by a string parallel to the plane. Find the normal reaction $R$, and describe its third-law pair.

1. Perpendicular to the plane: $R=mg\cos\theta$. (M1)
2. $R=5(9.8)\cos30^\circ=49(0.86603)=42.44\ \text{N}$. (A1)
3. $R=42.4\ \text{N}$ (3 s.f.), acting on the block perpendicular to the plane, out of the plane. (A1)
4. Third-law pair: the block pushes on the plane with a force of $42.4\ \text{N}$, perpendicular to the plane and pointing into the plane. (B1)

### Example 4: driving force for a whole system

A car of mass 1500 kg tows a trailer of mass 500 kg up a road inclined at 3° to the horizontal. The total resistance on the two vehicles is 600 N. The acceleration is $0.5\ \text{m/s}^2$. Find the driving force.

1. Whole system: total mass $2000$ kg. (M1)
2. Weight component down the slope: $2000(9.8)\sin3^\circ=19600(0.052336)=1025.8\ \text{N}$. (M1)
3. $D-600-1025.8=2000(0.5)$. (M1)
4. $D=1000+600+1025.8=2625.8\ \text{N}$. (A1)
5. $D=2625.8\ \text{N}$, so $D=2630\ \text{N}$ (3 s.f.). (A1)

## Exam technique and mark-scheme wording

- "State Newton's third law": say "equal and opposite force", "on the other body", "same type of force". "Every action has an equal and opposite reaction" alone is rarely enough on its own for the mark.
- "Explain why the tension in the coupling is the same in size on both vehicles": the coupling is a single connection between car and trailer; the force pair from the third law is equal and opposite (one on the trailer, one on the car). Mention the two different bodies.
- "Find the acceleration of the system": use the whole-system method. M1 for listing the external forces, A1 for $a$. Adding the internal coupling force is a common error and loses marks.
- "State one assumption in your model": light coupling, resistances constant, the vehicles are particles, the road is straight and at a constant angle.
- AO3 wording: "criticise the model" asks for a named assumption, the way it fails and the effect on the answer. Example: resistance is modelled as constant, but in reality air resistance increases with speed, so the real acceleration is less at higher speeds.
- Use $g=9.8\ \text{m/s}^2$, give answers to 3 s.f. with units, and keep the direction sign consistent.

## Common examiner mistakes

1. Saying the normal reaction and the weight are a third-law pair. Correct: they act on the same body; the pair to the weight is the pull of the block on the Earth.
2. Saying "equal and opposite" but forgetting "on two different bodies". Correct: third-law forces act on different bodies.
3. Including the coupling tension when writing $F=ma$ for the whole system. Correct: it is an internal force and cancels.
4. Using $R=mg$ on an incline. Correct: $R=mg\cos\theta$.
5. Writing the weight component along the slope as $mg\cos\theta$. Correct: the component down the slope is $mg\sin\theta$.
6. Forgetting the weight component of the trailer in its own equation on an incline. Correct: $T-R_2-m_2 g\sin\theta=m_2 a$.
7. Giving a directionless answer for a force pair. Correct: state the body each force acts on and the direction (for example "into the plane").
8. Using the mass of one vehicle as the whole-system mass. Correct: total mass $=(m_1+m_2)$.

## Self-check quiz

1. State Newton's third law in full.
2. A book lies at rest on a table. State the third-law partner of the weight of the book, and explain why the normal reaction is not that partner.
3. A car of mass 800 kg tows a trailer of mass 200 kg on a level road. The driving force is 4000 N. Resistances are 600 N on the car and 300 N on the trailer. Find the acceleration and the tension in the coupling.
4. The same car and trailer travel up a road inclined at 4° to the horizontal, with the same driving force and resistances as in Question 3. Find the new acceleration and the tension in the coupling.
5. A block of mass 3 kg rests on a smooth plane inclined at 40° to the horizontal. Find the normal reaction and describe its third-law pair.
6. Explain why the coupling force between a car and trailer is left out when applying $F=ma$ to the whole system.
7. A car of mass 1000 kg tows a trailer of mass 500 kg on a level road. The resistance on the car is 400 N and on the trailer 200 N. The acceleration is $0.8\ \text{m/s}^2$. Find the driving force and the coupling tension.
8. Explain why the normal reaction and the weight of a block on a slope are not a third-law pair, even when the block is at rest.

```youtube
id: 76knotBH7Oo
title: Force diagrams - Newton's 3rd Law | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. If body $A$ exerts a force on body $B$, then body $B$ exerts a force on body $A$ of equal size, in the opposite direction, along the same line, at the same time. (2 marks)
2. The third-law partner of the weight is the gravitational pull of the book on the Earth, equal in size and directed upwards at the Earth's centre (2). The normal reaction acts on the book, not on the Earth, so it is not the partner of the weight; it equals the weight only because the book is in equilibrium on a horizontal table (1).
3. Whole system: $4000-600-300=1000a$ (M1), so $a=3.1\ \text{m/s}^2$ (A1). Trailer: $T-300=200(3.1)$ (M1), so $T=920\ \text{N}$ (A1).
4. Weight component: $1000(9.8)\sin4^\circ=683.6\ \text{N}$ (M1). $4000-900-683.6=1000a$, so $a=2.42\ \text{m/s}^2$ (A1). Trailer: $T=300+200(9.8)\sin4^\circ+200(2.4164)=920.0\ \text{N}$, so $T=920\ \text{N}$ (A1).
5. $R=3(9.8)\cos40^\circ=22.5\ \text{N}$ (A1), acting on the block perpendicular to the plane (B1). Partner: the block pushes on the plane with $22.5\ \text{N}$ perpendicular to the plane, into the plane (B1).
6. The coupling pulls the trailer forward with $T$ and pulls the car backward with $T$ (third law). For the whole car-plus-trailer system these two forces are equal and opposite and are internal, so they cancel and do not appear in the resultant (2).
7. Whole system: $D-400-200=1500(0.8)=1200$ (M1), so $D=1800\ \text{N}$ (A1). Trailer: $T-200=500(0.8)=400$, so $T=600\ \text{N}$ (A1).
8. The normal reaction and the weight both act on the block, so they are not a pair on two different bodies (1). They are also in different directions: $R$ is perpendicular to the plane and the weight is vertical; they are only equal in size when $\theta=0$ (1). The third-law partner of $R$ is the push of the block on the plane; the partner of the weight is the pull of the block on the Earth (1).
