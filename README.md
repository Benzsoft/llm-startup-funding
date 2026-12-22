# AI Business Models and Reported Private Fundraising

**Python research specification | Applied microeconomics / entrepreneurial finance | Project 4 of 7**

> Status: research design and implementation requirements only. The data pipeline, LLM integrations, dashboard and empirical analyses are **not implemented yet**. No findings, performance scores, trained models or publication claims are asserted.

## Research question

Among eligible operating-company offerings, how do reported financing amounts and investor participation differ across evidence-based AI business-model categories?

**Economic mechanism:** Capital requirements, scalability and information asymmetry differ between AI infrastructure providers, application developers and firms that merely use AI, potentially affecting financing patterns.

## Review and internship relevance

Retain as a conditional, higher-data-risk project. The LLM business-model taxonomy is central, but historical company descriptions are not guaranteed. Use contemporaneous evidence or a prospective cohort; do not classify old fundraising using today's website.

This project is designed to demonstrate large-dataset preparation, LLM-based text measurement, Python analysis and scientific writing. The current scope is primarily US public data; it does not claim global representativeness. A cross-country extension would require comparable data and a revised design.

## What the LLM contributes

Classify dated company product descriptions into AI infrastructure, AI application, AI adopter, non-AI or unknown; extract business-model evidence and distinguish primary products from promotional claims.

**Candidate paper contribution:** A dated taxonomy of AI business models linked to offering-level financing records with transparent coverage and amendment handling. Do not claim a financing premium caused by AI labeling.

**Working paper title:** *Financing the AI Economy: Business Models and Reported Private Capital Raising*

## Feasible starting scope

Audit 100 Form D operating-company issuers from a fixed filing cohort. Expand to 500 only if dated company-text coverage is sufficient. The repository name uses startup as shorthand; eligible firms are not assumed young unless age is independently observed.

- **Unit of analysis:** Issuer-offering episode, retaining each filing/amendment as a dated observation.
- **Primary outcome:** Amount sold as reported at the first eligible filing, converted only when currency interpretation is documented.
- **Secondary outcomes:** Reported investor count and changes in reported cumulative amount sold across linked amendments; no claim that these measure final round size, valuation or investor quality.
- **Estimated effort:** 8-12 weeks for a retrospective pilot if dated text is available; a prospective cohort may require months of observation.
- **First implementation task:** Audit historical text availability for a fixed 100-issuer cohort before implementing an economic outcome model.

## Data

| Source | Access / limitations |
| --- | --- |
| [SEC Form D Data Sets](https://www.sec.gov/data-research/sec-markets-data/form-d-data-sets) | Public exempt-offering records and amendments; not a complete census of venture capital or private fundraising. |
| [Form D field documentation](https://www.sec.gov/files/Form_D.pdf) | Defines offering amounts, amount sold, investor counts, issuer metadata and amendment fields. |
| [Company-published product descriptions](https://www.sec.gov/search-filings) | Supplement with individually verified company-domain pages or dated issuer releases. No bulk historical company-text dataset is assumed. Record exact page URLs and availability dates during collection. |

Public sources have been identified, but dataset coverage and a working end-to-end download have not yet been audited in this repository. No restricted administrative dataset or paid commercial database is assumed for the MVP. Human annotation and compute still have costs.

## Planned Python workflow

```mermaid
flowchart TD
    A["Source snapshots"] --> B["Clean and link records"]
    B --> C["LLM extraction with evidence"]
    C --> D["Human validation"]
    D --> E["Economic analysis"]
    E --> F["Tables, paper and inspection app"]
```

| Layer | Python tools | Purpose |
| --- | --- | --- |
| Acquisition and parsing | httpx, BeautifulSoup, lxml, pdfplumber | Cached source collection and document parsing |
| Data | pandas, PyArrow, DuckDB | Tables, joins, Parquet storage and local analytical queries |
| LLM integration | httpx, Pydantic; optional Transformers | Provider-neutral inference and structured outputs |
| Retrieval | scikit-learn; optional Sentence Transformers | Keyword/TF-IDF baseline and embedding comparison |
| Economics and evaluation | NumPy, SciPy, statsmodels, scikit-learn, rapidfuzz | Estimation, uncertainty and project-specific analysis |
| Reporting | matplotlib, Streamlit | Reproducible figures and evidence inspection |

Python 3.11 or 3.12 is the initial target. A laptop with roughly 16 GB RAM is a reasonable pilot starting point when inference is hosted and files are processed in chunks; this is a planning estimate, not a benchmark. Local large-model inference has model-specific memory/GPU requirements. No model training from scratch is required.

## Repository contents

| File | Purpose |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional requirements, acceptance criteria, scope and constraints |
| [docs/RESEARCH_DESIGN.md](docs/RESEARCH_DESIGN.md) | Hypotheses, estimands, methods, validity threats and paper outline |
| [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) | Planned schemas, units, identities and provenance |
| [docs/EVALUATION.md](docs/EVALUATION.md) | Gold-standard annotation, baselines and evaluation protocol |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Milestones and go/no-go criteria |
| [docs/SOURCES.md](docs/SOURCES.md) | Data, methods literature and Python documentation |
| [prompts/extract.md](prompts/extract.md) | Draft evidence-grounded task prompt |
| [schemas/annotation.schema.json](schemas/annotation.schema.json) | Common annotation interchange schema |
| [configs/pilot.json](configs/pilot.json) | Pilot settings; configuration specification, not an executable runner |
| [requirements.txt](requirements.txt) | Proposed base Python dependencies |
| [requirements-llm.txt](requirements-llm.txt) | Optional local-model and embedding dependencies |
| [.env.example](.env.example) | Empty credential/configuration placeholders |

## Preparing a development environment

```bash
git clone https://github.com/Benzsoft/llm-startup-funding.git
cd llm-startup-funding
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. Optional local models/embeddings use `python -m pip install -r requirements-llm.txt`; they can require substantial downloads. Dependencies are proposed ranges, not a tested lockfile. The commands above prepare an environment only; no application or analysis command exists yet. Implementation should begin with [the roadmap](docs/ROADMAP.md).

## Evaluation and limits

- Class macro-F1 and AI-promotion confusion
- Historical-text coverage and coverage by financing size
- Issuer/episode linkage precision
- Adjusted financing associations and missingness sensitivity

**Feasibility gate:** Require defensibly dated descriptions for at least 60 of 100 pilot issuers across more than one category, and report coverage by observed financing. This is a feasibility target, not evidence of unbiased coverage. If it fails, start a prospective cohort or restrict the paper to data/measurement methods; never silently use current text for historical classification.

- Historical descriptions are the largest access risk; archives may be incomplete or have usage restrictions.
- Form D omits many financing events and reflects reporting choices.
- First filing date is not founding date and amount sold is not enterprise valuation.
- Entity matching can confuse investment funds with portfolio companies.

Publication potential is conditional on a demonstrable contribution and honest evaluation. Negative/null results are valid; never tune the sample to force the proposed hypothesis. Data and source documents retain their original terms. No license grant is added in this initial specification; choose a code license before a software release.
