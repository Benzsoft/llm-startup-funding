# Research design

## Question, mechanism and unit

Among eligible operating-company offerings, how do reported financing amounts and investor participation differ across evidence-based AI business-model categories?

Capital requirements, scalability and information asymmetry differ between AI infrastructure providers, application developers and firms that merely use AI, potentially affecting financing patterns.

Unit: **Issuer-offering episode, retaining each filing/amendment as a dated observation**.

Primary outcome: **Amount sold as reported at the first eligible filing, converted only when currency interpretation is documented**.

Secondary outcomes: Reported investor count and changes in reported cumulative amount sold across linked amendments; no claim that these measure final round size, valuation or investor quality.

## Testable hypotheses

- Reported financing differs across AI business-model categories conditional on observable cohort and industry characteristics.
- Results are sensitive to treating promotional AI language as a separate category and to missing-text selection.

These are hypotheses, not findings. Register primary definitions and any confirmatory analysis before inspecting its final outcomes; label subsequent exploration separately.

## Estimation and design

- Exclude pooled investment funds and other non-operating issuers using disclosed issuer type, then define a technology/operating-company cohort without selecting on fundraising success.
- Link original filings and amendments into offering episodes; distinguish cumulative stock from incremental changes. Never sum amendment totals as separate rounds.
- Classify business models using text available no later than the financial observation's cutoff. Current pages with no defensible historical date enter only a prospective analysis.
- Estimate descriptive and adjusted differences in log(1 + reported amount sold), with cohort/sector controls and issuer-clustered intervals. Report raw distributions and robust estimators for skewness.
- Analyze the unknown-text group and selection explicitly. Matching on observables does not address unobserved firm quality, and absent subsequent filings are not evidence of failure or zero funding.

## Comparison designs

- AI keyword indicator
- Human business-model taxonomy
- TF-IDF classifier
- LLM classification with evidence and an explicit unknown category

Retain simple baselines even if an LLM performs worse. Report sample alignment and computational budgets for fair comparison. Correct arithmetic in Python; do not ask an LLM to invent missing economic observations or calculate the final regression.

## Contribution and novelty audit

A dated taxonomy of AI business models linked to offering-level financing records with transparent coverage and amendment handling. Do not claim a financing premium caused by AI labeling.

Before implementation, review at least 10 closely related papers and record their question, data, method, identification, result and limitations in a literature matrix. The sources in [SOURCES.md](SOURCES.md) are starting points, not an exhaustive review or certification of novelty. Identify the specific difference in economic question or validated measurement, not simply the use of a newer model.

## Validity threats

- Historical descriptions are the largest access risk; archives may be incomplete or have usage restrictions.
- Form D omits many financing events and reflects reporting choices.
- First filing date is not founding date and amount sold is not enterprise valuation.
- Entity matching can confuse investment funds with portfolio companies.

Separate model-measurement error from economic sampling uncertainty. Use a probability validation subsample or explicitly weighted validation design when estimating population error; rare-class enrichment alone is not representative. Propagate uncertainty through aggregation and analysis where practical and report human-only sensitivity results.

For historical forecasting, document the model's training cutoff and the public availability of every feature. A chronological train/test split is necessary but does not eliminate knowledge already present in model weights. A frozen-model prospective evaluation is the strongest practical fallback when training data are unknown.

## Paper outline

Working title: **Financing the AI Economy: Business Models and Reported Private Capital Raising**

1. Introduction: economic problem, mechanism, contribution and scope.
2. Related work: closest economics and text-as-data papers, including differences from this design.
3. Data: sampling, source coverage, joins, timing, exclusions and access.
4. LLM measurement: taxonomy, prompts, model versions, human validation, cost and errors.
5. Empirical strategy: estimand, assumptions, baselines and uncertainty.
6. Results: primary outcome, comparison methods, economic magnitude and null findings when applicable.
7. Robustness: prompt/model sensitivity, missingness, alternative definitions and leakage checks.
8. Discussion: economic interpretation, limits, generalizability and next research steps.
9. Reproducibility appendix: code version, manifests, configurations, data dictionary and annotation rubric.

## Planned tables and figures

- Sample-flow and coverage table, including missing/abstained observations.
- Human-label agreement and LLM confusion/extraction-error table.
- Baseline-versus-LLM comparison with confidence intervals.
- Primary economic result and sensitivity figure.
- Cost/coverage and model/prompt robustness appendix.

No results exist yet. Choose the target journal or workshop only after evaluating the contribution; do not imply that a general software demo is already a scientific paper.
