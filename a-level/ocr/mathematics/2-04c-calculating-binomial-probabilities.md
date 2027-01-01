**Specification:** OCR A Level Mathematics A H240 — 2.04c Calculating binomial probabilities (Statistical distributions).

## What you need to know

**Analogy:** counting the chance of exactly 2 wins in 8 games is like listing every possible set of 8 results: there are $\binom82=28$ arrangements with two wins, each with the same chance $p^2(1-p)^6$.

### 1. The formula for one value

If $X\sim B(n,p)$, the probability of exactly $x$ successes is

$$P(X=x)=\binom nx p^x(1-p)^{n-x},\qquad x=0,1,\dots,n.$$

Here $\binom nx=\frac{n!}{x!(n-x)!}$ counts the arrangements, $p^x$ is the chance of $x$ successes and $(1-p)^{n-x}$ is the chance of $n-x$ failures. Many calculators have a key for $\binom nx$; it is often labelled $nCr$.

### 2. Using a calculator

Most A-level calculators have two binomial functions:

- **pdf** (probability density function): `BinomPdf(n, p, x)` gives $P(X=x)$.
- **cdf** (cumulative distribution function): `BinomCdf(n, p, x)` gives $P(X\le x)$.

Use cdf for any "up to" probability and pdf for one exact value. On the OCR H240 papers a calculator is allowed, so you may use these functions, but you must still state $X\sim B(n,p)$ and the probability you are finding. Give answers to 3 or 4 significant figures unless told otherwise.

### 3. Turning inequalities into "$\le$" form

The cdf only gives $P(X\le k)$, so rewrite every other event first:

| Words | Event | Use |
|---|---|---|
| at least $k$ | $X\ge k$ | $1-P(X\le k-1)$ |
| more than $k$ | $X>k$ | $1-P(X\le k)$ |
| at most $k$ | $X\le k$ | $P(X\le k)$ |
| fewer than $k$ | $X<k$ | $P(X\le k-1)$ |
| exactly $k$ | $X=k$ | pdf at $k$ |
| between $a$ and $b$ inclusive | $a\le X\le b$ | $P(X\le b)-P(X\le a-1)$ |

The key point: "at least $k$" includes $k$, "more than $k$" does not.

### 4. Expected frequencies

If the same binomial experiment is repeated $N$ times, the expected number of times that $X=x$ occurs is $N\times P(X=x)$. This is a direct use of the mean formula: in $N$ trials each repetition contributes $P(X=x)$ to the average.

### 5. Steps for a calculation question

1. Define $X$ and write $X\sim B(n,p)$.
2. Rewrite the words as an inequality, then as $1-P(X\le k)$ or a difference if needed.
3. Substitute values or use the calculator cdf or pdf.
4. Round to 3 or 4 significant figures and answer the question in context (for example "the probability that at most 2 of the 8 seeds fail to germinate is 0.5518").

### 6. When not to use the formula directly

For a binomial with very large $n$ and small $p$, the direct formula is still correct, but a normal model may be used as an approximation; the conditions are in the 2.04d note.

## Key terms

| Term | Meaning |
|---|---|
| $\binom nx$ | The number of ways of choosing $x$ items from $n$, equal to $\frac{n!}{x!(n-x)!}$. |
| $nCr$ | Calculator label for $\binom nx$. |
| pdf | Calculator function giving $P(X=x)$ for one value. |
| cdf | Calculator function giving $P(X\le x)$, the cumulative probability. |
| At least $k$ | $X\ge k$; includes $k$. |
| More than $k$ | $X>k$; excludes $k$. |
| Complement rule | $P(X\ge k)=1-P(X\le k-1)$. |
| Expected frequency | $N\times P(X=x)$, the mean number of times an outcome occurs in $N$ repetitions. |
| Significance | The accuracy required in the answer, usually 3 or 4 significant figures. |
| Trial and success | The single repeat and the outcome being counted, both defined in the question. |

## Worked examples

### Example 1 — exactly and "at most"

$X\sim B(8,0.3)$. Find (a) $P(X=2)$, (b) $P(X\le 2)$.

1. $P(X=2)=\binom82(0.3)^2(0.7)^6$. (M1)
2. $\binom82=28$, $0.3^2=0.09$, $0.7^6=0.117\,649$, so $P(X=2)=28(0.09)(0.117\,649)=0.296\,475\ldots\approx0.2965$. (A1)
3. $P(X=0)=(0.7)^8=0.057\,648$. (M1)
4. $P(X=1)=8(0.3)(0.7)^7=2.4(0.082\,354\,3)=0.197\,650$. (M1)
5. $P(X\le 2)=0.057\,648+0.197\,650+0.296\,475=0.551\,774\ldots\approx0.5518$. (A1)
6. Check with the calculator: `BinomCdf(8, 0.3, 2)` gives 0.5518. (check)

### Example 2 — "at least"

$X\sim B(10,0.4)$. Find $P(X\ge 5)$.

1. "At least 5" includes 5, so $P(X\ge 5)=1-P(X\le 4)$. (M1)
2. By calculator, `BinomCdf(10, 0.4, 4)` $=0.633\,103\ldots$ (M1)
3. $P(X\ge 5)=1-0.633\,103=0.366\,897\ldots\approx0.3669$ (4 s.f.). (A1)
4. Direct check: $P(X=5)=\binom{10}{5}(0.4)^5(0.6)^5=252(0.010\,24)(0.077\,76)=0.200\,658$, and the upper terms add to give the same 0.3669.

### Example 3 — "more than" and expected frequency

$X\sim B(12,0.35)$. Find $P(X>5)$ and the expected number of times $X>5$ occurs in 80 independent repetitions.

1. "More than 5" means $X\ge 6$, so $P(X>5)=1-P(X\le 5)$. (M1)
2. `BinomCdf(12, 0.35, 5)` $=0.787\,265\ldots$ (M1)
3. $P(X>5)=1-0.787\,265=0.212\,735\ldots\approx0.2127$. (A1)
4. Expected number in 80 repetitions $=80\times0.212\,735=17.019\ldots$, so about 17 times. (M1 A1)

### Example 4 — "at least 4" in context

A shop advertises that 10% of scratch cards win a prize. A customer buys 20 cards. Assuming the cards are independent and the stated probability is correct, find the probability that the customer wins at least 4 prizes.

1. Let $X$ be the number of winning cards in 20. Then $X\sim B(20,0.1)$. (B1)
2. $P(X\ge 4)=1-P(X\le 3)$. (M1)
3. `BinomCdf(20, 0.1, 3)` $=0.867\,047\ldots$ (M1)
4. $P(X\ge 4)=1-0.867\,047=0.132\,953\ldots\approx0.1330$. (A1)
5. In context: the chance that at least 4 of the 20 cards win is 0.133, about 13%. (E1)

## Exam technique and mark-scheme wording

- **Always start with the model**: "Let $X$ be the number of winning cards; $X\sim B(20,0.1)$" earns marks for the definition and parameters.
- **Show the complement step**: write "$P(X\ge k)=1-P(X\le k-1)$" before using the calculator. This earns the method mark even if the calculator value is wrong.
- **Quote the calculator value** to at least 4 significant figures before rounding, so the accuracy mark is secure.
- **"Hence find"** means use the previous part: use the value just found rather than starting again.
- **Give answers in context**: "the probability that at most 2 of the 8 seeds fail to germinate is 0.5518".
- **For expected numbers**, write "expected number $=N\times P$" and round to a sensible whole number of items; write "about 17 times".

## Common examiner mistakes

- **Using $P(X\ge k)=1-P(X\le k)$:** this drops the $x=k$ term and is wrong; use $1-P(X\le k-1)$.
- **Mixing up "more than" and "at least":** "more than 5" excludes 5 (use $1-P(X\le 5)$); "at least 5" includes 5 (use $1-P(X\le 4)$).
- **Forgetting $\binom nx$:** the term $p^x(1-p)^{n-x}$ alone is the probability of one specific arrangement, not of exactly $x$ successes.
- **Using $p$ for failure in one factor:** write $q=1-p$ once and check the exponents add to $n$.
- **Rounding too early:** keep 4 or more significant figures in intermediate steps, e.g. in expected frequencies.
- **Using the binomial when the trials are not independent:** first check the conditions; a tree diagram or sampling without replacement needs a different method.
- **Giving no variable definition:** an unlabelled probability such as 0.1330 loses explanation marks.

## Self-check quiz

1. Write down the formula for $P(X=x)$ when $X\sim B(n,p)$.
2. $X\sim B(8,0.3)$. Find $P(X=2)$ and $P(X\le 2)$ to 4 d.p.
3. $X\sim B(10,0.4)$. Find $P(X\ge 5)$ to 4 d.p.
4. $X\sim B(12,0.35)$. Find $P(X>5)$ and $P(X<3)$ to 4 d.p.
5. $X\sim B(20,0.1)$. Find $P(X\ge 4)$ to 4 d.p.
6. A fair die is rolled 15 times. Find the probability of at least 4 sixes, to 4 d.p.
7. In 100 groups of 12 trials with $X\sim B(12,0.35)$, how many groups do you expect to have more than 5 successes?
8. Explain the difference in meaning between "at most 3" and "fewer than 3".

```youtube
id: uyZk4J-MOz0
title: The Binomial Distribution - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. $P(X=x)=\binom nx p^x(1-p)^{n-x}$, for $x=0,1,\dots,n$.
2. $P(X=2)=28(0.3)^2(0.7)^6=0.2965$; $P(X\le 2)=0.057\,648+0.197\,650+0.296\,475=0.5518$.
3. $1-P(X\le 4)=1-0.633\,103=0.3669$.
4. $P(X>5)=1-P(X\le 5)=1-0.787\,265=0.2127$; $P(X<3)=P(X\le 2)=\text{cdf}(12,0.35,2)=0.1513$.
5. $1-P(X\le 3)=1-0.867\,047=0.1330$.
6. $X\sim B(15,\frac16)$; $P(X\ge 4)=1-P(X\le 3)=1-0.7685=0.2315$.
7. $100\times0.212\,735=21.27$, so about 21 groups.
8. "At most 3" means $X\le 3$ and includes 3; "fewer than 3" means $X\le 2$ and excludes 3.
