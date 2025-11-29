## 🕹️ Team Pulsefire Platformer - README

This is a simple, level-based 2D platformer game built entirely with **HTML, CSS, and pure JavaScript** using the `<canvas>` element. The game is designed to be a quick and challenging test of platforming skill and timing.

---

## 🎮 How to Play

### Goal
Navigate the player character (the **cyan square**) from the start position on the left to the **green finish line** on the right of the screen without hitting any **red obstacles** or falling off the bottom of the screen.

You must complete each level within the given **time limit** (displayed in the top-right corner). Successfully completing a level advances you to the next, more challenging one.

### Controls
| Action | Key |
| :--- | :--- |
| **Move Left** | $\leftarrow$ **(Left Arrow Key)** |
| **Move Right** | $\rightarrow$ **(Right Arrow Key)** |
| **Jump** | **Spacebar** |

### Mechanics
* **Double Jump:** The player has a double jump ability. Press the **Spacebar** while in the air to get a second boost! Use it wisely to clear large gaps or reach high platforms.
* **Gravity:** The player is affected by gravity, so your jumps will follow a natural arc.
* **Hazards:** Touching any **red obstacle** or falling below the bottom of the canvas results in a game over, and you'll be prompted to retry the level.
* **Level Progression:** The game has **5 unique levels**. Clearing the last one results in a "All Levels Clear!" victory message.

---

## 💻 Technical Details

The game is contained within a single HTML file (`first.html`) and uses the following structure:

* **HTML:** Sets up the basic structure, including the `<canvas>` for the game, and the **Start**, **Retry**, and **Welcome** message buttons/dialogs.
* **CSS:** Provides the styling for a dark, futuristic aesthetic and centers the game on the screen.
* **JavaScript:** The core logic runs inside a `<script>` tag and handles:
    * **Game Loop:** The `gameLoop` function uses `requestAnimationFrame` for smooth updates.
    * **Physics:** Applies basic gravity and handles movement, including acceleration, velocity, and ground collision.
    * **Collision Detection:** Simple Axis-Aligned Bounding Box (AABB) collision checks are used to detect interactions with obstacles and the finish line.
    * **Level Data:** The `levels` array stores the unique positions and dimensions of obstacles and the finish line for each of the 5 stages.

This video discusses general principles that make a platformer game feel fun to play.

[5 tips for better platformer controls](https://www.youtube.com/watch?v=Bsy8pknHc0M)


http://googleusercontent.com/youtube_content/0
