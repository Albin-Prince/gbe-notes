**Specification:** AQA A-Level Mathematics 7357 — 3.17–3.20 Mechanics, Q3.

## What you need to know

**Analogy:** a car with cruise control set to change its speed evenly. Every second its speed goes up by the same amount. Because the change is steady, you can work out the speed and the distance from just a few simple equations.

**Constant acceleration** means the acceleration $a$ does not change during the motion (or stays constant in each separate stage). For motion in a straight line we use five quantities, often called **suvat**:

- $s$ = displacement from the starting point (m)
- $u$ = initial velocity (m\,s$^{-1}$)
- $v$ = final velocity (m\,s$^{-1}$)
- $a$ = acceleration (m\,s$^{-2}$)
- $t$ = time taken (s)

All five are vectors along the line of motion, so each carries a sign once you choose a positive direction.

### 1. The five constant acceleration formulae

For constant acceleration in a straight line:

$$v = u + at$$

$$s = ut + \frac12 at^2$$

$$v^2 = u^2 + 2as$$

$$s = \frac{u+v}{2}\,t$$

$$s = vt - \frac12 at^2$$

Each formula links four of the five quantities and leaves one out. The first leaves out $s$; the second leaves out $v$; the third leaves out $t$; the fourth leaves out $a$; the fifth leaves out $u$.

### 2. Method for a suvat problem

1. Draw a simple sketch of the motion and choose a positive direction.
2. Write down the five symbols and fill in what you know, with signs. Write a question mark beside the unknown.
3. Decide what you are asked for. Then choose the formula that **does not contain** the quantity you neither know nor need.
4. Substitute with signs, solve, and give the answer with units and direction if asked.
5. If acceleration changes, split the motion into stages. The final velocity of one stage is the initial velocity of the next, and the displacements add.

### 3. Motion under gravity

Near the Earth's surface a particle moving freely under gravity has constant acceleration of size $g$. Use $g=9.8$ m\,s$^{-2}$ unless the question tells you otherwise. If you take **up as positive**, then $a=-9.8$ m\,s$^{-2}$. If you take **down as positive**, then $a=+9.8$ m\,s$^{-2}$. "Dropped from rest" means $u=0$. At the highest point the velocity is zero for an instant, but the acceleration is still $9.8$ m\,s$^{-2}$ downwards.

### 4. Two dimensions and vectors

When the acceleration is a constant vector $\mathbf a$, resolve into two perpendicular directions and use the formulae separately in each direction. The two motions share the same time $t$:

$$\mathbf v = \mathbf u + \mathbf a t, \qquad \mathbf s = \mathbf u t + \frac12 \mathbf a t^2$$

For example, in projectile motion the horizontal acceleration is zero and the vertical acceleration is $-g$.

### 5. When the formulae do not apply

Use suvat only when the acceleration is constant (or piecewise constant over separate stages). If the acceleration depends on time or on position, use calculus instead, with $a=\frac{dv}{dt}$ and $v=\frac{ds}{dt}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Constant acceleration | Acceleration with the same size and direction throughout a stage |
| Initial velocity $u$ | Velocity at the start of the stage, signed |
| Final velocity $v$ | Velocity at the end of the stage, signed |
| Displacement $s$ | Change in position from the start of the stage, signed; units m |
| Time $t$ | Duration of the stage; units s |
| suvat | The five symbols $s,u,v,a,t$ and the formulae that link them |
| Deceleration | Negative acceleration; the size of velocity decreases |
| At rest | Velocity is zero at that instant |
| Dropped from rest | Starts with $u=0$ under gravity alone |
| Free fall | Motion under gravity only, with $a=g$ downwards |
| Stage | A part of the motion in which the acceleration is constant |
| Sign convention | Your chosen positive direction; every vector gets a sign from it |

## Worked examples

### Example 1: accelerating from rest (3 marks)

A car starts from rest and accelerates at $2.5$ m\,s$^{-2}$ for $8$ s. Find its final speed and the distance travelled.

1. Take the direction of motion as positive. Then $u=0$, $a=2.5$, $t=8$, and we need $v$ and $s$.
2. $v=u+at=0+2.5(8)=20$ m\,s$^{-1}$. (M1 A1)
3. $s=ut+\frac12 at^2=0(8)+\frac12(2.5)(8^2)=80$ m. (A1)

### Example 2: braking to rest (4 marks)

A car travelling at $30$ m\,s$^{-1}$ brakes uniformly and stops in $60$ m. Find its acceleration and the time taken.

1. Take the direction of motion as positive. Then $u=30$, $v=0$, $s=60$; the acceleration $a$ is unknown and $t$ is not wanted at first.
2. $v^2=u^2+2as$ gives $0=30^2+2a(60)$, so $120a=-900$ and $a=-7.5$ m\,s$^{-2}$. (M1 A1)
3. The acceleration is $-7.5$ m\,s$^{-2}$, so the deceleration is $7.5$ m\,s$^{-2}$.
4. $s=\frac{u+v}{2}t$ gives $60=\frac{30+0}{2}t=15t$, so $t=4$ s. (M1 A1)

### Example 3: two stages of motion (6 marks)

A train starts from rest and accelerates at $2$ m\,s$^{-2}$ until its speed is $16$ m\,s$^{-1}$. It then travels at this constant speed for $6$ s, then decelerates uniformly at $4$ m\,s$^{-2}$ until it stops. Find the total distance travelled and the total time.

1. Stage 1: $u=0$, $a=2$, $v=16$. From $v=u+at$, $t=8$ s. From $v^2=u^2+2as$, $256=4s$, so $s=64$ m. (M1 A1)
2. Stage 2: constant speed $16$ m\,s$^{-1}$ for $6$ s gives $s=16\times6=96$ m. (A1)
3. Stage 3: $u=16$, $v=0$, $a=-4$. From $v^2=u^2+2as$, $0=256-8s$, so $s=32$ m. From $v=u+at$, $0=16-4t$, so $t=4$ s. (M1 A1)
4. Total distance $=64+96+32=192$ m; total time $=8+6+4=18$ s. (A1)

### Example 4: vertical motion under gravity (4 marks)

A ball is thrown vertically upwards from the ground at $14$ m\,s$^{-1}$. Using $g=9.8$ m\,s$^{-2}$, find the greatest height, the time to reach it and the total time to return to the ground.

1. Take up as positive. Then $u=14$, $a=-9.8$, and at the highest point $v=0$.
2. $v^2=u^2+2as$: $0=14^2-19.6s$, so $s=\frac{196}{19.6}=10$ m. (M1 A1)
3. $v=u+at$: $0=14-9.8t$, so $t=\frac{14}{9.8}\approx1.43$ s. (A1)
4. By symmetry the time down equals the time up, so the total time is about $2.86$ s (or solve $s=0$ in $s=ut+\frac12 at^2$ for $t>0$). (A1)

## Exam technique and mark-scheme wording

- **Write the suvat list first.** A short "Take right as positive: $u=0$, $a=2.5$, $t=8$, find $v$" shows the marker your chosen values and earns the method mark even if the arithmetic slips.
- Name the equation you use, for example "using $v^2=u^2+2as$". The method mark is for choosing an equation that fits the data, not for the final number alone.
- Give a **sign** with a direction when asked, and state the direction in words, for example "$a=-7.5$ m\,s$^{-2}$, so a deceleration of $7.5$ m\,s$^{-2}$".
- If a question asks for "the distance travelled", check whether the direction reverses within a stage. If it does, split the stage, because suvat gives displacement, not total distance.
- For gravity, say which direction is positive and write $a=-9.8$ or $a=+9.8$ to match. Use $g=9.8$ unless the paper says otherwise.
- Keep accuracy to 3 significant figures unless asked for more, and do not round in the middle of a calculation.
- For multi-stage motion, state the link: "the final velocity of stage 1 is the initial velocity of stage 2".

## Common examiner mistakes

1. Using the formulae when acceleration is not constant. Correct: check the acceleration is constant in each stage; otherwise use calculus.
2. Mixing signs, for example taking up as positive but using $a=+9.8$. Correct: with up positive, $a=-9.8$.
3. Forgetting that at the highest point the velocity is zero only for an instant; the acceleration is still $9.8$ m\,s$^{-2}$ downwards.
4. Quoting suvat displacement as total distance when the particle reverses direction. Correct: split at the turning point and add the path lengths.
5. Using the wrong equation, for example trying $s=ut+\frac12at^2$ when $v$ and $a$ are known but $t$ is not. Correct: choose the equation that leaves out what you do not know.
6. Forgetting to convert units or quoting the wrong unit for acceleration (m\,s$^{-1}$ instead of m\,s$^{-2}$).
7. Rounding early, for example rounding $t=1.4286$ to $1.4$ before finding the total time. Correct: keep full accuracy until the final answer.
8. Treating the whole of a two-stage motion as one suvat calculation. Correct: apply the formulae separately to each stage and add the times and displacements.

## Self-check quiz

1. Name the five suvat symbols and their units.
2. Which suvat equation does not contain $s$?
3. A car slows uniformly from $20$ m\,s$^{-1}$ to rest in $5$ s. Find its acceleration.
4. A car starts from rest and reaches $24$ m\,s$^{-1}$ in $12$ s with constant acceleration. Find the distance travelled.
5. A stone is dropped from rest and falls for $3$ s. Using $g=9.8$ m\,s$^{-2}$, find its speed and the distance fallen.
6. A ball is thrown vertically upwards at $19.6$ m\,s$^{-1}$. Using $g=9.8$ m\,s$^{-2}$, find the time to its highest point and its greatest height.
7. When are the constant acceleration formulae not valid?
8. A particle moving at $4$ m\,s$^{-1}$ has constant acceleration $3$ m\,s$^{-2}$ for $5$ s. Find its final velocity and the distance travelled in that time.

```youtube
id: UFZjlwWd0Ww
title: Constant Acceleration Formulae - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

```youtube
id: EoPzhaLdSYo
title: A-Level Maths: Q3-01 [SUVAT: Deriving the Constant Acceleration Formulae]
channel: TLMaths
```

## Self-check answers

1. $s$ displacement (m), $u$ initial velocity (m\,s$^{-1}$), $v$ final velocity (m\,s$^{-1}$), $a$ acceleration (m\,s$^{-2}$), $t$ time (s). (1 mark)
2. $v=u+at$. (1 mark)
3. $0=20+a(5)$ gives $a=-4$ m\,s$^{-2}$ (a deceleration of $4$ m\,s$^{-2}$). (1 mark)
4. $s=\frac{u+v}{2}t=\frac{0+24}{2}(12)=144$ m. (1 mark)
5. $v=0+9.8(3)=29.4$ m\,s$^{-1}$; $s=0+\frac12(9.8)(3^2)=44.1$ m. (2 marks)
6. $0=19.6-9.8t$ gives $t=2$ s; $s=\frac{19.6+0}{2}(2)=19.6$ m. (2 marks)
7. When the acceleration is not constant, for example when it depends on time or position. Then use calculus. (1 mark)
8. $v=4+3(5)=19$ m\,s$^{-1}$; $s=4(5)+\frac12(3)(25)=20+37.5=57.5$ m. (2 marks)
