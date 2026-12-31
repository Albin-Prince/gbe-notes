**Specification:** OCR GCSE Physics A (Gateway) J249 Topic P3: Electricity (P3.1 Static and charge, P3.2 Simple circuits) · OCR GCSE Combined Science A (Gateway) J250 Topic P3: Electricity and magnetism (P3.1–P3.2) · **Tier:** Combined and Separate. Electric fields are **Separate Physics only**.

## What you need to know

This note explains what **resistance** is, how it is linked to potential difference and current by Ohm's law, what changes the resistance of a wire, and how the current–potential difference graphs of a fixed resistor, a filament lamp and a diode look. It then teaches the core practical that measures those graphs, and the current and potential difference rules for series and parallel circuits.

An analogy: picture water flowing through a pipe. A narrow pipe with rough walls resists the flow. **Resistance** is the electrical version of that roughness. A bigger push (potential difference) pushes more current round; a bigger resistance means less current for the same push.

### 1. Resistance and Ohm's law

**Resistance** ($R$) measures how hard it is for current to flow through a component. It is measured in **ohms** ($\Omega$).

$$V = I R$$

| Symbol | Quantity | Unit |
| --- | --- | --- |
| $V$ | potential difference across the component | volts (V) |
| $I$ | current through the component | amperes (A) |
| $R$ | resistance of the component | ohms ($\Omega$) |

Rearranged: $R = V/I$ and $I = V/R$.

**Ohm's law:** for a **fixed resistor** kept at constant temperature, the current through it is **directly proportional** to the potential difference across it. "Directly proportional" means if you double $V$, you double $I$; the graph is a straight line through the origin. Components that behave like this are called **ohmic** components.

### 2. Factors that affect resistance

The resistance of a metal wire depends on four things:

1. **Length.** A longer wire has **more** resistance. Current has to push through more vibrating ions. A wire twice as long has twice the resistance, just as a longer corridor is harder to run down.
2. **Cross-sectional area (thickness).** A **thicker** wire has **less** resistance, because there is more space for electrons to flow through. Think of a wide corridor: more people can get through at once.
3. **Material.** Different metals have different numbers of free electrons and different arrangements of ions, so their resistance is different. Copper conducts better than nichrome.
4. **Temperature.** For a metal, resistance **increases** as temperature rises. The ions in the wire vibrate more, so electrons collide with them more often and it is harder for current to flow. (Thermistors are made so that their resistance *decreases* with temperature; they are covered in the components note.)

### 3. Current–potential difference graphs

A current–potential difference graph has current on the y-axis and potential difference on the x-axis. (The same data is sometimes plotted with $V$ on the y-axis; always read the axis labels.)

- **Fixed resistor:** a straight line through the origin. $I$ is directly proportional to $V$, so the resistance stays constant.
- **Filament lamp:** a curve that bends towards the current axis (the gradient gets smaller at higher values). As current increases, the filament gets hotter, so its resistance increases.
- **Diode:** in the **forward** direction it starts to conduct after about $0.6\ \text{V}$ to $0.7\ \text{V}$ and then current rises quickly. In the **reverse** direction the current is almost zero. A diode only lets current flow one way.

To find a resistance from the graph at a point, read the values of $V$ and $I$ at that point and use $R = V/I$.

### 4. Core practical: current–potential difference characteristics

**Aim:** find how the current through a fixed resistor, a filament lamp and a diode changes as the potential difference across it changes.

**Variables:**

- **Independent variable:** potential difference across the component (changed with the variable resistor).
- **Dependent variable:** current through the component.
- **Control variables:** temperature of the component (keep it the same by using low currents, opening the switch between readings and waiting for it to cool), and use the same component for every reading.

**Apparatus:** power supply (or cell), variable resistor, switch, ammeter, voltmeter, component under test (a fixed resistor or wire, a filament lamp, a diode) and connecting leads.

**Method:**

1. Draw a circuit diagram with the ammeter **in series** with the component, the voltmeter **in parallel** with the component, and the variable resistor in series to change the current.
2. Set the variable resistor to give the smallest possible potential difference across the component.
3. Close the switch and record the ammeter and voltmeter readings.
4. Open the switch to stop the current while you write the readings. This stops the component heating up.
5. Change the variable resistor slightly to increase the potential difference and repeat steps 3 and 4 until you have 6 to 8 pairs of readings.
6. For the lamp, avoid large currents. If the lamp starts to glow very brightly, it is too hot; let it cool before taking more readings.
7. For the diode, repeat with the diode connected the other way round to test reverse bias, and check whether any current flows.
8. Repeat each reading and take a mean to improve reliability, then plot a graph of current on the y-axis against potential difference on the x-axis.

**Typical results:**

| Potential difference / V | Current, fixed resistor / A | Current, lamp / A | Current, diode (forward) / A | Current, diode (reverse) / A |
| --- | --- | --- | --- | --- |
| 0.0 | 0.00 | 0.00 | 0.00 | 0.00 |
| 1.0 | 0.10 | 0.12 | 0.00 | 0.00 |
| 2.0 | 0.20 | 0.22 | 0.00 | 0.00 |
| 3.0 | 0.30 | 0.30 | 0.05 | 0.00 |

**Conclusion:** the fixed resistor gives a straight line through the origin, so it is ohmic at constant temperature. The lamp curves because its resistance rises as the filament gets hotter. The diode conducts in one direction only.

**Evaluation:**

- **Error:** the component warms up while current flows, so its resistance changes during the experiment. **Improvement:** use the switch only briefly and keep the current small.
- **Error:** readings may be inaccurate because of parallax, or because meters have limited precision. **Improvement:** read at eye level, use digital meters and repeat each reading.
- **Hazard:** a hot lamp or a short circuit. Keep the current low and check the connections before closing the switch.

### 5. Series and parallel circuits: current and potential difference

**Series circuit:** there is only **one path** for the current.

- The **current is the same** at every point: $I = I_1 = I_2 = \dots$
- The supply potential difference is **shared** between the components: $V_{\text{total}} = V_1 + V_2 + \dots$
- If one component breaks, the whole circuit stops.

**Parallel circuit:** there is **more than one path**.

- The **potential difference is the same** across every branch and equals the supply pd: $V_1 = V_2 = V_{\text{total}}$.
- The supply current **splits** between the branches: $I_{\text{total}} = I_1 + I_2 + \dots$
- Adding a branch gives current more paths, so the total resistance **decreases**.

![Series circuit and parallel circuit with lamps](images/ocr/physics/ocr1-series-parallel-circuits.png)

## Key terms

| Term | Meaning |
| --- | --- |
| Resistance | How hard it is for current to flow through a component; measured in ohms ($\Omega$). |
| Ohm | The resistance when a potential difference of 1 V drives a current of 1 A. |
| Ohm's law | For a fixed resistor at constant temperature, current is directly proportional to potential difference. |
| Ohmic component | A component whose current–potential difference graph is a straight line through the origin. |
| Directly proportional | When one quantity doubles, the other doubles; shown by a straight line through the origin. |
| Filament lamp | A lamp whose resistance increases as its filament gets hotter. |
| Diode | A component that allows current to flow in one direction only. |
| Forward bias | Connecting a diode so that it conducts. |
| Reverse bias | Connecting a diode so that almost no current flows. |
| Series circuit | A circuit with one path for current; current is the same everywhere. |
| Parallel circuit | A circuit with more than one path; potential difference is the same across each branch. |
| Variable resistor | A resistor whose resistance can be changed to vary the current in a circuit. |

## Worked examples

### Example 1: using Ohm's law

A resistor of resistance $24\ \Omega$ is connected across a $6.0\ \text{V}$ supply. (a) Calculate the current. (b) The supply is changed to $12\ \text{V}$. Calculate the new current and state the assumption you make.

**Model answer:**

1. Write the equation: $V = IR$, so $I = V/R$. (1 mark)
2. (a) $I = 6.0\ \text{V} / 24\ \Omega = 0.25\ \text{A}$. (2 marks: substitution and answer with unit)
3. (b) $I = 12\ \text{V} / 24\ \Omega = 0.50\ \text{A}$. (1 mark)
4. Assumption: the resistance stays constant at $24\ \Omega$ because the temperature does not change. (1 mark)

### Example 2: resistance of a filament lamp

The current through a filament lamp is $1.5\ \text{A}$ when the potential difference across it is $9.0\ \text{V}$. Later, the current is $2.0\ \text{A}$ at $18\ \text{V}$. (a) Calculate the resistance at each point. (b) Explain why the resistance changes.

**Model answer:**

1. (a) $R = V/I = 9.0\ \text{V} / 1.5\ \text{A} = 6.0\ \Omega$. (2 marks)
2. Later: $R = 18\ \text{V} / 2.0\ \text{A} = 9.0\ \Omega$. (1 mark)
3. (b) A larger current makes the filament hotter. (1 mark)
4. The ions in the filament vibrate more, so electrons collide with them more often, which makes it harder for current to flow, so resistance increases. (2 marks)
5. Do not accept: "the lamp does not obey Ohm's law" on its own; you must link the change to temperature.

### Example 3: circuits in series and parallel

Two identical lamps are connected to a $6.0\ \text{V}$ supply. (a) In series, the current is $0.30\ \text{A}$. State the current through each lamp and the pd across each lamp. (b) In parallel, the branch currents are $0.20\ \text{A}$ and $0.30\ \text{A}$. State the supply current and the pd across each lamp.

**Model answer:**

1. (a) Current is the same everywhere in a series circuit: $0.30\ \text{A}$ through each lamp. (1 mark)
2. The pd is shared equally because the lamps are identical: $6.0\ \text{V} / 2 = 3.0\ \text{V}$ across each. (1 mark)
3. (b) Supply current is the sum of the branch currents: $0.20\ \text{A} + 0.30\ \text{A} = 0.50\ \text{A}$. (1 mark)
4. In parallel each branch has the full supply pd: $6.0\ \text{V}$ across each lamp. (1 mark)

### Example 4: the practical

In the core practical, explain why the switch is opened between readings for the filament lamp.

**Model answer:**

1. It stops current flowing while the reading is recorded, so the filament does not heat up more. (1 mark)
2. This keeps the temperature of the lamp constant (it is a control variable). (1 mark)
3. If the lamp got hotter, its resistance would increase, so the graph would not show the characteristic at a steady temperature. (1 mark)

## Exam technique and mark-scheme wording

- **Learn the equations.** $V = IR$ is not given on the equation sheet in every question, so learn it and be able to rearrange it to $R = V/I$ and $I = V/R$.
- **Show working.** For a calculation: equation (1 mark), substitution with units (1 mark), answer with unit (1 mark). Check that the unit is $\Omega$ for resistance, V for potential difference and A for current.
- **Core practical questions.** Use the exact words: "ammeter in series", "voltmeter in parallel", "open the switch between readings to keep the temperature constant", "repeat and calculate a mean". Marks are given for the variable names too: independent, dependent, control.
- **Describing a graph.** Say "the current is directly proportional to the potential difference" only for a straight line through the origin. For the lamp say "the gradient decreases" or "the current increases less at higher pd because the resistance increases".
- **Explain resistance changes.** The mark scheme wants a chain: resistance rises → temperature rises → ions vibrate more → more collisions with electrons → harder for current to flow. "The resistance increases because the lamp gets hotter" usually earns 1 mark; add the collision idea for the rest.
- **Reading a resistance from a graph.** Pick a point on the line, read $V$ and $I$, and divide: $R = V/I$. Do not use the gradient of an $I$–$V$ graph as the resistance.
- **Parallel resistance.** "Adding a branch decreases the total resistance because there are more paths for the current" is the accepted wording. "Do not accept" answers that say the resistance increases because there is more wire.

## Common examiner mistakes

1. **Saying current is shared in series.** Correct: the current is the same at every point in a series circuit; the potential difference is shared.
2. **Saying each parallel branch gets a share of the pd.** Correct: every branch gets the full supply potential difference.
3. **Thinking a longer wire has less resistance.** Correct: a longer wire has more resistance; a thicker wire has less.
4. **Saying a lamp obeys Ohm's law.** Correct: the lamp's $I$–$V$ graph is curved because its resistance increases as it gets hotter.
5. **Using the gradient of an $I$–$V$ graph as the resistance.** Correct: read a point and use $R = V/I$.
6. **Saying "the current gets used up".** Correct: charge is not used up; energy is transferred.
7. **Putting meters in the wrong place.** Correct: the ammeter goes in series and the voltmeter in parallel.
8. **Saying resistance rises because there are fewer electrons.** Correct: the electrons are still there; the vibrating ions cause more collisions when the temperature rises.

## Self-check quiz

1. State Ohm's law for a fixed resistor at constant temperature.
2. State the equation that links potential difference, current and resistance, and give the unit of each quantity.
3. Explain why a thicker copper wire has a lower resistance than a thinner wire of the same length.
4. A potential difference of $4.5\ \text{V}$ across a resistor produces a current of $0.15\ \text{A}$. Calculate the resistance of the resistor.
5. Describe the shape of the current–potential difference graph for a filament lamp, and explain why it has this shape.
6. In the core practical, name the independent and dependent variables.
7. In a series circuit, a $6.0\ \text{V}$ supply is connected to a $4.0\ \Omega$ resistor and a $2.0\ \Omega$ resistor. Calculate the current in the circuit.
8. In a parallel circuit the two branch currents are $0.40\ \text{A}$ and $0.10\ \text{A}$. State the current from the supply and the potential difference across each branch when the supply is $12\ \text{V}$.

```youtube
id: A1SyKvdHoqY
title: GCSE Physics Revision "Required Practical 4: Current / PD Characteristics"
channel: Freesciencelessons
```

## Self-check answers

1. For a fixed resistor at constant temperature, the current through it is directly proportional to the potential difference across it (1 mark); the graph is a straight line through the origin (1 mark).
2. $V = IR$ (1 mark); $V$ in volts (V), $I$ in amperes (A), $R$ in ohms ($\Omega$) (2 marks).
3. A thicker wire has a larger cross-sectional area (1 mark), so there is more space for electrons to flow through, so resistance is lower (1 mark).
4. $R = V/I = 4.5\ \text{V} / 0.15\ \text{A}$ (1 mark) $= 30\ \Omega$ (1 mark).
5. The graph is a curve (1 mark). As current increases, the filament gets hotter (1 mark), its ions vibrate more so electrons collide with them more often (1 mark), so the resistance increases and the current rises less at higher pd (1 mark).
6. Independent variable: potential difference across the component (1 mark). Dependent variable: current through the component (1 mark).
7. Total resistance $= 4.0 + 2.0 = 6.0\ \Omega$ (1 mark); $I = V/R = 6.0\ \text{V} / 6.0\ \Omega = 1.0\ \text{A}$ (1 mark).
8. Supply current $= 0.40 + 0.10 = 0.50\ \text{A}$ (1 mark). Each branch has the full supply pd, $12\ \text{V}$ (1 mark).
