# Copilot Instructions

## Project Overview

**SEPA TeX** is a collection of LaTeX document templates for academic papers submitted to SEPA (Seminário Estudantil de Produção Acadêmica) at UNIFACS university. The article templates conform to **ABNT NBR 6022:2018** and the `project/` research-project template to **ABNT NBR 15287:2011**; all are built on top of the [`abntex2`](https://github.com/abntex/abntex2) LaTeX class.

The repository contains multiple completed academic papers as reference implementations, each demonstrating the correct use of the template.

## Repository Structure

```
sepa-tex/
├── .github/
│   ├── copilot-instructions.md        # This file
│   ├── skills/code-review/SKILL.md    # Code-review skill
│   └── workflows/                     # CI workflows (see below)
├── .changes/unreleased/               # chlog changelog fragments
├── AGENTS.md                          # Shared agent instructions (CLAUDE.md imports it)
├── CHANGELOG.md                       # Generated from .changes/ by chlog
├── CONTRIBUTING.md                    # Contribution guidelines
├── README.md                          # Project overview
├── LICENSE                            # License information
├── .gitignore                         # Git ignore rules
│
├── MAIS - Multi Agent Intelligent System/
│   └── article/
│       ├── document.tex               # Self-contained content + config entry point
│       ├── abntex2.tex                # Bundled upstream abnTeX2 manual (not compiled)
│       ├── abntex2cite.tex            # Citation examples (numeric)
│       ├── abntex2cite-alf.tex        # Citation examples (alphabetical)
│       └── references.bib             # BibTeX bibliography database
│
├── Inteligência Artificial Distribuída e Automação Industrial/
│   └── article/
│       ├── document.tex
│       ├── abntex2.tex
│       ├── abntex2cite.tex
│       ├── abntex2cite-alf.tex
│       └── references.bib
│
└── Execução Especulativa - Limites da Exploração de Informações Sensíveis/
    ├── article/
    │   ├── document.tex
    │   ├── abntex2.tex
    │   ├── abntex2cite.tex
    │   ├── abntex2cite-alf.tex
    │   ├── references.bib
    │   ├── images/                    # Image assets (referenced only by a commented-out line)
    │   └── listings/                  # C listings + listings/c/style.sty, loaded by document.tex
    └── project/
        ├── document.tex
        ├── references.bib
        ├── brasao.jpg                 # Crest image included by document.tex
        ├── abntex2.cls                # Local copy of the abnTeX2 class
        ├── abntex2cite.sty            # Local citation style sources
        ├── abntex2abrev.sty
        ├── abntex2-{alf,num}.bst      # Local BibTeX styles
        ├── abntex2.tex                # Bundled upstream manuals (not compiled)
        ├── abntex2cite.tex
        └── abntex2cite-alf.tex
```

Each paper directory follows the same layout:
- **`document.tex`** — Self-contained entry point: declares its own `\documentclass{abntex2}`, inlines every `\usepackage` and configuration, and pulls the bibliography via `\bibliography{references}`. No shared config include.
- **`references.bib`** — BibTeX bibliography for the paper (cited as `references`, no extension).
- **`abntex2.tex`** / **`abntex2cite.tex`** / **`abntex2cite-alf.tex`** — Bundled copies of the upstream abnTeX2 manual/example sources (each is its own `ltxdoc` document). **Not** loaded by `document.tex` — kept for reference only.

The `Execução Especulativa…/article/` paper also loads `listings/c/style.sty` and inputs C listings from `listings/` with `\lstinputlisting`; its `images/` files are referenced only by a commented-out line. Its `project/` variant bundles the abnTeX2 class and style sources locally so it compiles where those are not installed.

## Technology Stack

- **LaTeX engine**: `pdflatex`
- **Document class**: `abntex2` (ABNT standards for academic papers)
- **Bibliography**: `bibtex`
- **Key LaTeX packages**: `times`, `fontenc`, `inputenc` (UTF-8), `babel` (Portuguese + English), `graphicx`, `abntex2cite`, `fancyhdr`, `nomencl`, `backref`, `lipsum`, `microtype`
- **Language**: Portuguese (primary), English (secondary via `babel`)

## Build Commands

There is no automated build system. Compile any paper manually from within its directory:

```bash
cd "<paper-directory>/article"   # or /project for project reports
pdflatex document.tex            # First pass (generates .aux)
bibtex document                  # Resolve bibliography references
pdflatex document.tex            # Second pass (resolves citations)
pdflatex document.tex            # Third pass (resolves cross-references)
```

After compilation the generated PDF will be `document.pdf` in the same directory.

> **Tip**: If you use VS Code with the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension, a recipe matching the four-step sequence above will compile the document automatically on save.

## Architecture and Design Patterns

- **Self-contained documents**: Each `document.tex` carries its own `\documentclass{abntex2}`, all `\usepackage` directives, and configuration inline — there is no shared config include. The sibling `abntex2*.tex` files are bundled upstream manuals, not part of the build.
- **Local class bundling**: The `project/` variant ships local copies of the abnTeX2 class and style sources (`abntex2.cls`, `abntex2cite.sty`, `.bst`) so it compiles standalone, even without those installed in the TeX distribution.
- **Modular bibliography**: Each paper keeps its own `references.bib` to avoid cross-contamination between papers.

## Document Class Options

The `article/` documents use a configuration block like this one; the `project/`
variant drops `article` and adds `openright`:

```latex
\documentclass[
    article,        % Academic article format
    12pt,           % Body font size
    oneside,        % Single-sided printing
    a4paper,        % A4 paper size
    chapter=TITLE,  % Chapter titles in uppercase
    section=TITLE,  % Section titles in uppercase
    english, brazil % Portuguese as main language, English secondary
]{abntex2}
```

## CI/CD Pipeline

Four GitHub Actions workflows delegate to shared pipelines in `rios0rios0/pipelines`:

- `checks.yaml` — runs on pull requests targeting `main`; the shared rebase and changelog gate that fails a PR lacking a `.changes/unreleased/` fragment or carrying a merge commit from `main`.
- `release.yaml` — runs on push to `main` to create GitHub releases.
- `claude-review.yaml` — runs on pull requests to post an automated Claude code review.
- `claude-mention.yaml` — responds to `@claude` mentions in issues and pull-request comments.

There is no build or test CI — all LaTeX validation is performed locally before submitting a pull request.

## Development Workflow

1. Fork the repository and clone your fork locally.
2. Create a feature branch: `git checkout -b feat/my-change`
3. Navigate to the relevant paper directory and edit `document.tex` (or other files as needed).
4. Compile the document using the four-step build sequence above.
5. Review the generated `document.pdf` for correct formatting and citation rendering.
6. If bibliography entries were modified, update `references.bib` and recompile.
7. Commit following the [Git Flow conventions](https://github.com/rios0rios0/guide/wiki/Git-Flow): `type(scope): message` in simple past tense.
8. Open a pull request targeting `main`.

## Coding Conventions

- **Encoding**: All `.tex` and `.bib` files use UTF-8 encoding (`\usepackage[utf8]{inputenc}`).
- **Font**: Times New Roman family (`\usepackage{times}`).
- **Citation style**: ABNT alphabetical or numeric via `abntex2cite`; choose one per paper and stay consistent.
- **Comments**: Use `%` inline comments sparingly; prefer self-documenting section/command names.
- **Indentation**: Match the file you edit. The `article/` documents indent nested environments with four spaces.
- **Branch naming**: Follow the external [Development Guide](https://github.com/rios0rios0/guide/wiki) (e.g., `feat/`, `fix/`, `chore/` prefixes).

## Common Tasks

### Adding a new paper

1. Create a new top-level directory named after the paper topic.
2. Copy the `article/` folder from an existing paper as a starting template.
3. Update `document.tex` with the new paper's metadata (author, title, abstract, etc.).
4. Replace the content sections and update `references.bib`.
5. Compile and verify the PDF output.

### Updating bibliography

Edit `references.bib` and add a new `@article`, `@book`, or other BibTeX entry:

```bibtex
@article{key2024,
  author  = {Surname, Firstname},
  title   = {Title of the Article},
  journal = {Journal Name},
  year    = {2024},
  volume  = {1},
  pages   = {1--10}
}
```

Then cite it in the document with `\cite{key2024}` and recompile.

### Switching citation style

- Alphabetical (author-date) citations: `\usepackage[alf]{abntex2cite}` — used by every paper here, alongside the `bibjustif` and `abnt-emphasize=bf` options.
- Numeric citations: `\usepackage[num]{abntex2cite}` (the package default when no style option is given).

## Troubleshooting

| Problem | Solution |
|---|---|
| Missing `abntex2` class error | Install `abntex2` via your TeX distribution package manager (`tlmgr install abntex2` for TeX Live) |
| Bibliography not appearing | Make sure `bibtex document` ran without errors and that at least one `\cite{}` command is used |
| Garbled characters in PDF | Verify the file is saved as UTF-8 and `\usepackage[utf8]{inputenc}` is present |
| Cross-references show `??` | Run `pdflatex` a second and third time to resolve forward references |
| Compilation fails on Windows | Avoid non-ASCII characters in directory names; use a path without accented letters |

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
