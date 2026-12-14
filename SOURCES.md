# Sources and Provenance

## Repository content

The MIT `LICENSE` applies only to original repository content: the skill instructions, locator ledger, examples, and documentation. It does not license OECD material or any other third-party material.

## Frascati source

The Frascati basis used by this skill is:

> OECD. (2015). *Frascati Manual 2015: Guidelines for Collecting and Reporting Data on Research and Experimental Development*. OECD Publishing, Paris. https://doi.org/10.1787/9789264239012-en

Official OECD PDF: https://www.oecd.org/content/dam/oecd/en/publications/reports/2015/10/frascati-manual-2015_g1g57dcb/9789264239012-en.pdf

The repository does not distribute the complete OECD manual, PDF, or conversion transcript. `skills/frascati-informatics-research/references/frascati-manual.md` is an independently authored, limited locator ledger. It is not a substitute for the official manual.

## Verification policy

- Locator pages use the PDF page numbers of the official OECD PDF (`9789264239012-en.pdf`), matching the `<!-- Page N -->` markers in the full local conversion (`Frascati Manual 2015.md`, 402 pp.). The printed folio at the foot of each page is the PDF page minus 2.
- The ledger supports only the claims explicitly recorded in it.
- For any other Frascati claim, supply the relevant passage and locator from an official OECD copy. The skill does not retrieve the copy from a link.
- If verification is unavailable, output `Source location not verified` rather than infer a locator.
- Frascati is an R&D-identification and measurement framework. It is not a universal Master's-thesis regulation.

## Local working copies

Maintainers may retain source PDFs or private conversion transcripts locally for verification. `.gitignore` excludes them from releases. Do not add an OECD full-text file to a public release without confirming the applicable reuse terms and permissions.
