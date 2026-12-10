# prisma2020

Generate PRISMA 2020 flow diagrams directly in LaTeX, with automatic count validation, customizable layouts, and **English/French language support**.

![Example PRISMA 2020 flow diagram](preview.png)

## Features

- Implements the PRISMA 2020 flow diagram for new systematic reviews using databases and registers.
- Supports identification through databases and registers, as well as additional methods such as websites, organisations, and citation searching.
- Supports review updates by recording studies and reports included in a previous version.
- Checks the consistency of identification, screening, retrieval, eligibility, and inclusion counts.
- Distinguishes **studies included in the review** from **reports of included studies**.
- Supports exclusion reasons with optional total checking and separate human/automation screening counts.
- Provides English and French labels, with options for custom labels, box dimensions, colors, and black-and-white output.

## Files

- `prisma2020.sty` — the LaTeX package.
- `example.tex` — a minimal, compilable example using the Scopus and IEEE Xplore counts.
- `example.pdf` and `preview.png` — the rendered example.
- `manifest.txt` — identifies the files covered by the LPPL notice.
- `LICENSE.md` — license details and attribution.
- `CITATION.cff` — citation metadata.
- `CHANGELOG.md` — release history.

## Installation

Download `prisma2020.sty` and place it in the same directory as your manuscript. Load the package in the preamble:

```latex
\usepackage{prisma2020}
```

Alternatively, install the file in a local or personal TeX tree so that LaTeX can find it from any project.

## Basic usage

The following example reproduces the selection counts used in the included example:

```latex
\documentclass[11pt]{article}
\usepackage[margin=1in]{geometry}
\usepackage{prisma2020}

\begin{document}

\begin{figure}[htbp]
\centering
\prismaflow[
  language=english,
  strict=true,
  width=\linewidth,
  name=madrl
]{
  databases={Scopus=187, IEEE Xplore=224},
  registers=0,
  duplicates=116,
  automation=0,
  other-removed=0,
  screened=295,
  excluded=181,
  sought=114,
  not-retrieved=1,
  assessed=113,
  reports=31, % Assumes one report for each of the 31 included studies.
  studies=31
}
\caption{PRISMA 2020 flow diagram of the study selection process.}
\label{fig:prisma}
\end{figure}

\end{document}
```

See [`example.tex`](example.tex) for a ready-to-compile copy. Compile with pdfLaTeX, LuaLaTeX, or XeLaTeX. For example:

```sh
pdflatex example.tex
```

## Language support

The diagram labels are available in **English** and **French**. Select the language with the `language` option:

```latex
\prismaflow[language=english]{...}
```

or

```latex
\prismaflow[language=french]{...}
```

The default is English. The language option changes the labels inside the flow diagram; it does not translate the surrounding manuscript text, figure caption, or user-provided exclusion reasons. Individual labels can also be overridden with the `labels` option.

## Count validation and reporting conventions

The package calculates or checks the flow counts and issues warnings when they are inconsistent. Set `strict=true` to turn inconsistencies into LaTeX errors, which is useful before submission.

PRISMA distinguishes **studies** (the underlying investigations) from **reports** (the documents reporting those investigations). These counts are not necessarily equal: one study may have multiple reports, for example a conference paper and an extended journal article. In `example.tex`, `reports=31` is an explicit assumption that each of the 31 included studies has exactly one report. Adjust `reports` independently when this assumption does not hold.

You can provide full-text exclusion reasons using the `reasons` data key, for example:

```latex
reasons={Not in scope=12, No implementation or simulation=5}
```

When a total for `reports-excluded` is supplied, the package can check it against the sum of the listed reasons. The package also supports an optional distinction between records excluded by a human and records excluded by automation tools.

## Customization

The diagram can be customized through package/command options, including:

- `width`, `box-width`, `side-width`, and spacing options for dimensions;
- `font` and `thousands` for typography and number formatting;
- `box-color`, `border-color`, `phase-color`, `header-color`, and `alert-color` for colors;
- `bw=true` for a black-and-white diagram;
- `headers`, `labels`, and `tikz` for header, wording, and TikZ customization.

The `\prismafootnotes` command prints the explanatory notes associated with the PRISMA 2020 template. It is intentionally omitted from the minimal example; add it below the diagram when those notes are appropriate for your manuscript.

## License and attribution

The original package implementation and `example.tex` are distributed under the [LaTeX Project Public License, version 1.3c or later](https://www.latex-project.org/lppl/lppl-1-3c/). The PRISMA 2020 template material adapted in the diagram is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE.md`](LICENSE.md) for the scope of each license.

Original template attribution: Page MJ, McKenzie JE, Bossuyt PM, et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. *BMJ*. 2021;372:n71. <https://doi.org/10.1136/bmj.n71>.

This package is a TikZ implementation/adaptation of the PRISMA 2020 flow-diagram template. It is not an official PRISMA product and is not endorsed by the PRISMA group.
