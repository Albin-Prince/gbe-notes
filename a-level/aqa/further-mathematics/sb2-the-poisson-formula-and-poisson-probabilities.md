**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 2 – statistics, SB2.

## What you need to know

When the number of random events in a fixed interval has a **Poisson distribution** (see SB1 for the conditions), write $X\sim\mathrm{Po}(\lambda)$, where $\lambda>0$ is the mean number of events in that interval. Every probability comes from one formula.

**Analogy:** the formula is a recipe with three ingredients: the average count $\lambda$, the number $r$ of events you want, and the number $e\approx2.718$. Put them together and the formula tells you how likely it is to see exactly $r$ events.

### 1. The Poisson formula

If $X\sim\mathrm{Po}(\lambda)$, then for $r=0,1,2,3,\ldots$

$$P(X=r)=e^{-\lambda}\frac{\lambda^{r}}{r!},$$

where $e\approx2.71828$ and $r!=r\times(r-1)\times\cdots\times2\times1$ with $0!=1$.

Check the ingredients:
- $\lambda$ = mean number of events in the interval (the same interval as the question).
- $r$ = the number of events whose probability you want.
- $e^{-\lambda}$ = a number between 0 and 1, the probability of no events.

### 2. The special case $r=0$

Putting $r=0$: $P(X=0)=e^{-\lambda}\frac{\lambda^0}{0!}=e^{-\lambda}$. The probability of no events in the interval is $e^{-\lambda}$; it is never zero.

### 3. The probabilities add to 1

The sum of the probabilities is

$$\sum_{r=0}^{\infty} P(X=r)=e^{-\lambda}\sum_{r=0}^{\infty}\frac{\lambda^{r}}{r!}=e^{-\lambda}\cdot e^{\lambda}=1,$$

using the series $e^{\lambda}=1+\lambda+\frac{\lambda^2}{2!}+\frac{\lambda^3}{3!}+\cdots$. So the formula really is a probability distribution.

### 4. Recurrence relation (useful for tables and checks)

$$\frac{P(X=r)}{P(X=r-1)}=\frac{\lambda}{r}, \qquad\text{so}\qquad P(X=r)=\frac{\lambda}{r}\,P(X=r-1).$$

Start from $P(X=0)=e^{-\lambda}$ and build the probabilities one at a time. For example with $\lambda=2$: $P(1)=\frac21e^{-2}=2e^{-2}$, $P(2)=\frac22(2e^{-2})=2e^{-2}$, $P(3)=\frac23(2e^{-2})=\frac43e^{-2}$.

### 5. Cumulative probabilities and the calculator

Questions ask for $P(X=r)$, $P(X\le a)$, $P(X\ge a)$ or $P(a\le X\le b)$:

- $P(X\le a)$ is a cumulative Poisson probability; use the calculator's Poisson CDF (list) function or add the terms.
- $P(X\ge a)=1-P(X\le a-1)$: subtract the probabilities up to $a-1$.
- $P(X>a)=1-P(X\le a)$.
- $P(a\le X\le b)=P(X\le b)-P(X\le a-1)$.

Use brackets carefully: $P(X\ge a)$ includes $a$.

### 6. Solving for an unknown $\lambda$

Sometimes a probability is given and $\lambda$ must be found. The simplest case is $P(X=0)=p$, giving

$$e^{-\lambda}=p \Rightarrow \lambda=-\ln p.$$

For example $P(X=0)=0.5$ gives $\lambda=\ln2\approx0.693$. If two probabilities are equal (for example $P(X=1)=P(X=2)$), write both with the formula and cancel:

$$e^{-\lambda}\lambda=e^{-\lambda}\frac{\lambda^2}{2} \Rightarrow \lambda=\frac{\lambda^2}{2} \Rightarrow \lambda=2\quad(\lambda>0).$$

### 7. Two independent Poisson variables

If $X\sim\mathrm{Po}(\lambda_1)$ and $Y\sim\mathrm{Po}(\lambda_2)$ are independent, then $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$: the means add, and the sum of events in a combined interval is still Poisson. So the event "X+Y=r" can be found from the single Poisson formula with $\lambda_1+\lambda_2$.

## Key terms

| Term | Meaning |
| --- | --- |
| Parameter $\lambda$ | Mean number of events in the interval |
| Formula | $P(X=r)=e^{-\lambda}\frac{\lambda^r}{r!}$ |
| $r!$ | Factorial $r(r-1)\cdots1$, with $0!=1$ |
| $e$ | The number 2.71828..., base of natural logarithms |
| Cumulative probability | $P(X\le a)$, the sum of probabilities from 0 to $a$ |
| Recurrence relation | $P(X=r)=\frac{\lambda}{r}P(X=r-1)$, building terms from $P(0)$ |
| Complement | $P(X\ge a)=1-P(X\le a-1)$ |
| $\mathrm{Po}(\lambda)$ | Notation for the Poisson distribution with parameter $\lambda$ |
| Independent | One variable has no effect on the other |
| Additivity | $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$ for independent Poissons |
| Unknown parameter | A value of $\lambda$ to be found from a given probability |
| Support | The values $r=0,1,2,\ldots$ with no upper limit |

## Worked examples

### Example 1: exact and cumulative probabilities (6 marks)

$X\sim\mathrm{Po}(2)$. Find (a) $P(X=3)$, (b) $P(X\le2)$, (c) $P(X\ge4)$.

1. $P(X=3)=e^{-2}\frac{2^3}{3!}=e^{-2}\frac{8}{6}=\frac43e^{-2}=0.180$ (3 s.f.). (M1 A1)
2. $P(X\le2)=e^{-2}\left(1+2+\frac{2^2}{2}\right)=e^{-2}(1+2+2)=5e^{-2}=0.677$ (3 s.f.). (M1 A1)
3. $P(X\ge4)=1-P(X\le3)=1-e^{-2}\left(5+\frac43\right)=1-\frac{19}{3}e^{-2}=1-0.85712=0.143$ (3 s.f.). (M1 A1)

### Example 2: a complement with non-integer mean (4 marks)

$X\sim\mathrm{Po}(1.5)$. Find $P(X=2)$ and $P(X\ge2)$.

1. $P(X=2)=e^{-1.5}\frac{1.5^2}{2}=e^{-1.5}(1.125)=0.251$ (3 s.f.). (M1 A1)
2. $P(X\ge2)=1-P(X\le1)=1-e^{-1.5}(1+1.5)=1-2.5e^{-1.5}$. (M1)
3. $=1-0.557825=0.442$ (3 s.f.). (A1)

### Example 3: finding $\lambda$ from a probability (4 marks)

$X\sim\mathrm{Po}(\lambda)$. Given $P(X=0)=0.2$, find $\lambda$ and hence $P(X=2)$.

1. $P(X=0)=e^{-\lambda}=0.2$, so $-\lambda=\ln0.2$ and $\lambda=-\ln0.2=\ln5=1.609$ (4 s.f.). (M1 A1)
2. $P(X=2)=e^{-\lambda}\frac{\lambda^2}{2}=0.2\times\frac{(\ln5)^2}{2}$. (M1)
3. $=0.2\times\frac{2.5903}{2}=0.259$ (3 s.f.). (A1)

### Example 4: two independent Poissons (4 marks)

$X\sim\mathrm{Po}(1.2)$ and $Y\sim\mathrm{Po}(1.8)$ are independent. Find $P(X+Y=2)$.

1. $X+Y\sim\mathrm{Po}(3)$ because the parameters add for independent Poissons. (M1 A1)
2. $P(X+Y=2)=e^{-3}\frac{3^2}{2!}=\frac92e^{-3}$. (M1)
3. $=4.5\times0.049787=0.224$ (3 s.f.). (A1)

## Exam technique and mark-scheme wording

- Write the formula before substituting: $P(X=r)=e^{-\lambda}\frac{\lambda^r}{r!}$ earns the formula mark.
- Show the value of $\lambda$ you use, especially when the interval has been rescaled. "Here $\lambda=2\times\frac12=1$" earns a mark.
- Use "$\sum$" or list the terms when finding a cumulative probability by hand, for example $P(X\le2)=P(0)+P(1)+P(2)$.
- For "at least" use the complement: $P(X\ge a)=1-P(X\le a-1)$. Write the subtraction explicitly to show which tail was taken.
- Give answers to 3 significant figures unless the question asks for exact values; leave exact forms such as $\frac43e^{-2}$ if the question says "exact".
- If the probability is tiny, still give the leading zeros (for example 0.00248, not 0).
- "Hence" questions may use the recurrence: start from $P(0)=e^{-\lambda}$ and multiply by $\frac{\lambda}{r}$ each time.

## Common examiner mistakes

1. Using $P(X\ge4)=1-P(X\le4)$. Wrong: the complement of "at least 4" is "at most 3", so $1-P(X\le3)$.
2. Forgetting to rescale $\lambda$ to the interval in the question.
3. Writing $r!$ as $r\times r$ or using $0!=0$. Correct: $0!=1$.
4. In $P(X=2)$, using $\lambda^2$ with the wrong $\lambda$; check which interval $\lambda$ refers to.
5. Rounding a probability to more figures than the data justify; round the final answer only, to 3 significant figures.
6. Writing a probability above 1 or confusing $e^{-\lambda}$ with $e^{\lambda}$: $e^{-\lambda}$ is small when $\lambda$ is large.
7. When $\lambda$ is unknown, forgetting that $\lambda>0$; this removes the solution $\lambda=0$ in cases like $P(X=1)=P(X=2)$.
8. Adding parameters of dependent variables; $X+Y\sim\mathrm{Po}(\lambda_1+\lambda_2)$ needs independence.

## Self-check quiz

1. $X\sim\mathrm{Po}(2.5)$. Find $P(X=0)$.
2. $X\sim\mathrm{Po}(2.5)$. Find $P(X=3)$.
3. $X\sim\mathrm{Po}(3)$. Find $P(X\le1)$.
4. $X\sim\mathrm{Po}(0.8)$. Find $P(X\ge2)$.
5. $X\sim\mathrm{Po}(\lambda)$ and $P(X=0)=0.05$. Find $\lambda$.
6. $X\sim\mathrm{Po}(\lambda)$ and $P(X=1)=P(X=2)$. Find $\lambda$.
7. $X\sim\mathrm{Po}(1)$ and $Y\sim\mathrm{Po}(2)$ are independent. Find $P(X+Y=3)$.
8. $X\sim\mathrm{Po}(1)$. Find $P(X=3)$ and $P(X\ge3)$.

```youtube
id: QpX9cXFu9DE
title: OCR MEI Statistics Minor J: Poisson Distribution: 04 Finding Probabilities
channel: TLMaths
```

## Self-check answers

1. $P(X=0)=e^{-2.5}=0.0821$ (3 s.f.). (A1)
2. $P(X=3)=e^{-2.5}\frac{2.5^3}{6}=e^{-2.5}(2.60417)=0.214$ (3 s.f.). (M1 A1)
3. $P(X\le1)=e^{-3}(1+3)=4e^{-3}=0.199$ (3 s.f.). (M1 A1)
4. $P(X\ge2)=1-P(X\le1)=1-e^{-0.8}(1+0.8)=1-1.8e^{-0.8}=1-0.80879=0.191$ (3 s.f.). (M1 A1)
5. $e^{-\lambda}=0.05$, so $\lambda=-\ln0.05=\ln20=2.996$ (4 s.f.). (M1 A1)
6. $e^{-\lambda}\lambda=e^{-\lambda}\frac{\lambda^2}{2}$, so $\lambda=\frac{\lambda^2}{2}$, giving $\lambda=2$ since $\lambda>0$. (M1 A1)
7. $X+Y\sim\mathrm{Po}(3)$, so $P(X+Y=3)=e^{-3}\frac{3^3}{3!}=e^{-3}(4.5)=0.224$ (3 s.f.). (M1 A1)
8. $P(X=3)=e^{-1}\frac{1}{6}=0.0613$ (3 s.f.); $P(X\ge3)=1-P(X\le2)=1-e^{-1}\left(1+1+\frac12\right)=1-2.5e^{-1}=1-0.91970=0.0803$ (3 s.f.). (M1 A1, M1 A1)
