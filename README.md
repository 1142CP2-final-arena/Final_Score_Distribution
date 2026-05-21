# Final Score Distribution

The listed components add up to **110 raw points**, but the final recorded score is capped at **100 pts**:

- `final_score = min(100, raw_score)`

## 0. TL;DR

- The listed components add up to **110 raw points**, but the final recorded score is capped at **100 pts**:
  - `final_score = min(100, raw_score)`
- **Performance** is worth **40 pts** and is due on `2026年6月3日 星期三 00:00:00 GMT+08:00`.
  - 20 pts come from baseline test cases.
  - 20 pts come from tournament ranking after removing external participants.
- **Report** is worth **60 pts** and is due on `2026年6月10日 星期三 13:10:00 GMT+08:00`.
  - Presentation: 40 pts, with a hard time limit of **10 minutes**.
  - Documentation: 20 pts, including the repository and a PDF report of at most **two A4 pages**.
- **Self-review** is worth **10 pts**.
  - Include the self-review score and reason on the **last page of your presentation slides**.
- The presentation must include:
  - total USD used and major cost items;
  - LLM models used, if any;
  - training hardware / GPU hours used, if any;
  - self-review score and reason.
- Tournament submissions will run in a sandbox with:
  - `2.0` CPUs, `2 GiB` memory,
  - `192 MiB` repository working-tree limit,
  - `512 MiB` `/tmp`,
  - `128 MiB` `/dev/shm`.
- The tournament has two stages:
  - Swiss Stage: players with **3 match wins** advance; players with **3 match losses** are eliminated.
  - Elimination Stage: 8 advancing players enter a single-elimination bracket with a third-place match.
- The game is **Rokumoku**:
  - 15 × 15 board by default;
  - black moves first;
  - forming **6 or more pieces in a row** wins immediately;
  - illegal moves and timeouts immediately lose the current game.

## 1. Performance (40 pts)

**Deadline:** `2026年6月3日 星期三 00:00:00 GMT+08:00`

### Score Distribution

- Baseline: 20 pts
  - There will be approximately **3–4 baseline test cases**.
  - The baseline score is calculated by:
    - `min(20, 7 * {passed_BL})`

- Ranking: 20 pts
  - The ranking score is calculated based on the final tournament ranking after removing participants who are not enrolled in this course.
  - Let `{ranking}` be the student's ranking after removing external participants, and `{total_students}` be the total number of enrolled students participating in the tournament.
  - The ranking score is calculated by:
    - `floor(20 * (1 - (({ranking} - 1) / ({total_students} - 1))))`
  - The result is rounded down to an integer.
  - Under this formula, Rank 1 receives 20 pts, and the last rank receives 0 pts.
  - For scoring purposes, if detailed rankings cannot be determined, such as when multiple participants are eliminated in the same round or from the same Swiss score pool, all participants in the same group will receive the highest possible rank for that group.
  - Example 1: External participants are removed before calculating scoring ranking.
    - Suppose the elimination-stage final ranking is:
      - Rank 1: external participant
      - Rank 2: Student A
      - Rank 3: Student B
      - Rank 4: Student C
    - After removing the external participant, the scoring ranking becomes:
      - Rank 1: Student A
      - Rank 2: Student B
      - Rank 3: Student C
  - Example 2: Players eliminated in the same group may receive the same scoring rank.
    - Suppose several students are eliminated from the same Swiss score pool with **3 match losses**.
    - If their detailed rankings cannot be further determined, they will receive the same highest possible rank within that group.

## 2. Report (60 pts)

**Deadline:** `2026年6月10日 星期三 13:10:00 GMT+08:00`

### General Rules

- All submitted and presented materials must be honest.
  - Any false or misleading information may result in a score of **0 pts** for the Report section.

### Score Distribution

- Presentation: 40 pts
  - Each presentation has a **hard time limit of 10 minutes**.
    - Once the time limit is reached, the presenter will be asked to stop immediately.
  - The presentation order will follow the scoring ranking after removing external participants, from lower-ranked participants to higher-ranked participants.
  - The presentation content is flexible, but it **must** include:
    - Total amount of USD used
      - Please list the major cost items clearly.
      - Example: GPT Pro (100 USD), GPT Plus (20 USD), Claude Max 20x (200 USD), Copilot Student (0 USD), etc.
    - LLM models used, if any
    - Training hardware / GPU hours used, if any
    - Self-review score and reason
      - See [Section 3](#3-self-review-10-pts).
  - It is recommended to include:
    - Bot logic
    - Main prompts used, if any
    - Your own special observations

- Documentation: 20 pts
  - Repository
  - PDF report
    - The PDF report must not exceed **two A4 pages**.

## 3. Self-review (10 pts)

- Please include your self-review score on the **last page of your presentation slides**.
- Briefly explain the reason for the score.

---

## Appendix: Tournament Format

### Overview

The tournament consists of two stages:

1. **Swiss Stage**
   - The Swiss stage will have approximately **13–16 participants**, depending on the number of external participants.
   - Players are paired only within the same score pool.
   - Within each score pool, opponents are selected randomly.
     - No rematch avoidance will be applied.
   - If a score pool has an odd number of players, one player in that pool receives a bye.
   - A bye is counted as a match win.
   - Players with **3 match wins** advance to the elimination stage.
   - Players with **3 match losses** are eliminated from the Swiss stage.
   - With **13–16 participants**, this rule will produce exactly **8 advancing players**.

2. **Elimination Stage**
   - The 8 advancing players enter a single-elimination bracket.
   - The elimination stage includes a **third-place match**.
   - The elimination bracket slots are assigned according to Swiss-stage advancement ranking:
     - `1 8 5 4 3 6 7 2`

### Tournament Sandbox Specifications

All tournament submissions will be executed inside a sandboxed environment with the following resource limits:

| Resource | Limit |
|---|---:|
| CPU | `2.0` CPUs |
| Memory | `2 GiB` |
| Repository size | `192 MiB` |
| `/tmp` tmpfs | `512 MiB` |
| `/dev/shm` | `128 MiB` |

Notes:

- The repository size limit applies to the submitted working tree only.
- The `/tmp` directory is mounted as tmpfs and is limited to `512 MiB`.
- The shared memory filesystem `/dev/shm` is limited to `128 MiB`.
- The organizer reserves the right to adjust these limits if required by the actual tournament environment.

### Tournament Sandbox Specifications

All tournament submissions will be executed inside a sandboxed environment with the following resource limits:

| Resource | Limit |
|---|---:|
| CPU | `2.0` CPUs |
| **Total Memory Limit** | **`3 GiB`** |
| Repository size | `192 MiB` |
| `/tmp` tmpfs | `512 MiB` (Included in Total Memory) |
| `/dev/shm` | `128 MiB` (Included in Total Memory) |

Notes:
- The repository size limit applies to the submitted working tree only.
- The `3 GiB` **Total Memory Limit** is enforced strictly by the Docker container. This is a shared budget for your application's RAM usage (RSS), `/tmp` (tmpfs), and `/dev/shm`.
- Exceeding the `3 GiB` total limit during a match will trigger an Out-Of-Memory (OOM) kill by the system, resulting in an immediate loss for that game.
- Competitors must strategically balance memory allocation. For example, C++ developers may allocate up to 2.9 GiB for a Transposition Table if not using tmpfs, while Python developers must reserve sufficient RAM for JIT caching within the shared 3 GiB budget.

### Livestream

- The official livestream is currently planned to start at the elimination-stage semi-finals.
- Once the livestream begins, streamed matches will be played one at a time on a **single streamed table**.
- The planned streamed matches are:
  - Semi-final 1
  - Semi-final 2
  - Final
- The **third-place match** will be played after the final.
  - It is primarily used to determine the final ranking and score.
  - It may be streamed if time permits.
- The organizer reserves the right to adjust the livestream starting point, schedule, and format based on the actual tournament progress.
  - If earlier matches are significantly longer than expected, the livestream may be adjusted to start from the **final only**.

### Swiss-Stage Advancement Ranking

Advancement ranking is determined by the completion time of each advancing match.

- Players who reach **3 match wins** earlier receive higher advancement rankings.
- If a player advances by receiving a bye, that player is considered the **last advancing player within that score pool**.
- These advancement rankings are used to assign elimination-stage bracket slots.

### Game Rules

The tournament game is **Rokumoku**.

#### Board and Coordinates

- Unless otherwise specified by the tournament configuration, games are played on a **15 × 15** board.
- Board coordinates are zero-based:
  - `{row: 0, col: 0}` refers to the top-left cell.
  - Both `row` and `col` must be within `[0, board_size)`.

#### Win Condition

- A player wins immediately by forming an unbroken line of **6 or more pieces** of their color.
- Valid lines may be horizontal, vertical, or diagonal.
- Overlines still count as a win.
  - There are no Renju-style restrictions such as overline bans, double-three bans, or double-four bans.

#### Turn Order and Colors

- Black moves first.
- Odd-numbered moves are played by black.
- Even-numbered moves are played by white.
- When a match format says that players alternate colors, the player-color assignment is swapped between games as specified by the match format.

#### Normal Moves

- A normal move may only be placed on an empty cell.
- A move outside the board is illegal.

#### Strong Pieces

- In addition to normal pieces, each color may sometimes have a **strong piece** available.
- A strong piece may be placed on:
  - an empty cell, or
  - a cell occupied by a non-strong piece of either color.
- A strong piece may not be placed on a cell already occupied by another strong piece.
- A strong-piece refill occurs immediately before moves 6, 13, 20, 27, and so on.
  - On each refill, each color’s strong-piece availability is refilled to at most one.
  - This means a strong piece may first be used on move 6.
- After a color uses a strong piece, that color’s strong-piece availability is consumed until the next refill.

#### Illegal Moves

A player immediately loses the current game if they submit a rule-invalid move, including but not limited to:

- placing a normal piece on a non-empty cell;
- placing a move outside the board;
- using a strong piece when no strong piece is available for that color;
- placing a strong piece on another strong piece.

Malformed API requests may be rejected separately and do not necessarily count as game-ending illegal moves. A game-ending illegal move refers to a move whose request shape is valid, but whose content violates the game rules.

#### Game Outcome

- After each successful move, the game immediately checks whether the moving color has formed a line of **6 or more pieces**.
  - If so, that player wins the game.
- If a player times out, that player immediately loses the game.
- If a player submits a game-ending illegal move, that player immediately loses the game.
- If the side to move has no legal move:
  - in a regular game, the game is a draw;
  - in an Armageddon game, the result is resolved according to the Armageddon draw-odds rule below.

### General Match Rules

Time controls are described in **seconds**. A time control written as `A + B` means `A` seconds of initial time bank plus `B` seconds of increment per move.

- The system internally calculates time in **microseconds**.
- The frontend displays remaining time in **milliseconds**.
- Increment is added only after the player's move is successfully submitted and accepted.
- The initial time bank is used starting from the first move.
  - For example, under a `0 + 10` time control, a player may time out before making the first move.
- Match points (`m_pts`) are awarded as follows:
  - Win: `1.0`
  - Loss: `0.0`
  - Draw: `0.5`

### Armageddon Rules

Armageddon is used as a tiebreaker when needed.

- Players bid for:
  - Initial time bank
  - Color to play
- The bidding phase lasts **30 seconds**.
  - During this period, both players may freely modify their bid value.
  - Bids are revealed after the 30-second countdown ends.
- The bid value must be within:
  - `[0, {default_initial_time}]`
- The bid value may include up to **3 decimal places**.
- The player with the lower bid value wins the bid.
  - The bid winner receives their chosen color and uses their submitted bid value as their initial time bank.
  - The other player receives the opposite color and the default initial time bank.
  - If both players submit the same bid value, the player assigned to play black in **Game 1 of the match** wins the bid.
- If a player does not submit a bid, their bid will automatically be treated as:
  - `({default_initial_time}, black)`
- Draw odds are given to the player who **does not win the bid**.
  - If an Armageddon game would otherwise end in a draw, the player with draw odds wins the game.

### Swiss Stage Match Format

Each Swiss-stage match is played as **Best of 3 (Bo3)**. The win target is `1.5` m_pts.

Games are played in the following order:

1. `(75 + 6) × 2` — Players alternate colors.
2. `(90 + 5)` Armageddon tiebreaker, if needed.

### Elimination Stage Match Format

Each elimination-stage match is played as **Best of 7 (Bo7)**. The win target is `3.5` m_pts.

Games are played in the following order:

1. `(130 + 10) × 2` — Players alternate colors.
2. `(75 + 6) × 2` — Players alternate colors.
3. `(20 + 2) × 2` — Players alternate colors.
4. `(90 + 5)` Armageddon tiebreaker, if needed.
