**Specification:** OCR A Level Mathematics A H240 — 3.04c Moments in static contexts (Moments).

## What you need to know

This note uses moments to find unknown forces or reactions in real static situations: horizontal beams on supports, non-uniform rods, ladders against walls and rectangular laminas. Every problem uses the same tools from 3.04a and 3.04b: $M = Fd$ with the perpendicular distance, and the equilibrium conditions $\sum F = 0$ and $\sum M = 0$. The new skill is setting up the model correctly: drawing the diagram, locating the weight, choosing the moment point and answering in context.

**Analogy:** think of the moments about a support as the score in a tug of war. Every force on one side of the support adds to one team, every force on the other side adds to the other team, and the beam stays still only while the two scores are equal. Tipping happens when one support's score becomes zero.

### 1. Standard models and where the weight acts

| Situation | Model | Where the weight acts |
| --- | --- | --- |
| Uniform rod or beam | Constant mass per unit length | At the midpoint |
| Non-uniform rod | Unknown mass distribution | At an unknown point; find it with moments |
| Light rod | Negligible weight | No weight term |
| Uniform rectangular lamina | Constant mass per unit area | At the centre of the rectangle (where the diagonals cross) |
| Ladder against a smooth wall | Uniform rod; wall smooth; ground rough | At the midpoint of the ladder |
| Particle on a rough plane | Size ignored | At the particle |

State the assumptions you use. "The beam is uniform, so its weight acts at the midpoint" earns a mark when a weight position is needed.

### 2. Horizontal beams on supports

Step-by-step method:

1. Draw the beam horizontally. Mark the supports $A$ and $B$, the reactions $R_A$, $R_B$ upwards at the supports, the loads, and the weight.
2. Place the weight of a uniform beam at its midpoint.
3. Take moments about one support, usually the one that eliminates the reaction you are not finding.
4. Solve for the other reaction (in N).
5. Resolve vertically: $\sum \text{reactions} = \sum \text{downward forces}$.
6. Check by taking moments about the other support. Check that no reaction is negative; a negative reaction at a simple support means the beam would lift.

### 3. Non-uniform rods and finding the centre of mass

For a non-uniform rod the weight $W$ acts at an unknown distance $x$ from one end. Two pieces of information give $W$ and $x$:

1. Resolve vertically: $W = R_A + R_B$.
2. Take moments about $A$: $W x = R_B L$, where $L$ is the distance between the supports.

If the supports are at the ends, $L$ is the length of the rod. Then $x = \frac{R_B L}{W}$.

### 4. Ladders against a wall

A uniform ladder of length $L$ and weight $W$ rests against a smooth vertical wall at the top and on rough horizontal ground at the foot. The foot is $a$ metres from the wall. The wall is smooth, so the wall reaction $N_w$ acts horizontally, perpendicular to the wall. The ground gives two forces: a normal reaction $R$ upwards and friction $F$ horizontally towards the wall.

1. Let $\theta$ be the angle between the ladder and the ground. Then $\cos\theta = \frac{a}{L}$ and $\sin\theta = \frac{\sqrt{L^2 - a^2}}{L}$.
2. Take moments about the foot of the ladder, eliminating $R$ and $F$. The weight acts at the midpoint, at horizontal distance $\frac{L}{2}\cos\theta = \frac{a}{2}$ from the foot.
3. The moment of the wall reaction is $N_w \times L\sin\theta = N_w \sqrt{L^2 - a^2}$.
4. If the ladder is in limiting equilibrium, the friction is $F = \mu R$. Otherwise use equilibrium only: resolve horizontally ($F = N_w$) and vertically ($R = W$).

### 5. Tipping and lifting

A beam on two supports tips (lifts off one support) when the reaction at that support falls to zero. To find the load that causes tipping, set the reaction at the support that lifts to zero and take moments about the other support.

### 6. Answering "criticise the model" questions

Mention what the model ignores: the beam may bend, the supports are not points, the wall may have friction, the ladder may not be uniform, the load may not be a point load. Say which way each assumption affects the answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Beam | A rigid rod that rests on supports |
| Support | A point that exerts a normal reaction on the body |
| Reaction | The upward force from a support, perpendicular to the contact |
| Non-uniform rod | A rod whose centre of mass is not at the midpoint |
| Centre of mass | The point at which the whole weight acts |
| Lamina | A flat sheet, modelled as having no thickness |
| Limiting equilibrium | The body is just about to move, so friction takes its maximum value $\mu R$ |
| Smooth wall | A wall with no friction, so only a horizontal normal reaction acts |
| Uniform | Constant mass per unit length, weight at the midpoint |
| Tipping | The reaction at one support becomes zero and the body rotates about the other |
| Point load | A force applied at a single point on the beam |
| Resolving | Splitting a force into perpendicular components |

## Worked examples

### Example 1: horizontal beam with a load (3 marks)

A uniform beam $AB$ of length $4\,\text{m}$ and weight $200\,\text{N}$ rests on supports at $A$ and $B$. A load of $300\,\text{N}$ is placed $3\,\text{m}$ from $A$. Find the reactions.

1. Moments about $A$: $R_B \times 4 = 200 \times 2 + 300 \times 3 = 400 + 900 = 1300$. (M1)
2. $R_B = 325\,\text{N}$. (A1)
3. Resolve vertically: $R_A = 200 + 300 - 325 = 175\,\text{N}$. (A1)

### Example 2: non-uniform rod (3 marks)

A non-uniform rod $AB$ of length $2.5\,\text{m}$ rests horizontally on supports at $A$ and $B$. The reactions are $R_A = 120\,\text{N}$ and $R_B = 80\,\text{N}$. Find the distance of the centre of mass from $A$.

1. $W = 120 + 80 = 200\,\text{N}$. (B1)
2. Moments about $A$: $200 x = R_B \times 2.5 = 80 \times 2.5 = 200$. (M1)
3. $x = 1\,\text{m}$ from $A$. (A1)

### Example 3: ladder against a smooth wall (4 marks)

A uniform ladder of length $5\,\text{m}$ and weight $150\,\text{N}$ rests against a smooth vertical wall with its foot on rough horizontal ground $3\,\text{m}$ from the wall. Find the normal reaction at the wall and the friction at the ground.

1. The height reached up the wall is $\sqrt{5^2 - 3^2} = 4\,\text{m}$. (B1)
2. Take moments about the foot. The weight acts at the midpoint, horizontally $\frac{3}{2} = 1.5\,\text{m}$ from the foot: $150 \times 1.5 = 225\,\text{N m}$ clockwise. The wall reaction $N_w$ gives $N_w \times 4$ anticlockwise. (M1)
3. $4N_w = 225$, so $N_w = 56.25\,\text{N}$. (A1)
4. Resolve horizontally: friction $F = N_w = 56.25\,\text{N}$ (and vertically $R = 150\,\text{N}$). (A1)

### Example 4: the load that makes a beam tip (3 marks)

A uniform plank $AB$ of length $6\,\text{m}$ and weight $150\,\text{N}$ rests on supports at $A$ and at $C$, where $C$ is $4\,\text{m}$ from $A$. A load $W$ is placed at $B$. Find the greatest $W$ for which the plank stays in equilibrium.

1. The plank tips about $C$ when the reaction at $A$ becomes zero. The weight acts at $3\,\text{m}$ from $A$, which is $1\,\text{m}$ from $C$ on the left. (B1)
2. Take moments about $C$: $W \times (6 - 4) = 150 \times 1$, so $2W = 150$. (M1)
3. $W = 75\,\text{N}$. For $W > 75\,\text{N}$ the plank lifts at $A$. (A1)

## Exam technique and mark-scheme wording

- Draw the diagram first, mark the reactions in the correct directions and mark the weight at the midpoint of a uniform beam. "Uniform, so weight acts at the midpoint" is worth a B1 when the position is needed.
- Take moments about one support and say so: "Moments about $A$: ...". The M1 is for the equation with correct perpendicular distances; the A1 is for the reaction in N.
- For a ladder with a smooth wall, the wall reaction is horizontal. A1 marks are often lost by drawing it at an angle or leaving out the friction at the ground.
- "Find the greatest load" or "find the least force" means limiting equilibrium: either the friction takes its maximum $F = \mu R$, or a reaction is zero for tipping.
- State the units (N or N m) on every force and moment.
- AO3 modelling questions: give one specific assumption and its effect, such as "the ladder is modelled as uniform; if the top is heavier the centre of mass is higher and the moment about the foot is different".
- For non-uniform rods, explain in words that the centre of mass lies between the supports and closer to the larger reaction.

## Common examiner mistakes

1. Placing the friction force at the wall for a smooth wall. Correct: a smooth wall gives only a horizontal normal reaction; friction acts at the ground.
2. Using the horizontal distance to the midpoint of a ladder as $\frac{L}{2}$ instead of $\frac{a}{2}$. Correct: the foot is $a$ from the wall, so the midpoint is $\frac{a}{2}$ horizontally from the foot.
3. Assuming a non-uniform rod has its weight at the midpoint. Correct: the centre of mass is at a distance $x$ found by taking moments.
4. Forgetting to include the weight of a uniform beam in a beam problem. Correct: include it at the midpoint unless the beam is light.
5. Finding the tipping load by taking moments about the wrong support. Correct: set the reaction at the support that lifts to zero and take moments about the other support.
6. Treating "greatest load" as a moment problem without the limiting condition. Correct: state the condition ($R = 0$ for tipping, or $F = \mu R$ at limiting equilibrium).
7. Writing the ladder length as the perpendicular distance for a force acting along or up the ladder. Correct: use the perpendicular distance, $L\sin\theta$ or $\frac{a}{2}$, as appropriate.
8. Rounding a reaction such as $56.25\,\text{N}$ to 60 N too early. Correct: keep exact values and round only if a degree of accuracy is asked for.

## Self-check quiz

1. Where does the weight of a uniform beam act?
2. A uniform beam $AB$ of length $5\,\text{m}$ and weight $100\,\text{N}$ rests on supports at $A$ and $B$. A $200\,\text{N}$ load acts $2\,\text{m}$ from $A$. Find the reactions.
3. A non-uniform rod of length $4\,\text{m}$ rests on supports at its ends. The reactions are $R_A = 180\,\text{N}$ and $R_B = 70\,\text{N}$. Find the weight and the distance of the centre of mass from $A$.
4. A uniform ladder of length $5\,\text{m}$ and weight $200\,\text{N}$ rests against a smooth wall with its foot $4\,\text{m}$ from the wall. Find the reaction at the wall.
5. Explain what "limiting equilibrium" means for a ladder on rough ground.
6. A uniform plank $AB$ of length $5\,\text{m}$ and weight $100\,\text{N}$ rests on supports at $A$ and at $C$, $3\,\text{m}$ from $A$. Find the greatest load at $B$ before the plank lifts at $A$.
7. State how the centre of mass of a uniform rectangular lamina is located.
8. Give one modelling assumption for a beam resting on two supports and say how it could be criticised.

```youtube
id: 5yDLFvr3DZs
title: Moments - Uniform Rods Example 1
channel: corbettmaths
```

## Self-check answers

1. At its midpoint. (1 mark)
2. Moments about $A$: $R_B \times 5 = 100 \times 2.5 + 200 \times 2 = 250 + 400 = 650$, so $R_B = 130\,\text{N}$. $R_A = 300 - 130 = 170\,\text{N}$. (3 marks)
3. $W = 180 + 70 = 250\,\text{N}$. Moments about $A$: $250 x = 70 \times 4 = 280$, so $x = 1.12\,\text{m}$ from $A$. (2 marks)
4. Height up the wall $= \sqrt{5^2 - 4^2} = 3\,\text{m}$. Moments about the foot: $N_w \times 3 = 200 \times \frac{4}{2} = 400$, so $N_w = 133.3\,\text{N}$ (to 3 s.f.). (3 marks)
5. The ladder is just about to slip, so the friction at the ground takes its maximum value, $F = \mu R$. (1 mark)
6. Tipping about $C$ when $R_A = 0$: moments about $C$ give $W \times 2 = 100 \times (3 - 2.5) = 50$, so $W = 25\,\text{N}$. (2 marks)
7. At the centre of the rectangle, where its diagonals intersect. (1 mark)
8. Example: the beam is modelled as rigid, so it does not bend; in reality a long beam sags in the middle, which changes the effective distances to the loads. (2 marks)
