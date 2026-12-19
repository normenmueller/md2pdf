# md2pdf

`md2pdf` converts Markdown into structured PDF files using Pandoc, LaTeX templates, and a curated Lua filter pipeline.

## Install

### TeX for Homebrew installations

The md2pdf Homebrew formula uses an existing TeX distribution on macOS.
When several are installed, the first `pdflatex` on `PATH` wins. If none is
on `PATH`, md2pdf checks `/Library/TeX/texbin` and then Homebrew's
`opt/texlive/bin` under the active Homebrew prefix.

| Environment | What the formula does |
| --- | --- |
| macOS with MacTeX | Uses the existing installation. |
| macOS with MacTeX No GUI | Uses the existing installation. |
| macOS with BasicTeX | Uses BasicTeX if the selected template's packages and fonts are installed. |
| macOS with Homebrew TeX Live | Uses the existing Homebrew installation. |
| macOS without TeX | Shows installation instructions. Install a distribution such as `brew install --cask mactex-no-gui` before rendering. |
| Linux | Installs TeX Live through Homebrew as a dependency. |

To check that your TeX installation can render the default template, run
`md2pdf -- note.md` on a Markdown file. If BasicTeX reports a missing
LaTeX package, install it with TeX Live Manager and try again.

### Tested Python version

On Linux, md2pdf 0.2.6 was tested with Python 3.15.3 and
`pandoc-include` 1.4.4. The checks covered PDF rendering with all six
bundled templates and temporary link creation and cleanup with
`--asset-link`.

### Install from source

Runtime requirements:

- Pandoc with Lua support
- A LaTeX distribution with `pdflatex`
- `pandoc-include`
- `pandoc-crossref`
- Python 3 (required for `--asset-link`)

Installation from this repository also requires `make` and the standard `install` utility.

Install the Python-based Pandoc include filter with pipx:

```bash
pipx install pandoc-include
```

Check that the required Pandoc filters are visible on `PATH`:

```bash
command -v pandoc-include pandoc-crossref
```

Install from this repository:

```bash
make install
```

User-local install:

```bash
make PREFIX=$HOME/.local install
```

## Quick Start

Convert a Markdown file:

```bash
md2pdf -- note.md
```

Select a template:

```bash
md2pdf --template article-modern -- note.md
```

Run directly from source tree:

```bash
./src/app/md2pdf.sh -- doc/exp/main.md
```

See `doc/exp` for runnable examples, including filters, assets, tables, and source includes.

`doc/exp/inline-code.md` demonstrates inline code with German umlauts and code
punctuation, including code beginning with an umlaut. All bundled templates
preserve `äöüÄÖÜß` in inline code with the default Listings backend.

## Usage

```bash
md2pdf [options] -- <input.md> [pandoc args...]
```

Options:

- `-o, --output <file>`: output PDF path (default: `<input>.pdf`)
- `--template <name|path>`: template name or explicit `.tex` path
- `--list-templates`: list available template names and exit
- `--closure-manifest`: print canonical renderer-closure identity (JSON) and exit
- `--asset-link <dir>`: create temporary asset symlink(s) in input directory
- `--debug`: print resolved paths and full Pandoc command
- `--version`: print version information

Use external assets without moving files:

```bash
md2pdf --asset-link ../shared-assets -- note.md
```

Inspect the exact effective renderer identity (script, filter manifest, active filters in order, template, and header include, plus Pandoc/pandoc-crossref/PDF-engine versions) without rendering a PDF. Useful for downstream tooling that needs to verify two installations render identically:

```bash
md2pdf --template article-modern --closure-manifest
```

## Project Structure

```text
.
|-- .ai4x
|-- acc
|   `-- obsidian
|-- doc
|   `-- exp
|-- src
|   |-- app
|   |-- lib
|   |   |-- filters
|   |   `-- templates
|   `-- tst
`-- utl
    `-- completions
```

## Verification

From the repository root, run the syntax, structure, charset, golden-output,
and renderer-identity checks:

```bash
make verify
```

This requires the runtime tools above, Python 3, and Perl. It does not compile
PDFs. To compile the inline-code regression fixture with every bundled template
and check the extracted text, also run:

```bash
make verify-pdf
```

The PDF check additionally requires Poppler's `pdftotext` and a LaTeX
installation with the packages and fonts used by the bundled templates.

## License

See [LICENSE](./LICENSE).
© 2026 [nemron](https://github.com/normenmueller)
