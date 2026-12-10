# 3.3 Motor de Calidad y Limpieza de Datos (Quality Gates & Stewardship)

[⬅️ Volver a Capa 3](../README.md) | [🇬🇧 Read in English](../../../en/03-centralized-data-governance/03-data-quality-cleansing/README.md)

## 1. Propósito del Motor de Calidad

Actúa como compuerta obligatoria (*Quality Gate*) antes de consolidar cualquier registro en el [Repositorio MDM](../02-mdm-datos-maestros/README.md), aplicando dimensiones **DAMA-DMBOK**: Completitud, Exactitud, Validez, Unicidad, Consistencia y Oportunidad.

## 2. Gestión de Excepciones y Evidencia (`../poc-calidad-mdm`)

| Artefacto | Ubicación | Rol en Calidad de Datos |
| :--- | :--- | :--- |
| **Datasets de Entrada** | [`data/`](../poc-calidad-mdm/data/) | 3 fuentes simuladas (`core_clientes.csv`, `crm_clientes.csv`, `legado_clientes.csv`) |
| **Cuarentena de Rechazos** | [`cuarentena_rechazos.csv`](../poc-calidad-mdm/outputs/cuarentena_rechazos.csv) | Registros bloqueados con causal exacta de rechazo |
| **Zona Gris (Stewardship)** | [`zona_gris_stewardship.csv`](../poc-calidad-mdm/outputs/zona_gris_stewardship.csv) | Casos ambiguos para resolución manual de *Data Stewards* |
| **Scorecard de Calidad** | [`scorecard_calidad.md`](../poc-calidad-mdm/outputs/scorecard_calidad.md) | Resumen ejecutivo de indicadores de calidad |
