# Puzzle Generator (Earl Eagle Puzzle Constructor)

A fast Windows crossword puzzle generator, interactive solver, and printable worksheet creator built by Lewis Miller.

## Download

Get the latest Windows release from the Releases page:

**[Download Latest Release (v1.0.0)](https://github.com/Lewis-Miller/Puzzle-Generator/releases/latest)**

### Installation

1. Download **`PuzzleGenerator.zip`** from the [latest release](https://github.com/Lewis-Miller/Puzzle-Generator/releases/latest) and extract it to a folder.
2. Run **`PuzzleGenerator.exe`**. No installer or external runtime dependencies are required on Windows.
3. *(Optional)* To enable **Random Dictionary Puzzle** and **Random NY Times Puzzle** generation (plus linking extra words from large lists), download **`dictionary.rnd`** (~4.1 MB, 45,000+ English words) and/or **`nytimes.rnd`** (~17.1 MB, 695,000+ historical crossword entries) from the [same release](https://github.com/Lewis-Miller/Puzzle-Generator/releases/latest) and place them in the same folder as `PuzzleGenerator.exe`.

---

## Screenshots

### Generated Crossword & Interactive Solver
![Main Puzzle View](screenshots/ss7.png)

### Print Preview
![Print Preview](screenshots/ss8.png)

### Save Ink Mode (Grey Squares)
![Save Ink Mode](screenshots/ss9.png)

### Puzzle Generation Options Dialog
![Puzzle Generation Options](screenshots/ss10.png)

---

## Features

- **Fast Crossword Generation Engine:**
  - Indexed A-Z letter-coordinate placement with multi-crossing quadratic scoring, balanced center gravity, and randomized word-order / branching passes.
  - Supports grids up to **36x36**, automatic initial sizing, dynamic row expansion, connected-component island pruning, and automatic tight square bounding-box cropping.
- **Interactive Solver UI:**
  - Click any letter cell (or click a clue in the **Across** / **Down** lists) to highlight the full word in the grid and clue banner; click the same intersecting cell again to toggle between Across and Down.
  - Keyboard typing auto-advances along the active word, and `Backspace` clears and steps backward; arrow keys navigate the grid cleanly.
  - **Check** and **Reveal** menus for **Letter**, **Word**, or **Grid** (green/red feedback preserved when moving around the grid).
  - Live progress percentage and optional solve timer.
- **Save, Resume & Export:**
  - Save and resume in-progress puzzles using binary **`.pzl`** files (preserving grid letters and elapsed timer state).
  - **Print Preview** & **Print Options** (choose printer, clue font/size/bold, print quality, Save Ink grey squares, single-page or automatic two-page layout, and crisp 1-pixel shared grid borders).
  - **Import From Excel** (`.xls` / `.xlsx`, requires Microsoft Excel installed) to turn two-column spreadsheets (`Word`, `Clue`) into `.clu` lists.
- **Results, High Scores & Tuning:**
  - Browse every generated attempt using the navigation controls (`<<`, `<`, `GoTo`, `>`, `>>`).
  - **Results -> View High Scores** lists up to the top 50 generated candidates sorted by placed word count and score.
  - **Results -> Algorithm Benchmark...** lets you test and tweak generator scoring, expansion, and ordering parameters and write benchmark reports to `bench_results.txt` (also supports headless CLI runs via `PuzzleGenerator.exe /bench`).
- **Curated & Custom Clue Lists:**
  - Includes 9 ready-to-play `.clu` files: `African Animals`, `Birds`, `FieldsOfStudy` (580+ entries), `Movie Quotes`, `New Testament`, `New Testament 2`, `Skeleton`, `States`, and `Water`.
  - Link multiple extra `.clu` or `.rnd` word lists in **Options -> Custom >>** to fill gaps in custom puzzles.
  - Right-click any clue in the **Across** or **Down** list to edit its clue text everywhere (updating the grid, list, and `.clu` file). *(Note: "Update Definition" requires compiling from source with your own free Merriam-Webster API key.)*

---

## Creating Your Own Clue Files (`.clu`)

Any plain-text file with a `.clu` extension placed in the `PuzzleGenerator.exe` folder automatically appears under the **Puzzles** menu.

Format is one entry per line:

```text
WORD=Clue text on a single line
ANOTHERWORD=Another clue
```

- Answers must be at least 2 characters long (automatically uppercased) and have no internal line breaks.
- Lines without `=` are ignored.
- For lists larger than the **Max Words** setting (default `60`, configurable in **Options** including `0` for unlimited), the generator draws a fresh random sample up to that limit per attempt.

---

## Credits

- Created by **Lewis Miller**
- Community input, ideas, and testing contributions from VBForums: **SamOscarBrown**, **peterst**, **Arnoutdv**, **CreativeDreamer**, and **Elroy**.

## License

See [LICENSE.txt](LICENSE.txt) for binary distribution terms.
