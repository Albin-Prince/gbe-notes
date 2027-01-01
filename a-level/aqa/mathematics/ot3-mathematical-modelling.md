**Specification:** AQA A-Level Mathematics 7357 — Overarching themes, OT3.

## What you need to know

OT3 is the "mathematical modelling" theme. A **model** takes a real situation and turns it into mathematics by making simplifying **assumptions**. You then use the model to get an answer, interpret that answer in the real situation, and judge whether the model is good enough. The theme is linked to functions in modelling, quantities and units, rates of change and building differential equations, trigonometric modelling, log graphs and exponential models, exponential functions and $e$, solving differential equations, straight lines, connected particles and pulleys, conditional probability, and the binomial distribution.

**Analogy:** a model is a map. A road map leaves out houses and trees so that the streets are easy to read. The map is useful, but it would be a poor guide to a garden. So you say what the map leaves out and check whether that matters for the job.

### 1. From reality to mathematics

1. Identify the real quantities you care about and choose letters for them.
2. State the assumptions that simplify the situation, for example: a car is a particle, air resistance is ignored, a population grows at a constant percentage rate, every trial is independent.
3. Write a mathematical equation, inequality, graph or differential equation that captures the main relationship.
4. Check the units of every term; a correct model has the same units on both sides.

### 2. Using the model

Substitute the given values, solve, and give the result in the context of the question with units. Round to a sensible accuracy: no more digits than the data justify. For example, a model for a population is usually quoted to the nearest whole number of people.

### 3. Interpreting the output

Ask: is the size of the answer reasonable? Is the sign right? Does the answer lie inside the range where the model is valid? A model fitted to data for $0\le t\le20$ should not be trusted to predict $t=200$.

### 4. Refining and evaluating a model

After using the model, compare its outputs with reality. A model can be **refined** (improved) by including a factor it left out, for example air resistance, measurement error, or a rate that changes with time. Questions often ask you to:

- state an assumption and its effect on the answer ("ignoring air resistance gives a speed that is too high");
- give a limitation of the model;
- suggest an improvement.

A good answer names a specific real-world factor and says which way it would push the answer.

### 5. Standard modelling assumptions

- **Mechanics:** a particle has no size or shape, a string is light (no mass) and inextensible (fixed length), a pulley is smooth and light, a surface is smooth (no friction) or rough (friction acts), air resistance is ignored unless stated.
- **Statistics:** a binomial model needs a fixed number of independent trials, each with two outcomes and the same probability $p$; a normal model needs a continuous, roughly symmetric distribution.
- **Exponential models:** a quantity grows or decays at a rate proportional to its current size, giving $y=A\mathrm{e}^{kt}$ or $y=Ab^t$.

## Key terms

| Term | Meaning |
| --- | --- |
| Model | A simplified mathematical description of a real situation |
| Assumption | Something taken as true to simplify the situation |
| Variable | A letter representing a real quantity that can change |
| Interpretation | Explaining what a mathematical result means in the real situation |
| Refinement | Improving a model by including a factor it left out |
| Limitation | A way in which the model does not match reality |
| Particle | A model object with mass but no size or shape |
| Light string | A string with no mass |
| Inextensible | A string whose length cannot change |
| Smooth surface | A surface with no friction |
| Proportional | Changing at the same percentage rate as another quantity |
| Exponential model | A model of the form $y=A\mathrm{e}^{kt}$ or $y=Ab^t$ |
| Domain of validity | The range of inputs over which the model is trusted |
| Extrapolation | Using a model outside the range of the data it came from |

## Worked examples

### Example 1: constructing and using an exponential model (4 marks)

A population of 200 bacteria grows by 8% each hour. Model the population after $t$ hours and find the time for the population to reach 500.

**Solution:** The model is $P=200\times1.08^t$ (1 mark). Set $P=500$: $1.08^t=2.5$ (1 mark). Taking logs, $t=\frac{\ln 2.5}{\ln 1.08}=11.9059$ (1 mark). The population reaches 500 after about 11.9 hours (1 mark).

### Example 2: using a cooling model and evaluating it (5 marks)

A cup of coffee cools so that its temperature is $T=20+60\mathrm{e}^{-0.05t}$ °C, where $t$ is the time in minutes after it is made. Find when the temperature is 40 °C and give one assumption and one limitation of the model.

**Solution:** $20+60\mathrm{e}^{-0.05t}=40$, so $60\mathrm{e}^{-0.05t}=20$ and $\mathrm{e}^{-0.05t}=\frac13$ (1 mark). Taking logs, $-0.05t=\ln\frac13=-\ln3$, so $t=\frac{\ln3}{0.05}=21.97$ minutes (2 marks). The temperature is 40 °C after about 22.0 minutes (1 mark). Assumption: the room temperature stays at 20 °C; limitation: in reality the room may warm or cool, or the coffee may be stirred, so the cooling rate may not be constant (1 mark).

### Example 3: interpreting and refining (4 marks)

A model for a car's stopping distance in metres is $d=0.3v+0.05v^2$, where $v$ is the speed in m s$^{-1}$. Find $d$ for $v=20$ and comment on the model for large $v$.

**Solution:** $d=0.3(20)+0.05(20^2)=6+20=26$ m (1 mark). For large $v$ the $0.05v^2$ term dominates, so the stopping distance grows very quickly (1 mark). This is reasonable because the kinetic energy depends on $v^2$ (1 mark). Limitation: the model assumes a constant reaction time and constant braking force on a dry road; on a wet road the stopping distance would be larger, so the model underestimates it (1 mark).

## Exam technique and mark-scheme wording

- **State assumptions explicitly.** "Assume the population grows at the same rate and there are no limiting factors such as food or space" earns marks that a bare formula does not.
- **Interpret in context.** Finish with a sentence giving the answer in the words and units of the problem: "the population reaches 500 after about 11.9 hours", not just "$t=11.9$".
- **Say which way a limitation pushes the answer.** "Air resistance is ignored, so the model gives a speed that is too high" is worth more than "air resistance is ignored".
- **Model adequacy questions** want a real-world reason linked to the answer. "The model predicts 900 people, but the whole village has 400, so the model is not suitable" is a strong AO3 answer.
- **Check units and order of magnitude.** A stopping distance of 2600 m for a car at 20 m s$^{-1}$ would show a mistake.

## Common examiner mistakes

1. Giving the equation of a model without stating its assumptions.
2. Giving a mathematical answer with no interpretation in context or no units.
3. Treating a model as exact when the question asks you to evaluate it.
4. Naming a limitation without saying how it affects the answer.
5. Using a model far outside the range of the data it was built from and quoting the answer as reliable.
6. Forgetting to round to a sensible whole number for a count of people or objects.
7. Ignoring modelling assumptions in mechanics and statistics (for example, treating a rough surface as smooth).

## Self-check quiz

1. What is a mathematical model, and why does it need assumptions?
2. The number of fish in a lake is modelled by $P=800\mathrm{e}^{0.05t}$, where $t$ is in years. Find the initial population and the population after 10 years (to the nearest whole fish).
3. A town's population grows by 3% per year from 12 000. Write a model for the population after $t$ years.
4. Give two standard mechanics assumptions.
5. What two conditions make a binomial model suitable?
6. A model ignores air resistance. Does it give a speed that is too high or too low? Explain.
7. Why should you not use an exponential growth model to predict a population 200 years ahead?
8. What makes a good "evaluate the model" answer?

## Self-check answers

1. A model is a simplified mathematical description of a real situation. Assumptions are needed to turn a complicated real situation into equations that can be solved.
2. $P=800$ at $t=0$. At $t=10$, $P=800\mathrm{e}^{0.5}=800\times1.64872=1319$ fish (to the nearest whole fish).
3. $P=12\,000\times1.03^t$.
4. Any two: the object is a particle (no size or shape); a string is light and inextensible; a surface is smooth; a pulley is smooth and light; air resistance is ignored.
5. A fixed number of trials, each with two outcomes, independent trials, and a constant probability $p$ of success on each trial.
6. Too high: ignoring air resistance removes a force that opposes the motion, so the model speed is larger than the real speed.
7. Because resources such as food, space and disease will limit growth, and the model's assumptions (constant percentage growth) are unlikely to hold for 200 years; it is extrapolation outside the range of the data.
8. A good answer names a specific real-world factor, says whether the model underestimates or overestimates, and suggests a refinement (or uses a numerical check against the context).
