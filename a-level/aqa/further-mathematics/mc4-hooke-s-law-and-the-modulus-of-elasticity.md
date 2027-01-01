**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 1 – mechanics, MC4.

## What you need to know

Elastic strings and springs stretch when pulled and push or pull back. This note teaches Hooke's law from zero: tension, extension, natural length, the modulus of elasticity and stiffness, and how to use them in equilibrium problems.

**Analogy:** a bungee cord is a spring with a short, firm pull at first and a stronger pull the further you stretch it. Hooke's law says exactly how that pull grows with the stretch.

### 1. Natural length and extension

An elastic string or spring has a **natural length** $l$: its length when nothing is pulling it. If its stretched length is $L$, the **extension** is

$$x = L - l$$

Extension $x$ is in metres (m) and is always measured from the natural length, not from zero length.

### 2. Hooke's law

For an elastic string or spring, provided the elastic limit is not passed, the tension is proportional to the extension:

$$T = \frac{\lambda x}{l} \qquad \text{or} \qquad T = kx \quad \text{with } k = \frac{\lambda}{l}$$

- $T$ = tension in the string or spring, in newtons (N)
- $\lambda$ = modulus of elasticity (also called the stiffness modulus), in newtons (N)
- $l$ = natural length, in metres (m)
- $x$ = extension, in metres (m)
- $k$ = stiffness (spring constant), in newtons per metre (N m$^{-1}$)

Notes on the symbols:
- Some questions use $k$ in N m$^{-1}$; then $k = \lambda/l$ lets you convert between the two forms.
- $\lambda$ is a property of the material and thickness of this particular string, and has units of newtons.
- Doubling the extension doubles the tension. A negative tension (thrust) is impossible in a string; a string goes slack when its extension would be negative.
- A spring can be compressed as well as stretched; a string can only pull.

### 3. Work done in stretching

The tension varies as the string stretches, so the work done is the average tension times the extension:

$$W = \tfrac12 \cdot \frac{\lambda x}{l} \cdot x = \frac{\lambda x^2}{2l} = \tfrac12 k x^2$$

For a further extension from $a$ to $b$, the work done is the difference:

$$W = \frac{\lambda}{2l}\left(b^2 - a^2\right) = \tfrac12 k\left(b^2 - a^2\right)$$

This stored energy is called elastic potential energy (see MC6 for its full treatment).

### 4. Equilibrium with an elastic string or spring

1. Draw a force diagram: tension always acts along the string or spring, pulling towards its other end.
2. For a body hanging in equilibrium from a vertical string: $T = mg$.
3. For a body on a smooth slope held by a string parallel to the slope: $T = mg\sin\theta$.
4. Use $T = \frac{\lambda x}{l}$ to find the extension, then the stretched length $L = l + x$.
5. Check that $x \ge 0$: if your value is negative, the string would be slack and the model needs a different assumption.

### 5. Combining strings or springs

- Two identical springs or strings side by side share the load: each carries half the tension, so each extends by half as much as a single one carrying the whole load.
- Two strings in series (one after the other) each carry the full tension, so the total extension is the sum of the two extensions.
- Adding an unstrained string or spring that is slack takes no load until it tightens.

### 6. Units and checks

1. Check the units: $\lambda$ and $T$ in N, $l$ and $x$ in m, $k$ in N m$^{-1}$.
2. Check the size: an extension larger than the natural length is possible for elastic bungee cords, but be wary of unrealistic answers.
3. Check the direction: tension pulls; it never pushes.
4. Check the accuracy: usually 3 significant figures, unless a more exact form is asked for.

## Key terms

| Term | Meaning |
| --- | --- |
| Elastic string or spring | A body that returns to its natural length when the load is removed, obeying Hooke's law within its elastic limit. |
| Natural length $l$ | The length of the string or spring when no force acts on it. |
| Extension $x$ | Current length minus natural length, $x = L - l$, in m. |
| Hooke's law | Tension is proportional to extension: $T = \lambda x / l$ (or $T = kx$). |
| Modulus of elasticity $\lambda$ | A constant for the particular string or spring with the unit of force, N. |
| Stiffness $k$ | $k = \lambda / l$, the force needed per unit extension, in N m$^{-1}$. |
| Tension | The pulling force in a string or spring, in N. |
| Elastic limit | The point beyond which Hooke's law no longer applies and the material is permanently deformed. |
| Natural-length state | Position where $x = 0$ and tension is zero. |
| Slack | A string with no tension because the distance between its ends is less than or equal to its natural length. |
| Equilibrium | A body at rest with no resultant force. |
| Elastic potential energy | Energy stored in a stretched or compressed string or spring. |

## Worked examples

### Example 1: tension in a stretched string (3 marks)

An elastic string has modulus of elasticity 60 N and natural length 2 m. It is stretched so that its length is 2.5 m. Find the tension.

1. Extension $x = 2.5 - 2 = 0.5$ m (B1).
2. Hooke's law: $T = \frac{\lambda x}{l} = \frac{60 \times 0.5}{2}$ (M1).
3. $T = 15$ N (A1).

### Example 2: using stiffness $k$ (3 marks)

A spring of stiffness 200 N m$^{-1}$ is stretched by 8 cm. Find the tension, and find the modulus of elasticity if the natural length is 25 cm.

1. Extension $x = 8$ cm $= 0.08$ m; $T = kx = 200 \times 0.08 = 16$ N (M1, A1).
2. $k = \lambda / l$, so $\lambda = kl = 200 \times 0.25 = 50$ N (M1, A1).

### Example 3: mass hanging on a vertical string (4 marks)

A mass of 3 kg hangs in equilibrium from a vertical elastic string of natural length 1.5 m and modulus of elasticity 90 N. Find the extension and the total length of the string ($g = 9.8$ m s$^{-2}$).

1. In equilibrium $T = mg = 3 \times 9.8 = 29.4$ N (M1).
2. $T = \frac{\lambda x}{l}$ gives $29.4 = \frac{90x}{1.5}$ (M1).
3. $90x = 44.1$, so $x = 0.49$ m (A1).
4. Total length $= l + x = 1.5 + 0.49 = 1.99$ m (A1).

### Example 4: mass on a slope held by a string (4 marks)

A particle of mass 1.5 kg rests in equilibrium on a smooth slope inclined at 30° to the horizontal, held by an elastic string parallel to the slope. The string has modulus of elasticity 50 N and natural length 1.2 m. Find the length of the string ($g = 9.8$ m s$^{-2}$).

1. Resolve along the slope: tension $T = mg\sin 30^\circ = 1.5 \times 9.8 \times 0.5 = 7.35$ N (M1).
2. Hooke's law: $7.35 = \frac{50x}{1.2}$ (M1).
3. $50x = 8.82$, so $x = 0.1764$ m (A1).
4. Length $= 1.2 + 0.1764 = 1.38$ m (3 s.f.) (A1).

## Exam technique and mark-scheme wording

- Write Hooke's law in symbol form first: $T = \frac{\lambda x}{l}$. This earns the method mark; then substitute.
- Always state $x = L - l$ separately when the length is given. Mark schemes award a B1 for finding the extension correctly.
- For a spring given by its stiffness, write $T = kx$ and $k = \lambda/l$ when the modulus is asked for.
- For equilibrium questions write "In equilibrium, $T = mg$" or "Resolve parallel to the slope: $T = mg\sin\theta$". A statement of the equilibrium condition is a required explanation mark (M1 or B1).
- Give the total length if it is asked for, not just the extension. Read the question: "find the extension" and "find the length" are different final answers.
- Units: N for $\lambda$, T and k only if k is in N m$^{-1}$; m for lengths (convert cm to m first).
- Keep $g$ as 9.8 unless told otherwise; state the value you used.
- AO2 reasoning: explain that the tension is the same throughout a light string, and that a smooth slope gives no friction along the slope.

## Common examiner mistakes

1. **Using the stretched length as the extension.** Always compute $x = L - l$ first; writing $T = \lambda L/l$ is a common error.
2. **Mixing cm and m.** Convert 8 cm to 0.08 m before using Hooke's law.
3. **Using the wrong component of weight on a slope.** Along the slope the weight component is $mg\sin\theta$; perpendicular to it is $mg\cos\theta$.
4. **Forgetting that a string cannot push.** If a tension comes out negative, the string is slack and cannot hold the body in that position.
5. **Confusing $\lambda$ and $k$.** $\lambda$ is in N and depends on the natural length; $k = \lambda/l$ is in N m$^{-1}$.
6. **Assuming the modulus of elasticity is the same for any string.** Different strings have different $\lambda$; it is given in the question for this string.
7. **Not allowing for the string's own length in total-length answers** (adding $x$ to the wrong base).
8. **Leaving answers without units or with too many figures.** Give N, m and 3 significant figures.

## Self-check quiz

1. An elastic string has modulus of elasticity 80 N and natural length 4 m. Find the tension when the extension is 0.3 m.
2. A spring has modulus of elasticity 120 N and natural length 0.6 m. Find its stiffness in N m$^{-1}$.
3. A tension of 25 N acts in an elastic string of modulus 150 N and natural length 3 m. Find the extension.
4. A spring of stiffness 500 N m$^{-1}$ hangs vertically and supports a mass of 2 kg. Find the extension ($g = 9.8$ m s$^{-2}$).
5. An elastic string of natural length 2 m and modulus 100 N is stretched to a length of 2.6 m. Find the tension.
6. State the units of the modulus of elasticity $\lambda$ and of the stiffness $k$.
7. A mass of 4 kg hangs in equilibrium from a vertical elastic string of modulus 196 N and natural length 2 m. Find the total length of the string ($g = 9.8$ m s$^{-2}$).
8. A string is found to need a push to hold a particle in place. Explain what this tells you about the model.

```youtube
id: Kvp0r0LHpSk
title: AQA A-Level Further Maths I10-01 Hooke’s Law: Introduction
channel: TLMaths
```

```youtube
id: VrZ7fnnrrXI
title: AQA A-Level Further Maths I10-02 Hooke’s Law: Example
channel: TLMaths
```

## Self-check answers

1. $T = \frac{80 \times 0.3}{4} = 6$ N. (M1, A1)
2. $k = \lambda/l = 120/0.6 = 200$ N m$^{-1}$. (M1, A1)
3. $25 = \frac{150x}{3}$, so $50x = 25$ and $x = 0.5$ m. (M1, A1)
4. $T = mg = 2 \times 9.8 = 19.6$ N; $x = T/k = 19.6/500 = 0.0392$ m (3.92 cm). (M1, A1)
5. $x = 2.6 - 2 = 0.6$ m; $T = \frac{100 \times 0.6}{2} = 30$ N. (B1, M1, A1)
6. $\lambda$ is in newtons (N); $k$ is in newtons per metre (N m$^{-1}$). (B1)
7. $T = mg = 4 \times 9.8 = 39.2$ N; $x = \frac{Tl}{\lambda} = \frac{39.2 \times 2}{196} = 0.4$ m; length $= 2.4$ m. (M1, A1, A1)
8. A string can only pull, so a negative tension means it would be slack; the string cannot push, so the model must be wrong or another force is acting. (B1)
