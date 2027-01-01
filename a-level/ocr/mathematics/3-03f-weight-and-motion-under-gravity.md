**Specification:** OCR A Level Mathematics A H240 — 3.03f Weight and motion under gravity (Forces and Newton's laws).

## What you need to know

**Analogy:** if you drop a stone and an apple at the same moment, they reach the floor together. Gravity gives every falling body the same acceleration; the heavier body has more pull, but also more mass to move, and the two effects cancel.

### Weight and mass

- **Mass** $m$ is the amount of matter in a body, measured in **kilograms (kg)**. It does not change with location.
- **Weight** $W$ is the gravitational **force** on the body, measured in **newtons (N)**, acting **vertically downwards**:

$$W=mg.$$

Here $g$ is the acceleration due to gravity, about $9.8\ \text{m/s}^2$ near the Earth's surface. Weight is a force, so it appears on force diagrams and in $F=ma$ equations. Mass is not a force and never appears as an arrow.

### Free fall

For a body falling with no forces other than its weight (no air resistance, no string):

$$F_{\text{net}}=mg=ma \quad \Rightarrow \quad a=g.$$

Every body in free fall has acceleration $g$ downwards, whatever its mass. Taking **downwards as positive**, the constant-acceleration equations are

$$v=u+gt, \qquad s=ut+\frac12gt^2, \qquad v^2=u^2+2gs, \qquad s=\frac{(u+v)t}{2}.$$

Here $u$ is the initial velocity in m/s (positive downwards), $v$ the final velocity, $s$ the displacement in m, $t$ the time in s.

If the body is thrown **upwards**, take upwards as positive: then $a=-g$ in the equations. At the highest point $v=0$ but the acceleration is still $g$ downwards.

### Bodies in lifts and on cables

For a body inside a lift, or hanging from a cable, there are two vertical forces: the weight $mg$ downwards and the contact force or tension $T$ upwards. With upwards positive:

$$T-mg=ma \quad \Rightarrow \quad T=m(g+a).$$

With downwards positive (lift accelerating down at $a$):

$$mg-T=ma \quad \Rightarrow \quad T=m(g-a).$$

$T$ is the **apparent weight** in N: the reading of a scale under your feet or the tension in a cable. At rest or at constant speed, $a=0$ and $T=mg$.

### Moving vertically under gravity with another force

If a body is thrown up, or a ball is moving under gravity alone, the only force is its weight, so the resultant is $mg$ downwards. If another vertical force acts (for example a lifting force $P$ or air resistance $R_a$), include it with a sign: with upwards positive, $P-R_a-mg=ma$.

### Modelling assumptions and limits

1. Air resistance is ignored; real falling bodies have a small force opposing motion, so the actual acceleration is slightly less than $g$.
2. $g$ is taken as constant; it decreases slightly with height above the Earth.
3. Bodies are treated as particles, so no rotation is considered.
4. Near the Earth's surface these errors are small, so the model predicts motion well.

## Key terms

| Term | Meaning |
|---|---|
| Mass | Amount of matter in kg; unchanged with location. |
| Weight | Gravitational force $W=mg$ in N, acting vertically downwards. |
| $g$ | Acceleration due to gravity, about $9.8\ \text{m/s}^2$ near Earth's surface. |
| Free fall | Motion under gravity alone, so $a=g$ downwards. |
| Apparent weight | Contact force or tension supporting a body, which may differ from $mg$. |
| Vertical motion | Motion along a vertical straight line. |
| Particle model | A body modelled as a point mass. |
| Air resistance | Opposite force from the air on a moving body, ignored in the basic model. |
| Greatest height | Highest point of vertical motion, where the velocity is zero. |
| Tension $T$ | Upward pull in a cable or string supporting a body. |
| Lift problem | Body in a lift accelerating vertically, so the normal reaction differs from the weight. |
| $W=mg$ | Weight formula; $g=9.8\ \text{m/s}^2$ unless stated. |

## Worked examples

### Example 1: finding a weight

A parcel has mass $5\ \text{kg}$. Find its weight using $g=9.8\ \text{m/s}^2$, and state its mass on the Moon.

1. $W=mg=5\times 9.8$ (M1).
2. $W=49\ \text{N}$ (A1).
3. Mass stays $5\ \text{kg}$: mass does not change with location (B1).

### Example 2: ball thrown vertically upwards

A ball is thrown vertically upwards from the ground at $14.7\ \text{m/s}$. Find the greatest height and the time taken to reach it. Ignore air resistance.

1. Take upwards as positive; $a=-9.8\ \text{m/s}^2$, $v=0$ at the highest point. (B1)
2. At the top: $0=14.7-9.8t$, so $t=\dfrac{14.7}{9.8}=1.5\ \text{s}$ (M1, A1).
3. $s=ut+\dfrac12at^2=14.7\times 1.5-\dfrac12\times 9.8\times 1.5^2$ (M1).
4. $s=22.05-11.025=11.025\approx 11.0\ \text{m}$ to 3 s.f. (A1).
5. (Check with $v^2=u^2+2as$: $0=14.7^2-2\times 9.8s$ gives $s=11.0\ \text{m}$.)

### Example 3: person in a lift accelerating downwards

A lift accelerates downwards at $2.0\ \text{m/s}^2$. A person of mass $80\ \text{kg}$ stands on the floor. Find the normal reaction on the person. Use $g=9.8\ \text{m/s}^2$.

1. Take downwards as positive. Forces: weight $80g$ down, reaction $R$ up. (M1)
2. $80g-R=80\times 2.0$ (M1, A1).
3. $R=80(9.8-2.0)=80\times 7.8$ (M1).
4. $R=624\ \text{N}$ (A1).
5. $R<mg=784\ \text{N}$, so the person feels lighter, as in a lift starting downwards.

### Example 4: ball dropped from rest

A ball of mass $0.5\ \text{kg}$ is dropped from rest from a height of $20\ \text{m}$. Find its speed as it hits the ground. Ignore air resistance.

1. Take downwards as positive: $a=9.8\ \text{m/s}^2$, $u=0$, $s=20\ \text{m}$. The mass does not matter. (B1)
2. $v^2=u^2+2as=0+2\times 9.8\times 20$ (M1).
3. $v^2=392$, so $v=\sqrt{392}=19.8\ \text{m/s}$ to 3 s.f. (A1).
4. The speed is $19.8\ \text{m/s}$ downwards; the mass cancelled, so a heavier ball has the same speed.

## Exam technique and mark-scheme wording

- Write the weight as $mg$ first: examiners look for the weight on the force diagram as $mg$ or $mg$ with a value, drawn vertically downwards.
- Mark-scheme wording for a lift: "M1 for $R-mg=ma$ (or $mg-R=ma$) with consistent signs; A1 for the value of $R$ in N".
- "Do not accept $R=mg$" when the lift accelerates: the apparent weight differs from the real weight.
- For vertical projection, state the sign convention. Writing $a=9.8$ with upwards positive loses the accuracy mark.
- "Find the greatest height" requires $v=0$ at the top; examiners check for this condition.
- If a question says "ignore air resistance", say nothing about it; if it asks to "comment on the model", name air resistance as the missing force, which reduces the acceleration.
- Give answers to 3 s.f. with units.

## Common examiner mistakes

1. Treating weight as mass: "the weight is $5\ \text{kg}$". Correct: mass $5\ \text{kg}$, weight $49\ \text{N}$.
2. Writing $W=m$ or $W=mg$ with $g=10$ when the question says $9.8$. Correct: use the given value of $g$.
3. Saying the acceleration is zero at the highest point of a throw. Correct: the velocity is zero there, but the acceleration is still $9.8\ \text{m/s}^2$ downwards.
4. Mixing up signs: using $a=+9.8$ when upwards is positive. Correct: $a=-9.8\ \text{m/s}^2$ for upwards positive.
5. Writing $R=mg$ for a person in an accelerating lift. Correct: $R-mg=ma$ or $mg-R=ma$.
6. Claiming a heavier object falls faster. Correct: in free fall both have acceleration $g$; the mass cancels.
7. Forgetting the unit N on a reaction and giving only the number. Correct: give the value in N to 3 s.f.

## Self-check quiz

1. State the difference between mass and weight, with units.
2. Find the weight of a $7.5\ \text{kg}$ bag using $g=9.8\ \text{m/s}^2$.
3. A ball is thrown vertically upwards at $19.6\ \text{m/s}$. Find the greatest height it reaches ($g=9.8\ \text{m/s}^2$).
4. A lift accelerates upwards at $1.8\ \text{m/s}^2$. A $65\ \text{kg}$ person stands on a scale in the lift. Find the reading of the scale in N.
5. A stone is dropped from rest from a cliff and takes $3.0\ \text{s}$ to reach the bottom. Find the height of the cliff.
6. A lift descends at a constant speed of $4\ \text{m/s}$. State the normal reaction on a $50\ \text{kg}$ person in it.
7. Explain why the mass of a ball does not affect its acceleration when it falls freely.
8. A ball is dropped from rest from $45\ \text{m}$. Find its speed just before impact ($g=9.8\ \text{m/s}^2$).

```youtube
id: r604qVfIo6w
title: Vertical Motion under Gravity : ExamSolutions Maths Revision Videos
channel: ExamSolutions
```

## Self-check answers

1. Mass is the amount of matter in kg and does not change with location (1). Weight is the gravitational force $W=mg$ in N, acting downwards, and changes with $g$ (1).
2. $W=7.5\times 9.8=73.5\ \text{N}$ (M1, A1).
3. $0=19.6^2-2\times 9.8\times s$ (M1): $s=\dfrac{384.16}{19.6}=19.6\ \text{m}$ (A1). (Or $t=2.0\ \text{s}$, $s=19.6\ \text{m}$ from $s=ut-\frac12gt^2$.)
4. $R-65g=65\times 1.8$ (M1): $R=65(9.8+1.8)=754\ \text{N}$ (A1).
5. $s=\dfrac12\times 9.8\times 3.0^2$ (M1) $=44.1\ \text{m}$ (A1).
6. Constant speed means $a=0$, so $R=mg=50\times 9.8=490\ \text{N}$ (M1, A1).
7. Weight $=mg$ gives $ma=mg$, so $a=g$; the mass cancels (1). Every body falls with the same acceleration when air resistance is ignored (1).
8. $v^2=0+2\times 9.8\times 45=882$ (M1), so $v=\sqrt{882}=29.7\ \text{m/s}$ (A1).
