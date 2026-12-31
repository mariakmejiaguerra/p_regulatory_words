# p_regulatory_words

Manuscript sources for

**A *k*-mer grammar analysis to uncover maize regulatory architecture**
Maria Katherine Mejia-Guerra and Edward S. Buckler,
*BMC Plant Biology* 19, 103 (2019).
<https://doi.org/10.1186/s12870-019-1693-2>

The analysis code that produced the results is in a separate repository,
[p_regulatory_words_code](https://github.com/mariakmejiaguerra/p_regulatory_words_code).

## What is here

| Path | Contents |
|---|---|
| `bmc_article.tex` | The manuscript, written against the BMC article class |
| `bmc_article.bib` | Bibliography |
| `figures/` | Figures 1 to 6, as submitted (PDF, one EPS) |
| `Additonal_Files/` | Additional files 1 to 5 of the published paper |
| `p_regulatory_words.pdf` | Compiled manuscript |
| `bmcart.cls`, `bmcart-biblio.sty`, `*.bst` | Class and bibliography styles supplied by BMC |
| `readme.html` | The original note from the BMC template |

## Building the PDF

With a TeX distribution that includes the standard LaTeX packages:

    pdflatex bmc_article
    bibtex bmc_article
    pdflatex bmc_article
    pdflatex bmc_article

The class and style files are in this directory, so nothing else needs to be installed
for them. Figure 3 is an EPS file, so `pdflatex` converts it through the graphics
package; if that step fails, convert it to PDF first.

## Licence

The text and figures of the published article are open access under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as published by BMC.
Everything else written by the author in this repository is under GPL-3.0; see `LICENSE`.
The BMC class and bibliography style files belong to the publisher and are redistributed
here only so that the manuscript compiles.
