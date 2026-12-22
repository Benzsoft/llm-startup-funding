# Data dictionary and provenance

This is a planned schema; field names may be refined after the pilot. Record all changes in a versioned migration note.

## Analysis unit

Issuer-offering episode, retaining each filing/amendment as a dated observation.

## Project fields

| Field | Type | Definition / constraint |
| --- | --- | --- |
| issuer_cik | string | SEC issuer identifier |
| accession | string | Unique filing |
| offering_episode_id | string | Audited original/amendment group |
| filed_at | UTC datetime | Public filing cutoff |
| amount_sold_reported | nullable decimal | Cumulative as-filed amount, not valuation |
| offering_target | nullable decimal | Numeric target only when specified |
| investor_count_reported | nullable integer | Disclosed count |
| text_available_at | nullable UTC datetime | Verified date of descriptive evidence |
| business_model_label | enum | Taxonomy label or unknown |
| historical_eligible | boolean | Text was available by observation cutoff |
| issuer_age | nullable float | Observed age only; never impute from first Form D filing |

## Common source/annotation fields

| Field | Type | Meaning |
| --- | --- | --- |
| source_id | string | Stable source record identity, independent of local path |
| source_url | URI | Exact public source or authorized data endpoint |
| available_at | UTC datetime or explicit unknown | When the information became publicly available; not download time |
| downloaded_at | UTC datetime | Acquisition timestamp |
| source_version | string | Filing accession, database release or archive version |
| content_checksum | string | Integrity identifier for the stored snapshot |
| passage_id | string | Source and deterministic passage locator |
| start_offset / end_offset | integer | Offsets into the preserved source representation |
| label | enum | Task label or explicit abstention |
| evidence | list | Source ID, passage ID and exact supporting quotation |
| attributes | object | Project-specific extracted terms defined above; version and validate before production |
| model_id / model_revision | string | Actual model and immutable revision when available |
| prompt_version | string | Versioned prompt identifier |
| run_id | string | Execution configuration and manifest identifier |
| review_status | enum | unreviewed / accepted / corrected / rejected |

## Storage conventions

- Raw snapshots: local `data/raw/`, immutable and excluded from Git.
- Intermediate tables: local `data/interim/`, typed Parquet with schema version.
- Analysis tables: local `data/processed/`, frozen manifest and explicit primary key.
- Model-response cache: local `data/cache/`, configuration/model-version aware, excluded from Git.
- Outputs: local `outputs/`, reproducible tables, figures and run manifests; publish only reviewed artifacts.
- Human reference labels: separate development/test splits with an adjudication ledger; publish only when source terms permit.

## Join and missingness rules

Identifiers are strings, with no silent removal of leading zeros. Specify whether each join is one-to-one, one-to-many or many-to-one and report unmatched rows. Null means unknown/missing; false and zero are observed values. Absence of a disclosure is not automatically absence of the economic condition. Keep `abstain`, `not_applicable`, `parse_failure` and `source_unavailable` distinguishable in quality reports.

Dates use ISO 8601 and explicit time zones. Store original and normalized monetary/rate units together. Preserve original publication versions; a later amendment cannot retroactively supply a historical predictor. Never merge current labels into historical outcomes without a defensible availability date.

## Data sources

| Source | Access / limitations |
| --- | --- |
| [SEC Form D Data Sets](https://www.sec.gov/data-research/sec-markets-data/form-d-data-sets) | Public exempt-offering records and amendments; not a complete census of venture capital or private fundraising. |
| [Form D field documentation](https://www.sec.gov/files/Form_D.pdf) | Defines offering amounts, amount sold, investor counts, issuer metadata and amendment fields. |
| [Company-published product descriptions](https://www.sec.gov/search-filings) | Supplement with individually verified company-domain pages or dated issuer releases. No bulk historical company-text dataset is assumed. Record exact page URLs and availability dates during collection. |

Public availability does not automatically grant unrestricted redistribution. Publish download manifests, allowed small examples and derived measurements as permitted by each source. Use synthetic fixtures only for functional tests and mark them explicitly as synthetic.
