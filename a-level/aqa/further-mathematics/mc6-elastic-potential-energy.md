**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC6.

## What you need to know

A stretched elastic string or spring stores energy. Release it and that energy becomes kinetic or gravitational potential energy. This note derives the formula for elastic potential energy (EPE) from zero and shows how to use it in energy problems.

**Analogy:** drawing a bow stores energy in the bent wood and string. Let go and the stored energy becomes the arrow's kinetic energy. The further you draw, the more energy is stored.

### 1. Hooke's law reminder

For an elastic string or spring with natural length $l$ (m) and modulus of elasticity $\lambda$ (N), the tension at extension $x$ (m) is

$$T = \frac{\lambda x}{l} = kx, \qquad k = \frac{\lambda}{l}$$

- $k$ = stiffness, in N m$^{-1}$
- $x = L - l$ = extension beyond the natural length, in m
- A string goes slack when $x = 0$; a spring can also be compressed ($x < 0$) and then stores energy too.

### 2. Deriving the elastic potential energy

The tension grows steadily from 0 to $kx$ as the extension goes from 0 to $x$. Average tension $= \frac12 kx$, so

$$W = \tfrac12 kx \cdot x = \tfrac12 kx^2$$

More formally, using work by a variable force $W = \int_0^x ku\,du = \frac12 kx^2$. In modulus form:

$$EPE = \frac{\lambda x^2}{2l} = \tfrac12 k x^2$$

- $EPE$ = elastic potential energy, in joules (J)
- Units check: $\lambda x^2/(2l)$ has units N × m$^2$/m = N m = J.

### 3. Work for a further extension

For an extension changed from $a$ to $b$, the work done is the change in EPE:

$$W = \frac{\lambda\left(b^2 - a^2\right)}{2l} = \tfrac12 k\left(b^2 - a^2\right)$$

This is positive when $b > a$ (stretching further) and negative when $b < a$ (the string contracts and gives energy back).

### 4. Energy balance with strings and springs

Total energy is conserved when no non-conservative force (friction, resistance) does work:

$$KE + GPE + EPE = \text{constant}$$

or: energy at the start = energy at the end + energy lost to friction.

Steps:
1. Choose the two positions (start and end) and a zero level for GPE.
2. At each position write the KE ($\frac12 m v^2$), GPE ($mgh$) and EPE ($\frac{\lambda x^2}{2l}$ or $\frac12 kx^2$).
3. Remember EPE is zero when the string or spring is at its natural length (or slack).
4. Decide whether the string is taut or slack at the key position: a string slack gives no EPE and no tension.
5. Write the energy equation, solve for the unknown, and check the units.

### 5. Special points to watch

- When a mass hangs from a vertical spring, the extension at rest is the equilibrium extension $e = mg/k$. The energy lost in GPE as it falls is $mgx$ where $x$ is the total fall (distance descended), not just the extension held at rest.
- When a particle attached to the end of a stretched string is released from rest, the initial EPE is converted to KE (and GPE if it moves vertically).
- When a string is released from a stretched position and passes through its natural length, the EPE is zero there and the string goes slack if the motion continues.

### 6. Units and checks

1. Keep $\lambda$ in N, $l$ and $x$ in m, $k$ in N m$^{-1}$.
2. $EPE$ is a scalar, always $\ge 0$.
3. For a spring with given stiffness, use $\frac12 kx^2$; for a string with given modulus, use $\frac{\lambda x^2}{2l}$.
4. If a speed comes out imaginary, an assumption has been broken (for example the string would go slack earlier).

## Key terms

| Term | Meaning |
| --- | --- |
| Elastic potential energy (EPE) | Energy stored in a stretched or compressed elastic string or spring, in J. |
| Hooke's law | Tension is proportional to extension: $T = \lambda x / l = kx$. |
| Natural length $l$ | The length when the tension is zero, in m. |
| Extension $x$ | Current length minus natural length, $x = L - l$, in m. |
| Modulus of elasticity $\lambda$ | A constant for this string, in N. |
| Stiffness $k$ | $k = \lambda/l$, in N m$^{-1}$. |
| Taut | A string is taut when it is at or beyond its natural length and can carry tension. |
| Slack | A string with zero tension because its ends are closer than its natural length. |
| Energy conservation | The total of KE, GPE and EPE is constant unless work is done against friction or resistance. |
| Gravitational potential energy | $mgh$, energy stored by height, in J. |
| Equilibrium extension | The extension at which a hanging mass is at rest, $e = mg/k$. |
| Work done in stretching | The energy put in to extend a string from extension $a$ to $b$: $\frac{\lambda(b^2-a^2)}{2l}$. |

## Worked examples

### Example 1: EPE of a stretched string (3 marks)

An elastic string has modulus of elasticity 120 N and natural length 1.5 m. It is stretched to a length of 2.1 m. Find the elastic potential energy stored.

1. Extension $x = 2.1 - 1.5 = 0.6$ m (B1).
2. $EPE = \frac{\lambda x^2}{2l} = \frac{120 \times 0.6^2}{2 \times 1.5}$ (M1).
3. $EPE = \frac{120 \times 0.36}{3} = 14.4$ J (A1).

### Example 2: further stretch (3 marks)

A spring of stiffness 500 N m$^{-1}$ is stretched from an extension of 0.2 m to 0.5 m. Find the extra elastic potential energy stored.

1. $W = \frac12 k\left(b^2 - a^2\right) = \frac12(500)\left(0.5^2 - 0.2^2\right)$ (M1).
2. $= 250(0.25 - 0.04) = 250 \times 0.21$ (M1).
3. $W = 52.5$ J (A1).

### Example 3: mass dropped onto a vertical spring (4 marks)

A mass of 0.5 kg is dropped from rest when the top of a vertical spring is at its natural length. The spring has stiffness 200 N m$^{-1}$ (take $g = 9.8$ m s$^{-2}$). Find the maximum extension and the speed of the mass when the extension is 0.02 m.

1. At maximum extension $e$, all GPE lost becomes EPE: $mge = \frac12 ke^2$ (M1).
2. Cancel $e$: $e = \frac{2mg}{k} = \frac{2 \times 0.5 \times 9.8}{200}$ (M1).
3. $e = 0.049$ m (4.9 cm) (A1).
4. At extension 0.02 m: KE $= mge - \frac12 ke^2 = 0.5 \times 9.8 \times 0.02 - \frac12(200)(0.02^2)$
   $= 0.098 - 0.04 = 0.058$ J (M1).
5. $\frac12(0.5)v^2 = 0.058$, $v^2 = 0.232$, $v = 0.482$ m s$^{-1}$ (3 s.f.) (A1).

### Example 4: particle on a smooth floor attached to a string (3 marks)

A particle of mass 0.2 kg rests on a smooth horizontal floor attached to a string of modulus 80 N and natural length 0.5 m. The string is stretched by 0.2 m and the particle is released from rest. Find the speed of the particle when the string first returns to its natural length.

1. Initial EPE $= \frac{\lambda x^2}{2l} = \frac{80 \times 0.2^2}{2 \times 0.5} = 3.2$ J (M1).
2. This becomes KE at natural length: $\frac12(0.2)v^2 = 3.2$ (M1).
3. $v^2 = 32$, $v = 5.66$ m s$^{-1}$ (3 s.f.) (A1).

## Exam technique and mark-scheme wording

- Start the energy equation with a clear label: "EPE at the start $= \frac{\lambda x^2}{2l}$" or "EPE $= \frac12 kx^2$". Use whichever form matches the data given (modulus or stiffness).
- Quote the extension, not the length: "extension $x = 0.6$ m". This B1 is often a separate mark.
- In the energy balance write "initial energy = final energy + energy lost against friction" before substituting. The mark scheme rewards the equation M1 even with no numbers.
- For a spring pressed by a mass, check whether the spring is compressed or stretched at the start and end; the sign of $h$ (rise or fall) matters.
- For a string on a smooth surface, state that there is no GPE change and no friction, so EPE becomes KE directly.
- Give final answers with units and 3 significant figures (J for energy, m or cm as asked, m s$^{-1}$ for speed).
- "Show that" questions: end with the given result and check the arithmetic carefully; the marks are for the energy equation and cancellation.

## Common examiner mistakes

1. **Using the stretched length in EPE.** $EPE = \frac{\lambda L^2}{2l}$ is wrong; the variable is the extension $x = L - l$.
2. **Forgetting the square.** EPE and the further-extension formula both involve $b^2 - a^2$, not $(b-a)^2$.
3. **Counting EPE for a slack string.** When $x = 0$ the string stores no energy; a slack string cannot have negative extension used in the formula.
4. **Using the wrong $x$ for the GPE lost.** For a hanging mass falling a distance $d$, the GPE lost is $mgd$; the extension of the spring is not always the distance fallen.
5. **Mixing $k$ and $\lambda$.** If the data is $\lambda$ and $l$, use $\frac{\lambda x^2}{2l}$; if $k$ is given in N m$^{-1}$, use $\frac12 kx^2$; $k = \lambda/l$.
6. **Ignoring the energy converted to internal energy by friction.** On a rough surface add the work against friction to the final side of the equation.
7. **Forgetting to halve.** The factor $\frac12$ comes from the average tension $\frac12 kx$; omitting it doubles the energy.
8. **Using $g = 9.81$ when the question expects 9.8**, or switching between values mid-question.

## Self-check quiz

1. An elastic string has modulus of elasticity 100 N and natural length 2 m. Find its EPE when the extension is 0.4 m.
2. A spring of stiffness 300 N m$^{-1}$ is stretched by 0.1 m. Find the EPE stored.
3. Find the work done in stretching a spring of stiffness 400 N m$^{-1}$ from its natural length to an extension of 0.3 m.
4. Find the extra work done in stretching a spring of stiffness 800 N m$^{-1}$ from an extension of 0.1 m to 0.2 m.
5. A string of natural length 1.5 m and modulus 150 N is extended by 0.3 m. Find its EPE.
6. State what happens to the EPE stored in a stretched string when the string becomes slack.
7. A spring of stiffness 100 N m$^{-1}$ is compressed by 0.05 m. Find the EPE stored.
8. A mass of 0.1 kg moving at 4 m s$^{-1}$ on a smooth horizontal surface hits a spring of stiffness 160 N m$^{-1}$. Find the maximum compression.

## Self-check answers

1. $EPE = \frac{100 \times 0.4^2}{2 \times 2} = \frac{16}{4} = 4$ J. (M1, A1)
2. $EPE = \frac12(300)(0.1^2) = 1.5$ J. (M1, A1)
3. $W = \frac12(400)(0.3^2) = 18$ J. (M1, A1)
4. $W = \frac12(800)(0.2^2 - 0.1^2) = 400(0.04 - 0.01) = 12$ J. (M1, A1)
5. $EPE = \frac{150 \times 0.3^2}{2 \times 1.5} = \frac{13.5}{3} = 4.5$ J. (M1, A1)
6. It falls to zero; the stored energy has been converted to kinetic energy and/or gravitational potential energy and, if friction acts, some to heat. (B1)
7. $EPE = \frac12(100)(0.05^2) = 0.125$ J. (M1, A1)
8. Initial $KE = \frac12(0.1)(4^2) = 0.8$ J $= \frac12(160)e^2$; $80e^2 = 0.8$, $e^2 = 0.01$, $e = 0.1$ m. (M1, A1)
