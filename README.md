# Frascati Informatics Research Skill

[![skills.sh](https://skills.sh/b/mhiqrambg/frascati-informatics-research)](https://skills.sh/mhiqrambg/frascati-informatics-research)

A portable AI skill for evaluating and transforming Master's-level Informatics thesis ideas into research-oriented studies. It applies the OECD _Frascati Manual 2015_ to distinguish a knowledge contribution from a software implementation.

## What It Does

- Evaluates novelty, creativity, uncertainty, systematic work, and transferability/reproducibility.
- Distinguishes basic research, applied research, and experimental development.
- Diagnoses implementation-centered proposals and transforms them into evidence-led research questions and experiments.
- Evaluates AI, ML, CV, NLP, LLM, Edge AI, datasets, benchmarks, prototypes, RAG, and software systems without assuming that any is automatically R&D.
- Applies the Chapter 2 exclusions (Section 2.8, pp. 78-81) to activities often mistaken for R&D: information services, routine testing and standardisation, specialised health care, policy-related studies, and programmatic evaluations.
- Keeps **Frascati basis**, **S2 Informatics interpretation**, and **AI heuristic** separate. The Manual does not discuss AI, ML, or LLMs explicitly; AI-specific reasoning is labelled as interpretation, not as a Frascati claim.
- Runs a Validation Mode that records evidence per claim and marks state-of-the-art, research-gap, and novelty claims as `not established` without a supporting passage and source locator.

Validation Mode is an **S2 Informatics interpretation** and a rubric for checking a planned study, not a Frascati requirement and not an empirical validator. It can check R&D status, the distinction between research and implementation, evidence completeness, and whether feasibility is evidenced; it cannot verify whether the literature's claims are true, whether data access is real, whether the study can be executed on schedule, or whether the experiment has adequate statistical power.

Supply the proposal and relevant excerpts or documents with page, section, figure, or table locators. The skill uses these materials and its bundled references; it does not search for literature or fetch sources from links. A URL or DOI identifies a citation but does not replace the supporting passage.

## Repository Layout

```text
skills/
└── frascati-informatics-research/
    ├── SKILL.md
    ├── references/
    │   ├── frascati-manual.md
    │   ├── software-rnd.md
    │   └── s2-research-framework.md
    └── examples/
        ├── implementation-to-research.md
        ├── cv-example.md
        ├── nlp-example.md
        ├── llm-example.md
        ├── edge-ai-example.md
        └── validation-record.md
```

The repository deliberately does not redistribute the full OECD manual. `references/frascati-manual.md` is a limited, traceable locator ledger and is not a replacement for the official manual.

Locator pages use the PDF page numbers of the official OECD PDF (`9789264239012-en.pdf`, 402 pp.), matching the `<!-- Page N -->` markers in the full local conversion (`Frascati Manual 2015.md`). The chapter-2 extract (`Frascati Manual 2015 chapter 2.md`) restarts at Page 1 and is not used for locators. The printed folio at the foot of each page is the PDF page minus 2. Every locator in the ledger and examples is verified against the official PDF.

## Install

The [skills CLI](https://www.skills.sh) installs this skill directly from GitHub into any supported agent (Claude Code, Codex, Cursor, OpenCode, Windsurf, and [many more](https://github.com/vercel-labs/skills#supported-agents)). It auto-detects the agents installed on your machine, so no configuration is required.

```bash
# Install into the agents detected on your machine
npx skills add mhiqrambg/frascati-informatics-research

# Install globally, so the skill is available in every project
npx skills add mhiqrambg/frascati-informatics-research --global

# Install globally and skip all prompts (non-interactive / CI-friendly)
npx skills add mhiqrambg/frascati-informatics-research --global --yes
```

By default the skill is installed into the current project (`./skills/`); the `--global` flag installs it into your user directory so it is available everywhere.

Preview the skill without installing, or use it once without installing:

```bash
npx skills add mhiqrambg/frascati-informatics-research --list
npx skills use mhiqrambg/frascati-informatics-research@frascati-informatics-research
```

Update or remove later:

```bash
npx skills update frascati-informatics-research
npx skills remove frascati-informatics-research
```

### Manual install

The skill folder is self-contained and can be symlinked into any agent's skills directory. For example:

```bash
# Global, for any agent that reads skills from ~/.agents/skills
mkdir -p ~/.agents/skills
ln -s "$(pwd)/skills/frascati-informatics-research" \
  ~/.agents/skills/frascati-informatics-research
```

Use `cp -R` instead of `ln -s` for a static copy. Adjust the target directory to match your agent's convention. This repository also includes `opencode.json`, which registers `skills/` for project-local use in OpenCode. Restart your agent after installing.

## Example Prompts

- `Is my thesis idea of building a rice-disease diagnosis app with a CNN really R&D?`
- `Transform my idea of fine-tuning an LLM for education into a research question and an experimental design.`
- `Evaluate this Edge AI framework against the five Frascati criteria.`
- `Is this new dataset, model benchmark, and RAG prototype a knowledge contribution or an implementation?`
- `Validate the attached research plan and source excerpts: is the gap evidenced, are the baselines defined, and does the experiment answer the question?`

## Source and Attribution

The Frascati basis is OECD (2015), _Frascati Manual 2015: Guidelines for Collecting and Reporting Data on Research and Experimental Development_, OECD Publishing, Paris. DOI: [10.1787/9789264239012-en](https://doi.org/10.1787/9789264239012-en).

The full OECD manual is not included in this repository. For claims outside the verified ledger, provide the relevant passage and locator from an official OECD copy. Without them, the skill reports `Source location not verified`.

## License and Sources

The repository's original content is licensed under [MIT](LICENSE). OECD and other third-party material is not covered by that license. See [SOURCES.md](SOURCES.md) for source provenance, verification rules, and local-source handling.
