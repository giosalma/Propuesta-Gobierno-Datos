# 3.2 Master Data Management (MDM) Repository — Single Customer View

[⬅️ Back to Layer 3](../README.md) | [🇪🇸 Ver en Español](../../../es/03-gobierno-datos-centralizado/02-mdm-datos-maestros/README.md)

## 1. Business Use Case: Multi-System Single Customer View

Consolidates duplicate customer records across Core, CRM, and legacy systems into a single authoritative **Golden Record** without disrupting source transactional systems.

## 2. MDM Consolidation Flow (Match, Merge & XREF)

1. **Validated Silver Ingestion:** Accepts only records passing the [Data Quality & Cleansing Engine](../03-data-quality-cleansing/README.md) Quality Gates.
2. **Match (Deterministic & Probabilistic):** Exact normalized ID matching + fuzzy matching on name, email, and phone; borderline matches route to the **Gray Zone**.
3. **Survivorship & Merge:** Source-trust precedence (Core > CRM > Legacy) and recency rules.
4. **Cross-Reference Table (XREF):** Full lineage mapping every `golden_id` back to each `source_system` and `source_id`.

## 3. Executable PoC Artifacts (`../poc-calidad-mdm`)

| Artifact | Path | MDM Role |
| :--- | :--- | :--- |
| **Python MDM Pipeline** | [`run_mdm_pipeline.py`](../poc-calidad-mdm/src/run_mdm_pipeline.py) | Standardization, Match/Merge, survivorship, and XREF generation |
| **BigQuery SQL** | [`bigquery_mdm_sql.sql`](../poc-calidad-mdm/src/bigquery_mdm_sql.sql) | Bronze/Silver/Gold and XREF SQL transformations in BigQuery Sandbox |
| **Golden Record** | [`gold_clientes_golden_record.csv`](../poc-calidad-mdm/outputs/gold_clientes_golden_record.csv) | Consolidated single customer master records |
| **XREF Table** | [`gold_clientes_xref.csv`](../poc-calidad-mdm/outputs/gold_clientes_xref.csv) | 1-to-N traceability to source systems |
