# 3.3 Data Quality & Cleansing Engine (Quality Gates & Stewardship)

[⬅️ Back to Layer 3](../README.md) | [🇪🇸 Ver en Español](../../../es/03-gobierno-datos-centralizado/03-calidad-y-limpieza/README.md)

## 1. Purpose of the Data Quality Engine

Operates as a mandatory **Quality Gate** before any record enters the [MDM Repository](../02-master-data-management/README.md), enforcing **DAMA-DMBOK** dimensions: Completeness, Accuracy, Validity, Uniqueness, Consistency, and Timeliness.

## 2. Exception Management & Evidence (`../poc-calidad-mdm`)

| Artifact | Path | Data Quality Role |
| :--- | :--- | :--- |
| **Source Datasets** | [`data/`](../poc-calidad-mdm/data/) | 3 simulated sources (`core_clientes.csv`, `crm_clientes.csv`, `legado_clientes.csv`) |
| **Quarantine Rejections** | [`cuarentena_rechazos.csv`](../poc-calidad-mdm/outputs/cuarentena_rechazos.csv) | Blocked records with exact failure reason |
| **Gray Zone (Stewardship)** | [`zona_gris_stewardship.csv`](../poc-calidad-mdm/outputs/zona_gris_stewardship.csv) | Ambiguous cases routed to Data Stewards |
| **Quality Scorecard** | [`scorecard_calidad.md`](../poc-calidad-mdm/outputs/scorecard_calidad.md) | Executive summary of computed quality metrics |
