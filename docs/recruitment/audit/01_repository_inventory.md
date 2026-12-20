# PeopleLens Recruitment: repository inventory

Date: 2026-12-20. Repository: Levelinteligencia/PeopleLens-AI. Reference branch: main.
Snapshot reviewed: commit ec585a1a70629a139e1552e64777225f3773b9ff, dated 2026-12-18.
Mode: read only. No code was changed during this inventory.

## Scope

This inventory starts the technical audit of the Recruitment module before Discovery and before any Home design. It records what exists, what is only documented, and what still needs evidence. Client names, real candidate data, prices and copyable architecture detail stay out of public material.

## Tree summary

The main branch tree contains 258 entries: 223 files and 35 directories.

- docs/: 63 files
- src/: 93 files
- config/: 25 files
- data/: 18 files
- tests/: 13 files
- app/: 6 files
- Remaining entries sit in other top level folders.

Also located: 35 ADRs plus the ADR index, 18 KPI contracts, and artifacts for ATS_CLOUD, fact_requisition and fact_application. The view vw_hiring is documented in ADR-0005, but no implementation was located.

## KPI contract status

- Time to Fill: CERTIFIED in its contract.
- Hiring Volume: CERTIFIED in its contract.
- Time to Hire: DECLARED.
- Offer Acceptance Rate: DECLARED.
- Cited values remain demonstration results with synthetic data. They must stay labelled as demo.

## Static lineage trace

Traced statically: ATS to RAW to Staged/L1 to L2 Conformed to Data Quality and quarantine to L3 to Semantic Layer to MCP/Agent. Gaps were registered as findings. Pipeline and tests were not executed in this step, so nothing here is presented as dynamically validated.

## Findings, summary

- REC-01: integration with a real ATS is not yet evidenced.
- REC-02: separation between requisition and application is implemented, a positive control.
- REC-03: recruiter_id, screening_date and interview_date exist at source and ingestion, but do not reach the L3 facts.
- REC-04: the Time to Hire rule requires an accepted offer, but the semantic SQL does not explicitly apply the accepted offers filter.
- REC-05: a generic Streamlit interface exists, but no Recruitment specific Home was located.

Detail and next actions live in 07_findings_register.md.

## Next concrete action

Controlled validation of the pipeline and the L3 layer in an isolated environment, using the smoke profile and a copy of the repository. Before closing REC-04, confirm whether the official Time to Hire rule stays restricted to accepted offers, as ADR-0005 states, or changed to any application with admission.
