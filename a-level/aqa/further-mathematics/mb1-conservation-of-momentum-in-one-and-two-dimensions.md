**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MB1.

## What you need to know

In mechanics, a moving body's **momentum** is its mass multiplied by its velocity: $p=mv$. Momentum is a **vector**: it points in the direction of the velocity, and it has units kg m s$^{-1}$ (equivalently N s).

**Analogy:** imagine two skaters on smooth ice pushing off each other. Whatever momentum one gains in one direction, the other gains in the opposite direction: the total always stays zero. That is the whole idea of momentum conservation.

### 1. Momentum is a vector

1. Size: $p=mv$ with $m$ in kg and $v$ in m s$^{-1}$.
2. Direction: the same as the velocity.
3. In one dimension choose a positive direction (for example "right is positive"), then moving left is negative.
4. In two dimensions write velocities with unit vectors: $\mathbf{v}=v_x\mathbf{i}+v_y\mathbf{j}$, so $\mathbf{p}=m\mathbf{v}=mv_x\mathbf{i}+mv_y\mathbf{j}$.

For example, a $2\,\text{kg}$ particle moving with velocity $4\mathbf{i}-3\mathbf{j}$ m s$^{-1}$ has momentum $8\mathbf{i}-6\mathbf{j}$ kg m s$^{-1}$, and its size is $\sqrt{8^2+6^2}=10$ kg m s$^{-1}$.

### 2. Impulse

An **impulse** is a force acting for a time. For a constant force $F$ acting on a body of mass $m$ for time $t$, the **impulse** is

$$J=Ft=mv-mu,$$

where $u$ is the velocity before and $v$ the velocity after. This is Newton's second law in impulse form: force equals rate of change of momentum.

- Units of impulse: N s, equal to kg m s$^{-1}$.
- Impulse is a vector, in the direction of the force.
- $mv-mu$ is the **change in momentum**.
- The impulse on the Earth or a wall is equal and opposite to the impulse on the body (Newton's third law).

For a **variable force** $F(t)$ acting along a fixed line, the impulse is the integral of force over time:

$$J=\int_{t_1}^{t_2}F\,dt=m(v-u).$$

The impulse is also the area under a force–time graph.

### 3. Conservation of linear momentum

**Principle:** if no external resultant force acts on a system, the total momentum of the system stays constant.

In a collision or explosion between particles, the forces they exert on each other are internal and equal and opposite by Newton's third law, so they cancel: the total momentum before equals the total momentum after.

$$\sum m_i\mathbf{u}_i=\sum m_i\mathbf{v}_i.$$

In one dimension (right positive):

$$m_1u_1+m_2u_2=m_1v_1+m_2v_2.$$

In two dimensions conservation holds **separately** in each perpendicular direction:

$$\sum m_iv_{ix}=\sum m_iu_{ix},\qquad \sum m_iv_{iy}=\sum m_iu_{iy}.$$

During a short collision the particles' weights also act, but their impulse is negligible, so the total momentum just before and just after the collision is taken as equal.

### 4. Numbered method: one-dimensional collision

1. Draw before and after diagrams; mark an arrow for each velocity.
2. Choose a positive direction and write it down: "taking right as positive".
3. Substitute velocities with signs into conservation: $m_1u_1+m_2u_2=m_1v_1+m_2v_2$.
4. If the coefficient of restitution $e$ is given, also use Newton's law (see MB2): $v_2-v_1=e(u_1-u_2)$, where the particles are labelled in the same positive direction.
5. Solve the simultaneous equations.
6. A negative answer means the particle moves in the negative direction; state the speed and direction clearly.
7. Check: total momentum after equals total momentum before, and the separation speed is $e$ times the approach speed.

### 5. Numbered method: two-dimensional collision

1. Choose perpendicular directions, for example $\mathbf{i}$ east and $\mathbf{j}$ north, and sketch the velocities.
2. Resolve each velocity into components.
3. Write conservation of momentum in the $\mathbf{i}$ direction as one scalar equation.
4. Write conservation of momentum in the $\mathbf{j}$ direction as a second scalar equation.
5. Solve for the unknown velocity components.
6. Combine them: speed $=\sqrt{v_x^2+v_y^2}$, direction from $\tan\theta=v_y/v_x$ with the correct quadrant.

## Key terms

| Term | Meaning |
| --- | --- |
| Linear momentum | The vector $m\mathbf{v}$ of a body, measured in kg m s$^{-1}$. |
| Impulse | The vector $Ft=m\mathbf{v}-m\mathbf{u}$; the area under a force–time graph; measured in N s. |
| Change in momentum | $m\mathbf{v}-m\mathbf{u}$ for a single body. |
| Conservation of momentum | Total momentum of a system is constant when no external resultant force acts. |
| Isolated system | A system on which no external resultant force acts. |
| Internal forces | Forces between bodies of the system; equal and opposite pairs by Newton's third law. |
| External force | A force from outside the system, such as friction or a wall's reaction; it changes total momentum. |
| Positive direction | The direction chosen as $+$, written down before signs are used. |
| Coalesce | Stick together after colliding, so they share one common velocity. |
| Vector component | The part of a vector in a chosen direction, for example $v_x$ and $v_y$. |
| Variable force | A force that changes with time; its impulse is $\int F\,dt$. |
| Newton's third law | For every force there is an equal and opposite force on another body. |

## Worked examples

### Example 1: two particles moving towards each other (6 marks)

Particles $A$ ($2\,\text{kg}$) and $B$ ($3\,\text{kg}$) move towards each other with speeds $4\,\text{m s}^{-1}$ and $2\,\text{m s}^{-1}$. They collide directly with coefficient of restitution $e=\frac12$. Find their velocities after the collision.

1. Take right as positive. $A$ moves right and $B$ moves left, so $u_A=4$ and $u_B=-2$ m s$^{-1}$ (B1).
2. Conservation of momentum: $2(4)+3(-2)=2v_A+3v_B$, so $8-6=2v_A+3v_B$, that is $2v_A+3v_B=2$ (M1, A1).
3. Newton's law of restitution: $v_B-v_A=e(u_A-u_B)=\frac12(4-(-2))=3$ (M1).
4. Substitute $v_B=v_A+3$: $2v_A+3(v_A+3)=2$, so $5v_A=-7$ and $v_A=-1.4$ (M1).
5. Then $v_B=-1.4+3=1.6$ (A1).
6. Check: after momentum $=2(-1.4)+3(1.6)=-2.8+4.8=2$, the same as before, and separation $=1.6-(-1.4)=3=\frac12\times6$. So $A$ moves left at $1.4\,\text{m s}^{-1}$ and $B$ moves right at $1.6\,\text{m s}^{-1}$.

### Example 2: particles that stick together, and impulse (6 marks)

Particle $A$ ($5\,\text{kg}$) moving east at $3\,\text{m s}^{-1}$ collides with particle $B$ ($3\,\text{kg}$) at rest. They coalesce. Find their common velocity and the impulse on $B$.

1. Take east as positive. Conservation: $5(3)+3(0)=(5+3)v$ (M1).
2. $15=8v$, so $v=1.875\,\text{m s}^{-1}$ east (A1).
3. Impulse on $B$ equals its change in momentum: $J_B=m_Bv-m_Bu_B=3(1.875)-0$ (M1).
4. $J_B=5.625$ N s east (A1).
5. Impulse on $A$: $5(1.875-3)=-5.625$ N s, that is $5.625$ N s west (M1).
6. The two impulses are equal in size and opposite in direction, as Newton's third law requires (A1).

### Example 3: a collision in two dimensions (6 marks)

Particle $A$ ($3\,\text{kg}$) moves with velocity $4\mathbf{i}$ m s$^{-1}$ and collides with particle $B$ ($2\,\text{kg}$), which is at rest. After the collision $A$ has velocity $(2\mathbf{i}+2\mathbf{j})$ m s$^{-1}$. Find $B$'s velocity after the collision, and its speed and direction.

1. Momentum before: $3(4\mathbf{i})+0=12\mathbf{i}$ kg m s$^{-1}$ (B1).
2. Momentum after: $3(2\mathbf{i}+2\mathbf{j})+2\mathbf{v}_B=6\mathbf{i}+6\mathbf{j}+2\mathbf{v}_B$ (M1).
3. Conservation in $\mathbf{i}$: $12=6+2v_{Bx}$, so $v_{Bx}=3$ (M1, A1).
4. Conservation in $\mathbf{j}$: $0=6+2v_{By}$, so $v_{By}=-3$ (M1).
5. Hence $\mathbf{v}_B=(3\mathbf{i}-3\mathbf{j})$ m s$^{-1}$ (A1).
6. Speed $=\sqrt{3^2+(-3)^2}=3\sqrt2\approx4.24\,\text{m s}^{-1}$; the direction is $45^\circ$ below the $\mathbf{i}$ direction, that is south-east.

### Example 4: impulse of a variable force (4 marks)

A constant-direction force $F=6t$ N acts on a particle of mass $3\,\text{kg}$, initially at rest, from $t=0$ to $t=2$ s. Find the impulse and the final speed.

1. Impulse $=\int_0^2 6t\,dt$ (M1).
2. Integrate: $\left[3t^2\right]_0^2=3(4)-0=12$ N s (A1).
3. Impulse equals change in momentum: $12=3v-0$ (M1).
4. So $v=4\,\text{m s}^{-1}$ (A1).

## Exam technique and mark-scheme wording

- **"State the principle of conservation of momentum."** Write: "If no external resultant force acts on a system, the total momentum of the system remains constant." Mentioning internal forces cancelling (Newton's third law) gives extra credit in explanation marks.
- **Start every solution with the direction convention**: "Taking the positive direction to the right ...". The first mark in most collision questions is for correct signs in the momentum equation.
- **"By conservation of momentum"** is the required phrase before the equation. In two dimensions write two equations and label them, for example "(i-direction)" and "(j-direction)".
- **Impulse questions**: use $J=mv-mu$ with signs, then state the direction or say "magnitude". An answer "$5.625$ N s" without direction can lose a mark if the question asks for the impulse.
- **Newton's third law pair**: "the impulse on $A$ is equal and opposite to the impulse on $B$".
- **Units**: kg m s$^{-1}$ or N s for momentum and impulse; m s$^{-1}$ for velocity. Speeds are never negative; a negative velocity means motion in the negative direction.
- **Do not accept** "momentum = mass × speed" in a question that requires direction; use velocity.
- AO2/AO3 wording: "The total momentum is conserved because the only forces during the collision are internal"; "The particle rebounds because $v_A<0$".

## Common examiner mistakes

1. Not choosing a positive direction and then giving the wrong signs. Correct: state the positive direction first, then write $u_B=-2$ for a particle moving the other way.
2. Using speeds in place of velocities in the momentum equation. Correct: momentum uses velocity with sign, or vector components.
3. Giving impulse as $mu-mv$. Correct: $J=mv-mu$ (final minus initial momentum).
4. Assuming kinetic energy is conserved in every collision. Correct: energy is conserved only in a perfectly elastic collision; in general momentum alone is used.
5. Using one scalar equation in a two-dimensional collision. Correct: apply conservation separately in the $\mathbf{i}$ and $\mathbf{j}$ directions.
6. Applying conservation to a collision with a wall or the ground and forgetting the external impulse. Correct: the wall or ground supplies an external impulse; total momentum of the particle and the Earth is conserved, not that of the particle alone.
7. Treating impulse as a scalar and giving no direction. Correct: impulse is a vector; state its direction or say "magnitude".
8. Forgetting the initial momentum of a particle described as "at rest" is zero, or adding masses wrongly when particles coalesce. Correct: when they stick, the combined mass moves with one common velocity.

## Self-check quiz

1. Define linear momentum and impulse, and give the unit of each. State whether each is a scalar or a vector.
2. Particle $P$ ($3\,\text{kg}$) moving east at $4\,\text{m s}^{-1}$ collides with particle $Q$ ($2\,\text{kg}$) at rest. They coalesce. Find their common velocity.
3. In question 2, find the impulse on $Q$, giving its direction.
4. Particle $A$ ($2\,\text{kg}$) moves east at $6\,\text{m s}^{-1}$ and particle $B$ ($4\,\text{kg}$) moves west at $2\,\text{m s}^{-1}$. Taking east as positive, find the total momentum of the system.
5. A $2\,\text{kg}$ particle has velocity $3\mathbf{i}-4\mathbf{j}$ m s$^{-1}$. Find the size of its momentum.
6. Particle $A$ ($3\,\text{kg}$) has velocity $4\mathbf{i}$ m s$^{-1}$ and collides with particle $B$ ($2\,\text{kg}$) at rest. Afterwards $A$ has velocity $2\mathbf{i}+2\mathbf{j}$ m s$^{-1}$. Find the velocity of $B$.
7. In question 6, find the speed of $B$ and the direction in which it moves.
8. A force $F=6t$ N acts on a $3\,\text{kg}$ particle at rest from $t=0$ to $t=2$ s. Find the impulse and the speed of the particle at $t=2$ s.

```youtube
id: 8SZkN1bwXNo
title: OCR MEI Mechanics Minor E: Collisions: 02 Conservation of Linear Momentum
channel: TLMaths
```

## Self-check answers

1. Momentum $=m\mathbf{v}$, a vector in the direction of the velocity, unit kg m s$^{-1}$ (B1). Impulse $=$ force × time $=$ change in momentum, a vector in the direction of the force, unit N s (B1).
2. East positive: $3(4)+2(0)=(3+2)v$, so $v=\dfrac{12}{5}=2.4\,\text{m s}^{-1}$ east (M1, A1).
3. $J=2(2.4-0)=4.8$ N s east (M1, A1).
4. Total momentum $=2(6)+4(-2)=12-8=4$ kg m s$^{-1}$ east (M1, A1).
5. $|\mathbf{v}|=\sqrt{3^2+(-4)^2}=5$, so size of momentum $=2\times5=10$ kg m s$^{-1}$ (M1, A1).
6. $\mathbf{i}$: $12=6+2v_{Bx}$ gives $v_{Bx}=3$; $\mathbf{j}$: $0=6+2v_{By}$ gives $v_{By}=-3$; so $\mathbf{v}_B=3\mathbf{i}-3\mathbf{j}$ m s$^{-1}$ (M1, A1, A1).
7. Speed $=\sqrt{3^2+3^2}=3\sqrt2\approx4.24\,\text{m s}^{-1}$; direction $45^\circ$ below the positive $\mathbf{i}$ direction (south-east) (M1, A1).
8. $J=\int_0^2 6t\,dt=\left[3t^2\right]_0^2=12$ N s (M1, A1); $12=3v$ so $v=4\,\text{m s}^{-1}$ (M1, A1).
