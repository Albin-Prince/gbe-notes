**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC3.

## What you need to know

Kinetic energy is the energy a moving body has because of its motion. This note builds the idea from zero: work done by a force, the formula for kinetic energy, and the work–energy principle that connects them.

**Analogy:** pushing a shopping trolley is storing energy in its motion. A gentle push for a long way and a hard push for a short way can give it the same speed if the total "push times distance" is the same.

### 1. Work done by a constant force

Work is energy transferred by a force moving its point of application.

$$W = F d \cos\theta$$

- $W$ = work done, in joules (J)
- $F$ = size of the force, in newtons (N)
- $d$ = distance moved, in metres (m)
- $\theta$ = angle between the force and the direction of motion (degrees or radians)

So a force along the motion gives $W = Fd$; a force perpendicular to the motion ($\theta = 90^\circ$) does no work. Joules are the same unit as newton metres (N m), but in mechanics we say joules for energy and work.

### 2. Kinetic energy

Kinetic energy (KE) of a body of mass $m$ moving with speed $v$:

$$KE = \tfrac12 m v^2$$

- $m$ = mass, in kilograms (kg)
- $v$ = speed, in metres per second (m s$^{-1}$)
- $KE$ = kinetic energy, in joules (J)

Kinetic energy is a scalar (no direction), and it is never negative. Doubling the speed multiplies KE by 4.

### 3. Where the formula comes from

Take a body of mass $m$ moving in a straight line with acceleration $a$ from speed $u$ to speed $v$ over distance $s$.

1. Newton's second law gives the resultant force $F = ma$.
2. The work done by this resultant force is $W = Fs = mas$.
3. The suvat equation $v^2 = u^2 + 2as$ rearranges to $as = \frac{v^2 - u^2}{2}$.
4. Substitute: $W = m \cdot \frac{v^2 - u^2}{2} = \frac12 m v^2 - \frac12 m u^2$.

So the work done by the resultant force equals the change in $\frac12 m v^2$.

### 4. The work–energy principle

The net (resultant) work done on a body equals the change in its kinetic energy:

$$W_{\text{net}} = \tfrac12 m v^2 - \tfrac12 m u^2$$

Count work done by forces in the direction of motion as positive and work done against forces (for example friction) as negative. If $\frac12 m v^2 - \frac12 m u^2 > 0$ the body speeds up; if it is negative the body slows down.

### 5. Gravitational potential energy

When a body of mass $m$ rises through a vertical height $h$, work is done against its weight $mg$:

$$W = mgh$$

- $g$ = acceleration due to gravity, taken as 9.8 m s$^{-2}$ unless the question says otherwise
- $h$ = vertical height, in metres (m)
- $mgh$ = gravitational potential energy gained, in joules (J)

If the body falls through height $h$, gravity does that amount of work and KE increases by $mgh$ (on a smooth path).

### 6. Solving problems with energy

1. Draw a diagram and mark the start and end positions.
2. List the forces that do work along the path: driving force, weight component, friction, tension.
3. Write the work done by each (positive or negative) or use the energy balance: total energy at start = total energy at end + energy lost to friction.
4. Use $\frac12 m v^2$ for kinetic energy and $mgh$ for potential energy change.
5. Solve for the unknown speed, and give units and the requested accuracy.

**Choosing a method:** use energy when the question asks for a speed, height or distance. Use forces and suvat when it asks for a time or an acceleration, because energy does not involve time.

## Key terms

| Term | Meaning |
| --- | --- |
| Work | Energy transferred by a force acting over a distance, $W = Fd\cos\theta$, in J. |
| Joule | The SI unit of energy; 1 J = 1 N m = 1 kg m$^2$ s$^{-2}$. |
| Kinetic energy | Energy of motion, $\frac12 m v^2$, in J. |
| Gravitational potential energy | Energy stored by height, $mgh$, in J. |
| Work–energy principle | Net work done on a body equals its change in kinetic energy. |
| Resultant force | The single force equivalent to all the forces on the body. |
| Work done against friction | Energy transferred to heat by friction, usually lost from KE. |
| Speed | The magnitude of velocity, in m s$^{-1}$. |
| Scalar | A quantity with size but no direction, such as KE. |
| Smooth surface | A surface that gives no frictional force. |
| Conservation of energy | Total energy stays constant; energy cannot be created or destroyed. |

## Worked examples

### Example 1: block pulled along a rough surface (4 marks)

A block of mass 2 kg, initially at rest, is pulled 5 m along a rough horizontal surface by a horizontal force of 12 N. A constant friction force of 4 N opposes the motion. Find the speed of the block after 5 m.

1. Work done by the pulling force: $W = Fd = 12 \times 5 = 60$ J (M1).
2. Work done against friction: $4 \times 5 = 20$ J, so net work $= 60 - 20 = 40$ J (M1).
3. By the work–energy principle: $\frac12 m v^2 = 40$, so $\frac12(2)v^2 = 40$ (M1).
4. Thus $v^2 = 40$ and $v = \sqrt{40} = 6.32$ m s$^{-1}$ (3 s.f.) (A1).

### Example 2: sliding down a smooth slope (3 marks)

A particle of mass 0.5 kg slides from rest down a smooth slope inclined at 30° to the horizontal. It travels 4 m along the slope. Find its speed at the bottom (take $g = 9.8$ m s$^{-2}$).

1. Vertical drop $h = 4\sin 30^\circ = 2$ m (M1).
2. Loss in potential energy $= mgh = 0.5 \times 9.8 \times 2 = 9.8$ J (A1).
3. Smooth slope: all of this becomes KE, so $\frac12(0.5)v^2 = 9.8$, $v^2 = 39.2$, $v = 6.26$ m s$^{-1}$ (3 s.f.) (A1).

### Example 3: braking distance (3 marks)

A car of mass 800 kg travelling at 20 m s$^{-1}$ is brought to rest in a distance of 40 m by a constant braking force. Find the braking force.

1. KE lost $= \frac12 m u^2 = \frac12(800)(20^2) = 160\,000$ J (M1).
2. Work done against the braking force $= F \times 40$ (M1).
3. $40F = 160\,000$, so $F = 4000$ N (A1).

### Example 4: speed after a push (3 marks)

A particle of mass 3 kg is moving at 4 m s$^{-1}$ when a constant force of 6 N starts to act on it in the direction of motion over a distance of 5 m. Find the new speed.

1. Work done $= Fd = 6 \times 5 = 30$ J (M1).
2. Initial KE $= \frac12(3)(4^2) = 24$ J, so final KE $= 24 + 30 = 54$ J (M1).
3. $\frac12(3)v^2 = 54$, $v^2 = 36$, $v = 6$ m s$^{-1}$ (A1).

## Exam technique and mark-scheme wording

- Write the phrase "By the work–energy principle" and then the equation $\frac12 m v^2 - \frac12 m u^2 = $ net work. The equation earns the method mark (M1) even before numbers are put in.
- Show the work done by each force separately before combining them, as with 60 J and 20 J in Example 1. This makes the M1 for "net work" visible.
- State the direction and sign of each work term: "work done by friction $= -20$ J", or "energy lost against friction $= 20$ J".
- "Use $g = 9.8$" if the question gives it; otherwise AQA allows $g = 9.8$ (or 9.81). Never mix values of $g$ in one question.
- Give units: J for energy and work, m s$^{-1}$ for speed, N for force. A missing unit can lose the accuracy mark.
- For accuracy: give 3 significant figures unless the question says otherwise, and keep extra digits in working.
- If a question says "show that", start from the energy equation and rearrange to the stated result; the final line must include the given expression.
- For "explain" questions (AO2.1/AO3), say which energy store is transferred to which and whether it is lost to heat.

## Common examiner mistakes

1. **Forgetting energy lost against friction.** Always subtract the friction work from the driving work (or add it on the energy-lost side) before setting the total equal to $\frac12 m v^2$.
2. **Using $\cos\theta$ wrongly.** $\theta$ is the angle between the force and the direction of motion; a horizontal pull on a horizontal surface has $\cos 0^\circ = 1$, and a normal reaction perpendicular to the motion does zero work.
3. **Using the vertical distance along a slope.** The height $h$ is the vertical drop, so use $d\sin\theta$ for a slope of length $d$ at angle $\theta$.
4. **Assuming all $mgh$ becomes KE on a rough slope.** On a rough slope some energy goes to friction: $mgh = \frac12 m v^2 + \text{work against friction}$.
5. **Using speeds in the wrong units** (for example km/h). Convert to m s$^{-1}$ first.
6. **Trying to find a time using only energy.** The work–energy principle has no $t$ in it; use impulse–momentum or suvat when time is asked for.
7. **Cancelling mass when the mass is needed** in $mgh$ compared with $\frac12 m v^2$ where it does cancel, but not when work is mechanical (as in Example 3).
8. **Rounding too early.** Work with extra figures and round only at the final line.

## Self-check quiz

1. Find the kinetic energy of a 4 kg body moving at 3 m s$^{-1}$.
2. A force of 20 N pulls at 60° to the horizontal. Find the work done when the box moves 10 m horizontally.
3. Find the KE of a 1500 kg car moving at 15 m s$^{-1}$; give your answer in standard form.
4. A body of mass 2 kg has kinetic energy 25 J. Find its speed.
5. A 5 kg block slides on a smooth horizontal floor at 8 m s$^{-1}$ and meets a constant resistance of 20 N. Find the distance slid before it stops.
6. A ball of mass 0.2 kg is thrown vertically upwards at 10 m s$^{-1}$. Find its maximum height (take $g = 9.8$ m s$^{-2}$).
7. Explain why the work–energy principle cannot on its own be used to find the time a block takes to come to rest.
8. A ball of mass 0.15 kg hits a wall at 6 m s$^{-1}$ and rebounds at 4 m s$^{-1}$. Find the kinetic energy lost.

```youtube
id: s6jKTRwFJi8
title: OCR MEI Mechanics Minor A: Energy: 08 Basic KE Examples
channel: TLMaths
```

## Self-check answers

1. $KE = \frac12(4)(3^2) = 18$ J. (M1, A1)
2. $W = Fd\cos\theta = 20 \times 10 \times \cos 60^\circ = 100$ J. (M1, A1)
3. $KE = \frac12(1500)(15^2) = \frac12(1500)(225) = 168\,750$ J $= 1.69 \times 10^5$ J (3 s.f.). (M1, A1)
4. $\frac12(2)v^2 = 25$, so $v^2 = 25$ and $v = 5$ m s$^{-1}$. (M1, A1)
5. Initial KE $= \frac12(5)(8^2) = 160$ J; $20d = 160$, so $d = 8$ m. (M1, A1)
6. Initial KE $= \frac12(0.2)(10^2) = 10$ J; $mgh = 10$ gives $h = \frac{10}{0.2 \times 9.8} = 5.10$ m (3 s.f.). (M1, A1)
7. The work–energy principle relates work, forces and distances to speeds; it contains no time variable, so time must come from impulse–momentum or the constant-acceleration equations. (B1)
8. KE before $= \frac12(0.15)(36) = 2.7$ J; KE after $= \frac12(0.15)(16) = 1.2$ J; loss $= 1.5$ J. (M1, A1)
