**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** N9 Calculate with and interpret standard form · **Tier:** Higher

## What you need to know

**Standard form** is a neat way to write very large or very small numbers. A number is in standard form when it is written as

$$A \times 10^n$$

where $1 \le A < 10$ and $n$ is an integer (a whole number that can be positive, negative or zero). The number $A$ is called the **coefficient** (or the front number). It must be at least $1$ and strictly less than $10$. The index $n$ tells you how many places the decimal point has moved.

For example, $3.2 \times 10^5$ is standard form. So is $7.5 \times 10^{-3}$. Neither $32 \times 10^4$ nor $0.75 \times 10^{-3}$ is standard form, because the front number is not between $1$ and $10$.

### Converting ordinary numbers to standard form

For a number bigger than $10$, move the decimal point left until there is one non-zero digit in front of it. The number of places moved left is the positive index.

- $48\,000 = 4.8 \times 10^4$ (moved 4 places left).
- $7\,200\,000 = 7.2 \times 10^6$ (moved 6 places left).
- $9\,000 = 9 \times 10^3$.

For a positive number less than $1$, move the decimal point right until there is one non-zero digit in front of it. The number of places moved right is the negative index.

- $0.00063 = 6.3 \times 10^{-4}$ (moved 4 places right).
- $0.072 = 7.2 \times 10^{-2}$.
- $0.5 = 5 \times 10^{-1}$.

### Converting back to an ordinary number

The sign of the index tells you which way to move the decimal point:

- Positive index: move the point $n$ places **right**. $4.5 \times 10^3 = 4500$.
- Negative index: move the point $n$ places **left**. $4.5 \times 10^{-3} = 0.0045$.
- Zero index: the value is just $A$. $4.5 \times 10^0 = 4.5$.

An easy check: the ordinary number must be bigger than $10$ if $n$ is positive, and less than $1$ if $n$ is negative.

### Ordering numbers in standard form

Compare the powers of $10$ first. A bigger index always means a bigger number (for positive numbers), even if the front number is smaller.

- $3 \times 10^5 > 8 \times 10^4$, because $10^5 > 10^4$.
- $2.1 \times 10^{-2} > 9.9 \times 10^{-3}$, because $-2 > -3$.

If the indices are equal, compare the front numbers: $4.2 \times 10^6 > 3.9 \times 10^6$.

### Calculating with standard form

Use the laws of indices, and keep the front number between $1$ and $10$ at the end.

**Multiplying.** Multiply the front numbers and **add** the powers:

$$(3 \times 10^4) \times (2 \times 10^5) = 6 \times 10^9$$
$$(4 \times 10^3) \times (5 \times 10^{-2}) = 20 \times 10^1 = 2 \times 10^2$$

**Dividing.** Divide the front numbers and **subtract** the powers:

$$(8 \times 10^7) \div (2 \times 10^3) = 4 \times 10^4$$
$$(6 \times 10^4) \div (4 \times 10^{-2}) = 1.5 \times 10^6$$

**A power of a standard-form number.** Square both parts, add the index twice:

$$(3 \times 10^4)^2 = 9 \times 10^8$$

**Adding or subtracting.** This is the one that catches people out. Write both numbers with the **same power of 10** first, then add or subtract the front numbers.

$$2 \times 10^5 + 4 \times 10^4 = 20 \times 10^4 + 4 \times 10^4 = 24 \times 10^4 = 2.4 \times 10^5$$
$$5 \times 10^{-2} - 3 \times 10^{-3} = 50 \times 10^{-3} - 3 \times 10^{-3} = 47 \times 10^{-3} = 4.7 \times 10^{-2}$$

Always finish by adjusting the front number: $24 \times 10^4$ becomes $2.4 \times 10^5$, because $2.4$ is between $1$ and $10$.

### Reading a calculator

A calculator may show a standard-form answer as `3.2E6`, `3.2×10^6` or `3.2 EXP 6`. The `E` means "times ten to the power of". So `3.2E-4` means $3.2 \times 10^{-4}$. Always copy the sign of the index carefully.

### Interpreting standard form in real contexts

Standard form is used for distances, masses and sizes that are very big or very small. You must still give the correct **unit** and choose sensible facts, for example:

- Distance from Earth to the Sun $\approx 1.5 \times 10^8\ \text{km}$.
- Diameter of a hydrogen atom $\approx 1 \times 10^{-10}\ \text{m}$.

When a question gives one quantity in standard form and another in ordinary form, convert them to the same form before comparing or calculating.

## Key terms

| Term | Meaning |
| --- | --- |
| Standard form | A number written as $A \times 10^n$ with $1 \le A < 10$ and $n$ an integer |
| Coefficient | The front number $A$ in standard form |
| Index (power) | The number $n$ showing the power of $10$ |
| Integer | A whole number, positive, negative or zero |
| Ordinary number | A number written in the usual way, not in standard form |
| Scientific notation | Another name for standard form |
| Positive index | $n > 0$; the number is bigger than $10$ |
| Negative index | $n < 0$; the number is between $0$ and $1$ |
| Adjusted front number | Rewriting the answer so that $1 \le A < 10$ |
| Calculator E-notation | Display such as `3.2E-4`, meaning $3.2 \times 10^{-4}$ |

## Worked examples

**Worked example 1 (2 marks).** Write $0.000\,036$ in standard form.

1. Move the decimal point right until the number is between $1$ and $10$: $3.6$.
2. The point moved $5$ places right, so the index is $-5$.
3. Answer: $3.6 \times 10^{-5}$ (**B1** for $3.6$, **B1** for $\times 10^{-5}$; or **M1 A1**).

**Worked example 2 (2 marks).** Work out $(4 \times 10^5) \times (6 \times 10^{-2})$. Give your answer in standard form.

1. Multiply the front numbers: $4 \times 6 = 24$.
2. Add the indices: $5 + (-2) = 3$, so the answer is $24 \times 10^3$.
3. Adjust: $24 \times 10^3 = 2.4 \times 10^4$ (**M1** for $24 \times 10^3$ or correct front/power, **A1** for $2.4 \times 10^4$).

**Worked example 3 (2 marks).** Work out $(7.2 \times 10^8) \div (3 \times 10^5)$. Give your answer in standard form.

1. Divide the front numbers: $7.2 \div 3 = 2.4$.
2. Subtract the indices: $8 - 5 = 3$.
3. Answer: $2.4 \times 10^3$ (**M1** for dividing front numbers and subtracting powers, **A1**).

**Worked example 4 (2 marks).** Work out $(3.5 \times 10^6) + (4 \times 10^5)$. Give your answer in standard form.

1. Make the powers the same: $4 \times 10^5 = 0.4 \times 10^6$.
2. Add the front numbers: $3.5 \times 10^6 + 0.4 \times 10^6 = 3.9 \times 10^6$ (**M1** for converting one term, **A1**).

**Worked example 5 (3 marks).** The mass of one grain of sand is $4 \times 10^{-6}\ \text{kg}$. A bag holds $2.5 \times 10^4$ grains. Work out the total mass of the sand in the bag. Give your answer in standard form in kilograms.

1. Total mass $= (4 \times 10^{-6}) \times (2.5 \times 10^4)$ (**M1** for multiplying).
2. Front numbers: $4 \times 2.5 = 10$. Indices: $-6 + 4 = -2$. So $10 \times 10^{-2} = 0.1$.
3. Adjust to standard form: $1 \times 10^{-1}\ \text{kg}$ (**A1**; **A1** for the unit if not already printed).

## Exam technique and mark-scheme wording

- **Read the form asked for.** "Give your answer in standard form" means the final line must look like $A \times 10^n$ with $1 \le A < 10$. A value such as $24 \times 10^3$ loses the accuracy mark.
- **Common command words:** "Write ... in standard form", "Write ... as an ordinary number", "Work out ... Give your answer in standard form", "Which is larger?", "Give your answer in the form $A \times 10^n$".
- **Mark scheme codes:** **M1** for the method (for example adding the indices when multiplying), **A1** for the standard-form answer, **ft** for follow-through from earlier working. **cao** means correct answer only.
- **Show the front-number step and the power step separately.** This makes your method clear and earns the method mark even if you slip up on one part.
- **Always adjust at the end.** If you get $20 \times 10^9$ or $0.4 \times 10^5$, rewrite it as $2 \times 10^{10}$ or $4 \times 10^4$.
- **Adding or subtracting?** Do not add the indices. Convert the numbers to the same power first, then add or subtract the front numbers.
- **Check the sign of the index.** If the number is less than $1$, the index must be negative; if it is bigger than $10$, the index must be positive.
- **Include units and sensible rounding.** In word problems, give the unit stated in the question. If the question says "correct to 2 significant figures", round only at the end.
- **Calculator display:** copy the index with its sign. `6.8E-3` is $6.8 \times 10^{-3}$, not $6.8 \times 10^3$.

## Common examiner mistakes

- **Wrong front number.** $48 \times 10^5$ is not standard form. Write $4.8 \times 10^6$.
- **Positive index for a small number.** $0.00063 = 6.3 \times 10^{-4}$, not $6.3 \times 10^4$.
- **Moving the point the wrong way.** A negative index on a number bigger than $1$ is a sign you have gone wrong.
- **Adding indices when adding numbers.** Powers are added only when multiplying. For addition, match the powers first.
- **Forgetting to adjust the answer.** Leaving $20 \times 10^1$ or $0.4 \times 10^5$ costs the accuracy mark.
- **Miscounting the decimal places.** Write the original number above your answer and count the moves again.
- **Dropping the minus sign on the index.** Always check whether the ordinary value is less than $1$.
- **Misreading calculator notation.** `4.2E-6` means $4.2 \times 10^{-6}$, not $4.2 \times 10^6$ and not $4.2 \times 10^{-6}$ million.
- **Forgetting the unit** in a real-life problem, for example writing $1 \times 10^{-1}$ when the answer is $1 \times 10^{-1}\ \text{kg}$.

## Self-check quiz

1. Write $7\,200\,000$ in standard form.
2. Write $0.000\,051$ in standard form.
3. Write $6.4 \times 10^{-3}$ as an ordinary number.
4. Work out $(5 \times 10^6) \times (4 \times 10^3)$. Give your answer in standard form.
5. Work out $(9 \times 10^8) \div (3 \times 10^5)$. Give your answer in standard form.
6. Work out $(3.4 \times 10^5) + (6 \times 10^4)$. Give your answer in standard form.
7. Work out $(2 \times 10^3)^2$. Give your answer in standard form.
8. Which is larger, $2.8 \times 10^{-2}$ or $9.5 \times 10^{-3}$? Explain your answer.

```youtube
id: y-ybXWmmSs8
title: Standard Form - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: cxGyZ3Yx9ow
title: Standard Form - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $7.2 \times 10^6$ (2 marks: B1 for $7.2$, B1 for $\times 10^6$).
2. $5.1 \times 10^{-5}$ (2 marks: B1 for $5.1$, B1 for $\times 10^{-5}$).
3. $0.0064$ (the point moves 3 places left). (1 mark)
4. $5 \times 4 = 20$ and $10^{6+3} = 10^9$, so $20 \times 10^9 = 2 \times 10^{10}$. (2 marks: M1 for $20 \times 10^9$, A1 for $2 \times 10^{10}$)
5. $9 \div 3 = 3$ and $10^{8-5} = 10^3$, so $3 \times 10^3$. (2 marks)
6. $6 \times 10^4 = 0.6 \times 10^5$, so $3.4 \times 10^5 + 0.6 \times 10^5 = 4.0 \times 10^5$. (2 marks: M1 for matching powers, A1)
7. $2^2 \times 10^{3 \times 2} = 4 \times 10^6$. (2 marks)
8. $2.8 \times 10^{-2} = 0.028$ and $9.5 \times 10^{-3} = 0.0095$. $2.8 \times 10^{-2}$ is larger because $10^{-2} > 10^{-3}$, so comparing the powers settles it. (1 mark for the choice, 1 mark for the reason)
