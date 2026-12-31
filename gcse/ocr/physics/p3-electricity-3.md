**Specification:** OCR GCSE Physics A (Gateway) J249 Topic P3: Electricity (P3.1 Static and charge, P3.2 Simple circuits) · OCR GCSE Combined Science A (Gateway) J250 Topic P3: Electricity and magnetism (P3.1–P3.2) · **Tier:** Combined and Separate. Electric fields are **Separate Physics only**.

## What you need to know

This note explains how resistances combine in series and parallel, how to calculate electrical power and electrical energy, what special components do, and how mains electricity is supplied and made safe. Note 2 covered $V = IR$ and the current and potential difference rules for series and parallel; read that first if you have not met Ohm's law yet.

### 1. Series and parallel resistance

**In series**, the components are in a single line, so current passes through each one in turn. Each resistor adds to the difficulty of pushing current round the circuit:

$$R_{\text{total}} = R_1 + R_2 + \dots$$

An analogy: imagine people walking through two doorways one after the other. The queue at the first doorway slows everyone, and then the second doorway slows them again. Two resistors in series add together.

**In parallel**, the components sit on separate branches, so current splits between them. Each branch is a separate path from the positive side of the supply back to the negative side. With more paths, it is easier for current to flow, so the total resistance is **less than the smallest branch resistance**.

For two resistors in parallel:

$$\frac{1}{R_{\text{total}}} = \frac{1}{R_1} + \frac{1}{R_2}$$

An analogy: a wide corridor has low resistance. Opening a second corridor beside it lets more people through at once, so the total resistance is lower than either corridor alone.

Two rules to remember about parallel resistors:

1. The potential difference across each branch is the same (the supply pd).
2. The total current is the sum of the branch currents, and $R_{\text{total}} = V_{\text{total}} / I_{\text{total}}$.

### 2. Electrical power

**Power** is the rate at which energy is transferred, measured in **watts** (W). One watt is one joule per second. An appliance with a higher power rating transfers more energy each second.

$$P = V I$$

$$P = I^2 R$$

| Symbol | Quantity | Unit |
| --- | --- | --- |
| $P$ | power | watts (W) |
| $V$ | potential difference | volts (V) |
| $I$ | current | amperes (A) |
| $R$ | resistance | ohms ($\Omega$) |

- $P = VI$ is used when you know the potential difference and the current.
- $P = I^2 R$ is used when you know the current and the resistance (for example, the energy converted to heat in a resistor or a cable).
- Large powers are measured in kilowatts: $1\ \text{kW} = 1000\ \text{W}$.

### 3. Electrical energy

**Energy** is measured in **joules** (J). Energy transferred is power multiplied by time:

$$E = P t$$

$$E = V I t$$

$$E = Q V$$

| Symbol | Quantity | Unit |
| --- | --- | --- |
| $E$ | energy transferred | joules (J) |
| $P$ | power | watts (W) |
| $t$ | time | seconds (s) |
| $Q$ | charge | coulombs (C) |

**Time must be in seconds** in these equations: minutes × 60. Convert a power in kW to W by multiplying by 1000. Energy is written in kJ for large values: $1\ \text{kJ} = 1000\ \text{J}$.

Why $E = QV$ works: potential difference is energy per coulomb. If each coulomb transfers 230 J (a 230 V supply), then 10 C transfers $10 \times 230 = 2300\ \text{J}$. Since $Q = It$, this is the same as $E = VIt$.

### 4. Circuit components and uses

Some components are designed to change their resistance on purpose. They are used as **sensors** in control circuits.

| Component | How it behaves | Use |
| --- | --- | --- |
| **Thermistor** | Resistance **decreases** as temperature **rises** | Temperature sensors and thermostats: in a control circuit it switches a heater or fan on or off. |
| **Light-dependent resistor (LDR)** | Resistance **decreases** as light intensity **increases** | Automatic lights and light sensors: it detects darkness and switches a lamp on at night. |
| **Diode** | Lets current flow in **one direction only** (forward bias). Almost no current in reverse bias. | Changes **alternating current to direct current** in a rectifier circuit. |
| **Light-emitting diode (LED)** | Emits light when current flows in the forward direction. | Indicators, displays and lighting. It is efficient (most energy becomes light), runs at low voltage and lasts a long time. |

An LED must be connected the right way round, and with a resistor in series to limit the current.

![Series circuit and parallel circuit with lamps](images/ocr/physics/ocr1-series-parallel-circuits.png)

### 5. Mains electricity and safety

**Direct current (DC)** flows in one direction only. Cells and batteries supply DC.

**Alternating current (AC)** repeatedly changes direction. Mains electricity in the UK is AC at **50 Hz** (50 cycles each second, so it reverses direction 100 times each second), and the live wire is at about **230 V** to earth (potential difference).

A three-core mains cable has three wires:

| Wire | Colour | What it does |
| --- | --- | --- |
| **Live** | Brown | Carries the high potential difference, about 230 V to earth. This wire is dangerous. |
| **Neutral** | Blue | Carries current away from the appliance; it is close to earth potential (about 0 V). |
| **Earth** | Green and yellow stripes | A safety wire connected to the metal case of an appliance. It carries no current when the appliance works normally. |

**How the earth wire and fuse protect you:** a **fuse** is a thin wire that melts and breaks the circuit if the current is too large. A metal-cased appliance is connected to the earth wire. If the live wire touches the metal case, a large current flows to earth. The fuse melts, breaks the circuit and disconnects the live wire, so the case cannot stay "live". A **circuit breaker** does the same job but can be reset.

**Double-insulated appliances** have plastic cases and no earth wire. The case cannot become live, so the earth wire is not needed.

**Mains hazards:** damaged insulation, overheating cables, too much current from too many appliances, and using electricity near water. Correct wiring, a fuse of the right value, an earth wire where needed and a residual current device (RCD) reduce the risk.

## Key terms

| Term | Meaning |
| --- | --- |
| Total resistance | The combined resistance of all components in a circuit. |
| Alternating current (AC) | Current that repeatedly changes direction, like mains electricity. |
| Direct current (DC) | Current that flows in one direction only, like current from a cell. |
| Fuse | A thin wire that melts and breaks the circuit when the current is too large. |
| Circuit breaker | A switch that automatically breaks the circuit when the current is too large; it can be reset. |
| Live wire | The brown wire at about 230 V to earth that carries the high potential difference. |
| Neutral wire | The blue wire that carries current away and is near earth potential. |
| Earth wire | The green-and-yellow safety wire connected to the metal case of an appliance. |
| Double insulation | A plastic case with no metal parts that can become live, so no earth wire is needed. |
| Thermistor | A resistor whose resistance decreases as temperature rises. |
| Light-dependent resistor (LDR) | A resistor whose resistance decreases as light intensity increases. |
| LED | A diode that emits light when current flows in the forward direction. |

## Worked examples

### Example 1: two resistors in series and in parallel

Two resistors of $6\ \Omega$ and $3\ \Omega$ are connected to a $9\ \text{V}$ supply. Calculate the total resistance and current when they are in series, then when they are in parallel.

**Model answer:**

1. Series: $R_{\text{total}} = 6 + 3 = 9\ \Omega$. (1 mark)
2. $I = V/R = 9\ \text{V} / 9\ \Omega = 1\ \text{A}$. (1 mark)
3. Parallel: each branch has the full $9\ \text{V}$. Current in the $6\ \Omega$ branch $= 9/6 = 1.5\ \text{A}$; current in the $3\ \Omega$ branch $= 9/3 = 3\ \text{A}$. (2 marks)
4. Total current $= 1.5 + 3 = 4.5\ \text{A}$. (1 mark)
5. Total resistance $= V/I = 9\ \text{V} / 4.5\ \text{A} = 2\ \Omega$. (2 marks)
6. Check with the formula: $1/R = 1/6 + 1/3 = 3/6 = 1/2$, so $R = 2\ \Omega$; it is less than the smallest branch resistance. (1 mark)

### Example 2: power and energy for a kettle

An electric kettle is connected to the $230\ \text{V}$ mains supply. The current through it is $10\ \text{A}$, and it is switched on for $5.0$ minutes. Calculate the power of the kettle and the energy transferred.

**Model answer:**

1. $P = VI = 230\ \text{V} \times 10\ \text{A} = 2300\ \text{W}$ (or $2.3\ \text{kW}$). (2 marks)
2. $t = 5.0 \times 60 = 300\ \text{s}$. (1 mark)
3. $E = P t = 2300\ \text{W} \times 300\ \text{s} = 690\,000\ \text{J}$. (2 marks)
4. Round: $E = 690\ \text{kJ}$ (or $6.9 \times 10^5\ \text{J}$). (1 mark)

### Example 3: heat in a resistor

A heater has a resistance of $20\ \Omega$ and carries a current of $3.0\ \text{A}$. Calculate the power transferred as heat. How much energy is transferred in $2.0$ minutes?

**Model answer:**

1. $P = I^2 R = (3.0\ \text{A})^2 \times 20\ \Omega$. (1 mark)
2. $P = 9.0 \times 20 = 180\ \text{W}$. (1 mark)
3. $t = 2.0 \times 60 = 120\ \text{s}$. (1 mark)
4. $E = P t = 180\ \text{W} \times 120\ \text{s} = 21\,600\ \text{J}$ (or $21.6\ \text{kJ}$). (2 marks)

### Example 4: how the earth wire and fuse protect the user

A metal-cased washing machine has an earth wire and a fuse. The live wire inside comes loose and touches the metal case. Explain how the earth wire and fuse protect the user from an electric shock.

**Model answer:**

1. The metal case is connected to the earth wire. (1 mark)
2. The live wire now makes a low-resistance path from the live wire through the case to earth, so a very large current flows. (1 mark)
3. The large current melts the fuse (or trips the circuit breaker), which breaks the circuit and disconnects the live wire. (1 mark)
4. The case does not stay live, so a person touching it does not receive a shock. (1 mark)

## Exam technique and mark-scheme wording

- **Power and energy equations.** Learn $P = VI$, $P = I^2R$, $E = Pt$ and $E = QV$. Show the equation, substitute with units, give the answer with its unit.
- **Converting units.** Multiply minutes by 60 to get seconds; multiply kW by 1000 to get W; divide J by 1000 to get kJ. Marks are often lost by using minutes in $E = Pt$.
- **Total resistance in parallel.** Always state that it is smaller than the smallest branch resistance. You can find it from $R = V/I$ using the total current, or from $1/R = 1/R_1 + 1/R_2$.
- **Mains safety wording.** The accepted chain is: "live wire touches the metal case → large current flows to earth through the earth wire → fuse melts / circuit breaker trips → circuit is broken → live wire is disconnected". "Do not accept" answers that say the fuse melts because the appliance gets hot, or that the earth wire carries current in normal use.
- **AC and DC.** Say "AC changes direction; DC flows in one direction only". Mains in the UK is 50 Hz, about 230 V.
- **Components.** For a thermistor or LDR, always link the change in resistance to the change in the physical quantity: "temperature rises → resistance decreases". For a diode: "allows current in one direction only" or "changes AC to DC" (rectifier).
- **Power rating.** A higher power rating means more energy transferred per second, not a higher potential difference.

## Common examiner mistakes

1. **Adding resistances in parallel as if they were in series.** Correct: parallel total resistance is less than the smallest branch resistance.
2. **Using minutes in $E = Pt$.** Correct: $t$ must be in seconds.
3. **Using kW without converting.** Correct: $2.0\ \text{kW} = 2000\ \text{W}$.
4. **Saying the earth wire carries current all the time.** Correct: it only carries current if a fault connects the live wire to the metal case.
5. **Saying the fuse protects the appliance by making it work better.** Correct: the fuse melts and breaks the circuit when the current is too large.
6. **Saying AC "flows both ways at once".** Correct: AC repeatedly changes direction; UK mains is 50 Hz, which means 50 cycles per second, so it reverses direction 100 times per second.
7. **Confusing the brown and blue wires.** Correct: brown is live (about 230 V), blue is neutral (near 0 V), green-and-yellow is earth.
8. **Saying a diode "resists current".** Correct: a diode allows current in one direction only; in reverse bias the current is almost zero.

## Self-check quiz

1. State the rule for the total resistance of resistors in series.
2. State one fact about the total resistance of two resistors in parallel compared with the branch resistances.
3. A $230\ \text{V}$ supply drives a current of $4.0\ \text{A}$ through an appliance. Calculate its power.
4. An LED is used as an indicator. State the name of the component that lets current flow through it in one direction only, and state how a diode is used in a rectifier circuit.
5. State one difference between alternating current and direct current, and state the frequency of UK mains electricity.
6. State the colours and functions of the live, neutral and earth wires in a three-core mains cable.
7. A $12\ \Omega$ resistor carries a current of $2.0\ \text{A}$. Calculate the power transferred and the energy transferred in $3.0$ minutes.
8. Explain why a double-insulated appliance does not need an earth wire.

```youtube
id: WLaUmNr4lho
title: GCSE Physics Revision "Calculating Energy Transferred by Appliances"
channel: Freesciencelessons
```

```youtube
id: tb8mW-FiexA
title: GCSE Physics - Plugs & Wires - Earth Wire | Neutral Wire | Live Wire (2027/28 exams)
channel: Cognito
```

## Self-check answers

1. The total resistance is the sum of the individual resistances: $R_{\text{total}} = R_1 + R_2 + \dots$ (1 mark).
2. The total resistance is less than the smallest branch resistance (1 mark), because there are more paths for current (1 mark).
3. $P = VI = 230\ \text{V} \times 4.0\ \text{A}$ (1 mark) $= 920\ \text{W}$ (1 mark).
4. A diode (1 mark). In a rectifier circuit it changes alternating current (AC) to direct current (DC) (1 mark).
5. AC repeatedly changes direction; DC flows in one direction only (1 mark). UK mains is 50 Hz (1 mark).
6. Live: brown, carries the high potential difference, about 230 V to earth (1 mark). Neutral: blue, carries current away and is near earth potential (1 mark). Earth: green and yellow, safety wire connected to the metal case (1 mark).
7. $P = I^2R = (2.0\ \text{A})^2 \times 12\ \Omega = 48\ \text{W}$ (1 mark). $t = 3.0 \times 60 = 180\ \text{s}$; $E = Pt = 48\ \text{W} \times 180\ \text{s} = 8640\ \text{J}$ (2 marks).
8. Its case is made of plastic (an insulator), so the case cannot become live (1 mark); the user cannot touch a live metal part, so no earth wire is needed (1 mark).
