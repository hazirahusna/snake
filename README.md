# Snake

A classic Snake game built with HTML, CSS, and vanilla JavaScript. Guide the snake around the board, eat red food to grow, and try to earn the highest score without hitting a wall or yourself.

## Getting started

Open `index.html` in a modern desktop browser. No installation, dependencies, build step, or server is required.

The game starts automatically, with the snake moving to the right.

## How to play

Use the arrow keys or WASD to steer:

| Direction | Arrow key | WASD key |
| --- | --- | --- |
| Up | ↑ | W |
| Down | ↓ | S |
| Left | ← | A |
| Right | → | D |

- Both uppercase and lowercase WASD keys work.
- Eat the glowing red food to grow by one segment and earn **1 point**.
- You cannot reverse directly into the opposite direction.
- Avoid the walls and your own body. Hitting either ends the game; the board does not wrap.
- After game over, click **Restart** below the board to begin again with a fresh snake and a score of zero.

## Features

- **Keyboard controls:** Arrow keys and WASD, with direct reversal prevention.
- **Grid-based gameplay:** A 400×400 canvas with a 20×20 grid and movement every 200 milliseconds.
- **Food and growth:** Random food placement on empty cells, with one extra segment per food eaten.
- **Live scoring:** The current score appears above the board.
- **Collision detection:** Wall and body collisions stop the game.
- **Game-over panel:** A centered, semi-transparent overlay shows the final score.
- **One-click restart:** Resets the snake, score, direction, food, and game timer without reloading the page.
- **Dark styling:** A slate background, faint board grid, rounded green segments, a lighter head, and glowing red food.
- **Stable layout:** Reserved space for the Restart button prevents the board from shifting when the game ends.
- **Self-contained:** All markup, styling, and game logic live in `index.html`, with no external libraries or assets.
