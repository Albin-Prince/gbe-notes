**Specification:** AQA GCSE Physics 4.2.1.4 · **Sub-point:** Resistors · **Tier:** Combined and Separate Science

## What you need to know

### Start from zero: what is an I–V characteristic?

**Resistance** ($R$) tells you how much a component opposes the flow of current. It is found from $R = V/I$, where $V$ is the potential difference across the component (in volts) and $I$ is the current through it (in amps).

For some resistors the value of $R$ stays constant, but in other components $R$ can change as the current changes. Whether a component is "ohmic" depends on its **current–potential difference characteristic**: the graph of current against potential difference (or potential difference against current).

Think of the graph as a **fingerprint** of the component. Each type of component leaves a different shape on the graph, so the shape tells you what the component is.

**Which way round are the axes?**

- On an $I$–$V$ graph (current on the vertical axis), the gradient is $\dfrac{1}{R}$.
- On a $V$–$I$ graph (potential difference on the vertical axis), the gradient is $R$.

Always check which quantity is on each axis before you read a gradient or work out a resistance from a point.

### Ohmic conductors

An **ohmic conductor** at constant temperature has a current that is **directly proportional** to the potential difference across it. Its resistance stays constant as the current changes. On a graph of current against potential difference the line is straight and passes through the origin. For such a resistor, doubling the potential difference doubles the current.

The water picture helps: a **smooth straight pipe** lets water through in proportion to the pressure you push with. Double the push, double the flow.

### Filament lamp

The resistance of a **filament lamp** increases as the temperature of the filament increases. As the current through the lamp increases, the filament gets hotter, so the resistance rises. A graph of current against potential difference for a filament lamp is a curve: it is steep for small potential differences and gets less steep at higher potential differences, because the resistance is rising.

**Why the resistance rises.** Think of the metal ions in the filament as **people standing in a corridor**. The electrons are people trying to run down the corridor. When the filament gets hotter, the ions jiggle about more, so the runners bump into them more often. It is harder for charge to flow, so the resistance is higher.

### Diode

The current through a **diode** flows in one direction only.

- In the **forward direction**, the diode has a low resistance once the potential difference reaches a small threshold (about 0.6 V for a typical silicon diode). The current then rises steeply.
- In the **reverse direction**, the diode has a very high resistance and the current is almost zero.

A diode works like a **one-way valve** in a pipe: water can flow one way easily, but the valve shuts and stops it going the other way.

A **light-emitting diode (LED)** is a diode that emits light when a forward current flows through it. LEDs are more efficient than filament lamps because they transfer more of the electrical energy to light and less to thermal energy.

### Thermistor

The resistance of a **thermistor** decreases as the temperature increases. Thermistors are made from semiconducting material. They are used in circuits such as a **thermostat**: a thermistor in a potential divider circuit changes the potential difference across it as the temperature changes, and this switches a heater on or off. For example, an oven thermostat or a car engine temperature sensor uses a thermistor.

### Light-dependent resistor (LDR)

The resistance of a **light-dependent resistor (LDR)** decreases as light intensity increases. LDRs are used in circuits that need to react to light, such as a lamp that switches on automatically when it gets dark, or a street light that comes on at dusk.

Both the thermistor and the LDR follow the same memory hook: **more heat or more light means less resistance**.

### Summary table

| Component | How the resistance changes | Shape of the current–potential difference graph | Uses |
| --- | --- | --- | --- |
| Ohmic resistor (constant temperature) | Constant | Straight line through the origin | Fixed resistors, circuit testing |
| Filament lamp | Increases as the filament gets hotter (current increases) | Curve that gets less steep at higher potential difference | Lighting |
| Diode | Very high in reverse, low in forward direction above the threshold | Almost zero current in reverse; steep rise in forward direction | Rectifying circuits, LEDs |
| Thermistor | Decreases as temperature increases | Not a fixed shape (it changes with temperature) | Thermostat, temperature sensors |
| LDR | Decreases as light intensity increases | Not a fixed shape (it changes with light) | Automatic lights, night lights |

### Required practical 4: I–V characteristics

You must be able to describe how to investigate the $I$–$V$ characteristics of a filament lamp, a diode and a resistor at constant temperature, using a circuit diagram with correct symbols.

1. Set up a circuit with a cell, a switch and a variable resistor in series with the component under test.
2. Connect an **ammeter in series** with the component and a **voltmeter in parallel** across it.
3. Close the switch and adjust the variable resistor to change the potential difference in steps.
4. Record the ammeter and voltmeter readings at each step.
5. Open the switch between readings so the component does not heat up.
6. For a diode, also record readings when the polarity is reversed.
7. Plot current on the vertical axis against potential difference on the horizontal axis, and draw the best line or curve.

## Key terms

| Term | Meaning |
| --- | --- |
| Ohmic conductor | A conductor whose resistance stays constant at constant temperature, so current is directly proportional to potential difference. |
| Filament lamp | A lamp whose resistance increases as the filament gets hotter. |
| Diode | A component that allows current to flow in one direction only and has a very high resistance in the reverse direction. |
| LED | A light-emitting diode: a diode that gives out light when a forward current flows through it. |
| Thermistor | A resistor whose resistance decreases as temperature increases. |
| Light-dependent resistor (LDR) | A resistor whose resistance decreases as light intensity increases. |
| $I$–$V$ characteristic | The graph of current against potential difference for a component. |
| Threshold potential difference | The small potential difference (about 0.6 V for a silicon diode) above which the diode conducts in the forward direction. |
| Forward direction | The direction in which a diode allows current to flow easily. |
| Reverse direction | The direction in which a diode has a very high resistance. |
| Thermostat | A device that uses a temperature sensor such as a thermistor to switch a heater on or off. |

## Worked examples

**Worked example 1 – filament lamp from a graph.**

The current through a filament lamp is 0.20 A when the potential difference across it is 3.0 V. When the potential difference is 6.0 V the current is 0.25 A.

(a) Calculate the resistance of the lamp at each potential difference. (b) Explain why the resistance changes. **(4 marks)**

**Answer.** (a) Rearrange $V = I R$ to get $R = V/I$ (1 mark). At 3.0 V: $R = 3.0/0.20 = 15\ \Omega$ (1 mark). At 6.0 V: $R = 6.0/0.25 = 24\ \Omega$ (1 mark). (b) As the potential difference and current rise, the filament gets hotter. The metal ions vibrate more and the electrons collide with them more often, so the resistance increases (1 mark). The lamp is therefore not an ohmic conductor when it is lit.

**Worked example 2 – diode.**

A diode in the forward direction carries a current of 20 mA when the potential difference across it is 0.70 V.

(a) Calculate the resistance of the diode in the forward direction at this point. (b) Describe what happens to the current when the diode is connected the other way round. **(4 marks)**

**Answer.** (a) Convert the current first: $I = 20\ \text{mA} = 0.020\ \text{A}$ (1 mark). $R = V/I$ (1 mark) $= 0.70/0.020 = 35\ \Omega$ (1 mark). (b) In the reverse direction the diode has a very high resistance, so the current is almost zero. The diode blocks the current (1 mark).

**Worked example 3 – thermistor in a thermostat.**

A thermistor has a resistance of 12 k$\Omega$ at 20 °C and 2.2 k$\Omega$ at 60 °C. Describe how the thermistor is used in a thermostat and explain the change in resistance. **(3 marks)**

**Answer.** The thermistor is connected in a potential divider circuit (1 mark). A heating system uses this circuit to switch the heater on when the temperature is low and off when the temperature reaches the set value. As the temperature rises from 20 °C to 60 °C, the resistance falls from 12 k$\Omega$ to 2.2 k$\Omega$. The resistance decreases as temperature increases because more charge carriers are released in the thermistor, so it conducts more easily (1 mark for the decrease; 1 mark for the reason or the switching role).

**Worked example 4 – is it ohmic?**

| Potential difference / V | 2.0 | 4.0 | 6.0 |
| --- | --- | --- | --- |
| Current / A | 0.20 | 0.40 | 0.40 |

Is the component ohmic? Explain your answer. **(3 marks)**

**Answer.** At 2.0 V, $R = 2.0/0.20 = 10\ \Omega$; at 4.0 V, $R = 4.0/0.40 = 10\ \Omega$; at 6.0 V, $R = 6.0/0.40 = 15\ \Omega$ (1 mark). The resistance is not constant (1 mark) and the current is not directly proportional to the potential difference, so the component is **not ohmic** — it behaves like a filament lamp (1 mark).

## Exam technique and mark-scheme wording

**1-mark questions.** Often "Name a component whose resistance changes when the temperature changes" (thermistor) or "State what happens to the resistance of an LDR when light intensity increases" (it decreases).

**2-mark questions.** Often "Describe the relationship between current and potential difference for an ohmic conductor."

- **Mark-scheme wording:** "The current is directly proportional to the potential difference (1) at constant temperature, so the resistance is constant (1)."
- "Explain how a thermistor can be used in a thermostat." **Answer:** "The resistance of the thermistor decreases as temperature increases (1). In a potential divider this changes the potential difference output, which switches a heater on or off (1)."

**3-mark questions.** Include a calculation from a graph or a table.

- *Question:* A lamp has a potential difference of 6.0 V across it and a current of 0.25 A. Calculate its resistance. **Answer:** $R = V/I$ (1); $R = 6.0/0.25$ (1); $R = 24\ \Omega$ (1).

**4-mark questions.** Often "Describe how the resistance of a filament lamp changes as the current increases and explain why."

- **Model answer:** "The resistance increases as the current increases (1). The filament gets hotter (1). The ions in the filament vibrate more, so the electrons collide with them more often (1). This makes it harder for the electrons to flow, so the resistance rises (1)."

**6-mark extended response.** A typical required practical question: "Describe how a student could obtain a graph of current against potential difference for a filament lamp."

- **Model sentences:** "Set up a circuit with a cell, a switch, the filament lamp and a variable resistor in series, with an ammeter in series and a voltmeter in parallel across the lamp (1). Close the switch and adjust the variable resistor to increase the potential difference in equal steps (1). Record the potential difference from the voltmeter and the current from the ammeter (1). Open the switch between readings so the lamp does not heat up more than necessary (1). Repeat the readings and calculate a mean current for each potential difference (1). Plot current on the vertical axis against potential difference on the horizontal axis and draw a smooth curve through the points (1)."

**Equation.** Use $V = I R$, rearranged to $R = V/I$, to work out the resistance at any point on a graph. The specification lists $V = I R$ as recall, and it is also printed on the Physics Equations Sheet for the 2025–2027 exams.

## Common examiner mistakes

- **Mistake:** Saying a filament lamp obeys Ohm's law at all times. **Correct version:** It is ohmic only at low current when it is cool; its resistance rises as it heats up.
- **Mistake:** Saying the resistance of a filament lamp decreases as the temperature increases. **Correct version:** It increases, because the ions vibrate more and the electrons collide with them more often.
- **Mistake:** Getting the thermistor and the LDR the wrong way round. **Correct version:** For both, the resistance **decreases** as temperature or light intensity **increases**. A thermistor reacts to temperature; an LDR reacts to light.
- **Mistake:** Writing that the resistance of a diode is zero in the reverse direction. **Correct version:** It is very high, and the current is almost zero.
- **Mistake:** Reading the wrong axis on an $I$–$V$ graph. **Correct version:** Current is on the vertical axis for an $I$–$V$ graph, so the gradient is $1/R$; check the axis labels first.
- **Mistake:** Drawing the voltmeter in series or the ammeter in parallel. **Correct version:** Voltmeter in parallel across the component; ammeter in series with it.
- **Mistake:** Leaving the current on while reading the values, so the lamp heats up. **Correct version:** Open the switch between readings so the lamp stays at a steady temperature.
- **Mistake:** Putting a current in milliamperes into the equation without converting. **Correct version:** 20 mA = 0.020 A; divide mA by 1000.
- **Mistake:** Giving an answer with no unit. **Correct version:** Write the unit: 35 $\Omega$, 24 $\Omega$.

## Self-check quiz

1. Describe the relationship between current and potential difference for an ohmic conductor at constant temperature. **(2 marks)**
2. State what happens to the resistance of a filament lamp as the temperature of the filament increases, and why. **(3 marks)**
3. State what happens to the resistance of a thermistor when its temperature increases. **(1 mark)**
4. State what happens to the resistance of an LDR when light intensity increases. **(1 mark)**
5. Explain how a thermistor is used in a thermostat. **(2 marks)**
6. A lamp has a potential difference of 6.0 V across it and a current of 0.25 A. Calculate its resistance. **(3 marks)**
7. A diode carries a current of 20 mA when the potential difference across it in the forward direction is 0.70 V. Calculate its resistance at this point. **(3 marks)**
8. Describe how a student would use a circuit to find the $I$–$V$ characteristic of a filament lamp. **(4 marks)**

```youtube
id: A1SyKvdHoqY
title: GCSE Physics Revision "Required Practical 4: Current / PD Characteristics"
channel: Freesciencelessons
```

```youtube
id: up4VDysf7_U
title: LDRs and Thermistors in Circuits - GCSE Physics
channel: Physics Online
```

## Self-check answers

1. The current is directly proportional to the potential difference (1); the resistance stays constant (1). The graph is a straight line through the origin.
2. The resistance increases (1). The filament gets hotter (1), so the ions vibrate more and the electrons collide with them more often, making it harder for current to flow (1).
3. The resistance decreases. (1)
4. The resistance decreases. (1)
5. The thermistor is connected in a potential divider circuit (1). Its resistance decreases as temperature rises, so the potential difference across it changes and switches the heater off when the set temperature is reached (1).
6. $R = V / I$ (1); $R = 6.0 / 0.25$ (1); $R = 24\ \Omega$ (1).
7. Convert current: $20\ \text{mA} = 0.020\ \text{A}$ (1); $R = V / I = 0.70 / 0.020$ (1); $R = 35\ \Omega$ (1).
8. Connect the lamp in series with a cell, a switch, a variable resistor and an ammeter, with a voltmeter in parallel across the lamp (1). Change the variable resistor to vary the potential difference, reading the voltmeter and ammeter each time (1). Record several pairs of readings and reverse the connections if required to test both directions (1). Open the switch between readings to stop the lamp heating and plot current against potential difference, drawing a curve (1).
