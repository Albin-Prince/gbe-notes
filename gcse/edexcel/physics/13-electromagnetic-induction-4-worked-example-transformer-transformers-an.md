**Specification:** Edexcel GCSE Physics 1PH0 / 1SC0 — Topic 13: Electromagnetic Induction (Worked example: transformer). **Tier:** Combined and Separate.

## What you need to know

### What this note teaches

This note shows you, step by step, how to do transformer calculations and how those calculations explain the **National Grid**. It is about turning the ideas from the last note into full-marks method and numbers.

You need four equations:

$$\frac{V_p}{V_s} = \frac{N_p}{N_s}$$

$$V_p I_p = V_s I_s$$

$$P = V I$$

$$P = I^2 R$$

where:

- $V_p$, $V_s$ = p.d. across the primary and secondary coils, in volts (V);
- $N_p$, $N_s$ = number of turns on the primary and secondary coils;
- $I_p$, $I_s$ = current in the primary and secondary coils, in amperes (A);
- $P$ = power, in watts (W);
- $R$ = resistance of the transmission cable, in ohms ($\Omega$).

The turns equation ($V_p / V_s = N_p / N_s$) is **Separate Physics only (13.7P)**. The transmission calculations are **Separate Physics only (13.11P)** too.

### A four-step method for any transformer number question

**Analogy:** a transformer is like a gearbox. The two coils are "paired": whatever you do to one side, the other side follows in the ratio of the turns. So first decide which side is primary and which is secondary, then keep each value on its own side.

1. **List what you know and what you want.** Write $V_p$, $V_s$, $N_p$, $N_s$, $I_p$, $I_s$ with units. Draw two columns, "primary" and "secondary".
2. **Choose the right equation for what you want:**
   - for a voltage or a number of turns, use $\dfrac{V_p}{V_s} = \dfrac{N_p}{N_s}$;
   - for a current, use $V_p I_p = V_s I_s$ (assume 100% efficiency);
   - for a power, use $P = V I$.
3. **Rearrange the equation first**, then substitute the numbers **with units**.
4. **Calculate and give the answer with its unit**, rounded to 2 or 3 significant figures (or as asked).

Check the answer makes sense before you move on:

- If $N_s > N_p$, the transformer is step-up, so $V_s$ must be bigger than $V_p$.
- If $V_s > V_p$, the transformer is step-up, so $I_s$ must be smaller than $I_p$.
- For an ideal transformer, power in must equal power out.

### Why the National Grid uses high voltage

The **National Grid** is the network of transformers, cables and pylons that carries electrical energy from power stations to towns, factories and homes.

**The problem:** electrical energy is carried by cables that have resistance. A current flowing through a resistance transfers energy to internal energy (the cable gets warm). That energy is wasted; it does not reach the users.

**The solution:** transmit at a very high voltage (up to 400 kV) and a very small current.

Here is the reasoning, step by step:

1. The power carried by a cable is $P = V I$. For a fixed power $P$, $V$ and $I$ are inversely proportional: if you make the voltage 100 times bigger, the current becomes 100 times smaller.
2. The power wasted as heat in the cable is $P_{\text{loss}} = I^2 R$. Because the current is **squared**, making the current 100 times smaller makes the heat loss 10,000 times smaller.
3. So a high transmission voltage means a much smaller current, and a much smaller current means far less energy is wasted heating the cables.
4. A smaller current also means thinner, lighter cables can be used, which saves metal and money.

This is why the Grid uses transformers at both ends:

- **Step-up transformers** at the power station raise the voltage (for example from 25 kV to 400 kV) before transmission.
- **Step-down transformers** near towns and homes lower the voltage in stages, ending at about **230 V** for domestic use.

**Analogy:** pushing a lot of water through a narrow pipe at high pressure is easier than pushing it at low pressure: you need less "push" for the same flow, so less energy is lost in the pipe. The Grid uses this trade in reverse: high voltage, small current, small heat loss.

**Why not use transformers with d.c.?** Transformers need a changing magnetic field to induce a p.d. in the secondary coil, so they only work with a.c. The Grid therefore runs on a.c.

**Why use step-up transformers even though they are not 100% efficient?** Real transformers lose a small amount of energy as heat (in the coils and core). But the saving from a lower current in hundreds of kilometres of cable is far greater than that small loss. So the Grid still saves far more energy than the transformers use.

## Key terms

| Term | Meaning |
|---|---|
| National Grid | The network of transformers, cables and pylons that carries electricity from power stations to users. |
| Transmission | Carrying electrical energy long distances from power stations along cables. |
| Step-up transformer | A transformer with more secondary turns; it raises the voltage and lowers the current. |
| Step-down transformer | A transformer with fewer secondary turns; it lowers the voltage and raises the current. |
| High-voltage transmission | Sending power at very high voltage (up to 400 kV) and small current to reduce heat losses. |
| Power loss | Energy transferred to internal energy (heat) in the cables because of their resistance. |
| Resistance | How much a conductor opposes the flow of current, measured in ohms ($\Omega$). |
| Ideal transformer | A transformer assumed to have 100% efficiency, so power input equals power output. |
| Turns ratio | $N_p / N_s$, which equals $V_p / V_s$. |
| pylon | A tall tower that supports the long transmission cables overhead. |
| 230 V | The normal domestic mains voltage in the UK. |
| Efficiency | Useful power output divided by total power input. |

## Worked examples

### Example 1: secondary voltage and current (5 marks)

A transformer has 1,200 turns on the primary coil and 60 turns on the secondary coil. The primary is connected to a 230 V supply and the primary current is 0.10 A. The transformer is 100% efficient. Calculate (a) the secondary voltage and (b) the secondary current.

**Model answer:**

(a) Primary: $V_p = 230\text{ V}$, $N_p = 1200$. Secondary: $N_s = 60$, $V_s = ?$

$$\frac{V_p}{V_s} = \frac{N_p}{N_s} \quad \Rightarrow \quad V_s = V_p \times \frac{N_s}{N_p}$$

(1 mark)

$$V_s = 230\text{ V} \times \frac{60}{1200} = 11.5\text{ V}$$

(1 mark)

(b) For 100% efficiency, power in $=$ power out:

$$V_p I_p = V_s I_s$$

(1 mark)

$$\Rightarrow \quad I_s = \frac{V_p I_p}{V_s} = \frac{230\text{ V} \times 0.10\text{ A}}{11.5\text{ V}} = \frac{23\text{ W}}{11.5\text{ V}} = 2.0\text{ A}$$

(2 marks)

Checks: $N_s < N_p$, so the voltage goes down: 11.5 V is smaller than 230 V. The voltage steps down 20 times, so the current steps up 20 times: 0.10 A becomes 2.0 A. Power in $= 23\text{ W}$, power out $= 11.5 \times 2.0 = 23\text{ W}$. It works.

### Example 2: finding the primary current (3 marks)

A step-down transformer for a charger changes 230 V to 9.0 V. The secondary current is 2.0 A. Assuming 100% efficiency, calculate the primary current.

**Model answer:**

1. Power output $= V_s I_s = 9.0\text{ V} \times 2.0\text{ A} = 18\text{ W}$ (1 mark).
2. For 100% efficiency, power input $=$ 18 W, so $V_p I_p = 18\text{ W}$ (1 mark).
3. $I_p = \dfrac{18\text{ W}}{230\text{ V}} = 0.0783\text{ A} \approx 0.078\text{ A}$ (1 mark).

The primary current is smaller than the secondary current, because the voltage was stepped down.

### Example 3: turns for a step-up transformer (3 marks)

A step-up transformer at a power station raises 11 kV to 400 kV. The primary coil has 1,100 turns. Calculate the number of turns on the secondary coil.

**Model answer:**

1. Use $\dfrac{V_p}{V_s} = \dfrac{N_p}{N_s}$, so $N_s = N_p \times \dfrac{V_s}{V_p}$ (1 mark).
2. $V_s / V_p = 400\text{ kV} / 11\text{ kV} = 36.4$, so $N_s = 1100 \times 36.4$ (1 mark).
3. $N_s = 40{,}000\text{ turns}$ (to 2 significant figures) (1 mark).

### Example 4: comparing transmission voltages (4 marks)

A power station sends 20 MW of power along a cable of resistance 2.0 $\Omega$. Compare the power wasted as heat when the electricity is transmitted at (a) 400 kV and (b) 25 kV. (c) Give the percentage of the power lost in each case.

**Model answer:**

(a) At 400 kV:

$$I = \frac{P}{V} = \frac{20 \times 10^6\text{ W}}{400{,}000\text{ V}} = 50\text{ A}$$

(1 mark)

$$P_{\text{loss}} = I^2 R = (50\text{ A})^2 \times 2.0\ \Omega = 5000\text{ W} = 5.0\text{ kW}$$

(1 mark)

(b) At 25 kV:

$$I = \frac{P}{V} = \frac{20 \times 10^6\text{ W}}{25{,}000\text{ V}} = 800\text{ A}$$

$$P_{\text{loss}} = I^2 R = (800\text{ A})^2 \times 2.0\ \Omega = 1{,}280{,}000\text{ W} = 1.28\text{ MW}$$

(1 mark)

(c) Percentage lost $= \dfrac{P_{\text{loss}}}{P} \times 100\%$:

- at 400 kV: $\dfrac{5000}{20{,}000{,}000} \times 100\% = 0.025\%$;
- at 25 kV: $\dfrac{1{,}280{,}000}{20{,}000{,}000} \times 100\% = 6.4\%$.

(1 mark)

Transmitting at 400 kV wastes about 250 times less energy than at 25 kV, because the current is 16 times smaller and the heat loss depends on the current squared.

## Exam technique and mark-scheme wording

- **Always write the equation first, then substitute with units, then the answer with its unit.** A calculation answer without a unit loses a mark.
- **Label primary and secondary values before you substitute.** Write "primary: $V_p = 230\text{ V}$, $N_p = 1200$" and "secondary: $N_s = 60$" so you never mix the sides.
- **State the assumption for the power equation.** Write "assuming 100% efficiency, $V_p I_p = V_s I_s$". In reality some energy is transferred to internal energy, so real transformers are less than 100% efficient.
- **For National Grid explanation questions, give the two-equation chain.** "For the same power, $P = V I$, a higher voltage gives a smaller current (1 mark). Since heat loss is $P = I^2 R$, a smaller current gives much less energy wasted as heat (1 mark)."
- **Do not say "high voltage means less resistance".** The resistance of the cable is the same; it is the current that changes.
- **Give the reason for step-up and step-down transformers.** Step-up at the power station raises voltage to lower current during transmission; step-down near homes lowers it to the safe 230 V.
- **For "why use high voltage even though transformers lose energy?"**, say the small transformer losses are far outweighed by the much larger saving from reduced current in the cables.
- **Keep prefixes consistent.** 400 kV $= 400{,}000\text{ V}$; 20 MW $= 20 \times 10^6\text{ W}$. Convert before you substitute.

## Common examiner mistakes

1. **Mixing primary and secondary values.** Write the two columns and label each quantity. For example, do not put $N_s$ under $V_p$.
2. **Using the turns equation to find a current.** The turns equation relates voltage and turns only. Use $V_p I_p = V_s I_s$ for currents.
3. **Forgetting to convert kW, kV or MW into V or W.** 400 kV is $4.0 \times 10^5\text{ V}$; 20 MW is $2.0 \times 10^7\text{ W}$. Use the same prefix throughout.
4. **Forgetting to square the current in $P = I^2 R$.** The heat loss depends on current squared, which is why lowering the current helps so much.
5. **Saying high voltage "reduces resistance".** The cable's resistance stays the same; the current is smaller.
6. **Giving the power loss as the answer when the question asks for percentage or energy saved.** Work out $P_{\text{loss}} / P \times 100\%$ and include the % sign.
7. **Claiming transformers are 100% efficient in real life.** Use $V_p I_p = V_s I_s$ only as an assumption for an ideal transformer; say so.
8. **Missing the Separate Physics label.** Turn calculations (13.7P) and transmission comparisons (13.11P) are Separate Physics only.

## Self-check quiz

1. State the turns equation for a transformer, in symbols and in words.
2. A transformer has 1,000 turns on the primary and 200 turns on the secondary. The primary voltage is 230 V. Calculate the secondary voltage.
3. A transformer has a primary voltage of 12 V and a secondary voltage of 240 V. State whether it is step-up or step-down, and explain why.
4. State why the power wasted in a transmission cable depends so strongly on the current.
5. Explain why the National Grid uses step-up transformers at power stations and step-down transformers near homes.
6. A power station transmits 10 MW at 400 kV along a cable of resistance 4.0 $\Omega$. Calculate the current and the power lost as heat.
7. Give the assumption made when using $V_p I_p = V_s I_s$.
8. Explain why the Grid still uses high-voltage transmission even though transformers are not 100% efficient.


```youtube
id: _16o6j6YlXY
title: GCSE Physics Revision  "Transformer Calculations" (Triple)
channel: Freesciencelessons
```

```youtube
id: iNvGiTn64fQ
title: GCSE Physics Revision "The National Grid"
channel: Freesciencelessons
```

## Self-check answers

1. $\dfrac{V_p}{V_s} = \dfrac{N_p}{N_s}$: the ratio of primary voltage to secondary voltage equals the ratio of primary turns to secondary turns. (1 mark)
2. $V_s = V_p \times N_s / N_p = 230\text{ V} \times 200/1000 = 46\text{ V}$. (2 marks)
3. Step-up, because $N_s > N_p$ (assuming 100% efficiency) and the secondary voltage is bigger than the primary voltage. (1 mark)
4. The heat loss is $P = I^2 R$, so it increases with the square of the current: doubling the current makes the loss four times bigger. (1 mark)
5. Step-up transformers raise the voltage to lower the current, reducing heat loss in the transmission cables. Step-down transformers lower the voltage in stages to about 230 V, which is safe for homes and factories. (2 marks)
6. $I = P / V = 10 \times 10^6\text{ W} / 400{,}000\text{ V} = 25\text{ A}$ (1 mark). $P_{\text{loss}} = I^2 R = (25\text{ A})^2 \times 4.0\ \Omega = 2500\text{ W} = 2.5\text{ kW}$ (1 mark).
7. That the transformer is 100% efficient (no energy lost as heat), so power input equals power output. (1 mark)
8. The small energy lost in the transformers is much less than the energy that would be wasted heating the cables at low voltage and high current, so high-voltage transmission still saves energy overall. (1 mark)
