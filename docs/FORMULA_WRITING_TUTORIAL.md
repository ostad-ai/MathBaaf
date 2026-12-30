# MathBaaf Formula-Writing Tutorial

**A practical, step-by-step guide for MathBaaf v0.1.1**

MathBaaf is a Windows desktop equation editor with a live MathJax preview. You can write LaTeX directly, insert structures with the menus and toolbar, or use the visual equation-building tools. This tutorial starts with simple expressions and gradually moves to multi-line equations, matrices, equation numbering, and export.

> **Important:** MathBaaf is an equation editor, not a full LaTeX document compiler. Enter the mathematical content in the editor; you normally do not need `\documentclass`, `\begin{document}`, or `\end{document}`. Use **View → Display Mode** (`Ctrl+D`) to switch between inline-style and display-style rendering.

---

## 1. Write your first equation

1. Launch `MathBaaf.exe`.
2. Click in the LaTeX input area.
3. Type an expression, for example:

   ```latex
   x^2 + 5x + 6 = 0
   ```

4. Look at the live preview. The rendered expression updates as you edit.
5. Press `Ctrl+D` when you want display-style rendering rather than inline-style rendering.

You can enter the LaTeX expression itself. MathBaaf handles the preview delimiters, so you generally should not wrap every expression in `$...$` or `\[...\]` yourself.

## 2. The three building blocks: groups, powers, and indices

LaTeX uses braces `{...}` to group the contents of a command or a multi-character exponent/index.

| Goal | Type this | Result |
|---|---|---|
| Square | `x^2` | $x^2$ |
| Subscript | `a_n` | $a_n$ |
| Multi-character exponent | `x^{n+1}` | $x^{n+1}$ |
| Multi-character subscript | `a_{n+1}` | $a_{n+1}$ |
| Both | `x_i^2` | $x_i^2$ |

A useful rule: use braces whenever the exponent, index, or command argument contains more than one character.

## 3. Fractions and square roots

Use `\frac` for a fraction and `\sqrt` for a square root.

```latex
\frac{a+b}{c+d}
```

$$

\frac{a+b}{c+d}

$$

```latex
\sqrt{x^2+y^2}
```

$$

\sqrt{x^2+y^2}

$$

For a root of another degree, put the index in square brackets:

```latex
\sqrt[3]{x+1}
```

$$

\sqrt[3]{x+1}

$$

**Visual alternative:** choose **Insert → Visual Equation Editor** to build fractions, radicals, superscripts, subscripts, groups, and supported calculus structures through the visual interface.

## 4. Greek letters and common operators

Greek letters are LaTeX commands beginning with a backslash:

| Type | Result | Type | Result |
|---|---|---|---|
| `\alpha` | $\alpha$ | `\beta` | $\beta$ |
| `\gamma` | $\gamma$ | `\Delta` | $\Delta$ |
| `\theta` | $\theta$ | `\lambda` | $\lambda$ |
| `\pi` | $\pi$ | `\omega` | $\omega$ |

Common operators include:

```latex
\sin(x) + \cos(x), \qquad \log(x), \qquad \lim_{x\to\infty} f(x)
```

$$

\sin(x)+\cos(x),\qquad \log(x),\qquad \lim_{x\to\infty}f(x)

$$

You can also type `\infty`, `\partial`, `\nabla`, `\forall`, `\exists`, `\leq`, `\geq`, `\neq`, `\approx`, and many other commands. Search for commands and symbols in the **Command Center** (`Ctrl+Shift+P`).

## 5. Sums, products, integrals, and limits

Large operators commonly use `_` for a lower limit and `^` for an upper limit.

```latex
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```

$$

\sum_{k=1}^{n} k = \frac{n(n+1)}{2}

$$

```latex
\int_0^1 x^2 \, dx = \frac{1}{3}
```

$$

\int_0^1 x^2 \, dx = \frac{1}{3}

$$

```latex
\lim_{x\to 0} \frac{\sin x}{x}=1
```

$$

\lim_{x\to 0}\frac{\sin x}{x}=1

$$

The toolbar and **Visual Equation Editor** can help insert common calculus structures without memorizing every command.

## 6. Add words, labels, and braces

Use `\text{...}` for ordinary words inside a mathematical expression. This is also the appropriate command for explanatory Persian or English text within a formula.

```latex
f(x)=x^2 \qquad \text{where } x>0
```

$$

f(x)=x^2\qquad \text{where }x>0

$$

Use `\operatorname{...}` for a named mathematical operator, and `\textcolor{blue}{...}` when you want colored text and the selected color is supported by the renderer.

### Underbraces and overbraces

Braces can label meaningful parts of a formula without adding a separate paragraph.

```latex
\underbrace{a+b+c}_{\text{three terms}}
```

$$

\underbrace{a+b+c}_{\text{three terms}}

$$

```latex
\overbrace{x_1+x_2+\cdots+x_n}^{\text{sum of }n\text{ terms}}
```

$$

\overbrace{x_1+x_2+\cdots+x_n}^{\text{sum of }n\text{ terms}}

$$

## 7. Parentheses, brackets, and absolute values

For delimiters that should grow with the expression, use matching `\left` and `\right` commands.

```latex
\left( \frac{a+b}{c+d} \right)
```

$$

\left(\frac{a+b}{c+d}\right)

$$

For absolute values:

```latex
\left| x-3 \right|
```

$$

\left|x-3\right|

$$

Always pair `\left` with `\right`. For a delimiter that should be invisible on one side, use a dot, such as `\left.` or `\right.`.

## 8. Multi-line equations and alignment

For a derivation with several rows, use the `aligned` environment. Put `&` at the point where rows should align, and use `\\` between rows.

```latex
\begin{aligned}
f(x) &= x^2+2x+1 \\
     &= (x+1)^2
\end{aligned}
```

$$

\begin{aligned}
f(x) &= x^2+2x+1 \\
     &= (x+1)^2
\end{aligned}

$$

**Do not add `\\` after the final row.** A row break is needed between rows, not after the last row.

For a visual workflow, choose **Insert → Equation Alignment Builder**. Enter the left and right expressions for each row and select the relation/alignment point. The builder creates the aligned structure for you.

For a tall multi-line formula, turn on **Display Mode** (`Ctrl+D`) so the expression is laid out as a display equation.

## 9. Matrices and piecewise functions

A small matrix can be entered directly:

```latex
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
```

$$

\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}

$$

A piecewise function uses `cases`:

```latex
f(x)=\begin{cases}
x^2, & x\geq 0 \\
-x, & x<0
\end{cases}
```

$$

f(x)=\begin{cases}
x^2, & x\geq 0 \\
-x, & x<0
\end{cases}

$$

For a visual workflow, choose **Insert → Matrix & Cases Builder** to create matrices, determinants, and piecewise/cases expressions with rows and columns.

## 10. Numbered equations and references

MathBaaf includes tools for inserting numbered equations and references within the current document.

1. Choose **Insert → Numbered Equation**.
2. Enter a mathematical expression and a stable label key, such as `eq:quadratic`.
3. Insert the equation.
4. Choose **Insert → Equation Reference** to select a labelled equation and insert a reference.

The preview resolves equation numbers in document order and updates references when the document changes. The current automatic numbering workflow covers unstarred `equation` environments; it does not number individual rows of `align` or `aligned` automatically.

## 11. A complete example: the Riemann zeta function

This compact example combines a sum, a product, text labels, and underbraces:

```latex
\zeta(s)=
\underbrace{\sum_{n=1}^{\infty}\frac{1}{n^s}}_{\text{Dirichlet series}}
=
\underbrace{\prod_{p\,\mathrm{prime}}\frac{1}{1-p^{-s}}}_{\text{Euler product}},
\qquad \operatorname{Re}(s)>1
```

$$

\zeta(s)=
\underbrace{\sum_{n=1}^{\infty}\frac{1}{n^s}}_{\text{Dirichlet series}}
=
\underbrace{\prod_{p\,\mathrm{prime}}\frac{1}{1-p^{-s}}}_{\text{Euler product}},
\qquad \operatorname{Re}(s)>1

$$

This is a good example for the live preview and for an SVG/PNG export.

## 12. Save, preview, and export

- **Save** your source as a `.tex` file with `Ctrl+S`. Use **Save As** (`Ctrl+Shift+S`) to choose another filename or location.
- Use **Undo** (`Ctrl+Z`) and **Redo** (`Ctrl+Y`) while editing.
- Open the **Command Center** (`Ctrl+Shift+P`) to search for commands, symbols, and application actions. Frequently used snippets can be added to Favorites.
- Open **File → Export / Copy…** (`Ctrl+Shift+E`) to use the unified export window.
- Save the formula as **SVG** when you want scalable vector artwork, or as **PNG** when you need a raster image. PNG export supports transparent or white backgrounds.
- Use **Copy as Image** (`Ctrl+Shift+C`) to copy the rendered formula for another application.
- Activate the **Magnifier** tool and hold the left mouse button while moving over the canvas to inspect a detail.

## 13. Keyboard shortcut quick reference

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New equation/document |
| `Ctrl+O` | Open a `.tex` file |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+Shift+F` | Insert a fraction |
| `Ctrl+Shift+R` | Insert a square root |
| `Ctrl+Shift+I` | Insert an integral |
| `Ctrl+Shift+L` | Insert a limit |
| `Ctrl+Shift+M` | Insert a matrix template |
| `Ctrl+Shift+B` | Insert a binomial coefficient |
| `Ctrl+Shift+G` | Insert Greek alpha |
| `Ctrl+Shift+T` | Insert a text command |
| `Ctrl+D` | Toggle Display Mode |
| `Ctrl+Shift+E` | Open Export / Copy |
| `Ctrl+Shift+C` | Open Copy as Image workflow |
| `Ctrl+Shift+P` | Open the Command Center |
| `Ctrl+K` | Open the keyboard shortcuts section of the User Guide |
| `F1` | Open the User Guide |
| `Ctrl+Alt+F` | Add the current equation to Favorites |
| `Tab` | Move to the next placeholder in an inserted snippet |

## 14. Common mistakes and quick fixes

- **A fraction looks wrong:** check that `\frac` has two braced arguments, for example `\frac{a}{b}`.
- **Only one character appears in an exponent or index:** group multi-character content, for example `x^{n+1}` rather than `x^n+1`.
- **A multi-line equation does not align:** place `&` at the same logical alignment point in each row.
- **There is an unwanted blank row or excess spacing after a derivation:** remove a trailing `\\` after the final row and check for empty rows in the input.
- **A delimiter does not render:** check that `\left` and `\right` are paired.
- **The expression is difficult to read in the preview:** switch to Display Mode (`Ctrl+D`) or split the derivation into aligned rows.
- **You cannot remember a command:** search for it in the Command Center (`Ctrl+Shift+P`) or open the User Guide (`F1`).

---

## Further help

- Return to the [MathBaaf README](../README.md) for installation and release information.
- Use **Help → User Guide** (`F1`) for the in-app guide.
- Report problems or suggest improvements in the repository's **Issues** section.

**Happy formula writing with MathBaaf!**
