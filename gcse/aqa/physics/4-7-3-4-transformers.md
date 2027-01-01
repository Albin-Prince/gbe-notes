**Specification:** AQA GCSE Physics 4.7.3.4 · **Sub-point:** Transformers · **Tier:** Separate Physics only (Higher tier only)

## What you need to know

**Separate Physics only, Higher tier only.** This sub-point is for GCSE Physics 8463, for Higher tier students. Combined Science students do not study it. It builds on the generator effect (4.7.3.1) and the National Grid (4.2.4.3), so check those pages first if you have not met them.

### Start from zero: what a transformer does

Mains electricity in the UK is supplied at about $230\ \text{V}$. That is safe for your home, but it is far too low to send efficiently down a cable for hundreds of kilometres, and it is far too high for many small devices. A **transformer** is a device that changes the size of an alternating potential difference. It can make it bigger (**step up**) or smaller (**step down**).

Here is the key idea that makes it work. A **potential difference** (p.d., or voltage) is what pushes charge around a circuit. A **current** is the flow of charge. Mains is **alternating current** (a.c.): the current keeps changing direction, about 50 times every second in the UK. An alternating current makes a **magnetic field** that is always **changing** — growing, shrinking and reversing. A **changing magnetic field** near a wire induces a potential difference across the ends of the wire. That is the **generator effect** (also called electromagnetic induction).

So a transformer is two coils of wire that are **not connected to each other**, but are joined by a loop of soft **iron**. The a.c. in the first coil makes a changing magnetic field in the iron. The iron carries that changing field to the second coil, where it induces a p.d.

**Analogy:** a transformer is like a **lever**. A lever lets you trade a small force for a longer movement — it does not give you extra energy for free. A transformer trades one thing for another: it changes the p.d. and the current in **opposite** ways. It does not increase the power.

### The parts of a transformer

A transformer has a **primary coil** of wire connected to the input supply, a **secondary coil** of wire connected to the output circuit, and an **iron core** around which both coils are wound. The two coils are not connected by wires. They are linked only by the **iron core**. Iron is used for the core because it is **easily magnetised**: it carries the changing magnetic field from the primary coil to the secondary coil.

### How a transformer works

1. An **alternating current** flows through the primary coil.
2. The alternating current makes a **changing magnetic field** around the primary coil. This magnetises and demagnetises the iron core many times each second.
3. The changing magnetic field travels through the iron core to the secondary coil. So the magnetic field around the secondary coil is **changing**.
4. The changing magnetic field induces a **potential difference** across the secondary coil by the **generator effect**.
5. If the secondary coil is part of a complete circuit, an alternating current is induced in it.

A transformer only works with **alternating current**. A steady direct current (d.c.) would make a constant magnetic field, so nothing around the secondary coil would change, and no potential difference would be induced. This is why transformers are used in the **National Grid**, which supplies a.c.

### The turns ratio

The ratio of the potential differences across the two coils is the same as the ratio of the numbers of turns on them:

$$\frac{V_p}{V_s} = \frac{n_p}{n_s}$$

This equation is given on the Physics equation sheet, so you do not have to recall it. You do have to choose it and use it correctly.

| Symbol | Quantity | Unit |
| --- | --- | --- |
| $V_p$ | potential difference across the primary coil | volt, V |
| $V_s$ | potential difference across the secondary coil | volt, V |
| $n_p$ | number of turns on the primary coil | a count (no unit) |
| $n_s$ | number of turns on the secondary coil | a count (no unit) |

Keep primary values on the top and secondary values on the bottom. You can rearrange the equation to find any one of the four quantities:

- $V_s = V_p \times \dfrac{n_s}{n_p}$
- $V_p = V_s \times \dfrac{n_p}{n_s}$
- $n_s = n_p \times \dfrac{V_s}{V_p}$
- $n_p = n_s \times \dfrac{V_p}{V_s}$

**Five-step method for any transformer calculation:** (1) write the equation $\dfrac{V_p}{V_s} = \dfrac{n_p}{n_s}$; (2) rearrange it to make the quantity you need the subject; (3) put the numbers in, with their units; (4) work out the answer; (5) write the answer with its unit (V for a p.d., turns for a number of turns — this is a count, so no unit).

### Step-up and step-down transformers

- In a **step-up transformer**, $V_s > V_p$. The secondary coil has **more turns** than the primary coil ($n_s > n_p$), so the p.d. is increased.
- In a **step-down transformer**, $V_s < V_p$. The secondary coil has **fewer turns** than the primary coil ($n_s < n_p$), so the p.d. is decreased.

### Power in a 100% efficient transformer

A transformer does **not** increase the energy or the power. If the transformer is 100% efficient (no energy is wasted), the power output equals the power input:

$$V_s \times I_s = V_p \times I_p \qquad (\text{power output} = \text{power input})$$

This equation is given on the Physics equation sheet. $V_s \times I_s$ is the power output from the secondary coil and $V_p \times I_p$ is the power input to the primary coil. Power is measured in watts, W, because $\text{power} = \text{p.d.} \times \text{current}$.

In a transformer, the p.d. and the current change in **opposite** ways. If a step-up transformer makes the p.d. bigger, the current in the secondary coil is smaller for the same power. If a step-down transformer makes the p.d. smaller, the current in the secondary coil is bigger. For example, a step-up transformer that multiplies the p.d. by 50 divides the current by 50.

### Transformers and the National Grid

The National Grid uses transformers to transmit electrical power efficiently:

1. A **step-up transformer** near the power station raises the potential difference to a very high value (for example, $400\,000\ \text{V}$).
2. Power is transmitted at high p.d. Since $\text{power} = \text{p.d.} \times \text{current}$, a high p.d. means a **smaller current** for the same power.
3. The energy wasted as thermal energy by heating in the cables depends on the current (and on the cable's resistance): the smaller the current, the less heating in the cables. This makes transmission more efficient, and thinner, cheaper cables can be used.
4. Near homes and factories, **step-down transformers** reduce the p.d. to a safe value for use (for example, $230\ \text{V}$).

## Key terms

| Term | Meaning |
| --- | --- |
| Transformer | A device that changes the size of an alternating potential difference using electromagnetic induction between two coils. |
| Primary coil | The coil connected to the input supply; the alternating current in it makes a changing magnetic field. |
| Secondary coil | The coil connected to the output circuit; the changing magnetic field induces a p.d. across it. |
| Iron core | The soft iron core that links the two coils and is easily magnetised, so it carries the changing magnetic field from primary to secondary. |
| Step-up transformer | A transformer with more turns on the secondary coil than on the primary coil; it increases the potential difference. |
| Step-down transformer | A transformer with fewer turns on the secondary coil than on the primary coil; it decreases the potential difference. |
| Turns ratio | The ratio $n_p / n_s$ of the turns on the two coils, which equals $V_p / V_s$. |
| Alternating current (a.c.) | A current that keeps changing direction; needed for a transformer to work. |
| Induced potential difference | The p.d. produced across the secondary coil by the changing magnetic field (generator effect). |
| Power | The rate of energy transfer, in watts (W); for an electrical supply, power = p.d. × current. |
| National Grid | The network of cables and transformers that carries electrical power around the country. |
| Generator effect | The induction of a p.d. when a conductor moves relative to a magnetic field, or when the magnetic field around it changes. |

## Worked examples

### Worked example 1: finding the number of turns on the secondary coil (3 marks)

A step-down transformer has $2000$ turns on the primary coil and is connected to a $230\ \text{V}$ alternating supply. It produces an output of $23\ \text{V}$ across the secondary coil. Calculate the number of turns on the secondary coil.

**Step 1.** Write the equation: $\dfrac{V_p}{V_s} = \dfrac{n_p}{n_s}$.

**Step 2.** Rearrange for $n_s$: multiply both sides by $n_s$ and divide by $V_s$:

$$n_s = n_p \times \frac{V_s}{V_p}$$

**Steps 3–4.** Put the numbers in:

$$n_s = 2000 \times \frac{23}{230} = 2000 \times 0.10 = 200\ \text{turns}$$

**Answer:** $n_s = 200$ turns (1 mark for rearranging, 1 mark for the value, 1 mark for the unit "turns").

### Worked example 2: a step-up transformer (3 marks)

A power station generator produces a p.d. of $230\ \text{V}$ across the primary coil of a step-up transformer. The primary coil has $500$ turns and the secondary coil has $25\,000$ turns. Calculate the output p.d.

**Step 1.** Equation: $\dfrac{V_p}{V_s} = \dfrac{n_p}{n_s}$.

**Step 2.** Rearrange for $V_s$:

$$V_s = V_p \times \frac{n_s}{n_p}$$

**Steps 3–4.**

$$V_s = 230 \times \frac{25\,000}{500} = 230 \times 50 = 11\,500\ \text{V}$$

**Answer:** $V_s = 11\,500\ \text{V}$ (or $1.15 \times 10^4\ \text{V}$). (1 mark for substitution, 1 mark for the value, 1 mark for the unit V.)

### Worked example 3: current in the primary coil (4 marks)

The step-up transformer in Worked example 2 is 100% efficient. The secondary coil supplies a current of $2.0\ \text{A}$ at $11\,500\ \text{V}$. Calculate the current drawn from the input supply at $230\ \text{V}$.

**Step 1.** The transformer is 100% efficient, so use $V_p I_p = V_s I_s$.

**Step 2.** Rearrange for $I_p$:

$$I_p = \frac{V_s I_s}{V_p}$$

**Steps 3–4.** Power output $= 11\,500 \times 2.0 = 23\,000\ \text{W}$, so

$$I_p = \frac{23\,000}{230} = 100\ \text{A}$$

**Answer:** $I_p = 100\ \text{A}$ (1 mark for using $V_p I_p = V_s I_s$ or finding the output power, 1 mark for rearranging, 1 mark for the value, 1 mark for the unit A).

Notice the pattern: the step-up transformer made the p.d. 50 times bigger and the current 50 times smaller, so the power stayed the same.

### Worked example 4: why the National Grid uses high p.d. (4 marks)

Explain why the National Grid transmits electrical power at a very high potential difference.

**Model answer.** A step-up transformer raises the p.d. to a very high value (1 mark). For the same power, a higher p.d. means a smaller current in the transmission cables, because $\text{power} = \text{p.d.} \times \text{current}$ (1 mark). The energy wasted as thermal energy by heating in the cables depends on the current, so a smaller current means less energy is wasted (1 mark). This makes transmission more efficient; near homes, a step-down transformer reduces the p.d. to a safe value such as $230\ \text{V}$ (1 mark).

## Exam technique and mark-scheme wording

This topic has two equations that are given on the Physics equation sheet: $\dfrac{V_p}{V_s} = \dfrac{n_p}{n_s}$ and $V_s I_s = V_p I_p$.

- **1-mark questions** ask for a name, a material or a unit. Example: "State the unit of potential difference." Model answer: "Volt, V." Example: "Name the material used for the core of a transformer." Model answer: "Iron."
- **2-mark questions** need two linked points. Example: "Explain why iron is used for the core of a transformer." Answer: "Iron is easily magnetised (1 mark), so it carries the changing magnetic field from the primary coil to the secondary coil (1 mark)."
- **3-mark calculations** need the equation or rearrangement, the substitution and the answer with its unit. Write the rearranged equation first, then put the numbers in, then give the value with V, turns or A.
- **4-mark calculations** combine the two equations: find the power output with $P = V_s I_s$, then use $V_p I_p = V_s I_s$ to find the input current. Show each step.
- **6-mark extended-response questions** (for example, "Explain how a transformer works and why step-up transformers are used in the National Grid") need: the primary coil and alternating current, the changing magnetic field in the iron core, the induced p.d. in the secondary coil, the turns ratio for step-up and step-down, and the transmission advantage of high p.d. and low current. The mark scheme uses levels, so write in full sentences and use the key terms correctly.

Rules for calculations:

- Keep the turns ratio in the same order as the p.d. ratio: primary on top, secondary on the bottom.
- For a 100% efficient transformer, power input equals power output; never set the two currents equal.
- Check whether the question wants a step-up or step-down answer: a step-up transformer has more turns on the secondary coil and a bigger output p.d.

Useful sentence starters:

- "An alternating current in the primary coil produces a changing magnetic field ..."
- "The iron core is easily magnetised, so ..."
- "The changing magnetic field induces a potential difference across the secondary coil because ..."
- "For a 100% efficient transformer, $V_p I_p = V_s I_s$, so ..."

## Common examiner mistakes

- **Mistake:** A transformer works with direct current.
  **Correct version:** It only works with alternating current, because a steady d.c. makes a constant magnetic field and nothing changes at the secondary coil.
- **Mistake:** A step-up transformer increases the power output.
  **Correct version:** In a 100% efficient transformer the power output equals the power input. The p.d. goes up and the current goes down.
- **Mistake:** Putting the turns ratio the wrong way up.
  **Correct version:** $\dfrac{V_p}{V_s} = \dfrac{n_p}{n_s}$: primary values go with primary values, secondary values with secondary values.
- **Mistake:** Using the p.d. ratio for the currents.
  **Correct version:** The currents are in the opposite ratio: $V_p I_p = V_s I_s$.
- **Mistake:** The coils are joined to each other by wires.
  **Correct version:** The coils are linked only by the iron core and the changing magnetic field in it.
- **Mistake:** The p.d. is induced in the secondary coil because the primary coil is near it.
  **Correct version:** It is induced because the magnetic field around the secondary coil is changing (generator effect).
- **Mistake:** Leaving out the unit, or giving the number of turns a unit.
  **Correct version:** Give V for potential difference, A for current, W for power, and "turns" (a count) for the number of turns.
- **Mistake:** Writing about laminated cores or eddy currents in a transmission answer.
  **Correct version:** The specification does not require these. Focus on the iron core being easily magnetised and on high p.d. giving a low current and less heating.

## Self-check quiz

1. Name the three main parts of a basic transformer.
2. Explain why iron is used for the core of a transformer.
3. Explain why a transformer does not work with a steady direct current.
4. A step-up transformer has $400$ turns on the primary coil and $8000$ turns on the secondary coil. The input p.d. is $230\ \text{V}$. Calculate the output p.d.
5. A transformer has an input p.d. of $230\ \text{V}$ and an output p.d. of $23\ \text{V}$. It has $1500$ turns on the primary coil. Calculate the number of turns on the secondary coil.
6. A 100% efficient transformer has an input p.d. of $20\ \text{V}$ and an input current of $1.5\ \text{A}$. Its output p.d. is $5.0\ \text{V}$. Calculate the output current.
7. Explain how a step-up transformer and a step-down transformer are different.
8. Explain why the National Grid transmits power at high potential difference and low current.

```youtube
id: 7RtBUEZbKmI
title: GCSE Physics - How Transformers Work (2026/27 exams)
channel: Cognito
```

```youtube
id: M9ytpIMB5d8
title: GCSE Physics Revision "Transformers" (Triple)
channel: Freesciencelessons
```

## Self-check answers

1. A primary coil, a secondary coil and an iron core (3 marks; 1 each).
2. Iron is easily magnetised (1 mark), so it carries the changing magnetic field from the primary coil to the secondary coil (1 mark).
3. A steady direct current makes a constant magnetic field (1 mark). The magnetic field around the secondary coil does not change, so no potential difference is induced in it (1 mark).
4. $V_s = V_p \times \dfrac{n_s}{n_p} = 230 \times \dfrac{8000}{400} = 230 \times 20 = 4600\ \text{V}$ (1 mark for substitution, 1 mark for the value, 1 mark for the unit V).
5. $n_s = n_p \times \dfrac{V_s}{V_p} = 1500 \times \dfrac{23}{230} = 1500 \times 0.10 = 150$ turns (1 mark for substitution, 1 mark for the value).
6. Power input $= V_p I_p = 20 \times 1.5 = 30\ \text{W}$ (1 mark). For 100% efficiency, $V_s I_s = 30\ \text{W}$ (1 mark), so $I_s = \dfrac{30}{5.0} = 6.0\ \text{A}$ (1 mark). Unit: A (1 mark).
7. A step-up transformer has more turns on the secondary coil than on the primary coil ($n_s > n_p$) and increases the potential difference ($V_s > V_p$) (1 mark). A step-down transformer has fewer turns on the secondary coil than on the primary coil ($n_s < n_p$) and decreases the potential difference ($V_s < V_p$) (1 mark).
8. A higher p.d. gives a smaller current for the same power, because $\text{power} = \text{p.d.} \times \text{current}$ (1 mark). A smaller current means less energy is wasted as thermal energy by heating in the transmission cables (1 mark), so transmission is more efficient (1 mark). Step-down transformers then reduce the p.d. to a safe value for homes (1 mark).
