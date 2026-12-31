**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G23 Area of a triangle using ½ab sin C · **Tier:** Higher

## What you need to know

You already know that the area of a triangle is

$$\text{Area} = \frac{1}{2} \times \text{base} \times \text{perpendicular height}$$

That formula only works when you know the **perpendicular height**. Often you are told two sides and the angle between them, and no height. For those triangles, Higher tier uses this formula:

$$\text{Area} = \frac{1}{2}\,ab\,\sin C$$

Think of it as the base-and-height formula with the height replaced by $b\sin C$. In a triangle, the side labelled $b$ acts as the base, and $a\sin C$ is the perpendicular height you can work out from the sloping side $a$ using right-angle trigonometry.

### What the letters mean

In any triangle, vertices (corners) are labelled with capital letters $A$, $B$ and $C$. The side opposite each angle gets the matching small letter:

- side $a$ is opposite angle $A$;
- side $b$ is opposite angle $B$;
- side $c$ is opposite angle $C$.

In the formula $\frac{1}{2}ab\sin C$, the angle $C$ must be the angle **between** sides $a$ and $b$ — the two sides that are multiplied together. This is called the **included angle**.

You can use any matching letter pair, for example:

$$\text{Area} = \frac{1}{2}bc\sin A = \frac{1}{2}ac\sin B = \frac{1}{2}ab\sin C$$

### Using the formula

1. Find the two sides that meet at the angle you know. These are your two sides.
2. Check that the angle is the **included** angle between them.
3. Substitute into $\text{Area} = \frac{1}{2}ab\sin C$.
4. Work out $\sin C$ on your calculator in **degree mode**.
5. Give the answer with square units, such as $\text{cm}^2$ or $\text{m}^2$.

**Quick example.** A triangle has two sides of $6\ \text{cm}$ and $9\ \text{cm}$ with an included angle of $40^\circ$.

$$\text{Area} = \frac{1}{2} \times 6 \times 9 \times \sin 40^\circ = 27 \times 0.6428 \approx 17.4\ \text{cm}^2$$

### Finding a side or an angle instead

The same formula can be rearranged. Multiply both sides by 2 first to get rid of the $\frac{1}{2}$:

$$2\times\text{Area} = ab\sin C$$

- **To find an angle:** $\sin C = \dfrac{2\times\text{Area}}{ab}$ then use $\sin^{-1}$.
- **To find a side:** $a = \dfrac{2\times\text{Area}}{b\sin C}$.

Remember that $\sin\theta = \sin(180^\circ-\theta)$. So when you find an angle with $\sin^{-1}$, there can be **two** possible angles. For example, $\sin 60^\circ = \sin 120^\circ$. Read the question carefully: it may ask for "the two possible values".

### When the angle is not included

If the angle you know is not between the two known sides (for example you know two sides and an angle that is opposite one of them), the area formula does not apply straight away. Use the **sine rule** first to find the missing side or angle, then use the area formula. Drawing a labelled sketch helps you see which side is opposite which angle.

### When to use it

You use this formula when:

- the question gives two sides and the angle between them;
- the question gives the area and two sides, or the area and one side plus the included angle;
- a question says "work out the area of the triangle" and gives an angle that is not $90^\circ$.

If the triangle has a right angle, the simple formula $\frac{1}{2}\times\text{base}\times\text{height}$ is usually quicker, because $\sin 90^\circ = 1$.

## Key terms

| Term | Meaning |
| --- | --- |
| Included angle | The angle between the two sides being used in the formula |
| Opposite side | The side across from a given angle, given the matching small letter |
| Sine ratio | In a right-angled triangle, $\sin\theta = \dfrac{\text{opposite}}{\text{hypotenuse}}$ |
| $\sin^{-1}$ | The inverse sine function, used to find an angle from its sine |
| Area | The amount of space inside the triangle, in square units |
| Degree mode | The calculator setting that measures angles in degrees |
| Perpendicular height | The height that makes a right angle with the base |
| Rearrange | Make a different letter the subject of the formula |
| Ambiguous case | Two possible angles because $\sin\theta = \sin(180^\circ-\theta)$ |

## Worked examples

**Worked example 1 (exam style, 2 marks).** In triangle $ABC$, $AB = 7\ \text{cm}$, $AC = 11\ \text{cm}$ and angle $A = 52^\circ$. Work out the area of the triangle. Give your answer correct to 3 significant figures.

Sides $b=7$ and $c=11$ meet at angle $A=52^\circ$, so this is the included angle.

$$\text{Area} = \frac{1}{2} \times 7 \times 11 \times \sin 52^\circ$$

- **M1** for $\frac{1}{2} \times 7 \times 11 \times \sin 52^\circ$ (correct substitution)
- **A1** for $30.3\ \text{cm}^2$ (3 s.f.)

$$\text{Area} = 38.5 \times 0.7880 \approx 30.338 \approx 30.3\ \text{cm}^2$$

**Worked example 2 (exam style, 3 marks).** A triangle has area $42\ \text{cm}^2$. Two sides are $8\ \text{cm}$ and $12\ \text{cm}$. Work out the size of the angle between these two sides.

Start from $\text{Area} = \frac{1}{2}ab\sin C$, so $84 = 8 \times 12 \times \sin C$.

$$\sin C = \frac{2\times 42}{8\times 12} = \frac{84}{96} = 0.875$$

- **M1** for $2\times 42 = ab\sin C$ or $\sin C = \frac{84}{96}$
- **M1** for using $\sin^{-1}$ or recognising $0.875$
- **A1** for $61.0^\circ$ (or $119.0^\circ$, the two possible values)

$$C = \sin^{-1}(0.875) = 61.0^\circ \text{ (to 3 s.f.)}$$

Because $\sin(180^\circ - 61.0^\circ) = 0.875$, a second triangle with the same area has included angle $119.0^\circ$.

**Worked example 3 (exam style, 3 marks).** The area of a triangle is $60\ \text{cm}^2$. One side is $10\ \text{cm}$ and the angle between this side and a second side is $38^\circ$. Work out the length of the second side.

Let the second side be $a$. Then

$$60 = \frac{1}{2}\times 10 \times a \times \sin 38^\circ$$

$$120 = 10 \times a \times \sin 38^\circ$$

$$a = \frac{120}{10\times \sin 38^\circ} = \frac{120}{6.1566} \approx 19.49$$

- **M1** for correct rearrangement or substitution into $2A=ab\sin C$
- **M1** for dividing by $10\sin 38^\circ$
- **A1** for $19.5\ \text{cm}$ (3 s.f.)

**Worked example 4 (exam style, 2 marks).** Work out the area of a triangle with sides $9\ \text{cm}$ and $13\ \text{cm}$ and an included angle of $110^\circ$.

$$\text{Area} = \frac{1}{2} \times 9 \times 13 \times \sin 110^\circ$$

- **M1** for $\frac{1}{2}\times 9\times 13\times \sin 110^\circ$
- **A1** for $55.0\ \text{cm}^2$ (3 s.f.)

$$\text{Area} = 58.5 \times 0.9397 \approx 54.97 \approx 55.0\ \text{cm}^2$$

Note that $\sin 110^\circ$ is positive, so the answer is positive.

## Exam technique and mark-scheme wording

- **Always write the formula first.** A line such as $\text{Area} = \frac{1}{2}ab\sin C$ shows the examiner that you know the method and can earn a method mark even if a later slip changes the answer.
- **Check the angle is included.** If the angle is not between the two sides, write down that you are using the sine rule first. Do not force the area formula on the wrong angle.
- **Show the substitution with brackets.** Write $\frac{1}{2}\times 7\times 11\times \sin 52^\circ$ rather than a chain of numbers on a calculator.
- **Calculator in degrees.** A radians answer is wrong. Look at the small D or DEG on the screen.
- **Rounding.** Questions often say "correct to 3 significant figures" or "1 decimal place". Do not round until the final answer. A common instruction is "Give your answer in $\text{cm}^2$" — make sure the unit matches.
- **Finding an angle.** Do the rearrangement in steps: multiply by 2, then divide by the product of the two sides, then use $\sin^{-1}$. If the question says "work out the two possible values", use $180^\circ - \theta$.
- **"Show that" questions.** These give the answer in the question. Show enough working to reach it, then write the given value and a conclusion. For example: "Show that the area is $30.3\ \text{cm}^2$."
- **Give a reason where asked.** In a multi-step problem, state "the angle is the angle between the two sides" before substituting.
- **Watch the mark tariff.** A 2-mark area question is usually 1 mark for substitution and 1 for the answer. A 3-mark reverse problem has a mark for rearranging and a mark for solving.

## Common examiner mistakes

- **Using the non-included angle.** Picking an angle that is not between the two sides. **Correct approach:** check that the angle is between the two sides you multiply.
- **Forgetting the $\frac{1}{2}$.** Writing $ab\sin C$ instead of $\frac{1}{2}ab\sin C$. **Correct approach:** write the formula down first and substitute carefully.
- **Using the wrong side letters.** Mixing up which side is opposite which angle. **Correct approach:** label vertices with capitals and opposite sides with matching small letters, or just name the two sides that meet at the angle.
- **Calculator in radians.** Getting a strange answer such as $\sin 40 = 0.745$ (correct) against a tiny value in radian mode. **Correct approach:** check for DEG on the calculator display.
- **Forgetting $\sin^{-1}$.** Writing $\sin C = 0.875$ and stopping at $C = 0.875$. **Correct approach:** use the inverse sine to find the angle.
- **Missing the second angle.** When the question asks for "the two possible values", writing only $61.0^\circ$. **Correct approach:** remember $180^\circ - 61.0^\circ = 119.0^\circ$.
- **Rounding too early.** Rounding $\sin 38^\circ$ to $0.6$ and losing accuracy. **Correct approach:** keep the full calculator value until the final line.
- **Wrong units.** Writing $\text{cm}$ instead of $\text{cm}^2$ for an area. **Correct approach:** area is always in square units.
- **Using the formula on a non-triangle or a right angle unnecessarily.** For a right-angled triangle, $\frac{1}{2}\times\text{base}\times\text{height}$ is simpler; using $\sin 90^\circ$ still works but is slower.

## Self-check quiz

1. A triangle has sides $8\ \text{cm}$ and $10\ \text{cm}$ with an included angle of $35^\circ$. Work out its area.
2. Work out the area of a triangle with sides $6\ \text{m}$ and $9\ \text{m}$ and an included angle of $120^\circ$.
3. A triangle has area $35\ \text{cm}^2$ and two sides of $7\ \text{cm}$ and $12\ \text{cm}$. Work out the size of the included angle.
4. A triangle has area $48\ \text{m}^2$. One side is $8\ \text{m}$ and the angle between it and a second side is $40^\circ$. Work out the length of the second side.
5. Work out the area of a triangle with sides $5\ \text{cm}$ and $8\ \text{cm}$ and an included angle of $50^\circ$.
6. A triangle has area $24\ \text{cm}^2$ and two sides of $6\ \text{cm}$ and $10\ \text{cm}$. Work out the two possible values of the included angle.
7. Work out the area of a triangle with sides $12\ \text{cm}$ and $9\ \text{cm}$ and an included angle of $70^\circ$.
8. In triangle $ABC$, $a = 10\ \text{cm}$, angle $B = 55^\circ$ and angle $C = 40^\circ$. Work out the area of the triangle.

```youtube
id: 0qWal0Lp_fw
title: Finding the area of any triangle
channel: Maths Genie
```

```youtube
id: 0bvr4DkKREM
title: Proof of 1/2abSinC - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\frac{1}{2}\times 8\times 10\times \sin 35^\circ = 40\times 0.5736 \approx 22.9\ \text{cm}^2$ (3 s.f.) — M1 substitution, A1 answer.
2. $\frac{1}{2}\times 6\times 9\times \sin 120^\circ = 27\times 0.8660 \approx 23.4\ \text{m}^2$ (3 s.f.) — M1 substitution, A1 answer.
3. $\sin C = \dfrac{2\times 35}{7\times 12} = \dfrac{70}{84} = 0.8333$ so $C = \sin^{-1}(0.8333) \approx 56.4^\circ$ (1 d.p.) — M1 rearranging, M1 $\sin^{-1}$, A1 answer.
4. $a = \dfrac{2\times 48}{8\times \sin 40^\circ} = \dfrac{96}{5.142} \approx 18.7\ \text{m}$ (3 s.f.) — M1 rearranging, A1 answer.
5. $\frac{1}{2}\times 5\times 8\times \sin 50^\circ = 20\times 0.7660 \approx 15.3\ \text{cm}^2$ (3 s.f.) — M1 substitution, A1 answer.
6. $\sin C = \dfrac{2\times 24}{6\times 10} = \dfrac{48}{60} = 0.8$, so $C = 53.1^\circ$ or $180^\circ - 53.1^\circ = 126.9^\circ$ (1 d.p.) — M1 for $0.8$, A1 for both values.
7. $\frac{1}{2}\times 12\times 9\times \sin 70^\circ = 54\times 0.9397 \approx 50.7\ \text{cm}^2$ (3 s.f.) — M1 substitution, A1 answer.
8. Angle $A = 180^\circ - 55^\circ - 40^\circ = 85^\circ$. By the sine rule, $b = \dfrac{10\sin 55^\circ}{\sin 85^\circ} \approx 8.22\ \text{cm}$. Then Area $= \frac{1}{2}\times 10\times 8.22\times \sin 40^\circ \approx 26.4\ \text{cm}^2$ (3 s.f.) — M1 finding angle $A$, M1 sine rule for $b$, M1 area substitution, A1 answer.
