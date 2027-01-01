**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MB2.

## What you need to know

When two bodies collide, momentum is always conserved, but kinetic energy may be lost. **Newton's experimental law of restitution** measures how bouncy the collision is.

**Analogy:** a tennis ball and a lump of clay dropped on the same floor. The clay stops dead: approach speed is turned into separation speed zero. The tennis ball bounces back almost as fast as it arrived. The coefficient of restitution is the score out of one: 0 for clay, close to 1 for the tennis ball.

### 1. Newton's experimental law

For two particles colliding directly, along the line joining their centres:

$$e=\frac{\text{speed of separation}}{\text{speed of approach}}=\frac{v_2-v_1}{u_1-u_2},$$

where:

- $u_1$, $u_2$ are the velocities just before the collision,
- $v_1$, $v_2$ are the velocities just after the collision,
- both are measured **in the same positive direction** along the line of centres,
- $e$ is the **coefficient of restitution** of the two bodies.

The speeds of approach and separation are both taken positive, so $v_2-v_1$ is the speed of separation when the particles move apart, and $u_1-u_2$ is the speed of approach when particle 1 is behind particle 2.

### 2. What values of $e$ mean

- $0\le e\le1$ for every real collision.
- $e=1$: **perfectly elastic**. Speed of separation equals speed of approach; kinetic energy is conserved.
- $0<e<1$: **partly elastic**. The particles separate more slowly than they approached, so kinetic energy is lost to sound, heat and deformation.
- $e=0$: **perfectly inelastic**. Speed of separation is zero, so the particles **coalesce** and move with a common velocity.
- $e$ is dimensionless (a ratio of two speeds) and is a property of the pair of materials, not of the masses.

### 3. Direct collisions: numbered method

A **direct collision** is one in which the velocities of both particles lie along the line of centres (for example two spheres on a smooth horizontal table, moving along the line joining their centres).

1. Sketch the particles before and after the collision, with arrows for velocities.
2. Choose a positive direction along the line of centres and write it down.
3. Write the momentum equation: $m_1u_1+m_2u_2=m_1v_1+m_2v_2$, with signs.
4. Write Newton's law of restitution: $v_2-v_1=e(u_1-u_2)$, with signs.
5. Solve the two simultaneous equations for $v_1$ and $v_2$.
6. State the speed and direction of each particle; a negative velocity means motion in the negative direction.
7. Check: momentum before equals momentum after, and the separation speed is $e$ times the approach speed. Also check $0\le e\le1$.
8. If asked, find kinetic energy lost: $KE_{\text{before}}-KE_{\text{after}}$, where $KE=\frac12 mu^2+\frac12 m'u'^2$.

### 4. Impact with a fixed smooth surface

A fixed smooth wall or floor exerts an impulse **perpendicular to the surface only** (smooth means no friction along the surface). Resolve the velocity into:

- the component **perpendicular** to the surface (normal component): this reverses direction and is multiplied by $e$:
$$v_\perp=-e\,u_\perp$$
where $u_\perp$ is the component into the surface and $v_\perp$ the component away from it;
- the component **parallel** to the surface (tangential component): this is unchanged:
$$v_\parallel=u_\parallel.$$

For a ball hitting a horizontal floor with velocity $u_x\mathbf{i}+u_y\mathbf{j}$ where $\mathbf{j}$ is upwards and $u_y<0$: after the impact $\mathbf{v}=u_x\mathbf{i}-e\,u_y\mathbf{j}$.

The wall or floor supplies an **external impulse**, so momentum of the ball alone is not conserved: the impulse on the ball is found from $J=m(v-u)$.

### 5. Oblique impact and the angle of rebound

For impact with a smooth horizontal floor, let $\theta$ be the angle between the velocity and the floor before impact and $\theta'$ the angle after. Then:

- $u_x=u\cos\theta$, $u_y=u\sin\theta$,
- $v_x=u\cos\theta$, $v_y=e\,u\sin\theta$,
- $\tan\theta'=\dfrac{v_y}{v_x}=e\tan\theta$.

So $e=\dfrac{\tan\theta'}{\tan\theta}$. The same method works for a smooth fixed inclined plane, with angles measured to the plane.

## Key terms

| Term | Meaning |
| --- | --- |
| Coefficient of restitution $e$ | The ratio (speed of separation)/(speed of approach) along the line of centres; $0\le e\le1$; dimensionless. |
| Direct collision | A collision in which all velocities lie along the line of centres. |
| Line of centres | The line joining the centres of two colliding spheres; the direction of the impulse between them. |
| Approach speed | $u_1-u_2$, the rate at which the particles close up before impact (positive). |
| Separation speed | $v_2-v_1$, the rate at which the particles move apart after impact (positive). |
| Perfectly elastic | $e=1$; kinetic energy is conserved. |
| Perfectly inelastic | $e=0$; the particles coalesce with a common velocity. |
| Smooth surface | A surface that exerts no force parallel to itself; tangential velocity is unchanged. |
| Normal component | The part of the velocity perpendicular to the surface; this satisfies $v_\perp=-e\,u_\perp$. |
| Tangential component | The part of the velocity parallel to the surface; unchanged by impact with a smooth surface. |
| Oblique impact | Impact at an angle, not along the normal to the surface. |
| External impulse | The impulse from a wall, floor or the ground, which changes the momentum of the ball alone. |

## Worked examples

### Example 1: direct collision and energy lost (8 marks)

Particles $A$ ($2\,\text{kg}$) and $B$ ($3\,\text{kg}$) move towards each other with speeds $4\,\text{m s}^{-1}$ and $2\,\text{m s}^{-1}$. They collide directly with $e=\frac12$. Find their velocities after the collision and the kinetic energy lost.

1. Take right as positive: $u_A=4$, $u_B=-2$ m s$^{-1}$ (B1).
2. Conservation: $2(4)+3(-2)=2v_A+3v_B$, so $2v_A+3v_B=2$ (M1, A1).
3. Restitution: $v_B-v_A=\frac12(4-(-2))=3$ (M1).
4. Substitute $v_B=v_A+3$: $5v_A+9=2$, so $v_A=-1.4$ and $v_B=1.6$ (M1, A1).
5. Kinetic energy before: $\frac12(2)(4^2)+\frac12(3)(2^2)=16+6=22$ J (M1).
6. Kinetic energy after: $\frac12(2)(1.4^2)+\frac12(3)(1.6^2)=1.96+3.84=5.8$ J.
7. Energy lost $=22-5.8=16.2$ J. So $A$ rebounds at $1.4\,\text{m s}^{-1}$ to the left and $B$ moves right at $1.6\,\text{m s}^{-1}$ (A1).

### Example 2: finding $e$ from the velocities (5 marks)

Particle $A$ ($1\,\text{kg}$) moving east at $4\,\text{m s}^{-1}$ collides directly with particle $B$ ($3\,\text{kg}$) at rest. After the collision $A$ moves west at $0.5\,\text{m s}^{-1}$. Find the velocity of $B$ and the value of $e$.

1. East positive: $u_A=4$, $u_B=0$, $v_A=-0.5$ m s$^{-1}$ (B1).
2. Conservation: $1(4)+3(0)=1(-0.5)+3v_B$ (M1).
3. $4=-0.5+3v_B$, so $v_B=1.5\,\text{m s}^{-1}$ east (A1).
4. Speed of approach $=u_A-u_B=4-0=4$; speed of separation $=v_B-v_A=1.5-(-0.5)=2$ (M1).
5. $e=\dfrac{2}{4}=0.5$ (A1).

### Example 3: ball rebounding from a wall (6 marks)

A ball of mass $0.2\,\text{kg}$ hits a fixed smooth vertical wall horizontally at $8\,\text{m s}^{-1}$ and rebounds at $3\,\text{m s}^{-1}$. Find $e$, the impulse on the ball and the kinetic energy lost.

1. The normal component reverses, so $v=-e u$ in magnitude: $e=\dfrac{\text{rebound speed}}{\text{impact speed}}=\dfrac{3}{8}=0.375$ (M1, A1).
2. Take the direction away from the wall as positive: $u=-8$, $v=+3$ m s$^{-1}$ (M1).
3. Impulse $=m(v-u)=0.2(3-(-8))=0.2\times11=2.2$ N s, directed away from the wall (M1, A1).
4. Kinetic energy lost $=\frac12(0.2)(8^2)-\frac12(0.2)(3^2)=6.4-0.9=5.5$ J (A1).

### Example 4: oblique impact with a smooth floor (5 marks)

A particle hits a smooth horizontal floor with velocity $(4\mathbf{i}-6\mathbf{j})$ m s$^{-1}$, where $\mathbf{j}$ is vertically upwards. The coefficient of restitution is $e=\frac12$. Find the velocity and speed after impact, and the angle of rebound to the floor.

1. The floor is smooth, so the horizontal component is unchanged: $v_x=4$ m s$^{-1}$ (B1).
2. The vertical component reverses and is multiplied by $e$: $v_y=-e\,u_y=-\frac12(-6)=3$ m s$^{-1}$ (M1, A1).
3. So $\mathbf{v}=(4\mathbf{i}+3\mathbf{j})$ m s$^{-1}$ (A1).
4. Speed $=\sqrt{4^2+3^2}=5$ m s$^{-1}$; $\tan\theta'=3/4$, so $\theta'=36.9^\circ$ to the floor (M1).
5. Check: before $\tan\theta=6/4=1.5$ and $e\tan\theta=0.75=\tan\theta'$.

## Exam technique and mark-scheme wording

- **"State Newton's law of restitution."** Write it as an equation: "for two colliding particles, the speed of separation is $e$ times the speed of approach along the line of centres, so $v_2-v_1=e(u_1-u_2)$ with all velocities measured in the same direction."
- The standard mark pattern for a direct collision is: one mark for the correct momentum equation with signs, one for the correct restitution equation, method marks for solving the simultaneous equations and accuracy marks for both velocities.
- **Always state a positive direction** and the signs of $u_A$, $u_B$ before substituting. A collision where the particles move towards each other has one negative initial velocity.
- **"Find the kinetic energy lost"**: compute $KE$ before and after, state "loss $=$ ... J" and note that energy is lost because $e<1$ (by the work–energy idea, $\Delta KE=\frac12\dfrac{m_1m_2}{m_1+m_2}(1-e^2)(u_1-u_2)^2$ for a direct collision).
- **Fixed smooth surface**: write "the component of velocity perpendicular to the wall is reversed and multiplied by $e$; the component parallel to the wall is unchanged". Then use $J=m(v-u)$, stating the direction of the impulse.
- **"Show that the particle rebounds"**: show the computed velocity is negative (opposite to the positive direction) or that $v=-eu$.
- **Do not accept** speeds used in place of velocities in the restitution equation. **Allow** either $v_2-v_1=e(u_1-u_2)$ or the equivalent $\text{separation}=e\times\text{approach}$ with correct numbers.
- A feasibility check earns credit in AO2: $0\le e\le1$. If a calculation gives $e>1$, look for a sign error.

## Common examiner mistakes

1. Using speeds in the restitution equation instead of signed velocities measured in the same direction. Correct: $v_2-v_1=e(u_1-u_2)$ with one negative $u$ when the particles approach each other.
2. Writing the law upside down as $e=\dfrac{\text{approach}}{\text{separation}}$. Correct: $e=\dfrac{\text{separation}}{\text{approach}}$, so for the collision in Example 1, $e=\dfrac{3}{6}=\dfrac12$.
3. Applying $e$ to the tangential component at a surface. Correct: only the normal component satisfies $v_\perp=-e\,u_\perp$; the tangential component is unchanged for a smooth surface.
4. Assuming kinetic energy is conserved for $e<1$. Correct: kinetic energy is lost unless $e=1$.
5. Using $v=-u$ for a wall regardless of $e$. Correct: $v_\perp=-e\,u_\perp$; for $e=0.375$ a ball arriving at 8 m s$^{-1}$ rebounds at 3 m s$^{-1}$.
6. Trying to conserve momentum of the ball alone when it hits the wall or ground. Correct: the wall or floor supplies an external impulse; use $J=m(v-u)$ to find it.
7. Sign errors when one particle is moving in the negative direction: writing $u_1-u_2$ with the wrong sign. Correct: both velocities in the same positive direction; approach speed must come out positive.
8. Mixing up which particle is $1$ and which is $2$ halfway through the working. Correct: label the particles on the diagram and keep the labels fixed.

## Self-check quiz

1. State Newton's law of restitution for two particles in a direct collision.
2. What do $e=1$ and $e=0$ mean for a collision? What happens to kinetic energy in each case?
3. Particle $A$ ($3\,\text{kg}$) moves east at $5\,\text{m s}^{-1}$ and collides directly with particle $B$ ($2\,\text{kg}$) at rest. Given $e=0.6$, find the velocities after the collision.
4. In question 3, find the kinetic energy lost in the collision.
5. A ball of mass $0.2\,\text{kg}$ hits a fixed smooth wall horizontally at $8\,\text{m s}^{-1}$ and rebounds at $3\,\text{m s}^{-1}$. Find $e$ and the magnitude of the impulse on the ball.
6. A ball of mass $0.5\,\text{kg}$ hits a fixed smooth wall horizontally at $15\,\text{m s}^{-1}$ with $e=0.6$. Find the impulse on the ball, stating its direction.
7. A particle hits a smooth horizontal floor with velocity $(6\mathbf{i}-8\mathbf{j})$ m s$^{-1}$, with $\mathbf{j}$ upwards, and $e=0.25$. Find its velocity and speed after impact.
8. For impact with a smooth horizontal floor, show that $e=\dfrac{\tan\theta'}{\tan\theta}$, where $\theta$ and $\theta'$ are the angles the velocity makes with the floor before and after impact.

```youtube
id: GUYY58PpoaY
title: OCR MEI Mechanics Minor E: Collisions: 10 The Coefficient of Restitution
channel: TLMaths
```

```youtube
id: dx__fwr2jQM
title: OCR MEI Mechanics Minor E: Collisions: 18 Hitting a Wall Example
channel: TLMaths
```

## Self-check answers

1. For two particles in direct collision: $v_2-v_1=e(u_1-u_2)$, the speed of separation equals $e$ times the speed of approach, all velocities measured along the line of centres in the same positive direction (B1, B1).
2. $e=1$: perfectly elastic; kinetic energy is conserved. $e=0$: perfectly inelastic; the particles coalesce and move with a common velocity; this is the greatest kinetic energy loss possible in the collision (B1, B1).
3. East positive: momentum $3(5)=3v_A+2v_B$ gives $15=3v_A+2v_B$ (M1). Restitution: $v_B-v_A=0.6(5-0)=3$ (M1). Substitute $v_B=v_A+3$: $15=3v_A+2v_A+6$, so $v_A=1.8$ and $v_B=4.8$ m s$^{-1}$ east (A1, A1).
4. Before: $\frac12(3)(5^2)=37.5$ J. After: $\frac12(3)(1.8^2)+\frac12(2)(4.8^2)=4.86+23.04=27.9$ J (M1). Loss $=37.5-27.9=9.6$ J (A1).
5. $e=3/8=0.375$ (M1, A1). Taking away from the wall as positive: $J=0.2(3-(-8))=2.2$ N s (M1, A1).
6. Rebound speed $=0.6\times15=9$ m s$^{-1}$ (M1). Impulse magnitude $=0.5(9+15)=12$ N s, directed away from the wall (M1, A1).
7. Horizontal unchanged: $v_x=6$ m s$^{-1}$ (B1). Vertical: $v_y=-0.25(-8)=2$ m s$^{-1}$ (M1). $\mathbf{v}=(6\mathbf{i}+2\mathbf{j})$ m s$^{-1}$ (A1); speed $=\sqrt{36+4}=2\sqrt{10}\approx6.32$ m s$^{-1}$ (A1).
8. Before: horizontal component $u\cos\theta$, vertical component $u\sin\theta$ (B1). After: horizontal unchanged $u\cos\theta$, vertical $e\,u\sin\theta$ (M1). So $\tan\theta'=\dfrac{e\,u\sin\theta}{u\cos\theta}=e\tan\theta$, giving $e=\dfrac{\tan\theta'}{\tan\theta}$ (M1, A1).
