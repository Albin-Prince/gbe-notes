**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SF4.

## What you need to know

**Analogy:** the exponential distribution and the Poisson distribution are two views of the same clock. The Poisson counts how many rings occur in a fixed time; the exponential measures how long you wait between rings.

### 1. The Poisson process

A **Poisson process** with rate $\lambda$ per unit time is a model in which events:

1. occur singly (never two at the same instant);
2. occur independently of each other;
3. occur at a constant average rate $\lambda$ in continuous time;
4. have the property that the number of events in any interval, whatever has happened before, is Poisson with mean $\lambda \times (\text{length of interval})$.

So if $N$ is the number of events in an interval of length $t$, then $N \sim \operatorname{Po}(\lambda t)$ and

$$P(N = r) = \frac{e^{-\lambda t}(\lambda t)^r}{r!}, \qquad r = 0, 1, 2, \dots$$

### 2. The waiting time to the next event is exponential

Let $T$ be the time from now until the next event. "No event in the next $t$" is the same as "the wait is more than $t$". The first is the Poisson probability of 0 events in time $t$; so

$$P(T > t) = P(N = 0) = \frac{e^{-\lambda t}(\lambda t)^0}{0!} = e^{-\lambda t}.$$

Therefore $F(t) = P(T \le t) = 1 - e^{-\lambda t}$ and, differentiating,

$$f(t) = \lambda e^{-\lambda t} \quad (t \ge 0).$$

So $T \sim \operatorname{Exp}(\lambda)$: the waiting time between consecutive events is exponential with the same rate $\lambda$ as the Poisson process. The time to the next event from any moment has this distribution, and the intervals between successive events are independent exponential variables.

### 3. The mean interval

The expected number of events in time $t$ is $\lambda t$, so events arrive at $\lambda$ per unit time and the average gap between them is $1/\lambda$ time units: $E(T) = 1/\lambda$, matching SF3. For example, if emails arrive at $\lambda = 3$ per hour, the mean gap is $1/3$ hour $= 20$ minutes.

### 4. The memoryless property

For $s, t \ge 0$:

$$P(T > s + t \mid T > s) = \frac{P(T > s + t)}{P(T > s)} = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(T > t).$$

In words: given that no event has happened for $s$ time units, the extra wait has exactly the same exponential distribution as at the start. The process does not "remember" the wait so far and does not "get closer" to an event. This property is unique to the exponential among continuous distributions.

### 5. Two links to use in questions

- **Count to wait:** $P(\text{at least one event in time } t) = 1 - P(N = 0) = 1 - e^{-\lambda t} = P(T \le t)$.
- **Wait to count:** given a wait probability, recover Poisson probabilities with the same $\lambda t$; for example $P(N \ge 1) = P(T \le t)$.

### 6. Method for an interval question

1. Read the rate $\lambda$ with its time unit (for example $\lambda = 3$ per hour) and convert every time in the question to that same unit.
2. Decide whether the question asks about a single interval (a probability about $T$, use SF2 rules) or about a count (use the Poisson formula with mean $\lambda t$).
3. For a conditional probability "$T > s + t$ given $T > s$", cancel the $e^{-\lambda s}$ to get $e^{-\lambda t}$.
4. For two or more separate intervals, multiply probabilities because the intervals are independent: $P(T_1 > a \text{ and } T_2 > b) = e^{-\lambda a}e^{-\lambda b} = e^{-\lambda(a+b)}$.
5. Give answers to 3 significant figures with units where relevant.

## Key terms

| Term | Meaning |
| --- | --- |
| Poisson process | Events occurring singly, independently, at constant rate $\lambda$ in continuous time |
| Rate $\lambda$ | Average number of events per unit time |
| Waiting time $T$ | Time from now until the next event; $T \sim \operatorname{Exp}(\lambda)$ |
| Inter-arrival time | The time between two consecutive events; independent exponential variables |
| Memoryless property | $P(T > s + t \mid T > s) = P(T > t)$: the extra wait does not depend on the wait so far |
| Poisson count $N$ | Number of events in an interval of length $t$; $N \sim \operatorname{Po}(\lambda t)$ |
| $\lambda t$ | Mean number of events in the interval of length $t$ |
| Conditional probability | The probability of an event given that another has occurred |
| Independence | Separate intervals have no effect on each other, so their probabilities multiply |
| Mean interval | $1/\lambda$ time units |
| Complement rule | $P(\text{at least one}) = 1 - P(\text{none}) = 1 - e^{-\lambda t}$ |
| Continuous time | Time treated as a continuous scale, so single instants have probability 0 |

## Worked examples

### Example 1: emails (4 marks)

Emails arrive at a server as a Poisson process at a rate of 3 per hour. The time $T$ hours until the next email arrives is therefore exponential with $\lambda = 3$. Find the mean time until the next email and $P(T > 15 \text{ minutes})$.

Solution: mean $= 1/\lambda = 1/3$ hour $= 20$ minutes (M1 A1). 15 minutes $= 0.25$ hours (B1). $P(T > 0.25) = e^{-3 \times 0.25} = e^{-0.75} \approx 0.472$ (M1 A1).

### Example 2: the memoryless property (4 marks)

Customers arrive at a shop as a Poisson process with rate $\lambda = 0.1$ per minute. Given that no customer has arrived in the first 10 minutes, find the probability that no customer arrives in the next 20 minutes. Compare this with the probability of no customer in the first 30 minutes.

Solution: memoryless: $P(T > 30 \mid T > 10) = P(T > 20) = e^{-0.1 \times 20} = e^{-2} \approx 0.135$ (M1 A1). Without the condition, $P(T > 30) = e^{-0.1 \times 30} = e^{-3} \approx 0.0498$ (M1). The conditional probability is larger because the first 10 minutes of waiting are already "used", and the extra wait has the same distribution as a fresh wait of 20 minutes (A1).

### Example 3: waiting time and count together (5 marks)

Calls arrive at a helpline as a Poisson process with rate $0.5$ per minute. Find the probability that there are no calls in a 4-minute period, the probability that the wait for the next call exceeds 4 minutes, and the probability that at least one call arrives in the next 4 minutes.

Solution: number of calls $N \sim \operatorname{Po}(0.5 \times 4) = \operatorname{Po}(2)$, so $P(N = 0) = e^{-2} \approx 0.135$ (M1 A1). Wait $T \sim \operatorname{Exp}(0.5)$ minutes, so $P(T > 4) = e^{-0.5 \times 4} = e^{-2} \approx 0.135$ (M1 A1): the same value, as the theory says. $P(\text{at least one call}) = 1 - P(N = 0) = 1 - e^{-2} \approx 0.865$ (M1 A1).

### Example 4: independent intervals (4 marks)

A machine breaks down as a Poisson process at a rate of 12 times per hour. Find the probability that the next interval between breakdowns is longer than 10 minutes, and the probability that both of the next two intervals are each longer than 10 minutes.

Solution: $\lambda = 12$ per hour $= 0.2$ per minute (M1). $P(T > 10) = e^{-0.2 \times 10} = e^{-2} \approx 0.135$ (M1 A1). Intervals are independent, so $P(\text{both} > 10) = (e^{-2})^2 = e^{-4} \approx 0.0183$ (A1).

## Exam technique and mark-scheme wording

- Convert the rate to match the time unit before doing anything: "$\lambda = 12$ per hour $= 0.2$ per minute" earns a method mark when the question mixes units.
- When asked to "explain why the waiting time is exponential" (AO2), refer to the Poisson process: no event in time $t$ has probability $e^{-\lambda t}$, which is $P(T > t)$; hence $F(t) = 1 - e^{-\lambda t}$.
- For a memoryless question, write the conditional probability in full: $\frac{P(T > s + t)}{P(T > s)} = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t}$. "It's memoryless" alone earns nothing.
- "Compare" needs a statement of both values and the reason for the difference, not just two numbers.
- When both a count and a wait appear in the same question, state clearly which distribution each part uses.
- Exact answers such as $e^{-2}$ are accepted; give 3 significant figures if a decimal is asked. Use the complement $1 - e^{-\lambda t}$ for "at least one".

## Common examiner mistakes

1. Forgetting to convert time units: mixing a rate per hour with a time in minutes, giving $e^{-3 \times 15}$ instead of $e^{-3 \times 0.25}$.
2. Using the Poisson formula with mean $\lambda$ instead of $\lambda t$ for the interval; the mean count is the rate times the interval length.
3. Writing the memoryless property as $P(T > s + t \mid T > s) = P(T > s + t)/P(T > s)$ and cancelling wrongly; the answer is $P(T > t)$, not $P(T > s)$ or $1$.
4. Believing the process "gets closer" to an event as time passes (the gambler's fallacy); an exponential process has no memory.
5. Raising the probability to the power 2 for two intervals that are not independent, or multiplying probabilities for the same interval. Only separate intervals are independent.
6. Using $\lambda t$ as the answer for the mean interval. The mean interval is $1/\lambda$ time units; $\lambda t$ is the Poisson mean count.
7. Confusing "no event in time $t$" with "the wait is less than $t$": no event in time $t$ means $T > t$, so the probability is $e^{-\lambda t}$.
8. Giving the rate without units or the interval in the wrong direction (for example $1/\lambda$ minutes when $\lambda$ is per hour).

## Self-check quiz

1. Emails arrive as a Poisson process at $\lambda = 3$ per hour. State the mean time until the next email, in minutes.
2. For the same emails, find $P(T > 15 \text{ minutes})$ where $T$ is the time in hours until the next email.
3. Customers arrive as a Poisson process at rate $\lambda = 0.1$ per minute. Given no customer in the first 10 minutes, find $P(\text{no customer in the next 20 minutes})$.
4. Calls arrive as a Poisson process at rate $0.5$ per minute. Find the probability of no calls in a 4-minute period, and the probability the wait for the next call exceeds 4 minutes. Explain the values.
5. A machine breaks down at rate 12 per hour (Poisson process). Find $P(\text{next interval} > 10 \text{ minutes})$.
6. For the same machine, find the probability that both of the next two intervals are longer than 10 minutes.
7. A Poisson process has rate $\lambda = 2$ per hour. Find the probability of at least one event in the next 30 minutes.
8. Let $T \sim \operatorname{Exp}(\lambda)$. Show that $P(T > s + t \mid T > s) = P(T > t)$.

## Self-check answers

1. Mean $= 1/3$ hour $= 20$ minutes. (M1 A1)
2. $P(T > 0.25) = e^{-3 \times 0.25} = e^{-0.75} \approx 0.472$. (M1 A1)
3. $P(T > 30 \mid T > 10) = P(T > 20) = e^{-0.1 \times 20} = e^{-2} \approx 0.135$. (M1 memoryless, A1)
4. $N \sim \operatorname{Po}(0.5 \times 4) = \operatorname{Po}(2)$: $P(N = 0) = e^{-2} \approx 0.135$; $P(T > 4) = e^{-0.5 \times 4} = e^{-2} \approx 0.135$. (M1 A1 each). They are equal because "no calls in 4 minutes" and "the wait exceeds 4 minutes" are the same event (A1).
5. $\lambda = 12/60 = 0.2$ per minute; $P(T > 10) = e^{-0.2 \times 10} = e^{-2} \approx 0.135$. (M1 A1)
6. $(e^{-2})^2 = e^{-4} \approx 0.0183$. (M1 independence, A1)
7. $\lambda t = 2 \times 0.5 = 1$, so $P(\text{at least one}) = 1 - e^{-1} \approx 0.632$. (M1, A1)
8. $P(T > s + t \mid T > s) = \frac{P(T > s + t)}{P(T > s)} = \frac{e^{-\lambda(s+t)}}{e^{-\lambda s}} = e^{-\lambda t} = P(T > t)$. (M1 conditional probability, M1 exponent laws, A1)
