**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DF2.

## What you need to know

### Playing safe

In a two-player zero-sum game (DF1) the pay-off matrix shows the gain to the row player R. R wants the entries to be large; the column player C wants them to be small or negative. Each player chooses without knowing the other's choice, so the natural idea is to play safe: assume the worst and choose the option whose worst outcome is best.

- R's worst outcome in row $i$ is the **row minimum**: the smallest entry in that row.
- R's **play-safe strategy** is the row with the largest row minimum. This largest row minimum is called the **maximin** and is the **lower value** of the game.
- C's worst outcome in column $j$ is the **column maximum**: the largest entry in that column (the most R can win).
- C's **play-safe strategy** is the column with the smallest column maximum. This smallest column maximum is called the **minimax** and is the **upper value** of the game.

**Analogy:** Two people bet on the roll of a die. A cautious player asks "what is the least I can win?" and picks the bet with the best worst case. The other player asks "what is the most I can lose?" and picks the bet with the least worst case. Playing safe means never looking at the best case.

### Why maximin never exceeds minimax

Take any entry $a_{ij}$. It is at least the minimum of its row and at most the maximum of its column, so for every $i$ and $j$,

$$\text{row minimum of row } i \le a_{ij} \le \text{column maximum of column } j.$$

So every row minimum is less than or equal to every column maximum. Taking the largest row minimum and the smallest column maximum keeps the inequality:

$$\text{maximin} \le \text{minimax}.$$

R can guarantee at least the maximin, and C can hold R to at most the minimax.

### Stable solutions and the value of the game

If maximin $=$ minimax $= v$, the game has a **stable solution**. The entry where the play-safe row and the play-safe column meet is called a **saddle point**. It has two properties:

1. It is the **minimum of its row** (so R cannot do better by changing row while C keeps the play-safe column).
2. It is the **maximum of its column** (so C cannot do better by changing column while R keeps the play-safe row).

The number $v$ is the **value of the game**: the expected gain to R per play when both players choose optimally. In a stable game both players use their play-safe pure strategy and the value is an entry of the matrix.

If maximin $<$ minimax, there is **no stable solution** and **no saddle point**. Then pure play-safe strategies are not optimal: the other player can exploit a known pure choice. The players must randomise (mixed strategies, DF5), and the value of the game lies strictly between the maximin and the minimax.

### Method for finding the play-safe strategies and the value

1. Write down the row minimum of every row. The largest is the maximin; its row is R's play-safe strategy.
2. Write down the column maximum of every column. The smallest is the minimax; its column is C's play-safe strategy.
3. Compare the maximin and the minimax.
4. If they are equal, the game is stable. State the saddle point (row, column) and the value $v$. Check that the saddle entry is the smallest in its row and the largest in its column.
5. If maximin $<$ minimax, state that there is no stable solution and that mixed strategies are needed.
6. State the value in words with units, for example "R gains £2 per play on average".

### Useful rules

- Adding a constant $c$ to every entry adds $c$ to the value and does not change the play-safe strategies.
- Multiplying every entry by $k > 0$ multiplies the value by $k$ and does not change the play-safe strategies.
- A stable game with value 0 is called **fair**: neither player is favoured.
- In a stable game, if either player leaves the play-safe strategy alone, the other player cannot gain.

## Key terms

| Term | Meaning |
| --- | --- |
| Row minimum | The smallest entry in a row; R's worst pay-off if that row is played. |
| Column maximum | The largest entry in a column; the most R can win from that column. |
| Play-safe strategy (R) | The row with the largest row minimum. |
| Play-safe strategy (C) | The column with the smallest column maximum. |
| Maximin | The largest row minimum; the lower value of the game. |
| Minimax | The smallest column maximum; the upper value of the game. |
| Stable solution | A game in which the play-safe pure strategies and the value are the answer. |
| Saddle point | An entry that is the minimum of its row and the maximum of its column. |
| Value of the game | The expected gain to the row player per play under optimal play. |
| Unstable game | A game with maximin $<$ minimax and no saddle point; mixed strategies are needed. |
| Fair game | A stable game whose value is 0. |
| Pure strategy | A player chooses one row or column every time, without randomising. |

## Worked examples

### Example 1: a stable game (6 marks)

The pay-off matrix for a game is $A = \begin{pmatrix} 3 & 1 \\ 2 & 0 \end{pmatrix}$ (gains to R). Find the play-safe strategy for each player, the value of the game, and state whether the game is stable.

**Solution:** Row minima: row 1 has $\min(3,1) = 1$; row 2 has $\min(2,0) = 0$ (M1). The maximin is 1, so R's play-safe strategy is row 1 (A1).

Column maxima: column 1 has $\max(3,2) = 3$; column 2 has $\max(1,0) = 1$ (M1). The minimax is 1, so C's play-safe strategy is column 2 (A1).

Maximin $=$ minimax $= 1$, so the game is stable with saddle point (row 1, column 2) (A1). Check: the entry 1 is the smallest in row 1 and the largest in column 2. The value of the game is 1, so R gains 1 per play (A1).

### Example 2: no stable solution (6 marks)

Two shops each choose High or Low prices. The matrix below gives the gain to shop R in hundreds of pounds per week. Find the play-safe strategies, and explain why the game has no stable solution.

$$A = \begin{pmatrix} 5 & -2 \\ 1 & 3 \end{pmatrix}$$

**Solution:** Row minima: row 1 gives $-2$; row 2 gives 1 (M1). The maximin is 1, so R's play-safe strategy is row 2 (A1). Column maxima: column 1 gives 5; column 2 gives 3 (M1). The minimax is 3, so C's play-safe strategy is column 2 (A1).

Since maximin $1 <$ minimax $3$, there is no saddle point and no stable solution (A1). If R always plays row 2, C can choose column 2 and hold R to 3; if C always plays column 2, R can choose row 1 and gain 5. Each player can exploit the other's pure choice, so both should randomise and the value is between 1 and 3 (A1).

### Example 3: a three-by-three game (5 marks)

Find the play-safe strategies and the value of the game with pay-off matrix

$$A = \begin{pmatrix} 4 & 1 & 5 \\ 2 & 2 & 3 \\ 3 & 0 & 2 \end{pmatrix}.$$

**Solution:** Row minima: row 1 gives 1; row 2 gives 2; row 3 gives 0 (M1). Maximin $= 2$ at row 2 (A1).

Column maxima: column 1 gives $\max(4,2,3) = 4$; column 2 gives $\max(1,2,0) = 2$; column 3 gives $\max(5,3,2) = 5$ (M1). Minimax $= 2$ at column 2.

Maximin $=$ minimax $= 2$, so the game is stable with saddle point (row 2, column 2) and value 2 (A1). The entry 2 is the smallest in row 2 and the largest in column 2 (A1).

### Example 4: shifting a stable game (4 marks)

The game in Example 1 is changed by adding 2 to every entry: $A' = \begin{pmatrix} 5 & 3 \\ 4 & 2 \end{pmatrix}$. Find its play-safe strategies and value, and compare with Example 1.

**Solution:** Row minima: 3 and 2, so maximin $= 3$ at row 1 (A1). Column maxima: 5 and 3, so minimax $= 3$ at column 2 (A1). The game is stable with saddle point (row 1, column 2).

The value is 3, which equals the old value $1 + 2$ (A1), and the play-safe strategies are the same rows and columns as in Example 1 (A1). Adding a constant shifts the value but changes no comparisons between entries.

## Exam technique and mark-scheme wording

- Show the row minima and column maxima explicitly in a small table or list. The method marks are for these lists, so do not write only the final answer.
- Name the strategies: "the row player's play-safe strategy is row 2"; "the column player's play-safe strategy is column 2".
- Always compare the maximin and minimax and state the conclusion in words: "maximin $=$ minimax, so the game is stable", or "maximin $<$ minimax, so there is no saddle point".
- State the value with its units and meaning: "the value is 2, so R gains £2 per play on average".
- When the game is stable, verify the saddle point: "entry 1 is the minimum of its row and the maximum of its column".
- For an unstable game, do not invent a pure value. State that mixed strategies are needed and that the value lies between the maximin and minimax.
- Use the shifting rule to check or simplify: for example state that the value goes up by 2 when 2 is added to every entry.

## Common examiner mistakes

1. Swapping maximin and minimax. R finds the row with the largest row minimum; C finds the column with the smallest column maximum.
2. Taking row maxima or column minima. R looks at the worst (smallest) entry in a row; C looks at the worst (largest) entry in a column.
3. Declaring a value for an unstable game. If maximin $<$ minimax, there is no saddle point and no pure value.
4. Calling the value of the game the sum of the maximin and minimax, or their difference.
5. Calling an entry a saddle point when it is only the largest in its row or the smallest in its column. It must be the smallest in its row and the largest in its column.
6. Forgetting units or context in the value: state whether it is a gain or a loss to R, and per play or per week.
7. Claiming that adding a constant changes which strategies are play-safe. It changes only the value.
8. Thinking a stable game means both players get the same amount. Stability means neither can improve by changing alone; in a zero-sum game the value is a gain to one player and a loss to the other.

## Self-check quiz

1. Define the play-safe strategy of the row player.
2. For $A = \begin{pmatrix} 2 & 5 \\ 4 & 1 \end{pmatrix}$, find the maximin and the row play-safe strategy.
3. For the same matrix, find the minimax and the column play-safe strategy. Is the game stable?
4. What is a saddle point?
5. Find the value of the game with pay-off matrix $\begin{pmatrix} 7 & 3 \\ 4 & 1 \end{pmatrix}$.
6. In a stable game, the row player changes to a different row while the column player keeps the play-safe column. What can happen to R's pay-off?
7. A stable game has value 0. What name is given to such a game?
8. Every entry of a game with value 2.5 is increased by 10. State the new value and say whether the play-safe strategies change.

## Self-check answers

1. The row with the largest row minimum (the maximin row); it guarantees R at least that amount. (1 mark)
2. Row minima: $\min(2,5) = 2$ and $\min(4,1) = 1$; maximin $= 2$, at row 1. (M1 A1)
3. Column maxima: $\max(2,4) = 4$ and $\max(5,1) = 5$; minimax $= 4$, at column 1. Since $2 \ne 4$ (maximin $<$ minimax) the game is not stable; there is no saddle point. (M1 A1 A1)
4. An entry of the matrix that is the smallest in its row and the largest in its column. (1 mark)
5. Row minima: 3 and 1, so maximin $= 3$ at row 1. Column maxima: 7 and 3, so minimax $= 3$ at column 2. They are equal, so the game is stable with saddle point (row 1, column 2) and value 3. (M1 A1 A1)
6. R's pay-off cannot increase: every entry in the play-safe column is at most the column maximum, which equals the value $v$. So the new entry is at most $v$. (1 mark)
7. A fair game. (1 mark)
8. The new value is $2.5 + 10 = 12.5$. The play-safe strategies do not change, because adding 10 to every entry keeps the order of the row minima and of the column maxima. (M1 A1)
