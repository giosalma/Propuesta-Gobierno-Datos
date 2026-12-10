# Enterprise Data Governance & Architecture Portfolio (English)

[⬅️ Repository Home](../README.md) | [🇪🇸 Leer en Español](../es/README.md)

## 1. Executive Summary

Modern enterprises struggle with fragmented architectures, transactional silos, and weak governance over critical information assets. This portfolio delivers a white-label blueprint combining **TOGAF 10** and **DAMA-DMBOK2** to transform operational silos into trustworthy, traceable data assets ready for Advanced Analytics, Artificial Intelligence, and executive decision-making.

## 2. Reference Architecture: Data Governance & MDM Ecosystem

> *Visual reference: An English-labeled version of the animated architecture diagram will be placed in `./assets/Data_Governance_Anim_EN.drawio.svg`. In the meantime, you can inspect the Spanish reference diagram at [`../es/assets/Gobierno_Datos_Anim.drawio.svg`](../es/assets/Gobierno_Datos_Anim.drawio.svg).*

## 3. Architecture Layers & Artifacts (Aligned 1-to-1 with the Diagram)

| Layer | Module | Status |
| :--- | :--- | :--- |
| **00. Transversal** | [Corporate Governance Framework (Policies, Councils, RACI & Zero Trust)](./00-corporate-governance-framework/README.md) | ✅ Published |
| **01. Layer 1** | [Core Systems & Data Contracts (Original Silos & Interoperability)](./01-core-systems-data-contracts/) | ⏳ Planned |
| **02. Layer 2** | [Integration & Data Processing (Data Fabric)](./02-integration-data-fabric/) | ⏳ Planned |
| **03. Layer 3** | [Centralized Data Governance (DAMA-DMBOK)](./03-centralized-data-governance/README.md) | ✅ MDM, Quality & PoC / ⏳ Catalog & Lineage |
| └─ **3.1** | [Data Catalog & Lineage](./03-centralized-data-governance/01-data-catalog-lineage/) | ⏳ Planned |
| └─ **3.2** | [Master Data Management (MDM) Repository](./03-centralized-data-governance/02-master-data-management/README.md) | ✅ Published |
| └─ **3.3** | [Data Quality & Cleansing Engine](./03-centralized-data-governance/03-data-quality-cleansing/README.md) | ✅ Published |
| └─ **PoC** | [Executable Quality + MDM PoC (Python + BigQuery Sandbox)](./03-centralized-data-governance/poc-calidad-mdm/README_POC.md) | ✅ Published |
| **04. Layer 4** | [Analytics, AI & Regulatory Consumption (Azure)](./04-analytics-ai-regulatory-consumption/) | ⏳ Planned |

## 4. Architecture & Governance Portfolio

| Repository | Strategic Focus | Standards & Technologies |
| :--- | :--- | :--- |
| **[Propuesta-Gobierno-Datos](https://github.com/giosalma/Propuesta-Gobierno-Datos)** | Executive Data Governance portfolio, Reference Architecture (Data Fabric + MDM + Quality + Analytics/AI), Operating Model, RACI Matrix, Zero Trust policies, and impact KPIs. | DAMA-DMBOK, TOGAF 10, MDM, Data Quality, GCP, Azure |
| **[Enterprise-GenAI-Gateway](https://github.com/giosalma/Enterprise-GenAI-Gateway)** | Python-based enterprise architecture to govern and integrate corporate data with Large Language Models (LLMs) under security, compliance, and scalability controls. | Python, GenAI, APIs, MLOps, Data Governance |
