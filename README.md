# Unicode Maze

A standalone webpage with no dependencies. Open `public/index.html` in a browser or visit [maze.xmit.dev](https://maze.xmit.dev/).

Choose a width and height from 1 to 60 cells. Difficulty changes how many wrong turns the route offers and uses the route length to break ties. Very small mazes can be identical at different difficulties. The same dimensions, difficulty, and seed reproduce the same maze.

Enter at the left arrow and exit at the right arrow. The print button prints the maze as shown, including the solution if it is visible.

The page embeds Maze Square, a WOFF2 font built from `maze-font.svg`. Each character takes up one square cell.

Deploy with `xmit maze.xmit.dev public`.
