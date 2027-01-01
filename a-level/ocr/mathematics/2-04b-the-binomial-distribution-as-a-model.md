**Specification:** OCR A Level Mathematics A H240 — 2.04b The binomial distribution as a model (Statistical distributions).

## What you need to know

**Analogy:** a free-throw shooter takes 10 shots and scores with the same chance each time, with each shot not affecting the next. The number of baskets is a binomial: a fixed number of yes/no tries, each with the same chance of "yes".

### 1. What a binomial model is

A **binomial distribution** models the number of **successes** in a fixed number of independent **trials**, when every trial has the same probability of success.

We write

$$X\sim B(n,p),$$

where $n$ is the number of trials (a fixed positive whole number) and $p$ is the probability of success in one trial, $0<p<1$. Then $X$ can take the values $0,1,2,\dots,n$.

### 2. The four conditions (BINS)

A binomial model is valid only if all four hold:

1. **B**inary: each trial has exactly two possible results, "success" or "failure". You must define which is which.
2. **I**ndependent: the result of one trial does not change the chance in another.
3. **N**umber fixed: the number of trials $n$ is fixed in advance.
4. **S**ame probability: $p$ is the same in every trial.

### 3. The probability formula (derivation)

The number of ways to choose which $x$ of the $n$ trials are successes is $\binom nx=\frac{n!}{x!(n-x)!}$. Each such arrangement has probability $p^x(1-p)^{n-x}$. Adding the $\binom nx$ equal probabilities gives

$$P(X=x)=\binom nx p^x(1-p)^{n-x},\qquad x=0,1,\dots,n.$$

Check for $n=1$: $P(X=0)=1-p$ and $P(X=1)=p$. The probabilities sum to 1 because, by the binomial theorem, $\sum_{x=0}^n \binom nx p^x(1-p)^{n-x}=(p+(1-p))^n=1$.

### 4. Mean and variance

For $X\sim B(n,p)$:

$$\mu=E(X)=np,\qquad \sigma^2=\operatorname{Var}(X)=np(1-p).$$

The mean is sensible: $n$ trials each contribute probability $p$ of a success. Write $q=1-p$ when it shortens the working. The mean need not be a whole number.

### 5. Setting up the model in a question

1. Define the trial and what counts as a success.
2. Check the four conditions and state them in context.
3. Write $X\sim B(n,p)$ with the numbers substituted.
4. Answer the question using the distribution, then interpret the probability as a proportion of repetitions.

### 6. When a binomial model fails

- Trials may not be independent: for example, taking items from a small box without replacement, where each removal changes the remaining mix.
- $p$ may change: for example, the chance of a machine producing a faulty item may drift through a long shift.
- There may be no fixed $n$: for example, "the number of phone calls before the first wrong number".
- There may be more than two outcomes: for example, a box of 20 sweets in 4 colours, if you count only "red".

When a condition fails, say which one fails and why; do not simply state "not binomial".

## Key terms

| Term | Meaning |
|---|---|
| Trial | One repeat of the random experiment, e.g. one roll of a die. |
| Success | The outcome you are counting; it need not be "good", just the one named. |
| Binomial distribution | The model for the number of successes in $n$ independent trials with constant $p$. |
| $n$ | The fixed number of trials. |
| $p$ | The probability of success in one trial. |
| $q$ | $1-p$, the probability of failure in one trial. |
| $\binom nx$ | "n choose x": the number of ways of choosing which $x$ trials are successes, $\frac{n!}{x!(n-x)!}$. |
| $B(n,p)$ | Shorthand for "binomial with $n$ trials and success probability $p$". |
| Independence | The result of one trial does not affect the probability in any other trial. |
| Model | A simplified description of a real situation, with assumptions that should be stated. |

## Worked examples

### Example 1 — recognising a binomial

A fair coin is tossed 10 times. Let $X$ be the number of heads. Explain why a binomial model is suitable, and state the parameters.

1. Binary: each toss is a head (success) or a tail (failure). (B1)
2. Independent: the result of one toss does not affect another. (B1)
3. Fixed number: $n=10$ tosses are planned. (B1)
4. Constant probability: on a fair coin $p=0.5$ for every toss, so $X\sim B(10,0.5)$. (B1)

### Example 2 — using a binomial model in context

A factory machine produces components, each faulty with probability 0.02, independently of the others. A sample of 30 components is checked. Let $X$ be the number of faulty components.

(a) State a suitable model. (b) Find $P(X=0)$ and $P(X\le 1)$ to 4 decimal places. (c) Find the mean and standard deviation of $X$.

1. Trials: components; success: faulty; fixed $n=30$; constant $p=0.02$; independent (stated). So $X\sim B(30,0.02)$. (B1, B1)
2. $P(X=0)=\binom{30}{0}(0.02)^0(0.98)^{30}=(0.98)^{30}\approx0.5455$. (M1 A1)
3. $P(X=1)=30(0.02)(0.98)^{29}=0.6(0.556\,611)\approx0.3340$. (M1)
4. $P(X\le 1)=0.5455+0.3340=0.8795$ to 4 d.p. (A1)
5. $E(X)=np=30(0.02)=0.6$ faulty components. (M1 A1)
6. $\sigma^2=np(1-p)=30(0.02)(0.98)=0.588$, so $\sigma=\sqrt{0.588}\approx0.767$. (A1)

### Example 3 — identifying a model that is not binomial

A bag contains 5 red and 15 blue marbles. Four marbles are drawn without replacement. Let $X$ be the number of red marbles drawn. Explain why the binomial distribution is not suitable.

1. The trials are not independent: after a marble is removed the mix changes. (B1)
2. So the probability of a red marble changes from draw to draw: for example, it is $\frac{5}{20}$ first and either $\frac{4}{19}$ or $\frac{5}{19}$ second. (B1)
3. So the model fails the independence and constant-$p$ conditions; another model (or a tree diagram) is needed. (B1)

### Example 4 — deriving the mean and variance

Show that for $X\sim B(n,p)$, $E(X)=np$ and $\operatorname{Var}(X)=np(1-p)$ using the formula for $P(X=x)$.

1. $E(X)=\sum_{x=0}^n x\binom nx p^x(1-p)^{n-x}$. (M1)
2. Write $x\binom nx=n\binom{n-1}{x-1}$ for $x\ge1$, so the $x=0$ term contributes 0. (M1)
3. $E(X)=n\sum_{x=1}^n \binom{n-1}{x-1}p^x(1-p)^{n-x}=np\sum_{y=0}^{n-1}\binom{n-1}{y}p^y(1-p)^{n-1-y}$ with $y=x-1$. (M1)
4. The sum is $(p+(1-p))^{n-1}=1$, so $E(X)=np$. (A1)
5. A similar expansion for $E(X(X-1))=n(n-1)p^2$ gives $\operatorname{Var}(X)=E(X(X-1))+E(X)-[E(X)]^2=np(1-p)$. (A1)

## Exam technique and mark-scheme wording

- **Define the trial and success explicitly**: "Let $X$ be the number of components that are faulty in a sample of 30" — the variable, the count and the sample size all belong in the definition.
- **Checking conditions earns marks**: write one short phrase per condition: "independent trials", "constant probability of success", "two outcomes", "fixed number of trials". A bare label such as "BINS" earns nothing without the words in context.
- **Use $\sim$ and the parameters**: "$X\sim B(30,0.02)$" earns a mark of its own; write it in every answer even if the question only asks for a probability.
- **"Explain why a binomial model is not appropriate"** needs a specific failure: "not independent because the probability of a red changes as marbles are removed", not just "because the conditions are not met".
- **Interpret the mean with units and context**: "$np=0.6$ faulty components per sample of 30 on average".
- **Do not over-round**: give 4 significant figures for intermediate values, and round only the final answer.

## Common examiner mistakes

- **Forgetting the fixed-$n$ condition:** a count with no fixed number of trials is not binomial.
- **Calling trials independent when sampling without replacement from a small group:** the probabilities change, so the binomial fails.
- **Counting more than two outcomes as binary:** "a six or not a six" is binary; "a 1, 2 or 3" is not, unless you define "success = 1, 2 or 3" and use its total probability.
- **Using $p$ as the failure probability in one term and the success probability in another:** keep $p$ for success and $q=1-p$ for failure throughout.
- **Giving $\operatorname{Var}=np(1-p)$ when the question asks for the standard deviation:** take the square root, and give it the units of the count.
- **Writing "binomial because there are two outcomes" only:** also check independence, constant $p$ and fixed $n$.
- **Stating a probability with no definition of $X$:** an answer like "0.8795" with no variable and no model loses the accuracy mark.

## Self-check quiz

1. Write down the four conditions for a binomial model.
2. State whether each is binomial. If not, say which condition fails.
   (a) The number of sixes when a fair die is rolled 12 times.
   (b) The number of red sweets drawn without replacement from a bag of 10.
   (c) The number of broken eggs in a box of 6, where each egg breaks independently with probability 0.05.
   (d) The number of attempts until a coin first shows heads.
3. $X\sim B(10,0.3)$. Write the formula for $P(X=2)$ and find its value to 4 d.p.
4. $X\sim B(20,0.15)$. Find $E(X)$ and $\operatorname{Var}(X)$.
5. $X\sim B(12,0.4)$. Find $P(X=0)$ and $P(X\le 2)$ to 4 d.p.
6. A binomial model has mean 6 and variance 4.2. Find $n$ and $p$.
7. Explain why "number of goals scored in a match" is unlikely to be modelled exactly by a binomial.
8. Show that the binomial probabilities for $n=2$ sum to 1.

```youtube
id: xU3ppOEWY3c
title: Discrete Random Variables
channel: Maths Genie
```

## Self-check answers

1. Binary outcomes (define success), independent trials, fixed number of trials $n$, constant probability of success $p$.
2. (a) Binomial: $X\sim B(12,\frac16)$.
   (b) Not binomial: trials are not independent (and $p$ is not constant) as sweets are not replaced. (c) Binomial: $X\sim B(6,0.05)$. (d) Not binomial: the number of trials is not fixed.
3. $P(X=2)=\binom{10}{2}(0.3)^2(0.7)^8=45(0.09)(0.057\,648)\approx0.2335$.
4. $E(X)=20(0.15)=3$; $\operatorname{Var}(X)=20(0.15)(0.85)=2.55$.
5. $P(X=0)=(0.6)^{12}\approx0.0022$; $P(X=1)=12(0.4)(0.6)^{11}\approx0.0174$; $P(X=2)=66(0.4)^2(0.6)^{10}\approx0.0639$; so $P(X\le 2)\approx0.0022+0.0174+0.0639=0.0835$.
6. $np=6$ and $np(1-p)=4.2$, so $6(1-p)=4.2$, $1-p=0.7$, $p=0.3$; $n=6/0.3=20$.
7. The number of chances varies with no fixed $n$, trials (shots) may not be independent or of constant difficulty, and each attempt may not have just two outcomes. A binomial is at best an approximation on assumptions, e.g. a fixed $p$ for each team.
8. $x=0$: $(1-p)^2$; $x=1$: $2p(1-p)$; $x=2$: $p^2$. Sum $=1-2p+p^2+2p-2p^2+p^2=1$.
