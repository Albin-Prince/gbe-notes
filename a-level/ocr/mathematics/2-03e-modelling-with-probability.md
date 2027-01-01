**Specification:** OCR A Level Mathematics A H240 — 2.03e Modelling with probability (Probability).

## What you need to know

**Analogy:** a probability model is a weather map, not the land itself. The map leaves out mountains and roads so that it is easy to read. A model is useful when the parts left out do not change the answer much, and dangerous when they do.

### What a probability model is

A **probability model** is a simple mathematical picture of a real uncertain situation. To build one you list the possible outcomes and give each a probability. The model rests on assumptions, for example:

- all outcomes are **equally likely** (a fair coin, a fair die, a fair spinner);
- the probability of each outcome is **constant** over time and from one trial to the next;
- successive events are **independent**;
- a sample is **with replacement**, or the population is so large that removing one item changes the probability very little;
- the list of outcomes is **complete** (no other result is possible).

The **modelling cycle** for probability has five steps:

1. **Real situation:** describe what happens in words.
2. **Assumptions:** choose the simplifications that make a calculation possible.
3. **Model:** assign probabilities or choose a standard model (equally likely outcomes, binomial, normal, and so on).
4. **Calculation and prediction:** work out a probability, an expected number or a decision.
5. **Check and refine:** compare the prediction with real data. If it is poor, state which assumption failed and improve the model.

### Criticising a model (AO3)

A good criticism always has three parts:

1. **Name the assumption:** "the model assumes each shot is independent".
2. **Say why it fails:** "players become better with practice and tiredness changes with the score".
3. **Say the effect on the answer:** "the probability of a long run of successes is likely to be overestimated", or "the true probability will be smaller/larger than the model gives".

Marks are usually given for the assumption and for the effect, not for the word "wrong".

### Common assumptions and when they fail

| Assumption | Why it can fail | Usual effect |
|---|---|---|
| Equally likely outcomes | Biased coin, worn die, spinner not balanced | Probabilities in the model differ from real ones |
| Independence | Shared causes (traffic, weather, illness), sampling without replacement, learning | More extreme runs (all successes or all failures) than the model predicts |
| Constant probability | Time of day, skill, changing conditions | Early and late trials have different probabilities |
| With replacement | The population is small or the sample is a large fraction of it | Without-replacement probabilities differ; the effect is small when the population is large |
| No other outcomes | Model misses "draw", "cancel", "no answer" | Probabilities do not add to $1$ in reality |

### Independence in real life

Independence is the assumption that fails most often. Two events are **positively related** (they tend to happen together) when they share a cause, such as two buses on the same route both stuck in the same traffic jam. Then

$$P(\text{both on time})>P(\text{on time})P(\text{on time})$$

Negative relatedness happens too: two people on a two-seat bench cannot both sit in the same seat, or a team that used up all its substitutes cannot make more.

### Does the answer fit the setting?

- A probability computed from a model is a **long-run** statement: "if this were repeated many times, about this fraction of trials would result in ...". It is not exact for one next trial.
- An **expected number** is an average over many trials, not a promise for the next one. Give expected values in context, for example "0.4 bulbs, so a whole number is not what we predict; we predict about 4 in every 10 bulbs".
- If the model gives a surprising probability (such as a chance smaller than 0.001 on a reasonable event), suspect the assumption of independence before trusting the number.

### Improving a model

- Replace equal probabilities by measured relative frequencies from a large sample.
- Use sampling **without replacement** for successive draws from a small group.
- Treat a group of linked events as one unit ("the buses are in the same traffic condition").
- Include all outcomes, including "other", with a probability.
- Use a different standard model (binomial, normal) if the structure fits better.

## Key terms

| Term | Meaning |
|---|---|
| Probability model | A simple mathematical picture of a real uncertain situation |
| Assumption | A simplification taken as true in the model, such as independence |
| Equally likely outcomes | Each listed outcome has the same probability |
| Independence | The chance of one event does not change after the other |
| With replacement | Each item is returned before the next trial, keeping probabilities constant |
| Without replacement | Items are not returned, so the probabilities change |
| Modelling cycle | Real situation $\to$ assumptions $\to$ model $\to$ calculation $\to$ check and refine |
| Long-run proportion | The fraction of outcomes over very many trials, which a probability describes |
| Expected number | Average over many trials: $np$ for $n$ trials with probability $p$ |
| Shared cause | A common factor that makes events related and breaks independence |
| Overestimate / underestimate | The model's probability is too large / too small compared with reality |
| Refinement | A change to the model that makes it closer to reality |

## Worked examples

### Example 1 (shared cause and overestimation)

Two buses on the same route are each on time with probability $0.8$. A model assumes they are independent. Find the model's probability that both are on time, and criticise the model.

1. Model: $P(\text{both on time})=0.8\times 0.8=0.64$ (M1, A1).
2. Assumption: independence of the two buses (B1).
3. Why it fails: both buses travel the same roads, so bad traffic delays both at once. They are positively related, not independent (B1).
4. Effect: on a good day both are on time, on a bad day both are late, so the chance that both are on time is higher than $0.64$ (close to $0.8$). The independent model **underestimates** this probability (B1, A1 explanation).
5. Refinement: treat the buses as a single event sharing the traffic condition, or collect data on both together.

### Example 2 (independent trials and a long run)

A player scores a free throw with probability $0.6$. A model assumes throws are independent. Find the probability of scoring all of 10 throws, and critique the model.

1. $P(\text{all 10})=0.6^{10}=0.00605$ (3 significant figures) (M1, A1).
2. Assumption: each throw is independent with the same probability $0.6$ (B1).
3. Why it can fail: tiredness lowers the probability late in a long run; practice and confidence raise it; and the sample shows whether the player changes (B1).
4. Effect: if the probability falls with each throw, the true probability is smaller than $0.00605$; if the player gains confidence, it could be larger (A1 reasoning).
5. Refinement: use a separate probability for each throw measured from data.

### Example 3 (with and without replacement)

A population of 200 contains 30 people who like a product. Two people are chosen. Find the model probability that both like the product (a) with replacement, (b) without replacement, and comment on the difference.

1. (a) With replacement: $\frac{30}{200}\times\frac{30}{200}=0.15\times 0.15=0.0225$ (M1, A1).
2. (b) Without replacement: $\frac{30}{200}\times\frac{29}{199}=0.15\times 0.1457\ldots=0.02186$ (M1, A1).
3. Comment: the two answers differ by about $0.0006$, a relative change of about 3%. Because the population is large compared with the sample size of 2, the with-replacement model is a good approximation (B1, A1 reasoning).

### Example 4 (checking a model against data)

A four-sector spinner is claimed to be fair. Over 500 spins, the sectors come up $140$, $130$, $115$ and $115$ times. Copy the fair model, find the expected numbers, and criticise the model.

1. Fair model: each sector has probability $\frac14=0.25$ (B1).
2. Expected counts: $500\times 0.25=125$ for each sector (M1, A1).
3. The observed counts are close to 125, with the largest gap $15$ spins. The data do not give strong evidence against fairness (B1 explanation).
4. Critique: a fair spinner assumes all four sectors have equal area and the spinner is balanced. Each spin is then independent. The observed slight excess of the first sector could be random chance or a small bias (B1, A1).
5. Refinement: spin more times, or measure the sector angles to check the spinner is balanced.

## Exam technique and mark-scheme wording

- "State one assumption made by the model" is usually 1 mark: give one clear sentence, such as "assumes the probability of a win is the same for every match".
- "Give one reason why the assumption may not be valid" needs a real-world cause, not "it might be wrong".
- "Comment on the accuracy of the model" or "criticise the model" is a reasoning mark: name the assumption, the cause, and the direction (overestimate / underestimate).
- Showing the calculation with the model first (for example $0.8^2=0.64$) and then comparing with a realistic value demonstrates the effect.
- For "expected number", multiply $n$ by $p$ and answer in context, for example "an expected 6 people out of the 40 surveyed".
- Never claim a probability "proves" an outcome for a single trial; probabilities describe long runs.

## Common examiner mistakes

1. Writing only "the events might not be independent" with no reason or effect. Correct: give a cause (shared traffic, no replacement) and state whether the model over- or underestimates.
2. Assuming without-replacement probabilities for a large population, where the effect is negligible; or assuming with replacement for a small bag, where it matters.
3. Using "the probability is 0.64, so both buses will be on time tomorrow". Correct: a probability describes the long-run fraction, not one certain outcome.
4. Treating an expected number as a guaranteed count.
5. Forgetting to state the assumption before criticising it, so the reasoning is unclear.
6. Proposing a refinement that is impossible or unrelated, such as "make the probability exactly right". Correct: a concrete change, such as "estimate each sector's probability from a larger sample of spins".
7. Forgetting that some real situations have extra outcomes the model leaves out (a draw, a no-result), so the modelled probabilities no longer cover everything.

## Self-check quiz

1. A coin is assumed fair. State one assumption of this model and one reason it may be false in practice.
2. Two buses on a route are each on time with probability $0.9$. A model assumes independence. Find the probability both are on time. State whether this is likely an overestimate or an underestimate, with a reason.
3. A model says the probability a lamp works is $0.95$, independent of every other lamp. Find the probability that 4 lamps all work.
4. A bag has 10 counters: 4 red and 6 blue. Two are taken without replacement. Find $P(\text{both red})$ and $P(\text{both red})$ if the first counter is replaced before the second draw. Comment on the difference.
5. A fair spinner has 5 equal sectors. It is spun 200 times and the first sector appears 58 times. How many times would the fair model expect? Comment on the model.
6. In a small town, it rains on 30% of days. A model assumes rainy days are independent. A weather forecast says rain is likely on two days in a row. Explain why independence may fail.
7. State the five steps of the modelling cycle for a probability model.

```youtube
id: zE5XO41JeWY
title: Probability - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. Assumption: the coin is fair, so each side has probability $0.5$, and tosses are independent (B1). Reason it may fail: the coin may be biased by an unequal mould or a bent shape, so $P(\text{head})\ne 0.5$ (B1).
2. $P=0.9\times 0.9=0.81$ (M1, A1). Likely an **underestimate** (B1): both buses share the same roads, so traffic delays both together, which raises the chance that both are on time on a good day (B1).
3. $P=0.95^4=0.8145\ldots\approx 0.815$ (M1, A1).
4. Without replacement: $\frac{4}{10}\times\frac{3}{9}=\frac{12}{90}=\frac{2}{15}\approx 0.133$ (M1, A1). With replacement: $\frac{4}{10}\times\frac{4}{10}=\frac{4}{25}=0.16$ (M1, A1). Without replacement the probability is lower because one red counter has been removed, so fewer reds remain (B1).
5. Expected $=200\times\frac{1}{5}=40$ (M1, A1). Observed 58 is well above 40, so this suggests the spinner may not be fair, or chance is unlikely to explain a gap of 18 spins (B1, A1).
6. Rainy days are related by weather systems: low pressure and fronts affect several days in a row, so the chance of rain after a rainy day is higher than $0.3$. Independence fails because of a shared cause (B1, A1).
7. Real situation; make assumptions; build the model; calculate and predict; compare with data and refine (5 x B1).
