**Specification:** OCR A Level Mathematics A H240 — 1.01b Logical connectives and proof language (Proof).

## What you need to know

Mathematical writing uses a small set of symbols to stand for words such as "implies" and "if and only if". Using them correctly is part of the proof marks at A-level: the symbol tells the reader exactly which claim you are making and in which direction.

**Analogy:** a logical connective is like a one-way or two-way road sign. "$A \Rightarrow B$" is a one-way sign: from $A$ you can reach $B$, but you are not promised a way back. "$A \Leftrightarrow B$" is a two-way sign: the route runs both ways. Drawing a one-way sign when the road runs both ways, or the reverse, loses your reader.

### Statements and negation

A **statement** is a sentence that is either true or false. The **negation** (written $\neg P$ or "not $P$") is true exactly when $P$ is false.

- The negation of "all" is "not all" (at least one counterexample), not "none".
- The negation of "$x > 3$" is "$x \le 3$".

### The connectives

| Symbol | Read as | Meaning |
| --- | --- | --- |
| $\Rightarrow$ | implies / so | if $P$ is true then $Q$ is true |
| $\Leftarrow$ | is implied by | if $Q$ is true then $P$ is true |
| $\Leftrightarrow$ | if and only if (iff) | $P$ and $Q$ are true together or false together |
| $\wedge$ | and | both statements are true |
| $\vee$ | or (inclusive) | at least one statement is true |
| $\neg$ | not | the statement is false |

### Converse, inverse and "if and only if"

For a statement $P \Rightarrow Q$:

- the **converse** is $Q \Rightarrow P$;
- the **inverse** is $\neg P \Rightarrow \neg Q$;
- the **contrapositive** is $\neg Q \Rightarrow \neg P$.

The contrapositive is logically equivalent to $P \Rightarrow Q$: proving one proves the other. The converse and inverse are **not** automatically true. To prove "$P$ if and only if $Q$" you must prove **two** implications: $P \Rightarrow Q$ and $Q \Rightarrow P$.

### Necessary and sufficient

- "$P$ is **necessary** for $Q$" means $Q \Rightarrow P$: without $P$, $Q$ cannot happen.
- "$P$ is **sufficient** for $Q$" means $P \Rightarrow Q$: $P$ is enough to guarantee $Q$.
- "$P$ is necessary and sufficient for $Q$" means $P \Leftrightarrow Q$.

### How to prove an "if and only if" statement

1. Split the claim into its two directions: "$P \Rightarrow Q$" and "$Q \Rightarrow P$".
2. Prove the first direction on its own with a clear start and conclusion.
3. Start a new line: "Conversely, suppose $Q$ …" and prove the second direction.
4. Finish: "Both directions are proved, so $P \Leftrightarrow Q$."

If one direction is false, the "if and only if" claim is false; find a counterexample for that direction.

## Key terms

| Term | Meaning |
| --- | --- |
| Statement | A sentence that is either true or false |
| Negation, $\neg P$ | The statement "not $P$"; true when $P$ is false |
| Implies, $\Rightarrow$ | "If $P$ then $Q$": every case making $P$ true makes $Q$ true |
| Equivalent, $\Leftrightarrow$ | "$P$ if and only if $Q$": both directions hold |
| And, $\wedge$ | Both statements are true |
| Or, $\vee$ | At least one statement is true (inclusive) |
| Converse | The statement $Q \Rightarrow P$ obtained by swapping the directions |
| Contrapositive | $\neg Q \Rightarrow \neg P$, logically equivalent to $P \Rightarrow Q$ |
| Necessary | $P$ is necessary for $Q$ means $Q \Rightarrow P$ |
| Sufficient | $P$ is sufficient for $Q$ means $P \Rightarrow Q$ |
| Counterexample | A case with the hypothesis true and the conclusion false |
| "If and only if" proof | Two separate proofs, one for each direction |

## Worked examples

### Example 1: an "if and only if" about parity (4 marks)

For integers $n$, prove that $n^2$ is odd if and only if $n$ is odd.

**Solution**

1. Forward ($\Rightarrow$): suppose $n^2$ is odd. Assume instead that $n$ is even, so $n = 2k$; then $n^2 = 4k^2 = 2(2k^2)$ is even, a contradiction. So $n$ must be odd (M1, A1).
2. Backward ($\Leftarrow$): suppose $n$ is odd, so $n = 2k + 1$ for an integer $k$ (M1).
3. Then $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, which is odd (A1).
4. Both directions hold, so $n^2$ odd $\Leftrightarrow n$ odd.

### Example 2: testing a converse (2 marks)

A student writes: "If $x^2 = 9$ then $x = 3$." Is this true? Explain your reasoning.

**Solution**

1. No. The statement is the converse of "$x = 3 \Rightarrow x^2 = 9$", which is true (1 mark).
2. Counterexample: $x = -3$ gives $x^2 = 9$ but $x \ne 3$. So $x^2 = 9 \Rightarrow x = 3$ is false (1 mark).

### Example 3: necessary and sufficient (3 marks)

The statement is: "For a real number $x$, $x^2 = 0$ if and only if $x = 0$." Explain why $x = 0$ is necessary and sufficient for $x^2 = 0$.

**Solution**

1. Sufficient: if $x = 0$ then $x^2 = 0$ (1 mark).
2. Necessary: if $x^2 = 0$ then $x = 0$, because the square of a non-zero real number is positive (1 mark).
3. Both directions hold, so $x = 0$ is necessary and sufficient for $x^2 = 0$, that is $x^2 = 0 \Leftrightarrow x = 0$ (1 mark).

### Example 4: using the contrapositive (3 marks)

Prove that for an integer $n$, if $n^2 + 2n$ is odd then $n$ is odd.

**Solution**

1. Prove the contrapositive: if $n$ is even then $n^2 + 2n$ is even (1 mark).
2. Let $n = 2k$: $n^2 + 2n = 4k^2 + 4k = 2(2k^2 + 2k)$, which is even (1 mark).
3. The contrapositive is true, so the original statement is true: if $n^2 + 2n$ is odd then $n$ is odd (1 mark).

## Exam technique and mark-scheme wording

- "**Explain why**" marks need a reason in words, not just a symbol. State whether you are proving the statement, the converse or the contrapositive.
- "**Prove that $P$ if and only if $Q$**": marks are awarded for each direction separately. Do **not accept** one direction twice as "both ways".
- Use correct notation: $\Rightarrow$ between steps of an argument, $\Leftrightarrow$ only when both directions are known true, $=$ only between equal quantities.
- Do not write "if" when you mean "if and only if", and do not write $\Leftrightarrow$ when you have only shown one direction.
- When disproving, give the counterexample and show both that the hypothesis holds and the conclusion fails.
- For "necessary" and "sufficient" questions, translate into implications first: necessary for $Q$ means $Q \Rightarrow P$; sufficient means $P \Rightarrow Q$.
- Allow "contrapositive" if you prove $\neg Q \Rightarrow \neg P$ and say so; do not accept a proof of the converse as a proof of the statement.
- AO2 reasoning marks come from naming the direction you are proving and stating that both directions are complete.

## Common examiner mistakes

1. Writing "$P \Leftrightarrow Q$" after proving only one direction. Correct: prove both directions, or use $\Rightarrow$.
2. Assuming a statement and its converse are both true. Correct: test the converse; one counterexample disproves it.
3. Confusing necessary and sufficient. Correct: "necessary" is the implication into the condition; "sufficient" is the implication out of it.
4. Using "and" for "or" in a compound statement. Correct: state both, or use $\vee$ for at least one.
5. Treating the negation of "all $x$ satisfy $P$" as "no $x$ satisfies $P$". Correct: the negation is "there is at least one $x$ for which $P$ is false".
6. Writing "obviously" instead of a reason when linking two steps. Correct: give the algebra or the named fact.
7. Proving the contrapositive but never saying so. Correct: state that you are proving the contrapositive and that it is equivalent.
8. Using $\Rightarrow$ between an equation and its solution as if reverse steps were reversible. Correct: squaring can add roots; use $\Rightarrow$ only in the direction that holds.

## Self-check quiz

1. Write down the converse and the contrapositive of "$n$ is divisible by 4 $\Rightarrow$ $n$ is even".
2. Is the contrapositive equivalent to the original statement? Is the converse?
3. Express "a triangle is a right-angled iff $a^2 + b^2 = c^2$ for its longest side $c$" as two implications.
4. "If $x > 2$ then $x^2 > 4$." Prove it and say whether the converse is true.
5. What does "$P$ is necessary for $Q$" mean in symbols?
6. Disprove "$x^2 = x \Rightarrow x = 1$".
7. Prove that for an integer $n$, $n$ is even if and only if $n + 2$ is even.
8. Explain the difference between the inverse and the contrapositive.

```youtube
id: RadgU8XlZ-4
title: A-Level Maths: A1-02 [Introducing Consequence and Equivalence]
channel: TLMaths
```

## Self-check answers

1. Converse: "$n$ is even $\Rightarrow$ $n$ is divisible by 4". Contrapositive: "$n$ is not even (odd) $\Rightarrow$ $n$ is not divisible by 4" (2 marks).
2. The contrapositive is equivalent; the converse is not (1 mark).
3. "$a^2 + b^2 = c^2 \Rightarrow$ right-angled" and "right-angled $\Rightarrow a^2 + b^2 = c^2$" (2 marks).
4. If $x > 2 > 0$, squaring gives $x^2 > 4$. The converse "$x^2 > 4 \Rightarrow x > 2$" is false: $x = -3$ gives $9 > 4$ but $-3 \not> 2$ (2 marks).
5. $Q \Rightarrow P$ (1 mark).
6. $x = 0$: $0^2 = 0$ is true but $x \ne 1$ (1 mark).
7. Forward: $n = 2k \Rightarrow n+2 = 2(k+1)$, even. Backward: if $n + 2 = 2k$ then $n = 2(k - 1)$, even. Both directions hold (3 marks).
8. The inverse is $\neg P \Rightarrow \neg Q$; the contrapositive is $\neg Q \Rightarrow \neg P$. The inverse is not equivalent to the original statement, while the contrapositive is (2 marks).
