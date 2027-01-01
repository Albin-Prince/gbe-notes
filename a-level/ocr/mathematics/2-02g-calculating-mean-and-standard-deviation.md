**Specification:** OCR A Level Mathematics A H240 — 2.02g Calculating mean and standard deviation (Data presentation and interpretation).

## What you need to know

The mean and the standard deviation (SD) are the two numbers most often used together to describe a set of measurements. This note shows how to calculate them from raw data, from summary totals and from a grouped frequency table.

**Analogy:** the SD is the typical distance each person stands from the average height of the group. If you just average the distances, the gaps above the mean and below the mean cancel out, so you first square each gap to make them all positive, average the squares, and take the square root to get back to metres.

### The mean from raw data

$$\bar x = \frac{\sum x}{n}$$

$\bar x$ is the mean, $\sum x$ is the sum of all values, $n$ is the number of values. In words: **add the values, divide by how many.**

For two groups of sizes $n_1$ and $n_2$ with means $\bar x_1$ and $\bar x_2$, the combined mean is

$$\bar x = \frac{n_1\bar x_1 + n_2\bar x_2}{n_1+n_2}$$

because the total of all values is $n_1\bar x_1 + n_2\bar x_2$ and the total count is $n_1+n_2$.

### The standard deviation: two forms

1. **Deviation form**: subtract the mean from every value, square each result, average the squares, take the square root.

$$\sigma = \sqrt{\frac{\sum (x-\bar x)^2}{n}}$$

2. **Equivalent raw form**: square every value, average, subtract the square of the mean, take the square root.

$$\sigma = \sqrt{\frac{\sum x^2}{n} - \bar x^2}$$

The two forms are the same because $\sum (x-\bar x)^2 = \sum x^2 - n\bar x^2$: expand $(x-\bar x)^2 = x^2 - 2x\bar x + \bar x^2$ and use $\sum x = n\bar x$. The **variance** is $\sigma^2$; the SD is $\sigma$. OCR divides by $n$ (the population form); divide by $n-1$ only if a question tells you to.

The raw form is faster on a calculator because you never subtract the mean until the end. The danger is that $\frac{\sum x^2}{n}$ and $\bar x^2$ are often close together, so any rounding of $\bar x$ is magnified. Keep the exact mean, or use the deviation form, or store $\bar x$ in a calculator.

### Numbered method for a list of values

1. Make a table with columns $x$, $x^2$ (and, if you use the deviation form, $x-\bar x$ and $(x-\bar x)^2$).
2. Find $n$ and $\sum x$; compute $\bar x = \frac{\sum x}{n}$.
3. Find $\sum x^2$ (or $\sum (x-\bar x)^2$).
4. Split the sums: $\sigma = \sqrt{\frac{\sum x^2}{n} - \bar x^2}$.
5. Round the SD to 3 significant figures unless told otherwise, and give the units.

You can also check with a calculator's statistics mode: enter the values, read off the mean and the SD with denominator $n$ (labelled $\sigma x$ on most calculators).

### Grouped data: midpoints and estimates

In a grouped frequency table you no longer know each value, only the class it lies in. Each class is represented by its **midpoint** $x$ (the mean of the class boundaries), with frequency $f$. Then

$$\bar x \approx \frac{\sum fx}{\sum f}, \qquad \sigma \approx \sqrt{\frac{\sum fx^2}{\sum f} - \bar x^2}$$

where $\sum fx$ means multiply each midpoint by its frequency and add, and $\sum f = n$ is the total frequency. The results are **estimates**, because every value in a class is assumed to sit at the midpoint. Midpoints assume the data is evenly spread inside each class, which is why the answers are written as approximate ("estimated mean").

### Coding: a fast shortcut

If every value is coded by $y = \frac{x-a}{b}$, then

$$x = a + by, \qquad \bar x = a + b\bar y, \qquad \sigma_x = |b|\sigma_y$$

Adding a constant $a$ shifts the mean by $a$ but does not change the spread; multiplying by $b$ multiplies the SD by $|b|$. So work in easy numbers, then convert back.

## Key terms

| Term | Meaning |
|---|---|
| $\sum x$ | Sum of all data values |
| $n$ | Number of values (or total frequency) |
| $\bar x$ | Mean, $\frac{\sum x}{n}$ |
| $\sum x^2$ | Sum of the squares of all values |
| Deviation | $x-\bar x$, how far one value is from the mean |
| Variance $\sigma^2$ | Mean of the squared deviations |
| Standard deviation $\sigma$ | Square root of the variance; same units as the data |
| Root mean square deviation | Another name for the SD, showing how it is built |
| Midpoint | Middle of a class interval, used to represent the class |
| Estimated mean | Mean of a grouped table found from midpoints |
| Coding | Replacing $x$ by $y=\frac{x-a}{b}$ to simplify the numbers |
| Combined mean | Mean of two groups merged: $\frac{n_1\bar x_1+n_2\bar x_2}{n_1+n_2}$ |

## Worked examples

### Example 1 — raw form on a small set
Find the mean and SD of $2, 4, 6, 8$.
1. $n = 4$, $\sum x = 2+4+6+8 = 20$, so $\bar x = \frac{20}{4} = 5$ (M1, A1).
2. $\sum x^2 = 4+16+36+64 = 120$ (M1).
3. $\frac{\sum x^2}{n} - \bar x^2 = \frac{120}{4} - 25 = 30 - 25 = 5$ (M1, A1).
4. $\sigma = \sqrt{5} = 2.24$ (3 s.f.) (A1).

Check with the deviation form: deviations $-3, -1, 1, 3$; squares $9, 1, 1, 9$; sum 20; $\frac{20}{4}=5$; $\sqrt5 = 2.24$.

### Example 2 — a larger list
For $3, 5, 6, 8, 9, 11$, find the mean and SD.
1. $n = 6$, $\sum x = 42$, so $\bar x = 7$ (M1, A1).
2. $\sum x^2 = 9+25+36+64+81+121 = 336$ (M1).
3. $\frac{336}{6} - 7^2 = 56 - 49 = 7$ (M1, A1).
4. $\sigma = \sqrt7 = 2.65$ (3 s.f.) (A1).

### Example 3 — grouped data (estimated mean and SD)
| Mass $m$ (g) | $0\le m<10$ | $10\le m<20$ | $20\le m<30$ | $30\le m<40$ |
|---|---|---|---|---|
| Frequency $f$ | 4 | 7 | 6 | 3 |

1. Midpoints: 4.5, 14.5, 24.5, 34.5 (M1).
2. $\sum f = 4+7+6+3 = 20$ (A1).
3. $\sum fx = 4(4.5)+7(14.5)+6(24.5)+3(34.5) = 18+101.5+147+103.5 = 370$ (M1).
4. Estimated mean $= \frac{370}{20} = 18.5$ g (A1).
5. $\sum fx^2 = 4(20.25)+7(210.25)+6(600.25)+3(1190.25) = 81+1471.75+3601.5+3570.75 = 8725$ (M1).
6. Variance $\approx \frac{8725}{20} - 18.5^2 = 436.25 - 342.25 = 94$ (M1, A1).
7. Estimated SD $= \sqrt{94} = 9.70$ g (3 s.f.) (A1).
8. These are estimates because each mass in a class is assumed to be at the midpoint (B1).

### Example 4 — working back from the SD
A set of 8 values has mean 15 and SD 4. Find $\sum x$ and $\sum x^2$.
1. $\sum x = n\bar x = 8\times 15 = 120$ (M1, A1).
2. $\sigma^2 = \frac{\sum x^2}{n} - \bar x^2$ gives $16 = \frac{\sum x^2}{8} - 225$ (M1).
3. $\frac{\sum x^2}{8} = 241$, so $\sum x^2 = 8\times 241 = 1928$ (M1, A1).

## Exam technique and mark-scheme wording

- Show the sums ($\sum x$, $\sum x^2$ or $\sum fx$, $\sum fx^2$) before the final answer: the sums earn M marks, the SD value earns the A mark.
- Always state the units: "mean 18.5 g, SD 9.70 g". For grouped data use the word **estimate**: "the estimated mean mass is 18.5 g".
- Write SD to 3 significant figures unless told otherwise; keep full calculator accuracy in all working. If the question says "give your answer to 1 decimal place", still use the unrounded value in later parts.
- "Using $y=\frac{x-a}{b}$" questions expect you to find $\bar y$ and $\sigma_y$ first, then convert with $\bar x = a+b\bar y$ and $\sigma_x = |b|\sigma_y$; a correct SD from the coded data earns M1 and the conversion earns A1.
- If a value of $\sigma$ comes out negative under a square root, you have made an arithmetic slip (often subtracting the wrong way round): $\frac{\sum x^2}{n}$ must be at least $\bar x^2$.
- AO2: interpreting the mean and SD in context; AO3: judging whether a grouped estimate is trustworthy.

## Common examiner mistakes

1. Forgetting to square the mean when using $\frac{\sum x^2}{n} - \bar x^2$, or subtracting in the wrong order. Correct: $\bar x^2$ is squared and taken away from $\frac{\sum x^2}{n}$.
2. Rounding $\bar x$ to 2 decimal places before squaring. Correct: use the exact mean or the calculator's stored value.
3. Using class widths or lower bounds instead of midpoints. Correct: midpoint $=\frac{\text{lower}+\text{upper}}{2}$.
4. Giving a grouped mean without saying it is an estimate. Correct: "estimated mean", with the reason that midpoints represent the classes.
5. Dividing by $n-1$ when OCR's formula divides by $n$. Correct: OCR uses $n$ unless the question states otherwise.
6. Mixing units, for example class midpoints in metres with one boundary in centimetres. Correct: convert all to one unit first.
7. Writing the SD with squared units. Correct: SD has the units of the data; variance has squared units.
8. Stopping at the variance. Correct: the SD is the square root of the variance.

## Self-check quiz

1. Find the mean and SD of $2, 3, 5, 6, 9$.
2. A set of 12 values has $\sum x = 96$ and $\sum x^2 = 820$. Find the mean and the SD.
3. Explain why a mean from a grouped frequency table is an estimate.
4. Twenty values have mean 8 and SD 2. Each value is multiplied by 3 and then 5 is added. Find the new mean and the new SD.
5. A set of 5 values has SD 0. What must the values be?
6. A set of 6 values has mean 10 and $\sum x^2 = 640$. Find the variance and the SD.
7. Ten values have $\sum x = 70$. Each value is increased by 4. Find the new mean.

```youtube
id: oLX8lSadLjk
title: Variance and Standard Deviation - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. $\sum x = 25$, $n = 5$, mean $= 5$ (M1, A1); $\sum x^2 = 4+9+25+36+81 = 155$ (M1); $\frac{155}{5} - 25 = 31 - 25 = 6$ (M1, A1); SD $= \sqrt6 = 2.45$ (3 s.f.) (A1).
2. Mean $= \frac{96}{12} = 8$ (M1, A1); $\frac{820}{12} - 8^2 = 68.333\ldots - 64 = 4.333\ldots$ (M1); SD $= \sqrt{4.333\ldots} = 2.08$ (3 s.f.) (A1).
3. Every value in a class is replaced by its midpoint, so the spread inside each class is lost; the answer is approximate (B1).
4. New mean $= 3\times 8 + 5 = 29$ (M1, A1); new SD $= 3\times 2 = 6$ (the $+5$ does not change the spread) (M1, A1).
5. SD 0 means every squared deviation is 0, so every value equals the mean; with no mean given, you can only say that all five values are identical (B1).
6. Variance $= \frac{640}{6} - 10^2 = 106.667 - 100 = 6.667$ (3 s.f.) (M1, A1); SD $= \sqrt{6.667} = 2.58$ (3 s.f.) (A1).
7. Old mean $= \frac{70}{10} = 7$ (M1); new mean $= 7 + 4 = 11$ (A1), because adding 4 to every value adds 4 to the mean (B1).
