# Implementation Plan: Maze Explorer

## Overview

This plan implements a single-file HTML application with inline JavaScript and CSS. The implementation follows a bottom-up approach: data structures first, then algorithms, then visualization, and finally UI integration. Property-based tests using fast-check are included as optional sub-tasks to validate correctness properties.

## Tasks

- [x] 1. Set up single HTML file structure and core data models
  - Create `maze-explorer.html` with basic HTML structure
  - Add inline CSS for layout and styling
  - Implement `Cell` class with state properties (isWall, isExplored, isPath, parent)
  - Implement `Grid` class with constructor, getCell, getNeighbors, isValid, and reset methods
  - Set up Canvas element with appropriate dimensions
  - _Requirements: 1.1, 9.1, 9.2, 9.3_

- [ ]* 1.1 Write property test for reset functionality
  - **Property 5: Reset clears state**
  - **Validates: Requirements 5.6**
  - Use fast-check to generate grids with random explored/path states
  - Verify reset clears all explored and solution path markings
  - _Requirements: 5.6_

- [x] 2. Implement maze generation algorithms
  - [x] 2.1 Create `MazeGenerator` class with generate method dispatcher
    - Implement method to dispatch to correct algorithm based on selection
    - _Requirements: 3.1, 3.5_
  
  - [x] 2.2 Implement Recursive Backtracking algorithm
    - Use DFS with backtracking to carve paths through walls
    - Start at random cell, recursively visit unvisited neighbors
    - Remove walls between current cell and chosen neighbor
    - _Requirements: 3.2_
  
  - [x] 2.3 Implement Prim's Algorithm
    - Use minimum spanning tree approach with frontier list
    - Start with random cell, add walls to frontier
    - Pick random wall, carve path if other side is unvisited
    - _Requirements: 3.3_
  
  - [x] 2.4 Implement Kruskal's Algorithm
    - Use union-find data structure for set management
    - Create list of all walls, shuffle randomly
    - Remove walls between cells in different sets, union sets
    - _Requirements: 3.4_

- [ ]* 2.5 Write property test for maze connectivity
  - **Property 2: Generated maze connectivity**
  - **Validates: Requirements 3.6**
  - Use fast-check to test all three generation algorithms with various sizes
  - Verify path exists from start to end using BFS validation
  - _Requirements: 3.6_

- [x] 3. Implement pathfinding algorithms
  - [x] 3.1 Create `MazeSolver` class with solve method dispatcher
    - Implement constructor with visualizer reference and animation state
    - Implement solve method to dispatch to correct algorithm
    - Implement visualizeStep method with pause/stop handling
    - Implement reconstructPath method for solution marking
    - _Requirements: 4.1, 4.5, 4.6_
  
  - [x] 3.2 Implement Breadth-First Search (BFS)
    - Use queue for frontier management
    - Mark cells as explored during traversal
    - Call visualizeStep for each explored cell
    - Reconstruct path when end cell is found
    - _Requirements: 4.2, 4.5, 4.6_
  
  - [x] 3.3 Implement Depth-First Search (DFS)
    - Use stack for frontier management
    - Mark cells as explored during traversal
    - Call visualizeStep for each explored cell
    - Reconstruct path when end cell is found
    - _Requirements: 4.3, 4.5, 4.6_
  
  - [x] 3.4 Implement A* Search
    - Use priority queue with f-score (g + h)
    - Calculate Manhattan distance heuristic
    - Mark cells as explored during traversal
    - Call visualizeStep for each explored cell
    - Reconstruct path when end cell is found
    - _Requirements: 4.4, 4.5, 4.6_

- [ ]* 3.5 Write property test for explored cell marking
  - **Property 3: Explored cell marking**
  - **Validates: Requirements 4.5**
  - Use fast-check to test all solving algorithms on various mazes
  - Verify all visited cells are marked as explored
  - _Requirements: 4.5_

- [ ]* 3.6 Write property test for solution path marking
  - **Property 4: Solution path marking**
  - **Validates: Requirements 4.6**
  - Use fast-check to test successful pathfinding scenarios
  - Verify final path from start to end is marked as solution path
  - _Requirements: 4.6_

- [ ]* 3.7 Write property test for solution path connectivity
  - **Property 6: Solution path connectivity**
  - **Validates: Requirements 13.1**
  - Use fast-check to test solved mazes
  - Verify solution path forms connected sequence from start to end
  - Verify all solution path cells are valid path cells (not walls)
  - _Requirements: 13.1_

- [ ]* 3.8 Write property test for solution path adjacency
  - **Property 7: Solution path adjacency**
  - **Validates: Requirements 13.2**
  - Use fast-check to test solved mazes
  - Verify consecutive cells in solution path are adjacent (not diagonal)
  - _Requirements: 13.2_

- [x] 4. Checkpoint - Ensure core algorithms work
  - Ensure all tests pass, ask the user if questions arise.

- [x] 5. Implement Canvas visualizer
  - [x] 5.1 Create `Visualizer` class with Canvas initialization
    - Implement constructor with canvas reference and context
    - Implement setGrid method with cell size calculation
    - Implement calculateCellSize to fit grid to canvas with padding
    - _Requirements: 1.1, 7.1_
  
  - [x] 5.2 Implement grid rendering methods
    - Implement drawGrid method to render all cells
    - Implement drawCell method with color logic based on cell state
    - Use color scheme: green (start), red (end), yellow (solution), purple (explored), black (walls), white (paths)
    - Draw grid lines for cell boundaries
    - _Requirements: 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 7.2_

- [ ]* 5.3 Write property test for cell color rendering
  - **Property 1: Cell color rendering**
  - **Validates: Requirements 1.2, 1.3, 1.4, 1.5, 1.6, 1.7**
  - Use fast-check to generate cells with various states
  - Verify correct color is determined for each cell state
  - _Requirements: 1.2, 1.3, 1.4, 1.5, 1.6, 1.7_

- [x] 6. Implement control panel UI and event handling
  - [x] 6.1 Create HTML UI elements
    - Add size selection dropdown (Small, Medium, Large)
    - Add generation algorithm dropdown (Recursive Backtracking, Prim's, Kruskal's)
    - Add solving algorithm dropdown (BFS, DFS, A*)
    - Add control buttons (Generate, Play, Pause, Reset)
    - Add speed selection dropdown (Slow, Medium, Fast)
    - Add algorithm information panels
    - Add color legend
    - _Requirements: 2.1, 3.1, 4.1, 5.1, 5.2, 5.3, 6.1, 10.1, 10.2, 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 11.7_
  
  - [x] 6.2 Create `ControlPanel` class with event listeners
    - Implement constructor with references to generator, solver, and visualizer
    - Implement initializeEventListeners for all UI controls
    - Implement event handlers for size, algorithm, and speed changes
    - _Requirements: 2.1, 3.1, 4.1, 6.1, 14.1, 14.3_
  
  - [x] 6.3 Implement maze generation control
    - Implement generateMaze method to create grid and trigger generation
    - Map size selection to grid dimensions (15x15, 25x25, 35x35)
    - Update visualizer with new grid after generation
    - Implement updateGenAlgoInfo to display algorithm descriptions
    - _Requirements: 2.2, 2.3, 2.4, 3.2, 3.3, 3.4, 10.1, 10.3, 14.2_
  
  - [x] 6.4 Implement solving animation controls
    - Implement play method to start solving with selected algorithm
    - Implement pause method to halt animation
    - Implement reset method to clear solution and explored cells
    - Implement handleSpeedChange to map speed selection to milliseconds (100ms, 50ms, 10ms)
    - Implement updateSolveAlgoInfo to display algorithm descriptions
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 6.2, 6.3, 6.4, 6.5, 10.2, 10.4, 14.1_

- [ ]* 6.5 Write unit tests for control panel interactions
  - Test button click handlers trigger correct methods
  - Test algorithm selection updates state correctly
  - Test speed changes apply to solver
  - Test UI responsiveness timing requirements
  - _Requirements: 14.1, 14.2, 14.3_

- [x] 7. Implement initial application state
  - [x] 7.1 Add application initialization on page load
    - Create instances of all classes (Grid, MazeGenerator, MazeSolver, Visualizer, ControlPanel)
    - Wire components together with proper references
    - Generate initial maze with default settings (Medium size, Recursive Backtracking)
    - Render initial maze on canvas
    - _Requirements: 8.1, 8.2, 8.3, 12.1, 12.2, 12.3_

- [ ]* 7.2 Write integration tests for complete workflow
  - Test generate → solve → reset workflow
  - Test algorithm switching between runs
  - Test animation timing and control flow
  - Test initial page load state
  - _Requirements: 8.1, 8.2, 8.3, 12.1, 12.2, 12.3_

- [x] 8. Final checkpoint and validation
  - Ensure all tests pass, ask the user if questions arise.
  - Verify single HTML file works when opened locally
  - Verify no external dependencies required
  - Verify all requirements are met

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Property-based tests use fast-check with minimum 100 iterations
- All code is inline within single HTML file (no external files)
- Implementation uses vanilla JavaScript (no frameworks)
- Canvas API is used for all rendering
- Animation uses async/await with setTimeout for step delays
