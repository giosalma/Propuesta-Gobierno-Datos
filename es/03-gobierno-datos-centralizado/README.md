# 03. Capa de Gobierno de Datos Centralizado (DAMA-DMBOK)

[⬅️ Volver al Portafolio en Español](../README.md) | [🇬🇧 Read in English](../../en/03-centralized-data-governance/README.md)

## 1. Propósito de la Capa 3

La **Capa de Gobierno de Datos Centralizado** constituye el núcleo de confianza del ecosistema. Recibe flujos estandarizados desde la Capa de Integración (*Data Fabric*), aplica controles de calidad y consolidación maestra, documenta linaje/metadatos y devuelve **Datos Confiables (*Golden Record*)** listos para consumo analítico y regulatorio.

Esta carpeta replica 1 a 1 los **tres bloques** definidos en el diagrama maestro:

| Bloque en el Diagrama | Submódulo | Estado |
| :--- | :--- | :--- |
| **3.1 Catálogo de Datos y Linaje** | [`01-catalogo-y-linaje/`](./01-catalogo-y-linaje/) | ⏳ Próximo |
| **3.2 Repositorio de Datos Maestros — MDM** | [`02-mdm-datos-maestros/`](./02-mdm-datos-maestros/README.md) | ✅ Publicado |
| **3.3 Motor de Calidad y Limpieza de Datos** | [`03-calidad-y-limpieza/`](./03-calidad-y-limpieza/README.md) | ✅ Publicado |
| **PoC Integrada Ejecutable (USD 0)** | [`poc-calidad-mdm/`](./poc-calidad-mdm/README_POC.md) | ✅ Publicado |

## 2. Arquitectura Agnóstica (6 Planos) y Solución GCP

### Arquitectura Agnóstica (6 Planos)
![Arquitectura Agnóstica MDM y Calidad](./assets/arquitectura-agnostica-mdm.svg)

### Arquitectura de Solución en GCP (con equivalencias Azure / AWS)
![Arquitectura de Solución en GCP](./assets/arquitectura-solucion-gcp.svg)

| Capacidad | Google Cloud (Solución Definitiva) | Equivalente Azure | Equivalente AWS |
| :--- | :--- | :--- | :--- |
| **Almacenamiento Raw / Medallion** | Cloud Storage + BigQuery | ADLS Gen2 + Microsoft Fabric / Synapse | Amazon S3 + Redshift / Glue |
| **Calidad, Catálogo y Linaje** | Dataplex + Data Catalog | Microsoft Purview | AWS Glue Data Quality + DataZone |
| **Orquestación y Pipelines** | Cloud Composer / Dataform | Azure Data Factory / Synapse Pipelines | AWS Step Functions / MWAA |
| **Visualización Scorecard** | Looker Studio | Power BI | Amazon QuickSight |
