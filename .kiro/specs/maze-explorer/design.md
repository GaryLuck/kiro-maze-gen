# Design Document: Maze Explorer

## Overview

The Maze Explorer is a client-side web application that generates and solves mazes with animated visualization. The system consists of four main subsystems:

1. **Maze Generator**: Creates mazes using three algorithms (Recursive Backtracking, Prim's, Kruskal's)
2. **Maze Solver**: Finds paths using three algorithms (BFS, DFS, A*)
3. **Visualizer**: Renders the maze on HTML5 Canvas and animates the solving process
4. **Control Panel**: Provides UI for algorithm selection and animation controls

The entire application is packaged as a single HTML file with inline JavaScript and CSS, enabling offline use and easy distribution.

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                     Maze Explorer App                        │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Control    │  │     Maze     │  │     Maze     │     │
│  │    Panel     │──│  Generator   │  │   Solver     │     │
│  │              │  │              │  │              │     │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘     │
│         │                 │                  │              │
│         └─────────────────┼──────────────────┘              │
│                           │                                 │
│                    ┌──────▼───────┐                         │
│                    │  Visualizer  │                         │
│                    │   (Canvas)   │                         │
│                    └──────────────┘                         │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

1. User selects algorithms and size via Control Panel
2. Control Panel triggers Maze Generator with selected parameters
3. Maze Generator creates grid structure and returns maze data
4. Visualizer renders the maze on Canvas
5. User initiates solving via Control Panel
6. Maze Solver executes pathfinding algorithm step-by-step
7. Each step is passed to Visualizer for animated rendering
8. Control Panel manages animation state (play/pause/reset)

### Single File Architecture

The application uses a single HTML file structure:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    /* All CSS inline */
  </style>
</head>
<body>
  <!-- UI elements -->
  <script>
    // All JavaScript inline
  </script>
</body>
</html>
```

## Components and Interfaces

### 1. Grid Data Structure

The core data structure representing the maze:

```javascript
class Grid {
  constructor(width, height) {
    this.width = width;
    this.height = height;
    this.cells = Array(height).fill(null).map(() => 
      Array(width).fill(null).map(() => new Cell())
    );
    this.start = { row: 0, col: 0 };
    this.end = { row: height - 1, col: width - 1 };
  }
  
  getCell(row, col) { /* ... */ }
  getNeighbors(row, col) { /* ... */ }
  isValid(row, col) { /* ... */ }
  reset() { /* ... */ }
}

class Cell {
  constructor() {
    this.isWall = true;  // Start with all walls
    this.isExplored = false;
    this.isPath = false;
    this.parent = null;  // For path reconstruction
  }
}
```

### 2. Maze Generator Interface

```javascript
class MazeGenerator {
  generate(grid, algorithm) {
    switch(algorithm) {
      case 'recursive-backtracking':
        return this.recursiveBacktracking(grid);
      case 'prims':
        return this.prims(grid);
      case 'kruskals':
        return this.kruskals(grid);
    }
  }
  
  recursiveBacktracking(grid) {
    // DFS-based maze generation
    // 1. Start at random cell, mark as path
    // 2. Choose random unvisited neighbor
    // 3. Remove wall between current and neighbor
    // 4. Recursively visit neighbor
    // 5. Backtrack when no unvisited neighbors
  }
  
  prims(grid) {
    // Minimum spanning tree approach
    // 1. Start with random cell as path
    // 2. Add walls of that cell to frontier
    // 3. Pick random wall from frontier
    // 4. If cell on other side is wall, make it path
    // 5. Add new walls to frontier
    // 6. Repeat until frontier empty
  }
  
  kruskals(grid) {
    // Union-find based approach
    // 1. Treat each cell as separate set
    // 2. Create list of all walls between cells
    // 3. Randomly shuffle walls
    // 4. For each wall, if cells on both sides in different sets:
    //    - Remove wall
    //    - Union the sets
  }
}
```

### 3. Maze Solver Interface

```javascript
class MazeSolver {
  constructor(visualizer) {
    this.visualizer = visualizer;
    this.animationSpeed = 50;
    this.isPaused = false;
    this.isStopped = false;
  }
  
  async solve(grid, algorithm) {
    switch(algorithm) {
      case 'bfs':
        return await this.bfs(grid);
      case 'dfs':
        return await this.dfs(grid);
      case 'astar':
        return await this.astar(grid);
    }
  }
  
  async bfs(grid) {
    // Breadth-first search
    // 1. Initialize queue with start cell
    // 2. While queue not empty:
    //    - Dequeue cell
    //    - Mark as explored
    //    - Visualize step
    //    - If end cell, reconstruct path
    //    - Enqueue unvisited neighbors
  }
  
  async dfs(grid) {
    // Depth-first search
    // 1. Initialize stack with start cell
    // 2. While stack not empty:
    //    - Pop cell
    //    - Mark as explored
    //    - Visualize step
    //    - If end cell, reconstruct path
    //    - Push unvisited neighbors
  }
  
  async astar(grid) {
    // A* heuristic search
    // 1. Initialize priority queue with start cell (f = 0)
    // 2. While queue not empty:
    //    - Dequeue cell with lowest f score
    //    - Mark as explored
    //    - Visualize step
    //    - If end cell, reconstruct path
    //    - For each neighbor:
    //      - Calculate g (cost from start)
    //      - Calculate h (Manhattan distance to end)
    //      - Calculate f = g + h
    //      - Add to queue if better path
  }
  
  async visualizeStep(cell) {
    if (this.isStopped) return;
    while (this.isPaused) {
      await this.sleep(100);
    }
    this.visualizer.drawCell(cell);
    await this.sleep(this.animationSpeed);
  }
  
  reconstructPath(grid, endCell) {
    // Trace parent pointers from end to start
    // Mark cells as solution path
  }
}
```

### 4. Visualizer Interface

```javascript
class Visualizer {
  constructor(canvas) {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.cellSize = 0;
    this.grid = null;
  }
  
  setGrid(grid) {
    this.grid = grid;
    this.calculateCellSize();
    this.drawGrid();
  }
  
  calculateCellSize() {
    // Fit grid to canvas with padding
    const padding = 20;
    const availableWidth = this.canvas.width - 2 * padding;
    const availableHeight = this.canvas.height - 2 * padding;
    this.cellSize = Math.min(
      availableWidth / this.grid.width,
      availableHeight / this.grid.height
    );
  }
  
  drawGrid() {
    // Clear canvas
    // Draw all cells
    for (let row = 0; row < this.grid.height; row++) {
      for (let col = 0; col < this.grid.width; col++) {
        this.drawCell(row, col);
      }
    }
  }
  
  drawCell(row, col) {
    const cell = this.grid.getCell(row, col);
    const x = col * this.cellSize;
    const y = row * this.cellSize;
    
    // Determine color based on cell state
    let color;
    if (row === this.grid.start.row && col === this.grid.start.col) {
      color = '#00FF00'; // Green for start
    } else if (row === this.grid.end.row && col === this.grid.end.col) {
      color = '#FF0000'; // Red for end
    } else if (cell.isPath) {
      color = '#FFFF00'; // Yellow for solution path
    } else if (cell.isExplored) {
      color = '#9370DB'; // Purple for explored
    } else if (cell.isWall) {
      color = '#000000'; // Black for walls
    } else {
      color = '#FFFFFF'; // White for open paths
    }
    
    this.ctx.fillStyle = color;
    this.ctx.fillRect(x, y, this.cellSize, this.cellSize);
    
    // Draw grid lines
    this.ctx.strokeStyle = '#CCCCCC';
    this.ctx.strokeRect(x, y, this.cellSize, this.cellSize);
  }
}
```

### 5. Control Panel Interface

```javascript
class ControlPanel {
  constructor(mazeGenerator, mazeSolver, visualizer) {
    this.mazeGenerator = mazeGenerator;
    this.mazeSolver = mazeSolver;
    this.visualizer = visualizer;
    this.currentGrid = null;
    
    this.initializeEventListeners();
  }
  
  initializeEventListeners() {
    // Size selection
    document.getElementById('size-select').addEventListener('change', 
      (e) => this.handleSizeChange(e.target.value));
    
    // Generation algorithm selection
    document.getElementById('gen-algo-select').addEventListener('change',
      (e) => this.handleGenAlgoChange(e.target.value));
    
    // Solving algorithm selection
    document.getElementById('solve-algo-select').addEventListener('change',
      (e) => this.handleSolveAlgoChange(e.target.value));
    
    // Control buttons
    document.getElementById('generate-btn').addEventListener('click',
      () => this.generateMaze());
    document.getElementById('play-btn').addEventListener('click',
      () => this.play());
    document.getElementById('pause-btn').addEventListener('click',
      () => this.pause());
    document.getElementById('reset-btn').addEventListener('click',
      () => this.reset());
    
    // Speed control
    document.getElementById('speed-select').addEventListener('change',
      (e) => this.handleSpeedChange(e.target.value));
  }
  
  generateMaze() {
    const size = this.getSelectedSize();
    const algorithm = this.getSelectedGenAlgorithm();
    
    this.currentGrid = new Grid(size, size);
    this.mazeGenerator.generate(this.currentGrid, algorithm);
    this.visualizer.setGrid(this.currentGrid);
    this.updateGenAlgoInfo(algorithm);
  }
  
  async play() {
    if (!this.currentGrid) return;
    
    const algorithm = this.getSelectedSolveAlgorithm();
    this.mazeSolver.isPaused = false;
    this.mazeSolver.isStopped = false;
    
    await this.mazeSolver.solve(this.currentGrid, algorithm);
  }
  
  pause() {
    this.mazeSolver.isPaused = true;
  }
  
  reset() {
    this.mazeSolver.isStopped = true;
    this.currentGrid.reset();
    this.visualizer.drawGrid();
  }
  
  handleSpeedChange(speed) {
    const speedMap = {
      'slow': 100,
      'medium': 50,
      'fast': 10
    };
    this.mazeSolver.animationSpeed = speedMap[speed];
  }
  
  updateGenAlgoInfo(algorithm) {
    const info = {
      'recursive-backtracking': 'Uses depth-first search with backtracking. Creates long, winding passages with few dead ends.',
      'prims': 'Uses Prim\'s minimum spanning tree algorithm. Creates mazes with many short dead ends.',
      'kruskals': 'Uses Kruskal\'s minimum spanning tree algorithm. Creates mazes with a more uniform distribution of passages.'
    };
    document.getElementById('gen-algo-info').textContent = info[algorithm];
  }
  
  updateSolveAlgoInfo(algorithm) {
    const info = {
      'bfs': 'Explores all cells at distance k before exploring cells at distance k+1. Guarantees shortest path.',
      'dfs': 'Explores as far as possible along each branch before backtracking. Does not guarantee shortest path.',
      'astar': 'Uses Manhattan distance heuristic to guide search toward goal. Guarantees shortest path with optimal heuristic.'
    };
    document.getElementById('solve-algo-info').textContent = info[algorithm];
  }
}
```

## Data Models

### Cell State Model

```javascript
{
  isWall: boolean,      // true if cell is a wall, false if path
  isExplored: boolean,  // true if visited during solving
  isPath: boolean,      // true if part of solution path
  parent: {row, col}    // parent cell for path reconstruction (null if none)
}
```

### Grid Model

```javascript
{
  width: number,        // number of columns
  height: number,       // number of rows
  cells: Cell[][],      // 2D array of cells
  start: {row, col},    // starting position
  end: {row, col}       // ending position
}
```

### Configuration Model

```javascript
{
  size: 'small' | 'medium' | 'large',  // 15x15, 25x25, or 35x35
  genAlgorithm: 'recursive-backtracking' | 'prims' | 'kruskals',
  solveAlgorithm: 'bfs' | 'dfs' | 'astar',
  animationSpeed: number  // milliseconds between steps
}
```

### Animation State Model

```javascript
{
  isRunning: boolean,   // true if animation is playing
  isPaused: boolean,    // true if animation is paused
  isStopped: boolean,   // true if animation is stopped/reset
  currentStep: number   // current step in animation
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Cell Color Rendering

*For any* grid cell, the visualizer should render the correct color based on cell state: green for start position, red for end position, yellow for solution path cells, purple for explored cells, black for walls, and white for open path cells.

**Validates: Requirements 1.2, 1.3, 1.4, 1.5, 1.6, 1.7**

### Property 2: Generated Maze Connectivity

*For any* maze generated by any generation algorithm (Recursive Backtracking, Prim's, or Kruskal's), there must exist a valid path from the start cell to the end cell.

**Validates: Requirements 3.6**

### Property 3: Explored Cell Marking

*For any* maze and any solving algorithm, all cells visited during the pathfinding process should be marked as explored cells.

**Validates: Requirements 4.5**

### Property 4: Solution Path Marking

*For any* maze where a solving algorithm successfully finds the end cell, the final path from start to end should be marked as solution path cells.

**Validates: Requirements 4.6**

### Property 5: Reset Clears State

*For any* grid with explored cells and solution path cells, calling reset should clear all explored and solution path markings, returning the grid to its post-generation state.

**Validates: Requirements 5.6**

### Property 6: Solution Path Connectivity

*For any* solved maze, the solution path must form a connected sequence from the start cell to the end cell, with each cell in the path being a valid path cell (not a wall).

**Validates: Requirements 13.1**

### Property 7: Solution Path Adjacency

*For any* solved maze, all consecutive cells in the solution path must be adjacent (sharing an edge, not diagonal), ensuring the path is traversable.

**Validates: Requirements 13.2**

## Error Handling

### Maze Generation Errors

1. **Invalid Grid Dimensions**: If grid dimensions are less than 3x3, throw an error indicating minimum size requirements
2. **Generation Algorithm Failure**: If a generation algorithm fails to complete, log the error and fall back to Recursive Backtracking
3. **Disconnected Maze**: If generation produces a disconnected maze (no path from start to end), regenerate using the same algorithm

### Pathfinding Errors

1. **No Solution Exists**: If a solving algorithm exhausts all possibilities without finding the end cell, display a message indicating the maze is unsolvable (this should not occur with properly generated mazes)
2. **Invalid Start/End Positions**: If start or end positions are walls, throw an error indicating invalid configuration
3. **Algorithm Interruption**: If solving is stopped mid-execution, clean up state and allow restart

### Rendering Errors

1. **Canvas Not Available**: If Canvas API is not supported, display a message indicating browser compatibility requirements
2. **Invalid Cell Coordinates**: If attempting to render a cell outside grid bounds, log warning and skip rendering
3. **Rendering Performance**: If rendering takes longer than expected, log performance warning but continue execution

### User Input Errors

1. **Invalid Speed Selection**: If an invalid speed value is provided, default to medium speed (50ms)
2. **Invalid Algorithm Selection**: If an invalid algorithm name is provided, default to first available algorithm
3. **Invalid Size Selection**: If an invalid size is provided, default to medium (25x25)

### State Management Errors

1. **Solving Before Generation**: If user attempts to solve before generating a maze, display message prompting maze generation
2. **Concurrent Operations**: If user attempts to start a new operation while one is running, cancel the current operation and start the new one
3. **State Corruption**: If grid state becomes corrupted, offer to regenerate the maze

## Testing Strategy

### Unit Testing Approach

The Maze Explorer will use a dual testing approach combining traditional unit tests with property-based tests for comprehensive coverage.

**Unit Tests** will focus on:
- Specific examples of maze generation and solving
- Edge cases (empty grids, single-cell paths, unsolvable mazes)
- UI component rendering and event handling
- Integration between components
- Error conditions and error handling

**Property-Based Tests** will focus on:
- Universal properties that hold across all inputs
- Randomized testing of maze generation algorithms
- Randomized testing of pathfinding algorithms
- Comprehensive input coverage through randomization

### Property-Based Testing Configuration

We will use **fast-check** (JavaScript property-based testing library) for implementing property tests.

**Configuration Requirements:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `// Feature: maze-explorer, Property {number}: {property_text}`

### Test Organization

```
tests/
├── unit/
│   ├── grid.test.js              # Grid data structure tests
│   ├── maze-generator.test.js    # Generation algorithm tests
│   ├── maze-solver.test.js       # Solving algorithm tests
│   ├── visualizer.test.js        # Rendering tests
│   └── control-panel.test.js     # UI interaction tests
└── property/
    ├── generation.property.test.js   # Property 2
    ├── solving.property.test.js      # Properties 3, 4, 6, 7
    ├── rendering.property.test.js    # Property 1
    └── state.property.test.js        # Property 5
```

### Key Test Scenarios

**Maze Generation Tests:**
- Generate mazes of all sizes (small, medium, large)
- Test all three generation algorithms
- Verify connectivity (Property 2)
- Verify start and end cells are paths, not walls
- Test edge cases (minimum size grids)

**Pathfinding Tests:**
- Test all three solving algorithms on various maze configurations
- Verify explored cell marking (Property 3)
- Verify solution path marking (Property 4)
- Verify solution connectivity (Property 6)
- Verify solution adjacency (Property 7)
- Test unsolvable maze detection (edge case)
- Test BFS finds shortest path
- Test A* finds shortest path with optimal heuristic

**Rendering Tests:**
- Verify cell color rendering (Property 1)
- Test rendering at all supported sizes
- Test partial rendering (single cell updates)
- Test canvas initialization and cleanup

**State Management Tests:**
- Verify reset clears state (Property 5)
- Test play/pause/reset transitions
- Test speed changes during animation
- Test algorithm changes between runs

**Integration Tests:**
- Test complete workflow: generate → solve → reset
- Test UI interactions trigger correct backend operations
- Test animation timing and control
- Test initial page load state

### Property Test Examples

**Property 2: Generated Maze Connectivity**
```javascript
// Feature: maze-explorer, Property 2: Generated maze connectivity
fc.assert(
  fc.property(
    fc.constantFrom('recursive-backtracking', 'prims', 'kruskals'),
    fc.constantFrom(15, 25, 35),
    (algorithm, size) => {
      const grid = new Grid(size, size);
      const generator = new MazeGenerator();
      generator.generate(grid, algorithm);
      
      // Verify path exists from start to end using BFS
      return hasPath(grid, grid.start, grid.end);
    }
  ),
  { numRuns: 100 }
);
```

**Property 6: Solution Path Connectivity**
```javascript
// Feature: maze-explorer, Property 6: Solution path connectivity
fc.assert(
  fc.property(
    fc.constantFrom('bfs', 'dfs', 'astar'),
    generateValidMaze(), // Custom generator
    async (algorithm, grid) => {
      const solver = new MazeSolver(mockVisualizer);
      await solver.solve(grid, algorithm);
      
      const solutionCells = getSolutionCells(grid);
      return formsConnectedPath(solutionCells, grid.start, grid.end);
    }
  ),
  { numRuns: 100 }
);
```

### Manual Testing Checklist

Since this is a visual application, manual testing is also important:

- [ ] Verify visual appearance of all cell colors
- [ ] Verify smooth animation at all speed settings
- [ ] Verify UI responsiveness and button feedback
- [ ] Verify algorithm info panels update correctly
- [ ] Verify legend displays correctly
- [ ] Test in multiple browsers (Chrome, Firefox, Safari, Edge)
- [ ] Test on different screen sizes
- [ ] Verify single HTML file works when opened locally
- [ ] Verify no console errors during normal operation
- [ ] Verify accessibility (keyboard navigation, screen reader compatibility)

