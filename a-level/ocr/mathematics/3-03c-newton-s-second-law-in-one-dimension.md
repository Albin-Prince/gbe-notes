**Specification:** OCR A Level Mathematics A H240 — 3.03c Newton's second law in one dimension (Forces and Newton's laws).

## What you need to know

**Analogy:** pushing a shopping trolley: the harder the push or the lighter the load, the faster the trolley picks up speed. A heavy load and a small push gives a gentle start. Newton's second law puts numbers on this feeling.

### The law

**Newton's second law:** for a body of constant mass, the resultant force equals mass times acceleration:

$$F_{\text{net}}=ma.$$

Here $F_{\text{net}}$ is the **resultant** (sum of all) forces in N in the direction of motion, $m$ is the mass in kg, and $a$ is the acceleration in $\text{m/s}^2$ in the direction of the resultant force.

Units: $1\ \text{N}=1\ \text{kg}\times 1\ \text{m/s}^2=1\ \text{kg m/s}^2$.

Rearrangements:

$$a=\frac{F_{\text{net}}}{m}, \qquad m=\frac{F_{\text{net}}}{a}, \qquad F_{\text{net}}=m\frac{v-u}{t}\ \text{(constant acceleration)}.$$

The last form comes from $a=\dfrac{v-u}{t}$ and links force to a change of velocity. Work in **one direction at a time**: choose a positive direction, then forward forces are positive and backward forces negative.

### What counts towards $F_{\text{net}}$

1. **Driving force** (from an engine, a pushed body or a pull) acts forwards.
2. **Resistance** (friction, air drag, braking) acts backwards when the body moves forwards.
3. **Weight** $mg$ is downwards; it matters directly for vertical motion (cars in a lift, cranes, a body moving vertically).
4. **Normal reaction** $R$ acts upwards on horizontal ground and $R=mg$ when there is no other vertical force. On horizontal ground it cancels the weight and does not appear in the horizontal equation.

### Method

1. Draw a force diagram; mark the direction of motion or acceleration.
2. Choose the positive direction as the direction of acceleration.
3. Write $F_{\text{net}}=ma$ with the forces in order: driving forces minus resisting forces.
4. Substitute and solve for the unknown.
5. Give the unit: N for a force, $\text{m/s}^2$ for an acceleration, kg for a mass.
6. If the body is in equilibrium ($a=0$), the resultant is zero: $F_{\text{net}}=0$.

### Standard situations in one dimension

| Situation | Equation |
|---|---|
| Car: driving $D$, resistance $R_d$ | $D-R_d=ma$ |
| Braking car, speed decreasing | $-F_b=ma$, so $a$ is negative if forwards is positive |
| Lift or crane lifting mass $m$ with tension $T$ | $T-mg=ma$ (upwards positive) |
| Lift accelerating downwards | $mg-T=ma$ (downwards positive) |
| Car at constant speed | $D=R_d$ |

Here $T$ is tension in N, $D$ driving force in N, $R_d$ resistance in N, $F_b$ braking force in N, and $g=9.8\ \text{m/s}^2$ unless given otherwise.

### Acceleration with suvat

Once $a$ is found, use the constant-acceleration formulae for the motion before or after:

$$v=u+at, \qquad s=ut+\frac12at^2, \qquad v^2=u^2+2as, \qquad s=\frac{(u+v)t}{2}.$$

Here $u$ is the initial velocity in m/s, $v$ the final velocity in m/s, $s$ the displacement in m, $t$ the time in s.

### Modelling note

The law assumes constant mass (it is the form for a body whose mass does not change) and constant resultant force for constant acceleration. Real resistance grows with speed, so a real car's acceleration decreases as it speeds up.

## Key terms

| Term | Meaning |
|---|---|
| Newton's second law | Resultant force $=m\times$ acceleration, in the direction of the resultant. |
| Resultant force | Sum of forces with signs, in N. |
| Newton | SI unit of force; $1\ \text{N}=1\ \text{kg m/s}^2$. |
| Acceleration | Rate of change of velocity, in $\text{m/s}^2$. |
| Driving force | Force pushing a vehicle forwards. |
| Resistance | Force opposing motion, such as friction or air resistance. |
| Braking force | Force applied to slow a vehicle down. |
| Tension | Pull in a cable or string, in N. |
| Mass | Quantity of matter, in kg; constant. |
| Weight | Gravitational force $W=mg$, downwards, in N. |
| Constant acceleration | Acceleration stays the same, so suvat formulae apply. |
| Equilibrium | $a=0$, so $F_{\text{net}}=0$. |

## Worked examples

### Example 1: car accelerating

A car of mass $1200\ \text{kg}$ has a driving force of $5000\ \text{N}$ and a total resistance of $1400\ \text{N}$. Find its acceleration.

1. Resultant forward force $=5000-1400=3600\ \text{N}$ (M1).
2. $F=ma$: $3600=1200a$ (M1).
3. $a=\dfrac{3600}{1200}=3.0\ \text{m/s}^2$ (A1).

### Example 2: braking to a stop

A car of mass $900\ \text{kg}$ decelerates uniformly from $20\ \text{m/s}$ to rest in $5.0\ \text{s}$. Find the braking force.

1. $a=\dfrac{v-u}{t}=\dfrac{0-20}{5.0}=-4.0\ \text{m/s}^2$ (M1, A1).
2. Taking forwards as positive, the braking force is backwards: $-F_b=900\times(-4.0)$ (M1).
3. $F_b=3600\ \text{N}$ (A1).
4. The braking force is $3600\ \text{N}$ backwards, and $|a|=4.0\ \text{m/s}^2$.

### Example 3: crane lifting a load

A crane lifts a load of mass $800\ \text{kg}$ with an upward acceleration of $2.0\ \text{m/s}^2$. Find the tension in the cable. Use $g=9.8\ \text{m/s}^2$.

1. Upwards positive: tension up, weight down. $T-800g=800\times 2.0$ (M1 for $mg$, A1 for $ma$).
2. $T=800\times 9.8+1600$ (M1).
3. $T=7840+1600=9440\ \text{N}$ (A1).
4. Check: $T>mg$ because the load accelerates upwards, which is consistent.

### Example 4: finding the resistance

A van of mass $1500\ \text{kg}$ with a driving force of $4000\ \text{N}$ accelerates at $1.5\ \text{m/s}^2$. Find the total resistance.

1. $F_{\text{net}}=ma=1500\times 1.5=2250\ \text{N}$ (M1).
2. $4000-R_d=2250$ (M1).
3. $R_d=4000-2250=1750\ \text{N}$ (A1).

## Exam technique and mark-scheme wording

- Write the equation before the numbers: "$4000-R=1500\times 1.5$" earns the method mark; a bare answer earns only the accuracy mark.
- Mark-scheme wording: "M1 for using $F=ma$ with the correct number of forces; A1 for the correct value with the unit".
- "Find the acceleration" wants $\text{m/s}^2$; "find the force" wants N. Do not mix them.
- In vertical problems the scheme usually says "allow $T-mg=ma$" for upwards motion, and "do not accept $T=ma$" when the weight has been left out.
- When a question gives a speed change and time, use $a=\dfrac{v-u}{t}$ first; that is often a separate M1.
- "Show that $a=3\ \text{m/s}^2$" style questions give the answer: show the resultant and the division by the mass.
- AO3: "comment on the assumption of constant resistance": real resistance rises with speed, so the acceleration is not constant.

## Common examiner mistakes

1. Using the driving force as $F$ and ignoring resistance. Correct: $F_{\text{net}}=D-R_d$.
2. Leaving the weight out of a vertical lift or crane equation. Correct: $T-mg=ma$.
3. Getting the sign of $a$ wrong when a car is decelerating, then reporting a negative force as the answer. Correct: state the size of the force and its direction.
4. Mixing up mass in kg and weight in N. Correct: a $5\ \text{kg}$ mass has weight $49\ \text{N}$ (with $g=9.8\ \text{m/s}^2$).
5. Forgetting to include the normal reaction in a horizontal problem. Correct: it cancels the weight in the vertical direction only, so it does not appear in the horizontal $F=ma$ equation.
6. Dividing mass by force instead of force by mass. Correct: $a=\dfrac{F}{m}$.
7. Giving the acceleration without units or to 2 s.f. Correct: give 3 s.f. with $\text{m/s}^2$.

## Self-check quiz

1. State Newton's second law in one dimension.
2. A $5\ \text{kg}$ block on a horizontal floor is pulled with $30\ \text{N}$ against a friction force of $8\ \text{N}$. Find its acceleration.
3. A van of mass $2000\ \text{kg}$ accelerates at $2.5\ \text{m/s}^2$ against a resistance of $800\ \text{N}$. Find the driving force.
4. A car of mass $1000\ \text{kg}$ stops from $30\ \text{m/s}$ in $4.0\ \text{s}$. Find the magnitude of the braking force, assuming uniform deceleration.
5. A lift cage of mass $600\ \text{kg}$ accelerates upwards at $1.5\ \text{m/s}^2$. Find the tension in the cable ($g=9.8\ \text{m/s}^2$).
6. A $400\ \text{kg}$ car has a driving force of $600\ \text{N}$ and an acceleration of $1.2\ \text{m/s}^2$. Find the resistance.
7. Explain why the same force gives a smaller acceleration to a heavier body.
8. A $50\ \text{kg}$ crate pushed horizontally has $400\ \text{N}$ forwards and $150\ \text{N}$ of friction. Find its acceleration.

```youtube
id: NQFAjBSKdH4
title: Newton's 2nd Law of Motion | F=ma | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Resultant force $=m\times$ acceleration, in the direction of the resultant (1 mark).
2. $30-8=5a$ (M1): $22=5a$, so $a=4.4\ \text{m/s}^2$ (A1).
3. $D-800=2000\times 2.5$ (M1): $D=800+5000=5800\ \text{N}$ (A1).
4. $a=\dfrac{0-30}{4.0}=-7.5\ \text{m/s}^2$ (M1). Braking force $=1000\times 7.5=7500\ \text{N}$ (M1, A1).
5. $T-600g=600\times 1.5$ (M1): $T=5880+900=6780\ \text{N}$ (A1).
6. $ma=400\times 1.2=480\ \text{N}$ (M1). $R_d=600-480=120\ \text{N}$ (A1).
7. From $a=\dfrac{F}{m}$, acceleration is inversely proportional to mass for a fixed resultant force (1). A larger mass lies on the bottom of the fraction, so $a$ is smaller (1).
8. $400-150=50a$ (M1): $a=5.0\ \text{m/s}^2$ (A1).
