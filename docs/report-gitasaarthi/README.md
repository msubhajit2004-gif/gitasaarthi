# GitaSaarthi project report (KIIT format)

The report for the GitaSaarthi project, in the layout of the KIIT sample report in `../sample report-kiit/`. The
finished PDF is `main.pdf` (71 pages). The source is `main.tex` and the files it includes.

## Build

From this folder, with MiKTeX (XeLaTeX) and Strawberry Perl on the path:

```text
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

`main.tex` names XeLaTeX on its first line, so Overleaf and TeXstudio pick it up too. The main font is Times New
Roman where it is installed, and TeX Gyre Termes (a metric-compatible Times clone) otherwise.

## Layout

| path | contents |
|---|---|
| `main.tex` | preamble, page border, header and footer, the order of everything |
| `frontmatter/` | title, certificate, declaration, acknowledgement, abstract, project contributors |
| `chapters/` | chapters 1 to 12, the appendix and the bibliography input |
| `chapters/12a_limits_future.tex` | Section 12.3 (limitations) and 12.4 (future work) |
| `figures/` | TikZ diagrams and charts (`fig_*.tex`) used in the chapters |
| `images/` | the university logo, copied from the sample |
| `bibliography.tex` | the reference list, one entry per `\cite` key |
| `PLACEHOLDERS.md` | every value to fill in, with the pages it prints on |
| `build.txt`, `*.aux`, `*.log` | build output (ignored by git) |
| `report-gitasaarthi-old/` | the earlier report, kept for comparison |

## Editing

Edit the chapter files directly. Numbers in Chapter 9 come from `tests/eval/README.md` in the repository. Rerun
the RAGOps evaluation there before changing any number. Fill in the placeholders listed in `PLACEHOLDERS.md`.
