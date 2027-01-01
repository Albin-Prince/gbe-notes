**Specification:** OCR A Level Mathematics A H240 — 1.06i Modelling exponential growth and decay (Exponentials and logarithms).

## What you need to know

Many real quantities change by the same multiplier in equal time steps: a population that grows by a fixed percentage each year, a medicine that is cleared from the blood at a steady rate, or a radioactive sample. The bigger the quantity at any moment, the faster it changes. The **exponential model** turns this pattern into an equation you can use to predict values and times.

**Analogy:** growth is like a savings account that pays interest every instant: the more money in the account, the more interest it earns, so the balance climbs faster and faster. Decay is like a leaky bucket: the fuller the bucket, the faster the water leaks out, so it empties quickly at first and then more slowly.

### 1. The two forms of the model

$$N = N_0 e^{kt} \qquad \text{or} \qquad N = N_0 a^{t}$$

- $N$ = the quantity at time $t$ (population, mass, value, number of nuclei).
- $N_0$ = the **initial value**, the value when $t=0$. It is always positive.
- $k$ = the **rate constant** (also called the growth or decay constant), with units of $1/\text{(time unit)}$.
- $a$ = the **growth factor** per unit time; $a>0$.
- $t$ = time, measured in the same unit as the rate constant.

The two forms are the same model. Since $a^t = e^{t\ln a}$, comparing with $e^{kt}$ gives

$$a = e^{k} \qquad \text{and} \qquad k = \ln a.$$

| Sign of $k$ | Size of $a$ | Behaviour | Example |
| --- | --- | --- | --- |
| $k>0$ | $a>1$ | **Growth**: $N$ rises and the graph bends upwards | bacteria in a dish, compound interest |
| $k<0$ | $0<a<1$ | **Decay**: $N$ falls and the graph flattens towards zero | radioactive decay, drug clearance |

### 2. What the constants tell you

1. Put $t=0$: $N = N_0 e^{0} = N_0$. So $N_0$ is read straight off the model.
2. $k$ is the continuous **proportional rate of change** per unit time: $\frac{dN}{dt} = kN$, so $k$ is the rate of change at time $t$ divided by the value at that time. If $t$ is in years, $k$ is in years$^{-1}$.
3. For small $k$, a change of $k$ per unit time is roughly $100k\%$ per unit time, but this is only an approximation. Always keep the exact value $k$.
4. A percentage growth of $r\%$ per unit time means $a = 1+\frac{r}{100}$ and then $k=\ln a$. For example, $8\%$ per year gives $a=1.08$ and $k=\ln 1.08 \approx 0.0770$ per year.

**Doubling time and half-life.** Solve $N_0 e^{kT}=2N_0$ for growth and $N_0 e^{kT}=\frac12 N_0$ for decay:

$$T_{\text{double}} = \frac{\ln 2}{k}\ (k>0), \qquad T_{1/2} = \frac{\ln 2}{-k}\ (k<0).$$

Both times depend only on $k$, never on $N_0$. For example, $k=0.05$ per year gives a doubling time of $\frac{\ln 2}{0.05}\approx 13.9$ years.

### 3. Building and using a model: numbered steps

1. Name the variable and its units, and choose the time unit for $t$.
2. Write the model as $N=N_0e^{kt}$ (or $N=N_0a^t$).
3. Find $N_0$ from the value at $t=0$, or by solving with a known pair of values.
4. Find $k$: substitute a pair of values $(t,N)$, divide by $N_0$, take natural logs, and divide by $t$. If you are told the factor $a$, use $k=\ln a$.
5. **Predict a value:** substitute the given $t$ and evaluate.
6. **Find a time:** divide by $N_0$, take natural logs, then divide by $k$:
   $$t = \frac{1}{k}\ln\left(\frac{N}{N_0}\right).$$
7. **Doubling time or half-life:** use the formulae in section 2, or solve directly.
8. Interpret the answer in context with units, and check it lies inside the range where the model is sensible.

### 4. Assumptions, critique and limitations

The model assumes the rate of change of $N$ is proportional to $N$, with a constant $k$. Real data only follow this over a limited range.

- **Populations** cannot grow without limit: food, space and disease eventually slow the growth. A long-term exponential prediction is therefore unreliable; the model is valid only over a sensible range near the data.
- **Radioactive decay** models large numbers of nuclei with random decay; measured count rates have uncertainty, and background radiation must be subtracted.
- **Short-term fits** can look exponential by chance, especially with few data points.
- **Refinements:** collect more data over a longer time, fit the model only over the valid range, use a limiting model (such as a logistic curve) when growth must slow down, and state the limitations in your answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential model | $N=N_0e^{kt}$ or $N=N_0a^t$; quantity changes by a constant factor in equal time steps |
| Initial value $N_0$ | Value of $N$ at $t=0$; always positive |
| Rate constant $k$ | Continuous rate per unit time, in $1/\text{time unit}$; sign gives growth or decay |
| Growth factor $a$ | Multiplier per unit time; $a=e^k$ |
| Growth | $k>0$ (or $a>1$); $N$ increases |
| Decay | $k<0$ (or $0<a<1$); $N$ decreases towards zero |
| Doubling time | Time for $N$ to double, $\frac{\ln 2}{k}$ for $k>0$ |
| Half-life | Time for $N$ to halve, $\frac{\ln 2}{-k}$ for $k<0$ |
| Natural logarithm | $\ln x=\log_e x$, the inverse of $e^x$ |
| Limitation | A reason the model may not hold outside its range or assumptions |

## Worked examples

### Example 1: population model (4 marks)

A population of bacteria is modelled by $P=200e^{0.05t}$, where $t$ is measured in years and $P$ is in millions.

(a) State the initial population. (b) Find the time for the population to double. (c) Interpret, in context, the number $0.05$ in the model.

1. Put $t=0$: $P=200e^{0}=200$, so the initial population is 200 million (1 mark).
2. Double means $P=400$: $200e^{0.05t}=400$, so $e^{0.05t}=2$ (1 mark).
3. Take natural logs: $0.05t=\ln 2$, so $t=\frac{\ln 2}{0.05}\approx 13.9$ years (1 mark).
4. $0.05$ is the rate constant in years$^{-1}$: the population grows at a rate proportional to its size, at about 5% of its value per year continuously (1 mark).

### Example 2: drug clearance (4 marks)

The mass of a drug in the blood is $A=80e^{-0.15t}$ mg after $t$ hours.

(a) Find the half-life of the drug. (b) Find the time for the mass to fall below 10 mg.

1. Half-life: solve $e^{-0.15t}=\frac12$, so $-0.15t=-\ln 2$ and $t=\frac{\ln 2}{0.15}\approx 4.62$ hours (2 marks).
2. Set $A=10$: $80e^{-0.15t}=10$, so $e^{-0.15t}=\frac18=\frac{10}{80}$ (1 mark).
3. Take logs: $-0.15t=\ln\frac18=-2.0794$, so $t=\frac{2.0794}{0.15}\approx 13.9$ hours (1 mark).

### Example 3: percentage growth in $e$-form (3 marks)

A car worth £18 000 loses 12% of its value each year. Write a model in the form $V=V_0e^{kt}$ and find when its value is £9000.

1. The annual factor is $a=1-0.12=0.88$, so $k=\ln 0.88\approx -0.1278$ per year (1 mark).
2. Model: $V=18000e^{-0.1278t}$ (1 mark).
3. Solve $18000e^{-0.1278t}=9000$: $-0.1278t=\ln 0.5$, so $t=\frac{\ln 2}{0.1278}\approx 5.4$ years (1 mark).

### Example 4: critique of a model (2 marks)

A model predicts the world population in the year 2200 using $P=7e^{0.011t}$ (billions, $t$ years after 2020).

Give two reasons why this long-term prediction may be unreliable.

1. The model assumes unlimited growth, but resources, space and disease will limit population (1 mark).
2. The prediction is far outside the range of the data, and $k$ may change over time or as conditions change (1 mark).

## Exam technique and mark-scheme wording

- Write the model, then substitute with units, then solve; show the logarithm step, not just the final answer.
- Commands such as "find the initial value" mean evaluate at $t=0$; "find when" means solve for $t$ using $\ln$.
- Give $k$ with its unit (for example years$^{-1}$, hours$^{-1}$) and use the same time unit as $t$.
- Give answers to 3 significant figures unless told otherwise; keep exact values (such as $\ln 2$) until the end.
- "Interpret" and "in context" answers need words, not just a number: say what $N_0$, $k$ or $t$ means for that population or sample.
- "Critique" or "limitations" answers earn marks for a specific assumption and a reason it fails, or a suggested refinement; do not accept "the model might be wrong" alone.
- Rounding: an answer for $t$ must be rounded sensibly for a time. A prediction outside the model's valid range should be flagged.

## Common examiner mistakes

1. Writing $k=a$: correct is $a=e^k$, so $k=\ln a$.
2. Using a positive $k$ for decay: correct is $k<0$ when the quantity shrinks.
3. Leaving out the unit of $k$: correct is per unit time, e.g. $0.05$ years$^{-1}$.
4. Treating a doubling time as dependent on $N_0$: correct is $\frac{\ln 2}{k}$, independent of $N_0$.
5. Rounding too early inside the log: correct is to keep full accuracy and round at the end.
6. Quoting $k=0.05$ as "5% per year" as if exact: it is only an approximation; the exact factor is $e^{0.05}\approx 1.051$.
7. Using log laws that do not hold, such as $\ln(a+b)=\ln a+\ln b$: correct is $\ln(ab)=\ln a+\ln b$.
8. Giving a long-term prediction without commenting on the valid range: correct is to state the limitation and interpret within context.

## Self-check quiz

1. State the initial value of $N=50e^{-0.2t}$.
2. For $N=50e^{-0.2t}$, state the rate constant with units if $t$ is in hours, and say whether it is growth or decay.
3. Find the half-life of the model in question 2.
4. Write $N=N_0e^{kt}$ with $k=0.3$ in the form $N=N_0a^t$, correct to 3 significant figures.
5. A quantity grows by 6% per year. Find $k$ in the model $N=N_0e^{kt}$.
6. For $N=120e^{0.04t}$, find $t$ when $N=300$.
7. Give one reason why an exponential growth model may fail in the long term for a population.
8. The value of a machine is modelled by $V=24000e^{-0.1t}$. Find the time for its value to fall to £12 000.

```youtube
id: Vkf_7eEV6II
title: Modelling exponential growth and decay | Introduction | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $N_0=50$ (1 mark).
2. $k=-0.2$ hours$^{-1}$; $k<0$ so it is decay (1 mark).
3. $T_{1/2}=\frac{\ln 2}{0.2}\approx 3.47$ hours (1 mark).
4. $a=e^{0.3}\approx 1.35$, so $N=N_0(1.35)^t$ (1 mark).
5. $a=1.06$, $k=\ln 1.06\approx 0.0583$ per year (1 mark).
6. $e^{0.04t}=300/120=2.5$, $0.04t=\ln 2.5=0.9163$, $t\approx 22.9$ (1 mark).
7. Resources such as food, space and disease limit growth; the prediction is far outside the data range (1 mark).
8. $e^{-0.1t}=0.5$, $t=\frac{\ln 2}{0.1}\approx 6.93$ years (1 mark).
