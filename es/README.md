# Portafolio de Gobierno de Datos y Arquitectura Empresarial (Español)

[⬅️ Inicio del Repositorio](../README.md) | [🇬🇧 Read in English](../en/README.md)

## 1. Resumen Ejecutivo

Las organizaciones modernas enfrentan arquitecturas fragmentadas, silos transaccionales y falta de gobierno formal sobre sus activos de información. Este portafolio presenta una propuesta integral que articula **TOGAF 10** y **DAMA-DMBOK2** para transformar silos operativos en activos de datos confiables, trazables y listos para Analítica Avanzada, Inteligencia Artificial y toma de decisiones ejecutivas.

## 2. Arquitectura de Referencia: Ecosistema de Gobierno y MDM

![Arquitectura de Referencia - Ecosistema de Gobierno de Datos y MDM](./assets/Gobierno_Datos_Anim_ES.drawio.svg)

## 3. Mapa de Capas y Artefactos (Alineado 1 a 1 con el Diagrama)

| Capa | Módulo | Estado |
| :--- | :--- | :--- |
| **00. Transversal** | [Marco de Gobierno Corporativo (Políticas, Comités, RACI y Zero Trust)](./00-marco-gobierno-corporativo/README.md) | ✅ Publicado |
| **01. Capa 1** | [Sistemas Core y Contratos de Datos (Silos Originales e Interoperabilidad)](./01-sistemas-core-y-contratos-datos/) | ⏳ Próximo |
| **02. Capa 2** | [Integración y Procesamiento de Datos (Data Fabric)](./02-integracion-data-fabric/) | ⏳ Próximo |
| **03. Capa 3** | [Gobierno de Datos Centralizado (DAMA-DMBOK)](./03-gobierno-datos-centralizado/README.md) | ✅ MDM, Calidad y PoC / ⏳ Catálogo y Linaje |
| └─ **3.1** | [Catálogo de Datos y Linaje](./03-gobierno-datos-centralizado/01-catalogo-y-linaje/) | ⏳ Próximo |
| └─ **3.2** | [Repositorio de Datos Maestros — MDM](./03-gobierno-datos-centralizado/02-mdm-datos-maestros/README.md) | ✅ Publicado |
| └─ **3.3** | [Motor de Calidad y Limpieza de Datos](./03-gobierno-datos-centralizado/03-calidad-y-limpieza/README.md) | ✅ Publicado |
| └─ **PoC** | [PoC Ejecutable Calidad + MDM (Python + BigQuery Sandbox)](./03-gobierno-datos-centralizado/poc-calidad-mdm/README_POC.md) | ✅ Publicado |
| **04. Capa 4** | [Consumo Analítico, IA y Reportes Regulatorios (Azure)](./04-consumo-analitico-y-regulatorio/) | ⏳ Próximo |

## 4. Portafolio de Arquitectura y Gobierno

| Repositorio | Enfoque Estratégico | Estándares y Tecnologías |
| :--- | :--- | :--- |
| **[Propuesta-Gobierno-Datos](https://github.com/giosalma/Propuesta-Gobierno-Datos)** | Portafolio ejecutivo de Gobierno de Datos, Arquitectura de Referencia (Data Fabric + MDM + Calidad + Analítica/IA), Marco Operativo, Matriz RACI, Políticas Zero Trust y KPIs de impacto. | DAMA-DMBOK, TOGAF 10, MDM, Data Quality, GCP, Azure |
| **[Enterprise-GenAI-Gateway](https://github.com/giosalma/Enterprise-GenAI-Gateway)** | Arquitectura base en Python para gobernar e integrar datos corporativos con modelos de lenguaje (LLMs) bajo controles de seguridad, cumplimiento y escalabilidad. | Python, GenAI, APIs, MLOps, Data Governance |
