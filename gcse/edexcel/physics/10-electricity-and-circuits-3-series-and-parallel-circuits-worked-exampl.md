**Specification:** Edexcel GCSE Physics 1PH0 / 1SC0 — Topic 10: Electricity and Circuits (Series and parallel circuits). **Tier:** Combined and Separate.

## What you need to know

### 1. Two ways to connect components

There are two ways to join components in a circuit:

- In **series**, the components are joined one after another in a single loop. There is only one path for the charge to take.
- In **parallel**, the circuit splits into branches. Each branch is a separate path for the charge.

**Analogy:** a series circuit is like a single-lane road with roadworks in three places. Every car (charge) must pass through all three roadworks one after another. A parallel circuit is like a motorway with extra lanes added: cars can take different routes at the same time, and a block in one lane still leaves the other lanes open.

### 2. Series circuits

In a series circuit:

1. **The current is the same at every point.** There is only one path, so all the charge that flows through the cell flows through every component. $I = I_1 = I_2 = \dots$
2. **The potential differences add up to the supply p.d.** The charge transfers energy to each component in turn, so the energy transferred per coulomb is shared out. $V_{\text{supply}} = V_1 + V_2 + \dots$
3. **The total resistance is the sum of the resistances.** Each resistor slows the charge, so the effects add up. $R_{\text{total}} = R_1 + R_2 + \dots$
4. **If one component stops working, the whole circuit stops.** An open switch or a broken filament breaks the only path, so no charge flows anywhere.

Because adding a resistor in series increases the total resistance, the current from a fixed supply falls. A larger share of the supply p.d. goes across the larger resistance:

$$V_1 = I R_1 \qquad \text{and} \qquad V_2 = I R_2$$

Since the current $I$ is the same, the bigger resistance gets the bigger p.d.

Two identical lamps in series each get half of the supply p.d. and are dimmer than one lamp on its own connected to the same supply.

### 3. Parallel circuits

In a parallel circuit:

1. **The potential difference across each branch is the same**, and it equals the p.d. of the supply. Each branch is connected directly across the cell. $V = V_1 = V_2 = \dots$
2. **The current from the supply splits between the branches.** The total current is the sum of the branch currents: $I = I_1 + I_2 + \dots$
3. **The current in each branch depends on that branch's resistance:** $I_1 = \frac{V}{R_1}$. A small resistance branch takes a large current.
4. **The total resistance is less than the resistance of any single branch.** Adding a branch gives the charge another path, so the total opposition falls and the total current rises.
5. **If one branch breaks, the other branches keep working.** Each branch is a separate loop.

For two resistors in parallel, the total resistance is found from:

$$\frac{1}{R_{\text{total}}} = \frac{1}{R_1} + \frac{1}{R_2}$$

**Important:** calculate $\frac{1}{R_{\text{total}}}$ first. Then press the reciprocal key ($x^{-1}$) or divide 1 by that value to get $R_{\text{total}}$.

**Why is this useful?** Adding a resistor in parallel decreases the total resistance of the circuit. This feels wrong to many students, because "adding a resistor should slow things down". But think of the motorway: adding a lane does not narrow the road. The new resistor is a new path, so more current flows from the supply in total.

### 4. Series or parallel?

| Feature | Series | Parallel |
| --- | --- | --- |
| Current | $I = I_1 = I_2$ (same everywhere) | $I = I_1 + I_2$ (total splits) |
| Potential difference | $V = V_1 + V_2$ (shared) | $V = V_1 = V_2$ (same on each branch) |
| Total resistance | $R = R_1 + R_2$ (increases) | $\frac{1}{R} = \frac{1}{R_1} + \frac{1}{R_2}$ (decreases) |
| If one component breaks | Whole circuit stops | Other branches keep working |
| Example | Old fairy lights on one wire | Sockets and lights in a house |

**Why are houses wired in parallel?** Every appliance in a house must get the full mains p.d. of 230 V. Each appliance must also be able to be switched on and off separately, and a failed lamp must not switch off every socket. Parallel wiring gives both: the same p.d. across every branch and separate paths.

![Series and parallel circuits](images/edexcel/physics/edex2-series-parallel.png)

### 5. Solving series circuit problems (numbered steps)

1. Find the total resistance: $R_{\text{total}} = R_1 + R_2 + \dots$
2. Use $I = \frac{V}{R_{\text{total}}}$ to find the current from the supply.
3. The current through every component is the same as this current.
4. Find the p.d. across each component with $V = I R$.
5. Check that the p.d.s add up to the supply p.d.

### 6. Solving parallel circuit problems (numbered steps)

1. The p.d. across each branch is the supply p.d.
2. Find the current in each branch: $I_1 = \frac{V}{R_1}$, $I_2 = \frac{V}{R_2}$, and so on.
3. Add the branch currents to get the total current: $I = I_1 + I_2$.
4. Find the total resistance from $R_{\text{total}} = \frac{V}{I}$. The answer must be smaller than the smallest branch resistance.
5. Alternatively, use $\frac{1}{R} = \frac{1}{R_1} + \frac{1}{R_2}$ and take the reciprocal at the end.

## Key terms

| Term | Meaning |
| --- | --- |
| Series circuit | A circuit with one loop, so components are joined one after another and the current is the same everywhere. |
| Parallel circuit | A circuit with two or more branches between the same two points. |
| Branch | One path in a parallel circuit. |
| Total resistance | The combined resistance of all the components in a circuit, in ohms ($\Omega$). |
| Current | The rate of flow of charge, in amperes (A); same everywhere in series, shared in parallel. |
| Potential difference | Energy transferred per coulomb, in volts (V); shared in series, same on each branch in parallel. |
| Ohm's law | $V = I R$; the p.d. across a resistor is its resistance times the current through it. |
| Junction | A point in a circuit where a wire splits into branches or joins back together. |
| Conservation of charge | The total current entering a junction equals the total current leaving it. |
| Reciprocal | One divided by the number; the reciprocal key ($x^{-1}$) on a calculator. |
| Supply p.d. | The potential difference provided by the cell or battery. |
| Open circuit | A break in the circuit so that no current flows. |

## Worked examples

### Example 1: resistors in series

A 12 V battery is connected in series with a $4.0\ \Omega$ resistor and an $8.0\ \Omega$ resistor. Calculate: (a) the total resistance, (b) the current, (c) the p.d. across each resistor.

**Model answer:**

(a) $R_{\text{total}} = 4.0 + 8.0 = 12\ \Omega$ (1 mark)

(b) $I = \frac{V}{R} = \frac{12\text{ V}}{12\ \Omega} = 1.0\text{ A}$ (1 mark)

(c) Across the $4.0\ \Omega$ resistor: $V_1 = I R_1 = 1.0 \times 4.0 = 4.0\text{ V}$. (1 mark)
Across the $8.0\ \Omega$ resistor: $V_2 = I R_2 = 1.0 \times 8.0 = 8.0\text{ V}$. (1 mark)

Check: $4.0 + 8.0 = 12\text{ V}$, which equals the supply p.d. The larger resistor gets the larger share of the p.d.

### Example 2: resistors in parallel

A 12 V battery is connected in parallel with a $6.0\ \Omega$ resistor and a $12\ \Omega$ resistor. Calculate: (a) the current in each branch, (b) the total current, (c) the total resistance.

**Model answer:**

(a) Branch 1: $I_1 = \frac{V}{R_1} = \frac{12\text{ V}}{6.0\ \Omega} = 2.0\text{ A}$. (1 mark)
Branch 2: $I_2 = \frac{V}{R_2} = \frac{12\text{ V}}{12\ \Omega} = 1.0\text{ A}$. (1 mark)

(b) $I_{\text{total}} = I_1 + I_2 = 2.0 + 1.0 = 3.0\text{ A}$. (1 mark)

(c) $R_{\text{total}} = \frac{V}{I} = \frac{12\text{ V}}{3.0\text{ A}} = 4.0\ \Omega$. (1 mark)

Check with the reciprocal rule: $\frac{1}{R} = \frac{1}{6.0} + \frac{1}{12} = \frac{2}{12} + \frac{1}{12} = \frac{3}{12} = \frac{1}{4.0}$, so $R = 4.0\ \Omega$. The answer, $4.0\ \Omega$, is less than the smallest branch resistance, $6.0\ \Omega$, as it must be.

### Example 3: a series calculation with a missing quantity

In a series circuit a 6.0 V battery drives a current of 0.20 A. Resistor A has resistance $10\ \Omega$. Calculate the resistance of resistor B.

**Model answer:**

Step 1: total resistance $R = \frac{V}{I} = \frac{6.0\text{ V}}{0.20\text{ A}} = 30\ \Omega$. (1 mark)

Step 2: p.d. across A: $V_A = I R_A = 0.20 \times 10 = 2.0\text{ V}$. (1 mark)

Step 3: p.d. across B: $V_B = 6.0 - 2.0 = 4.0\text{ V}$. (1 mark)

Step 4: $R_B = \frac{V_B}{I} = \frac{4.0\text{ V}}{0.20\text{ A}} = 20\ \Omega$. (1 mark)

Alternative: $R_B = R_{\text{total}} - R_A = 30 - 10 = 20\ \Omega$.

### Example 4: explaining brightness

Two identical lamps are connected to a 6.0 V battery: first in series, then in parallel. Explain why the lamps are brighter in parallel. (3 marks)

**Model answer:**

1. In parallel, each lamp gets the full 6.0 V, so each lamp has the full p.d. across it. (1 mark)
2. In series, the p.d. is shared equally, so each lamp gets only 3.0 V. (1 mark)
3. Also, in series the total resistance is doubled, so the current is smaller; the total power transferred is less. In parallel, each lamp draws its own current from the battery, and the total resistance is lower. (1 mark)

## Exam technique and mark-scheme wording

- **Command words.** "Calculate" needs the equation, substitution and answer with unit. "Explain" needs a cause-and-effect chain. "State" means a short fact, for example "In a parallel circuit, the p.d. across each branch is the same."
- **Show the intermediate steps.** In a multi-step circuit question, write the total resistance, then the current, then each p.d. An error early on is followed through (**error carried forward**), so you can still get the later marks if your method is clear.
- **Always name the quantity.** Write "current through the lamp", "p.d. across the resistor", "total resistance". Do not write "it" without saying what "it" is.
- **Wording that earns marks:**
  - "In series, the current is the same through every component."
  - "In parallel, the potential difference across each branch is the same as the supply p.d."
  - "Adding a resistor in parallel provides another path, so the total resistance decreases."
  - "Adding a resistor in series increases the total resistance."
- **Check your answers.** For series, the p.d.s must add to the supply p.d. For parallel, the total resistance must be smaller than the smallest branch resistance, and the total current must be bigger than any single branch current.
- **Core practical link.** A question may ask you to compare series and parallel circuits by measuring current and p.d. Say where the meters go: ammeter in series to measure the current through a component, voltmeter in parallel across it.

## Common examiner mistakes

1. **Saying adding a resistor in parallel increases the total resistance.** It decreases the total resistance, because there is an extra path for the charge.
2. **Forgetting to take the reciprocal in the parallel rule.** $\frac{1}{R} = \frac{1}{6} + \frac{1}{3} = \frac{1}{2}$ gives $\frac{1}{R} = \frac{1}{2}\ \Omega^{-1}$, so $R = 2\ \Omega$. The answer is not $\frac{1}{2}\ \Omega$.
3. **Adding resistances in parallel as if they were in series.** $R = 6 + 3 = 9\ \Omega$ is wrong for a parallel pair.
4. **Thinking the current is used up.** In a series circuit the current after a lamp equals the current before it; in parallel, the current splits but the total is conserved.
5. **Saying the p.d. splits in parallel.** In parallel the p.d. across each branch is the same; it is the current that splits.
6. **Forgetting that a break in one branch stops the whole series circuit.** In series, one broken lamp switches every lamp off; in parallel, only that branch stops.
7. **Leaving the final answer without a unit.** Write "$30\ \Omega$", "$0.20\text{ A}$" and "$2.0\text{ V}$".
8. **Writing "amps" instead of "A" and "ohms" instead of "$\Omega$".** Use the unit symbols A, V and $\Omega$ in working.

## Self-check quiz

1. In a series circuit, how does the current through the first component compare with the current through the second?
2. In a parallel circuit, how does the p.d. across each branch compare with the supply p.d.?
3. State the rule for the total resistance of two resistors in series.
4. State the rule for the total resistance of two resistors in parallel.
5. A 9.0 V battery is connected in series with a $2.0\ \Omega$ resistor and a $4.0\ \Omega$ resistor. Calculate the current.
6. A 6.0 V supply is connected in parallel with a $3.0\ \Omega$ resistor and a $6.0\ \Omega$ resistor. Calculate the total current.
7. Calculate the total resistance of a $3.0\ \Omega$ resistor and a $6.0\ \Omega$ resistor in parallel.
8. Explain why lamps in a house are wired in parallel, not in series.


```youtube
id: Hk4JEB5DITw
title: GCSE Physics - Series Circuits (2027/28 exams)
channel: Cognito
```

```youtube
id: GIvE5Zlpea8
title: GCSE Physics - Parallel Circuits (2027/28 exams)
channel: Cognito
```

## Self-check answers

1. The current is the same through both components. (1 mark)
2. The p.d. across each branch is the same as the supply p.d. (1 mark)
3. $R_{\text{total}} = R_1 + R_2$. (1 mark)
4. $\frac{1}{R_{\text{total}}} = \frac{1}{R_1} + \frac{1}{R_2}$. (1 mark)
5. $R = 2.0 + 4.0 = 6.0\ \Omega$; $I = 9.0 / 6.0 = 1.5\text{ A}$. (2 marks)
6. $I_1 = 6.0 / 3.0 = 2.0\text{ A}$; $I_2 = 6.0 / 6.0 = 1.0\text{ A}$; total $I = 2.0 + 1.0 = 3.0\text{ A}$. (2 marks)
7. $\frac{1}{R} = \frac{1}{3.0} + \frac{1}{6.0} = \frac{2}{6} + \frac{1}{6} = \frac{3}{6} = \frac{1}{2}$, so $R = 2.0\ \Omega$. (2 marks)
8. Each lamp must get the full 230 V p.d. to work properly, so they are connected in parallel where the p.d. across each branch is the same. Each lamp can also be switched on and off separately, and if one lamp breaks the others still work. (3 marks)
