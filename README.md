# Murdle Companion

[Open the deduction grid](https://will-m-jackson.github.io/murdle-companion/)

An unofficial, spoiler-free notebook for solving Murdle mysteries on a phone or computer. Bring your own clues. The board records deductions and lets you test who might be lying without revealing the answer.

## Start a puzzle

1. Open **Setup**. Choose three, four or five items per category and either three or four categories. The fourth category adds motives.
2. Enter the names from your puzzle and press **Save**. Changing the dimensions clears the marks. Use **Undo** to reverse a change before reloading.
3. Select **Facts** for deductions that hold regardless of who lies. These marks appear in the centre of each square.

The stepped grid follows the book layout. Suspects and locations run across the top, with motives between them when enabled. Weapons and locations run down the left, followed by motives when enabled.

## Mark the grid

| Control | What it does |
| --- | --- |
| Cycle | Tap repeatedly to go from blank to ×, ✓, ? and back to blank. |
| Cross, Tick or Maybe | Place the chosen mark in one tap. Tap the same mark again to clear it. |
| Long press or right-click | Choose a numbered question mark or clear the current layer’s mark. |
| Zoom / Fit | Switch between larger squares and the compact view. |
| Undo / Redo | Step through recent edits in the current session. |

For an either/or clue, mark both possibilities with **?¹**. Use **?²** for the next pair. These are visual notes. The board won't resolve them for you.

## Test a potential liar

The letters follow the suspect order in Setup. **A** means the first suspect is lying, **B** means the second is lying, and so on. Select a letter to see the name and add coloured marks in that scenario’s corner. The fifth scenario uses the top centre.

- Turn **Overlay** off to see just the selected scenario and Facts. Select Facts with Overlay off to hide every scenario.
- Turn **Overlay** on to compare all remaining scenarios.
- **Discard** hides a scenario and keeps its marks. Select its crossed-out letter and choose **Restore** to bring it back.

## Optional checks

In **Setup**, enable automatic crosses to rule out other squares in a tick’s row and column within the same block. Removing the tick removes crosses that depended on it. Manual marks stay in place.

Contradiction highlighting checks the active layer against Facts. It flags duplicate ticks, fully crossed rows or columns, and direct disagreements with Facts. A grid without warnings can still contain mistakes.

## Saving and starting over

The browser saves one puzzle automatically in local storage. Return to the same site in the same browser profile on the same device. There is no account or cloud sync. Clearing site data or closing a private browsing session can erase progress.

For a new puzzle of the same size, choose **Setup → Clear all marks**. This clears Facts and scenarios but keeps the names. Reopen Setup to change them.

## Run locally

Download [index.html](index.html) and open it in a browser. For a consistent local storage location, serve the repository from a fixed address with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). Local and hosted copies have separate saves.

The app is a single HTML file with embedded CSS and JavaScript. No build step or external dependencies are required. GitHub Pages publishes the root of the main branch. Check [GitHub Actions](https://github.com/will-m-jackson/murdle-companion/actions) for deployment status.
