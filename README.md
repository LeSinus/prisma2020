# prisma2020

A LaTeX package for drawing PRISMA 2020 flow diagrams. It supports reviews identified through databases and registers, additional identification methods, and review updates. Count consistency is checked automatically.

![Example PRISMA 2020 flow diagram](preview.png)

## Files

- `prisma2020.sty` — package.
- `example.tex` — minimal, compilable example using the Scopus and IEEE Xplore counts.
- `example.pdf` and `preview.png` — rendered example.
- `manifest.txt` — files that constitute the LPPL work.

## Use

Place `prisma2020.sty` beside your manuscript and load it with:

```latex
\usepackage{prisma2020}
```

See [`example.tex`](example.tex) for the complete usage. Compile with pdfLaTeX, LuaLaTeX, or XeLaTeX. For example:

```sh
pdflatex example.tex
```

The `strict=true` option makes inconsistent counts raise LaTeX errors. The diagram can also be customized through the package options, including `language`, `width`, `bw`, colors, labels, and exclusion-reason lists.

## Count convention

PRISMA distinguishes **studies** (the underlying investigations) from **reports** (the documents reporting those investigations). In `example.tex`, `reports=31` assumes that each of the 31 included studies has exactly one report. Change `reports` independently when a study is described by multiple publications.

## License and attribution

The package implementation is distributed under the [LaTeX Project Public License, version 1.3c or later](https://www.latex-project.org/lppl/lppl-1-3c/). The PRISMA 2020 template material adapted in the diagram is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE.md`](LICENSE.md) for the scope of each license.

Original template attribution: Page MJ, McKenzie JE, Bossuyt PM, et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. *BMJ*. 2021;372:n71. https://doi.org/10.1136/bmj.n71.

The diagram implementation is a TikZ adaptation of the PRISMA 2020 template. It is not an official PRISMA product and is not endorsed by the PRISMA group. The optional `\prismafootnotes` command prints the explanatory notes used in the official template; it is intentionally omitted from the minimal example.
