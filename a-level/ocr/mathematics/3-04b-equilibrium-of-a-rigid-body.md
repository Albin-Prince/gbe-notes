**Specification:** OCR A Level Mathematics A H240 — 3.04b Equilibrium of a rigid body (Moments).

## What you need to know

A **rigid body** is an object that does not bend, squash or stretch when forces act on it: a beam, a plank, a ladder or a lamina. The body is in **static equilibrium** (it stays at rest) when two conditions hold at the same time:

1. The **resultant force is zero**: the forces in each direction add to zero.
2. The **resultant moment about any point is zero**: the clockwise moments balance the anticlockwise moments.

Both conditions are needed. A pair of equal opposite forces on opposite sides of a pivot can cancel as forces but still spin the body. So checking forces alone is not enough.

**Analogy:** a see-saw with two children of different weights is balanced when the lighter child sits further from the pivot. The forces still add up to the same total, but the see-saw only stays level when the turning effects also balance.

### 1. The two conditions written as equations

For coplanar forces (all acting in the same vertical plane), resolve vertically and horizontally and take moments about a chosen point $P$:

$$\sum F_x = 0, \qquad \sum F_y = 0, \qquad \sum M_P = 0$$

The third equation is the **principle of moments**: for a body in equilibrium, the sum of the clockwise moments about any point equals the sum of the anticlockwise moments about that point.

$$\text{sum of clockwise moments about } P = \text{sum of anticlockwise moments about } P$$

Each moment is $F \times d$, where $d$ is the perpendicular distance from $P$ to the line of action of the force (see 3.04a).

### 2. Why you choose where to take moments

The moment of a force about a point is zero when the force acts through that point. So take moments about the point where an unknown force acts, and that unknown disappears from the equation. For a beam resting on two supports $A$ and $B$:

- Take moments about $A$ and the reaction $R_A$ has zero moment, so the equation contains only $R_B$ and known forces. Solve for $R_B$.
- Then resolve vertically: $R_A + R_B = \text{total downward force}$, which gives $R_A$.

You may instead take moments about $B$ to check your answer. For a body in equilibrium the result must be the same whichever point you choose.

### 3. Step-by-step method for a beam on two supports

1. Draw a diagram. Mark each support, each load and the weight of the beam. For a **uniform** beam the weight acts at its midpoint.
2. Mark the reactions $R_A$ and $R_B$ acting vertically upward at the supports.
3. Take moments about $A$: write the sum of clockwise moments equal to the sum of anticlockwise moments. Convert every distance to metres.
4. Solve for the reaction at the other support.
5. Resolve vertically: $R_A + R_B = \text{sum of downward weights}$.
6. Check by taking moments about $B$, or by checking that the total of upward forces equals the total of downward forces.

### 4. Reading the answer: positive and negative reactions

A reaction calculated as negative means the support must pull downwards, not push upwards. A normal contact from a surface can only push, so a negative reaction at a simple support shows the body would lift off: the arrangement is not in equilibrium with that support. This idea is used in 3.04c to find when a beam tips.

### 5. Equilibrium in other directions

For a body on a rough surface or against a wall, the support can also give a **friction** force along the surface. Then $\sum F_x = 0$ includes friction, and moments must use the perpendicular distance to each line of action. The two equilibrium conditions are the same; only the forces in the diagram change.

### 6. Modelling assumptions to state

- **Light** means negligible weight (zero).
- **Uniform** means constant mass per unit length, so the weight acts at the midpoint.
- **Smooth** contact means no friction force, only a normal reaction perpendicular to the surface.
- **Rigid** means the body does not bend, so the distances between points stay fixed.
- **Particle** means the body's size is ignored, which cannot be used when moments are involved.

## Key terms

| Term | Meaning |
| --- | --- |
| Rigid body | A body that does not change shape under the forces acting on it |
| Static equilibrium | A body at rest, with zero resultant force and zero resultant moment |
| Principle of moments | Clockwise moments equal anticlockwise moments about any point for a body in equilibrium |
| Reaction | The force from a support on the body, perpendicular to the contact surface |
| Normal reaction | The force from a surface acting at $90^\circ$ to the surface |
| Resultant force | The single force equivalent to all the forces on the body |
| Pivot | The point about which moments are taken |
| Uniform rod | A rod with constant mass per unit length, weight at its midpoint |
| Non-uniform rod | A rod whose weight acts at an unknown point |
| Light | Modelled as having zero weight |
| Smooth contact | Contact with no friction force |
| Tipping | When the reaction at a support falls to zero and the body would lift |

## Worked examples

### Example 1: a see-saw (3 marks)

A uniform plank is pivoted at its centre. A child of weight $300\,\text{N}$ sits $1.0\,\text{m}$ to the left of the pivot. Where must a child of weight $200\,\text{N}$ sit on the right for the plank to balance?

1. Take moments about the pivot. Weight of the plank acts at the pivot, so its moment is zero. (B1)
2. Clockwise moment $= 200 \times d$; anticlockwise moment $= 300 \times 1.0 = 300\,\text{N m}$. (M1)
3. $200d = 300$, so $d = 1.5\,\text{m}$ to the right of the pivot. (A1)

### Example 2: beam on two supports (4 marks)

A uniform beam $AB$ has length $4\,\text{m}$ and weight $200\,\text{N}$. It rests on supports at $A$ and at $C$, where $C$ is $3\,\text{m}$ from $A$. A load of $500\,\text{N}$ is placed at $B$. Find the reactions at the supports.

1. Take moments about $A$: $R_C \times 3 = 200 \times 2 + 500 \times 4$. (M1)
2. $3R_C = 400 + 2000 = 2400$, so $R_C = 800\,\text{N}$. (A1)
3. Resolve vertically: $R_A + 800 = 200 + 500 = 700$. (M1)
4. $R_A = -100\,\text{N}$, so the support at $A$ would have to pull downwards with $100\,\text{N}$; a normal support cannot pull, so the beam would lift at $A$. (A1)

### Example 3: non-uniform rod (4 marks)

A non-uniform rod $AB$ of length $3\,\text{m}$ rests horizontally on two supports at $A$ and $B$. The reactions are $R_A = 140\,\text{N}$ and $R_B = 60\,\text{N}$. Find the weight of the rod and the distance of its centre of mass from $A$.

1. Resolve vertically: $W = 140 + 60 = 200\,\text{N}$. (B1)
2. Let the centre of mass be $x$ metres from $A$. Take moments about $A$: the weight gives $200 \times x$ clockwise, the reaction at $B$ gives $60 \times 3$ anticlockwise. (M1)
3. $200x = 180$. (M1)
4. $x = 0.9\,\text{m}$ from $A$. (A1)

### Example 4: beam with a point load (4 marks)

A uniform beam $AB$ of length $5\,\text{m}$ and weight $120\,\text{N}$ rests on supports at $A$ and $B$. A load of $80\,\text{N}$ is placed $1\,\text{m}$ from $A$. Find the reactions.

1. Moments about $A$: $R_B \times 5 = 120 \times 2.5 + 80 \times 1$. (M1)
2. $5R_B = 300 + 80 = 380$, so $R_B = 76\,\text{N}$. (A1)
3. Resolve vertically: $R_A = 120 + 80 - 76 = 124\,\text{N}$. (M1)
4. Check moments about $B$: $R_A \times 5 = 120 \times 2.5 + 80 \times 4 = 300 + 320 = 620$, so $R_A = 124\,\text{N}$. (A1)

## Exam technique and mark-scheme wording

- "Taking moments about $A$" is the phrase to write before the equation. The M1 goes to the equation with the perpendicular distances correct; an A1 goes to the solved reaction with unit N.
- State "the weight of the uniform beam acts at its midpoint" if the midpoint value is not obvious; it often earns a B1.
- Always resolve vertically after finding one reaction: examiners give a separate mark for the second reaction.
- If a reaction is negative, say what it means in context ("the support would need to pull down") rather than leaving a negative force unexplained.
- Use "the beam is in equilibrium, so the resultant force is zero and the resultant moment is zero" to open a "show that" or "explain" answer.
- State the modelling assumptions the question implies: "the beam is modelled as uniform and light..." when asked to criticise or justify the model.
- Check with moments about the other support; a check is not required for marks but catches sign errors.

## Common examiner mistakes

1. Using moments alone and forgetting to resolve vertically. Correct: both conditions are needed to find two unknown reactions.
2. Taking moments about a point where an unknown force acts and then complaining it cancels. Correct: choose the moment point on purpose so the unknown disappears, then find it from the other equation.
3. Putting the weight of a uniform beam at one end. Correct: weight acts at the midpoint.
4. Using distances along a sloping ladder or beam as perpendicular distances. Correct: use the perpendicular distance to each line of action, $L\sin\theta$ for a force at the end of a sloping rod.
5. Ignoring the weight of the beam itself when the question does not say "light". Correct: include weight at the midpoint if uniform; if the beam is light, state its weight is zero.
6. Mixing cm and m, giving a reaction that is out by a factor of 100. Correct: convert all lengths to metres first.
7. Writing $R_A + R_B = $ total weight without checking directions: if a force acts at an angle, resolve its vertical component first. Correct: use vertical components.
8. Giving a negative reaction as a final answer without comment. Correct: state that the support cannot pull, so the beam lifts or the model fails.

## Self-check quiz

1. State the two conditions for a rigid body to be in equilibrium.
2. Why is it sensible to take moments about a support point?
3. A uniform beam of length $4\,\text{m}$ and weight $100\,\text{N}$ rests on supports at both ends. A load of $40\,\text{N}$ is placed at $1\,\text{m}$ from the left end. Find the two reactions.
4. A non-uniform rod rests on supports at $A$ and $B$, $2\,\text{m}$ apart. The reactions are $R_A = 90\,\text{N}$ and $R_B = 30\,\text{N}$. Find the weight and the distance of the centre of mass from $A$.
5. A beam rests on supports at $A$ and $B$. A calculation gives $R_A = -20\,\text{N}$. Explain what this means physically.
6. State one modelling assumption for a "light rod" and one for a "smooth contact".
7. A uniform plank of weight $60\,\text{N}$ and length $3\,\text{m}$ is pivoted at its centre. A $50\,\text{N}$ force acts vertically downward at the left end. Find the moment of this force about the pivot and state how the plank will turn.
8. A beam of length $6\,\text{m}$ rests on supports at $A$ (left end) and $B$, where $B$ is $4\,\text{m}$ from $A$ at the right end. A uniform weight of $120\,\text{N}$ acts at the beam's midpoint. Find the reactions.

```youtube
id: JpVG04I4SSI
title: Moments of a force | Equilibrium of a Rigid Body - Example
channel: ExamSolutions
```

## Self-check answers

1. The resultant force is zero, and the resultant moment about any point is zero. (2 marks)
2. The reaction at that support acts through the point, so its perpendicular distance is zero and its moment is zero; the equation then involves only one unknown. (1 mark)
3. Moments about the left support: $R_B \times 4 = 100 \times 2 + 40 \times 1 = 240$, so $R_B = 60\,\text{N}$. Resolve vertically: $R_A = 140 - 60 = 80\,\text{N}$. (3 marks)
4. $W = 90 + 30 = 120\,\text{N}$. Moments about $A$: $120x = 30 \times 2 = 60$, so $x = 0.5\,\text{m}$ from $A$. (2 marks)
5. The support would have to pull downwards on the beam with $20\,\text{N}$. A normal support can only push upwards, so the beam would lift off at $A$ and is not in equilibrium. (1 mark)
6. Light: negligible weight (zero weight, so no weight term in the moments). Smooth: no friction force, only a normal reaction perpendicular to the surface. (2 marks)
7. $M = 50 \times 1.5 = 75\,\text{N m}$; the plank turns anticlockwise (left end goes down because the force acts on the left, giving an anticlockwise moment about the centre). (2 marks)
8. Moments about $A$: $R_B \times 4 = 120 \times 3 = 360$, so $R_B = 90\,\text{N}$. $R_A = 120 - 90 = 30\,\text{N}$. (3 marks)
