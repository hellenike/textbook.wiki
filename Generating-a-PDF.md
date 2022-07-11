## Prerequisites

Generically:

- the Julia language
- pandoc
- a TeX engine.  For this example, we use tectonic
- a TeX template. For this example, we use eisvogel.
    - install `eisvogel.latex` in `$HOME/.pandoc/templates`

## Make a PDF

1. Generate a composite markdown for the whole text: `julia composite.jl`
2. Latex doesn't like backticks in literal text.  Globally replace them (e.g., with `*` to emphasize terms and phrases rather than quote like code, or with nothing to have those sections in normal font).
3. `pandoc composite.md -o hellenike.pdf --from markdown --template eisvogel --pdf-engine=tectonic --table-of-contents --number-sections --pdf-engine=tectonic`
