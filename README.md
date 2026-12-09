# T-Rex Runner

An endless-runner game in the style of the Chrome offline dinosaur, written in JavaScript with p5.js and p5.play. It was one of my first programming projects, written in 2021.

**[Play it in the browser](https://adityakhannaa.github.io/trex/)**

## Gameplay

- Press **Space** to jump over the obstacles, which are picked at random from six cactus sprites.
- The score rises with distance, and the game speeds up as the score grows.
- A checkpoint sound plays every 100 points, and the scene switches to night between 1,000 and 1,500.
- After a collision, click the restart icon to play again.

## How it works

- `sketch.js` holds the whole game: sprite setup, a `PLAY`/`END` game-state switch, randomised obstacle and cloud spawning every few frames, collision checks and score keeping.
- Obstacles and clouds are created in sprite groups, so they can be stopped and cleared together on game over.
- Ground velocity is tied to the score (`-(4 + 3 * score / 100)`), which increases the difficulty gradually.

## Run locally

```bash
git clone https://github.com/Adityakhannaa/trex.git
cd trex
python3 -m http.server 8000
```

Then open `http://localhost:8000`. A local server is needed because browsers block loading images and sounds from `file://` pages.

## Files

| File | Purpose |
|---|---|
| `index.html` | Loads the libraries and the game |
| `sketch.js` | Game logic |
| `p5.js`, `p5.play.js`, `p5.sound.min.js`, `p5.dom.min.js` | Libraries, bundled so the game runs offline |
| `*.png`, `*.mp3` | Sprites and sound effects |
