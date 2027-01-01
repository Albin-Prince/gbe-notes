**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DF3.

## What you need to know

### The question this note answers

A **zero-sum game** has two players: the row player R chooses a row, the column player C chooses a column, and the entry where their choices meet is R's gain (and C's loss). R wants a large entry, C wants a small entry. In DF1 and DF2 you met the two play-safe values:

- the **maximin** is the largest row minimum: the most R can guarantee by playing one row;
- the **minimax** is the smallest column maximum: the most C can allow R by playing one column.

This note answers one question: **does the game have a stable solution?** A stable solution exists when the two play-safe values are equal. The players then use single (pure) strategies, and nobody can gain by changing alone.

**Analogy:** Imagine two neighbours each park on one of two sides of a shared drive. "Stable" means they have settled on opposite sides: if either one moves on their own, they get a worse outcome. "Unstable" means they keep wanting to move because each side wants to copy or avoid the other's last choice.

### Fact 1: maximin never exceeds minimax

For every row $i$ and every column $j$, the entry $a_{ij}$ satisfies

$$\text{row minimum of row } i \le a_{ij} \le \text{column maximum of column } j.$$

So every row minimum is less than or equal to every column maximum. Taking the largest one on the left and the smallest one on the right keeps the inequality:

$$\text{maximin} \le \text{minimax}.$$

In words: R cannot guarantee more than C is willing to allow.

### Fact 2: when a stable solution exists

A **stable solution** exists if and only if

$$\text{maximin} = \text{minimax} = v.$$

Then:

1. the play-safe row and the play-safe column meet at an entry equal to $v$;
2. that entry is the **smallest in its row** and the **largest in its column** (it is a **saddle point**);
3. neither player can improve by changing alone, so the pair of play-safe strategies is the optimal solution;
4. $v$ is the **value of the game**: R's gain per play when both play well.

So to **prove that a stable solution exists**, list the row minima, list the column maxima, show the two values are equal, and state the saddle point and the value.

### Fact 3: when no stable solution exists

If

$$\text{maximin} < \text{minimax},$$

then no entry is both the smallest in its row and the largest in its column. So there is **no saddle point** and **no stable solution** made of pure strategies.

Why does this matter? If R always plays one row, C can pick the column that hurts R most; if C always plays one column, R can pick the row that gains most. Each player can exploit a known pure choice. The players must randomise (**mixed strategies**, DF5), and the value of the game then lies strictly between the maximin and the minimax:

$$\text{maximin} < v < \text{minimax}.$$

A quick way to see there is no stable solution is the **best-reply check**: for each cell, ask "would R change row if C stayed here, or would C change column if R stayed here?" If every cell has an unhappy player, there is no saddle point.

### Fact 4: properties of stable games

- **Several saddle points.** All saddle points of a game have the same value $v$. If $(i,j)$ and $(k,l)$ are both saddle points with $i \ne k$ and $j \ne l$, then the other two corners $a_{il}$ and $a_{kj}$ are also saddle points equal to $v$. Reason: $a_{il} \ge$ row minimum of row $i = v$, and $a_{il} \le$ column maximum of column $l = v$.
- **Several play-safe strategies.** A player may have more than one play-safe row (or column) when two rows tie for the largest minimum. Then each is optimal, and any mixture of those rows is also optimal, because both guarantee $v$.
- **Fair game.** A stable game with value $0$ is called fair: neither player is favoured.
- **Shifting and scaling.** Adding a constant $c$ to every entry adds $c$ to the value and keeps the game stable or unstable as before. Multiplying every entry by $k > 0$ multiplies the value by $k$ and also does not change stability.
- **Units.** If entries are gains in hundreds of pounds per week, the value is in those units too. State the units and say "gain to R".

### Method: test a game for a stable solution

1. Write down the **row minimum** of every row.
2. Take the **largest** row minimum: this is the maximin, and its row is R's play-safe strategy.
3. Write down the **column maximum** of every column.
4. Take the **smallest** column maximum: this is the minimax, and its column is C's play-safe strategy.
5. Compare them. If maximin $=$ minimax $= v$, the game is **stable**: state the saddle point (row, column), the value $v$, and check that the saddle entry is the smallest in its row and largest in its column. If maximin $<$ minimax, the game has **no stable solution**: state this, give both values, and say that mixed strategies are needed.
6. State the value in words with its units.

## Key terms

| Term | Meaning |
| --- | --- |
| Zero-sum game | A two-player game where R's gain equals C's loss, shown by a pay-off matrix. |
| Row minimum | The smallest entry in a row: R's worst pay-off if that row is chosen. |
| Column maximum | The largest entry in a column: the most R can gain from that column. |
| Maximin | The largest row minimum; R's guaranteed amount; the lower value of the game. |
| Minimax | The smallest column maximum; C's upper bound; the upper value of the game. |
| Play-safe strategy | The pure row (for R) or column (for C) that gives the maximin or minimax. |
| Saddle point | An entry that is the smallest in its row and the largest in its column. |
| Stable solution | A game with maximin $=$ minimax: the play-safe strategies and the value solve it. |
| Unstable game | A game with maximin $<$ minimax: no saddle point, so mixed strategies are needed. |
| Value of the game | R's expected gain per play when both players choose optimally. |
| Best reply | The strategy a player would choose if the other player's choice were known. |
| Pure strategy | Choosing one row or column every time, with no randomising. |
| Fair game | A stable game with value $0$. |

## Worked examples

### Example 1: a stable game with two saddle points (6 marks)

The pay-off matrix for a zero-sum game is

$$A = \begin{pmatrix} 3 & 2 & 4 \\ 2 & 1 & 3 \\ 4 & 2 & 5 \end{pmatrix}.$$

Show that the game has a stable solution. Find the play-safe strategies and the value of the game.

**Solution:** Row minima: row 1 has $\min(3,2,4)=2$; row 2 has $\min(2,1,3)=1$; row 3 has $\min(4,2,5)=2$ (M1). The largest row minimum is $2$, so the maximin is $2$ and R's play-safe strategies are row 1 and row 3 (A1).

Column maxima: column 1 has $\max(3,2,4)=4$; column 2 has $\max(2,1,2)=2$; column 3 has $\max(4,3,5)=5$ (M1). The smallest column maximum is $2$, so the minimax is $2$ and C's play-safe strategy is column 2 (A1).

Maximin $=$ minimax $=2$, so the game has a stable solution (A1). The saddle points are $(1,2)$ and $(3,2)$: the entry $2$ is the smallest in row 1 and in row 3, and the largest in column 2. Either play-safe row gives the same value, so R may use row 1, row 3, or any mix of them; the value of the game is $2$ (A1).

### Example 2: a game with no stable solution (5 marks)

The pay-off matrix of a game is

$$A = \begin{pmatrix} 1 & 4 \\ 3 & 2 \end{pmatrix}.$$

Show that the game has no stable solution.

**Solution:** Row minima: row 1 gives $1$; row 2 gives $2$ (M1). The maximin is $2$, at row 2 (A1). Column maxima: column 1 gives $3$; column 2 gives $4$ (M1). The minimax is $3$, at column 1 (A1).

Since maximin $2 <$ minimax $3$, the game has no saddle point and no stable solution (A1). Check with best replies: if R plays row 1, C answers with column 1 (pay-off 1); if R plays row 2, C answers with column 2 (pay-off 2). If C plays column 1, R answers with row 2 (pay-off 3); if C plays column 2, R answers with row 1 (pay-off 4). No cell has both players content, so the players must randomise.

### Example 3: a worded game (4 marks)

Two cafés, R and C, each choose a price: High or Low. The entries show R's weekly gain in hundreds of pounds.

$$A = \begin{pmatrix} 2 & 5 \\ 4 & 1 \end{pmatrix}, \qquad \text{rows: R High, R Low; columns: C High, C Low.}$$

Show that the game has no stable solution.

**Solution:** Row minima: $\min(2,5)=2$ and $\min(4,1)=1$, so the maximin is $2$, using R High (M1)(A1). Column maxima: $\max(2,4)=4$ and $\max(5,1)=5$, so the minimax is $4$, using C High (M1).

Maximin $2 <$ minimax $4$, so there is no entry that is both the minimum of its row and the maximum of its column. The game has no stable solution, so neither price pair is a pure optimum: each café can gain by reacting to the other's fixed price, and mixed strategies are needed (A1). The value of the game lies strictly between $2$ and $4$.

### Example 4: adding a constant (3 marks)

The game in Example 2 is changed by adding $2$ to every entry:

$$A' = \begin{pmatrix} 3 & 6 \\ 5 & 4 \end{pmatrix}.$$

Show that the game is still unstable and state how the value changes.

**Solution:** Row minima are $3$ and $4$, so the maximin is $4$, at row 2 (A1). Column maxima are $5$ and $6$, so the minimax is $5$, at column 1 (A1). Since $4 < 5$, the game is still unstable, with the same play-safe strategies as in Example 2. Adding $2$ to every entry adds $2$ to the value: the value goes up by $2$, and the stability of the game does not change (A1).

## Exam technique and mark-scheme wording

- Write the row minima and column maxima as explicit lists or a table. The method marks are for these lists, not for the final number alone.
- Use the words **maximin** and **minimax**, and say what they equal: "maximin $=2$, minimax $=2$".
- The conclusion sentence must match the comparison: "maximin $=$ minimax, so the game has a stable solution with saddle point $(1,2)$ and value $2$", or "maximin $<$ minimax, so there is no saddle point and no stable solution".
- When a stable solution exists, verify the saddle point: "the entry is the smallest in its row and the largest in its column".
- When no stable solution exists, do not give a pure value. Say the value lies between the maximin and the minimax and that mixed strategies are needed (DF5).
- If a question says "prove" or "explain", the reasoning mark needs a sentence, not just numbers: mention that each player can exploit a pure choice, or that no entry is both a row minimum and a column maximum.
- State the value with context: "R gains £200 per week on average".
- If a question asks about adding a constant, link the new value to the old one: "new value $=$ old value $+ c$".

## Common examiner mistakes

1. Swapping maximin and minimax. R takes the **largest row minimum**; C takes the **smallest column maximum**.
2. Taking row maxima or column minima. R looks at the worst (smallest) entry in a row; C looks at the worst (largest) entry in a column.
3. Saying "no stable solution" but then quoting a pure value. An unstable game has no pure value; its mixed value is strictly between the two play-safe values.
4. Declaring a game stable when maximin $\ne$ minimax.
5. Forgetting to check the saddle point entry. An entry is a saddle point only if it is the smallest in its row **and** the largest in its column.
6. Missing a second saddle point when two rows tie for the maximin. Check every row minimum and column maximum, then list all saddle points.
7. Claiming that adding a constant can change an unstable game into a stable one. Adding $c$ to every entry adds $c$ to both play-safe values, so stability is unchanged.
8. Leaving the value without units or context: say whether it is a gain to R or a loss, and per play, per week, and so on.

## Self-check quiz

1. State the condition, in terms of maximin and minimax, for a zero-sum game to have a stable solution.
2. Prove that maximin $\le$ minimax for every zero-sum game.
3. What is a saddle point?
4. For $A = \begin{pmatrix} 4 & 3 \\ 1 & 2 \end{pmatrix}$, find the maximin and minimax, and say whether the game is stable. Give the value if it is.
5. For $A = \begin{pmatrix} 2 & 5 \\ 6 & 1 \end{pmatrix}$, show that the game has no stable solution.
6. A game has saddle points at (row 1, column 2) and (row 3, column 3), both equal to 4. State the value of the game and what must be true about the entries at (row 1, column 3) and (row 3, column 2).
7. True or false: if a game has no stable solution, its value is the mean of the maximin and the minimax. Explain.
8. A stable game has entries in pounds and value £6. State its maximin and minimax, and the effect on the value of adding 3 to every entry.

## Self-check answers

1. Maximin $=$ minimax. (1 mark)
2. For any entry $a_{ij}$, the minimum of row $i$ is $\le a_{ij}$, and $a_{ij}$ is $\le$ the maximum of column $j$. So every row minimum is $\le$ every column maximum; taking the largest row minimum and smallest column maximum keeps the inequality, so maximin $\le$ minimax. (2 marks)
3. An entry that is the smallest in its row and the largest in its column. (1 mark)
4. Row minima: 3 and 1, so maximin $=3$ at row 1. Column maxima: 4 and 3, so minimax $=3$ at column 2. They are equal, so the game is stable with saddle point (row 1, column 2) and value 3. (M1 A1 A1)
5. Row minima: 2 and 1, so maximin $=2$ at row 1. Column maxima: 6 and 5, so minimax $=5$ at column 1. Since $2 < 5$ there is no saddle point and no stable solution. (M1 A1 A1)
6. The value is 4. Since the two saddle points are in different rows and columns, the entries at (row 1, column 3) and (row 3, column 2) must also both equal 4, and they are saddle points too. (2 marks)
7. False. The mixed value lies strictly between the maximin and the minimax, but it is not in general their mean; it depends on the whole matrix. (1 mark)
8. Maximin $=$ minimax $=$ £6. Adding 3 to every entry makes the value £9; the game stays stable with the same play-safe strategies. (2 marks)
