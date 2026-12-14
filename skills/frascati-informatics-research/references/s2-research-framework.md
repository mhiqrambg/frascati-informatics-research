# S2 Informatics Research Framework

## Status of this document

This is an **S2 Informatics interpretation and AI heuristic**, not a Frascati thesis requirement. It operationalises Frascati's R&D-identification concepts for thesis advising.

## Core distinction

| Implementation-centered | Research-centered |
|---|---|
| Problem -> requirements -> design -> development -> testing -> deployment | Problem -> evidenced gap -> research question -> hypothesis/proposition -> method -> experimental design -> baselines -> evaluation -> analysis -> knowledge contribution |
| Success: system functions | Success: evidence answers a non-trivial question and changes what is known |

Neither column is morally superior. The distinction identifies whether the proposed endpoint matches a Master's research contribution.

## S1-to-S2 transformation pattern

| Starting formulation | Upgrade question |
|---|---|
| Build an app using model M for domain D. | Under what conditions does mechanism X improve outcome Y over baselines, and why/when does it fail? |
| Deploy a model at the edge. | What compression, adaptation, or scheduling mechanism best manages the measured accuracy-latency-energy trade-off under stated constraints? |
| Make an AI framework. | Does the specified framework mechanism improve reproducibility, adaptation, reliability, or efficiency versus defined alternatives? |
| Fine-tune an LLM. | Which adaptation or retrieval mechanism changes robustness, factuality, cost, or safety under domain shift, relative to baselines? |

## Evidence ladder for a proposal

1. Problem is consequential and bounded.
2. State of the art is documented.
3. A limitation is evidenced, not merely asserted.
4. The limitation becomes a researchable gap.
5. A proposed mechanism or explanatory proposition addresses the gap.
6. Comparison/baselines could falsify the claim.
7. Results are analysed, including limits and failures.
8. The resulting knowledge can be reproduced or used beyond a single deployment.

## Evidence Registry

This is an **S2 Informatics interpretation and AI heuristic**, not a Frascati requirement.

Register each state-of-the-art, gap, and novelty claim before it is used to justify the study.

| ID | Claim | Source (DOI/URL) | Locator | Supports | Checked |
|---|---|---|---|---|---|
| E1 |  |  |  | yes / part / no | YYYY-MM-DD |

- Every state-of-the-art, gap, and novelty claim needs one entry. Mark it `not established` when the supporting passage or locator is missing; a DOI or URL alone does not suffice.
- The supplied passage must support the exact claim as written, not a nearby or broader claim.
- `Supports` is `yes`, `part`, or `no`. For `part`, state what is missing and what would establish it.
- Among supplied materials, prefer primary sources; cite secondary sources only when they report the primary evidence precisely.
- Record when the supplied passage was checked. Before submission, the researcher should check whether the source was updated or retracted.
- `no` and `part` entries do not establish a gap or novelty claim; narrow the claim to what the evidence supports or ask the user for a stronger passage and locator.

## Minimum experimental specification

- Unit of analysis and dataset/data source.
- Inclusion/exclusion and split strategy; leakage control when relevant.
- Baselines selected for scientific relevance, not convenience alone.
- Independent variables and controlled variables.
- Dependent metrics aligned with the question.
- Scenarios including stress/domain-shift/resource conditions where relevant.
- Ablation or component analysis if claiming a multi-component mechanism.
- Repetitions, uncertainty intervals, or suitable statistical comparison when stochastic variation materially affects the claim. Report the number of repetitions and seeds, the seed policy, and the confidence-interval method.
- Effect size and the statistical test used, including its assumptions. Report raw and adjusted values where applicable.
- Multiple-comparison handling when testing several hypotheses, baselines, or configurations: state the correction or justify its absence.
- Missing data, exclusions, and dropped runs: state the rule, count, and effect on results.
- Reproduction package: code/version/configuration/seed/data-access protocol where ethically and legally feasible.
- Failure-mode and limitation analysis: report failed runs, stress conditions, and observed breakdowns, not only successful cases.

## Research ethics and data governance

This is an **S2 Informatics interpretation and AI heuristic**, not a Frascati classification rule.

- Identify data provenance, license/terms, and permitted use for datasets, models, APIs, and benchmarks.
- Identify personal, sensitive, biometric, educational, health, proprietary, or copyrighted data. Require consent, anonymisation, access controls, and ethics/IRB review when applicable.
- For human evaluation, define the evaluator population, consent/compensation, rubric, privacy protection, and reliability plan.
- Identify foreseeable safety, fairness, misuse, environmental, and domain-specific harms. State mitigation, scope boundary, or unresolved limitation.
- Disclose AI assistance in annotation, synthetic-data creation, evaluation, or writing when required by institutional, venue, or data-source rules.

## Honest status labels

| Status | Meaning |
|---|---|
| Strong research potential | A credible gap, uncertainty, method, and evaluation path are already specified. |
| Moderate research potential | A plausible research direction exists, but critical gap/method/evidence details are incomplete. |
| Weak research potential | The question or contribution is vague; substantial reframing is needed. |
| Primarily implementation-oriented | The endpoint is a deployed artifact, integration, or routine engineering activity without an established knowledge claim. |
| Insufficient evidence to judge | Required details or literature evidence are absent. |

Do not rank topics as “best” without evidence and user-specific constraints.

## Validation Decision Rules

This is an **S2 Informatics interpretation and AI heuristic**, not a Frascati requirement.

Apply these rules to the proposal as submitted, not to its stated ambition.

| Status | Conditions |
|---|---|
| Strong | All applicable gate items are supported; the gap and novelty are evidenced by `yes` registry entries; baselines and a reproduction plan are present. |
| Moderate | No critical failure; only non-critical gaps remain; at least one credible path to the missing evidence is specified. |
| Weak | The gap, research question, or method is vague; substantial reframing is needed before the study is researchable. |
| Primarily implementation-oriented | The endpoint is an artifact, integration, or routine engineering activity with no knowledge claim. |
| Insufficient evidence to judge | The proposal or source evidence needed to apply the other rules is missing. |

Critical items are: a gap evidenced by sources; a claim stated so that it can be falsified; at least one baseline or comparison that could falsify it; and confirmed feasibility for any access on which the study depends. A failed critical item blocks **Strong** and **Moderate** regardless of other strengths or any numeric score.

## Feasibility Gate

This is an **S2 Informatics interpretation and AI heuristic**, not a Frascati requirement.

Mark each item `confirmed`, `not confirmed`, or `not applicable`. `not applicable` requires a stated reason.

| Item | Status | Evidence or note |
|---|---|---|
| Data access and terms |  |  |
| Model or API access and terms |  |  |
| Licence for use and redistribution |  |  |
| Compute and time budget |  |  |
| Identifiable personal or sensitive data |  |  |
| Ethics / IRB review |  |  |
| Human-evaluation safeguards |  |  |
| Domain-specific harms and mitigations |  |  |

Any `not confirmed` item on which the study depends blocks **Strong** and **Moderate** until resolved or the scope is reduced.
