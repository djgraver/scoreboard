# Rink Scoreboard

A simple two-screen scoreboard for an inline hockey rink. One self-contained HTML file, no server or internet needed.

## Use
1. Open `index.html` (or the GitHub Pages URL) in Chrome or Edge. The controls page shows the live board with the controls around it.
2. Click **Open scoreboard on second screen** below the board. Allow pop-ups if it's blocked.
3. Drag the new window to the TV (built for 1080p) and click it to go full screen.

## Features
- LED-style board for a 1080p TV, scales to any screen
- Each side: big GOAL +1 and SHOT +1, small −1 fixes, three penalty slots, team picker with Edit team / + New team (name, color, optional logo)
- Penalties (1:30/2:00/4:00/5:00/10:00) run with the game clock, hold during intermission and clear at 0:00
- Game clock: start/stop (space bar), ±1s / ±10s / ±1m, set mm:ss, tenths in the last minute
- Period −1 / Period +1, Overtime, Intermission 1:00 (asks "Click again to start Intermission" every time)
- Goal Horn and Period Horn; the period horn also sounds when the clock hits 0:00. Drop `sounds/goal-horn.mp3` and `sounds/period-horn.mp3` in to use real recordings, otherwise built-in synthesized horns play
- New game: pick home and guest teams, period length (default 12:00) and OT length (default 5:00)
- Game log of every event with time of day and game clock. Penalties can be edited (number, length) or deleted, goals and shots can be moved to the other team or deleted, and the live scores, shots and penalties update to match
- Archive of past games (saved when a new game starts); click one to see its log
- Export / import a JSON backup of teams and archived games

Everything is stored in the browser's local storage on the computer running the controls. No server or database.
