**Specification:** OCR A Level Mathematics A H240 — 3.03u Static equilibrium on a rough surface (Forces and Newton's laws).

## What you need to know

**Analogy:** a book on a ramp stays put because the ramp's grip builds up to match the pull of gravity down the ramp. Hold the ramp steeper and the grip has to build up more, until it reaches its limit and the book slides. Static equilibrium is about that "matching" grip.

### 1. What static equilibrium means

A body on a rough surface is in **static equilibrium** when it is at rest and stays at rest. The resultant force is zero, so resolved in any two perpendicular directions:

$$\sum F=0$$

The two useful directions are **along** the surface and **perpendicular** to it.

- Perpendicular to the surface: the normal reaction $R$ balances the other perpendicular forces.
- Along the surface: friction $F$ balances the net force trying to slide the body, so $F$ is **whatever value is needed**, up to the maximum $\mu R$.

So for a body at rest:

$$F=F_{\text{needed}}\quad\text{and}\quad F_{\text{needed}}\le\mu R$$

If $F_{\text{needed}}>\mu R$, the body cannot stay at rest: it slides.

### 2. Limiting equilibrium

At **limiting equilibrium** the body is still at rest but on the point of sliding, so friction has reached its maximum:

$$F=\mu R$$

Typical questions: "Find the smallest force that will move the particle", "Find the force needed to push the block up the plane", "Find the range of values of $P$ for which the block remains at rest".

### 3. Method for a static equilibrium problem

1. Draw the force diagram: weight, normal reaction $R$, friction $F$, applied force(s). On a slope, mark the angle $\theta$.
2. Choose axes along and perpendicular to the surface (for slopes) or horizontal and vertical (for level floors).
3. Resolve perpendicular to the surface: set the sum equal to zero to find $R$.
4. Resolve along the surface: set the sum equal to zero to find the value friction must take for equilibrium.
5. Check: if $F\le\mu R$, the body stays at rest with that friction. If the question says limiting equilibrium, set $F=\mu R$ and solve.
6. State units and give a conclusion: "the block remains at rest".

### 4. Useful results

- On a rough plane of angle $\theta$, a block with no other force stays at rest if $\mu\ge\tan\theta$. (Because the needed friction is $mg\sin\theta$ and the maximum is $\mu mg\cos\theta$.)
- The force parallel to the plane needed to move the block **up** the plane (on the point of moving) is
$$P=mg\sin\theta+\mu mg\cos\theta$$
- The smallest force needed to move it **down** is $P=mg\sin\theta-\mu mg\cos\theta$ when this is positive.
- On a horizontal floor with a horizontal push, just to move: $P=\mu mg$.
- With a pull at angle $\theta$ above the horizontal on a horizontal floor: $R=mg-P\sin\theta$ and just to move $P\cos\theta=\mu(mg-P\sin\theta)$.

### 5. Checking a "does it move?" question

Work out the force needed for equilibrium and the maximum friction $\mu R$. Compare them. Write the comparison as a sentence: "Since $24.5>17$, the block remains at rest and friction is 17 N." That sentence earns the reasoning mark.

## Key terms

| Term | Meaning |
|---|---|
| Static equilibrium | Body at rest with resultant force zero. |
| Limiting equilibrium | At rest and on the point of sliding; friction $=\mu R$. |
| Friction $F$ | Force along the rough surface opposing sliding or impending sliding. |
| Normal reaction $R$ | Perpendicular push of the surface on the body. |
| Coefficient of friction $\mu$ | Number with no units with $F\le\mu R$ at rest. |
| Resolve | Split forces into components along and perpendicular to a chosen direction. |
| Impending motion | The direction the body would move if friction gave way. |
| Equilibrium equation | Sum of resolved forces along an axis equals zero. |
| Inclined plane | A slope making angle $\theta$ with the horizontal. |
| Line of greatest slope | The straight line up or down a slope at right angles to the horizontal contours. |
| Tension / thrust | Pull or push along a string or rod, in N. |
| Modelling assumption | A simplification taken to be true, such as a light string or rigid plane. |

## Worked examples

### Example 1 (3 marks)
A block of mass 4 kg is on a rough horizontal floor with $\mu=0.3$. Find the smallest horizontal force that will move it ($g=9.8$ m/s²).

1. At limiting equilibrium, $R=mg=4\times9.8=39.2$ N (M1).
2. $P=\mu R=0.3\times39.2=11.76$ N, so 11.8 N to 3 s.f. (M1 A1).
If instead the push were 8 N, the block would stay at rest with friction 8 N, since $8\le11.76$.

### Example 2 (5 marks)
A 3 kg block is on a rough plane inclined at $25^\circ$ with $\mu=0.6$. Show that the block remains at rest when released, and find the least force parallel to the plane needed to move it up the plane.

1. Perpendicular: $R=3g\cos25^\circ=29.4\times0.90631=26.65$ N (M1).
2. Component of weight down the plane: $3g\sin25^\circ=29.4\times0.42262=12.42$ N (M1).
3. Maximum friction: $\mu R=0.6\times26.65=15.99$ N (A1). Since $12.42\le15.99$, the block remains at rest, with friction $12.4$ N up the plane (A1).
4. To move it up, friction acts down the plane: $P=12.42+15.99=28.4$ N (M1 A1).

### Example 3 (5 marks)
A 10 kg block on a rough horizontal floor with $\mu=0.4$ is pulled by a rope at $20^\circ$ above the horizontal. Find the smallest pull that will move it ($g=9.8$ m/s²).

1. Perpendicular: $R+P\sin20^\circ=98$, so $R=98-P\sin20^\circ$ (M1).
2. At limiting equilibrium, along the floor: $P\cos20^\circ=\mu R=0.4(98-P\sin20^\circ)$ (M1).
3. Expand: $P\cos20^\circ+0.4P\sin20^\circ=39.2$, so $P(0.93969+0.13681)=39.2$ (M1).
4. $P=\frac{39.2}{1.07650}=36.4$ N (A1).
5. Check: $R=98-36.4\times0.34202=85.6$ N, and $\mu R=34.2$ N $=P\cos20^\circ$ ✓ (A1).

### Example 4 (2 marks)
A block is on a rough plane inclined at $35^\circ$. Find the smallest coefficient of friction that would let it stay at rest.

There must be $F_{\text{needed}}=mg\sin\theta\le\mu mg\cos\theta$, so $\mu\ge\tan\theta$ (M1). $\mu\ge\tan35^\circ=0.700$ (A1).

## Exam technique and mark-scheme wording

- "Find the least force..." means limiting equilibrium: use $F=\mu R$. "Show that the particle remains at rest" means compare $F_{\text{needed}}$ with $\mu R$ and state the conclusion.
- Mark-scheme wording: "Resolving perpendicular to the plane: $R=mg\cos\theta$." "Resolving parallel: $F=mg\sin\theta$." "Since $F\le\mu R$ the particle stays at rest."
- M marks come from resolving in both directions; A marks from $R$, from the friction comparison and from the final force with units.
- When a force is at an angle, keep its $\sin$ part in the perpendicular equation and its $\cos$ part in the parallel equation.
- AO2: an applied force at an angle or an extra load still uses the same two equations.
- If the question gives a range, give it as an inequality, for example $0\le P\le12.4$ N.

## Common examiner mistakes

1. Writing $F=\mu R$ for a body at rest that is not at limiting equilibrium: find the balancing value of friction first.
2. Taking weight as $mg\sin\theta$: weight is $mg$; its components are $mg\sin\theta$ along the slope and $mg\cos\theta$ perpendicular to it.
3. Using $R=mg$ on a slope: correct is $R=mg\cos\theta$.
4. Ignoring the perpendicular component of an angled pull in $R=mg-P\sin\theta$.
5. Reversing the signs for "up the plane": when moving up, weight and friction both act down the plane, so add them.
6. Leaving out the conclusion sentence ("remains at rest" / "moves"), which costs the reasoning mark.
7. Rounding before the comparison: keep 4 s.f. until the final line.

## Self-check quiz

1. A 5 kg block is on a rough horizontal floor with $\mu=0.4$. Find the smallest horizontal force needed to move it ($g=9.8$ m/s²).
2. For the block in question 1, a horizontal push of 15 N is applied. State the friction on the block and whether it moves.
3. A 3 kg block is on a rough plane at $20^\circ$ with $\mu=0.5$. Show that it stays at rest when released, and state the friction.
4. A 2 kg block is on a rough plane at $30^\circ$ with $\mu=0.4$. Find the least force parallel to the plane needed to move it up the plane ($g=9.8$ m/s²).
5. Find the smallest coefficient of friction that lets a block stay at rest on a plane inclined at $40^\circ$.
6. An 8 kg block on a rough horizontal floor ($\mu=0.35$) is pulled by 40 N at $25^\circ$ above the horizontal. Show that the block moves, and explain what friction acts while it is at rest just before moving.
7. A 5 kg block on a rough horizontal floor ($\mu=0.25$) is held at rest by a horizontal push of 12 N. State whether it is in limiting equilibrium and justify your answer.
8. A 4 kg block is on a rough plane at $30^\circ$ with $\mu=0.5$. Determine whether it stays at rest when released.

```youtube
id: d6rFgZrcIxE
title: Equilibrium of a Particle on a Rough Slope : M1 OCR June 2012 Q6(iii) : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $R=5\times9.8=49$ N; $P=\mu R=0.4\times49=19.6$ N (M1, A1).
2. Maximum friction $=19.6$ N $>15$ N, so it stays at rest; friction $=15$ N opposite the push (M1, A1).
3. $R=3g\cos20^\circ=27.63$ N; $3g\sin20^\circ=10.06$ N; $\mu R=0.5\times27.63=13.81$ N (M1, A1). Since $10.06\le13.81$, it stays at rest, with friction $10.1$ N up the plane (A1, A1).
4. $R=2g\cos30^\circ=16.97$ N; component down plane $=2g\sin30^\circ=9.8$ N; $\mu R=0.4\times16.97=6.79$ N (M1, A1); $P=9.8+6.79=16.6$ N (M1, A1).
5. $\mu\ge\tan40^\circ=0.839$ (M1, A1).
6. $R=8g-40\sin25^\circ=78.4-16.90=61.50$ N (M1, A1); pull along floor $=40\cos25^\circ=36.25$ N; maximum friction $=0.35\times61.50=21.53$ N (M1). Since $36.25>21.53$ the block moves (A1). Just before moving, friction rises to its maximum $21.5$ N opposing the pull (A1).
7. Maximum friction $=0.25\times49=12.25$ N $>12$ N. So the block is at rest but not at limiting equilibrium; friction is 12 N, less than the maximum (M1, A1, B1).
8. Needed friction $=4g\sin30^\circ=19.6$ N; maximum $=0.5\times4g\cos30^\circ=16.97$ N (M1, A1). Since $19.6>16.97$ it does not stay at rest: it slides (A1). (Equivalently $\mu=0.5<\tan30^\circ=0.577$.)
