# Estimación QA · HU-006 Finalizar una sesión inválida

[Volver al Sprint Backlog](Sprint_Backlog_QA.md) · [Capacidad](Capacidad_QA.md)

> **Estimación del equipo**, no medición de horas reales. Se calcula con la misma fórmula para todas las HU a partir del tamaño del banco, para que las cifras se puedan comparar y revisar.

| Campo | Valor |
|---|---|
| HU | HU-006 Finalizar una sesión inválida |
| Responsable | Emanuel Castaño Espinosa (@emanuelcastanoespinoza-creator) |
| Issue | [#6](https://github.com/EmmanuelVilla12/System-devices-qa/issues/6) |
| Banco | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-006_Finalizar_una_sesion_invalida/) · PR #11 |

## Tamaño usado para estimar

| Elemento | Cantidad | Fuente |
|---|---:|---|
| Criterios de aceptación | 4 | `1.2_Criterios_de_aceptacion.md` |
| Escenarios | 5 | `1.4_Escenarios_de_prueba.md` |
| Casos de prueba | 5 | `2.4_Casos_de_prueba/` |
| Scripts de prueba | 5 | `2.5_Scripts_de_prueba/` |
| Filas de datos | 4 | `2.3_Datos_de_prueba.csv` |
| Preguntas al PO | 4 | `1.1_Analisis_de_la_HU.md` |

## Tareas

| # | Tarea | Fórmula | Estimación (h) |
|---|---|---|---:|
| T1 | Análisis de la HU y preguntas al PO (`1.1`, `1.2`) | 0,5 h + 0,1 h × CA | 1 |
| T2 | Técnicas y escenarios (`1.3`, `1.4`) | 0,25 h + 0,05 h × escenario | 0,5 |
| T3 | Diseño de casos de prueba (`2.4`) | 0,1 h × caso | 0,5 |
| T4 | Diseño de scripts de prueba (`2.5`) | 0,05 h × script | 0,25 |
| T5 | Datos de prueba (`2.3` .md y .csv) | 0,25 h + 0,02 h × fila de datos | 0,25 |
| T6 | Plan, matriz, ambiente y archivos de 03 y 04 en «No ejecutado» (`2.1`, `2.2`, `2.6`, `03`, `04`) | fijo | 0,5 |
| T7 | Revisión entre pares: atender la revisión del Grupo 5 (`2.7`) | fijo | 0,5 |
| T8 | Corrección después de la revisión (rama `qa/hu-006-revision`) | 0,25 h + 0,02 h × caso | 0,25 |
| | **Total** | | **3,75** |

Cada tarea se redondea al cuarto de hora más cercano.
