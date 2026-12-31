# TrueTable Majiang (test build)

**Play it here: https://dtech.github.io/TrueTable-Play/**

TrueTable Majiang is Chinese Mahjong played the way a real table plays it. It follows the **REAL Majiang competition rules**: the clock keeps moving, nobody hints at your options, and you declare your own calls and wins, which means you can get them wrong.

It runs entirely in your browser on a phone, tablet or computer. Nothing to install, no account, and nothing is sent anywhere. Games are saved only in your browser and pick up where you left off.

> This is an early test build. Some things will change, and you may find bugs. That's what it's for: see [Found a problem?](#found-a-problem) at the bottom.

## How it's different from other Mahjong apps

Most Mahjong apps play the game for you: they spot your chances, wait while you decide, and check your win before offering it. TrueTable Majiang doesn't.

- **The clock never stops.** Every part of a turn is timed, as in tournament play. If you run over, extra time counts up and costs you chips that are paid to the other players, so slow play has a real price.
- **No hints.** A button lights up when the rules *allow* a call, never because the call would work. CLAIM can light up on any discard. Seeing that a tile finishes your set, or that you're holding a winning hand, is up to you.
- **You declare, and you can be wrong.** You press CLAIM yourself, then CONFIRM it or CANCEL it for free. Confirm a hand that isn't complete, or doesn't score enough, and you pay a penalty to every other player while play carries on. Other calls can be taken back too, like pulling your hand away at a real table.
- **A real wall.** The dealer rolls the dice, the total picks where the wall breaks, and the tiles are dealt in the real order. You watch the wall shrink as play goes on.
- **Your hand is yours to arrange.** Your tiles come up in the order they left the wall, and the game never sorts them for you. Drag tiles where you want them, add gaps between groups, or tap TIDY to put them in order. Your layout is kept if you leave and come back. (Prefer a sorted start? Turn on **Sort my opening hand** in **Settings → Play**.)
- **Full scoring.** Every win is scored against 99 conditions, and chips are paid the way they are at a real table.

## What you can play

- **The main menu** shows your table. If a game is under way, **Continue** takes you straight back to it.
- **Learn to play.** A short guided game that shows you every move and ends with your first win. Start here if you're new.
- **Play against the computer.** You sit East and deal, against three robots whose tiles stay face down. The clocks start relaxed, so your own time never runs out, unless you choose **I know Mahjong** on your first visit, which turns the real clocks on. Switch any time with **Real clocks** in **Settings → Play**.
- **Practice table.** All four hands are face up and you play every seat. Use it to learn the rules move by move, with Undo to step back.
- **Wi-Fi game test.** A demonstration of hosting and joining a game between phones on the same Wi-Fi, run on pretend phones inside the page. Real Wi-Fi play is coming in the app.
- **Ways to score.** All 99 scoring conditions, with example hands drawn in tiles.
- **Saved games.** Save a game at any point and give it a name. Watch it back move by move, or pick it up and play on.

## Your first game

1. On the main menu, choose **Start a game**, then roll the dice. (On your first visit, tap **I know Mahjong** to see that button, or **Learn to play** for the guided game.) As the dealer you start with 14 tiles; everyone else has 13.
2. **Discard:** on your turn, tap the tile you want to get rid of to raise it, then tap it again to discard it.
3. **Draw:** when the player before you discards, tap **PROCEED** to draw your next tile, or let the short action time run out.
4. **Take a discard:** tap **TRIO/QUAD** or **STRA**, then tap the tiles from your hand that go with the discard and tap **PROCEED**.
5. **Win:** when your 14 tiles make four sets and a pair, tap **CLAIM**, then **CONFIRM**. You can win on your own draw or on someone else's discard. The game scores your hand and shows where the chips go.

The full rules and guides are in the game: tap the **⋯** menu at the table and choose **Rules and guides**, or open them from the main menu. At the table they open over the game while it goes on, and you can search them.

## The tiles and the hand

There are 136 tiles: sticks (bamboo), discs (dots) and words (characters), each numbered 1 to 9, plus four winds and three fortunes (dragons). There are four of each tile. The eight flowers and seasons are optional: turn them on in **Settings → Scoring & match**.

A winning hand is **four sets and a pair**:

| Set | What it is | Who can call it from a discard |
|---|---|---|
| Straight | Three numbers in a row, same suit | Only the next player (**STRA**) |
| Trio | Three of the same tile | Anyone (**TRIO/QUAD**) |
| Quad | Four of the same tile, counted as one set. You draw an extra tile from the back end of the wall (the stack outlined in red) after laying it | Anyone (**TRIO/QUAD**), or from your own hand (**SELF QUAD**) |
| Pair | Two of the same tile. A winning hand has exactly one | Not called |

Three special hands win without that shape: **Seven Dwarfs** (seven different pairs), **Total Chaos** (no two tiles could be part of a set) and **Gallery of Odds & Ends** (one of every 1, 9, wind and fortune, plus one more of any of them). All three must be fully concealed.

If several players call the same discard, a **CLAIM** beats a trio or quad, and a trio or quad beats a straight.

## The buttons

| Button | What it does |
|---|---|
| **STRA** | Call a straight on the discard (next player only) |
| **TRIO/QUAD** | Call a trio or quad on the discard |
| **CLAIM** | Declare a win: on your own draw, on a discard, or by robbing a quad |
| **SELF QUAD** | On your turn, lay four identical tiles from your hand, or add the fourth tile to a trio you have on the table |
| **PROCEED** | Draw your tile, or confirm the tiles you picked. It reads **CONFIRM** while your CLAIM is waiting |
| **CANCEL** | Take back a call. On your own turn, CLAIM or SELF QUAD lights up again, while your extra time runs |
| **TIDY** | Put your hand in order |
| **+ GAP** | Add a space you can drag between groups of tiles |

## The clocks

| Clock | Default | What it times |
|---|---|---|
| Opening time | 12 s | The dealer's first discard |
| Discard time | 4 s | Every later discard |
| Action time | 5 s | Calling a discard |
| Cancel time | 3 s | Other players calling over a call |
| Extra time | Open | Starts when your time runs out, and counts from the tap after you make a call |

**Settings → Clocks & wall** has a game speed (Novice, Standard, Experienced or Fast) and every time as a number you can change.

You're never forced to move. If you need longer, extra time counts up and costs 3 chips a second. Acting before your clock runs out earns the unused time as credit. At the end of the game, credits and charges settle between the players: slow players pay quick ones.

## Scoring

A winning hand earns the points of every scoring condition it meets, up to 50. The game reads the hand every possible way and counts the best reading. A pattern made twice from different sets, such as Two Sisters, scores twice. Two Sisters also adds 4 points to Dual Twin Straights and 2 to Dual Baby Dragons when both suits match.

- A **Basic** table counts the ten key conditions, and any complete hand can win.
- An **Advanced** table counts all 99 and needs at least 5 points to win.

Each point is worth 100 chips by default. Win off your own draw and each other player pays double. Win on a discard and the player who threw it pays double, while the other two pay single. You can set up a match of one game or 1, 2, 4 or 8 rounds in **Settings** (the drawer at the bottom of the table, or beside the table on a wide screen). A round ends when the deal has passed four times; the dealer keeps the deal after a win or a game nobody wins, so a round can take more than four games. A match of rounds ends with a final results table.

A false CLAIM costs 500 chips to each of the other three players. You can change that in **Settings → Scoring & match**.

## Getting around the table

- **3D or 2D:** switch at the top right of the table. In 3D, drag to turn the table all the way round and scroll or pinch to zoom. The buttons along the top take you to any player's seat, and **Fit** brings back the whole table. The 2D view looks straight down: pinch or scroll to zoom, drag to move around, and double-tap to zoom in or back out.
- **The magnifying glass on a phone:** tap it for the zoom buttons, which fold away by themselves. Drag it to another edge if it covers something, and it stays there.
- **The wind of the round:** the big 東, 南, 西 or 北 in the middle of the table shows which round you're in. A trio of that wind scores a point. Turn it off with **Settings → Play → Show the round’s wind on the table**.
- **Themes:** pick a look for the whole app (Red lacquer, Jade house, Midnight, Ebony or Rosewood) under **Settings → Theme**, then change the board, tile backs or rail if you like. New players start with Midnight. You can also give each player one of ten tile racks, or none.
- **Sounds:** every discard and every call has its own sound. Turn them off, or listen to each one, under **Settings → Play**.
- **The drawer:** **Messages**, **Settings** and **Debug** live in the tabs at the bottom of the table on a phone, or beside the table on a wide screen.
- **Your buttons on a wide screen:** they sit at the bottom right, level with your tiles. Drag that card by its title, up to move it to the top, or sideways to move the whole panel (buttons, messages and settings) to the left of the table for left-handed play. The small icon at the end of the tabs and **Settings → Play → Your buttons** do the same.
- **Your buttons on a tablet held upright:** the buttons and the messages sit side by side under the table. Drag either one across, or tap the two lines beside **You**, and they change places.
- **Settings from the main menu:** choose **Settings** to change the theme, clocks, scoring and the rest before you start.

## Found a problem?

Note what you were doing. Then, if you can:

1. At the table, open the **Debug** tab in the drawer.
2. Tap **Copy game log**. If a red error banner appeared, tap **Copy error and game log** instead.
3. Send it to the person who shared this link.

The log holds the deal and every move, so the game can be replayed exactly and the problem found.

---

This repository holds only the built game page; the source code is private. © TrueTable Majiang. All rights reserved.
