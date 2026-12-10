# 3.2 Repositorio de Datos Maestros — MDM (Single Customer View)

[⬅️ Volver a Capa 3](../README.md) | [🇬🇧 Read in English](../../../en/03-centralized-data-governance/02-master-data-management/README.md)

## 1. Caso de Uso de Negocio: Vista Única de Cliente (*Single Customer View*)

Consolida clientes duplicados entre sistemas Core, CRM y legados en un único registro maestro confiable (**Golden Record**) sin alterar los sistemas transaccionales de origen.

## 2. Flujo de Consolidación MDM (Match, Merge & XREF)

1. **Ingesta Silver:** Recibe únicamente registros que aprobaron los *Quality Gates* del [Motor de Calidad](../03-calidad-y-limpieza/README.md).
2. **Match (Determinístico y Probabilístico):** Identificación oficial exacta + similitud difusa de nombre, correo y teléfono; los casos ambiguos pasan a **Zona Gris**.
3. **Survivorship & Merge:** Precedencia por fuente (Core > CRM > Legado) y frescura temporal.
4. **Tabla XREF:** Trazabilidad completa entre `golden_id` y cada `source_system` + `source_id`.

## 3. Evidencia Ejecutable (`../poc-calidad-mdm`)

| Artefacto | Ubicación | Rol en MDM |
| :--- | :--- | :--- |
| **Pipeline Python MDM** | [`run_mdm_pipeline.py`](../poc-calidad-mdm/src/run_mdm_pipeline.py) | Normalización, Match/Merge, Survivorship y XREF |
| **SQL en BigQuery** | [`bigquery_mdm_sql.sql`](../poc-calidad-mdm/src/bigquery_mdm_sql.sql) | Modelado Bronze/Silver/Gold y XREF en BigQuery Sandbox |
| **Golden Record** | [`gold_clientes_golden_record.csv`](../poc-calidad-mdm/outputs/gold_clientes_golden_record.csv) | Registro maestro único consolidado |
| **Tabla XREF** | [`gold_clientes_xref.csv`](../poc-calidad-mdm/outputs/gold_clientes_xref.csv) | Trazabilidad 1 a N con sistemas origen |
