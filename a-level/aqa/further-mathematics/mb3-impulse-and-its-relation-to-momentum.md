**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MB3.

## What you need to know

**Analogy:** impulse is the "push account" a force builds up over time. A gentle push for a long time and a hard shove for a moment can pay the same amount into the account, and what the account buys is a change in momentum.

**Impulse** measures how much a force changes a body's motion over a time interval. It is defined as force multiplied by time for a constant force:

$$J = F t$$

where $J$ is the impulse in newton seconds ($\text{N s}$), $F$ is the constant force in newtons ($\text{N}$) and $t$ is the time for which it acts in seconds ($\text{s}$). One newton second equals one kilogram metre per second ($1\,\text{N s} = 1\,\text{kg m s}^{-1}$).

**Momentum** $p$ of a particle of mass $m$ moving with velocity $v$ is

$$p = m v$$

with $p$ in $\text{kg m s}^{-1}$, $m$ in $\text{kg}$ and $v$ in $\text{m s}^{-1}$. Momentum is a **vector**: it has size and direction, so you must choose a positive direction before you substitute numbers.

### The impulse–momentum theorem

1. Start from Newton's second law, $F = ma$.
2. For a constant acceleration over time $t$, $a = \dfrac{v-u}{t}$, where $u$ is the velocity before and $v$ the velocity after.
3. Then $F = m\dfrac{v-u}{t} = \dfrac{mv-mu}{t}$.
4. Multiply both sides by $t$:

$$J = F t = m v - m u = \Delta p$$

So the impulse of the resultant force on a body equals its change in momentum. This is the **impulse–momentum principle**. If several forces act, use the resultant force; each force separately has its own impulse.

### Direction and sign convention

1. Draw before and after sketches with arrows for $u$ and $v$.
2. Choose a positive direction (for example, to the right) and state it.
3. Write $u$ and $v$ with signs: positive if in the chosen direction, negative if against it.
4. Calculate $J = m(v-u)$. A positive answer means the impulse acts in the positive direction; a negative answer means the opposite direction. The size of the impulse is the absolute value.

### Impulse in two dimensions

Resolve into perpendicular components. If $\mathbf{u} = u_x\mathbf{i}+u_y\mathbf{j}$ and $\mathbf{v} = v_x\mathbf{i}+v_y\mathbf{j}$, then

$$\mathbf{J} = m(\mathbf{v}-\mathbf{u}) = m(v_x-u_x)\mathbf{i} + m(v_y-u_y)\mathbf{j}$$

Its magnitude is $|\mathbf{J}| = \sqrt{J_x^2+J_y^2}$ and its direction comes from $\tan\theta = \dfrac{J_y}{J_x}$. Do not add speeds: momentum is a vector, so keep directions until the end.

### Impulses between two bodies

When two particles collide, the forces they exert on each other are equal and opposite (Newton's third law) and act for the same contact time. So the impulses on the particles are equal and opposite:

$$J_A = -J_B$$

Equivalently $m_A(v_A-u_A) = -m_B(v_B-u_B)$, which is exactly conservation of momentum. In exams you can compute the impulse on one particle and state that the other has the same size in the opposite direction.

### Impulse from a wall or the ground

For a ball hitting a fixed wall or the ground, the wall does not move, so the ball's momentum changes entirely. If the ball hits horizontally at speed $S$ and rebounds at speed $S'$ in the opposite direction, taking the rebound direction as positive gives $u = -S$, $v = +S'$, so

$$J = m(S' + S)$$

The **sizes** of the speeds add because the velocities have opposite signs. With a smooth fixed surface, only the normal velocity reverses; the parallel component is unchanged.

### Method for an impulse question

1. Sketch before and after, with masses and velocities.
2. Choose and state the positive direction.
3. Write $u$ and $v$ with signs.
4. Use $J = F t$ for a constant force, or $J = mv - mu$ for the change in momentum.
5. If the force is not constant in time (a graph or formula gives $F$ against $t$), the area under the force–time graph or the integral $\int F\,dt$ gives the impulse (this is the MB4 note).
6. Solve for the unknown, keep units, and give the direction in words as well as a sign.

## Key terms

| Term | Meaning |
| --- | --- |
| Momentum | $p = mv$, the product of mass and velocity; a vector in $\text{kg m s}^{-1}$. |
| Impulse | $J = Ft$ for a constant force; the change in momentum a force produces, in $\text{N s}$. |
| Newton second | The unit of impulse; $1\,\text{N s} = 1\,\text{kg m s}^{-1}$. |
| Impulse–momentum principle | $J = mv - mu = \Delta p$: impulse of the resultant force equals change in momentum. |
| Resultant force | The single force that has the same effect as all the forces acting on a body. |
| Constant force | A force that keeps the same size and direction for the whole time interval. |
| Positive direction | The direction you choose as positive before writing signs for vectors. |
| Momentum is conserved | For a system with no external resultant force, total momentum stays constant in a collision. |
| Newton's third law | Forces come in equal and opposite pairs; so do the impulses on two colliding bodies. |
| Component | The part of a vector along an axis, found with $\cos\theta$ or $\sin\theta$. |
| Magnitude | The size of a vector, always non-negative; written with modulus bars. |
| Vector quantity | A quantity with both size and direction, such as momentum and impulse. |
| Scalar quantity | A quantity with size only, such as mass and time. |

## Worked examples

### Example 1: impulse from a changing momentum (4 marks)

A ball of mass $0.4\,\text{kg}$ strikes a vertical wall horizontally at $6\,\text{m s}^{-1}$ and rebounds at $4.5\,\text{m s}^{-1}$. Find the impulse exerted by the wall on the ball, stating its direction.

Solution: Take the direction away from the wall as positive. Then $u = -6$ and $v = +4.5$ (M1 for correct signed velocities). $J = m(v-u) = 0.4(4.5-(-6)) = 0.4 \times 10.5 = 4.2\,\text{N s}$ (M1 A1). The impulse is $4.2\,\text{N s}$ directed away from the wall, along the normal to the wall (A1 direction stated).

### Example 2: impulse on each particle in a collision (6 marks)

Particles $A$ (mass $2\,\text{kg}$) and $B$ (mass $3\,\text{kg}$) move towards each other along a straight line with speeds $4\,\text{m s}^{-1}$ and $2\,\text{m s}^{-1}$. The coefficient of restitution is $e = \frac12$. Find the velocities after the collision and the impulse on each particle.

Solution: Take right as positive, with $A$ moving right: $u_A = 4$, $u_B = -2$ (M1). Conservation of momentum: $2(4)+3(-2) = 2v_A+3v_B$, so $2 = 2v_A+3v_B$ (M1). Restitution: $v_B - v_A = \frac12(4-(-2)) = 3$ (M1). Substitute $v_B = v_A+3$: $2v_A+3v_A+9 = 2$, so $v_A = -1.4$ and $v_B = 1.6$ (M1 A1). The negative sign on $v_A$ means $A$ moves left at $1.4\,\text{m s}^{-1}$; $B$ moves right at $1.6\,\text{m s}^{-1}$. Impulse on $A$: $J_A = 2(-1.4-4) = -10.8\,\text{N s}$, that is $10.8\,\text{N s}$ to the left. Impulse on $B$: $J_B = 3(1.6-(-2)) = 10.8\,\text{N s}$ to the right. The impulses are equal in size and opposite in direction, as Newton's third law requires (A1).

### Example 3: average force from an impulse (3 marks)

A football of mass $0.45\,\text{kg}$ is kicked from rest and leaves the boot at $20\,\text{m s}^{-1}$. The boot is in contact with the ball for $0.08\,\text{s}$. Find the average force on the ball.

Solution: Momentum change $J = m(v-u) = 0.45(20-0) = 9\,\text{N s}$ (M1). For a constant average force, $J = Ft$, so $F = \dfrac{J}{t} = \dfrac{9}{0.08} = 112.5\,\text{N}$ (M1 A1), about $113\,\text{N}$ to 3 s.f. in the direction of the kick.

### Example 4: impulse as a vector in two dimensions (4 marks)

A particle of mass $0.5\,\text{kg}$ has velocity $(6\mathbf{i}-2\mathbf{j})\,\text{m s}^{-1}$ before a force acts and $(2\mathbf{i}+4\mathbf{j})\,\text{m s}^{-1}$ afterwards. Find the impulse in vector form and its magnitude.

Solution: Change in velocity: $\mathbf{v}-\mathbf{u} = (2-6)\mathbf{i}+(4-(-2))\mathbf{j} = -4\mathbf{i}+6\mathbf{j}$ (M1). $\mathbf{J} = m(\mathbf{v}-\mathbf{u}) = 0.5(-4\mathbf{i}+6\mathbf{j}) = (-2\mathbf{i}+3\mathbf{j})\,\text{N s}$ (M1 A1). Magnitude $|\mathbf{J}| = \sqrt{(-2)^2+3^2} = \sqrt{13} \approx 3.61\,\text{N s}$ (A1).

## Exam technique and mark-scheme wording

- "State clearly the direction you take as positive" is not asked for directly, but the mark scheme expects a sensible sign convention. Write "taking right as positive" and marks follow.
- M1 is usually given for writing $J = m(v-u)$ with correct signs or for resolving the momentum. A1 is for the correct value with the unit $\text{N s}$.
- When the question says "find the impulse **exerted by the wall on the ball**", the direction matters: a positive answer in the direction you chose away from the wall earns the mark.
- For two particles, a common two-part structure is (a) find the velocities, (b) find the impulse. Method marks for (b) are available even if (a) is wrong, because the mark scheme uses follow-through from your own velocities. Always do part (b).
- If a graph of $F$ against $t$ is given, write "impulse = area under the force–time graph" and split the area into triangles, rectangles or trapezia. Method marks come from the area calculation.
- For a variable force, state $J = \int_{t_1}^{t_2} F\,dt$ before integrating. "Hence" and "using your answer to part (a)" mean you must use the value from the earlier part.
- AO3 questions use impulse–momentum in context (safety padding, cricket ball, rocket) and ask for an interpretation in words: "the impulse is large because the momentum reverses", for example.
- Allow equivalent working with signs reversed throughout, as long as directions are consistent. Do not accept speeds with no direction in a vector question.

## Common examiner mistakes

1. **Using speeds in $J = m(v-u)$ when the velocity reverses.** If the ball rebounds, one of $u$ and $v$ must be negative. Correct version: choose a positive direction and give signed values.
2. **Forgetting that impulse is a vector.** Writing "4.2 N s" without a direction, or adding momenta in different directions as positive numbers. Correct version: resolve, or state the positive direction and give the direction in words.
3. **Confusing impulse with force.** Impulse is $Ft$ (in N s); force is $F$ (in N). To get an average force from an impulse, divide by the contact time.
4. **Using the wrong mass.** The impulse on each particle uses that particle's own mass and velocity change. In a collision, calculate each one separately and check they are equal and opposite.
5. **Mixing up N s and N.** Writing the answer in newtons for an impulse. Correct version: $\text{N s} = \text{kg m s}^{-1}$.
6. **For a fixed wall, reversing the parallel component too.** For a smooth wall only the normal component of velocity reverses; the parallel component is unchanged, and $e$ applies only to the normal component.
7. **Computing the momentum change as $m(v+u)$ automatically.** It is $m(v-u)$ with signed velocities; $m(S'+S)$ only when the directions are opposite, as when a ball rebounds from a wall.
8. **Ignoring the impulse of other forces during a contact.** Over a long contact time, weight or friction also changes momentum; for a very short impact these extra impulses are usually taken as negligible, but say so if the question asks.

## Self-check quiz

1. Define impulse and give its unit. Explain why the unit is also $\text{kg m s}^{-1}$.
2. A constant force of $15\,\text{N}$ acts for $0.4\,\text{s}$ on a $3\,\text{kg}$ mass that is already moving at $2\,\text{m s}^{-1}$ in the direction of the force. Find the impulse and the new speed.
3. A ball of mass $0.2\,\text{kg}$ hits a smooth vertical wall at $5\,\text{m s}^{-1}$ and rebounds at $3\,\text{m s}^{-1}$. Find the impulse on the ball, giving its direction.
4. Two particles collide. How does the impulse on one compare with the impulse on the other? Which law explains this?
5. A trolley of mass $5\,\text{kg}$ moving at $8\,\text{m s}^{-1}$ is brought to rest by a constant braking force. Find the size and direction of the impulse on the trolley.
6. A particle of mass $0.6\,\text{kg}$ changes velocity from $(3\mathbf{i}-\mathbf{j})\,\text{m s}^{-1}$ to $(-\mathbf{i}+2\mathbf{j})\,\text{m s}^{-1}$. Find the impulse on the particle as a vector and its magnitude.
7. A ball of mass $0.15\,\text{kg}$ hits a wall horizontally at $8\,\text{m s}^{-1}$ and rebounds at $8\,\text{m s}^{-1}$. The contact lasts $0.03\,\text{s}$. Find the average force on the ball.
8. A player kicks a ball from rest. Explain why the impulse of the foot on the ball is larger than the ball's momentum change.

```youtube
id: IlK4-Z3CmF8
title: OCR MEI Mechanics Minor D: Momentum & Impulse: 08 Introduction to Impulse
channel: TLMaths
```

```youtube
id: JfMOw8bsM08
title: OCR MEI Mechanics Minor D: Momentum & Impulse: 09 Impulse Example 1
channel: TLMaths
```

## Self-check answers

1. Impulse is the product of a constant force and the time for which it acts, $J = Ft$, and it equals the change in momentum (M1). Unit: $\text{N s}$ (A1). Since $1\,\text{N} = 1\,\text{kg m s}^{-2}$, $1\,\text{N s} = 1\,\text{kg m s}^{-2}\times\text{s} = 1\,\text{kg m s}^{-1}$ (A1).
2. $J = Ft = 15\times0.4 = 6\,\text{N s}$ (M1 A1). Change in momentum $= 6 = 3(v-2)$, so $v = 2+2 = 4\,\text{m s}^{-1}$ (M1 A1).
3. Take away from the wall as positive: $u = -5$, $v = +3$ (M1). $J = 0.2(3+5) = 1.6\,\text{N s}$ (A1), directed away from the wall, along the normal (A1 size accepted if direction given).
4. The impulses are equal in size and opposite in direction (M1), because the forces the particles exert on each other are equal and opposite and act for the same time (Newton's third law) (A1).
5. $J = m(v-u) = 5(0-8) = -40\,\text{N s}$ (M1 A1), so the impulse is $40\,\text{N s}$ in the direction opposite to the trolley's motion (A1).
6. $\mathbf{v}-\mathbf{u} = (-1-3)\mathbf{i} + (2-(-1))\mathbf{j} = -4\mathbf{i}+3\mathbf{j}$ (M1). $\mathbf{J} = 0.6(-4\mathbf{i}+3\mathbf{j}) = (-2.4\mathbf{i}+1.8\mathbf{j})\,\text{N s}$ (M1 A1). Magnitude $\sqrt{2.4^2+1.8^2} = \sqrt{9} = 3\,\text{N s}$ (A1).
7. $J = 0.15(8-(-8)) = 0.15\times16 = 2.4\,\text{N s}$ (M1 A1). $F = \dfrac{J}{t} = \dfrac{2.4}{0.03} = 80\,\text{N}$ (M1 A1).
8. The foot pushes down and back on the ball as well as forward (or the foot lifts the ball), and the weight of the ball also acts during the contact (M1). The impulse–momentum principle uses the **resultant** force, so the net impulse equals the momentum change; the impulse of the foot alone must also overcome the downward impulse of gravity, so it is larger (A1). Accept a statement that the net impulse equals the change in the momentum vector, which is not purely horizontal.
