**Specification:** OCR A Level Mathematics A H240 — 1.05b Sine and cosine rules (Trigonometry).

## What you need to know

The basic ratios $\sin=\frac{\text{opp}}{\text{hyp}}$, $\cos=\frac{\text{adj}}{\text{hyp}}$ and $\tan=\frac{\text{opp}}{\text{adj}}$ only work in **right-angled** triangles. Most triangles in real problems (surveying, bearings, forces, vectors) are not right-angled. The **sine rule** and the **cosine rule** are two equations that work in **any** triangle, right-angled or not. With them you can find a missing side or angle from three pieces of information about the triangle.

**Analogy:** a triangle is like a three-piece jigsaw. You need one particular set of three pieces before the rules fit: the sine rule needs a matching "side and opposite angle" pair, while the cosine rule needs two sides and the angle squeezed between them. Check which pieces you hold before you choose the rule.

### 1. Labelling a triangle

1. Name the **vertices** (corners) with capital letters $A$, $B$, $C$.
2. Name each **side** with the matching lower-case letter: side $a$ is opposite angle $A$, side $b$ is opposite $B$, and side $c$ is opposite $C$.
3. Mark the angle you know or want. The side **opposite** an angle is the one that does not touch it.

The angle between two sides is called the **included angle**. An angle that is not between the two known sides is a **non-included angle**.

### 2. When to use each rule

| What you know | What you want | Rule to use |
| --- | --- | --- |
| Two angles and one side | Another side | Sine rule |
| Two sides and a **non-included** angle | Another angle | Sine rule (check the ambiguous case) |
| Two sides and the **included** angle | The third side | Cosine rule |
| All three sides | Any angle | Cosine rule (rearranged) |

If the triangle has a right angle, the basic ratios are usually faster, but both rules still give the correct answer.

### 3. The sine rule

In any triangle $ABC$:

$$\frac{a}{\sin A}=\frac{b}{\sin B}=\frac{c}{\sin C}$$

The rule also works with the fractions turned upside down: $\dfrac{\sin A}{a}=\dfrac{\sin B}{b}=\dfrac{\sin C}{c}$. Use the version with the unknown on top: to find a side put the unknown side on top, and to find an angle put the unknown angle's sine on top.

**Worked method to find a side:**

1. Pair the side you know with its opposite angle.
2. Write $\dfrac{a}{\sin A}=\dfrac{b}{\sin B}$ with the unknown side $a$ on top.
3. Multiply both sides by $\sin A$: $a=\dfrac{b\sin A}{\sin B}$.
4. Substitute, keep full calculator accuracy, and round to 3 significant figures unless told otherwise.

**Worked method to find an angle:**

1. Write $\sin A=\dfrac{a\sin B}{b}$.
2. Compute the value of $\sin A$ (it must lie between $-1$ and $1$).
3. Find the **principal** angle $A=\sin^{-1}(\cdot)$.
4. Check whether the obtuse angle $180^\circ-A$ (or $\pi-A$ radians) is also possible — see the next section.

### 4. The ambiguous case (two sides and a non-included angle)

Suppose you are given sides $a$ and $b$ and angle $B$ (not between them), and you want angle $A$. The equation $\sin A=\frac{a\sin B}{b}$ has two angles in $0^\circ$ to $180^\circ$ with the same sine, because $\sin\theta=\sin(180^\circ-\theta)$. Both can be valid triangles: this is the **ambiguous case**.

1. Find the acute value $A_1=\sin^{-1}(k)$.
2. Find the obtuse value $A_2=180^\circ-A_1$ (or $\pi-A_1$ in radians).
3. Test which values are possible: the angles of the triangle must add to $180^\circ$ ($\pi$ rad), and $A_2$ is allowed only if $A_2+B<180^\circ$.
4. If the problem gives extra information (a diagram, "the triangle is obtuse", a smallest/largest angle), use it to choose.

The rule is the same in radians: replace $180^\circ$ by $\pi$.

### 5. The cosine rule

In any triangle $ABC$:

$$a^2=b^2+c^2-2bc\cos A$$

Here $A$ is the angle **opposite** the side $a$, and $b$ and $c$ are the other two sides (the ones that include angle $A$). By relabelling: $b^2=a^2+c^2-2ac\cos B$ and $c^2=a^2+b^2-2ab\cos C$.

**To find a side:** substitute the two known sides and the included angle, then take the positive square root.

**To find an angle,** rearrange first:

$$\cos A=\frac{b^2+c^2-a^2}{2bc}$$

Then $A=\cos^{-1}\left(\dfrac{b^2+c^2-a^2}{2bc}\right)$. Because $\cos$ has only one value for each angle from $0^\circ$ to $180^\circ$, the cosine rule gives a **unique** angle — there is no ambiguous case.

When $A=90^\circ$, $\cos A=0$ and the cosine rule becomes $a^2=b^2+c^2$, which is Pythagoras' theorem.

### 6. Bearings

A **bearing** is the direction of one point from another, measured **clockwise from north**, written with three digits (for example $047^\circ$). Problems often give two bearings from one point and a distance, and ask for a distance or bearing between the other two points.

1. Draw a large, clear sketch with a north line at every point.
2. Use the facts: bearings are measured clockwise from north, so a back-bearing differs by $180^\circ$, and co-interior angles between parallel north lines add to $180^\circ$.
3. Work out the angle **inside** the triangle.
4. Apply the sine rule, cosine rule or right-angled trigonometry.
5. Convert the final angle back to a three-figure bearing if the question asks for a bearing.

## Key terms

| Term | Meaning |
| --- | --- |
| Sine rule | $\frac{a}{\sin A}=\frac{b}{\sin B}=\frac{c}{\sin C}$ for any triangle |
| Cosine rule | $a^2=b^2+c^2-2bc\cos A$ for any triangle |
| Included angle | The angle between two given sides |
| Non-included angle | An angle not between the two given sides |
| Ambiguous case | Two possible triangles when two sides and a non-included angle are given |
| Bearings | Directions measured clockwise from north, written as three digits |
| Back-bearing | The bearing of the reverse direction; differs by $180^\circ$ |
| Principal value | The value returned by $\sin^{-1}$, $\cos^{-1}$ or $\tan^{-1}$ on a calculator |
| Obtuse angle | An angle between $90^\circ$ and $180^\circ$ |
| Radian measure | Angle measured in radians, where $\pi$ rad $=180^\circ$ |
| Significant figures | The number of meaningful digits in a rounded answer |

## Worked examples

### Example 1: sine rule to find a side (2 marks)

In triangle $ABC$, angle $A=42^\circ$, angle $B=65^\circ$ and side $b=8.0$ cm. Find side $a$.

1. Pair side and opposite angle: $\dfrac{a}{\sin 42^\circ}=\dfrac{8.0}{\sin 65^\circ}$ (M1).
2. $a=\dfrac{8.0\sin 42^\circ}{\sin 65^\circ}=5.91$ cm (3 s.f.) (A1).

### Example 2: ambiguous case (3 marks)

In triangle $ABC$, $a=7.0$ cm, $b=5.0$ cm and angle $B=40^\circ$. Find the possible values of angle $A$.

1. Sine rule: $\sin A=\dfrac{a\sin B}{b}=\dfrac{7.0\sin 40^\circ}{5.0}=0.8999$ (M1).
2. $A_1=\sin^{-1}(0.8999)=64.2^\circ$ (A1).
3. The second value is $A_2=180^\circ-64.2^\circ=115.8^\circ$. Check: $115.8^\circ+40^\circ=155.8^\circ<180^\circ$, so it is valid (A1). Both $64.2^\circ$ and $115.8^\circ$ are possible.

### Example 3: cosine rule to find an angle (3 marks)

In triangle $ABC$, $a=7$ cm, $b=5$ cm and $c=6$ cm. Find angle $A$.

1. $\cos A=\dfrac{b^2+c^2-a^2}{2bc}=\dfrac{25+36-49}{2\times5\times6}$ (M1 for rearrangement, A1 for substitution).
2. $\cos A=\dfrac{12}{60}=0.2$, so $A=\cos^{-1}(0.2)=78.5^\circ$ (3 s.f.) (A1).

### Example 4: bearings (4 marks)

A boat leaves harbour $H$ and sails $12$ km on a bearing of $060^\circ$ to point $P$. A lighthouse $L$ is $8$ km from $H$ on a bearing of $130^\circ$. Find the distance $PL$.

1. The angle $PHL$ between the two bearings is $130^\circ-60^\circ=70^\circ$ (M1).
2. Use the cosine rule with $HP=12$, $HL=8$ and included angle $70^\circ$ (M1): $PL^2=12^2+8^2-2(12)(8)\cos70^\circ$.
3. $PL^2=144+64-192(0.3420)=142.3$ (A1).
4. $PL=\sqrt{142.3}=11.9$ km (3 s.f.) (A1).

## Exam technique and mark-scheme wording

- Write the rule you use before you substitute. Method marks (M1) are given for the correct rule with the values substituted, even if the arithmetic slips.
- In the sine rule, the accuracy mark (A1) expects a sensible number of significant figures: 3 s.f. is the standard when the data are given to 3 s.f., and angles are usually rounded to 1 decimal place.
- "Find the largest angle" or "find all possible values" is a signal to check the ambiguous case. A question that says "sketch" or "show that" expects the intermediate values and a reason for rejecting an invalid solution.
- When you find an angle with the cosine rule, write the rearrangement $\cos A=...$ first; rearrangements earn a method mark that a direct calculator answer may miss.
- In bearing questions, re-draw the diagram with north lines at each point; state how you found the angle inside the triangle, for example "angle $PHL=130^\circ-60^\circ=70^\circ$" (1 mark).
- When the question gives angles in radians, set the calculator to radian mode and keep the notation $\pi$ where exact values are expected. Do not accept answers that mix degrees and radians.
- If you must round an intermediate value, keep it to at least 4 significant figures and write "using unrounded value" so the final accuracy mark can still be earned.
- Units: state them in the answer ("km", "cm") and, for bearings, give three digits, for example $081^\circ$.

## Common examiner mistakes

1. Using the sine rule when the angle given is between the two known sides. Correct: that is the cosine rule case; the sine rule needs a side with its opposite angle.
2. Forgetting the ambiguous case: giving only the acute value of $A$ when two sides and a non-included angle are given. Correct: check $180^\circ-A$ as well and test whether it fits.
3. Mixing labels: putting $a$ beside angle $B$. Correct: side $a$ is always opposite angle $A$.
4. Using the cosine rule with the wrong angle: writing $a^2=b^2+c^2-2bc\cos B$. Correct: the angle must be the one opposite side $a$.
5. Measuring a bearing anticlockwise from north, or from the wrong north line. Correct: bearings are clockwise from north at the point you are starting from, and north lines at different points are parallel.
6. Having the calculator in radian (or degree) mode for the other measure. Correct: check the mode indicator before using $\sin^{-1}$, $\cos^{-1}$ or $\tan^{-1}$.
7. Rounding early: using $a=5.9$ from an earlier part to find an angle and losing the accuracy mark. Correct: store the unrounded value in the calculator.
8. Writing $\sin A=0.9$ then $A=0.9$: confusing the ratio with the angle. Correct: $A=\sin^{-1}(0.9)$ in the correct mode.

## Self-check quiz

1. In triangle $ABC$, $A=50^\circ$, $B=70^\circ$ and $a=9.0$ cm. Find $b$.
2. In triangle $ABC$, $a=10$ cm, $b=7$ cm and $c=8$ cm. Find angle $A$.
3. In triangle $ABC$, $b=6$ cm, $c=9$ cm and the included angle $A=35^\circ$. Find $a$.
4. In triangle $ABC$, $a=8$ cm, $b=6$ cm and angle $B=35^\circ$. Find the two possible values of angle $A$.
5. A point $Q$ is $15$ km from $P$ on a bearing of $075^\circ$, and $R$ is $10$ km from $P$ on a bearing of $140^\circ$. Find $QR$.
6. State which rule you would use to find angle $C$ when $a=4$, $b=7$ and $c=9$, and why.
7. Why does the cosine rule not have an ambiguous case?
8. Explain how you would find the bearing of $P$ from $Q$ when you know the bearing of $Q$ from $P$ is $120^\circ$.

```youtube
id: U2sNPD7KOyw
title: The Sine Rule and The Cosine Rule
channel: Maths Genie
```

## Self-check answers

1. $\dfrac{b}{\sin70^\circ}=\dfrac{9.0}{\sin50^\circ}$ (M1), $b=\dfrac{9.0\sin70^\circ}{\sin50^\circ}=11.0$ cm (3 s.f.) (A1).
2. $\cos A=\dfrac{7^2+8^2-10^2}{2\times7\times8}=\dfrac{13}{112}=0.1161$ (M1), $A=83.3^\circ$ (1 d.p.) (A1).
3. $a^2=6^2+9^2-2(6)(9)\cos35^\circ=36+81-108(0.8192)=28.53$ (M1), $a=5.34$ cm (3 s.f.) (A1).
4. $\sin A=\dfrac{8\sin35^\circ}{6}=0.7648$ (M1), $A_1=49.9^\circ$ (A1). $A_2=180^\circ-49.9^\circ=130.1^\circ$; check $130.1^\circ+35^\circ<180^\circ$, so both $49.9^\circ$ and $130.1^\circ$ are valid (A1).
5. Angle $QPR=140^\circ-75^\circ=65^\circ$ (M1). $QR^2=15^2+10^2-2(15)(10)\cos65^\circ=225+100-300(0.4226)=198.2$ (M1, A1). $QR=14.1$ km (3 s.f.) (A1).
6. Cosine rule, because all three sides are known and no side-opposite-angle pair is given (the cosine rule rearranged gives $\cos C$ directly) (1 mark).
7. For each angle between $0^\circ$ and $180^\circ$, $\cos$ takes each value only once, so $\cos C=k$ has a single solution in that range; $\sin$ repeats its value for acute and obtuse angles, which is why the sine rule is ambiguous (1 mark).
8. The bearing of $P$ from $Q$ is the reverse direction: add or subtract $180^\circ$ so the answer lies between $000^\circ$ and $359^\circ$; $120^\circ+180^\circ=300^\circ$ (1 mark).
