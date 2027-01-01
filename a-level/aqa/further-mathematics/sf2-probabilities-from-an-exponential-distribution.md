**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SF2.

## What you need to know

**Analogy:** finding a probability for an exponential waiting time is finding the area under a falling curve. The whole area is 1, and the area from $x$ to infinity is the simple number $e^{-\lambda x}$.

### 1. The two basic functions

For $X \sim \operatorname{Exp}(\lambda)$ with $\lambda > 0$, time units set by $\lambda$:

$$f(x) = \lambda e^{-\lambda x} \quad (x \ge 0), \qquad F(x) = 1 - e^{-\lambda x} \quad (x \ge 0),$$

with $f(x) = 0$ and $F(x) = 0$ for $x < 0$.

### 2. The four probability rules

1. **Lower tail:** $P(X \le a) = F(a) = 1 - e^{-\lambda a}$ for $a \ge 0$.
2. **Upper tail:** $P(X > a) = 1 - F(a) = e^{-\lambda a}$ for $a \ge 0$.
3. **Interval:** for $0 \le a < b$, $P(a < X < b) = F(b) - F(a) = (1 - e^{-\lambda b}) - (1 - e^{-\lambda a}) = e^{-\lambda a} - e^{-\lambda b}$.
4. **Impossible events:** $P(X \le 0) = 0$ for a continuous variable, and $P(X = a) = 0$ for every single value $a$. So $P(X \ge a) = P(X > a)$ and $P(X < a) = P(X \le a)$.

The interval rule can be checked by direct integration too:

$$P(a < X < b) = \int_a^b \lambda e^{-\lambda x}\,dx = \left[-e^{-\lambda x}\right]_a^b = e^{-\lambda a} - e^{-\lambda b}.$$

### 3. Negative starts

If $a < 0$, then $P(X > a) = 1$, because $X$ is never negative. For an interval that starts below 0, replace the lower limit by 0: $P(X < b) = 1 - e^{-\lambda b}$. Always check the limits against the support $x \ge 0$.

### 4. Finding $\lambda$ from a probability

Because the rules contain only two quantities ($\lambda$ and the time), a question can give a probability and ask for $\lambda$ or for a time. The method is always the same:

1. Write the probability as an equation using $e^{-\lambda a}$ (upper tail) or $1 - e^{-\lambda a}$ (lower tail).
2. Rearrange to make the exponential the subject: $e^{-\lambda a} = p$.
3. Take natural logarithms of both sides: $-\lambda a = \ln p$.
4. Solve for $\lambda$ or for $a$. Since $0 < p < 1$, $\ln p$ is negative, so $\lambda$ and $a$ come out positive.
5. Interpret the answer in the context with units.

### 5. Reading a question carefully

- "at most $a$" and "$a$ or fewer" mean $P(X \le a)$: lower tail, $1 - e^{-\lambda a}$.
- "more than $a$" or "exceeds $a$" mean $P(X > a)$: upper tail, $e^{-\lambda a}$.
- "between $a$ and $b$" means $e^{-\lambda a} - e^{-\lambda b}$; the answer must be positive because the smaller exponent term $e^{-\lambda a}$ is larger.
- "no event in the next $a$" is $P(X > a) = e^{-\lambda a}$; "at least one event in the next $a$" is $1 - e^{-\lambda a}$ (SF4).
- The variable is continuous, so whether the endpoints are included does not change the answer.

### 6. Accuracy and calculator use

Give probabilities to 3 significant figures unless exact values are requested. Forms such as $1 - e^{-0.5}$ or $e^{-1.5}$ are exact and are accepted. Work with several decimal places in intermediate steps ($e^{-1} \approx 0.367879$) and round only at the end.

## Key terms

| Term | Meaning |
| --- | --- |
| Lower tail | A probability of the form $P(X \le a)$ |
| Upper tail | A probability of the form $P(X > a)$, equal to $e^{-\lambda a}$ |
| Interval probability | $P(a < X < b) = e^{-\lambda a} - e^{-\lambda b}$ for $0 \le a < b$ |
| Support | The values with positive density; for the exponential, $x \ge 0$ |
| Rate parameter $\lambda$ | The average number of events per unit of time |
| Cumulative distribution function | $F(x) = P(X \le x) = 1 - e^{-\lambda x}$ for $x \ge 0$ |
| Natural logarithm | The inverse of $e^x$; used to undo $e^{-\lambda a}$ when solving for $\lambda$ or $a$ |
| Exact form | An answer left as an expression with $e$ or $\ln$, such as $e^{-2}$ |
| Continuous random variable | A variable that can take any value in an interval; a single value has probability 0 |
| Complement rule | $P(X > a) = 1 - P(X \le a)$ |
| Quantile | The time $a$ with $P(X \le a) = p$, giving $a = -\ln(1-p)/\lambda$ |
| Unit conversion | Changing minutes to hours and so on before substituting into $e^{-\lambda a}$ |

## Worked examples

### Example 1: call centre (4 marks)

The time $T$ minutes between calls at a call centre is modelled by $T \sim \operatorname{Exp}(0.2)$. Find $P(T > 5)$ and $P(5 < T < 10)$.

Solution: $P(T > 5) = e^{-0.2 \times 5} = e^{-1} \approx 0.368$ (3 s.f.) (M1 A1). $P(5 < T < 10) = e^{-0.2 \times 5} - e^{-0.2 \times 10} = e^{-1} - e^{-2} \approx 0.367879 - 0.135335 = 0.233$ (3 s.f.) (M1 A1).

### Example 2: three typical probabilities (5 marks)

A random variable $X \sim \operatorname{Exp}(\lambda)$ has mean 4. Find $P(X < 2)$, $P(X > 6)$ and $P(2 < X < 6)$.

Solution: $\lambda = 1/4 = 0.25$ (M1). $P(X < 2) = 1 - e^{-0.25 \times 2} = 1 - e^{-0.5} \approx 0.393$ (M1 A1). $P(X > 6) = e^{-0.25 \times 6} = e^{-1.5} \approx 0.223$ (A1). $P(2 < X < 6) = e^{-0.5} - e^{-1.5} \approx 0.606531 - 0.223130 = 0.383$ (3 s.f.) (M1 A1).

### Example 3: finding $\lambda$ (4 marks)

The time $X$ hours until a machine fails satisfies $X \sim \operatorname{Exp}(\lambda)$, and $P(X > 3) = 0.4$. Find $\lambda$ and the mean time until failure.

Solution: $e^{-3\lambda} = 0.4$ (M1). Take logs: $-3\lambda = \ln 0.4 = -0.9163$, so $\lambda = \frac{0.9163}{3} = 0.305$ per hour (3 s.f.) (M1 A1). Mean $= 1/\lambda = 3.27$ hours (3 s.f.) (A1).

### Example 4: finding a time from a probability (4 marks)

For $X \sim \operatorname{Exp}(0.5)$ (time in minutes), find the time $a$ such that $P(X < a) = 0.9$.

Solution: $1 - e^{-0.5a} = 0.9$ (M1), so $e^{-0.5a} = 0.1$ (M1), $-0.5a = \ln 0.1 = -2.3026$, $a = \frac{2.3026}{0.5} = 4.61$ minutes (3 s.f.) (A1). Check: $1 - e^{-0.5 \times 4.605} = 1 - 0.1 = 0.9$ (B1 check).

## Exam technique and mark-scheme wording

- Write the formula you use, not just the numbers: "$P(T > 5) = e^{-\lambda a}$" then substitute. Many questions give one method mark for choosing the correct tail and one accuracy mark for the value.
- For $P(a < X < b)$ either use $F(b) - F(a)$ or $e^{-\lambda a} - e^{-\lambda b}$; show which one you used. Do not subtract the larger exponential from the smaller one: $e^{-1} - e^{-2} > 0$, so put the smaller $a$ first.
- An answer such as "$0.2325$" is usually accepted as $0.233$ (3 s.f.) or $0.23$ (2 s.f.). Keep at least 4 decimal places in intermediate steps.
- If a question says "give your answer in the form $\ln a$", do not convert to a decimal; $\lambda = \frac{1}{3}\ln 2.5$ earns the mark where $0.305$ would not.
- "Interpret your answer in context" (AO2) needs a sentence with units: "the probability that the wait is more than 5 minutes is about 0.368".
- If $\lambda$ is given per hour but the question uses minutes, convert: $\lambda_{\text{min}} = \lambda_{\text{hour}}/60$. A missing conversion usually loses one or two marks.
- Do not use the complement incorrectly: "at least one" is $1 - P(\text{none}) = 1 - e^{-\lambda t}$, not $e^{-\lambda t}$.

## Common examiner mistakes

1. Using $1 - e^{-\lambda a}$ for an upper tail. $P(X > a) = e^{-\lambda a}$; the $1 - $ version is for $P(X \le a)$.
2. Subtracting in the wrong order in an interval: $e^{-\lambda a} - e^{-\lambda b}$ with $a < b$, never $e^{-\lambda b} - e^{-\lambda a}$, which is negative.
3. Forgetting to convert units: using $\lambda = 0.2$ per minute with a time of 2 hours instead of 120 minutes.
4. Treating the discrete Poisson formula as continuous: do not use $P(X = a)$; for a continuous variable it is 0, and "at most $a$" means $P(X \le a)$.
5. Writing the density as $e^{-\lambda x}$ without $\lambda$, so the integral does not give 1.
6. Solving $1 - e^{-\lambda a} = p$ by forgetting to take logs, for example writing $\lambda a = p$.
7. Mixing the sign in the logarithm step: $\ln(0.4) = -0.9163$ is negative, so $-\lambda a = \ln p$ gives a positive product $\lambda a$.
8. Rounding too early: using $e^{-1} \approx 0.37$ in the middle of an interval calculation, then giving an answer that is 0.005 out.

## Self-check quiz

1. $T \sim \operatorname{Exp}(0.2)$ (minutes). Find $P(T > 5)$.
2. $T \sim \operatorname{Exp}(0.2)$ (minutes). Find $P(5 < T < 10)$.
3. $X \sim \operatorname{Exp}(0.25)$. Find $P(X < 2)$ and $P(X > 6)$.
4. $X \sim \operatorname{Exp}(0.25)$. Find $P(2 < X < 6)$.
5. $X \sim \operatorname{Exp}(\lambda)$ with $P(X > 3) = 0.4$. Find $\lambda$ to 3 significant figures.
6. $X \sim \operatorname{Exp}(0.5)$ (minutes). Find $a$ such that $P(X < a) = 0.9$.
7. $T \sim \operatorname{Exp}(2)$ (seconds). Find $P(T \le 0)$ and $P(T > 1)$.
8. A waiting time $T$ hours satisfies $T \sim \operatorname{Exp}(3)$, and $P(T > b) = 0.25$. Find $b$ in exact form.

## Self-check answers

1. $P(T > 5) = e^{-0.2 \times 5} = e^{-1} \approx 0.368$. (M1, A1)
2. $P(5 < T < 10) = e^{-1} - e^{-2} \approx 0.367879 - 0.135335 = 0.233$. (M1 using $F(10)-F(5)$, A1)
3. $P(X < 2) = 1 - e^{-0.5} \approx 0.393$; $P(X > 6) = e^{-1.5} \approx 0.223$. (M1 A1 each)
4. $P(2 < X < 6) = e^{-0.5} - e^{-1.5} \approx 0.606531 - 0.223130 = 0.383$. (M1, A1)
5. $e^{-3\lambda} = 0.4$, so $-3\lambda = \ln 0.4 = -0.91629$ and $\lambda = 0.305$ (3 s.f.). (M1 logs, A1)
6. $1 - e^{-0.5a} = 0.9$, so $e^{-0.5a} = 0.1$, $a = 2\ln 10 \approx 4.61$ minutes. (M1 rearrange, M1 logs, A1)
7. $P(T \le 0) = 0$ because the support is $t \ge 0$ and the variable is continuous; $P(T > 1) = e^{-2} \approx 0.135$. (B1, M1 A1)
8. $e^{-3b} = 0.25$, so $-3b = \ln 0.25 = -\ln 4$ and $b = \frac{\ln 4}{3}$ hours. (M1 logs, A1 exact)
