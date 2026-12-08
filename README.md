# gol

Conway's Game of Life, animated in the terminal or on a canvas.

## Background

The Game of Life was invented by the mathematician John Conway in 1970. It has no players rather is
a grid of cells changing, one generation to the next. Watch as the patterns grow, move, and die out.

### Rules

Every cell is alive or dead and has eight neighbors.

Each generation is determined from the state of the cells in the grid:

1. A live cell with fewer than two live neighbors dies, as if by underpopulation.
2. A live cell with two or three live neighbors lives on to the next generation.
3. A live cell with more than three live neighbors dies, as if by overpopulation.
4. A dead cell with exactly three live neighbors becomes a live cell, as if by reproduction.

## In the terminal

```sh
npx @julianone/gol
```

The game fills the terminal window. Press `Ctrl+C` to stop. Needs Node.js 26 or later.

## In the browser

```sh
npm install @julianone/gol
```

```ts
import { Canvas, Simulation } from '@julianone/gol';

const element = document.querySelector('canvas');
if (element) {
	// Cells are 12x12 pixels
	const canvas = new Canvas(element, 12);
	const simulation = new Simulation(canvas);

	// Show a new generation every 100 ms.
	simulation.start(100);
}
```
A simulation has four things you can use:

- `start(100)` shows a generation right away, then one every 100 milliseconds.
- `stop()` pauses it. `start` carries on from where it stopped.
- `step()` shows a single generation, for a "next" button.
- `generation` is the number of generations shown so far.

## Just the game

`Grid` is the game on its own, with nothing drawn and no timer:

```ts
import { Grid } from '@julianone/gol';

const grid = new Grid(40, 20);

// A blinker: three live cells in a row.
grid.setAlive(1, 2, true);
grid.setAlive(2, 2, true);
grid.setAlive(3, 2, true);

grid.nextGeneration();

grid.isAlive(2, 1); // true: the row became a column
grid.population(); // 3
```

The grid wraps around: cells on one edge are neighbors of the cells on the opposite edge.

## Somewhere else

A simulation can draw anywhere. Instead of a `Canvas`, pass it any object with these two methods:

- `gridSize()` returns how many cells fit, as `{ cols, rows }`.
- `draw(grid)` shows the grid.

