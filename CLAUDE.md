# CLAUDE.md — Slitscan-Type

This file provides guidance for AI assistants working with this repository.

## Project Overview

**Slitscan-Type** is a creative typographic tool for Adobe Illustrator that generates visual compositions by slicing letterforms across every installed font. The output shows how a single character varies in shape across the full font library, with fonts sorted by letter width (widest to narrowest) and each slice assigned a random RGB color.

Reference and example output: http://jk-keller.com/slitscan-type-generator/
Original author: JK Keller (v1.0 2006-03-26, v1.1 2008-10-19)

---

## Repository Structure

```
Slitscan-Type/
├── CLAUDE.md                    # This file
├── README.md                    # End-user usage instructions
├── Slitscan_Type.jsx            # Main script — ExtendScript (Illustrator JS dialect)
├── Slitscan_Type.applescript    # Human-readable AppleScript (step 2 of workflow)
├── Slitscan_Type.scpt           # Compiled binary AppleScript (same logic, faster)
├── Slitscan_Type.aia            # Adobe Illustrator Actions (binary format)
└── .gitignore                   # Excludes .DS_Store
```

---

## Technology Stack

| Technology | Role |
|---|---|
| **ExtendScript (JSX)** | Core algorithmic logic; runs inside Adobe Illustrator |
| **AppleScript** | Orchestrates Illustrator UI automation for the pathfinder step |
| **Adobe Illustrator Actions (.aia)** | Two named actions: `ssUnalign` and `ssIntersect` |
| **Adobe Illustrator CS6+** | Runtime environment (macOS only) |

There is no build system, package manager, test framework, or CI/CD pipeline. This is a finished creative tool, not an evolving software project.

---

## How the Tool Works

The process runs in two sequential phases:

### Phase 1 — `Slitscan_Type.jsx` (ExtendScript)

1. Prompts the user for 1–2 letters (defaults to "JK").
2. Calls `ssSlitscan(aLetter)` for each letter.
3. Inside `ssSlitscan`:
   - Creates a new RGB Illustrator document.
   - Iterates over `textFonts` (Illustrator's built-in array of all installed fonts).
   - For each font, adds a 300pt text frame, converts it to outlines (`createOutline()`), and records the resulting group plus its width.
   - Fonts that throw on `createOutline()` or produce no compound path items are silently removed.
   - Sorts the collected `[groupObject, width]` pairs from widest to narrowest via `sortWidths()`.
   - Calculates horizontal slice boundaries (`ssRunningLeft`, `ssRunningRight`, `ssBaseSliceWidth`).
   - For each font group, adds a filled rectangle path inside the group (the "slice mask") with a random RGB fill.
   - Saves the document to `~/Slitscan-{letter}-{fontcount}.ai`.
4. Shows a summary alert with the font count.

### Phase 2 — `Slitscan_Type.applescript` / `Slitscan_Type.scpt`

1. Sets Illustrator to `never interact` mode (suppresses dialogs).
2. Runs the `ssUnalign` action from the `Slitscan` action set — removes pixel alignment.
3. Counts all group items in Layer 1 of the current document.
4. Iterates through groups in **reverse order**, selecting each group and running the `ssIntersect` action — applies the Pathfinder Intersect operation to clip each letter to its slice rectangle.

### Actions file — `Slitscan_Type.aia`

Must be loaded via the Illustrator Actions palette before running the AppleScript. Contains:
- **`ssUnalign`** — runs the Transform panel to disable pixel alignment.
- **`ssIntersect`** — runs Pathfinder intersection, then deselects all.

---

## Key Code Conventions

### ExtendScript (`Slitscan_Type.jsx`)

- **Namespace prefix:** All functions and primary variables are prefixed with `ss` (e.g., `ssSlitscan`, `ssPath`, `ssFonts`, `ssRunningLeft`).
- **Variable declaration:** `var` at the top of each function (no `let`/`const`; ExtendScript predates ES6).
- **Error handling:** `try/catch` only around `createOutline()` — fonts that fail are removed and execution continues.
- **Arrays:** Plain `Array(...)` constructor used throughout (not `[]` literals).
- **Document coordinates:** The document center is assumed to be at x=306. Letter groups are positioned with `ssObj.left = 306 - (ssObj.width / 2.0)`.
- **Slice geometry:** The slice rectangle path uses 8 anchor points (two vertical columns) defined by `ssRunningLeft`, `ssRunningRight`, and `ssBaseSliceWidth`. Coordinates extend from `ssDoc.height` to `-600` to fully cover the artboard vertically.
- **Output path:** Files are saved to `~/Slitscan-{letter}-{fontcount}.ai` (home directory, macOS tilde expansion).

### AppleScript (`Slitscan_Type.applescript`)

- Simple `tell application "Adobe Illustrator"` block.
- Uses `do script ... from ... without dialogs` to invoke named Illustrator actions.
- Iterates groups in **reverse** (`from ctr to 1 by -1`) to avoid index-shifting issues as the pathfinder modifies items in place.
- No error handling — failures in the pathfinder step are expected to be cleaned up manually per the README.

---

## Known Limitations & TODOs (from source comments)

- **macOS only:** Home folder path uses `~/` (tilde expansion). A Windows equivalent (`%USERPROFILE%`) is not implemented (line 42 TODO).
- **No letter deduplication:** Duplicate characters in the input string are processed twice.
- **No file browser:** Output path is hardcoded to `~/`; no dialog to choose location (line 44 TODO).
- **No special character escaping:** Characters with filesystem-unsafe names may cause save issues (line 45 TODO).
- **Pathfinder errors:** Some letterforms produce no result; those groups must be deleted manually.
- **Full character set mode:** Commented-out code at line 26 allows processing the entire ASCII printable range via `ssLetters == "basic"`.

---

## Development Workflow

There is no build or test command. To test changes to `Slitscan_Type.jsx`:

1. Open Adobe Illustrator (CS6 or later, macOS).
2. Load `Slitscan_Type.aia` via the Actions palette if not already loaded.
3. Run `File > Scripts > Other Scripts...` and select `Slitscan_Type.jsx`.
4. After Phase 1 completes, run `File > Scripts > Other Scripts...` and select `Slitscan_Type.scpt`.
5. Inspect the resulting `.ai` files saved to `~/`.

To test changes to `Slitscan_Type.applescript`, save as both `.applescript` (text) and compile to `.scpt` using Script Editor on macOS.

---

## Git Conventions

- **Main branch:** `master`
- **Feature branches:** `claude/<description>-<id>` (e.g., `claude/add-claude-documentation-bb1oY`)
- Commit messages are short and imperative (e.g., "fix project link", "switch files to not signify CS version").
- No commit hooks, linters, or automated checks are configured.

---

## What to Avoid When Modifying This Code

- Do not introduce ES6+ syntax (`let`, `const`, arrow functions, template literals, destructuring). ExtendScript's engine is based on ES3/ES5 and will reject modern syntax.
- Do not assume a Node.js or browser environment. All Illustrator-specific globals (`app`, `textFonts`, `DocumentColorSpace`, `RGBColor`, etc.) come from the Illustrator scripting host.
- Do not add dependencies or package managers — this is a single-file script with no module system.
- Do not change the output filename format `Slitscan-{letter}-{fontcount}.ai` without updating any downstream tooling that may expect it.
- The `ssPath` rectangle inside each font group is the mask for the pathfinder step — changing its geometry will break Phase 2 (AppleScript/Pathfinder intersection).
