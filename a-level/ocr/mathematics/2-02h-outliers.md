**Specification:** OCR A Level Mathematics A H240 — 2.02h Outliers (Data presentation and interpretation).

## What you need to know

An **outlier** is a value that lies far outside the general pattern of the rest of the data. Outliers matter because a single extreme value can move the mean and the standard deviation a long way, and because an extreme value may be a clue that the data contains a mistake.

**Analogy:** one fish swimming far outside the shoal could be a shark that strayed into the net (a mistake in the data) or a record-sized fish (a real, unusual value). You must check which one it is before you decide what to do.

### Suggesting outliers: two rules

A value is a **possible outlier** if it satisfies either of these rules.

1. **IQR rule.** More than $1.5\times IQR$ beyond the nearer quartile. In symbols, an outlier is a value

$$x < Q_1 - 1.5\times IQR \qquad \text{or} \qquad x > Q_3 + 1.5\times IQR$$

where $Q_1$ is the lower quartile, $Q_3$ is the upper quartile and $IQR = Q_3 - Q_1$. The two cut-off values are called the **fences** (or limits). Values between the fences are not outliers.

2. **SD rule.** More than 2 standard deviations from the mean:

$$|x - \bar x| > 2\sigma$$

so outliers lie below $\bar x - 2\sigma$ or above $\bar x + 2\sigma$. Here $\bar x$ is the mean and $\sigma$ is the standard deviation (see 2.02g). Some textbooks also call a value more than $3\sigma$ from the mean an outlier; OCR's wording is 2 standard deviations, so use that unless told otherwise.

Both rules are guidelines, not laws: a value flagged by one rule is a candidate for checking. On a box plot an outlier is drawn as a separate point beyond a whisker; on a scatter diagram it is a point far from the trend of the other points.

### Is the outlier valid data or an error?

Ask two questions:

1. **Is it possible?** A 100 m sprint time of 360 s (6 minutes) or a person's age of 230 years is impossible, so it is almost surely a recording or typing error.
2. **Is it plausible in context?** A journey time of 45 minutes among 12–19 minute journeys is possible (roadworks, a breakdown). It is a genuine extreme value, so do not delete it just because it is unusual.

If the value is an **error**, find the original record and correct it; if you cannot verify it, remove it and say that you removed it. If the value is **valid**, keep it, and if you report a typical value use the median and IQR (which are resistant) rather than the mean and SD.

### What an outlier does to the summaries

1. The **mean** and **SD** are pulled towards the outlier; the **range** is set by the outlier.
2. The **median**, **quartiles** and **IQR** barely move.
3. Removing a valid extreme value makes the data look more consistent than it really is, so any removal must be justified.
4. An extreme value can hide itself: it inflates $\sigma$, so the limit $\bar x + 2\sigma$ grows and the same value may no longer be flagged. That is why the IQR rule is checked first.

## Key terms

| Term | Meaning |
|---|---|
| Outlier | A value far outside the main pattern of the data |
| Candidate outlier | A value flagged by an outlier rule, to be checked |
| IQR rule | Outlier if more than $1.5\times IQR$ beyond $Q_1$ or $Q_3$ |
| Fence (limit) | Cut-off value such as $Q_3 + 1.5\times IQR$ |
| SD rule | Outlier if more than 2 standard deviations from the mean |
| Valid extreme | A possible, genuine unusual value (keep it) |
| Error | A value that cannot be correct (correct or remove it) |
| Resistant summary | Median and IQR, hardly changed by an outlier |
| Masking | An outlier inflates the SD and so hides itself from the SD rule |

## Worked examples

### Example 1 — the IQR rule
A data set has $Q_1 = 10$, $Q_3 = 20$. Find the fences and state which values would be outliers.
1. $IQR = 20 - 10 = 10$ (M1, A1).
2. $1.5\times IQR = 15$ (M1).
3. Lower fence $= 10 - 15 = -5$; upper fence $= 20 + 15 = 35$ (M1, A1).
4. Any value below $-5$ or above 35 is a possible outlier (B1). For example, 40 is an outlier; 33 is not.

### Example 2 — the SD rule
A set of masses has mean 40 g and standard deviation 3.5 g. A mass of 48 g is recorded. Is it an outlier by the SD rule?
1. Two standard deviations $= 2\times 3.5 = 7$ g (M1).
2. Limits: $\bar x - 7 = 33$ g and $\bar x + 7 = 47$ g (A1).
3. $48$ g is above 47 g, so it is more than 2 standard deviations from the mean (M1, A1).
4. Number of SDs from the mean: $\frac{48-40}{3.5} = 2.29$ (A1), which is greater than 2, so 48 g is a possible outlier (B1).

### Example 3 — a list with one extreme value
The values $12, 14, 15, 16, 17, 18, 19, 45$ are recorded. Test 45 using the IQR rule, and compare the mean and SD with and without it.
1. Lower half $12, 14, 15, 16$ gives $Q_1 = \frac{14+15}{2} = 14.5$ (M1, A1).
2. Upper half $17, 18, 19, 45$ gives $Q_3 = \frac{18+19}{2} = 18.5$ (A1).
3. $IQR = 18.5 - 14.5 = 4$, so the upper fence is $18.5 + 1.5\times 4 = 24.5$ (M1, A1). Since $45 > 24.5$, 45 is an outlier (B1).
4. With 45: sum $= 156$, $n = 8$, mean $= 19.5$; $\sum x^2 = 3820$, so $\sigma = \sqrt{\frac{3820}{8} - 19.5^2} = \sqrt{97.25} = 9.86$ (M1, A1).
5. Without 45: sum $= 111$, $n = 7$, mean $= 15.9$ (3 s.f.); $\sum x^2 = 1795$, so $\sigma = \sqrt{\frac{1795}{7} - 15.857^2} = \sqrt{4.98} = 2.23$ (M1, A1).
6. One value changes the mean from 15.9 to 19.5 and the SD from 2.23 to 9.86, so a single outlier can dominate the mean and SD (B1).

### Example 4 — error or valid value?
In Example 3 the values are journey times in minutes to a school. A student wants to delete 45. Advise the student.
1. 45 minutes is physically possible; it is not an impossible value (B1).
2. It could be a real delay (traffic, a missed bus), so it is a valid extreme unless the original record shows a mistake (B1).
3. Do not delete it silently. Check the original record; if it is correct, keep it and report the median (16.5) and IQR (4), which are not affected by it (B1, B1).

## Exam technique and mark-scheme wording

- Show the rule with numbers: "$Q_3 + 1.5\times IQR = 18.5 + 6 = 24.5$, and $45 > 24.5$, so 45 is an outlier". The fence calculation earns M1 and A1; the comparison earns the conclusion mark.
- For the SD rule, show $\bar x \pm 2\sigma$ explicitly, or show $\frac{|x-\bar x|}{\sigma} > 2$.
- If asked whether an outlier "should be removed", answer with a reason: "No — 45 minutes is possible in heavy traffic, so it is valid data; check the original record first." Accept a decision either way only with a context-based reason.
- If asked for the effect of removing an outlier, quote what happens to the mean and SD ("the mean falls from 19.5 to 15.9 minutes and the SD falls from 9.86 to 2.23 minutes") and state that the spread is no longer exaggerated.
- Use "possible" or "candidate" outlier when a rule flags a value; use "outlier" once you have confirmed it.
- AO2: interpret an outlier in context. AO3: decide whether an outlier is an error and justify the action.

## Common examiner mistakes

1. Using the range or the SD instead of the IQR in the IQR rule. Correct: IQR $= Q_3 - Q_1$.
2. Subtracting $1.5\times IQR$ from $Q_3$ instead of from $Q_1$. Correct: lower fence $= Q_1 - 1.5\times IQR$, upper fence $= Q_3 + 1.5\times IQR$.
3. Saying "any extreme value should be deleted". Correct: check whether it is possible; keep valid extremes and remove only errors.
4. Using $1.5\sigma$ or $2\times IQR$ from the mean. Correct: $1.5\times IQR$ from the quartiles; 2 SD from the mean.
5. Quoting an outlier without showing the limit it is compared with. Correct: show the fence or the $\bar x \pm 2\sigma$ limits.
6. Reporting the mean after removing a valid extreme without saying that the data now looks less spread out. Correct: comment on the effect on the summaries.
7. Calling a value with $\frac{|x-\bar x|}{\sigma} = 1.9$ an outlier. Correct: it is within 2 standard deviations, so it is not flagged by the SD rule.
8. Forgetting units or context in the conclusion. Correct: "45 minutes is an outlier" not "45 is an outlier".

## Self-check quiz

1. State the two outlier rules.
2. A data set has $Q_1 = 22$, $Q_3 = 34$. Find the fences and decide whether 50 is an outlier.
3. A set has mean 60 kg and SD 4 kg. Is a value of 52 kg an outlier by the SD rule? Show your working.
4. A value lies 1.8 standard deviations from the mean. Is it an outlier by OCR's SD rule?
5. Why is the IQR rule usually safer than the SD rule when an outlier is present?
6. A school records journey times of 8, 9, 10, 11, 12 and 70 minutes. A teacher removes 70. Give one effect on the mean and one on the SD.
7. A recorded height is 17.5 m for a student. Is this an outlier question or an error question? Explain.

```youtube
id: rvrJenFJhbs
title: Outliers, Box Plots and Cumulative Frequency - Year 1 Statistics [A-level]
channel: 1st Class Maths
```

## Self-check answers

1. IQR rule: $x < Q_1 - 1.5\times IQR$ or $x > Q_3 + 1.5\times IQR$ (B1). SD rule: $|x-\bar x| > 2\sigma$ (B1).
2. $IQR = 34 - 22 = 12$; $1.5\times IQR = 18$ (M1); lower fence $= 22 - 18 = 4$, upper fence $= 34 + 18 = 52$ (A1, A1). Since $50 < 52$, 50 is not an outlier (A1).
3. $2\sigma = 8$, so the limits are $60 - 8 = 52$ kg and $60 + 8 = 68$ kg (M1, A1). 52 kg is exactly on the limit, not beyond it, so it is not an outlier by the SD rule (A1) (some mark schemes accept "on the limit").
4. No. 1.8 is less than 2, so it is within 2 standard deviations (B1).
5. Quartiles barely move when an outlier is added, so the IQR fence stays stable (B1). An outlier inflates the SD, which widens $\bar x \pm 2\sigma$ and can hide the outlier (B1).
6. Mean: falls from $\frac{120}{6} = 20$ minutes to $\frac{50}{5} = 10$ minutes (B1). SD: falls from $\sqrt{\frac{5410}{6} - 20^2} = 22.4$ minutes to $\sqrt{\frac{510}{5} - 10^2} = \sqrt2 = 1.41$ minutes (B1). Quote the values in minutes.
7. Error question: 17.5 m is impossible for a student's height (B1), so it is not a valid extreme value but a mistake (probably 1.75 m or 175 cm) to be checked and corrected (B1).
