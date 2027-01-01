**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC5.

## What you need to know

When a force changes as a body moves, you cannot just multiply force by distance. Instead you add up the small amounts of work done over each tiny step, which is integration. This note teaches work done by a variable force from zero.

**Analogy:** pushing a car whose handbrake is slowly loosening. You push harder at the start and less later; the total effort is the area under the "push against distance" graph, not one push times one distance.

### 1. Work done by a constant force

For a constant force $F$ along the direction of motion over distance $d$:

$$W = Fd\cos\theta$$

where $\theta$ is the angle between the force and the motion, and $W$ is in joules (J).

### 2. Work done by a variable force

If the force $F(x)$ acts along the $x$-axis and depends on position $x$, split the motion into small steps of width $\delta x$. The work on one step is about $F(x)\,\delta x$. Adding the strips and letting $\delta x \to 0$ gives the integral:

$$W = \int_{a}^{b} F(x)\,dx$$

- $a$ and $b$ are the starting and finishing positions along the line of action, in metres (m)
- $F(x)$ is the component of the force along the motion, in newtons (N)
- $W$ is the work done, in joules (J)

The same result is the **area under the force–distance graph** between $x = a$ and $x = b$. Area above the axis is positive work; area below is negative work (a force acting against the motion).

### 3. Forces at an angle and force–distance graphs

- If the force is at a constant angle $\theta$ to the motion, use the component along the motion: $W = \int F(x)\cos\theta\,dx$.
- The normal reaction of a smooth surface and the weight of a body moving horizontally are perpendicular to the motion, so they do no work.
- On a force–distance graph, a triangle or trapezium area can be found by geometry when $F$ is linear.

### 4. Variable force from Newton's second law

If the force is given in terms of velocity, use

$$F = ma = m\frac{dv}{dt} = mv\frac{dv}{dx}$$

because $\frac{dv}{dt} = \frac{dv}{dx}\cdot\frac{dx}{dt} = v\frac{dv}{dx}$.

Then $\int F\,dx = \int mv\,dv = \frac12 m v^2 - \frac12 m u^2$, which is the work–energy principle again. This shows the link with MC3: the work done by the resultant force is the change in kinetic energy.

### 5. Method for a variable-force question

1. Write the force as a function of $x$, taking the direction of motion as positive.
2. Decide whether the force is the only one doing work, or whether you must also include weight, friction or another force.
3. Integrate $F$ between the start position $a$ and the end position $b$:
4. Evaluate $\left[\text{antiderivative}\right]_a^b$ exactly, with units of J.
5. If a speed is asked for, apply the work–energy principle with the net work.

### 6. Elastic strings as variable forces

Hooke's law gives a variable force $T = kx$ with $k = \lambda/l$ for a string or spring of natural length $l$ and modulus $\lambda$ (N). Stretching from $x = a$ to $x = b$ does work

$$W = \int_a^b kx\,dx = \tfrac12 k\left(b^2 - a^2\right) = \frac{\lambda\left(b^2-a^2\right)}{2l}$$

This is the elastic potential energy gained (see MC6).

## Key terms

| Term | Meaning |
| --- | --- |
| Variable force | A force whose size or direction changes as the body moves along its path. |
| Work done | Energy transferred by a force moving its point of application, in J. |
| $\int_a^b F\,dx$ | The work done by a force $F(x)$ acting along the $x$-axis from $a$ to $b$. |
| Force–distance graph | A graph of force against displacement; the area under it is the work done. |
| Newton's second law | Resultant force = mass × acceleration, $F = ma$, in N. |
| $F = mv\frac{dv}{dx}$ | Form of $F = ma$ when the force depends on position; derived by the chain rule. |
| Work–energy principle | Net work done equals the change in kinetic energy, $\frac12 m v^2 - \frac12 m u^2$. |
| Elastic potential energy | Work stored in a stretched or compressed string or spring. |
| Spring constant $k$ | $k = \lambda/l$, in N m$^{-1}$; tension $T = kx$. |
| Limit of an integral | The start and end values of $x$ used to evaluate a definite integral. |
| Component of a force | The part of a force along a chosen direction, in N. |
| Joule | The SI unit of energy; 1 J = 1 N m. |

## Worked examples

### Example 1: polynomial force (4 marks)

A force $F(x) = (3x^2 + 2)$ N acts along the $x$-axis on a particle moving in the direction of the force. Find the work done as the particle moves from $x = 0$ to $x = 3$ m.

1. Use $W = \int_a^b F\,dx = \int_0^3 (3x^2 + 2)\,dx$ (M1).
2. Integrate: $W = \left[x^3 + 2x\right]_0^3$ (M1).
3. At $x = 3$: $27 + 6 = 33$; at $x = 0$: $0$ (M1).
4. $W = 33$ J (A1).

### Example 2: further stretch of a spring (4 marks)

A spring has stiffness 800 N m$^{-1}$. Find the work done in stretching it from an extension of 0.1 m to an extension of 0.2 m.

1. Tension at extension $x$ is $T = kx = 800x$ N (M1).
2. $W = \int_{0.1}^{0.2} 800x\,dx = \left[400x^2\right]_{0.1}^{0.2}$ (M1).
3. $= 400(0.2^2) - 400(0.1^2) = 16 - 4$ (M1).
4. $W = 12$ J (A1).

### Example 3: inverse-square force (4 marks)

A force of size $F = \frac{10}{x^2}$ N acts along the $x$-axis in the direction of motion for $x \ge 1$. Find the work done as the particle moves from $x = 1$ m to $x = 5$ m.

1. $W = \int_1^5 10x^{-2}\,dx$ (M1).
2. $= \left[-10x^{-1}\right]_1^5$ (M1).
3. $= -\frac{10}{5} - \left(-\frac{10}{1}\right) = -2 + 10$ (M1).
4. $W = 8$ J (A1).

### Example 4: force from a velocity–distance relation (4 marks)

A particle of mass 2 kg moves along the $x$-axis. Its speed $v$ m s$^{-1}$ at position $x$ m satisfies $v^2 = 3x$. Find the work done by the resultant force as the particle moves from $x = 0$ to $x = 4$ m.

1. Kinetic energy $= \frac12 m v^2 = \frac12(2)(3x) = 3x$ J (M1).
2. At $x = 0$, $KE = 0$; at $x = 4$, $KE = 12$ J (M1).
3. By the work–energy principle, net work $= 12 - 0$ (M1).
4. $W = 12$ J (A1).

Alternatively: $F = mv\frac{dv}{dx}$ with $v = \sqrt{3x}$ gives $F = 2\sqrt{3x}\cdot\frac{3}{2\sqrt{3x}} = 3$ N, a constant force, so $W = 3 \times 4 = 12$ J, which agrees.

## Exam technique and mark-scheme wording

- Write the integral with limits before evaluating: $W = \int_{a}^{b} F\,dx$. This is the M1 line.
- Show the antiderivative with the square brackets and the limits: $\left[x^3 + 2x\right]_0^3$. Mark schemes give M1 for integrating and M1 for substituting the limits.
- Keep the sign: a force opposing motion gives negative work. State "taking the direction of motion as positive".
- If the force is in terms of $t$ or $v$, change to $x$: use $F = mv\frac{dv}{dx}$ or the work–energy principle.
- Give units: J. If the answer is asked in kJ, divide by 1000 at the end.
- For "show that" questions with an elastic string, use the modulus form $\frac{\lambda(b^2-a^2)}{2l}$ and state $k = \lambda/l$ if you start from $k$.
- AO2: an "explain why" question about the force–distance graph expects "work done equals the area under the force–distance graph, because work is force times distance for each small strip".

## Common examiner mistakes

1. **Using $W = Fd$ for a variable force.** If $F$ changes with position, integrate: $W = \int F\,dx$.
2. **Forgetting the square in the limits.** For a spring, the work from $a$ to $b$ is $\frac{\lambda(b^2 - a^2)}{2l}$, not $\frac{\lambda(b-a)^2}{2l}$.
3. **Integrating with respect to the wrong variable.** If $F$ is a function of $x$, integrate with respect to $x$; if it is given in terms of $t$, change variables first.
4. **Dropping the sign of an opposing force.** A resistance acting against the motion does negative work; if you want "work done against the resistance", report the positive size.
5. **Mixing units of extension.** Convert cm to m before integrating or substituting into Hooke's law.
6. **Forgetting the work–energy principle includes all work.** Friction, weight along a slope and the applied force all count in the net work.
7. **Computing an indefinite integral and forgetting $+C$ is not needed**, but then failing to substitute both limits; always evaluate at the upper limit minus the lower limit.
8. **Writing $a$ and $b$ the wrong way round.** If the particle moves from larger to smaller $x$, $a$ is the starting value; check the sign of the result.

## Self-check quiz

1. A force $F = 6x$ N acts along the $x$-axis. Find the work done from $x = 0$ to $x = 2$ m.
2. A force–distance graph is a triangle with base 4 m and height 10 N. Find the work done.
3. A spring of stiffness 200 N m$^{-1}$ is stretched from an extension of 0.05 m to 0.15 m. Find the work done.
4. A force $F = \frac{10}{x^2}$ N acts along the line of motion. Find the work done from $x = 1$ m to $x = 5$ m.
5. A force $F = (4x + 1)$ N acts along the $x$-axis. Find the work done from $x = 0$ to $x = 3$ m.
6. Explain why $W = Fd$ cannot be used when the force changes along the path.
7. A force of 15 N acts on a block at 90° to its motion. Find the work done by this force over 6 m.
8. A particle of mass 2 kg moves along the $x$-axis with $v^2 = 3x$. Find the work done by the resultant force from $x = 0$ to $x = 4$ m.

## Self-check answers

1. $W = \int_0^2 6x\,dx = [3x^2]_0^2 = 12$ J. (M1, A1)
2. Area $= \frac12 \times 4 \times 10 = 20$ J. (M1, A1)
3. $W = \frac12(200)(0.15^2 - 0.05^2) = 100(0.0225 - 0.0025) = 2$ J. (M1, A1)
4. $W = \int_1^5 10x^{-2}\,dx = [-10/x]_1^5 = -2 + 10 = 8$ J. (M1, A1)
5. $W = \int_0^3 (4x+1)\,dx = [2x^2 + x]_0^3 = 18 + 3 = 21$ J. (M1, A1)
6. Because the force varies along the path, so the work is the limit of the sum of $F\,\delta x$ for small steps; that is the integral $\int F\,dx$ (the area under the force–distance graph). (B1)
7. The force is perpendicular to the motion, $\cos 90^\circ = 0$, so work done $= 0$ J. (B1)
8. $KE = \frac12(2)(3x) = 3x$; change in $KE = 3(4) - 0 = 12$ J, so net work $= 12$ J. (M1, A1)
