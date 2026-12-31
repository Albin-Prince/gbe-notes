**Specification:** AQA GCSE Physics 4.2.2 · **Sub-point:** Series and parallel circuits · **Tier:** Combined and Separate Science

## What you need to know

### Starting from zero: what a circuit is

A **circuit** is a closed loop that electric charge can flow around. A **cell** or **battery** pushes the charge around the loop. Think of it like a water pump pushing water around a closed pipe system.

Three ideas are used again and again:

- **Current** ($I$) is the rate of flow of charge: how many coulombs pass a point every second. It is measured in **amperes (A)**, where 1 A = 1 C/s.
- **Potential difference** ($V$) is the energy transferred to each coulomb of charge between two points. It is measured in **volts (V)**, where 1 V = 1 J/C. In everyday words, it is the "push" on the charge.
- **Resistance** ($R$) is how hard it is for charge to flow through a component. It is measured in **ohms ($\Omega$)**.

The three are linked by the equation you are given on the Physics equation sheet:

$$V = I R$$

If you need another quantity, rearrange it: $I = V / R$ or $R = V / I$. Section 4.2.1.3 teaches this equation in full.

There are two ways to join components: in **series** and in **parallel**. Some circuits have both parts. You must be able to describe the difference, explain why adding resistors changes the total resistance, and calculate currents, potential differences and resistances in d.c. series circuits.

### Series circuits

In a **series circuit** the components are joined one after another in a single loop.

**Analogy:** a series circuit is like one narrow road with two speed bumps in a row. Every car (charge) must go over bump 1 and then bump 2. There is no other route.

1. **Current is the same through every component.** All the charge has to go through each component in turn. Charge is not used up as it flows, so the current is the same at every point in the loop.
2. **Potential difference is shared between the components.** The supply gives energy to each coulomb, and each component takes some of that energy. So the potential differences add up to the supply potential difference:
   $$V_{\text{total}} = V_1 + V_2 + \ldots$$
   The component with the larger resistance gets the larger share, because $V = I R$ and the current $I$ is the same for both.
3. **Resistances add.** Total resistance is the sum of the individual resistances:
   $$R_{\text{total}} = R_1 + R_2 + R_3 + \ldots$$
   Each component is another obstacle in the same path, so the obstacles add together.

**Why adding a resistor in series increases the total resistance:** there is more resistance in the same single path (the charge has to get past every resistor), so the total resistance is larger. For the same supply, a larger total resistance gives a smaller current, because $I = V / R_{\text{total}}$.

A series circuit is useful for testing: an ammeter placed anywhere in the loop reads the same current, and a component added in series shares the supply potential difference.

### Parallel circuits

In a **parallel circuit** the components are connected on separate branches between the same two points.

**Analogy:** a parallel circuit is like a motorway that splits into two lanes and then joins back together. Cars (charge) can choose a lane. Each lane starts and ends at the same two places.

1. **Potential difference is the same across each component.** Each branch is connected directly across the supply, so each branch gets the full supply potential difference (if there is no other component in series with the branches).
2. **Current splits between the branches.** At a junction the charge divides, and the branch currents add back up to the total current:
   $$I_{\text{total}} = I_1 + I_2 + \ldots$$
   This is because charge is conserved: the total current into a junction equals the total current out.
3. **Total resistance is less than the resistance of the smallest branch.** You do not have to calculate the total resistance of resistors in parallel, but you can find it from $R_{\text{total}} = V / I_{\text{total}}$.

**Why adding a resistor in parallel decreases the total resistance:** the extra resistor gives the charge another path. With more paths, a larger total current flows from the supply for the same potential difference. Rearranging $V = I R$ gives $R_{\text{total}} = V / I_{\text{total}}$, so a larger total current means a smaller total resistance. The total resistance is always less than the smallest branch resistance.

### Series and parallel compared

| Property | Series | Parallel |
| --- | --- | --- |
| Path for charge | One path only | More than one branch |
| Current | Same through every component | Total current splits between branches; branch currents add to the total |
| Potential difference | Supply pd is shared between the components | Same pd across each branch (equal to the supply pd) |
| Total resistance | $R_{\text{total}} = R_1 + R_2 + \ldots$ | Less than the smallest resistor; adding branches decreases it further |
| If one component breaks | The whole circuit stops working | Other branches still work |
| Typical use | Testing circuits; a single loop of lights | Domestic wiring; separate switches for separate parts |

### Circuits with both parts

Some circuits have a series part and a parallel part. Work in stages:

1. Apply the series rules to the series part and the parallel rules to each branch.
2. Find the current through the series part first, or the potential difference across the parallel branches first.
3. Use that value to find the quantities in the other part.

**Analogy:** it is like following a road that is single-track for part of the way and then splits into two lanes. Deal with the single-track piece and the split piece one at a time.

## Key terms

| Term | Meaning |
| --- | --- |
| Series circuit | A circuit in which components are joined one after another in a single loop. |
| Parallel circuit | A circuit in which components are connected on separate branches across the same two points. |
| Total resistance | The combined resistance of all the components in a circuit, in ohms ($\Omega$). |
| Current ($I$) | The rate of flow of electrical charge, in amperes (A). |
| Potential difference ($V$) | The energy transferred per coulomb of charge between two points, in volts (V). |
| Resistance ($R$) | The opposition to the flow of current, in ohms ($\Omega$). |
| Junction | A point in a circuit where a wire splits or joins. |
| Branch | One path between two junctions in a parallel circuit. |
| D.C. | Direct current: a current that flows in one direction only. |
| Ohm's law | $V = I R$: potential difference = current $\times$ resistance. |

## Worked examples

**Worked example 1 – two resistors in series.**

A 12 V battery is connected in series with a 4.0 $\Omega$ resistor and an 8.0 $\Omega$ resistor.

(a) Calculate the total resistance. (b) Calculate the current through each resistor. (c) Calculate the potential difference across each resistor and check that it adds up to the supply pd.

**Answer.**

(a) Write the series rule: $R_{\text{total}} = R_1 + R_2$ (1 mark). Substitute: $R_{\text{total}} = 4.0\ \Omega + 8.0\ \Omega = 12\ \Omega$ (1 mark).

(b) Rearrange $V = I R$ to make current the subject: $I = \dfrac{V}{R_{\text{total}}}$ (1 mark). Substitute: $I = \dfrac{12\ \text{V}}{12\ \Omega} = 1.0\ \text{A}$ (1 mark). The current is **1.0 A through each resistor**, because the current is the same at every point in a series circuit.

(c) Use $V = I R$ again: $V_1 = 1.0\ \text{A} \times 4.0\ \Omega = 4.0\ \text{V}$ (1 mark) and $V_2 = 1.0\ \text{A} \times 8.0\ \Omega = 8.0\ \text{V}$ (1 mark). Check: $4.0\ \text{V} + 8.0\ \text{V} = 12\ \text{V}$, equal to the supply pd. The 8.0 $\Omega$ resistor gets the larger share because it has the larger resistance.

**Worked example 2 (exam-style) – finding a missing resistance in series.**

A 10.0 V supply is connected in series with resistor $R_1$ and resistor $R_2$. The potential difference across $R_1$ is 6.0 V and its resistance is 12 $\Omega$.

(a) Calculate the current in the circuit. (b) Calculate the resistance of $R_2$.

**Answer.**

(a) The current is the same through $R_1$ and the rest of the series circuit. Rearrange $V = I R$: $I = \dfrac{V_1}{R_1} = \dfrac{6.0\ \text{V}}{12\ \Omega} = 0.50\ \text{A}$ (2 marks: rearrangement and answer).

(b) In series the potential differences add up to the supply pd, so $V_2 = 10.0\ \text{V} - 6.0\ \text{V} = 4.0\ \text{V}$ (1 mark). Rearrange $V = I R$: $R_2 = \dfrac{V_2}{I} = \dfrac{4.0\ \text{V}}{0.50\ \text{A}} = 8.0\ \Omega$ (2 marks).

**Worked example 3 – two resistors in parallel.**

A 6.0 V supply is connected across two parallel branches. Branch 1 has a 12 $\Omega$ resistor and branch 2 has a 6.0 $\Omega$ resistor.

(a) Calculate the current in each branch. (b) Calculate the total current from the supply. (c) Show that the total resistance is less than 6.0 $\Omega$.

**Answer.**

(a) The potential difference across each branch equals the supply pd, 6.0 V. Rearrange $V = I R$: $I_1 = \dfrac{6.0\ \text{V}}{12\ \Omega} = 0.50\ \text{A}$ (1 mark) and $I_2 = \dfrac{6.0\ \text{V}}{6.0\ \Omega} = 1.0\ \text{A}$ (1 mark).

(b) $I_{\text{total}} = I_1 + I_2 = 0.50\ \text{A} + 1.0\ \text{A} = 1.50\ \text{A}$ (1 mark).

(c) Rearrange $V = I R$: total resistance $= \dfrac{V}{I_{\text{total}}} = \dfrac{6.0\ \text{V}}{1.50\ \text{A}} = 4.0\ \Omega$ (1 mark). This is less than the smallest resistor, 6.0 $\Omega$.

**Worked example 4 – adding a resistor in series.**

A 6.0 V battery is connected to a 3.0 $\Omega$ resistor and the current is 2.0 A. A second 3.0 $\Omega$ resistor is added in series. Explain what happens to the current.

**Answer.** With one resistor, $I = V / R = 6.0\ \text{V} / 3.0\ \Omega = 2.0\ \text{A}$. With the second resistor in series, the resistances add: $R_{\text{total}} = 3.0\ \Omega + 3.0\ \Omega = 6.0\ \Omega$ (1 mark). Then $I = V / R_{\text{total}} = 6.0\ \text{V} / 6.0\ \Omega = 1.0\ \text{A}$ (1 mark). Adding a resistor in series increases the total resistance, so the current halves.

## Exam technique and mark-scheme wording

**1-mark questions.** Often "State the resistance of a 4 $\Omega$ and a 6 $\Omega$ resistor connected in series" (10 $\Omega$) or "State how the potential difference across each branch of a parallel circuit compares" (it is the same).

**2-mark questions.** Often "Describe the difference between a series and a parallel circuit."

- **Mark-scheme wording:** "In a series circuit components are connected in one loop, while in a parallel circuit components are connected on separate branches (1). In series the current is the same through each component; in parallel the potential difference across each component is the same (1)."

**3-mark calculations.** Show the rule you use, the substitution and the answer with units.

- *Example:* "Two resistors in series: $R_{\text{total}} = 4 + 6 = 10\ \Omega$ (1); $I = V/R = 12/10 = 1.2\ \text{A}$ (1); the current is the same through both resistors (1)."

**4-mark questions.** Often "Explain why adding resistors in parallel decreases the total resistance."

- **Model answer:** "Adding a resistor in parallel provides an extra path for the charge to flow through (1). The total current from the supply increases for the same potential difference (1). The total resistance is given by $R = V/I_{\text{total}}$ (1). A larger total current gives a smaller total resistance, so the total resistance is less than the smallest branch resistance (1)."

**6-mark extended response.** A typical question: "Compare series and parallel circuits for connecting two lamps to a cell. Include current, potential difference and what happens if one lamp breaks."

- **Model sentences:** "In series the lamps form one loop; the current through each lamp is the same (1). The potential difference of the cell is shared between the lamps, so each lamp is dimmer than it would be on its own (1). The total resistance is the sum of the two lamp resistances (1). If one lamp breaks the circuit is broken so both lamps go out (1). In parallel each lamp is on its own branch; the potential difference across each lamp equals the cell pd (1). The currents in the branches add to the total current and the total resistance is less than the resistance of one lamp, so each lamp is bright independently (1)."

**Equations.** $V = I R$ is given on the Physics equation sheet for 2025–2027. You must recall the series and parallel rules: currents add in parallel, potential differences add in series, and resistances add in series.

## Common examiner mistakes

- **Mistake:** Adding the currents in a series circuit instead of the potential differences.
  **Correct version:** In series the current is the same everywhere; the potential differences add up to the supply pd.
- **Mistake:** Adding the potential differences in a parallel circuit instead of the currents.
  **Correct version:** In parallel the potential difference is the same across each branch; the branch currents add up to the total current.
- **Mistake:** Using $R_{\text{total}} = R_1 + R_2$ for resistors in parallel.
  **Correct version:** Resistances add only in series. In parallel the total resistance is less than the smallest resistor, found from $R_{\text{total}} = V / I_{\text{total}}$.
- **Mistake:** Using the supply pd as the pd across one resistor in a series circuit.
  **Correct version:** In series the supply pd is shared between the components.
- **Mistake:** Saying the current "gets used up" by the first lamp in a series circuit.
  **Correct version:** Charge is not used up; the current is the same through every component in a series loop.
- **Mistake:** Forgetting the units, or mixing mA and A or k$\Omega$ and $\Omega$.
  **Correct version:** Convert first: 200 mA = 0.20 A and 2.0 k$\Omega$ = 2000 $\Omega$. Give every answer with its unit.
- **Mistake:** Thinking a lamp stays lit in series when another lamp breaks.
  **Correct version:** A break in a series circuit breaks the only path, so every component goes out.

## Self-check quiz

1. State what happens to the current at every point in a series circuit. **(1 mark)**
2. State the rule for the total resistance of two resistors connected in series. **(1 mark)**
3. State the rule for the potential difference across each component in a parallel circuit. **(1 mark)**
4. A 12 V battery is connected in series with a 4.0 $\Omega$ resistor and an 8.0 $\Omega$ resistor. Calculate the current and the potential difference across each resistor. **(4 marks)**
5. Two resistors are connected in parallel across a 6.0 V supply: 12 $\Omega$ and 6.0 $\Omega$. Calculate the current in each branch and the total current from the supply. **(3 marks)**
6. Explain why adding resistors in parallel decreases the total resistance. **(3 marks)**
7. Explain why adding resistors in series increases the total resistance. **(2 marks)**
8. A student says "the current used by the first lamp leaves less current for the second lamp in series". Explain why the student is wrong. **(2 marks)**

```youtube
id: CEBfn4ndQWI
title: GCSE Physics Revision "Current in Series Circuits"
channel: Freesciencelessons
```

```youtube
id: JhBrAmQYr2g
title: GCSE Physics Revision "Current in Parallel Circuits"
channel: Freesciencelessons
```

## Self-check answers

1. The current is the same at every point in the circuit. (1)
2. Total resistance $= R_1 + R_2$ (the sum of the two resistances). (1)
3. The potential difference across each component is the same. (1)
4. $R_{\text{total}} = 4.0 + 8.0 = 12\ \Omega$ (1); $I = V/R_{\text{total}} = 12/12 = 1.0\ \text{A}$ (1); $V_1 = IR_1 = 4.0\ \text{V}$ (1); $V_2 = IR_2 = 8.0\ \text{V}$ (1).
5. $I_1 = 6.0/12 = 0.50\ \text{A}$ (1); $I_2 = 6.0/6.0 = 1.0\ \text{A}$ (1); $I_{\text{total}} = 0.50 + 1.0 = 1.5\ \text{A}$ (1).
6. The extra resistor provides another path for the charge (1); the total current from the supply is larger for the same pd (1); since $R = V/I$, a larger total current means a smaller total resistance (1).
7. The current must pass through each resistor in turn, so the resistances add (1); the total resistance is larger, so the current is smaller for the same pd (1).
8. Charge is not used up by the lamp (1). In a single series loop the same charge passes every point each second, so the current is the same through both lamps (1).
