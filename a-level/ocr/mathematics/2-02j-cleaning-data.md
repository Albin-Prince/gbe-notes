**Specification:** OCR A Level Mathematics A H240 — 2.02j Cleaning data (Data presentation and interpretation).

## What you need to know

**Cleaning data** means checking a data set for mistakes and deciding what to do with each problem, before you summarise or plot it. Dirty data leads to wrong conclusions: one impossible value can change a mean by a factor of ten.

**Analogy:** before you shop from a handwritten recipe list, you tidy it up: a scribbled "360 eggs" is not a reason to buy 360 eggs, it is a slip to check. Some items are missing, and some are written in the wrong units. You fix the list first, then shop.

### The cleaning cycle

1. **Inspect.** Look at the minimum and maximum of each variable (range check), the number of records, the units, the number of decimal places and any repeated rows.
2. **Identify problems**: missing values; impossible or implausible values (out-of-range, negative times, ages above 120); typing or decimal errors; mixed units or formats (1.75 m and 175 cm; dates written two ways); duplicated records; outliers (see 2.02h).
3. **Decide** for each problem: correct it, remove it, or keep it — and say why.
4. **Record** the decision: how many values were changed or removed and the reason.
5. **Recalculate** the summaries (mean, SD, counts, percentages) and state the effect on the conclusions.

### How to decide: correct, remove or keep

1. **Impossible value** (a 100 m time of 360 s, a mass of 17.5 m, an age of 230): it cannot be right, so it is an **error**. Check the original record. If the true value is known, correct it; if not, remove it and say so.
2. **Plausible extreme value** (a 45-minute journey among 12–19 minute journeys, a record-breaking temperature): it is **valid data**, so keep it, and use resistant summaries (median and IQR) if you need a typical value.
3. **Missing value**: removing the whole record reduces the sample size and may bias the sample if the missing values differ systematically (for example, the absent students may be the ones who were ill). Replacing the missing value with the mean of the rest keeps $n$ the same, leaves the mean unchanged, but **reduces the SD**, because the replacement sits exactly at the mean (see Example 2). Say which choice you made and its effect.
4. **Mixed units or formats**: convert everything to one unit before any calculation. Keep the conversion factor (1 m = 100 cm; 1 kg = 1000 g).
5. **Duplicated records**: find out whether they are two genuine identical events or one record entered twice; remove true duplicates and state how many.

### Effect on the conclusions

- Removing an impossible high value lowers the mean and usually lowers the SD sharply.
- Imputing (replacing) a missing value with the mean leaves the mean unchanged but makes the data look more consistent than it is: the SD shrinks.
- Removing a valid extreme value makes the data look more consistent than it is and understates the real variation.
- Any change to $n$ changes percentages and counts, so recompute them.
- A conclusion must be repeated after cleaning: "after removing the error, the estimated mean time is 11.9 s, not 81.5 s".

The OCR large data set (pre-release spreadsheet) is used throughout the course, and questions on Paper 2 can assume you know its variables, units and cleaning issues. Work with the official spreadsheet rather than memorising values.

## Key terms

| Term | Meaning |
|---|---|
| Data cleaning | Checking and fixing mistakes in a data set before analysis |
| Range check | Comparing each value with a sensible minimum and maximum |
| Impossible value | A value that cannot be true, hence an error |
| Missing value | A record with no value for a variable |
| Imputation | Replacing a missing value with an estimate such as the mean |
| Duplicate record | The same observation entered twice |
| Unit mismatch | Values recorded in different units, e.g. m and cm |
| Valid extreme | An unusual but possible value; keep it |
| Outlier | A value far outside the pattern; check before deciding |
| Large data set | OCR's pre-release spreadsheet studied during the course |

## Worked examples

### Example 1 — an impossible value
100 m sprint times (seconds) recorded: $11.2, 12.4, 360, 11.8, 12.1$. Clean the data and give the corrected mean.
1. 360 s is 6 minutes for 100 m, which is impossible, so it is an error (B1).
2. Check the original record; if it cannot be verified, remove it and record that one value was removed (B1).
3. Original mean $= \frac{407.5}{5} = 81.5$ s, which is nonsense as a sprint time (M1).
4. Cleaned mean $= \frac{11.2+12.4+11.8+12.1}{4} = \frac{47.5}{4} = 11.875 \approx 11.9$ s (M1, A1).
5. Conclusion: one error raised the mean from 11.9 s to 81.5 s, so the cleaned mean is the only sensible summary (B1).

### Example 2 — a missing value
Four students scored $4, 6, 6, 8$ in a test out of 10; the fifth student's score is missing. Compare removing the record with replacing the missing score by the mean.
1. Mean of the four $= \frac{24}{4} = 6$; $\sigma = \sqrt{\frac{16+36+36+64}{4} - 36} = \sqrt{2} = 1.41$ (M1, A1).
2. Replace the missing score by 6: the five values $4, 6, 6, 8, 6$ have the same mean, 6 (A1).
3. New SD: $\sqrt{\frac{16+36+36+64+36}{5} - 36} = \sqrt{\frac{188}{5} - 36} = \sqrt{1.6} = 1.26$ (M1, A1).
4. So imputing the mean keeps the mean but lowers the SD (from 1.41 to 1.26), making the spread look smaller than it is (B1).
5. Removing the record keeps $n = 4$ and SD 1.41, but reduces the sample size and may bias the result if the missing student is atypical (B1).

### Example 3 — mixed units
Five heights are recorded: $1.62$ m, $174$ cm, $1.58$ m, $169$ cm, $1.71$ m. Find the mean height after cleaning.
1. Convert to one unit: 162 cm, 174 cm, 158 cm, 169 cm, 171 cm (M1).
2. Sum $= 162+174+158+169+171 = 834$ cm (M1).
3. Mean $= \frac{834}{5} = 166.8$ cm $= 1.668$ m (A1).
4. Without conversion the sum mixes metres and centimetres and is meaningless (B1).

### Example 4 — an error against a valid extreme
A data set of journey times to work (minutes) is $12, 14, 15, 16, 17, 18, 19, 45$. A student replaces 45 with 15 because "it is an outlier". Critique this.
1. 45 minutes is possible (traffic, a breakdown), so it is a valid extreme, not an error (B1).
2. Replacing it with 15 invents a value that was never recorded and reduces the real variation (B1).
3. Correct treatment: check the original record; if 45 is confirmed, keep it (B1).
4. If a typical value is needed, report the median (16.5 minutes) and IQR (4 minutes), which are resistant to the extreme (B1).

## Exam technique and mark-scheme wording

- Answer in three steps: identify, decide, justify: "360 s is impossible for 100 m, so it is an error and should be removed unless the original record can be checked".
- When asked for the effect, quote the summary before and after: "the mean falls from 81.5 s to 11.9 s". A statement with no values earns at most 1 mark.
- Accept: "remove the record", "the mean is unchanged", "the SD decreases", "the sample size decreases". Do not accept "delete the outlier" for a valid extreme value with no reason.
- When a value is missing, say which choice you made: "omit the record" or "replace with the mean"; then give the effect on $n$, the mean and the SD.
- For unit problems, show the conversion: $174\text{ cm} = 1.74\text{ m}$.
- AO2: make a decision in context. AO3: evaluate the effect of a cleaning decision on the conclusion.

## Common examiner mistakes

1. Deleting any value that looks unusual without checking whether it is possible. Correct: check the original record; keep valid extremes.
2. Saying "the mean stays the same when a value is removed" when it changes. Correct: recompute the mean with the new $n$.
3. Forgetting that replacing a missing value by the mean lowers the SD. Correct: state the effect on both the mean and the SD.
4. Mixing units in a sum (1.62 + 174 = ...). Correct: convert to one unit first.
5. Correcting an impossible value by guessing a new value with no evidence. Correct: check the source; if it cannot be checked, remove the record.
6. Failing to say how many records were removed or changed. Correct: state the number and the reason.
7. Repeating the old conclusion after cleaning. Correct: state the new summaries and rewrite the conclusion.
8. Treating a duplicated record as two genuine events. Correct: check whether the same observation was entered twice.

## Self-check quiz

1. List three kinds of problem a data cleaner looks for.
2. A 100 m sprint is recorded as 9.3 s. Is this an error? Explain.
3. A survey of 20 students has 2 missing replies. A student replaces both missing replies with the mean mark of 18. State the effect on the mean and on the SD.
4. Heights are recorded as 1.65, 1.72, 158, 1.69 (metres and centimetres mixed). Give the cleaned mean in metres.
5. Why should a valid extreme value (for example 45 minutes for a journey) be kept?
6. A data set has one impossible value of 360 s. Before cleaning the mean is 81.5 s; four valid values are 11.2, 12.4, 11.8 and 12.1 s. Give the cleaned mean.
7. A question says "the number of car journeys was recorded for one week in 2019, but the week included a rail strike". What cleaning issue is this? What should be done?

```youtube
id: 9p7YTfcBoO8
title: Calculating Outliers and drawing them on a Box Plot
channel: Maths Genie
```

## Self-check answers

1. Any three of: missing values, impossible values, typing or decimal errors, mixed units, duplicated records, outliers (B1 each).
2. 9.3 s is faster than the world record (9.58 s), so it is almost surely an error (probably 10.3 s or 9.8 s) and must be checked against the original record (B1, B1).
3. The mean is unchanged (the replacement equals the mean) (B1); the SD decreases, because the two replacements sit at the mean, so the data looks more consistent than it is (B1). The sample size is kept at 20 (B1).
4. 165 cm, 172 cm, 158 cm, 169 cm (M1); sum $= 664$ cm (M1); mean $= \frac{664}{4} = 166$ cm $= 1.66$ m (A1).
5. It is possible in context (traffic, weather), so it is genuine data; removing it would understate the real variation and make the data look more consistent than it is (B1, B1).
6. $\frac{11.2+12.4+11.8+12.1}{4} = \frac{47.5}{4} = 11.875 \approx 11.9$ s (M1, A1).
7. The week is untypical: a rail strike changed travel behaviour, so the data is not representative of a normal week (B1). Keep it but report it as an atypical week, or remove the week only if the question asks about normal travel and justify the removal (B1).
