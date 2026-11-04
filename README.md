# Snake Game using (JavaScript)

A classic **Snake Game** built using **vanilla JavaScript**, HTML, and CSS. The game runs directly in the browser and demonstrates core JavaScript concepts such as DOM manipulation, game loops, keyboard events, and basic game logic.

--->

## Features

* Grid-based snake movement
* Random food generation
* Score tracking
* High score tracking
* Game over detection
* Restart functionality
* Keyboard controls (Arrow keys)

--->

## Technologies Used

* HTML
* CSS
* JavaScript (Vanilla)

---

## How the Game Works

1. The game board is divided into a grid.
2. The snake moves continuously in the selected direction.
3. The player controls the snake using **arrow keys**.
4. When the snake eats food:

   * The snake grows.
   * The score increases.
5. The game ends if:

   * The snake hits the wall.
   * The snake collides with itself.

---

## Controls

| Key | Action     |
| --- | ---------- |
| ↑   | Move Up    |
| ↓   | Move Down  |
| ←   | Move Left  |
| →   | Move Right |

---

## Project Structure

```
snake-game/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

* **index.html** → Game layout
* **style.css** → Game styling and grid
* **script.js** → Game logic

---

## Game Logic Overview

The game uses a **grid-based system**:

* Each cell in the grid represents a block.
* The snake is stored as an array of coordinates.

Example:

```javascript
let snake = [
  {x: 1, y: 3},
  {x: 1, y: 2},
  {x: 1, y: 1}
];
```

### Game Loop

The game runs using `setInterval()` which updates:

1. Snake movement
2. Food collision
3. Game over detection
4. Rendering of snake and food

---

## Running the Game

1. Clone the repository

```
git clone https://github.com/your-username/snake-game.git
```

2. Open the project folder.

3. Run the game by opening:

```
index.html
```

in your browser.

---

## Future Improvements

* Add sound effects
* Mobile touch controls
* Difficulty levels
* Snake self-collision detection
* Pause feature

---

## Learning Outcomes

This project helps practice:

* JavaScript game logic
* DOM manipulation
* Event listeners
* Arrays and objects
* Game loops

---

## License

This project is open source and free to use for learning purposes.
