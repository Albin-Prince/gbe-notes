**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, F7.

## What you need to know

**Analogy:** exponential growth is like a snowball rolling downhill: the bigger it is, the more snow it picks up each second, so it grows faster and faster. Decay is the reverse: the more there is, the more is lost.

**1. The model.** When a quantity changes at a rate proportional to its current size, it is modelled by an exponential function:

$$N=N_0e^{kt}.$$

Here $N$ is the amount at time $t$, $N_0$ is the initial amount (the value at $t=0$), and $k$ is the rate constant. If $k>0$ the quantity grows; if $k<0$ it decays. Some models use $N=N_0a^t$ instead; the two forms are the same because $a=e^k$, so $k=\ln a$.

**2. Where it comes from.** Saying "the rate of change is proportional to the amount" means $\frac{dN}{dt}=kN$. The solution with $N=N_0$ at $t=0$ is $N=N_0e^{kt}$. This links the model to differential equations (section H7).

**3. Doubling time and half-life.** The doubling time $T$ is the time for the amount to double: $N_0e^{kT}=2N_0$, so $e^{kT}=2$ and

$$T=\frac{\ln2}{k}\quad(k>0).$$

The half-life $T_{1/2}$ is the time for the amount to halve: $e^{kT}=\frac12$, so

$$T_{1/2}=\frac{\ln2}{-k}=\frac{\ln2}{\lvert k\rvert}\quad(k<0).$$

**4. Method: finding $k$ from two values.**

1. Write the model $N=N_0e^{kt}$ (or $N_0a^t$).
2. Substitute the two known pairs $(t,N)$: at $t=0$ this gives $N_0$ directly.
3. Divide the two equations to cancel $N_0$.
4. Take $\ln$ of both sides and solve for $k$.
5. State $k$ with units, for example "per hour" or "per year".

**5. Method: finding a time.**

1. Substitute the target value into the model.
2. Divide by $N_0$.
3. Take $\ln$ of both sides.
4. Solve for $t$ and give the answer with units and sensible accuracy.
5. Check that the answer is reasonable in the context.

**6. Common contexts.** Continuous compound interest (money grows by a fixed multiple per year), radioactive decay (mass halves after a fixed half-life), drug concentration in the blood (falls by a fixed fraction per hour), population growth (grows by a fixed percentage per year, for a limited time), cooling (temperature difference from the room decays exponentially).

**7. Interpreting the parameters.** $N_0$ is the starting value with the same units as $N$. The sign of $k$ tells you growth ($k>0$) or decay ($k<0$). A yearly multiplier $a$ corresponds to $k=\ln a$: a $10\%$ annual increase gives $a=1.1$ and $k=\ln1.1\approx0.0953$ per year.

**8. Limitations and refinements.** A model is only valid over a sensible range. Populations cannot grow without limit (food, space and disease limit growth); radioactive decay is accurate but measurements have error; drug concentration may need a more complicated model. State the assumptions, and say how the model could be refined.

## Key terms

| Term | Meaning |
| --- | --- |
| Exponential model | $N=N_0e^{kt}$, where the rate of change is proportional to $N$ |
| Initial value | $N_0$, the amount at $t=0$ |
| Rate constant | $k$, the constant of proportionality in the exponent; positive for growth, negative for decay |
| Growth | $k>0$; the quantity increases |
| Decay | $k<0$; the quantity decreases |
| Doubling time | The time taken for a growing quantity to double, $T=\frac{\ln2}{k}$ |
| Half-life | The time taken for a decaying quantity to halve, $T_{1/2}=\frac{\ln2}{-k}$ |
| Multiplier form | $N=N_0a^t$, with $a=e^k$ the factor per unit time |
| Extrapolation | Using the model beyond the data range; less reliable |
| Limitation | A reason the model may fail in reality, such as limited resources |

## Worked examples

### Example 1: growth model (4 marks)

A bacteria population is modelled by $N=200e^{0.15t}$, where $t$ is in hours. Find (a) the initial population, (b) the population after 10 hours to 3 significant figures.

(a) At $t=0$, $N=200e^0=200$ bacteria (A1). (b) Substitute $t=10$: $N=200e^{1.5}$ (M1 A1) $=200\times4.4817=896$ bacteria to 3 s.f. (A1).

### Example 2: radioactive decay (5 marks)

A radioactive sample has mass $80$ mg at $t=0$ and $30$ mg after $12$ years. The mass is modelled by $N=N_0e^{kt}$. Find $k$ and the half-life to 3 significant figures.

$N_0=80$ (A1). $30=80e^{12k}$, so $e^{12k}=\frac{30}{80}=0.375$ (M1). $12k=\ln0.375=-0.9808$, so $k=-0.0817$ per year to 3 s.f. (A1 A1). Half-life $=\frac{\ln2}{0.0817}=8.48$ years to 3 s.f. (M1). Check: $80\times e^{-0.0817\times8.48}=80\times0.5=40$ mg.

### Example 3: depreciation (5 marks)

A car costs £18 000 and loses $14\%$ of its value each year. The value is modelled by $V=18000e^{kt}$. Find $k$, and find when the value first falls below £5000.

The yearly multiplier is $0.86$, so $e^k=0.86$ and $k=\ln0.86=-0.1508$ per year (M1 A1). Set $V=5000$: $5000=18000e^{-0.1508t}$, so $e^{-0.1508t}=\frac{5}{18}=0.2778$ (M1). Then $-0.1508t=\ln0.2778=-1.281$, so $t=8.49$ years (A1). The value first falls below £5000 after about $8.5$ years (A1).

### Example 4: doubling time (4 marks)

A population grows from $1000$ to $2000$ in 6 hours. Assuming exponential growth $N=N_0e^{kt}$, find the time for the population to reach $10\,000$ to 3 significant figures.

$2000=1000e^{6k}$, so $e^{6k}=2$ and $k=\frac{\ln2}{6}=0.1155$ per hour (M1 A1). Then $10\,000=1000e^{0.1155t}$, so $e^{0.1155t}=10$ (M1). $t=\frac{\ln10}{0.1155}=19.9$ hours to 3 s.f. (A1).

## Exam technique and mark-scheme wording

- Write the model and the values you substitute on separate lines. The first method mark is usually for $N_0e^{kt}=$ a value.
- Take logs only after isolating the exponential: $e^{kt}=\frac{N}{N_0}$, then $kt=\ln\frac{N}{N_0}$. Show the $\ln$ step.
- Give units with $k$ ("per hour", "per year") and with the time. A bare number for $k$ loses the interpretation mark in context questions.
- "Comment on the model" or "give a limitation" marks need a specific reason: for example "the population cannot grow without limit because food and space are finite".
- When a question says "first falls below", the answer is the time you found, possibly rounded up to the next whole unit if time is discrete (for example a whole number of years).
- AO3 marks come from interpreting $N_0$ and $k$ in context and from criticising the model or suggesting a refinement.

## Common examiner mistakes

1. Writing the decay constant as positive when the context is decay. Correct: for decay $k<0$; the half-life uses $-k$.
2. Using $k=-0.14$ when the value falls by $14\%$ a year. Correct: the multiplier is $0.86$, so $k=\ln0.86=-0.1508$.
3. Forgetting to divide by $N_0$ before taking logs: writing $\ln N=\ln N_0+kt$ and then dropping $\ln N_0$. Correct: isolate $e^{kt}$ first, then take $\ln$.
4. Mixing the multiplier $a$ and the rate $k$: saying $k=1.1$ for a $10\%$ increase. Correct: $a=1.1$ and $k=\ln1.1=0.0953$.
5. Giving the doubling time as $\frac{\ln2}{-k}$ or $\frac{\ln2}{\lvert k\rvert}$ for a growth model. Correct: for growth $T=\frac{\ln2}{k}$ with $k>0$.
6. Rounding $k$ to 2 significant figures too early and then finding the time from it, which changes the final answer. Correct: keep at least 4 significant figures in $k$ and round only the final answer.
7. Using the model far outside the data range and presenting the result as exact. Correct: note that the prediction is an extrapolation and may be unreliable.
8. Missing units or saying $N$ is negative. Correct: $N_0e^{kt}$ is always positive; give units such as mg, £ or bacteria.

## Self-check quiz

1. For $N=50e^{0.2t}$, state the initial value and whether the quantity is growing or decaying.
2. For $N=50e^{0.2t}$, find $N$ when $t=5$ to 3 significant figures.
3. A quantity decays by $20\%$ each year. Write the yearly multiplier and find $k$ in $N=N_0e^{kt}$ to 3 significant figures.
4. A substance has $k=-0.05$ per year. Find its half-life to 3 significant figures.
5. A population has $k=0.04$ per hour. Find its doubling time to 3 significant figures.
6. A $200$ g sample decays to $150$ g in 8 years. Find $k$ to 3 significant figures.
7. For the sample in question 6, find when the mass reaches $100$ g to 3 significant figures.
8. State one limitation of an exponential model for population growth.

```youtube
id: CRKlXB5g1gE
title: Exponential Growth and Decay
channel: Maths Genie
```

```youtube
id: Vkf_7eEV6II
title: Modelling exponential growth and decay | Introduction | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. Initial value $50$; $k=0.2>0$, so it is growing (2 marks).
2. $N=50e^{1}=50\times2.718=136$ to 3 s.f. (M1 A1, 2 marks).
3. Multiplier $0.8$ (1 mark); $e^k=0.8$, so $k=\ln0.8=-0.223$ per year (M1 A1, 2 marks).
4. $T_{1/2}=\frac{\ln2}{0.05}=13.9$ years to 3 s.f. (M1 A1, 2 marks).
5. $T=\frac{\ln2}{0.04}=17.3$ hours to 3 s.f. (M1 A1, 2 marks).
6. $150=200e^{8k}$, so $e^{8k}=0.75$ and $k=\frac{\ln0.75}{8}=-0.0360$ per year to 3 s.f. (M1 A1, 2 marks).
7. $100=200e^{-0.0360t}$, so $e^{-0.0360t}=0.5$ and $t=\frac{\ln0.5}{-0.0360}=19.3$ years to 3 s.f. (M1 A1, 2 marks).
8. Any one: resources such as food and space are finite, so growth cannot continue at the same rate indefinitely; the model is only valid over the observed range; other factors such as disease or predation are ignored (1 mark).
