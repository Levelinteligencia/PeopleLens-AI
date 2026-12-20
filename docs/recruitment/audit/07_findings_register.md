# PeopleLens Recruitment: findings register

Date: 2026-12-20. Source: repository inventory of Levelinteligencia/PeopleLens-AI, main branch, commit ec585a1a70629a139e1552e64777225f3773b9ff.

## REC-01: real ATS integration not evidenced

Status: open. ATS_CLOUD artifacts exist, but integration with a real ATS still needs evidence. Next action: document the source system, the extraction route and one reconciled load, with counts.

## REC-02: requisition and application separation

Status: positive control. fact_requisition and fact_application are separate, which protects funnel math from double counting. Next action: keep this separation in every new model and test it.

## REC-03: fields lost before L3

Status: open. recruiter_id, screening_date and interview_date exist at source and ingestion, but do not reach the L3 facts. Next action: decide if each field is needed for certified KPIs, then carry it through with lineage or record why it stops.

## REC-04: Time to Hire accepted offer filter

Status: open, needs a definition decision. The rule requires an accepted offer, and ADR-0005 supports that reading, but the semantic SQL does not explicitly apply the accepted offers filter. Next action: confirm the official rule, then align SQL, contract and tests in one change.

## REC-05: no Recruitment Home yet

Status: open, expected at this stage. A generic Streamlit interface exists, and no Recruitment specific Home was located. Next action: Discovery first. The Home answers what the user must understand in the first 30 seconds, with governed data only.

## Guardrails for closing findings

- Evidence before status change: file, commit and test output, not opinion.
- Demo values stay labelled as demo, with synthetic data.
- Human review stays in every decision about a person, with explanation and contestation.
- No client name, real candidate data or copyable architecture detail in public material.
