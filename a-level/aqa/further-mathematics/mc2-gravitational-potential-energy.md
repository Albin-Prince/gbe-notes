**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC2.

## What you need to know

**Analogy:** gravitational potential energy is "height money" stored in a savings account. Lifting something puts money in; letting it fall spends it back as speed.

**Gravitational potential energy** (GPE) is the energy a body has because of its height in a gravitational field. For a particle of mass $m$ raised through a vertical height $h$,

$$\text{GPE} = m g h$$

where $m$ is the mass in $\text{kg}$, $g$ is the acceleration due to gravity in $\text{m s}^{-2}$ (use $9.8\,\text{m s}^{-2}$, the value AQA uses unless a question says otherwise), $h$ is the vertical height moved in $\text{m}$ and GPE is in joules ($\text{J}$). Only the **vertical** change in height matters:

$$\Delta \text{GPE} = m g \Delta h$$

### Measuring height

1. Choose a horizontal reference level (the ground, or the lowest point of the motion) where GPE is taken as zero.
2. Find the vertical height $h$ of each body above that level. Horizontal motion changes no GPE.
3. If a body rises, GPE increases by $mgh$; if it falls, GPE decreases by $mgh$.
4. Work done **against** gravity when a body is raised is $+mgh$; work done **by** gravity when it falls is $+mgh$ (gravity does positive work on the body).

### Height from a distance along a slope

If a body moves a distance $d$ up a slope inclined at angle $\theta$ to the horizontal, the vertical height gained is

$$h = d\sin\theta$$

so the GPE gained is $mgd\sin\theta$. A common mistake is to use $d\cos\theta$: check whether the angle is measured from the horizontal (then use $\sin$) or from the vertical (then use $\cos$).

### Conservation of energy

If the only force doing work is gravity (no friction or air resistance), the loss in GPE equals the gain in kinetic energy:

$$m g h = \frac12 m v^2 - \frac12 m u^2$$

The mass $m$ cancels, so the speed depends only on the height change:

$$v^2 = u^2 + 2 g h$$

where $h$ is the drop. For a body thrown upwards, the maximum height is $h = \dfrac{u^2}{2g}$.

With a resistance force $R$ acting over the distance $d$ along the surface, energy is lost to thermal energy, so the **energy equation** becomes

$$\text{loss in GPE} = \text{gain in KE} + R d$$

and for a body moving up against friction:

$$\text{work by driving force} = \text{gain in GPE} + \text{gain in KE} + R d$$

### GPE of extended bodies

For a rigid body, treat its weight as acting at its **centre of mass**. A uniform rod of mass $m$ and length $l$, held horizontally at one end and then raised to the vertical, has its centre of mass raised by $\dfrac{l}{2}$, so the GPE gained is

$$m g \frac{l}{2}$$

For a uniform chain of mass $m$ and length $l$, lying straight on the ground and lifted by one end so that it hangs vertically with its other end just touching the ground, the centre of mass also rises from the ground to $\dfrac{l}{2}$: GPE gained $= mg\dfrac{l}{2}$. If the chain is lifted from the middle, each half rises by $\dfrac{l}{4}$ on average, so GPE gained $= mg\dfrac{l}{4}$.

### Link to motion in a vertical circle

The specification links this point to motion in a vertical circle. For a particle on a smooth vertical circle of radius $r$, the GPE above the lowest point at an angle $\theta$ from the lowest point is

$$m g r (1-\cos\theta)$$

so the energy equation $\frac12 m u^2 = \frac12 m v^2 + m g r(1-\cos\theta)$ gives

$$v^2 = u^2 - 2 g r (1-\cos\theta)$$

At the top of the circle $\theta = 180^\circ$, so $h = 2r$ and $v^2 = u^2 - 4gr$. This GPE term is exactly what you add to the kinetic energy when you use the work–energy principle in circular-motion problems.

### Method for a GPE question

1. Draw a diagram with the before and after positions and mark the reference level.
2. Find the vertical height change $h$ of the relevant point (for a rigid body, the centre of mass).
3. Write $\Delta\text{GPE} = mgh$. List the other work terms (work by friction $-Rd$, work by a driving force $+Fd$).
4. Split kinetic energy into before and after: $\frac12mv^2-\frac12mu^2$, using the speeds of the same particle or of the body's centre of mass.
5. Apply conservation: $\Delta\text{KE} + \Delta\text{GPE} = \text{work by other forces}$.
6. Solve for the unknown and check the sign: falling should increase speed in the absence of resistance.

## Key terms

| Term | Meaning |
| --- | --- |
| Gravitational potential energy | Energy stored because of height above a chosen level: $mgh$, in joules. |
| Reference level | The horizontal level at which GPE is taken as zero. |
| $g$ | Acceleration due to gravity, $9.8\,\text{m s}^{-2}$ (AQA value unless told otherwise). |
| Vertical height | The height $h$ measured straight up; only this matters for GPE. |
| Conservation of energy | Total energy stays constant when no work is done against resistance. |
| Work done against gravity | $+mgh$ when raising a body; gravity then stores that energy. |
| Resistance | Friction or air resistance; its work $Rd$ reduces mechanical energy. |
| Energy equation | $\Delta\text{KE}+\Delta\text{GPE} = \text{work done by other forces}$. |
| Centre of mass | The point where the weight of a body can be taken to act. |
| Uniform rod | A rod with constant mass per unit length; centre of mass at the midpoint. |
| Vertical circle | Circular motion in a vertical plane; GPE changes with height $r(1-\cos\theta)$. |
| Maximum height | For a body thrown straight up, $h = u^2/(2g)$, where speed is zero. |
| Joule | Unit of energy; $1\,\text{J} = 1\,\text{N m} = 1\,\text{kg m}^2\text{s}^{-2}$. |

## Worked examples

### Example 1: maximum height of a projectile (3 marks)

A ball of mass $0.5\,\text{kg}$ is thrown vertically upwards from ground level with speed $12\,\text{m s}^{-1}$. Find the maximum height reached, ignoring air resistance.

Solution: At the maximum height the speed is zero, so the kinetic energy is converted to GPE (M1): $\frac12 m u^2 = mgh$, giving $h = \dfrac{u^2}{2g} = \dfrac{144}{2\times9.8}$ (M1) $= 7.35\,\text{m}$ to 3 s.f. (A1).

### Example 2: smooth slope (4 marks)

A block of mass $3\,\text{kg}$ slides from rest down a smooth slope of length $5\,\text{m}$ inclined at $30^\circ$ to the horizontal. Find its speed at the bottom.

Solution: Vertical drop $h = 5\sin30^\circ = 2.5\,\text{m}$ (M1). GPE lost $= 3\times9.8\times2.5 = 73.5\,\text{J}$ (M1). By conservation, $\frac12(3)v^2 = 73.5$, so $v^2 = 49$ and $v = 7\,\text{m s}^{-1}$ (M1 A1).

### Example 3: rough slope with friction (6 marks)

A block of mass $2\,\text{kg}$ slides from rest down a rough plane. It moves $4\,\text{m}$ along the plane and drops vertically by $1.6\,\text{m}$. The friction force is $3\,\text{N}$. Find the speed of the block after $4\,\text{m}$.

Solution: GPE lost $= 2\times9.8\times1.6 = 31.36\,\text{J}$ (M1 A1). Work done against friction $= 3\times4 = 12\,\text{J}$ (M1). Kinetic energy gained $= 31.36-12 = 19.36\,\text{J}$ (M1). Then $\frac12(2)v^2 = 19.36$, so $v = \sqrt{19.36} = 4.4\,\text{m s}^{-1}$ (M1 A1).

### Example 4: lifting a chain (4 marks)

A uniform chain of mass $3\,\text{kg}$ and length $1.5\,\text{m}$ lies straight on the ground. One end is lifted until the chain hangs vertically with its lower end just on the ground. Find the GPE gained.

Solution: The centre of mass of a uniform chain is at its midpoint (M1). When the chain hangs vertically its centre of mass is $\frac{1.5}{2} = 0.75\,\text{m}$ above the ground (M1). GPE gained $= mgh = 3\times9.8\times0.75 = 22.05\,\text{J}$ (A1), that is $22.1\,\text{J}$ to 3 s.f. (A1).

### Example 5: bead on a vertical circle (5 marks)

A bead of mass $0.1\,\text{kg}$ slides on a smooth vertical wire circle of radius $0.4\,\text{m}$. It passes the lowest point at $4\,\text{m s}^{-1}$. Find its speed at the highest point, and the height above the lowest point at which its speed is $2\,\text{m s}^{-1}$.

Solution: At the highest point $h = 2r = 0.8\,\text{m}$ (M1). Energy equation: $\frac12 m u^2 = \frac12 m v^2 + m g h$ (M1), so $v^2 = 16-2\times9.8\times0.8 = 16-15.68 = 0.32$ and $v = 0.566\,\text{m s}^{-1}$ (A1). For speed $2\,\text{m s}^{-1}$: $h = \dfrac{u^2-v^2}{2g} = \dfrac{16-4}{19.6} = \dfrac{12}{19.6} = 0.612\,\text{m}$ above the lowest point (M1 A1).

## Exam technique and mark-scheme wording

- Start by stating the reference level and writing the energy equation: "loss in GPE = gain in KE + work against friction". A method mark usually rewards this equation.
- Method marks come from $mgh$ with the correct vertical height and from the kinetic-energy term $\frac12mv^2$. Accuracy marks come from the correct speed or height.
- The mass often cancels in a smooth problem; do not lose it in a resistance problem, since $Rd$ does not contain $m$.
- Use $g = 9.8\,\text{m s}^{-2}$ throughout unless the question says otherwise. Mixed use of $9.8$ and $9.81$ can lose accuracy marks.
- For extended bodies, write "the centre of mass rises by ...". A mark is normally given for recognising the midpoint of a uniform rod or chain.
- When a particle rises on a vertical circle, write the height as $r(1-\cos\theta)$ or $2r$ at the top and bottom, not as the arc length.
- "Hence find the speed" or "using energy" means you must use the work–energy method; a solution by $F=ma$ and SUVAT is usually not accepted for energy questions with a variable resistance or a curved path.
- AO2/AO3 wording: "the model assumes no air resistance; in reality some energy is transferred to heat and sound, so the actual speed would be lower", and "the chain is assumed uniform, so its mass is spread evenly".

## Common examiner mistakes

1. **Omitting the energy lost against friction.** Correct version: GPE lost = KE gained + work against friction, $Rd$.
2. **Using the distance along a slope as the height.** Correct version: $h = d\sin\theta$ when the slope angle is measured from the horizontal.
3. **Using the stretched length instead of the extension or the wrong point for a chain.** For a uniform chain lifted to vertical, the centre of mass rises by half the length, $\frac{l}{2}$.
4. **Forgetting that GPE loss becomes both KE and heat.** With resistance, the speed is lower than $\sqrt{2gh}$.
5. **Using the arc length instead of the vertical height in a vertical circle.** Correct version: $h = r(1-\cos\theta)$ from the lowest point and $2r$ from lowest to highest.
6. **Mixing up the sign of work done by gravity.** Falling: GPE decreases and KE increases. Rising: GPE increases and KE decreases (if nothing drives it).
7. **Assuming $g = 10$ or $9.81$ when the paper uses $9.8$.** Read the rubric: AQA further mechanics uses $9.8\,\text{m s}^{-2}$ unless stated otherwise.
8. **Giving the answer with no units, or the wrong units for energy.** Energy is in joules ($\text{J}$); speed in $\text{m s}^{-1}$; height in metres.

## Self-check quiz

1. Define gravitational potential energy and state its unit.
2. A mass of $2\,\text{kg}$ is raised through $3\,\text{m}$. Find its gain in GPE, using $g = 9.8\,\text{m s}^{-2}$.
3. A ball is thrown vertically upwards at $14\,\text{m s}^{-1}$. Find its maximum height above the point of projection.
4. A uniform chain of mass $2\,\text{kg}$ and length $1\,\text{m}$ is lifted from the ground so that it hangs vertically with its lower end on the ground. Find the gain in GPE.
5. A block of mass $4\,\text{kg}$ slides from rest down a smooth slope of length $3\,\text{m}$ inclined at $20^\circ$ to the horizontal. Find its speed at the bottom.
6. A bead slides on a smooth vertical wire circle of radius $0.5\,\text{m}$. It passes the lowest point at $5\,\text{m s}^{-1}$. Find its speed at the highest point.
7. A block slides down a rough slope and slows its acceleration. Explain, in energy terms, why the speed at the bottom is less than $\sqrt{2gh}$.
8. A ball of mass $0.2\,\text{kg}$ is dropped from rest at a height of $5\,\text{m}$. Find its GPE loss and its speed just before hitting the ground, ignoring air resistance.

```youtube
id: C7tVQOJf99U
title: OCR MEI Mechanics Minor A: Energy: 03 Gravitational Potential Energy (GPE)
channel: TLMaths
```

```youtube
id: n69U8yoU13k
title: OCR MEI Mechanics Minor A: Energy: 09 Basic GPE Examples
channel: TLMaths
```

## Self-check answers

1. Energy of a body due to its height: $\text{GPE} = mgh$ above a chosen level (M1). Unit: the joule ($\text{J}$) (A1).
2. $\Delta\text{GPE} = mgh = 2\times9.8\times3 = 58.8\,\text{J}$ (M1 A1).
3. $\frac12mu^2 = mgh$ gives $h = \dfrac{14^2}{2\times9.8} = \dfrac{196}{19.6} = 10\,\text{m}$ (M1 A1).
4. Centre of mass rises by $\frac{1}{2}\,\text{m}$ (M1): $\Delta\text{GPE} = 2\times9.8\times0.5 = 9.8\,\text{J}$ (A1).
5. $h = 3\sin20^\circ = 1.026\,\text{m}$ (M1). $v^2 = 2\times9.8\times1.026 = 20.11$, so $v = 4.48\,\text{m s}^{-1}$ (M1 A1). Accept $v^2 = 2g(3\sin20^\circ)$ directly.
6. $v^2 = 5^2-2\times9.8\times2(0.5) = 25-19.6 = 5.4$ (M1 A1), so $v = 2.32\,\text{m s}^{-1}$ (A1).
7. Some of the GPE lost is transferred to thermal energy by the friction force, not to kinetic energy (M1). The energy equation is GPE lost = KE gained + work against friction, $Rd$, so the KE gained, and hence the speed, is less than $mgh = \frac12mv^2$ would give (A1).
8. $\Delta\text{GPE} = 0.2\times9.8\times5 = 9.8\,\text{J}$ (M1 A1). $\frac12(0.2)v^2 = 9.8$, so $v^2 = 98$ and $v = 9.90\,\text{m s}^{-1}$ (M1 A1).
