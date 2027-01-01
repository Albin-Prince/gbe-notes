**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SB1.

## What you need to know

Random **events** happen in time, along a length, over an area or throughout a volume: phone calls to a switchboard in an hour, typing errors on a page of text, flaws in one metre of cable, imperfections in a square metre of material.

If those events happen at random, the **number** of them in a fixed interval can often be modelled by the **Poisson distribution**.

**Analogy:** the Poisson model is like rain falling on a small paving slab. The drops land separately, one drop never pushes the next one, drops fall at a steady average rate, and the chance that a drop lands in any tiny patch is proportional to the size of that patch. The number of drops on the slab then has a Poisson distribution.

### 1. The conditions for a Poisson model

A Poisson distribution is suitable for the random variable $X$ = "the number of events in a fixed interval" when:

1. **Single events:** the events happen singly, one at a time, not in a lump; the chance of two events in a very small interval is negligible.
2. **Independence:** the occurrence of one event does not change the probability of another; the events occur randomly.
3. **Constant average rate:** the events occur at a constant average rate (per unit of time, length, area or volume) throughout the interval.
4. **Proportional chance:** the probability of an event in a very small interval of length $h$ is proportional to $h$. That constant of proportionality is the rate $\lambda$ per unit interval.
5. **Fixed interval:** the interval (time, length, area or volume) is fixed in advance and is not chosen after watching the events.

### 2. Notation

If $X$ satisfies the conditions, write

$$X\sim \mathrm{Po}(\lambda),$$

read "$X$ is distributed as Poisson with parameter $\lambda$". Here $\lambda>0$ is the **mean number of events in the interval being considered**. It is a count, so it has no units, but it is tied to its interval: a rate of 2 calls per hour gives $\lambda=2$ for one hour, $\lambda=1$ for half an hour and $\lambda=6$ for three hours.

The rate per unit interval is sometimes written $\mu$ or $\lambda$; always say which interval your $\lambda$ refers to.

### 3. Scaling $\lambda$ to the interval

1. Find the rate per one unit (per hour, per metre, per square metre).
2. Multiply by the length of the interval in the question.
3. Use that $\lambda$ for the Poisson distribution.

Formula: $\lambda=\text{rate per unit interval}\times\text{length of interval}$.

For example: a rate of 0.4 flaws per metre for a 5 m cable gives $\lambda=0.4\times5=2$.

### 4. When the Poisson model is not suitable

- **Fixed number of trials:** the number of heads in 10 coin tosses is binomial ($n=10$ fixed), not Poisson.
- **Events in groups:** twins in a maternity unit, or accidents where several people are hurt at once, break condition 1.
- **Rate varies with time:** traffic accidents in rush hour, or faults soon after a new machine is installed (faults cluster early), break condition 3; use separate $\lambda$ for separate intervals.
- **Not independent:** once one customer joins a queue it may cause others to join; events may be contagious or inhibited.

### 5. Poisson or binomial?

A binomial variable counts successes in a fixed number $n$ of trials, each with probability $p$. A Poisson variable counts events in an interval, with no fixed number of trials. When $n$ is large and $p$ is small, a binomial distribution is close to a Poisson with $\lambda=np$. If the count has a fixed maximum, binomial is usually the right model; if the count has no fixed maximum and the rate is constant, Poisson is usually right.

### 6. What comes next

Once the conditions hold, the probability formula is $P(X=r)=e^{-\lambda}\frac{\lambda^r}{r!}$ (see SB2), and the mean and variance are both $\lambda$ (SB3). If two independent Poissons are added, the parameters add (SB3).

## Key terms

| Term | Meaning |
| --- | --- |
| Poisson distribution | Model for the number of events in a fixed interval |
| Event | An occurrence being counted, such as a call or a flaw |
| Interval | Fixed time, length, area or volume in which events are counted |
| Parameter $\lambda$ | Mean number of events in that interval |
| Rate | Average number of events per one unit of the interval |
| $X\sim\mathrm{Po}(\lambda)$ | Notation: $X$ has a Poisson distribution with parameter $\lambda$ |
| Independent events | One event does not change the chance of another |
| Constant average rate | The average number of events per unit interval is the same throughout |
| Single events | Events happen one at a time, not in groups |
| Fixed number of trials | The binomial setup, with a set number $n$ of trials |
| Scaling | Multiplying the rate by the interval length to get $\lambda$ |
| Model | A simplified description of a real situation, with assumptions |

## Worked examples

### Example 1: scaling $\lambda$ for different intervals (4 marks)

Calls to a helpline arrive at a constant average rate of 2 per hour. State the parameter $\lambda$ for the number of calls in (a) 30 minutes, (b) 10 minutes, (c) 3 hours, (d) one day.

1. Rate $=2$ per hour.
2. 30 minutes $=\frac12$ hour: $\lambda=2\times\frac12=1$. (M1 A1)
3. 10 minutes $=\frac16$ hour: $\lambda=2\times\frac16=\frac13$. (A1)
4. 3 hours: $\lambda=2\times3=6$. (A1)
5. One day $=24$ hours: $\lambda=2\times24=48$.

### Example 2: stating conditions and checking them (4 marks)

A factory produces cable. Faults occur randomly at a constant rate of 1.5 per metre. State the notation for the number of faults in a 4 m length, and give one condition that might fail.

1. $\lambda=1.5\times4=6$, so $X\sim\mathrm{Po}(6)$. (M1 A1)
2. Conditions: faults occur singly, independently, at a constant average rate of 1.5 per metre. (B1)
3. Condition that might fail: faults may cluster in a damaged section of the 4 m length, so events may not be independent and the rate may not be constant. (B1)

### Example 3: Poisson or not? (4 marks)

State, with a reason, whether a Poisson model is suitable for each count:

(a) the number of red cars in the next 20 cars passing a point; (b) the number of typing errors on a page of a book; (c) the number of accidents in a factory during a month with a two-shift pattern where the night shift is busier.

1. (a) Not Poisson: there is a fixed number of 20 cars, each with a probability of being red; that is a binomial model ($n=20$). (B1 B1)
2. (b) Poisson: errors occur singly, randomly and at a constant average rate per page of that book (check: no fixed number of possible errors). (B1)
3. (c) Not Poisson as a single month: the rate is not constant across the month, because the night shift is busier unless the shifts are treated separately with separate $\lambda$. (B1)

### Example 4: using $\lambda$ for a small probability (3 marks)

Flaws occur in glass at a rate of 0.5 per square metre. Find the probability that a $1.5\ \text{m}^2$ pane has no flaws, assuming a Poisson model.

1. $\lambda=0.5\times1.5=0.75$. (M1 A1)
2. $P(X=0)=e^{-\lambda}=e^{-0.75}=0.472$ (3 s.f.). (A1)

## Exam technique and mark-scheme wording

- Always state the parameter with its interval: "$\lambda=1.5$ per hour", not just "$\lambda=1.5$".
- A "state the conditions" question is worth 2–4 marks: write them as numbered points using the phrases "occur singly", "independently", "at a constant average rate".
- For "give a reason" questions, name the condition that fails and say why in the context: "the rate is not constant because the night shift is busier".
- Use $X\sim\mathrm{Po}(\lambda)$ to show the model before calculating a probability.
- If a count has a fixed maximum (a fixed number of trials), say binomial, not Poisson.
- For AO3 modelling questions, add a sentence on whether the assumptions are reasonable in the real situation.

## Common examiner mistakes

1. Using the rate as $\lambda$ for an interval of a different length: for 30 minutes at 2 per hour, $\lambda=1$, not 2.
2. Mixing units: a rate per minute used with a time in hours. Convert both to the same unit of time.
3. Using a Poisson model when a fixed number of trials is given (for example 20 cars), which is binomial.
4. Writing "Poisson" for events in groups, or for a rate that varies with time, without mentioning the failed condition.
5. Giving only one condition when the question asks for "the conditions"; list them singly, independence, constant rate, and proportional chance in a small interval.
6. Forgetting that $\lambda$ is a count with no units, tied to its interval.
7. Stating $P(X=0)=0$; under the Poisson formula it is $e^{-\lambda}$, which is not zero.
8. Confusing the Poisson parameter $\lambda$ with the binomial parameter $p$: if comparing, $\lambda=np$ only when $n$ is large and $p$ is small.

## Self-check quiz

1. Events occur at a rate of 5 per hour. State $\lambda$ for a 12-minute interval.
2. Write down three conditions for a Poisson model.
3. Flaws occur at a rate of 0.25 per metre. State the distribution of the number of flaws in a 3 m length.
4. Explain why the number of sixes in 12 rolls of a die is not modelled by a Poisson distribution.
5. Faults occur at a rate of 0.2 per square metre. State $\lambda$ for a $5\ \text{m}^2$ sheet.
6. A call centre gets calls at a constant rate of 2 per minute. State $\lambda$ for the number of calls in 2.5 hours.
7. Give one reason why goals scored in a football match may not follow a Poisson model.
8. With $\lambda=0.75$, find $P(X=0)$ and comment on whether a Poisson model is reasonable.

```youtube
id: FuR6HuarAfA
title: OCR MEI Statistics Minor J: Poisson Distribution: 01 Introduction
channel: TLMaths
```

## Self-check answers

1. 12 minutes $=\frac{12}{60}=0.2$ hour, so $\lambda=5\times0.2=1$. (M1 A1)
2. Events occur singly; independently; at a constant average rate; and the probability of an event in a very small interval is proportional to the length of the interval. (B1 B1 B1)
3. $\lambda=0.25\times3=0.75$, so $X\sim\mathrm{Po}(0.75)$. (M1 A1)
4. There is a fixed number of 12 trials, each a six with probability $\frac16$: the count has a maximum of 12, so it is binomial ($n=12$, $p=\frac16$), not Poisson. (B1 B1)
5. $\lambda=0.2\times5=1$. (A1)
6. $2.5$ hours $=150$ minutes, so $\lambda=2\times150=300$. (M1 A1)
7. Goals come in bursts and one goal can change the game, so the rate may not be constant and goals may not be independent (for example a weak team conceding several late). (B1)
8. $P(X=0)=e^{-0.75}=0.472$. The model is reasonable for flaws in glass if flaws occur singly, independently and at a constant rate; it may fail if flaws cluster. (A1, B1)
