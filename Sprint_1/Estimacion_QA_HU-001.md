# Estimación QA · HU-001 Registrar una cuenta

[Volver al Sprint Backlog](Sprint_Backlog_QA.md) · [Capacidad](Capacidad_QA.md)

> **Estimación del equipo**, no medición de horas reales. Se calcula con la misma fórmula para todas las HU a partir del tamaño del banco, para que las cifras se puedan comparar y revisar.

| Campo | Valor |
|---|---|
| HU | HU-001 Registrar una cuenta |
| Responsable | Emmanuel Villa Valencia (@EmmanuelVilla12) |
| Issue | [#1](https://github.com/EmmanuelVilla12/System-devices-qa/issues/1) |
| Banco | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/) · PR #8 |

## Tamaño usado para estimar

| Elemento | Cantidad | Fuente |
|---|---:|---|
| Criterios de aceptación | 7 | `1.2_Criterios_de_aceptacion.md` |
| Escenarios | 21 | `1.4_Escenarios_de_prueba.md` |
| Casos de prueba | 21 | `2.4_Casos_de_prueba/` |
| Scripts de prueba | 21 | `2.5_Scripts_de_prueba/` |
| Filas de datos | 37 | `2.3_Datos_de_prueba.csv` |
| Preguntas al PO | 7 | `1.1_Analisis_de_la_HU.md` |

## Tareas

| # | Tarea | Fórmula | Estimación (h) |
|---|---|---|---:|
| T1 | Análisis de la HU y preguntas al PO (`1.1`, `1.2`) | 0,5 h + 0,1 h × CA | 1,25 |
| T2 | Técnicas y escenarios (`1.3`, `1.4`) | 0,25 h + 0,05 h × escenario | 1,25 |
| T3 | Diseño de casos de prueba (`2.4`) | 0,1 h × caso | 2 |
| T4 | Diseño de scripts de prueba (`2.5`) | 0,05 h × script | 1 |
| T5 | Datos de prueba (`2.3` .md y .csv) | 0,25 h + 0,02 h × fila de datos | 1 |
| T6 | Plan, matriz, ambiente y archivos de 03 y 04 en «No ejecutado» (`2.1`, `2.2`, `2.6`, `03`, `04`) | fijo | 0,5 |
| T7 | Revisión entre pares: atender la revisión del Grupo 5 (`2.7`) | fijo | 0,5 |
| T8 | Corrección después de la revisión (rama `qa/hu-001-revision`) | 0,25 h + 0,02 h × caso | 0,75 |
| | **Total** | | **8,25** |

Cada tarea se redondea al cuarto de hora más cercano.
