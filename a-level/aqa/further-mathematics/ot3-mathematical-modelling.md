**Specification:** AQA A-Level Further Mathematics 7367 — Overarching themes, OT3.

## What you need to know

**Analogy:** a tube map is a model of the underground. It keeps what you need (stations, lines, changes) and throws away distance, bends and streets. It is excellent for planning a route and useless for measuring how far you walked. A mathematical model works the same way: we choose what to keep and what to ignore, and the model is only as good as those choices.

Overarching theme **OT3** is about **mathematical modelling**: turning a real situation into mathematics, using the model, judging it, and improving it. It runs through mechanics, statistics and pure topics in Papers 1, 2 and 3.

### 1. What a model is

A **model** is a simplified mathematical description of a real situation. To build one:

1. **Translate**: decide which real features matter. Choose variables and give them symbol names and units.
2. **Assume**: state the simplifying assumptions (e.g. "the object is a particle", "air resistance is ignored", "each trial is independent").
3. **Formulate**: write the equations that follow from those assumptions (using mechanics laws, probability distributions, differential equations).
4. **Solve**: do the mathematics exactly, or use a numerical method if needed.
5. **Interpret**: translate the output back into the real world, with units and a sentence.
6. **Evaluate and refine**: compare with experience or data; state where the model is reliable; change an assumption to improve it.

### 2. Translating a situation

- Name the variables with clear units: $t$ s, $x$ m, $v$ m/s, $m$ kg, $T$ °C.
- Draw a diagram: forces with arrows, a tree diagram, a graph of a curve.
- Choose the known equations from the formulae booklet: $s=ut+\frac12at^2$, $v^2=u^2+2as$, $F=ma$, $P(A\cap B)=P(A)P(B)$ for independent events, the binomial and Poisson formulae, $N=N_0e^{kt}$.
- Before calculating, ask: what would a **reasonable** answer look like? Then you can spot a silly error.

### 3. Common modelling assumptions and their effects

| Model | Assumption | Effect of the assumption |
| --- | --- | --- |
| Projectile / bouncing ball | ignore air resistance; $g$ constant; particle with no spin | predicts too high a speed/height/distance than real life; valid for short, fast motion or a dense object |
| Connected particles | light inextensible string, smooth pulley, particle masses | ignores string mass, stretch, pulley friction; errors small if string is light and pulley smooth |
| Rods and beams | uniform rod, rigid, light string | weight acts at the middle; real rods are not perfectly uniform |
| Exponential growth/decay | rate of change proportional to the amount; constant rate | can fail for long times when resources run out or temperature changes |
| Binomial model | fixed number $n$ of independent trials, constant $p$, two outcomes | fails if trials influence each other or $p$ changes |
| Poisson model | events occur singly, at random, at a constant average rate, independently | fails for clustered events or when the rate changes with time |
| Numerical methods | smooth continuous function; steps small enough | errors grow with step size or rounding; state the accuracy |

### 4. Interpreting and evaluating a model

Answer these questions in words:

1. **What does the number mean in context?** e.g. "the ball reaches 1.8 m, about one third of the drop height".
2. **Is it reasonable?** Compare with common sense or the data given.
3. **What direction is the error?** If a quantity was ignored (air resistance), the model usually overestimates the real quantity.
4. **Where is the model reliable?** A model fitted to data over a range is reliable for **interpolation** inside that range; **extrapolation** outside it is risky.
5. **What refinement would help?** Add the missing effect (e.g. air resistance, a time-dependent rate) or limit the claim to the range where the model fits.

### 5. Refining a model

A refinement changes one assumption and keeps the rest. Common refinements are:

- **Add the ignored effect**: include air resistance (proportional to speed or speed squared), string mass, friction at a pulley, or a non-uniform density.
- **Let a constant vary**: allow the growth rate $k$ to change with time, or the probability $p$ to differ between individuals.
- **Shorten the claim**: say the model is valid only for $0\le t\le t_0$, or only for small angles, instead of claiming it holds always.
- **Use more data**: measure more points and refit the constants, then check whether the fit stays good inside the data range.

After each refinement, say what changed and how the answer moves (for example, adding air resistance lowers the predicted rebound height).

## Key terms

| Term | Meaning |
| --- | --- |
| Model | a simplified mathematical description of a real situation |
| Assumption | a simplifying statement about what is ignored or idealised |
| Variable | a quantity that can change, with a symbol and units |
| Formulate | write the equations of the model |
| Interpret | explain the mathematical answer in the real-world context |
| Evaluate | judge whether the model is fit for purpose |
| Refine | improve the model by changing an assumption or adding a term |
| Interpolation | using a model inside the range of the data |
| Extrapolation | using a model outside the range of the data (less reliable) |
| Domain of validity | the range of inputs over which the model is trustworthy |
| Particle | an object treated as a point of zero size (no rotation) |
| Smooth | no friction at a contact |
| Light | of negligible mass (e.g. a light string) |
| Independent trials | one trial does not change the probability in another |

## Worked examples

### Example 1 (mechanics model: bouncing ball)

A ball is dropped from rest at height $h=5.0$ m above a hard floor, with coefficient of restitution $e=0.6$. Model the ball as a particle moving under gravity $g=9.8$ m/s² with no air resistance.
(a) Find the time to the first impact and the speed just before and just after the impact.
(b) Find the maximum height after the first bounce.
(c) Evaluate the model and suggest a refinement.

**Solution.**
1. **Assumptions**: particle, $g=9.8$ m/s² downwards, no air resistance, floor hard and horizontal, rebound speed $=e\times$ approach speed (M1).
2. With $u=0$, $s=5.0$, $a=9.8$: $s=\frac12gt^2\Rightarrow t=\sqrt{\dfrac{2h}{g}}=\sqrt{\dfrac{2\times5.0}{9.8}}=\sqrt{1.0204}=1.0102\approx1.01$ s (M1, A1).
3. Speed just before impact: $v=\sqrt{2gh}=\sqrt{2\times9.8\times5.0}=\sqrt{98}=9.8995\approx9.90$ m/s (M1, A1).
4. Rebound speed: $v_2=ev=0.6\times9.8995=5.9397\approx5.94$ m/s upwards (M1, A1).
5. Maximum height after the bounce: $0^2=v_2^2-2gh_2\Rightarrow h_2=\dfrac{v_2^2}{2g}=\dfrac{35.280}{19.6}=1.80$ m (or directly $e^2h=0.36\times5.0$) (M1, A1).
6. **Interpret**: the ball reaches 1.8 m, 36 % of the drop height, and would bounce for ever in this model.
7. **Evaluate**: air resistance and energy lost in deforming the ball and floor are ignored, so the real rebound height would be lower than 1.80 m and the ball would stop. **Refinement**: include an air-resistance term or use a restitution value that depends on speed.

### Example 2 (exponential decay model: half-life)

A drug in the bloodstream has amount $m=50e^{-0.2t}$ mg after $t$ hours.
(a) Find the half-life of the drug.
(b) A second dose is given when the amount falls below 5 mg. Find the time when this happens, to 3 s.f.
(c) Evaluate the model.

**Solution.**
1. Half-life: set $m=25$ mg (M1): $50e^{-0.2t}=25\Rightarrow e^{-0.2t}=0.5$ (A1).
2. Take logs: $-0.2t=\ln0.5=-0.693147$ (M1), so $t=\dfrac{0.693147}{0.2}=3.4657\approx3.47$ hours (A1).
3. For $m=5$: $e^{-0.2t}=0.1$, so $-0.2t=\ln0.1=-2.302585$ (M1) and $t=\dfrac{2.302585}{0.2}=11.5129\approx11.5$ hours (A1).
4. **Interpret**: the amount halves every 3.47 hours; it falls to 5 mg after about 11.5 hours.
5. **Evaluate**: the model assumes the body removes the drug at a rate proportional to the amount present and that the rate constant $0.2$ h⁻¹ stays the same. In practice the rate may change with dose, kidney function or other drugs. Also, 11.5 hours is an **extrapolation** from the half-life found at 3.47 hours, so it is less certain. **Refinement**: measure concentrations at late times and refit, or use a two-compartment model.

### Example 3 (statistical model: binomial)

A model says that each of 20 seeds germinates independently with probability $p=0.8$, so the number germinating is $X\sim B(20,0.8)$. Find the probability that all 20 germinate, and evaluate the model.

**Solution.**
1. For the binomial model, $P(X=r)=\binom{n}{r}p^r(1-p)^{n-r}$ (M1).
2. $P(X=20)=\binom{20}{20}(0.8)^{20}(0.2)^0=(0.8)^{20}$ (M1).
3. $0.8^{20}=0.011529\approx0.0115$ (1.15 %) (A1).
4. **Interpret**: under the model there is about a 1.15 % chance that all 20 seeds germinate.
5. **Evaluate**: the model assumes each seed germinates independently and that every seed has the same probability 0.8. Seeds from the same packet share soil, water and age, so germination may be correlated and the true chance of all 20 germinating may be higher than 0.0115. **Refinement**: germinate seeds separately (to keep trials independent) or allow the probability $p$ to vary between seeds.

## Exam technique and mark-scheme wording

- **Command words**: "Model" asks for assumptions and equations; "Interpret" asks for a sentence in context with units; "Evaluate" asks for strengths, limitations and the direction of error; "Critique" asks for the reason the model fails; "Refine" asks for a specific improvement.
- AO3 marks reward three things: a stated **assumption**, its **effect** ("so the model overestimates the height"), and a **refinement** ("include air resistance").
- Write assumptions at the start of your solution: "Assume the ball is a particle and air resistance is negligible."
- State the domain of the model when asked: "valid for $0\le t\le$ …" or "for small values of $t$".
- Use units throughout and give the final answer rounded sensibly, e.g. "1.80 m (3 s.f.)".
- If the model is fitted to data, check that your answer lies inside the range of the data before claiming it is reliable.

## Common examiner mistakes

1. Not stating assumptions before calculating. Marks for modelling come from the stated assumptions.
2. Saying "the model is wrong" with no reason. Give the assumption and its effect.
3. Claiming the model is valid for ever, e.g. exponential growth to infinity. State the range of validity.
4. Forgetting units or mixing units (minutes and hours in the same calculation).
5. Using a rounded intermediate value and losing accuracy in the final answer.
6. Not answering in context: writing "$t=11.5$" instead of "the amount falls to 5 mg after about 11.5 hours".
7. Saying a refinement would make the model "more accurate" without naming it. Name the change: add air resistance, allow $p$ to vary, include the room temperature.
8. Assuming an answer from a model is exact. A model answer is an estimate under stated assumptions.

## Self-check quiz

1. State the six steps of the modelling cycle.
2. A ball is dropped from 2.0 m with $e=0.5$ and $g=9.8$ m/s². Find the time to the first impact and the speed just before impact (3 s.f.).
3. A population model is $P=1200e^{0.02t}$, where $t$ is years after 2020. Find the population in 2027 and the time for the population to double.
4. Give one assumption of the Poisson model and one way it can fail in practice.
5. A model gives the number of bees in a colony as $N=5000e^{-0.3t}$ after $t$ days. Find when $N=500$, to 3 s.f.
6. "The model is reliable for prediction." Give one condition needed before you accept this claim.
7. Suggest one refinement for a projectile model that ignores air resistance, and state what effect the ignored effect had on the predicted range.

## Self-check answers

1. Translate, assume, formulate, solve, interpret, evaluate and refine (1 mark each for the first five; 1 mark for evaluate/refine).
2. $t=\sqrt{\dfrac{2\times2.0}{9.8}}=\sqrt{0.40816}=0.639$ s (M1, A1). $v=\sqrt{2gh}=\sqrt{2\times9.8\times2.0}=\sqrt{39.2}=6.26$ m/s (M1, A1).
3. In 2027, $t=7$: $P=1200e^{0.14}$ (M1) $=1200\times1.15027=1380.3\approx1380$ (A1). Doubling: $e^{0.02t}=2\Rightarrow 0.02t=\ln2=0.69315$ (M1) $\Rightarrow t=34.657\approx34.7$ years (A1).
4. Assumption: events occur singly, at random, at a constant average rate and independently of one another (1 mark). Failure: events occur in clusters or the rate changes with time (or two events at the same instant) (1 mark).
5. $5000e^{-0.3t}=500\Rightarrow e^{-0.3t}=0.1$ (M1) $\Rightarrow -0.3t=\ln0.1=-2.30259$ (M1) $\Rightarrow t=7.6753\approx7.68$ days (A1).
6. The prediction must lie inside the range of the data used to fit the model (interpolation) and the relevant assumptions must still hold (1 mark). Outside that range the model is extrapolating.
7. Refinement: include an air-resistance term proportional to speed (or speed squared) (1 mark). Ignoring air resistance makes the model overestimate the range, so the refinement reduces the predicted range (1 mark).
