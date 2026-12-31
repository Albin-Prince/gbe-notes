**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** G22 Sine rule and cosine rule · **Tier:** Higher

## What you need to know

SOHCAHTOA and Pythagoras only work in **right-angled** triangles. Many triangles in exams have no right angle. For those, Higher tier gives you two new tools: the **sine rule** and the **cosine rule**.

First, learn the labelling. In a triangle, the side opposite angle $A$ is called $a$, the side opposite angle $B$ is called $b$, and the side opposite angle $C$ is called $c$. A side and its opposite angle are a **matching pair**.

### The sine rule

The sine rule says that each side divided by the sine of its opposite angle is the same for all three pairs:

$$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$$

You can also write it upside down, which is handy when you are finding an angle:

$$\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c}$$

**When to use it:** when you know a **side and its opposite angle** (a matching pair), plus one other side or angle.

- To find a side: put the unknown side on the top.
- To find an angle: put the unknown angle on the top.

### The cosine rule

The cosine rule says:

$$a^2 = b^2 + c^2 - 2bc\cos A$$

**When to use it:**

- You know **two sides and the angle between them** (the included angle) and want the third side. This is the form above.
- You know **all three sides** and want an angle. Rearrange it to:

$$\cos A = \frac{b^2 + c^2 - a^2}{2bc}$$

Here $A$ is the angle opposite the side $a$ that you want to find. So put the side opposite the unknown angle first in the numerator.

### How to choose the rule

| What you know | What you want | Rule to use |
| --- | --- | --- |
| A side and its opposite angle, plus another side | Third side | Sine rule |
| A side and its opposite angle, plus another angle | Third angle/side | Sine rule |
| Two sides and the angle between them | Third side | Cosine rule |
| All three sides | An angle | Cosine rule (rearranged) |
| A right-angled triangle | Any side or angle | SOHCAHTOA or Pythagoras |

Draw and label the triangle first. Mark the matching pairs. If you can see a matching pair, the sine rule is usually the quicker route.

### Worked through the method

**Side with the cosine rule.** Find side $a$ when $b = 9\ \text{cm}$, $c = 12\ \text{cm}$ and angle $A = 48^\circ$.

1. Substitute: $a^2 = 9^2 + 12^2 - 2 \times 9 \times 12 \times \cos 48^\circ$. **(M1)**
2. Work out: $a^2 = 81 + 144 - 216 \times 0.6691 = 225 - 144.53 = 80.47$. **(M1)**
3. Square root: $a = \sqrt{80.47} = 8.97\ \text{cm}$ (3 s.f.). **(A1)**

**Angle with the cosine rule.** Find angle $A$ when $a = 7\ \text{cm}$, $b = 8\ \text{cm}$ and $c = 9\ \text{cm}$.

1. Write the rearranged rule: $\cos A = \frac{b^2 + c^2 - a^2}{2bc}$. **(M1)**
2. Substitute: $\cos A = \frac{8^2 + 9^2 - 7^2}{2 \times 8 \times 9} = \frac{64 + 81 - 49}{144} = \frac{96}{144} = 0.6667$. **(M1)**
3. Use $\cos^{-1}$: $A = 48.2^\circ$ (3 s.f.). **(A1)**

### The angle caveat (sine rule for an angle)

When you use the sine rule to find an angle, your calculator gives the acute answer. A sine value can belong to two angles that add to $180^\circ$ (for example $\sin 30^\circ = \sin 150^\circ$). If the diagram shows an obtuse angle, use $180^\circ - \text{calculator answer}$. The diagram tells you which angle is correct.

## Key terms

| Term | Meaning |
| --- | --- |
| Sine rule | $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$ |
| Cosine rule | $a^2 = b^2 + c^2 - 2bc\cos A$ |
| Matching pair | A side and the angle opposite it |
| Included angle | The angle between two given sides |
| Opposite side | The side across from a given angle |
| Obtuse angle | An angle greater than $90^\circ$ but less than $180^\circ$ |
| Acute angle | An angle between $0^\circ$ and $90^\circ$ |
| $\cos^{-1}$ | The inverse cosine key, used to turn a cosine value back into an angle |
| 3 significant figures (3 s.f.) | Rounding an answer to three significant figures, the usual exam convention |
| Non-right-angled triangle | A triangle with no $90^\circ$ angle |

## Worked examples

**Worked example 1 (3 marks).** In triangle $ABC$, $A = 40^\circ$, $B = 75^\circ$ and $a = 8\ \text{cm}$. Find $b$ to 3 significant figures.

1. These are matching pairs, so use the sine rule: $\frac{b}{\sin 75^\circ} = \frac{8}{\sin 40^\circ}$. **(M1)**
2. Rearrange: $b = \frac{8 \times \sin 75^\circ}{\sin 40^\circ}$. **(M1)**
3. Work out: $b = \frac{8 \times 0.9659}{0.6428} = 12.0\ \text{cm}$ (3 s.f.). **(A1)**

Answer: $b = 12.0\ \text{cm}$.

**Worked example 2 (3 marks).** A triangle has sides $b = 9\ \text{cm}$ and $c = 12\ \text{cm}$, with angle $A = 48^\circ$ between them. Find side $a$.

1. Two sides and the included angle: use the cosine rule. $a^2 = 9^2 + 12^2 - 2 \times 9 \times 12 \times \cos 48^\circ$. **(M1)**
2. Work out: $a^2 = 81 + 144 - 144.53 = 80.47$. **(M1)**
3. Take the square root: $a = 8.97\ \text{cm}$ (3 s.f.). **(A1)**

Answer: $a = 8.97\ \text{cm}$.

**Worked example 3 (2 marks).** In triangle $ABC$, $a = 10\ \text{cm}$, $A = 35^\circ$ and $B = 80^\circ$. Find $b$.

1. Sine rule: $\frac{b}{\sin 80^\circ} = \frac{10}{\sin 35^\circ}$. **(M1)**
2. $b = \frac{10 \times \sin 80^\circ}{\sin 35^\circ} = 17.2\ \text{cm}$ (3 s.f.). **(A1)**

Answer: $b = 17.2\ \text{cm}$.

**Worked example 4 (3 marks).** A triangle has sides $a = 6\ \text{cm}$, $b = 7\ \text{cm}$ and $c = 8\ \text{cm}$. Find angle $A$.

1. Three sides: use the rearranged cosine rule. $\cos A = \frac{7^2 + 8^2 - 6^2}{2 \times 7 \times 8}$. **(M1)**
2. Work out: $\cos A = \frac{49 + 64 - 36}{112} = \frac{77}{112} = 0.6875$. **(M1)**
3. $A = \cos^{-1}(0.6875) = 46.6^\circ$ (3 s.f.). **(A1)**

Answer: $A = 46.6^\circ$.

**Worked example 5 (3 marks, word context).** A ship sails from port $P$ to point $Q$, $12\ \text{km}$ away. The bearing of a lighthouse $L$ from $P$ is $040^\circ$, and from $Q$ the bearing is $310^\circ$. The angle at $P$ in the triangle is $65^\circ$ and the angle at $Q$ is $50^\circ$. The lighthouse is $d$ km from $Q$, and $d$ is opposite the $65^\circ$ angle. Find $d$.

1. The angle at $L$ is $180^\circ - 65^\circ - 50^\circ = 65^\circ$. The side $PQ = 12$ is opposite $65^\circ$. **(M1)**
2. Sine rule: $\frac{d}{\sin 65^\circ} = \frac{12}{\sin 65^\circ}$. **(M1)**
3. $d = 12\ \text{km}$. **(A1)**

Answer: $d = 12\ \text{km}$.

## Exam technique and mark-scheme wording

- **Always state the rule first.** Write the sine rule or cosine rule before you substitute. This usually earns the first method mark (M1) and shows the examiner your plan.
- **Keep the unknown on the top where you can.** For the sine rule, if you are finding a side, start from $\frac{\text{unknown}}{\sin(\text{angle})} = \frac{\text{known side}}{\sin(\text{known angle})}$.
- **The M and A marks.** In AQA mark schemes the M mark is for correct substitution into the correct rule; the A mark is for the correct final answer. Follow-through (ft) is sometimes allowed after an arithmetic slip.
- **Do not round early.** Keep the full calculator value until the final step, then round to 3 significant figures unless the question says otherwise.
- **Show the square root.** For a side from the cosine rule, write $a = \sqrt{\text{your value}}$; leaving $a^2$ earns no answer mark.
- **Angle mark for the reverse cosine rule.** Write $\cos A = \ldots$, then $A = \cos^{-1}(\ldots)$. Remember to include the degree symbol.
- **"Give your answer in degrees to 1 decimal place"** or "to 3 significant figures" tells you the rounding needed. If no rounding is given, 3 s.f. is the standard.
- **Check the diagram** for obtuse angles before trusting the calculator's angle from the sine rule.

## Common examiner mistakes

- **Using SOHCAHTOA on a non-right-angled triangle.** SOHCAHTOA only works in a right-angled triangle. Check for a right angle first.
- **Pairing the wrong side with the angle.** In the sine rule, $a$ must be opposite $A$. A common error is writing $\frac{a}{\sin B} = \frac{b}{\sin A}$ with the labels mixed up.
- **Using the cosine rule when the sine rule works.** If you know a side and its opposite angle, use the sine rule; it is quicker and less error-prone.
- **Forgetting the minus sign in the cosine rule.** It is $a^2 = b^2 + c^2 - 2bc\cos A$, not $+$.
- **Using the wrong two sides in the rearranged cosine rule.** For angle $A$, the denominator is $2bc$ and the other two sides $b$ and $c$ are the ones that meet at angle $A$. The numerator is $b^2 + c^2 - a^2$.
- **Calculator in radians.** Make sure the calculator is in degree mode; otherwise every answer is wrong.
- **Rounding in the middle.** Do not round $\cos 48^\circ$ to $0.67$ too early; it changes the final answer.
- **Forgetting to take the square root.** If the cosine rule gives $a^2 = 80.47$, the side is $\sqrt{80.47} = 8.97$, not $80.47$.
- **Ignoring the obtuse possibility.** When the sine rule finds an angle, check the diagram. If the angle is obtuse, use $180^\circ - \text{answer}$.

## Self-check quiz

1. State the sine rule.
2. State the cosine rule for side $a$.
3. State the rearranged cosine rule for $\cos A$.
4. In triangle $ABC$, $a = 8\ \text{cm}$, $A = 40^\circ$ and $B = 75^\circ$. Find $b$ to 3 s.f.
5. Find the side $x$ when two sides are $5\ \text{cm}$ and $7\ \text{cm}$ and the included angle is $60^\circ$. Give your answer to 3 s.f.
6. Find angle $A$ when $a = 5\ \text{cm}$, $b = 6\ \text{cm}$ and $c = 7\ \text{cm}$. Give your answer to 1 d.p.
7. In triangle $ABC$, $b = 10\ \text{cm}$, $B = 30^\circ$ and $c = 14\ \text{cm}$. Find angle $C$.
8. A triangle has sides $a = 9\ \text{cm}$, $b = 11\ \text{cm}$ and $c = 13\ \text{cm}$. Find angle $B$ to 1 d.p.

```youtube
id: 7xeLeDulY60
title: The Sine Rule - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: 3H3u92WJAjw
title: Cosine rule - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$. (1 mark)
2. $a^2 = b^2 + c^2 - 2bc\cos A$. (1 mark)
3. $\cos A = \frac{b^2 + c^2 - a^2}{2bc}$. (1 mark)
4. $b = \frac{8 \times \sin 75^\circ}{\sin 40^\circ} = 12.0\ \text{cm}$. (M1 for sine rule substitution, A1 for answer)
5. $x^2 = 5^2 + 7^2 - 2 \times 5 \times 7 \times \cos 60^\circ = 25 + 49 - 70 \times 0.5 = 39$. $x = \sqrt{39} = 6.24\ \text{cm}$ (3 s.f.). (M1, M1, A1)
6. $\cos A = \frac{6^2 + 7^2 - 5^2}{2 \times 6 \times 7} = \frac{36 + 49 - 25}{84} = \frac{60}{84} = 0.7143$. $A = 44.4^\circ$ (1 d.p.). (M1 for substitution, M1 for value, A1)
7. Sine rule: $\frac{\sin C}{14} = \frac{\sin 30^\circ}{10}$. So $\sin C = \frac{14 \times 0.5}{10} = 0.7$, $C = 44.4^\circ$ (or $135.6^\circ$ if the diagram shows an obtuse angle). (M1, M1, A1)
8. $\cos B = \frac{9^2 + 13^2 - 11^2}{2 \times 9 \times 13} = \frac{81 + 169 - 121}{234} = \frac{129}{234} = 0.5513$. $B = 56.6^\circ$ (1 d.p.). (M1, M1, A1)
