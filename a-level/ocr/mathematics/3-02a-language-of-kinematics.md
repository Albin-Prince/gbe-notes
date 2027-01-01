**Specification:** OCR A Level Mathematics A H240 — 3.02a Language of kinematics (Kinematics).

## What you need to know

**Analogy:** if you walk from your front door to the shop and back, you have walked a long way in total (distance), but you finish where you started (displacement). A sat-nav tracks displacement; step counter tracks distance.

### Scalars and vectors

Kinematics is the study of motion without asking what causes it. It uses six quantities.

| Quantity | Symbol | Type | Meaning | SI unit |
|---|---|---|---|---|
| Distance | — | scalar | Total length of path travelled | m |
| Displacement | $s$ or $\mathbf{s}$ | vector | Change of position from start to finish | m |
| Speed | $v$ or $\|\mathbf{v}\|$ | scalar | Rate of covering distance | m/s |
| Velocity | $v$ or $\mathbf{v}$ | vector | Rate of change of displacement | m/s |
| Acceleration | $a$ or $\mathbf{a}$ | vector | Rate of change of velocity | m/s² |

A **scalar** has size only. A **vector** has size and direction. Distance, speed and time are scalars; displacement, velocity and acceleration are vectors.

### Moving in a straight line

Most mechanics in this course happens on a line. Choose a **positive direction** (say, to the right or east) and describe every vector quantity by its **sign**: positive means in the chosen direction, negative means the opposite way.

1. State the positive direction first (e.g. "take east as positive").
2. Write positions, displacements, velocities and accelerations as signed numbers.
3. Convert every length to metres and every time to seconds.

For motion along a line:

$$v=\frac{ds}{dt},\qquad a=\frac{dv}{dt}=\frac{d^2s}{dt^2}$$

Here $s$ is displacement from the origin in metres, $t$ is time in seconds, so $v$ is in m/s and $a$ is in m/s². These derivatives are the rate definitions: velocity is the rate of change of displacement, and acceleration is the rate of change of velocity.

### Average and instantaneous values

- **Average speed** = $\dfrac{\text{total distance}}{\text{total time}}$.
- **Average velocity** = $\dfrac{\text{total displacement}}{\text{total time}}$.
- **Instantaneous** velocity is the velocity at one moment — the limit of average velocity over a very short time.

Average velocity can be zero even when average speed is large, because the displacement can be zero.

### The particle model

A **particle** is an object treated as a single point. Its size and shape are ignored, so all forces act at one point and we ask only where that point is. This is a modelling assumption: it is accurate when the size of the body is small compared with the distances travelled.

### What the wording tells you

- "At rest" or "instantaneously at rest" means $v=0$ at that moment.
- "Moving in the negative direction" means $v<0$ (with the usual sign convention).
- "Speed" is always $|\mathbf{v}|$, so it is never negative.
- "Acceleration" is negative when it points opposite to the positive direction; this is not the same as slowing down. Slowing down happens when $v$ and $a$ have opposite signs.

## Key terms

| Term | Meaning |
|---|---|
| Kinematics | The study of motion: displacement, velocity and acceleration, without considering forces. |
| Particle | A model of a body as a single point with no size. |
| Position | Location relative to a fixed origin; a vector. |
| Distance | Total path length travelled; a scalar, in m. |
| Displacement | Change in position from start to finish; a vector, in m. |
| Speed | Rate of covering distance; a scalar, in m/s. |
| Velocity | Rate of change of displacement; a vector, in m/s. |
| Acceleration | Rate of change of velocity; a vector, in m/s². |
| Scalar | A quantity with size only. |
| Vector | A quantity with size and direction. |
| Origin | The fixed reference point ($s=0$) from which positions are measured. |
| Positive direction | The chosen direction given a plus sign. |
| Average speed | Total distance divided by total time. |
| Instantaneously at rest | The particle has $v=0$ at one particular moment. |

## Worked examples

### Example 1: distance against displacement

A particle moves 3 m east, then 4 m west.

1. Distance travelled $=3+4=7\ \text{m}$. (A1)
2. Take east as positive. Displacement $=+3-4=-1\ \text{m}$. (M1 for signs; A1)
3. Displacement is 1 m west (a negative sign means opposite to the positive direction). (A1)

### Example 2: average speed and average velocity

A cyclist rides 12 km north in 30 minutes, then 5 km south in 10 minutes. Find the average speed and the average velocity.

1. Distance $=12+5=17\ \text{km}$; time $=40\ \text{min}=\dfrac{40}{60}=\dfrac{2}{3}\ \text{h}$. (M1)
2. Average speed $=\dfrac{17}{2/3}=17\times\dfrac{3}{2}=25.5\ \text{km/h}$. (A1)
3. Take north as positive: displacement $=+12-5=+7\ \text{km}$. (M1)
4. Average velocity $=\dfrac{7}{2/3}=10.5\ \text{km/h}$, direction north. (A1)

### Example 3: acceleration with a sign change

A car travelling at 12 m/s east brakes and after 3 s is moving at 3 m/s west. Find its acceleration.

1. Take east as positive: $u=+12\ \text{m/s}$, $v=-3\ \text{m/s}$. (M1 for $v=-3$)
2. $a=\dfrac{v-u}{t}=\dfrac{-3-12}{3}=\dfrac{-15}{3}=-5\ \text{m/s}^2$. (M1 for difference over time; A1)
3. The acceleration is $5\ \text{m/s}^2$ west. (A1)

### Example 4: a closed lap

A runner completes one lap of a 400 m circular track in 50 s and finishes at the start. Find the distance, displacement, average speed and average velocity.

1. Distance $=400\ \text{m}$; displacement $=0\ \text{m}$ (start and finish are the same place). (A1)
2. Average speed $=\dfrac{400}{50}=8\ \text{m/s}$. (A1)
3. Average velocity $=\dfrac{0}{50}=0\ \text{m/s}$. (A1)
4. The velocity at each instant is not zero: it is $8\ \text{m/s}$ along the tangent. Average velocity over the lap is zero because the displacement is zero. (E1)

## Exam technique and mark-scheme wording

- "State the difference between distance and displacement": give that distance is a scalar (the whole path length) and displacement is a vector (straight-line change of position from start to finish). One mark for each idea.
- "Find the average speed / average velocity": M1 for the correct quotient. A1 for the value with units. A velocity answer needs a direction, or a sign with the positive direction stated.
- "Explain why the average velocity is zero": say "the particle returns to its starting point, so the displacement is zero". "The distance is zero" scores nothing.
- "Find the acceleration": M1 for $\dfrac{v-u}{t}$ with correct signs. Let the sign carry the direction. A1 for the value and direction.
- Always write "take the positive direction as …" in a solution. The scheme accepts answers in a form where the sign is explained.
- "Show that" questions print the answer. Show the substitution, then the result, then the printed value.
- Accuracy: keep at least 3 significant figures unless told otherwise. Use $g=9.8\ \text{m/s}^2$ unless a question gives another value.
- AO2 questions link units: give m, m/s or m/s² with every answer.

## Common examiner mistakes

1. Writing distance when the question asked for displacement. Correct: displacement is the signed change of position from start to finish.
2. Reporting average speed as the average velocity. Correct: velocity divides displacement by time.
3. Leaving the minus sign out of a velocity. Correct: state the positive direction and keep the sign.
4. Saying "negative acceleration means slowing down". Correct: slowing down needs $v$ and $a$ to have opposite signs.
5. Forgetting the direction for a vector answer. Correct: give a size and a direction, or a sign with the positive direction stated.
6. Mixing minutes and seconds in one calculation. Correct: convert all times to seconds.
7. Writing a negative speed. Correct: speed is $|\mathbf{v}|$ and is never negative.

## Self-check quiz

1. State which of these are scalars and which are vectors: speed, velocity, distance, displacement, acceleration.
2. A particle moves 5 m north, 8 m south and 2 m north. Find the distance travelled and the displacement.
3. A car travels 150 km in 2 hours. Find its average speed in km/h and in m/s.
4. A particle has velocity $8\ \text{m/s}$ to the right and $6\ \text{s}$ later has velocity $4\ \text{m/s}$ to the left. Find the acceleration (take right as positive).
5. A cyclist rides 6 km east in 15 minutes and then 2 km west in 9 minutes. Find the average speed and the average velocity.
6. Explain why the average velocity over a closed lap is zero but the average speed is not.
7. A particle is at $s=4\ \text{m}$ at $t=0$ and at $s=-3\ \text{m}$ at $t=2\ \text{s}$. Find its average velocity.
8. A car accelerates at $1.8\ \text{m/s}^2$ to the right while moving to the left. State whether the car is speeding up or slowing down, and explain.

```youtube
id: UFZjlwWd0Ww
title: Constant Acceleration Formulae - Year 1 Mechanics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. Scalars: speed, distance. Vectors: velocity, displacement, acceleration. (1 mark)
2. Distance $=5+8+2=15\ \text{m}$ (A1). Displacement $=+5-8+2=-1\ \text{m}$, i.e. 1 m south (M1, A1).
3. $\dfrac{150}{2}=75\ \text{km/h}$ (A1). $75\times\dfrac{1000}{3600}=20.8\ \text{m/s}$ to 3 s.f. (M1, A1).
4. $a=\dfrac{-4-8}{6}=\dfrac{-12}{6}=-2\ \text{m/s}^2$ (M1, A1): $2\ \text{m/s}^2$ to the left (A1).
5. Distance $=8\ \text{km}$, time $=24\ \text{min}=0.4\ \text{h}$; average speed $=\dfrac{8}{0.4}=20\ \text{km/h}$ (A1). Displacement $=+6-2=+4\ \text{km}$; average velocity $=\dfrac{4}{0.4}=10\ \text{km/h}$ east (M1, A1).
6. Displacement is zero because the start and finish are the same point, so average velocity is zero (1). Distance is the 400 m path length and is not zero, so average speed is positive (1).
7. Displacement change $=-3-4=-7\ \text{m}$; average velocity $=\dfrac{-7}{2}=-3.5\ \text{m/s}$ (M1, A1), i.e. $3.5\ \text{m/s}$ in the negative direction (A1).
8. $v$ is negative and $a$ is positive, so the signs are opposite (1): the car is slowing down (1). Acceleration to the right opposes motion to the left.
