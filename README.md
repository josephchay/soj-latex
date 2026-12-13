# Statement of Justification for Individual Dissertation Single Honours (COMP3025 UNMC) (FML1 24-25) Documentation

## Overview

This is the statement of justification for high distinction marks and best project nomination for the [thesis](https://github.com/Soundsation/documentation) of [Soundsation](https://github.com/Soundsation/pipeline) completed for the module Individual Dissertatino Single Honours (COMP3025 UNMC) (FML1 24-25)

## Development

### Compiling

```bash
cd src
pdflatex main.tex
```

### LaTeX Auxiliary File Cleanup Command

To remove common LaTeX auxiliary and temporary files generated during the compilation process, use the following command:

```bash
cd src
rm -f *.aux *.blg *.log *.out *.toc *.lof *.lot *.mtc* *.mlt* *.mlf*
```

This command deletes:

1. General auxiliary files: `.aux`, `.log`, `.toc`, `.lof`, `.lot`, `.out`
2. Numbered metadata files: `.mtc1`, `.mlt2`, `.mlf3`, etc., matched using wildcard patterns

> [!Note]
> The `-f` flag forces deletion and suppresses warnings or errors when files do not exist. Use this option with care, especially in directories
> where critical files may share similar naming patterns.

If you only want to match extensions with numeric suffixes (like `.mtc1`, not `.mtcX`), you can be more specific:

```bash
cd src
rm -f _.aux _.blg _.log _.out _.toc _.lof _.lot _.mtc[0-9]_ _.mlt[0-9]_ _.mlf[0-9]_
```
