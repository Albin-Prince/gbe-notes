**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC1.

## What you need to know

**Analogy:** work measures how much "fuel" a force spends moving something. Pushing a trolley 10 m costs twice as much work as pushing it 5 m, and pushing sideways while it rolls forward costs nothing at all.

**Work** is the energy transferred when a force moves the point of application of the force. For a **constant force** making an angle $\theta$ with the displacement,

$$W = F d \cos\theta$$

where $W$ is the work done in joules ($\text{J}$), $F$ is the size of the force in newtons ($\text{N}$), $d$ is the distance moved in the direction of the motion in metres ($\text{m}$) and $\theta$ is the angle between the force and the displacement. One joule is one newton metre: $1\,\text{J} = 1\,\text{N m}$.

**Work is a scalar.** It has size and sign, but no direction.

### Reading the formula

1. $\theta$ is always measured between the force arrow and the displacement arrow, with both arrows starting from the same point.
2. Force in the direction of motion: $\theta = 0^\circ$, $\cos 0^\circ = 1$, $W = Fd$ (maximum positive work).
3. Force at an angle: only the component $F\cos\theta$ along the motion does work.
4. Force at $90^\circ$ to the motion: $\cos 90^\circ = 0$, so $W = 0$.
5. Force opposing the motion (for example friction): $\theta = 180^\circ$, $\cos 180^\circ = -1$, $W = -Fd$. Negative work means energy is taken out of the body (as heat or sound).

### Forces that do no work

1. The **normal reaction** on a smooth surface is perpendicular to the motion, so it does no work.
2. The **centripetal force** in circular motion is always perpendicular to the velocity, so it does no work; speed stays constant if no other force does work.
3. **Gravity on a horizontal displacement** is vertical, so it does no work when a body moves horizontally.
4. Tension in an inextensible string when two connected particles move along the string: the work by tension on one particle cancels the work by tension on the other.

### Work done by friction

Friction always acts against the relative motion, so its work is negative: $W_{\text{friction}} = -F_{\text{friction}} d$, where $d$ is the distance slid along the surface. This is energy transformed to thermal energy.

### Work done by a variable force

For a variable force acting along the direction of motion, split the motion into small steps $dx$. The work on each step is $F\,dx$ and the total is the definite integral

$$W = \int_{x_1}^{x_2} F(x)\,dx$$

where $F(x)$ is the force in newtons at position $x$ metres and $x_1$, $x_2$ are the start and end positions. On a graph of $F$ against $x$, the work done is the area under the curve between $x_1$ and $x_2$ (areas below the axis count as negative work). Note the different axis from impulse: work uses the force–**distance** graph, not the force–time graph.

### The work–energy principle

**Kinetic energy** of a particle of mass $m$ moving at speed $v$ is

$$E_k = \frac12 m v^2$$

in joules. The **work–energy principle** states that the net (resultant) work done on a body equals its change in kinetic energy:

$$W_{\text{net}} = \frac12 m v^2 - \frac12 m u^2$$

where $u$ is the initial speed and $v$ the final speed. The net work is the sum of the positive and negative work done by all the forces. If you list forces separately: work by the driving force minus work done against friction and other resistance equals the change in kinetic energy, plus any change in potential or elastic energy (those are in later notes).

### Choosing between forces and energy

- Use the work–energy principle when the question involves **speeds, distances and forces** but not time and not acceleration.
- Use forces and $F = ma$ when the question asks for **acceleration, time, or the normal reaction**.
- With a variable force, energy and work are often simpler than integrating twice with Newton's second law.

### Method for a work–energy question

1. Draw a diagram showing every force and the displacement.
2. Find the work done by each force, using $Fd\cos\theta$ for constant forces and $\int F\,dx$ for a variable one. Include negative signs for friction and other resistance.
3. Add the works to get the net work, or write: work by driving force = increase in kinetic energy + work against resistance.
4. Set the net work equal to the change in kinetic energy, $\frac12 m v^2 - \frac12 m u^2$.
5. Solve for the unknown speed, distance or force.
6. Give the answer with units and think about whether it is sensible: a negative net work must slow the body down.

## Key terms

| Term | Meaning |
| --- | --- |
| Work done | Energy transferred by a force moving its point of application; $W = Fd\cos\theta$ in joules. |
| Joule | The unit of work and energy, $1\,\text{J} = 1\,\text{N m}$. |
| Displacement | The distance moved in a particular direction; a vector. |
| Angle $\theta$ | The angle between the force and the displacement, both drawn from the same point. |
| Negative work | Work done against the motion (for example friction); energy leaves the body. |
| Work by a variable force | $W = \int_{x_1}^{x_2} F\,dx$, the area under a force–distance graph. |
| Kinetic energy | $\frac12 m v^2$, the energy a body has because it is moving. |
| Work–energy principle | Net work done on a body equals its change in kinetic energy. |
| Net (resultant) work | The sum of the work done by each force, with signs. |
| Resistance | A force opposing motion, such as friction or air resistance. |
| Normal reaction | The force from a surface perpendicular to it; does no work on a body sliding along the surface. |
| Centripetal force | The force towards the centre of a circle; perpendicular to velocity, so it does no work. |
| Scalar | A quantity with size only; work and energy are scalars. |

## Worked examples

### Example 1: work–energy with friction (5 marks)

A block of mass $2\,\text{kg}$ is pulled $5\,\text{m}$ along a rough horizontal surface by a horizontal force of $12\,\text{N}$ against a constant friction force of $4\,\text{N}$. The block starts from rest. Find the work done by each horizontal force and the speed after $5\,\text{m}$.

Solution: Work by pulling force $= 12\times5 = 60\,\text{J}$ (M1 A1). Work by friction $= -4\times5 = -20\,\text{J}$ (M1). Net work $= 60-20 = 40\,\text{J}$. Work–energy principle: $\frac12(2)v^2 - 0 = 40$, so $v^2 = 40$ and $v = \sqrt{40} \approx 6.32\,\text{m s}^{-1}$ (M1 A1).

### Example 2: work by a force at an angle (4 marks)

A box is dragged $20\,\text{m}$ along horizontal ground by a rope at $30^\circ$ above the horizontal, with a steady tension of $50\,\text{N}$. Find the work done by the tension.

Solution: $W = Fd\cos\theta$ with $\theta = 30^\circ$ (M1). $W = 50\times20\times\cos30^\circ = 1000\times0.8660 = 866\,\text{J}$ to 3 s.f. (M1 A1, accept $866.0\,\text{J}$). The vertical component of the tension does no work because the box moves horizontally (A1).

### Example 3: work done by a variable force (4 marks)

A variable force $F = (2x+3)\,\text{N}$ acts along the $x$-axis, where $x$ is in metres. Find the work done as its point of application moves from $x = 1\,\text{m}$ to $x = 4\,\text{m}$.

Solution: $W = \int_1^4 (2x+3)\,dx$ (M1) $= \left[x^2+3x\right]_1^4$ (M1) $= (16+12)-(1+3) = 28-4 = 24\,\text{J}$ (A1). The work done is $24\,\text{J}$ (A1 units).

### Example 4: driving force using work and energy (6 marks)

A car of mass $800\,\text{kg}$ accelerates from $10\,\text{m s}^{-1}$ to $20\,\text{m s}^{-1}$ over $100\,\text{m}$ against a constant resistance of $400\,\text{N}$. Find the constant driving force.

Solution: Change in kinetic energy $= \frac12(800)(20^2-10^2) = 400(400-100) = 120\,000\,\text{J}$ (M1 A1). Work against resistance $= 400\times100 = 40\,000\,\text{J}$ (M1). Work by the driving force must be $120\,000+40\,000 = 160\,000\,\text{J}$ (M1). So $F\times100 = 160\,000$ and $F = 1600\,\text{N}$ (M1 A1).

## Exam technique and mark-scheme wording

- Write the phrase "work–energy principle" or the equation $\text{net work} = \Delta(\text{KE})$ explicitly. The method mark is often for setting up this equation, even if the arithmetic that follows is wrong.
- Method marks for work by a force come from the substitution $Fd$ or $Fd\cos\theta$ with the correct angle or the correct component. A1 is for the value in joules.
- For friction, do not forget the minus sign or the phrase "work against friction". Saying "work against friction is 20 J" is fine and earns the mark; writing $+20\,\text{J}$ as net work loses later marks.
- When a question gives an angle between a force and the horizontal, check whether $\theta$ is the angle to the direction of motion. If the force opposes the motion, $\cos\theta = -1$.
- For variable forces, state $W = \int F\,dx$ with limits before integrating. Give the antiderivative in brackets, then substitute. A negative result from the integral is negative work.
- In "show that the speed is ...", leave answers in exact form ($\sqrt{40}$ or $2\sqrt{10}$) unless the question asks for a decimal. Both are accepted in AQA mechanics papers unless an accuracy is stated; 3 s.f. is safe for a decimal.
- AO3 questions use "assess whether the model is reasonable": comment that friction and air resistance are not constant, that the angle may change, and that the mass of the car includes passengers and fuel.
- For a variable force, never use $W = Fd$ with the force at the start or the end; integrate or use the area of the force–distance graph.

## Common examiner mistakes

1. **Using $W = Fd$ for a force at an angle.** Correct version: $W = Fd\cos\theta$; only the component along the motion does work.
2. **Taking $\theta$ as the angle to the vertical when the motion is horizontal.** Always measure $\theta$ between the force and the displacement.
3. **Omitting the work done against friction.** Correct version: net work = driving work minus resistance work.
4. **Forgetting that work done against friction is negative.** Writing $60+20 = 80\,\text{J}$ instead of $60-20 = 40\,\text{J}$.
5. **Using speeds squared wrongly in kinetic energy.** It is $\frac12mv^2$, not $mv^2$ and not $\frac12m(v-u)^2$; the change is $\frac12mv^2-\frac12mu^2$.
6. **Using a force–time graph to find work.** Work comes from a force–**distance** graph (area) or $\int F\,dx$; the force–time graph gives impulse.
7. **Using $W = Fd$ for a variable force.** Correct version: integrate $F$ with respect to displacement, or find the area under the force–distance graph.
8. **Missing units or the wrong unit for work.** Work is in joules ($\text{N m}$), force in newtons, distance in metres.

## Self-check quiz

1. Define the work done by a constant force and state its unit.
2. A force of $40\,\text{N}$ acts at $60^\circ$ to the horizontal displacement of $12\,\text{m}$. Find the work done by the force.
3. A variable force $F = 6x^2\,\text{N}$ acts along the $x$-axis from $x = 0$ to $x = 2\,\text{m}$. Find the work done.
4. A body of mass $4\,\text{kg}$ speeds up from rest to $8\,\text{m s}^{-1}$. How much net work is done on it?
5. A block slides $6\,\text{m}$ against a constant friction of $4\,\text{N}$. Find the work done by friction.
6. Explain why the normal reaction does no work on a crate sliding along a horizontal floor.
7. A car of mass $300\,\text{kg}$ accelerates from $5\,\text{m s}^{-1}$ to $15\,\text{m s}^{-1}$ over $40\,\text{m}$ against a constant resistance of $200\,\text{N}$. Find the constant driving force.
8. State the work–energy principle and explain how it is used when a variable force acts.

```youtube
id: OvOcEZgPrqY
title: OCR MEI Mechanics Minor A: Energy: 07 Work Done
channel: TLMaths
```

```youtube
id: 9jodzKzNm9Q
title: OCR MEI Mechanics Minor A: Energy: 10 Basic Work Done Examples
channel: TLMaths
```

## Self-check answers

1. Work done $= Fd\cos\theta$: force $\times$ distance moved in the direction of the force (M1). Unit: the joule, $1\,\text{J} = 1\,\text{N m}$ (A1).
2. $W = 40\times12\times\cos60^\circ = 480\times0.5 = 240\,\text{J}$ (M1 A1).
3. $W = \int_0^2 6x^2\,dx = \left[2x^3\right]_0^2 = 16\,\text{J}$ (M1 A1).
4. Work $= \frac12(4)(8^2-0) = 128\,\text{J}$ (M1 A1).
5. $W = -4\times6 = -24\,\text{J}$ (M1 A1); friction removes $24\,\text{J}$ of energy from the block.
6. The normal reaction is perpendicular to the displacement, so the angle is $90^\circ$ and $\cos 90^\circ = 0$ (M1). Hence it does no work (A1).
7. $\Delta\text{KE} = \frac12(300)(15^2-5^2) = 150(225-25) = 30\,000\,\text{J}$ (M1 A1). Work against resistance $= 200\times40 = 8000\,\text{J}$ (M1). Driving work $= 38\,000\,\text{J}$, so $F = 38\,000/40 = 950\,\text{N}$ (M1 A1).
8. The net work done on a body equals its change in kinetic energy, $W_{\text{net}} = \frac12mv^2-\frac12mu^2$ (M1). With a variable force, the work is $\int F\,dx$ (or the area under the force–distance graph) (A1), then set this (plus any other work) equal to the change in kinetic energy to find a speed or distance (A1).
