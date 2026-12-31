**Specification:** OCR GCSE Physics A (Gateway) J249 Topic P4: Magnetism and magnetic fields (P4.1 Magnets and magnetic fields, P4.2 Uses of magnetism) · OCR GCSE Combined Science A (Gateway) J250 Topic P3: Electricity and magnetism (P3.3 Magnets and magnetic fields) · **Tier:** Combined and Separate. The shared core covers magnets, magnetic fields, electromagnets and the motor effect. Induction, generators, transformers and other wider applications of magnetism are **Separate Physics only**.

## What you need to know

This note is **Separate Physics only** (J249). It is about the opposite of the motor effect: instead of using electricity to make motion, we use motion (or a changing magnetic field) to make electricity. That idea gives us generators and transformers, and transformers are the reason electricity can travel across the country without too much energy being wasted.

### 1. Electromagnetic induction

In the motor effect, a current in a field feels a force. The reverse also happens: if a conductor **moves through a magnetic field**, a **potential difference** (a voltage) is caused across it. This is called **electromagnetic induction**, or the **generator effect**.

An everyday analogy: a moving magnet is like a person pushing a bike pump. Only while the pump is moving does air come out. In the same way, a potential difference appears only while the magnet and coil move **relative to each other**.

A potential difference is induced when:

1. a magnet moves into or out of a coil, or a coil moves over a magnet;
2. the magnetic field through a coil changes for any reason;
3. a wire cuts across magnetic field lines.

The induced potential difference is **bigger** if you:

1. move the magnet or coil **faster**;
2. use a **stronger magnet**;
3. use **more turns** on the coil;
4. use a coil with a **bigger area**.

If the coil is part of a **complete circuit**, the induced potential difference makes an induced current flow. If the circuit is broken, there is a potential difference but no current.

### 2. Generators (Separate Physics only)

A **generator** (or **dynamo**) uses electromagnetic induction to make electricity. A coil rotates between the poles of a magnet. The two ends of the coil are connected to the outside circuit by either a **split-ring commutator** or **slip rings**:

| Connection | What it does | Output |
| --- | --- | --- |
| **Split-ring commutator** | reverses the connections every half turn, so the current stays in one direction | direct current (DC) |
| **Slip rings** | keep the same connection all the way round | alternating current (AC) |

The faster the coil turns, the bigger the induced potential difference and the higher the frequency of the AC.

### 3. Transformers

A **transformer** changes the size of an alternating potential difference. It has two coils wound on a **soft iron core**:

- the **primary coil** is connected to the input (the supply);
- the **secondary coil** is connected to the output (the load or the transmission lines).

How it works, step by step:

1. An **alternating current** flows in the primary coil.
2. This makes a **changing magnetic field** in the soft iron core.
3. The changing field passes through the secondary coil.
4. Because the field through the secondary coil is changing, a potential difference is **induced** across it.
5. The **size** of the output potential difference depends on how many turns each coil has.

A transformer does not work with **direct current**. A steady direct current makes a steady magnetic field, and a steady field does not cause induction because nothing is changing.

**Step-up and step-down:**

- A **step-up transformer** has **more turns on the secondary** coil than on the primary. It **increases** the potential difference.
- A **step-down transformer** has **fewer turns on the secondary** coil. It **decreases** the potential difference.

### 4. Transformer equations

**Turns ratio (potential difference):**

$$\frac{V_p}{V_s} = \frac{N_p}{N_s}$$

| Symbol | Means | Unit |
| --- | --- | --- |
| $V_p$ | potential difference across the primary coil | volt (V) |
| $V_s$ | potential difference across the secondary coil | volt (V) |
| $N_p$ | number of turns on the primary coil | none (a count) |
| $N_s$ | number of turns on the secondary coil | none (a count) |

**Power (ideal transformer, 100% efficient):** the power output equals the power input.

$$V_p I_p = V_s I_s$$

| Symbol | Means | Unit |
| --- | --- | --- |
| $I_p$ | current in the primary coil | ampere (A) |
| $I_s$ | current in the secondary coil | ampere (A) |

A step-up transformer **increases the potential difference and decreases the current** in the same ratio. It does **not** increase the power.

**Unit conversions:**

- kV → V: multiply by 1000, so $25\ \text{kV} = 25\,000\ \text{V}$;
- mA → A: divide by 1000, so $80\ \text{mA} = 0.080\ \text{A}$.

**Worked example: transformer (the overview example).**

A transformer has $1200$ turns on the primary coil and $60$ turns on the secondary coil. The primary potential difference is $240\ \text{V}$. Find the secondary potential difference.

1. Write the equation: $\frac{V_p}{V_s} = \frac{N_p}{N_s}$.
2. Rearrange for $V_s$: $V_s = \frac{V_p N_s}{N_p}$.
3. Substitute with units: $V_s = \frac{240\ \text{V} \times 60}{1200}$.
4. Work out: $240 \times 60 = 14\,400$; $14\,400 \div 1200 = 12$.
5. Answer: $V_s = 12\ \text{V}$. This is a step-down transformer, because $N_s < N_p$.

### 5. Transformers and the National Grid

The **National Grid** moves electricity from power stations to homes and factories.

1. A **step-up transformer** at the power station raises the potential difference to a very high value (for example 400 kV).
2. At a high potential difference, the **same power travels with a smaller current** ($P = VI$, so if $V$ is big, $I$ is small).
3. A smaller current means **less energy is wasted as heat** in the transmission cables (the cables have resistance, and the heat loss depends on the current).
4. **Step-down transformers** near towns and homes lower the potential difference to a safe value (about 230 V for domestic sockets).
5. A step-down transformer also raises the current back up, so homes still get the power they need.

**Why high potential difference saves energy:** the heating in a cable is $P_{\text{loss}} = I^2 R$. If the current is 10 times smaller, the heat loss per second is 100 times smaller.

## Key terms

| Term | Meaning |
| --- | --- |
| Electromagnetic induction | The creation of a potential difference in a conductor when it moves through a magnetic field, or the field through it changes |
| Generator effect | Another name for electromagnetic induction |
| Induced potential difference | A potential difference caused by a changing magnetic field or by a conductor cutting field lines |
| Generator (alternator) | A machine that turns rotation into electricity using electromagnetic induction and slip rings (AC) |
| Dynamo | A generator that uses a split-ring commutator to give direct current (DC) |
| Power | The rate of transferring energy, measured in watts (W) |
| Transformer | A device that changes the size of an alternating potential difference using two coils on a soft iron core |
| Primary coil | The input coil of a transformer, connected to the supply |
| Secondary coil | The output coil of a transformer, connected to the load or transmission lines |
| Step-up transformer | A transformer with more turns on the secondary coil; it increases the potential difference |
| Step-down transformer | A transformer with fewer turns on the secondary coil; it decreases the potential difference |
| Turns ratio | The ratio of the number of turns on the two coils, $N_p / N_s$ |
| Direct current (DC) | A current that flows in one direction only |
| National Grid | The network of cables and transformers that moves electricity from power stations to users |

## Worked examples

### Example 1: step-up transformer (3 marks)

**Question:** A step-up transformer has $1000$ turns on the primary coil and $16\,000$ turns on the secondary coil. The input is $25\ \text{kV}$. Calculate the output potential difference.

**Model answer:**
1. $V_p = 25\ \text{kV} = 25\,000\ \text{V}$, and $V_s = \frac{V_p N_s}{N_p}$. (1 mark)
2. $V_s = \frac{25\,000\ \text{V} \times 16\,000}{1000}$. (1 mark)
3. $V_s = 400\,000\ \text{V} = 400\ \text{kV}$. (1 mark)

### Example 2: current in the secondary coil (3 marks)

**Question:** A transformer is 100% efficient. The primary coil is at $240\ \text{V}$ and $0.10\ \text{A}$. The secondary coil is at $12\ \text{V}$. Calculate the current in the secondary coil.

**Model answer:**
1. Power in: $V_p I_p = 240\ \text{V} \times 0.10\ \text{A} = 24\ \text{W}$. (1 mark)
2. For 100% efficiency: $V_s I_s = 24\ \text{W}$, so $I_s = \frac{24\ \text{W}}{12\ \text{V}}$. (1 mark)
3. $I_s = 2.0\ \text{A}$. (1 mark)

### Example 3: why transformers need alternating current (3 marks)

**Question:** Explain why a transformer does not work when the primary coil is connected to a direct current supply.

**Model answer:**
1. A direct current makes a **steady** magnetic field in the core. (1 mark)
2. A steady field through the secondary coil does not change, so no potential difference is induced. (1 mark)
3. An alternating current makes a changing field, so the field through the secondary coil changes and induces a potential difference. (1 mark)

## Exam technique and mark-scheme wording

- **Always state the word "changing".** Marks for transformers and induction come from "**changing** magnetic field" and "**induces** a potential difference". "The magnetic field passes to the secondary coil" earns nothing on its own.
- **Turns ratio vs power.** If the question gives turns and a potential difference, use $\frac{V_p}{V_s} = \frac{N_p}{N_s}$. If it gives two potential differences and two currents (100% efficient), use $V_p I_p = V_s I_s$.
- **Step-up or step-down.** Say "step-down, because there are fewer turns on the secondary coil". Just "step-down" often earns only 1 of 2 marks.
- **High-voltage transmission.** The full chain is: step-up transformer → high potential difference → small current for the same power → less heat lost in cables ($I^2R$) → step-down transformer for users. Each link is a mark.
- **Three-mark explain questions** on induction want: the coil cuts field lines (or the field through the coil changes) → a potential difference is induced → a current flows if the circuit is complete.
- `allow` "induced voltage" for "induced potential difference"; `do not accept` "the transformer increases the power" — it does not.

## Common examiner mistakes

1. **Saying a transformer works on DC.** It needs **alternating** current to make a changing magnetic field.
2. **Saying a transformer increases power.** An ideal transformer keeps power the same; it changes potential difference and current in opposite directions.
3. **Using the number of coils instead of the number of turns.** The equation uses the number of **turns** on each coil.
4. **Mixing up the coils.** $V_p$ and $N_p$ go together on the primary, $V_s$ and $N_s$ on the secondary.
5. **Saying a step-up transformer has fewer turns on the secondary.** It has **more** turns on the secondary.
6. **Forgetting to convert kV to V.** Convert both potential differences to the same unit before using the equation.
7. **Saying an induced current always flows.** It flows only when the circuit is complete; otherwise only a potential difference is induced.
8. **Saying the high potential difference itself carries the energy.** It is the **smaller current** at high potential difference that reduces the heat lost in the cables.

## Self-check quiz

1. What is electromagnetic induction?
2. State two ways to increase the potential difference induced in a coil.
3. What is the difference between the output of a dynamo and the output of an alternator?
4. Why does a transformer have a soft iron core?
5. Write the transformer turns-ratio equation.
6. A transformer has $400$ turns on the primary and $20$ turns on the secondary. The input is $230\ \text{V}$. Calculate the output potential difference.
7. A 100% efficient transformer has an input of $120\ \text{V}$ and $0.50\ \text{A}$. Its output is at $12\ \text{V}$. Calculate the output current.
8. Explain why the National Grid uses step-up transformers for transmission.

```youtube
id: IxqUjM8cOcU
title: GCSE Physics - Transformer Calculations (2026/27 exams)
channel: Cognito
```

## Self-check answers

1. The creation of a potential difference across a conductor when it cuts magnetic field lines or when the magnetic field through it changes. (1 mark)
2. Any two from: move the magnet or coil faster; use a stronger magnet; use more turns on the coil; use a coil with a bigger area. (2 marks)
3. A dynamo has a split-ring commutator and gives direct current (DC); an alternator has slip rings and gives alternating current (AC). (2 marks)
4. Soft iron is easily magnetised and demagnetised, so it carries the changing magnetic field from the primary coil to the secondary coil and strengthens it. (1 mark)
5. $\frac{V_p}{V_s} = \frac{N_p}{N_s}$. (1 mark)
6. $V_s = \frac{V_p N_s}{N_p} = \frac{230 \times 20}{400} = 11.5\ \text{V}$. (1 mark for substitution, 1 mark for answer, 1 mark for unit)
7. Power in $= 120 \times 0.50 = 60\ \text{W}$; $I_s = \frac{60}{12} = 5.0\ \text{A}$. (1 mark for power, 1 mark for answer, 1 mark for unit)
8. A step-up transformer raises the potential difference, so the same power can be transmitted with a smaller current; a smaller current means less energy is wasted as heat in the cables. (2 marks)
