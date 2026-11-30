# Chess Swap — Game Specification & Codex Handoff

**Status:** Playable, early-stage puzzle prototype  
**Companion source:** `chess_swap(1).html`  
**Layout source:** `Chess Swap - Sheet1.csv`  
**Purpose:** Preserve the intended behavior and implementation context for future iterations.

## 1. Project and deliverable

Chess Swap is a single-player puzzle game using chess movement, hazardous black pieces, board-to-board portals, transformation tiles, brick walls, and collectible stars. It is not a conventional chess match. The player controls one white piece and can move repeatedly. Black pieces do not take turns or make non-capturing moves; after each white move, any black piece that can capture the player on that board immediately does so.

The goal is to collect all three stars. Collecting the third star immediately opens a `You Win!` screen showing the number of successful white moves and successful Undo actions used. These are cumulative action counts: a move still counts after it is undone, and each successful Undo increments the Undo count. `Play Again` starts a fresh game and resets both counts. There is no other scoring or level progression.

Keep the game as one self-contained HTML file with embedded CSS and JavaScript. It must start with `<!DOCTYPE html>`, be valid complete HTML, work offline in a normal browser, and contain no Markdown wrappers or explanatory tutorial text. Preserve existing mechanics unless the owner requests a change. Keep status and Undo controls compact and outside the board.

## 2. Board layout from the CSV

The CSV contains six 8 × 8 boards arranged in three columns and two rows. The game displays only the active board. The CSV is embedded in the HTML as six matrices; no external CSV is required at runtime.

```text
A  B  C
D  E  F
```

`E` (bottom-center) is the starting board. The white pawn starts at **b1** (local x=1, y=0). CSV row 1 is rank 8 and CSV row 8 is rank 1. Files a–h run left to right.

The matrix tokens below correspond to the embedded CSV layout:

| Token | Meaning |
| --- | --- |
| `.` | Empty square |
| `#` | Brick Wall |
| `Q`, `K`, `N`, `P`, `B`, `R` | Queen, King, Knight, Pawn, Bishop, or Rook Swap |
| `*` | Collectible Star |
| `@` | Starting Square - Pawn |
| `r`, `b`, `n`, `k` | Black rook, bishop, knight, or king |

Rows are shown top-to-bottom, exactly as in the CSV.

| Board | Embedded 8-row layout |
| --- | --- |
| A | `#...#...` / `Q#..r...` / `##..r...` / `.......#` / `r......#` / `....n.n#` / `r......#` / `..#.#n.#` |
| B | `........` / `......##` / `.....#K.` / `....#...` / `b..#....` / `bb#....#` / `bb#....#` / `#####..#` |
| C | `...#####` / `##.###.*` / `..*##.##` / `...#.###` / `....####` / `...####*` / `#r######` / `#r#.##.#` |
| D | `..#..kk#` / `.......#` / `.....#..` / `n......#` / `n.n....#` / `n.n..b.#` / `.......#` / `.......b` |
| E | `..N.##.#` / `...###.#` / `....#..#` / `######.#` / `######P#` / `#B.....#` / `#..R...#` / `#@.....#` |
| F | `####.###` / `##.#..##` / `##.###..` / `#####.##` / `#.....##` / `.##.###.` / `###.#..#` / `########` |

The CSV has three stars, on board C. A star is collected when the white piece lands on it. The side panel shows only the number of stars collected and updates immediately. Each star can be collected once; Undo restores it and the count.

The current layout includes requested changes to board C (top-right) relative to the CSV: a2 is a Brick Wall, b1 is a black rook, and d1 is empty. The other rook on b2 remains in place.

### Coordinates

Each board uses local zero-based `(x,y)` coordinates: a1 `(0,0)`, h8 `(7,7)`. Interior even-parity squares are dark. The rendered grid is 10 × 10, with a one-tile border around the 8 × 8 interior. Border corners are always closed.

## 3. Brick Walls and board portals

A Brick Wall is drawn with a high-contrast brick pattern and a brick emblem so it remains obvious on every board. It cannot be landed on or passed through by any piece. Sliding moves and line-of-sight attacks stop at a wall. Knights may jump over walls, but cannot land on one.

Each board has an edge portal for each adjacent board in the 3 × 2 layout. A border tile is open only when:

1. A board is directly adjacent on that side; and
2. The corresponding arrival square on that neighboring board is not a Brick Wall.

If there is no neighboring board, or its arrival square is a wall, the border tile is closed. Every corner is closed, so diagonal board transitions are impossible. Stars, swaps, empty squares, and black-piece squares are not walls and do not close a portal.

Moving legally onto an open border tile immediately transfers the player to the corresponding square on the neighboring board's opposite edge. The white piece's type is retained unless the arrival square contains a Swap tile. A black piece on the arrival square is captured, then remaining black pieces on that destination board are checked for an immediate capture. The transition and any consequences form one Undo action.

- North edge arrives at y=0 on the board above.
- South edge arrives at y=7 on the board below.
- East edge arrives at x=0 on the board to the right.
- West edge arrives at x=7 on the board to the left.
- The other coordinate (file or rank) is preserved.

Only the active board is drawn. Black pieces can attack only squares on their own board; they never see or attack through a portal onto another board.

## 4. Player movement and selection

There is one white piece across the whole game. It starts as a pawn and can transform to any of the six piece types represented by Swap tiles. Movement uses normal chess geometry, constrained by walls, black pieces, and open border portals:

| Piece | Movement |
| --- | --- |
| Rook | Any distance horizontally or vertically; walls and pieces block the ray. |
| Bishop | Any distance diagonally; walls and pieces block the ray. |
| Queen | Rook or bishop movement. |
| King | One square in any direction. |
| Knight | Standard L-shaped jump; intermediate walls or pieces do not block it. |
| Pawn | Moves toward increasing y; one square forward, or two squares on its first move from the designated starting square if both squares are clear. Captures one square diagonally forward. No en passant or promotion is implemented. |

The initial pawn can make a first two-square move from its CSV start at b1. A pawn reached through a Pawn Swap does not gain a new first move. A pawn can use a north portal by moving forward onto the north border; it cannot move sideways onto a portal because a pawn's diagonal move requires a black piece to capture. No black pawns are present in the CSV.

A black square is a legal white destination when normal white movement reaches it. White captures and removes that black piece. Rooks, bishops, and queens may capture the first piece on a ray but cannot pass through it. Knights jump over pieces and may capture on the destination square.

Clicking the white piece selects it and highlights legal destinations. Once selected, it stays selected after ordinary moves, captures, transformations, and board transitions while it is alive. Clicking it again does not deselect it. Undo reselects the restored white piece. Illegal clicks do not change the state or create history.

## 5. Swap tiles and stars

The six Swap tiles in the CSV are one-use transformations. Landing on one consumes its marker and changes the white piece to the named type: Queen, King, Knight, Pawn, Bishop, or Rook. A Swap tile is not an obstacle during sliding moves; it only transforms the player when the move ends on it. The transformed piece remains on the landing square, is selected, and uses its new movement rules on the next move. Transformations persist between board visits.

Swap markers use a green circle with a white chess-piece glyph. Stars use a small yellow star. Landing on a star removes it and increments the collected count. A star or swap reached on portal arrival has the same effect as an ordinary landing.

## 6. Black-piece behavior and capture

Black pieces are stationary hazards, not an autonomous opponent. They remain in place until captured by white or until they immediately capture white. Their capture geometry follows their chess piece type on their own active board:

- King: any adjacent square, including diagonals.
- Knight: standard L-shaped jumps, ignoring intermediate blockers.
- Rook, bishop, and queen: normal rays; Brick Walls and other pieces block line of sight.
- Pawn: one square diagonally toward decreasing y (none are present in the supplied layout).

After every successful white move, including a portal transition:

1. Resolve the final board and landing square.
2. Remove any black piece the white piece captured on that square.
3. Collect a star or apply a Swap on that square.
4. Find all remaining black pieces on the active board that can capture the white piece.
5. If one or more can capture it, choose one uniformly at random, move it onto the white piece's square, remove the white piece, and show that board with the capturing piece.

No standard chess king-safety rules are applied. If multiple black pieces can capture, any one may be chosen. White cannot make another move after capture until Undo.

## 7. Undo and state

Undo is disabled when there is no history. Each successful white move creates exactly one snapshot containing all six board states (black-piece locations, remaining Swap tiles, uncollected stars), active board, white-piece existence/type/position/`hasMoved`, and star count. Undo restores the full snapshot and selection if the white piece exists. Captures, transformations, star collection, and portal moves are consequences within a single action. Repeated Undo walks backward across boards and restores captured pieces and collectibles. Selection and illegal clicks do not add history.

There is no redo, saved progress, persistence across reloads, always-visible move counter, or level selector. The win screen displays cumulative move and Undo counts; `Play Again` resets the run. Reloading starts at board E with the pawn at b1 and all CSV contents restored.

## 8. UI baseline

- Opening the HTML shows a start page with the title “Chess Swap,” an embedded illustration of white knight and bishop pieces with green arrows, and two large blue side-by-side buttons: `PLAY` and `HOW TO PLAY`.
- `PLAY` opens the game in its normal initial state. The game remains mounted when hidden so opening How to Play does not reset or discard the current position.
- `HOW TO PLAY` opens the How to Play page. A question-mark button in the game's top-right corner opens the same page. Its top-right X returns to the page that opened it (start or game).
- The How to Play page displays the requested goal/exploration message and a `Show Full Rules` button. The button reveals a plain-language explanation of the current controls, pieces, walls, hazards, captures, portals, swaps, stars, and Undo.
- Collecting all three stars immediately displays a `You Win!` screen with cumulative Moves and Undos counts. `Play Again` resets the game and both counts.
- A centered 10 × 10 board with the active board's walls, pieces, Swap tiles, stars, and dynamic border tiles.
- On desktop, Undo and a compact status panel sit to the right of the board. On narrow screens, the controls move below it and the board scales to fit.
- The status panel shows only the number of stars collected; Undo remains available as a control.
- Do not render square coordinate names (such as a1 or a2) on the board.
- The selected square has a gold outline; legal destinations have cyan outlines. White chess glyphs have a black outline; black glyphs have a light shadow.
- When a black piece captures the white piece, the origin and destination squares receive a clearly visible light-grey background and gold inset border.
- Keep the dark background, pale/dark checkerboard squares, brown border, green Swap markers, and purple Undo button.

## 9. Implementation notes and regressions

The HTML uses `BOARD_LAYOUT` for the six CSV matrices. `createGame()` constructs six board states and finds the start square. `portalDestination()` checks adjacency and the corresponding destination wall. `pieceMoves()` generates movement and legal capture destinations; `blackCanCapture()` evaluates only black pieces on the active board. `movePiece()` snapshots state, moves or swaps boards, captures a black piece if present, collects/transforms, checks immediate black capture, and renders. The selected white piece is stored once in `state.player`; black pieces are stored by board.

Regression checks for future edits:

1. Load: 100 grid tiles; board E visible; one white pawn on b1; all CSV black pieces, walls, six Swap types, and three stars correctly represented; Undo disabled.
2. Start page: the embedded background, title, and both blue buttons render. `PLAY` opens the game; `HOW TO PLAY` opens the rules page.
3. How to Play: the goal text is visible; `Show Full Rules` expands the rules; X returns to the opening page. Opening it from the game and closing it returns to the same game position.
4. Win: collecting the third star opens `You Win!`; the screen shows correct cumulative move and Undo counts. `Play Again` resets the board, stars, history, and counts.
5. Wall visibility: Brick Walls have a clear brick pattern and emblem on the active board; board C has a wall on a2.
6. Board C override: a2 is a wall, b1 contains a black rook, d1 is empty, and the existing b2 rook remains.
7. Wall movement: a rook/bishop/queen ray stops before a wall; no piece can land on a wall; a knight may jump over but not land on one.
8. Portal: no edge exists toward an absent board; a border toward a wall destination is closed; an open portal lands at the matching opposite-edge square. Corners never connect.
9. Side portal: at least one valid left/right portal swaps to the neighboring board and maintains rank/file.
10. Capture: white can capture a black piece on a legal destination; that piece is removed. If another black piece attacks the white piece afterward, it immediately captures it and the old/new squares are visibly marked with light grey and gold borders.
11. Enemy visibility: a black piece on one board cannot attack a white piece on another board, even when the boards are adjacent.
12. Swap: landing on every named Swap changes the piece type, consumes only that marker, preserves selection, and Undo restores it.
13. Star: landing on a star increments the status count and removes the star; Undo restores both.
14. Undo: portal transitions, captures, transformations, star collection, and repeated history restore all affected boards exactly.
15. Layout: responsive board stays square and fits narrow viewports; selected and legal-move outlines remain visible; no square names are rendered; the side panel shows only the collected-star count.

The current revision passed local JavaScript logic harnesses covering six-board parsing, start position, wall and portal rules, pawn movement, capture, immediate recapture, Undo, transformations, stars, page navigation, rules expansion, preservation of game state when opening and closing How to Play, and the win screen with counters and reset. Syntax checking passed. Browser visual verification was not available in the execution environment; the embedded art and responsive presentation should be checked in a normal browser during the next available iteration.

## 10. Open design questions

The goal and win threshold are set: collect all three stars. Do not add further scoring or level transitions without direction. Other black piece types follow the attack rules above; if new enemy types are added, define their movement, blockers, and capture behavior first. No promotion, en passant, redo, save system, animations, or sound are currently required.
