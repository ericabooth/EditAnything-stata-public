# editanything

**One Stata command to quickly open *any* text file from your Stata command line in your Do-file Editor, Viewer, or OS default app, not just `.ado`.**

`editanything` is a drop-in upgrade to SSC's [`adoedit`](https://ideas.repec.org/c/boc/bocode/s457486.html). It searches the ado-path for the file you name (or goes to the exact file if path provided), opens it in the Do-file Editor by default (or view in the smcl viewer), and adds a stack of useful options for everything else you'd want to do with a text file from inside Stata.

```stata
editanything regress.ado                  // refuses to edit a system ado; lists safe options
editanything documentation.html           // edit an html or css file
editanything regress.sthlp, view          // read only a help file in the Viewer
editanything README.md                    // edit Markdown from the editor
editanything analysis.py                  // ...or Python, R, CSV, JSON, ...
editanything new_helper, new              // start a brand-new .ado
editanything mymodel.do, clipboard        // copy file contents to clipboard
editanything ttest, replace               // clone a base ado into PERSONAL
editanything report.pdf, external         // hand off to the OS default app
```

---

## Why you'd reach for this

- **It's not just `.ado`.** `.sthlp`, `.hlp`, `.smcl`, `.do`, `.mata`, `.md`, `.html`, `.tex`, `.csv`, `.tsv`, `.txt`, `.raw`, `.log`, `.R`, `.py`, `.json`, `.yaml`, `.toml`, `.ini`, `.sql`, `.sh`, `.bat`, ... all open the same way.
- **It finds the file.** Searches the current directory, the full Stata ado-path, and `PERSONAL`, so `editanything estout` works without you knowing where the file is stored. Stata's own ado-files are found too, but they are not opened for editing (see `replace` and `force`).
- **It won't clobber Stata.** It will not edit `/ado/base/` and `/ado/updates/` files in place. Use `replace` to clone the file into `PERSONAL` first; your edits survive Stata updates.
- **Right tool for the job.**
  - `editor` (default): open in the Do-file Editor.
  - `view`: render `.sthlp`/`.smcl` in the Viewer; show other text as-is.
  - `external`: let the OS open it (BBEdit, VS Code, Notepad++, Preview, Excel, ...). Paths with spaces, accents and apostrophes are passed intact, and an opener failure is reported (rc 691).
  - `showpath`: return the clickable path without opening anything.
  - `clipboard`: copy the file's contents to the system clipboard. A failed or missing `pbcopy`/`xclip` is reported (rc 691).
- **`new`-as-an-option** spins up an empty file and opens it.
- **Returns the absolute path** in `r(file)` for scripting.

---

## Install

```stata
ssc install editanything
```

To install the development version from this repository instead:

```stata
net install editanything, from("https://raw.githubusercontent.com/ericabooth/EditAnything-stata-public/main/") replace
help editanything
```

Or drop `editanything.ado` and `editanything.sthlp` anywhere on your Stata `adopath` (e.g. `c(sysdir_personal)`).

Requires Stata 14+.

<img width="2400" height="1260" alt="editanything" src="assets/editanything.png" />

---

## Quick examples

### Edit any ado on your path

```stata
editanything estout            // finds estout.ado on the ado-path
editanything outreg2.ado
```

### Render a help file instead of editing it

```stata
editanything regress.sthlp, view
```

`view` renders SMCL for `.sthlp`, `.hlp`, and `.smcl` files; everything else is shown as raw text via `view ..., asis`.

### Open a Python / R / Markdown file from Stata

```stata
editanything pipeline.py
editanything cleanup.R
editanything project_notes.md
editanything config/settings.toml
```

### Peek at a (not large) CSV file without `import delimited`-ing it

```stata
editanything raw/survey_responses.csv, view
```

### Safely customize a Stata-supplied ado (wrapper or alternative to -adoedit- from SSC)

```stata
editanything ttest, replace
```

That copies `…/ado/base/t/ttest.ado` into your `PERSONAL` directory and opens **the copy**, so Stata updates won't overwrite your changes.

### Start a brand-new file

```stata
editanything new_helper, new                 // creates new_helper.ado in cwd
editanything project_notes, new ext(md)      // creates project_notes.md
```

### Hand a large file off to your OS editor

```stata
editanything massive_analysis.log, external
editanything quarterly_report.pdf, external
editanything roster.xlsx, external
```

### Use the path in a script

```stata
editanything regress, showpath
local path "`r(file)'"
display "regress.ado lives at: `path'"
```

### Copy a snippet to the clipboard

```stata
editanything mymodel.do, clipboard
```

Uses `pbcopy` on macOS, `clip` on Windows, `xclip` on Linux.

---

## Options at a glance

| Option | What it does |
| --- | --- |
| `editor` | Open in the Do-file Editor *(default)* |
| `view` | Open read-only in the Viewer (renders SMCL for `.sthlp`/`.hlp`/`.smcl`) |
| `external` | Hand off to the OS default application |
| `showpath` | Print a clickable path; do not open anything |
| `clipboard` | Copy contents to the system clipboard |
| `extension(str)` | Default extension to try when filename has none (default `ado`) |
| `personal` | Search `c(sysdir_personal)` first |
| `new` | Create a brand-new empty file at `filename`, then open it |
| `replace` | Clone a `base/`/`updates/` ado into PERSONAL, then open the copy |
| `force` | Edit a Stata-supplied file in place anyway |
| `quietly` | Suppress the file-info banner |

Full reference: `help editanything` after install.

---

## Returns

| Return | What it is |
| --- | --- |
| `r(file)` | Absolute file path (relative hits are resolved against the working folder; a leading `~/` is expanded) |
| `r(basename)` | Filename portion only |
| `r(extension)` | Detected extension (lowercased, no dot) |
| `r(size)` | File size in bytes (when detectable) |

---

## Behavior notes

- **Resolution order.** `personal` (if set) → cwd / given path → `findfile` (full ado-path) → default-extension fallback → PERSONAL fallback. The first hit wins.
- **Extension fallbacks.** With the default `extension(ado)`, if `editanything foo` doesn't find `foo` or `foo.ado`, it also tries `foo.sthlp`, `foo.hlp`, then `foo.do`.
- **Large files.** Very large files are slow in the Do-file Editor; `external` is usually the right call.
- **Stata-supplied files.** Anything under `/ado/base/` or `/ado/updates/` is not opened for editing (the alternatives are printed and the command exits with rc 0) unless you pass `replace` (recommended) or `force`. The Viewer (`view`) and clipboard/external modes always work, because they don't modify the file.
- **Mutually-exclusive open modes.** Only one of `editor`, `view`, `external`, `showpath`, `clipboard` may be specified.

---
## Installation notes

The install command is under [Install](#install). To confirm it installed and try it:

```stata
which editanything
help editanything
editanything regress, showpath
```

To update to a newer version later, run the install line again. To remove the package:

```stata
ado uninstall editanything
```

If Stata says that the criterion matches more than one package, an earlier update left a second entry in Stata's package list. Type `adoupdate editanything` first, which removes the extra entry, and then uninstall.

---

## Companion book

`editanything` is used in Chapter 15 of:

Booth, E. A., and E. Teas. January 2027. *Applied Program Evaluation Using Stata:
A Practical Workflow from Data to Deliverables*. Austin, TX: Applied Evidence Press.
<https://ericabooth.github.io/applied-evaluation-stata/>

## Authors

Eric A. Booth · Sr Researcher, Texas 2036 · [eric.a.booth@gmail.com](mailto:eric.a.booth@gmail.com) · [@ericabooth](https://github.com/ericabooth)

Elizabeth Teas · Sr Research Scientist, Far Harbor, LLC ·
[easohns@gmail.com](mailto:easohns@gmail.com)

Issues and PRs welcome.

## Changelog
- **2.0.2 (2026-11-09)**: `r(file)` and the banner always contain an absolute path. Files found in or relative to the working folder used to come back relative, and `replace` returned an unexpanded `~` path. `clipboard` reports a failed or missing `pbcopy`/`xclip` instead of always reporting success. The `doedit` failure message shows its return code, and suggested follow-up commands quote the full path. The Stata < 11 size guard, which could never run, is gone.
- **2.0.1 (2026-11-09)**: `external` now passes the real path to the opener. 2.0.0 passed Stata compound quotes to `open`/`start`/`xdg-open`, so the OS got a path that does not exist while the command still printed success. Opener failures on macOS and Linux are now reported with rc 691.
