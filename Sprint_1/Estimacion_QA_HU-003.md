# Estimación QA · HU-003 Conservar la sesión al recargar

[Volver al Sprint Backlog](Sprint_Backlog_QA.md) · [Capacidad](Capacidad_QA.md)

> **Estimación del equipo**, no medición de horas reales. Se calcula con la misma fórmula para todas las HU a partir del tamaño del banco, para que las cifras se puedan comparar y revisar.

| Campo | Valor |
|---|---|
| HU | HU-003 Conservar la sesión al recargar |
| Responsable | Emmanuel Villa Valencia (@EmmanuelVilla12) |
| Issue | [#3](https://github.com/EmmanuelVilla12/System-devices-qa/issues/3) |
| Banco | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-003_Conservar_la_sesion_al_recargar/) · PR #10 |

## Tamaño usado para estimar

| Elemento | Cantidad | Fuente |
|---|---:|---|
| Criterios de aceptación | 4 | `1.2_Criterios_de_aceptacion.md` |
| Escenarios | 8 | `1.4_Escenarios_de_prueba.md` |
| Casos de prueba | 8 | `2.4_Casos_de_prueba/` |
| Scripts de prueba | 8 | `2.5_Scripts_de_prueba/` |
| Filas de datos | 9 | `2.3_Datos_de_prueba.csv` |
| Preguntas al PO | 4 | `1.1_Analisis_de_la_HU.md` |

## Tareas

| # | Tarea | Fórmula | Estimación (h) |
|---|---|---|---:|
| T1 | Análisis de la HU y preguntas al PO (`1.1`, `1.2`) | 0,5 h + 0,1 h × CA | 1 |
| T2 | Técnicas y escenarios (`1.3`, `1.4`) | 0,25 h + 0,05 h × escenario | 0,75 |
| T3 | Diseño de casos de prueba (`2.4`) | 0,1 h × caso | 0,75 |
| T4 | Diseño de scripts de prueba (`2.5`) | 0,05 h × script | 0,5 |
| T5 | Datos de prueba (`2.3` .md y .csv) | 0,25 h + 0,02 h × fila de datos | 0,5 |
| T6 | Plan, matriz, ambiente y archivos de 03 y 04 en «No ejecutado» (`2.1`, `2.2`, `2.6`, `03`, `04`) | fijo | 0,5 |
| T7 | Revisión entre pares: atender la revisión del Grupo 5 (`2.7`) | fijo | 0,5 |
| T8 | Corrección después de la revisión (rama `qa/hu-003-revision`) | 0,25 h + 0,02 h × caso | 0,5 |
| | **Total** | | **5** |

Cada tarea se redondea al cuarto de hora más cercano.
