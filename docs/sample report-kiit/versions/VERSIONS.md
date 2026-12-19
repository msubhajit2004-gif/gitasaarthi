# Report versions

Old copies of the report files, kept before the proofreading fixes of 2026-11-16. This folder is under
`docs/report-kiit/`, which git ignores, so nothing here is tracked.

## Tag scheme

`<file name>.v<N>.<extension>`, for example `09_evaluation.v1.md`. One folder per version, named
`v<N>_<date>_<what changed>`. Inside it the folder layout mirrors `docs/`.

| tag | folder | state |
|---|---|---|
| **v1** | `v1_2026-11-16_before-proofread-fixes/` | before the proofreading fixes: KIIT PDF built 01:53 (123 pages), standalone PDF built 00:08 (74 pages) |
| **v2** | the live files in `docs/` | after the fixes. The PDFs have not been rebuilt yet (see below) |

`v1_.../SHA256SUMS.v1.txt` lists the SHA-256 of every v1 file (38 files).

## What is in v1

| path in the v1 folder | what it is |
|---|---|
| `report/chapters/*.v1.md` | the 16 Markdown chapters of the standalone report |
| `report/PROJECT_REPORT.v1.md`, `report/main.v1.tex` | the assembled Markdown and the standalone LaTeX |
| `report/build/main.v1.pdf` | the standalone report PDF as it was (74 pages) |
| `report-kiit/chapters/*.v1.tex` | the 15 KIIT chapter files, hand-written and generated |
| `report-kiit/PROJECT_REPORT_KIIT.v1.pdf` | the KIIT-format PDF as it was (123 pages) |
| `report-kiit/build_chapters.v1.py`, `make_tree.v1.py`, `md2tex.v1.py` | the generator scripts before the changes |

The KIIT front matter (title, certificate, declaration, acknowledgement, contributors, abstract) was **not**
changed, so it has no v1 copy.

## What changed from v1 to v2

Text fixes (Markdown sources, so both reports pick them up):
- Round 1 of the live runs: "all 7 rows not healed" and "0 of 7" became "2 of 7 healed" (chapter 9).
- The 1862 vs 1839 character "mismatch" was removed: they are the lengths of two different files (chapter 9).
- "about 3 seconds" for the CI log is now described as extra fetch time (chapter 9, section 9.7).
- The repeated thinking-check sentence was removed (chapter 7).
- The backend audit now says its four fixes are committed (`4bfd37d`), that 205 tests pass, and that the four
  fixed findings were reproduced test-first (chapter 8).
- "I" and "my" became "we" and "our" (chapters 4 to 9).
- "all 13 checks passed (12 without the rig, 13 with it)" was reworded (chapter 11 / section 10.2, and the
  standards table).

KIIT report only:
- `build_chapters.py` now rewrites references to the standalone report's chapters 10 to 16 into KIIT sections
  (10 -> Section 9.13, 11 -> 10.2, 12 -> 10.1, 13 -> 10.3, 14 -> 12.3, 15 -> 12.4, 16 -> Appendix A), fixes the
  Appendix A build note (now `docs/report-kiit/build.py`), and gives Tables 4.3 and 4.4 different captions.
- `01_introduction.tex`: "Chapter 14 of the project documentation" became "Section 12.3".
- `11_standards.tex`: the 401 / 403 statement now says the n8n webhooks answer 403.
- `appendix_a_tree.tex` and `make_tree.py`: "(1 files)" became "(1 file)", and the untracked
  `PROJECT_REPORT.pdf` line was removed from the tree.

## Not done yet: the PDFs

LaTeX is not installed on the laptop where these edits were made, so both PDFs still show the v1 text. On the
laptop that has MiKTeX and Strawberry Perl, from the project folder:

```
python docs/report-kiit/build.py        KIIT report: regenerates chapters, compiles, copies PROJECT_REPORT_KIIT.pdf
python docs/report/build.py             standalone report: rebuilds PROJECT_REPORT.md, main.tex, build/main.pdf
```

Before overwriting the PDFs, a v1 copy already exists here. After the build, keep the new ones as v2, for example
`PROJECT_REPORT_KIIT.v2.pdf`, next to a new `v2_<date>_<what changed>/` folder.

## Going back to v1

Copy the file back to its original place and drop the `.v1` from the name, for example
`report/chapters/09_evaluation.v1.md` goes to `docs/report/chapters/09_evaluation.md`. Check it against
`SHA256SUMS.v1.txt` first if in doubt.
