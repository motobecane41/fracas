# Fracas

Original two-button brick breaker for Sailfish OS (SDL2, C, no assets:
everything is drawn with rectangles and the sounds are synthesized).

- Portrait. Hold the left half of the screen to move left, the right half to
  move right; both sides together launch the ball (it also leaves on its own
  after two seconds). Arrow keys work too.
- 10 levels (then they loop, faster), hard bricks (2 hits), steel bricks
  (unbreakable), bonuses: wide paddle, three balls, slow ball, extra life.
- Leaving the app pauses the game. Best score in
  `~/.local/share/fracas/fracas/best.txt`.

Build and install: `./deploy.sh` (phone IP in the unversioned `.phone`).
