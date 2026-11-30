# Example: Validation Record

Worked example of a validation record for one proposal. The input is an early-stage research-question note, not a thesis proposal. Nothing below upgrades the proposal to R&D; the record preserves what is absent.

## Input summary

- Source: `contoh_pertanyaan_penelitian.pdf`, 2 pages (p. 1 RQ and variables; p. 2 remaining DVs).
- One research question: how feature-representation characteristics affect the distribution of classification errors.
- Independent variables: dimensionality, sparsity, activation norm/distribution, class separability.
- Dependent variables: confusion matrix (FP/FN counts), inter-class error rate, confidence score, margin distance.
- No literature, dataset, baseline, method, or protocol is stated.

## 1. Object of study

| Element | Content | Status |
|---|---|---|
| Problem setting | Relationship between representation geometry and the structure of classification errors | Stated as a question only; no applied problem or domain |
| Target phenomenon | Error distribution (per-class FP/FN, inter-class confusion, confidence, margin) | Stated, pp. 1-2 |
| Intended knowledge | Empirical account of whether and how the four representation characteristics relate to the four error measures | Stated implicitly; no mechanism or competing explanation |
| Proposed artifact | None named | `not established` |
| Existing methods | Not discussed | `not established` |
| Evidence of a limitation | None provided | `not established` |
| Data and resources | None named | `not established` |
| Constraints | Only authorship/date (Adnan, 2 September 2026); no time, compute, access, or ethics constraints | `not established` |

The note is a variable-definition exercise. Its useful property is that both sides of the relationship are quantitatively measurable; its weakness is that every supporting element of a study is missing.

## 2. Five criteria (provisional)

Assessments use the skill's scale: supported, partly supported, unsupported, insufficient evidence. No criterion is fully supported on current evidence.

| Criterion | Evidence | Assessment |
|---|---|---|
| Novel | No state of the art, no comparison set, no statement of what finding would be new relative to existing knowledge | insufficient evidence |
| Creative | Original combination of known measurable quantities; no non-obvious mechanism, hypothesis, or explanatory concept is devised | insufficient evidence |
| Uncertain | Whether and how error distribution changes with representation characteristics is genuinely unknown; no competing explanations or boundary conditions are specified | partly supported |
| Systematic | Variables and metrics are named; data, protocol, baselines, analysis plan, and decision rules are absent | partly supported |
| Transferable/Reproducible | No data, code, configuration, or license plan; results could not be reproduced from the document | insufficient evidence |

**Frascati basis:** the five criteria are novel, creative, uncertain, systematic, and transferable and/or reproducible, and all five are to be met jointly, at least in principle. Chapter 2, §§2.7-2.8, p. 47; §2.13, p. 48. Because the criteria are not jointly evidenced, no R&D classification follows.

**S2 Informatics interpretation:** "partly supported" on Uncertain and Systematic is a descriptive reading of the note, not an R&D finding. A measurable unknown is necessary but not sufficient; the study still needs evidence that the unknown is worth resolving against existing work.

## 3. Evidence registry

Rows record what the claims rest on. `Supports = no` means the row does not support the claim, not that the claim is false.

| ID | Claim | Source | Locator | Supports | Checked |
|---|---|---|---|---|---|
| E1 | Research question concerns representation characteristics and error distribution | `contoh_pertanyaan_penelitian.pdf` | p. 1 | yes | 2026-11-30 |
| E2 | Four independent variables are defined | `contoh_pertanyaan_penelitian.pdf` | p. 1 | yes | 2026-11-30 |
| E3 | Four dependent variables are defined | `contoh_pertanyaan_penelitian.pdf` | pp. 1-2 | yes | 2026-11-30 |
| E4 | A state of the art exists for this relationship and is identified | missing | missing | no | n/a |
| E5 | An evidenced limitation in existing work motivates the study | missing | missing | no | n/a |
| E6 | The study's finding would be novel against a named comparison set | missing | missing | no | n/a |
| E7 | Baselines are available or their absence is justified | missing | missing | no | n/a |
| E8 | A dataset with provenance and license permits the work | missing | missing | no | n/a |
| E9 | Reproducibility is planned | missing | missing | no | n/a |
| E10 | Frascati treats these five criteria as jointly required for R&D | `Frascati Manual 2015.md` | Chapter 2, §§2.7-2.8, p. 47; §2.13, p. 48 | yes | 2026-11-30 |

No literature source is invented to fill E4-E9. `Source = missing` is the record.

## 4. Quality gate

Gate items as listed in `SKILL.md` step 7. Status is `met`, `not met`, `partial`, or `not applicable`.

| # | Gate item | Status | Evidence |
|---|---|---|---|
| 1 | Research problem is clear | met | One bounded question, p. 1 |
| 2 | State of the art is identified or explicitly unknown | not met | No literature and no explicit unknown statement |
| 3 | Gap is evidenced, not asserted | not met | No gap claimed, none evidenced |
| 4 | Novelty is defined against a comparison set | not met | No comparison set |
| 5 | Uncertainty is concrete | partial | Empirical relationship unknown; no competing explanations or conditions |
| 6 | Proposed method/mechanism is clear | partial | Measurement variables named; no method or mechanism |
| 7 | Baselines are available or their absence is justified | not met | No baselines, no justification |
| 8 | Experiment is feasible | partial | Measures are computable in principle; no data, compute, or access plan |
| 9 | Metrics answer the question | partial | Error measures named, not operationalised; no thresholds |
| 10 | Reproducibility is planned | not met | No data, code, or configuration plan |
| 11 | Data/model/API provenance, licenses, and terms permit the work | not applicable | No data, model, or API named |
| 12 | Personal/sensitive data, consent, anonymisation, ethics/IRB addressed | not applicable | No data or human subjects named |
| 13 | Human evaluation protocol, safeguards, reliability where applicable | not applicable | No human evaluation proposed |
| 14 | Safety, misuse, fairness, environmental, domain harms assessed | not met | No assessment; class-dependent error has fairness implications |
| 15 | AI-assisted annotation, generation, evaluation, or writing disclosed | not applicable | No AI-assisted data or writing step described |
| 16 | Contribution expressible as knowledge, not only an artifact | met | Relationship claim, not a product claim |
| 17 | Claim is not merely implementation | met | No system-building claim |
| 18 | No novelty claim lacks evidence | met | No novelty claim made |

Gate result: 4 met, 4 partial, 6 not met, 4 not applicable. Items 2-4 and 7 are the critical failures; items 10 and 14 are additional unmet gate items.

## 5. Experimental specification

| Area | Status | Detail |
|---|---|---|
| Data | missing | No dataset, domain, sample size, or provenance |
| Split / leakage | missing | No train/validation/test split or leakage rule |
| Baselines | missing | No comparison models or representations |
| Variables | specified | IVs and DVs listed, pp. 1-2; operational definitions absent |
| Metrics | partial | Confusion matrix, FP/FN, inter-class error, confidence, margin named; formulas and thresholds absent |
| Scenarios | missing | No conditions, strata, or manipulation levels for the IVs |
| Ablation / component analysis | missing | No component or factor-isolation plan |
| Statistics | missing | No test, effect size, or multiplicity plan |
| Reproducibility package | missing | No code, seeds, environment, or artifact release |
| Failure analysis | partial | Error analysis is the dependent variable; no protocol for classifying failure modes beyond the named metrics |

## 6. Verdict

**`Insufficient evidence to judge`.** The proposal has a coherent research question and measurable variables, but the state of the art, evidenced gap, baselines, data, and reproducibility plan are absent. Under the Validation Mode decision rules, failed critical items — evidenced gap, falsifiable claim, and baselines — block `Moderate` regardless of the question's coherence. The label would move to `Moderate research potential` only after those items are supplied.

- **R&D type:** `not established`. The five criteria are not jointly evidenced, so no Frascati category is assigned.
- **Research depth:** `not established`. The question targets an empirical investigation, but no evidence yet supports that depth label.

## 7. Missing evidence, in priority order

1. **State of the art.** Peer-reviewed work relating representation characteristics (dimensionality, sparsity, activation statistics, class separability) to error structure, calibration, confidence, or margins.
2. **Evidenced gap.** A specific limitation in that work, with the comparison set and the exact claim that remains unresolved.
3. **Data.** A named dataset or data-collection plan with provenance, license, and task/domain justification.
4. **Baselines.** Named models or representations that the study compares against, or a justified reason why none exist.
5. **Operational definitions.** Formulas, thresholds, and measurement procedure for each IV and DV, including how margin and confidence are computed.
6. **Protocol.** Split and leakage rules, IV manipulation levels, scenarios, and the decision rule linking measurements to the research question.
7. **Statistical plan.** Tests, effect sizes, repeated-run handling, and multiplicity control.
8. **Reproducibility package.** Code, seeds, environment, and release plan for data and analysis.

## 8. Next actions

| # | Action | Deliverable |
|---|---|---|
| 1 | Build a literature matrix on representation geometry and error structure, marking each entry's finding and limitation | `sota-matrix.md` |
| 2 | Write a gap statement that names the comparison set and the unresolved claim; if the gap fails, revise the question | `gap-statement.md` |
| 3 | Select dataset(s) and baselines with provenance, license, and access constraints | `data-baseline-plan.md` |
| 4 | Operationalise every IV and DV, and fix split, scenario, and statistical rules | `experiment-protocol.md` |
| 5 | Assemble a reproducibility skeleton and analysis plan before any experiment runs | `repro-package/` and `analysis-plan.md` |

## Labels used

- **Frascati basis:** only the joint-criteria statement in §§2.7-2.8 and §2.13, verified against `Frascati Manual 2015.md`.
- **S2 Informatics interpretation:** the reading of "partly supported" and the prioritisation of gate items.
- **AI heuristic:** none used for a factual claim in this record.

Frascati is a framework for identifying R&D. It is not a thesis regulation and does not require this record's structure.
