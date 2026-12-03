# Estimación QA · HU-004 Consultar el perfil

[Volver al Sprint Backlog](Sprint_Backlog_QA.md) · [Capacidad](Capacidad_QA.md)

> **Estimación del equipo**, no medición de horas reales. Se calcula con la misma fórmula para todas las HU a partir del tamaño del banco, para que las cifras se puedan comparar y revisar.

| Campo | Valor |
|---|---|
| HU | HU-004 Consultar el perfil |
| Responsable | Maicol Andrés Ospina (@MaicolIR33) |
| Issue | [#4](https://github.com/EmmanuelVilla12/System-devices-qa/issues/4) |
| Banco | Entregado el 03/12/2026 en la [PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15), sin fusionar (al estimar no existía) |

## Tamaño usado para estimar

| Elemento | Cantidad | Fuente |
|---|---:|---|
| Criterios de aceptación | 6 | Ficha de la HU |
| Escenarios | 12 | Supuesto: 2 por CA, porque no hay banco |
| Casos = scripts | 12 | Supuesto: 1 por escenario |
| Filas de datos | 12 | Supuesto: 1 por caso |
| Preguntas al PO | Sin registrar | No hay `1.1` |

## Tareas

| # | Tarea | Fórmula | Estimación (h) |
|---|---|---|---:|
| T1 | Análisis de la HU y preguntas al PO (`1.1`, `1.2`) | 0,5 h + 0,1 h × CA | 1 |
| T2 | Técnicas y escenarios (`1.3`, `1.4`) | 0,25 h + 0,05 h × escenario | 0,75 |
| T3 | Diseño de casos de prueba (`2.4`) | 0,1 h × caso | 1,25 |
| T4 | Diseño de scripts de prueba (`2.5`) | 0,05 h × script | 0,5 |
| T5 | Datos de prueba (`2.3` .md y .csv) | 0,25 h + 0,02 h × fila de datos | 0,5 |
| T6 | Plan, matriz, ambiente y archivos de 03 y 04 en «No ejecutado» (`2.1`, `2.2`, `2.6`, `03`, `04`) | fijo | 0,5 |
| T7 | Revisión entre pares: atender la revisión del Grupo 5 (`2.7`) | fijo | 0,5 |
| T8 | Corrección después de la revisión (rama `qa/hu-004-revision`) | 0,25 h + 0,02 h × caso | 0,5 |
| | **Total** | | **5,5** |

Cada tarea se redondea al cuarto de hora más cercano.

HU-004 se estimó igual que las demás para que el equipo conociera su tamaño antes de tener banco. No se marca como hecha y queda en el Product Backlog ([Alcance](../00_Organizacion/Alcance_de_pruebas.md)).

**Tamaño real del banco entregado (PR #15):** 6 CA · 10 escenarios · 10 casos · 10 scripts · 7 preguntas al PO. La estimación se deja como se planificó; con el tamaño real, la misma fórmula da 5,25 h.
