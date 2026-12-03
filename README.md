# Rink Scoreboard

A simple two-screen scoreboard for an inline hockey rink. One self-contained HTML file, no server or internet needed.

## Use
1. Open `index.html` (or the GitHub Pages URL) in Chrome or Edge. The controls page shows the live board with the controls around it.
2. Click **Open scoreboard on second screen** below the board. Allow pop-ups if it's blocked.
3. Drag the new window to the TV (built for 1080p) and click it to go full screen.

## Features
- LED-style board for a 1080p TV, scales to any screen
- Each side: pick a saved team, Edit team (name, color, optional logo shown in a circle) or add a new one. Teams are stored in this browser.
- Scores and shots on goal (a goal also adds a shot), and two penalty slots per team (player number + 1:30/2:00/4:00/5:00/10:00) that run with the game clock and clear at 0:00
- Game clock: start/stop (space bar), set mm:ss, ±1 s / ±1 min, tenths in the last minute
- Period controls: Next period, OT, and a 1:00 intermission countdown (penalties hold during intermission)
- Buttons that would throw away game time (Next period, Overtime, Intermission mid-period, New game) need a second tap
- New game (tap twice) resets scores, shots, penalties, period and clock
- Horn from the controls computer at 0:00, plus a manual horn button
