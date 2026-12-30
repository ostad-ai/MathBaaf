# 🔢 MathBaaf v0.1.1 – The Mathematical Weaver

**MathBaaf** is a free, offline desktop equation editor and LaTeX renderer for Windows. It helps you write, edit, preview, and export mathematical formulas through an intuitive editing interface, a rich mathematical symbol palette, and dedicated visual equation-building tools.

Write mathematical expressions with a live MathJax-powered preview, then export your work as SVG or high-resolution PNG. No separate LaTeX installation is required.

> **Version 0.1.1** is a maintenance update following **v0.1**. It fixes excessive blank space in the preview when displaying long, multi-line formulas and refreshes the User Guide and About information. The original full Windows package remains available in the v0.1 release; v0.1.1 is distributed as a smaller executable update.

---

## 🖼️ Application Preview

<table>
<tr>
<td>
<img src="Media/ver-0-0.jpg" alt="MathBaaf application window from version 0.0" width="500"/>
<br/>
Figure 1: MathBaaf, version 0.0.
</td>
<td>
<img src="Media/ver-0-1.jpg" alt="MathBaaf application window from version 0.1" width="500"/>
<br/>
Figure 2: MathBaaf, version 0.1. The screenshots show the earlier application release; the current release is v0.1.1.
</td>
</tr>
</table>

---

## ✨ Features

- **🖋️ Live Formula Preview** – See mathematical expressions rendered as you type, powered by MathJax 3.
- **🧰 Rich Mathematical Symbol Palette** – Insert fractions, roots, Greek letters, calculus symbols, operators, relations, arrows, matrices, environments, colors, decorations, and many other mathematical constructs.
- **🧩 Visual Equation Editor** – Build and edit mathematical structures such as fractions, radicals, scripts, groups, integrals, and large operators through a structured visual interface.
- **📐 Equation Alignment Builder** – Create multi-line aligned equations by entering expressions and selecting their relation or alignment point.
- **▦ Matrix & Cases Builder** – Construct matrices, determinants, and piecewise/cases expressions using visual rows and columns.
- **🔢 Equation Numbering and References** – Insert numbered equations with labels and refer to them elsewhere in the same document. Equation numbers and references are resolved in the preview while the original LaTeX source remains in the editor.
- **⌕ Command Center** – Search for commands, symbols, and application actions. Review and reuse recent or favorite commands.
- **🔍 Magnifier Tool** – Use a circular, draggable magnifying lens to inspect details on the formula canvas.
- **🎨 Light and Dark Modes** – Switch the application appearance.
- **📤 Export and Copy** – Open the unified Export / Copy window to save formulas as SVG or high-resolution PNG, choose a transparent or white PNG background, and copy formula images.
- **↶ Undo and Redo** – Revert and restore document edits.
- **⌨️ Keyboard Shortcuts** – Insert common mathematical structures quickly, toggle display mode, open the Command Center, or access help.
- **📂 Portable Windows Package** – Distributed as ZIP archives. Keep the executable together with its supporting files and folders. No separate LaTeX installation is required.

---

## 📘 Formula-Writing Tutorial

New to LaTeX or want practical examples? Follow the **[MathBaaf Formula-Writing Tutorial](docs/FORMULA_WRITING_TUTORIAL.md)**. It covers the basics, fractions, roots, Greek letters, sums and integrals, text and braces, multi-line alignment, matrices, cases, equation numbering, references, and exporting your work.

---

## 🆕 What's New in v0.1.1

- **Fixed excessive preview scrolling** – Removed the unnecessary blank area below long, multi-line display formulas. The MathJax accessibility MathML element is kept available but constrained so it does not extend the preview's scrollable area.
- **Updated User Guide** – Refreshed the instructions to cover the current equation-building, numbering, referencing, and export workflows.
- **Updated About window** – Updated the displayed application version to v0.1.1.
- **Updated version metadata** – Synchronized the application, assembly, file, and informational version values for the v0.1.1 build.

---

## 🚀 Download and Installation

MathBaaf v0.1.1 is provided as a small executable update for users who already have the complete v0.1 application package.

### Existing MathBaaf users (v0.1 → v0.1.1)

1. Open the **Releases** section of this GitHub repository.
2. Under the **MathBaaf v0.1.1** release, download **`MathBaaf.zip`**.
3. Extract the ZIP file to a temporary folder.
4. Close MathBaaf if it is running.
5. Back up the existing `MathBaaf.exe` in your MathBaaf application folder.
6. Copy the new `MathBaaf.exe` from the extracted update into that application folder, replacing the old executable.
7. Launch `MathBaaf.exe`.

**Important:** `MathBaaf.zip` is an executable-only update, not a complete installation package. Keep the supporting files and folders from your existing v0.1 installation in place. Do not delete or replace `MathJaxLocal`, native DLLs, runtime assets, or other application dependencies with files from the update ZIP.

### First-time installation

1. Download the complete **`MathBaafv01.zip`** package from the **MathBaaf v0.1** release.
2. Extract the entire archive into a folder of your choice.
3. Keep all extracted files and folders together; do not move `MathBaaf.exe` away from its supporting files.
4. Apply the v0.1.1 executable update by following the steps above.
5. Double-click **`MathBaaf.exe`** to launch the updated application.

### Package details

| Item | Details |
|---|---|
| Current release | `v0.1.1` |
| Update archive | `MathBaaf.zip` (executable-only update) |
| Base full package | `MathBaafv01.zip` (from the v0.1 release) |
| Main executable | `MathBaaf.exe` |
| Platform | Windows x64 |
| Application framework | .NET 10 Windows Forms |
| Distribution | Portable ZIP package plus incremental executable update |

> **Important:** Extract ZIP archives before using their contents. Do not try to run `MathBaaf.exe` from inside a ZIP preview. The WebView2 Runtime is required on the Windows computer.

---

## 🧪 Usage

1. Launch `MathBaaf.exe`.
2. Type LaTeX into the editor, or use the toolbar and Insert menu to add symbols and mathematical structures.
3. View the rendered expression in the live preview pane as you edit.
4. Use **View → Display Mode** (or `Ctrl+D`) when you want a display-style equation environment.
5. Use **Insert → Equation Alignment Builder**, **Matrix & Cases Builder**, or **Visual Equation Editor** to construct more complex expressions visually.
6. Use **Insert → Numbered Equation** to create a labelled numbered equation, then **Insert → Equation Reference** to insert a reference to it.
7. Open **File → Export / Copy…** to save the formula as SVG or PNG, or copy it as an image. The PNG export options include transparent or white backgrounds.
8. To inspect a detail of the formula, activate the **Magnifier** tool and hold the left mouse button while moving over the canvas.
9. Open the **Command Center** (`Ctrl+Shift+P`) to search for commands and symbols, and use Favorites or Recents to revisit useful items.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+N` | Create a new equation/document |
| `Ctrl+O` | Open a `.tex` file |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+Shift+F` | Insert a fraction (`\frac{}{}`) |
| `Ctrl+Shift+R` | Insert a square root (`\sqrt{}`) |
| `Ctrl+Shift+I` | Insert an integral (`\int_{}^{}`) |
| `Ctrl+Shift+L` | Insert a limit (`\lim_{x \to \infty}`) |
| `Ctrl+Shift+M` | Insert a matrix (`\begin{pmatrix}...\end{pmatrix}`) |
| `Ctrl+Shift+B` | Insert a binomial coefficient (`\binom{n}{k}`) |
| `Ctrl+Shift+G` | Insert a Greek letter (currently `\alpha`) |
| `Ctrl+Shift+T` | Insert a text command (`\text{}`) |
| `Ctrl+D` | Toggle Display Mode |
| `Ctrl+Shift+E` | Open the Export / Copy window |
| `Ctrl+Shift+C` | Open the Copy as Image workflow |
| `Ctrl+Shift+P` | Open the Command Center |
| `Ctrl+K` | Open the keyboard shortcuts section of the User Guide |
| `F1` | Open the User Guide |
| `Ctrl+Alt+F` | Add the current equation to Favorites |
| `Tab` | Jump to the next placeholder in an inserted snippet |

The Command Center (`Ctrl+Shift+P`) can also be used to search for commands, symbols, and application actions.

---

## 📦 Release History

- **v0.1.1** – Current maintenance update. Fixes excessive blank space in the preview for long, multi-line formulas and updates the User Guide and About window. Download `MathBaaf.zip` from the v0.1.1 GitHub Release; this is an executable-only update for an existing v0.1 installation.
- **v0.1** – First full portable Windows package. Download `MathBaafv01.zip` from the v0.1 GitHub Release. New installations should start with this complete package before applying v0.1.1.
- **v0.0** – Initial release of MathBaaf.

See the individual GitHub Release entries for release-specific notes and downloadable packages.

---

## 💬 Feedback

Questions, bug reports, and suggestions are welcome. Please use the repository's **Issues** section to report a problem or suggest an improvement.
