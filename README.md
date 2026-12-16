# Mimic Logic Toolkit

A browser-based screenshot analyzer and puzzle solver for **Mimic Logic** puzzles.

The toolkit can read a puzzle screenshot, convert the detected information into an editable board, solve the puzzle across supported modes, and provide a step-by-step reasoning walkthrough.

> **Try the tool:** Replace this line with your GitHub Pages link after publishing.

## Features

- Analyze puzzle screenshots using OCR
- Paste screenshots directly with `Ctrl+V`
- Import screenshots from image files
- Correct OCR results before solving
- Enter puzzles manually without a screenshot
- Reconstruct chest colors, positions, statements, and marks
- Support multiple puzzle modes and special roles
- Identify chests that are guaranteed safe
- Identify chests that must be Mimics
- Generate a step-by-step reasoning walkthrough
- Recommend an Orb at genuine two-answer 50/50 positions
- Import and export puzzles using compact `ML2` codes
- Generate diagnostic reports for troubleshooting

## Quick Start

### Solve from a screenshot

1. Open the **Screenshot Analyzer** tab.
2. Paste a screenshot with `Ctrl+V`, or select an image file.
3. Wait for the screenshot to be analyzed.
4. Check the detected puzzle mode, counts, chest colors, statements, marks, and layout.
5. Correct anything that does not match the screenshot.
6. Select **Analyze & Send to Solver**.
7. Review the results in the **Puzzle Solver** tab.

OCR is not always perfect. A single incorrect statement or chest color can change the solution, so always compare the imported board with the original screenshot.

### Enter a puzzle manually

1. Open the **Puzzle Solver** tab.
2. Select the puzzle mode.
3. Enter the header counts.
4. Set the number of chests and rebuild the board if needed.
5. Enter each chest’s color, current mark, and statement.
6. Enable the reasoning walkthrough if desired.
7. Select **Solve current puzzle**.

## Understanding the Results

The solver separates chests into three basic categories:

- **Safe from Mimics:** The chest is not a Mimic in any complete answer that still fits the puzzle.
- **Must be a Mimic:** The chest is a Mimic in every complete answer that still fits the puzzle.
- **Unresolved:** Multiple valid answers remain, and the chest does not have the same role in all of them.

A chest should not be treated as safe merely because it is safe in one possible answer.

## Reasoning Walkthrough

The walkthrough is intended to show a usable solution path rather than a raw solver log.

Each step:

1. Quotes the exact statement being used.
2. Identifies
