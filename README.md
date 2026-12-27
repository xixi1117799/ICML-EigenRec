# ICML-EigenRec

Private manuscript workspace (ICML 2027 anonymous submission).

- Main entry: `main.tex`
- Edit each section in its corresponding .tex file.
- Add citations to `references.bib`; remove the temporary `\nocite{*}` in main.tex once actual citations are in place.
- The title and abstract are from the previous ICLR draft; section text and proofs are intentionally placeholders.
- Keep the supplied ICML style files unchanged.
- Place figures in a `figures/` directory when you add them.

## Compile

Run from the repository root with a standard TeX Live installation:

```sh
latexmk -pdf main.tex
```

Or import the source files into a LaTeX editor and select main.tex as the main document.

Do not submit this skeleton as a paper. Check the updated content, citation records, submission rules, anonymization and disclosures before submission.
