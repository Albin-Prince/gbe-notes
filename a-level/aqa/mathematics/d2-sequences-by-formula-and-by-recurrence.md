**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, D2.

## What you need to know

**Analogy:** a sequence is like a set of numbered steps on a staircase. A formula tells you directly how high step $n$ is; a recurrence relation tells you how to get from each step to the next using only the step you are on.

A **sequence** is an ordered list of numbers, called **terms**: $u_1,u_2,u_3,\dots$ The subscript is the term number. A **series** is what you get when you add the terms of a sequence.

### 1. Sequences given by a formula for the $n$th term

A **position-to-term rule** gives $u_n$ directly from $n$. For example $u_n=3n-2$ gives $u_1=1$, $u_2=4$, $u_3=7$. To find any term, substitute its number: $u_{20}=3(20)-2=58$.

If two consecutive terms always differ by the same amount $d$, the formula is linear, $u_n=a+(n-1)d$. If the ratio between consecutive terms is constant, the formula has the form $u_n=ar^{n-1}$.

### 2. Sequences given by a recurrence relation

A **recurrence relation** gives each term from the one before, together with a starting value. For example:

$$u_1=1,\qquad u_{n+1}=2u_n+3.$$

Then $u_2=2(1)+3=5$, $u_3=2(5)+3=13$, $u_4=2(13)+3=29$, and so on. You must always be given the first term (or enough terms) to start.

To find unknown constants $a$ and $b$ in a recurrence $u_{n+1}=a u_n+b$, substitute two pairs of consecutive terms to get two simultaneous equations, then solve.

### 3. Behaviour of sequences

- **Increasing:** every term is greater than or equal to the one before ($u_{n+1}\ge u_n$).
- **Decreasing:** every term is less than or equal to the one before ($u_{n+1}\le u_n$).
- **Periodic:** the terms repeat after a fixed number of steps, called the period.
- **Convergent:** the terms get closer and closer to a fixed value, called the **limit**.

A common AQA recurrence has the form $u_{n+1}=k u_n+c$ with $\lvert k\rvert<1$. It settles to a limit $L$. At the limit the next term equals the current term, so substitute $u_{n+1}=u_n=L$:

$$L=kL+c \quad\Rightarrow\quad L=\frac{c}{1-k}.$$

This method only works when the sequence converges; $\lvert k\rvert<1$ makes it converge.

### 4. Method: generating terms

1. Write down $u_1$ as given.
2. Put $n=1$ into the rule to get $u_2$; put $n=2$ to get $u_3$; and so on.
3. Use the previous answer each time, not the original term.
4. If asked about a limit, solve $L=kL+c$ and check that the terms approach it.

## Key terms

| Term | Meaning |
| --- | --- |
| Sequence | An ordered list of terms, $u_1,u_2,u_3,\dots$ |
| Term | One entry in a sequence; $u_n$ is the $n$th term |
| Series | The sum of the terms of a sequence |
| Position-to-term rule | A formula giving $u_n$ directly from $n$ |
| Recurrence relation | A rule giving $u_{n+1}$ from $u_n$, with a starting value |
| Increasing sequence | $u_{n+1}\ge u_n$ for every $n$ |
| Decreasing sequence | $u_{n+1}\le u_n$ for every $n$ |
| Periodic sequence | Terms repeat after a fixed period, e.g. $2,5,2,5,\dots$ |
| Convergent sequence | Terms approach one fixed value |
| Limit | The value a convergent sequence approaches |
| Common difference | The constant gap $d$ in an arithmetic sequence |
| Common ratio | The constant multiplier $r$ in a geometric sequence |

## Worked examples

### Example 1: terms from a formula (3 marks)

The sequence has $n$th term $u_n=3n-2$. Write down the first four terms and find the 20th term.

Solution: $u_1=3(1)-2=1$, $u_2=4$, $u_3=7$, $u_4=10$ (M1 for substituting, A1 for the four terms). $u_{20}=3(20)-2=58$ (A1).

### Example 2: terms from a recurrence (4 marks)

The sequence is $u_1=1$, $u_{n+1}=2u_n+3$. Find $u_2,u_3,u_4,u_5$.

Solution: $u_2=2(1)+3=5$ (M1). $u_3=2(5)+3=13$ (A1). $u_4=2(13)+3=29$ (A1). $u_5=2(29)+3=61$ (A1).

### Example 3: finding the constants in a recurrence (5 marks)

A sequence satisfies $u_{n+1}=a u_n+b$ with $u_1=2$, $u_2=11$ and $u_3=38$. Find $a$ and $b$.

Solution: From $u_2=a u_1+b$: $2a+b=11$ (M1). From $u_3=a u_2+b$: $11a+b=38$ (M1). Subtracting gives $9a=27$, so $a=3$ (A1), and then $b=11-2(3)=5$ (A1). Check: $u_3=3(11)+5=38$ (A1).

### Example 4: limit of a convergent recurrence (4 marks)

The sequence is $u_1=50$, $u_{n+1}=0.8u_n+20$. Find $u_2,u_3$ and the limit of the sequence.

Solution: $u_2=0.8(50)+20=60$, $u_3=0.8(60)+20=68$ (M1 A1). At the limit $L=0.8L+20$ (M1), so $0.2L=20$ and $L=100$ (A1). The terms $50,60,68,\dots$ are increasing towards $100$.

## Exam technique and mark-scheme wording

- "Write down the first four terms" needs no working for the first term, but show each substitution. A common method mark is for using the previous term correctly.
- "Find $u_{n+1}$ in terms of $u_n$" asks you to rewrite the formula for $u_n$ as a rule for the next term. Start from $u_n$ and make $u_{n+1}$ the subject by replacing $n$ with $n+1$.
- If asked whether a sequence is increasing or decreasing, compare $u_{n+1}-u_n$ with zero, or quote two or three terms and state the reason. "The terms get bigger each time" earns the reasoning mark when the recurrence has a constant difference or ratio.
- For limit questions, the key line is "$L=kL+c$ at the limit" or "$L=f(L)$". State it explicitly; the method mark is for setting up this equation, even if the arithmetic slips.
- If the recurrence has $\lvert k\rvert\ge1$, the sequence does not settle to a limit, and an answer claiming a limit gains no marks. Mention divergence if asked to comment.
- In a modelling context, say what the terms represent (for example "the amount in the account after $n$ years, in pounds").

## Common examiner mistakes

1. Using the original term instead of the previous term. Correct: $u_4$ comes from $u_3$, not from $u_1$.
2. Mixing up $u_n$ and $S_n$. Correct: $u_n$ is a single term, $S_n$ is the sum of the first $n$ terms.
3. Thinking a recurrence needs no starting value. Correct: always use the given $u_1$.
4. In $u_{n+1}=a u_n+b$, writing the equations the wrong way round. Correct: the coefficient $a$ multiplies the earlier term.
5. Claiming a limit exists without checking $\lvert k\rvert<1$. Correct: a recurrence $u_{n+1}=k u_n+c$ settles only when $\lvert k\rvert<1$.
6. Forgetting to substitute $L$ for both $u_n$ and $u_{n+1}$ in the limit equation.
7. Calling a sequence that repeats "convergent". Correct: terms that repeat form a periodic sequence, not a convergent one.
8. Giving the rule for $u_{n+1}$ in terms of $u_n$ but leaving the starting term out of the answer.

## Self-check quiz

1. Write down the first four terms of $u_n=4n-1$.
2. For $u_1=4$ and $u_{n+1}=3u_n-2$, find $u_2,u_3,u_4$.
3. For $u_n=n^2-n$, find $u_5$.
4. State whether $u_n=5-2n$ is increasing, decreasing or periodic.
5. The sequence is $u_1=4$, $u_{n+1}=0.5u_n+6$. Find the limit.
6. A sequence satisfies $u_{n+1}=a u_n+b$ with $u_1=3$, $u_2=10$ and $u_3=31$. Find $a$ and $b$.
7. A sequence has $u_n=2^n-1$. Show that $u_{n+1}=2u_n+1$.
8. For $u_1=3$ and $u_{n+1}=-u_n$, describe the sequence.

```youtube
id: TZbZtm-WT_o
title: A-Level Maths: D2-02 Sequences: Inductive Definitions and Recurrence Relations
channel: TLMaths
```

## Self-check answers

1. $3,7,11,15$. (1 mark)
2. $u_2=3(4)-2=10$, $u_3=3(10)-2=28$, $u_4=3(28)-2=82$. (3 marks)
3. $u_5=25-5=20$. (1 mark)
4. Decreasing, because $u_{n+1}-u_n=-2<0$. (1 mark)
5. $L=0.5L+6$, so $0.5L=6$ and $L=12$. (2 marks)
6. $3a+b=10$ and $10a+b=31$; subtracting gives $7a=21$, so $a=3$ and $b=1$. (3 marks)
7. $2u_n+1=2(2^n-1)+1=2^{n+1}-2+1=2^{n+1}-1=u_{n+1}$. (2 marks)
8. $3,-3,3,-3,\dots$: it is periodic with period 2 and is not convergent. (2 marks)
