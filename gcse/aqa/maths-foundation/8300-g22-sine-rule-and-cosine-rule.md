**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** G22 Sine rule and cosine rule · **Tier:** Foundation

> **Higher tier only.** The sine rule and cosine rule are Higher tier content in AQA 8300. This note is included because the Foundation manifest lists the sub-point. Foundation students do not need it for their exams.

## What you need to know

SOH CAH TOA only works in **right-angled** triangles. For triangles that do not have a right angle, you need the **sine rule** or the **cosine rule**. Both rules work in any triangle.

### Labelling a triangle

Label the triangle like this:

- sides are $a$, $b$ and $c$;
- side $a$ is opposite angle $A$, side $b$ is opposite angle $B$, and side $c$ is opposite angle $C$.

The capital letter is always opposite the matching lower-case side.

### The sine rule

The sine rule connects sides and the angles opposite them:

$$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$$

It can also be written upside down, which is useful when finding an angle:

$$\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c}$$

**When to use the sine rule:** when you know an angle and the side opposite it (a matching pair), and you know one other side or angle.

**Example (finding a side).** In triangle $ABC$, angle $A = 40^\circ$, angle $B = 65^\circ$ and side $a = 8\text{ cm}$. Find side $b$.

$$\frac{b}{\sin 65^\circ} = \frac{8}{\sin 40^\circ}$$

$$b = \frac{8 \times \sin 65^\circ}{\sin 40^\circ} = 11.28\dots \approx 11.3\text{ cm}$$

**Example (finding an angle).** Side $a = 7\text{ cm}$, angle $A = 45^\circ$ and side $b = 9\text{ cm}$. Find angle $B$.

$$\frac{\sin B}{9} = \frac{\sin 45^\circ}{7}$$

$$\sin B = \frac{9 \times \sin 45^\circ}{7} = 0.909\dots$$

$$B = \sin^{-1}(0.909\dots) = 65.4\dots \approx 65.4^\circ$$

### The cosine rule

The cosine rule connects all three sides and one angle:

$$a^2 = b^2 + c^2 - 2bc\cos A$$

It is used in two ways.

**When to use it (finding a side):** when you know two sides and the angle **between** them (SAS). Use the side opposite that angle as $a$.

**Example.** Sides $b = 9\text{ cm}$, $c = 11\text{ cm}$ and the angle between them $A = 60^\circ$. Find side $a$.

$$a^2 = 9^2 + 11^2 - 2 \times 9 \times 11 \times \cos 60^\circ$$

$$a^2 = 81 + 121 - 198 \times 0.5 = 202 - 99 = 103$$

$$a = \sqrt{103} = 10.148\dots \approx 10.1\text{ cm}$$

**When to use it (finding an angle):** when you know all three sides (SSS). Rearrange the rule for $\cos A$:

$$\cos A = \frac{b^2 + c^2 - a^2}{2bc}$$

**Example.** Sides $a = 8\text{ cm}$, $b = 6\text{ cm}$ and $c = 9\text{ cm}$. Find angle $A$.

$$\cos A = \frac{6^2 + 9^2 - 8^2}{2 \times 6 \times 9} = \frac{36 + 81 - 64}{108} = \frac{53}{108} = 0.4907\dots$$

$$A = \cos^{-1}(0.4907\dots) = 60.6\dots \approx 60.6^\circ$$

### Choosing the right rule

| What you know | What you want | Rule |
| --- | --- | --- |
| Two angles and a side | Find a side | Sine rule |
| Two sides and an angle opposite one of them | Find an angle | Sine rule |
| Two sides and the angle between them (SAS) | Find the third side | Cosine rule |
| All three sides (SSS) | Find an angle | Cosine rule |

If the triangle has a right angle, SOH CAH TOA is usually quicker. Never use the sine rule or cosine rule when a simple right-angled triangle method will do.

### Pythagoras as a special case

If angle $A = 90^\circ$, then $\cos 90^\circ = 0$, so the cosine rule becomes:

$$a^2 = b^2 + c^2 - 2bc(0) = b^2 + c^2$$

which is Pythagoras' theorem. So the cosine rule agrees with Pythagoras for right-angled triangles.

## Key terms

| Term | Meaning |
| --- | --- |
| Sine rule | $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$ |
| Cosine rule | $a^2 = b^2 + c^2 - 2bc\cos A$ |
| Angle opposite | The angle facing a given side in a triangle |
| Included angle | The angle between two given sides |
| SAS | Two sides and the angle between them |
| SSS | All three sides known |
| Non-right-angled triangle | A triangle without a $90^\circ$ angle |
| Inverse function | $\sin^{-1}$ or $\cos^{-1}$, used to find an angle |
| Degree | A unit of angle; $360^\circ$ is a full turn |
| Accuracy | How rounded the final answer should be |

## Worked examples

**Worked example 1 (exam style, 3 marks).** In triangle $ABC$, angle $A = 35^\circ$, angle $B = 70^\circ$ and side $a = 6\text{ cm}$. Work out side $b$. Give your answer correct to 1 decimal place.

- $\frac{b}{\sin 70^\circ} = \frac{6}{\sin 35^\circ}$ (M1 for the sine rule).
- $b = \frac{6 \times \sin 70^\circ}{\sin 35^\circ}$ (M1 for rearranging).
- $b = \frac{5.638\dots}{0.5736\dots} = 9.830\dots \approx 9.8\text{ cm}$ (A1).

**Worked example 2 (exam style, 3 marks).** In triangle $ABC$, side $a = 9\text{ cm}$, side $b = 11\text{ cm}$ and angle $C = 50^\circ$. Work out side $c$. Give your answer correct to 3 significant figures.

- $c^2 = 9^2 + 11^2 - 2 \times 9 \times 11 \times \cos 50^\circ$ (M1 for the cosine rule).
- $c^2 = 81 + 121 - 198 \times 0.6428\dots = 202 - 127.27\dots = 74.72\dots$ (M1 for evaluating).
- $c = \sqrt{74.72\dots} = 8.644\dots \approx 8.64\text{ cm}$ (A1).

**Worked example 3 (exam style, 3 marks).** A triangle has sides $a = 10\text{ cm}$, $b = 7\text{ cm}$ and $c = 8\text{ cm}$. Work out the angle opposite the side of length $10\text{ cm}$. Give your answer correct to 1 decimal place.

- Let $A$ be the angle opposite side $a = 10$. $\cos A = \frac{7^2 + 8^2 - 10^2}{2 \times 7 \times 8}$ (M1 for the cosine rule arranged for cos).
- $\cos A = \frac{49 + 64 - 100}{112} = \frac{13}{112} = 0.1160\dots$ (M1).
- $A = \cos^{-1}(0.1160\dots) = 83.3\dots \approx 83.3^\circ$ (A1).

**Worked example 4 (exam style, 4 marks).** In triangle $ABC$, side $a = 8\text{ cm}$, side $b = 6\text{ cm}$ and angle $A = 55^\circ$. Work out angle $B$. Give your answer correct to 1 decimal place.

- $\frac{\sin B}{6} = \frac{\sin 55^\circ}{8}$ (M1 for the sine rule with angles on top).
- $\sin B = \frac{6 \times \sin 55^\circ}{8} = 0.6143\dots$ (M1 for rearranging).
- $B = \sin^{-1}(0.6143\dots) = 37.91\dots \approx 37.9^\circ$ (A1).
- The answer is sensible because side $b$ is shorter than side $a$, so angle $B$ is smaller than angle $A = 55^\circ$ (B1).

## Exam technique and mark-scheme wording

- **Draw and label the triangle first.** Write $a$, $b$, $c$ and $A$, $B$, $C$. Remember that side $a$ is opposite angle $A$.
- **Decide which rule before substituting.** Check for a matching side-and-angle pair for the sine rule, or two sides with the included angle for the cosine rule.
- **Write the rule as a formula first.** $\frac{a}{\sin A} = \frac{b}{\sin B}$ or $a^2 = b^2 + c^2 - 2bc\cos A$ earns a method mark and keeps your working clear.
- **Use brackets on your calculator.** For the cosine rule, enter the whole $2bc\cos A$ term carefully. A missing bracket is a common source of error.
- **Remember the sign.** $\cos$ is negative for obtuse angles, so subtracting a negative term adds it. This is how the cosine rule works for obtuse triangles.
- **Round only at the end.** Keep the full calculator value until the final answer. With no instruction, give 3 significant figures.
- **Units:** sides are lengths (cm or m); angles are in degrees ($^\circ$).
- **"Show that" questions:** start from the rule and substitute, then show the result given in the question.
- **Check the angle is sensible.** The largest angle is opposite the longest side and the smallest angle is opposite the shortest side.

## Common examiner mistakes

- **Using the sine rule in the wrong form.** For finding an angle, write $\frac{\sin A}{a} = \frac{\sin B}{b}$ (sines on top). For finding a side, $a$ goes on top: $\frac{a}{\sin A} = \frac{b}{\sin B}$.
- **Putting a side opposite the wrong angle.** Side $a$ must be opposite angle $A$ in both the sine rule and the cosine rule.
- **Forgetting a bracket in the cosine rule.** $a^2 = b^2 + c^2 - 2bc\cos A$ means subtract $(2bc\cos A)$, not just $2bc$ and not just $\cos A$.
- **Using the cosine rule when the sine rule is quicker, or the other way round.** Look at what you know: matching side-and-angle pair means sine rule; SAS or SSS means cosine rule.
- **Using SOH CAH TOA on a non-right-angled triangle.** SOH CAH TOA only works for right angles.
- **Forgetting to use the inverse function for an angle.** If you have $\sin B = 0.614$, write $B = \sin^{-1}(0.614)$, not $B = \sin 0.614$.
- **Rounding too early.** Rounding to 1 decimal place midway can change the final mark.
- **Calculator in the wrong angle mode.** Check it is in degrees before you start.

## Self-check quiz

1. State the sine rule for triangle $ABC$.
2. State the cosine rule for side $a$.
3. In triangle $ABC$, angle $A = 50^\circ$, angle $B = 70^\circ$ and side $a = 7\text{ cm}$. Work out side $b$, correct to 1 decimal place.
4. In triangle $ABC$, side $b = 8\text{ cm}$, side $c = 10\text{ cm}$ and angle $A = 65^\circ$. Work out side $a$, correct to 3 significant figures.
5. A triangle has sides $5\text{ cm}$, $7\text{ cm}$ and $9\text{ cm}$. Work out the angle opposite the $9\text{ cm}$ side, correct to 1 decimal place.
6. In triangle $ABC$, side $a = 6\text{ cm}$, side $b = 5\text{ cm}$ and angle $A = 60^\circ$. Work out angle $B$, correct to 1 decimal place.
7. Explain how the cosine rule becomes Pythagoras' theorem when angle $A = 90^\circ$.
8. A triangle has sides $a = 12\text{ cm}$, $b = 10\text{ cm}$ and angle $C = 40^\circ$. Work out side $c$, correct to 1 decimal place.

```youtube
id: 7xeLeDulY60
title: The Sine Rule - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: pfjSlf0yKQY
title: The Cosine Rule - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$. (B1.)
2. $a^2 = b^2 + c^2 - 2bc\cos A$. (B1.)
3. $\frac{b}{\sin 70^\circ} = \frac{7}{\sin 50^\circ}$, so $b = \frac{7\sin 70^\circ}{\sin 50^\circ} = 8.588\dots \approx 8.6\text{ cm}$. (M1, A1.)
4. $a^2 = 8^2 + 10^2 - 2 \times 8 \times 10 \times \cos 65^\circ = 64 + 100 - 160 \times 0.4226\dots = 164 - 67.62\dots = 96.38\dots$, so $a = \sqrt{96.38\dots} = 9.817\dots \approx 9.82\text{ cm}$. (M1, A1.)
5. Let $A$ be the angle opposite $9$. $\cos A = \frac{5^2 + 7^2 - 9^2}{2 \times 5 \times 7} = \frac{25 + 49 - 81}{70} = \frac{-7}{70} = -0.1$, so $A = \cos^{-1}(-0.1) = 95.739\dots \approx 95.7^\circ$. (M1, A1.)
6. $\frac{\sin B}{5} = \frac{\sin 60^\circ}{6}$, so $\sin B = \frac{5\sin 60^\circ}{6} = 0.7217\dots$, so $B = \sin^{-1}(0.7217\dots) = 46.194\dots \approx 46.2^\circ$. (M1, A1.)
7. When $A = 90^\circ$, $\cos A = \cos 90^\circ = 0$, so $-2bc\cos A = 0$ and the rule becomes $a^2 = b^2 + c^2$, which is Pythagoras' theorem. (B1, B1.)
8. $c^2 = 12^2 + 10^2 - 2 \times 12 \times 10 \times \cos 40^\circ = 144 + 100 - 240 \times 0.7660\dots = 244 - 183.85\dots = 60.15\dots$, so $c = \sqrt{60.15\dots} = 7.755\dots \approx 7.8\text{ cm}$. (M1, A1.)

