**Specification:** OCR A Level Mathematics A H240 — 3.02d Constant acceleration formulae (Kinematics).

## What you need to know

**Analogy:** five equations are like five tools in a toolbox. Each tool leaves out one of the five quantities (or two), so you choose the tool that contains your unknown and leaves out the quantity you do not know and do not need.

### The five quantities

For a particle moving in a **straight line** with **constant acceleration**, use:

| Symbol | Quantity | Unit |
|---|---|---|
| $u$ | Initial velocity | m/s |
| $v$ | Final velocity | m/s |
| $a$ | Constant acceleration | m/s² |
| $s$ | Displacement | m |
| $t$ | Time | s |

These are often called the **suvat** variables.

### The formulae

For constant acceleration $a$:

$$v=u+at$$

$$s=ut+\frac{1}{2}at^2$$

$$s=\frac{1}{2}(u+v)t$$

$$v^2=u^2+2as$$

$$s=vt-\frac{1}{2}at^2$$

Here $s$ is the displacement from the start point in the chosen positive direction. All five follow from the definitions and the area and gradient of a straight-line velocity–time graph:

- $v=u+at$: gradient of the $v$–$t$ graph is $a$, so $v$ rises from $u$ to $u+at$.
- $s=\frac{1}{2}(u+v)t$: area of the trapezium under the $v$–$t$ graph.
- $s=ut+\frac{1}{2}at^2$: substitute $v=u+at$ into the trapezium formula.
- $v^2=u^2+2as$: eliminate $t$ from the first two formulae.
- $s=vt-\frac{1}{2}at^2$: use the end velocity $v=u+at$ as the starting value instead.

### The method for every suvat problem

1. Draw a sketch and choose a **positive direction** (e.g. "take upwards as positive").
2. List $u,v,a,s,t$ and write in the values you know with their signs. Mark the unknown you want.
3. Pick the equation that contains the unknown and **omits** the one quantity you neither know nor need.
4. Substitute and solve. Keep signs in every term.
5. Check that the units are m, m/s, m/s², s and that the sign of the answer makes sense.

### Signs and gravity

- A value with a negative sign means the quantity points opposite to the positive direction.
- In vertical motion, take $g=9.8\ \text{m/s}^2$ unless a question says otherwise. If upwards is positive, then $a=-9.8\ \text{m/s}^2$.
- If $a$ and $v$ have the same sign, the particle speeds up; if they have opposite signs, it slows down.
- At the **highest point** of a vertical throw, $v=0$; the acceleration is still $-g$.

### Common situations

| Situation | What to notice |
|---|---|
| Starting from rest | $u=0$ |
| Coming to rest | $v=0$ |
| Falling from rest | $a=-g$ (with upwards positive) or $a=+g$ (with downwards positive) |
| Two-stage journey | Split at the change; the final $v$ of one stage is the initial $u$ of the next |
| Braking or stopping distance | $v=0$ usually; acceleration is negative if motion is positive |

## Key terms

| Term | Meaning |
|---|---|
| $u$ | Initial velocity, in m/s. |
| $v$ | Final velocity, in m/s. |
| $a$ | Acceleration, in m/s²; constant in these formulae. |
| $s$ | Displacement in m from the start of the stage. |
| $t$ | Time in s. |
| Constant acceleration | Acceleration with the same size and direction for the whole stage. |
| Suvat | Shorthand for the five variables $s,u,v,a,t$. |
| Positive direction | The direction given a plus sign. |
| Starting from rest | $u=0$ for the stage. |
| Highest point | The moment when the vertical velocity is zero, $v=0$. |
| Stopping distance | The displacement needed to reduce the velocity to zero. |
| Free fall | Motion under gravity only, with acceleration $g$ downwards. |

## Worked examples

### Example 1: car accelerating from rest

A car starts from rest and accelerates at $3\ \text{m/s}^2$ for 4 s. Find its final velocity and its displacement.

1. $u=0$, $a=3\ \text{m/s}^2$, $t=4\ \text{s}$; want $v$ and $s$. (M1 listing data)
2. $v=u+at=0+3\times4=12\ \text{m/s}$. (M1, A1)
3. $s=ut+\frac{1}{2}at^2=0+\frac{1}{2}\times3\times4^2=24\ \text{m}$. (M1, A1)

### Example 2: braking to rest

A car travelling at $25\ \text{m/s}$ brakes uniformly and stops in $80\ \text{m}$. Find the deceleration and the time taken.

1. Take motion as positive: $u=25\ \text{m/s}$, $v=0$, $s=80\ \text{m}$; want $a$ and $t$. (M1)
2. $v^2=u^2+2as$: $0=25^2+2a(80)$, so $0=625+160a$ and $a=-3.90625\ \text{m/s}^2$. (M1, A1)
3. The deceleration is $3.91\ \text{m/s}^2$ to 3 s.f. (A1)
4. $v=u+at$: $0=25-3.90625t$, so $t=\dfrac{25}{3.90625}=6.4\ \text{s}$. (M1, A1)

### Example 3: vertical throw

A ball is thrown vertically upwards at $14\ \text{m/s}$. Using $g=9.8\ \text{m/s}^2$, find the maximum height and the total time of flight until it returns to the thrower's hand.

1. Take upwards as positive: $u=14\ \text{m/s}$, $a=-9.8\ \text{m/s}^2$; at the top $v=0$. (M1)
2. $v^2=u^2+2as$: $0=14^2+2(-9.8)s$, so $s=\dfrac{196}{19.6}=10\ \text{m}$. (M1, A1)
3. Time to the top: $v=u+at$: $0=14-9.8t$, so $t=1.4286\ \text{s}$. (M1, A1)
4. With no air resistance and the same start and end height, the time down equals the time up, so total time $=2\times1.4286=2.86\ \text{s}$ to 3 s.f. (A1)

### Example 4: a two-stage journey

A train accelerates from rest at $2\ \text{m/s}^2$ for 5 s, then travels at constant speed for 10 s, then brakes uniformly and stops in 4 s. Find the total distance and average speed.

1. Stage 1: $u=0$, $a=2$, $t=5$: $v=0+2(5)=10\ \text{m/s}$; $s=0+\frac{1}{2}(2)(25)=25\ \text{m}$. (M1, A1)
2. Stage 2: constant speed $10\ \text{m/s}$ for 10 s: $s=10\times10=100\ \text{m}$. (A1)
3. Stage 3: $u=10$, $v=0$, $t=4$: $s=\frac{1}{2}(10+0)(4)=20\ \text{m}$. (M1, A1)
4. Total distance $=25+100+20=145\ \text{m}$; total time $=5+10+4=19\ \text{s}$. (A1)
5. Average speed $=\dfrac{145}{19}=7.63\ \text{m/s}$ to 3 s.f. (M1, A1)

## Exam technique and mark-scheme wording

- Write down the values of $s,u,v,a,t$ with signs before substituting. Schemes give M1 for identifying the correct equation or listing data with the right signs.
- "Find the maximum height": the key idea is $v=0$ at the highest point. Write that explicitly.
- "Find the total time of flight": if the particle returns to the same height, either use $s=0$ with $s=ut+\frac{1}{2}at^2$ and take the non-zero root, or double the time to the top. Both score.
- "Show that $s=…$": show the substitution, then the result, then the printed value with units.
- "Deceleration" answers should be positive as a magnitude with the word "deceleration", or negative as an acceleration with motion taken as positive. Both are accepted.
- Accept "the acceleration is $9.8\ \text{m/s}^2$ downwards". Do not accept leaving the direction out when the direction is asked for.
- Use $g=9.8\ \text{m/s}^2$ unless the question states another value (some use $10$ for a sketch or estimate). Never mix the two in one question.
- In a two-stage question, the marking scheme expects you to show the final velocity of stage 1 becoming the initial velocity of stage 2.

## Common examiner mistakes

1. Using the formulae when the acceleration is not constant. Correct: if $a$ depends on $t$ or $s$, use calculus.
2. Forgetting to set $v=0$ at the top of a vertical throw. Correct: at maximum height, $v=0$ but $a=-g$ still.
3. Mixing signs: taking $u=+20$ but $a=+9.8$ on the way up. Correct: with upwards positive, $a=-9.8\ \text{m/s}^2$.
4. Using $s=vt$ for constant acceleration motion. Correct: only true when $v$ is constant; use $s=\frac{1}{2}(u+v)t$.
5. Changing the positive direction halfway through a question. Correct: choose it once and keep it.
6. Subtracting times instead of adding them across stages. Correct: total time is the sum of the stage times.
7. Rounding early, e.g. using $a=-3.9$ in the next line. Correct: keep full accuracy and round at the end to 3 s.f.

## Self-check quiz

1. Write down the five suvat variables with their units.
2. A car accelerates from rest at $2.5\ \text{m/s}^2$ for 6 s. Find its velocity and displacement.
3. A cyclist travelling at $12\ \text{m/s}$ brakes uniformly and stops in $36\ \text{m}$. Find her acceleration and the time taken.
4. A stone is dropped from a height and reaches a speed of $24.5\ \text{m/s}$ just before it hits the ground. Find the height and the time of fall ($g=9.8\ \text{m/s}^2$).
5. A ball is thrown vertically upwards at $19.6\ \text{m/s}$. Find the time to reach maximum height and the maximum height.
6. A car decelerates uniformly from $20\ \text{m/s}$ to $8\ \text{m/s}$ in $4\ \text{s}$. Find its acceleration and the distance covered.
7. Which suvat equation would you use to find the displacement when only $u$, $v$ and $t$ are known?
8. Explain why a particle moving with constant acceleration in one direction still has negative acceleration if it is slowing down.

```youtube
id: 79w5OYsPv2w
title: Using the Constant Acceleration Formulae - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $s$ in m, $u$ and $v$ in m/s, $a$ in m/s², $t$ in s (1 mark for all five with units).
2. $v=0+2.5(6)=15\ \text{m/s}$ (M1, A1); $s=\frac{1}{2}(2.5)(36)=45\ \text{m}$ (M1, A1).
3. $v^2=u^2+2as$: $0=144+72a$, so $a=-2\ \text{m/s}^2$ (M1, A1). $v=u+at$: $0=12-2t$, $t=6\ \text{s}$ (A1).
4. With downwards positive: $u=0$, $v=24.5$, $a=9.8$. $v^2=u^2+2as$: $s=\dfrac{24.5^2}{19.6}=30.625\ \text{m}$ (M1, A1). $t=\dfrac{24.5}{9.8}=2.5\ \text{s}$ (A1).
5. Upwards positive: $u=19.6$, $a=-9.8$, $v=0$ at top. $t=\dfrac{19.6}{9.8}=2\ \text{s}$ (A1). $s=\dfrac{19.6^2}{2\times9.8}=19.6\ \text{m}$ (M1, A1).
6. $a=\dfrac{8-20}{4}=-3\ \text{m/s}^2$ (A1). $s=\frac{1}{2}(20+8)(4)=56\ \text{m}$ (M1, A1).
7. $s=\frac{1}{2}(u+v)t$ (1).
8. With motion taken as positive, slowing down means the velocity and the acceleration have opposite signs (1), so the acceleration is negative and points against the motion (1).
