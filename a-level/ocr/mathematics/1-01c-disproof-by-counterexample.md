**Specification:** OCR A Level Mathematics A H240 — 1.01c Disproof by counterexample (Proof).

## What you need to know

Many mathematical statements claim that something is true for **every** case: "for all integers $n$", "for all real $x$", "every prime is …". Such a **universal statement** has the form "if $P(x)$ then $Q(x)$ for all $x$ in the domain". To prove it you need a general argument. To **disprove** it you need only **one** value of $x$ for which $P(x)$ is true but $Q(x)$ is false. That single value is a **counterexample**.

**Analogy:** a universal claim is like the rule "every swan is white". You do not prove it by watching a thousand white swans, but one black swan disproves it completely. A counterexample is the black swan: one case where the claim fails.

### When a counterexample works

A single counterexample disproves a statement of the form "for all $x$, if $P(x)$ then $Q(x)$" provided that for your value of $x$:

1. $x$ lies in the domain named in the question (for example it is an integer, or a real number, or a positive integer);
2. $P(x)$ is **true**;
3. $Q(x)$ is **false**.

If $P(x)$ is false for your value, the counterexample does not work: the statement only makes a claim about cases where $P(x)$ holds.

### How to find a counterexample

Test small and awkward values first:

- $0$, $1$, $2$ and negative numbers;
- fractions between 0 and 1, such as $x = \tfrac12$ or $x = 0.5$;
- the prime $2$ (the only even prime);
- large multiples of a prime, such as $n = 41$ in polynomial prime claims;
- boundary values of inequalities, such as $x = 1$ for "$x > 1$".

Always **check both parts** and write them down: "for $x = \ldots$, $P$ is true because $\ldots$, but $Q$ is false because $\ldots$".

### What a counterexample cannot do

- A counterexample cannot prove a statement. Several examples never prove a universal claim.
- A counterexample disproves a statement; it does not disprove the converse unless the converse is the statement you were given.
- A statement of the form "there exists an $x$ such that …" is proved by one example, not disproved by one. To disprove an "exists" statement you must show no such $x$ exists.

## Key terms

| Term | Meaning |
| --- | --- |
| Universal statement | A claim about every member of a set: "for all $x$ …" |
| Counterexample | A single case where the hypothesis is true and the conclusion is false |
| Disproof | Showing a statement is false, usually by counterexample |
| Hypothesis $P(x)$ | The "if" part of the statement: the condition assumed |
| Conclusion $Q(x)$ | The "then" part of the statement: what is claimed |
| Domain | The set the variable comes from, for example integers or real numbers |
| Existential statement | A claim that at least one example exists ("there is an $x$ …") |
| Converse | The statement with hypothesis and conclusion swapped |
| Prime number | An integer greater than 1 with exactly two factors, 1 and itself; 2 is prime and even |
| Composite number | An integer greater than 1 that is not prime |

## Worked examples

### Example 1: "all primes are odd" (2 marks)

Disprove the statement "all prime numbers are odd".

**Solution**

1. Take $p = 2$. It is a prime number, because its only factors are 1 and 2 (1 mark).
2. But 2 is even, not odd, so the statement is false (1 mark).

### Example 2: divisibility by 4 (2 marks)

Disprove: "For every integer $n$, if $n^2$ is divisible by 4 then $n$ is divisible by 4."

**Solution**

1. Take $n = 2$. Then $n^2 = 4$ is divisible by 4, so the hypothesis holds (1 mark).
2. But $n = 2$ is not divisible by 4, so the conclusion is false. One counterexample disproves the claim (1 mark).

### Example 3: a polynomial that is not always prime (3 marks)

Disprove: "For every positive integer $n$, $n^2 + n + 41$ is prime."

**Solution**

1. Take $n = 41$. Then $n^2 + n + 41 = 41^2 + 41 + 41$ (M1).
2. Factor out 41: $41(41 + 1 + 1) = 41 \times 43$, which has factors 41 and 43 (M1).
3. It is a product of two integers greater than 1, so it is composite, not prime. The statement is false (A1).

### Example 4: an inequality with negatives (2 marks)

Disprove: "For all real numbers $a$ and $b$, if $a < b$ then $a^2 < b^2$."

**Solution**

1. Take $a = -2$ and $b = 1$. Then $a < b$ because $-2 < 1$ (1 mark).
2. But $a^2 = 4$ and $b^2 = 1$, and $4 > 1$, so $a^2 < b^2$ is false (1 mark).

## Exam technique and mark-scheme wording

- "**Disprove**" means find a counterexample and show it works. Marks usually go for the example itself (M1/A1) and for showing that the hypothesis holds while the conclusion fails.
- Always name your value in the domain: "take $n = 2$, where $n$ is an integer".
- Show the calculation for the value: write $n^2 = 4$, not just "$n = 2$ works".
- State clearly "this is a counterexample because …" to earn the explanation mark.
- Do **not accept** a value where the hypothesis is false: for "$n^2$ divisible by 4 $\Rightarrow$ $n$ divisible by 4", "$n = 1$ gives $n^2 = 1$" proves nothing because the hypothesis fails.
- For "explain why the statement is false" questions, one valid counterexample is enough; extra examples earn nothing extra.
- If a statement is actually true, a counterexample does not exist; check the algebra before claiming a disproof.

## Common examiner mistakes

1. Offering a value where the "if" part is false. Correct: check the hypothesis is true first.
2. Using a value outside the domain (for example a negative number when $n$ must be a positive integer). Correct: state and respect the domain.
3. Giving only the value without showing the calculation. Correct: show both the hypothesis and the failed conclusion.
4. Thinking a counterexample proves the converse. Correct: it only disproves the statement it is aimed at.
5. Claiming "$n = 41$ shows $n^2 + n + 41$ is never prime", which goes too far. Correct: the value disproves the "for all $n$" claim; many other values do give primes.
6. Forgetting that 1 is not prime and 2 is prime. Correct: 2 is the only even prime; 1 is neither prime nor composite.
7. Disproving an "exists" statement with one failure. Correct: one counterexample disproves "for all", not "there exists".
8. Writing a decimal approximation instead of the exact value, hiding the failure. Correct: work exactly.

## Self-check quiz

1. State what a counterexample must satisfy for a statement "if $P(x)$ then $Q(x)$ for all $x$ in the domain".
2. Disprove: "If $x^2 > 1$ then $x > 1$" for real $x$.
3. Disprove: "For every positive integer $n$, $2^n + 1$ is prime."
4. Disprove: "If $n$ is an integer and $n^2$ is odd then $n$ is divisible by 3."
5. Disprove: "For all real $x$, $x^2 + 1 > 2x$."
6. Explain why $n = 3$ is not a counterexample to "if $n$ is even then $n^2$ is a multiple of 4".
7. What is one counterexample that disproves "an integer is prime if and only if it is odd"?
8. True or false: one counterexample proves the converse statement. Explain.

```youtube
id: Q9esB3ZSAPc
title: A-Level Maths: A1-08 [Introducing Disproof by Counter Example]
channel: TLMaths
```

## Self-check answers

1. The value must lie in the stated domain, make $P(x)$ true and make $Q(x)$ false (2 marks).
2. $x = -2$: $(-2)^2 = 4 > 1$, but $-2$ is not greater than 1 (2 marks).
3. $n = 4$: $2^4 + 1 = 17$, which is prime — not a disproof. Use $n = 5$: $2^5 + 1 = 33 = 3 \times 11$, not prime. (For $n$ any odd number above 1 the number is divisible by 3; $n = 5$ is the simplest counterexample.) (2 marks)
4. $n = 5$: $n^2 = 25$ is odd, so the hypothesis holds, but 5 is not divisible by 3, so the conclusion fails (2 marks).
5. $x = 1$: $x^2 + 1 = 2$ and $2x = 2$, so $2 > 2$ is false. The statement should be $x^2 + 1 \ge 2x$ (2 marks).
6. For $n = 3$ the hypothesis "n is even" is false, so the statement says nothing about it; a counterexample must satisfy the hypothesis (1 mark).
7. 2 is prime but even, so the "only if" (odd implies prime) direction fails (1 mark).
8. False. A counterexample only shows the statement it targets is false; it says nothing about the converse unless the converse is the statement given (1 mark).
