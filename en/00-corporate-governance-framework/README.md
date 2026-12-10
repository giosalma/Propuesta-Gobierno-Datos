# 00. Corporate Data Governance Framework & Operating Model

[⬅️ Back to English Portfolio](../README.md) | [🇪🇸 Ver en Español](../../es/00-marco-gobierno-corporativo/README.md)

## 1. Pragmatic Implementation Thesis

Effective Data Governance starts with clear accountability, enforceable security policies, and measurable business outcomes. This transversal framework aligns **DAMA-DMBOK2**, **TOGAF 10**, and **Zero Trust Security** across all four architectural layers.

> *Visual reference: See [`../../es/00-marco-gobierno-corporativo/modelo-operativo-gobierno-datos.svg`](../../es/00-marco-gobierno-corporativo/modelo-operativo-gobierno-datos.svg) (English SVG variant scheduled next).*

## 2. Three-Level Governance Operating Model

1. **Strategic Level — Executive Data Governance Council:** Defines corporate data strategy, approves enterprise policies, prioritizes domain investments, and resolves cross-functional escalations.
2. **Tactical Level — Domain Data Owners & Governance Office:** Translates policies into domain standards, approves business definitions, validates SLA/quality thresholds, and oversees regulatory compliance.
3. **Operational Level — Data Stewards & Data Custodians:** Executes day-to-day quality remediation, resolves MDM gray-zone exceptions, maintains metadata/lineage, and enforces technical access controls.

## 3. Accountability Matrix (RACI)

| Governance Activity | Executive Council | Data Governance Office | Data Owner | Data Steward | Data Custodian (IT) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Corporate Data Policy Approval | **A** | **R** | **C** | **I** | **I** |
| Critical Data Element (CDE) Definition | **I** | **C** | **A** | **R** | **I** |
| Data Quality Rules & Thresholds | **I** | **C** | **A** | **R** | **C** |
| MDM Gray-Zone Resolution | **I** | **I** | **A** | **R** | **C** |
| Zero Trust Access & Encryption Enforcement | **I** | **C** | **A** | **I** | **R** |
| Regulatory & Audit Evidence Reporting | **A** | **R** | **C** | **R** | **C** |
