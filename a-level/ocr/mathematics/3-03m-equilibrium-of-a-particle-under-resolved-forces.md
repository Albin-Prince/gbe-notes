**Specification:** OCR A Level Mathematics A H240 — 3.03m Equilibrium of a particle under resolved forces (Forces and Newton's laws).

## What you need to know

**Analogy:** two people tug a box from opposite sides with the same pull: the box does not move. If they pull at an angle to each other, only the parts of their pulls that point in opposite directions cancel. Resolving forces means splitting each pull into its horizontal and vertical parts to see what cancels.

### The equilibrium condition

A **particle** is in **equilibrium** when its acceleration is zero (it stays at rest or moves at constant velocity). By Newton's second law this happens if and only if the resultant force is zero:

$$\sum \mathbf{F}=\mathbf{0}.$$

In two dimensions, split every force into a horizontal component and a vertical component (or along and perpendicular to a slope). Then the condition is two scalar equations:

$$\sum F_x=0 \qquad \text{and} \qquad \sum F_y=0.$$

Both equations are needed. One equation cannot find two unknown forces or angles.

### Resolving a force

For a force of size $F$ at angle $\alpha$ to a chosen $x$-axis:

- component along the $x$-axis: $F\cos\alpha$,
- component along the $y$-axis: $F\sin\alpha$.

Always check which axis the angle belongs to. If a force is measured from the $y$-axis, its horizontal part is $F\sin\alpha$ and its vertical part is $F\cos\alpha$.

Signs follow the axes: take right and up as positive, left and down as negative. Keep the same choice throughout the calculation.

### Method: equilibrium of a particle in 2D

1. Draw a clear diagram. Show the particle as a dot and every force as an arrow with its label and size or unknown.
2. Choose the axes. Use horizontal and vertical for strings and hanging weights. Use parallel and perpendicular to the plane for a slope.
3. Resolve every force on to the two axes, using $\cos$ for the component along the angle and $\sin$ for the component across it.
4. Write $\sum F_x=0$ and $\sum F_y=0$.
5. Solve the two equations simultaneously for the unknowns.
6. Check the answer: forces must be positive in the direction you drew them, and a normal reaction must be positive ($R>0$).

### On an inclined plane

For a particle of mass $m$ on a plane inclined at $\theta$ to the horizontal, with axes along and perpendicular to the slope:

- component of weight **down the slope**: $mg\sin\theta$,
- component of weight **into the slope**: $mg\cos\theta$.

If the particle is in equilibrium with no other force perpendicular to the slope:

$$R=mg\cos\theta.$$

Along the slope, a string parallel to the slope gives tension $T=mg\sin\theta$.

If a force $P$ acts at angle $\phi$ to the slope, its components are $P\cos\phi$ along the slope and $P\sin\phi$ perpendicular to it. If $P$ pulls away from the slope, then $R+P\sin\phi=mg\cos\theta$. If $P$ pushes into the slope, then $R=mg\cos\theta+P\sin\phi$.

If a horizontal force $P$ holds a block on a smooth slope, resolve with the slope axes: the angle between the horizontal force and the slope is $\theta$. Then along the slope $P\cos\theta=mg\sin\theta$ and perpendicular to the slope $R=mg\cos\theta+P\sin\theta$.

### Three forces in equilibrium

If exactly three forces act on a particle in equilibrium, their lines of action all meet at a point (when two of them meet; the third must pass through the same point), and the forces can be drawn as a closed vector triangle. Resolving gives the same result and is usually the safer method in an exam.

## Key terms

| Term | Meaning |
|---|---|
| Particle | A model in which the whole mass is at one point; no rotation. |
| Equilibrium | Resultant force is zero, so acceleration is zero. |
| Resultant force | The single force with the same effect as all the forces acting. |
| Resolve | Split a force into components along chosen axes. |
| Component | The part of a force along an axis: $F\cos\alpha$ or $F\sin\alpha$. |
| Normal reaction $R$ | The contact force perpendicular to the surface. |
| Tension $T$ | The pull in a string, measured in newtons. |
| Inclined plane | A surface making an angle $\theta$ with the horizontal. |
| Smooth surface | A surface with no friction. |
| Concurrent forces | Forces whose lines of action meet at one point. |
| System of forces | The complete set of forces acting on the particle. |
| $\sum F=0$ | Vector equilibrium condition, equal to two component equations in 2D. |

## Worked examples

### Example 1: resolving one force

A force of size 10 N acts at 30° above the horizontal. Find its horizontal and vertical components, and its components along and perpendicular to a slope inclined at 20° to the horizontal.

1. Horizontal: $10\cos30^\circ=10(0.86603)=8.66\ \text{N}$. (M1, A1)
2. Vertical: $10\sin30^\circ=10(0.5)=5.0\ \text{N}$. (A1)
3. Angle between the force and the slope $=30^\circ-20^\circ=10^\circ$. (M1)
4. Along the slope: $10\cos10^\circ=9.85\ \text{N}$; perpendicular to the slope: $10\sin10^\circ=1.74\ \text{N}$. (A1)

### Example 2: block held on a smooth slope by a parallel string

A block of mass 4 kg rests in equilibrium on a smooth plane inclined at 30°. A string parallel to the plane holds it. Find the tension and the normal reaction. Use $g=9.8\ \text{m/s}^2$.

1. Along the slope: $T=mg\sin30^\circ$. (M1)
2. $T=4(9.8)(0.5)=19.6\ \text{N}$. (A1)
3. Perpendicular to the slope: $R=mg\cos30^\circ$. (M1)
4. $R=4(9.8)(0.86603)=33.95\ \text{N}$, so $R=34.0\ \text{N}$ (3 s.f.). (A1)

### Example 3: block held on a smooth slope by a horizontal force

A block of mass 5 kg rests in equilibrium on a smooth plane inclined at 30°. A horizontal force $F$ pushes the block towards the slope and holds it in place. Find $F$ and the normal reaction.

1. Along the slope: $F\cos30^\circ=5g\sin30^\circ$. (M1)
2. $F=5g\tan30^\circ=49(0.57735)=28.29\ \text{N}$, so $F=28.3\ \text{N}$ (3 s.f.). (A1)
3. Perpendicular to the slope: $R=5g\cos30^\circ+F\sin30^\circ$. (M1)
4. $R=42.44+28.29(0.5)=42.44+14.15=56.59\ \text{N}$, so $R=56.6\ \text{N}$ (3 s.f.). (A1)

### Example 4: sign hung from two strings

A sign of weight 20 N hangs in equilibrium from two light strings attached to a ceiling. The strings make angles of 40° and 60° with the horizontal. Find the tension in each string.

1. Horizontally: $T_1\cos40^\circ=T_2\cos60^\circ$, where $T_1$ is in the string at 40° and $T_2$ in the string at 60°. (M1)
2. So $T_1=T_2\dfrac{\cos60^\circ}{\cos40^\circ}=0.6527\,T_2$. (A1)
3. Vertically: $T_1\sin40^\circ+T_2\sin60^\circ=20$. (M1)
4. Substitute: $0.6527(0.64279)T_2+0.86603T_2=20$, so $1.28559\,T_2=20$. (A1)
5. $T_2=15.56\ \text{N}$, so $T_2=15.6\ \text{N}$ and $T_1=0.6527(15.56)=10.15\ \text{N}$, so $10.2\ \text{N}$ (3 s.f.). (A1)
6. Check: the steeper string carries more of the weight, which makes sense.

## Exam technique and mark-scheme wording

- "Find the tension in each string" or "find the force": usually M1 for resolving in one direction, M1 for resolving in the perpendicular direction, A1 for each unknown with units.
- Show the resolution explicitly: "$T\cos40^\circ$" and "$T\sin40^\circ$", not just the final equation. Marks are given for the correct trigonometric component.
- On a slope, state your axes: "parallel to the plane" and "perpendicular to the plane". Then use $\sin\theta$ for the weight component along the plane.
- "Show that the normal reaction is $R=56.6\ \text{N}$": the given value must appear from your working, with $F\sin30^\circ$ included. Using $R=mg\cos\theta$ alone loses the mark.
- AO2 question wording: "explain why the normal reaction is greater than $mg\cos\theta$". Answer: the horizontal push has a component into the slope, so the slope must push back harder.
- Check that every force has the correct units (N), that $R>0$, and give answers to 3 s.f.
- Link to Newton's third law: the reaction of the slope on the block and the push of the block on the slope are equal and opposite.

## Common examiner mistakes

1. Using $R=mg$ on an incline. Correct: $R=mg\cos\theta$ (plus any other perpendicular component).
2. Using $mg\cos\theta$ for the component down the slope. Correct: down the slope is $mg\sin\theta$.
3. Forgetting the perpendicular component of a horizontal force on a slope. Correct: $R=mg\cos\theta+F\sin\theta$.
4. Taking the angle from the wrong axis, giving $\sin$ and $\cos$ swapped. Correct: component along the angle uses $\cos$.
5. Writing one equation only when there are two unknowns. Correct: write both $\sum F_x=0$ and $\sum F_y=0$.
6. Resolving the weight into a component along the slope and treating those components as new forces. Correct: the components are parts of the single weight.
7. Forgetting to include the tension in the horizontal equation for a hanging sign. Correct: both strings have horizontal and vertical components.
8. Giving a negative tension or reaction without comment. Correct: a negative value means your assumed direction is impossible; recheck the diagram.

## Self-check quiz

1. State the condition for a particle to be in equilibrium.
2. A force of 20 N acts at 40° above the horizontal. Find its horizontal and vertical components.
3. An object of weight 60 N rests on a smooth plane inclined at 25° and is held by a string parallel to the plane. Find the tension and the normal reaction.
4. A block of mass 3 kg rests on a smooth plane inclined at 20°, held by a horizontal force pushing towards the slope. Find the force and the normal reaction.
5. A sign of weight 50 N hangs from two light strings making angles of 35° and 55° with the horizontal. Find the tension in each string.
6. Explain why, on a slope of angle $\theta$, the normal reaction is $mg\cos\theta$ and not $mg$.
7. A block of weight 80 N is held at rest on a slope inclined at 35° by friction alone. Find the friction force and the normal reaction.
8. A block of weight $W$ rests on a smooth slope inclined at 30°, held by a string parallel to the slope. Without calculation, explain what happens to the tension and the normal reaction if the slope angle is increased.

```youtube
id: 37vTDTKbRbM
title: Equilibrium of a particle - Triangle of forces | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. The resultant force on the particle is zero, so its acceleration is zero. (1 mark)
2. Horizontal: $20\cos40^\circ=15.3\ \text{N}$ (A1). Vertical: $20\sin40^\circ=12.9\ \text{N}$ (A1). (3 s.f.)
3. $T=60\sin25^\circ=25.4\ \text{N}$ (M1, A1). $R=60\cos25^\circ=54.4\ \text{N}$ (M1, A1). (3 s.f.)
4. Along the slope: $F\cos20^\circ=3g\sin20^\circ$ (M1), so $F=3g\tan20^\circ=10.7\ \text{N}$ (A1). Perpendicular: $R=3g\cos20^\circ+F\sin20^\circ=27.63+3.66=31.3\ \text{N}$ (M1, A1).
5. $T_1\cos35^\circ=T_2\cos55^\circ$, so $T_1=0.7002\,T_2$ (M1). $T_1\sin35^\circ+T_2\sin55^\circ=50$ (M1), so $1.22081\,T_2=50$, $T_2=41.0\ \text{N}$ (A1) and $T_1=28.7\ \text{N}$ (A1).
6. There is no acceleration perpendicular to the slope, so the components perpendicular to the plane must cancel: $R=mg\cos\theta$ (1). The normal reaction is perpendicular to the slope, while the weight acts vertically; $mg\cos\theta$ is the component of the weight into the slope (1).
7. Along the slope: $F=80\sin35^\circ=45.9\ \text{N}$ (A1). Perpendicular: $R=80\cos35^\circ=65.5\ \text{N}$ (A1).
8. Tension $=W\sin\theta$ rises as $\theta$ increases (towards $W$) (1). Normal reaction $=W\cos\theta$ falls as $\theta$ increases (towards 0) (1).
