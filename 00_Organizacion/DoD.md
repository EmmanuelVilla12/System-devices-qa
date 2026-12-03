# Definition of Done (DoD) · Diseño de pruebas

[Volver al README](../README.md)

El diseño de pruebas de una HU está **Hecho** solo cuando cumple los cinco puntos. Una tarea que no los cumple no pasa a «Hecho» en el tablero, aunque su PR ya esté fusionada.

| # | Punto | Cómo se comprueba |
|---|---|---|
| 1 | Cobertura trazable | Cada CA tiene al menos un escenario, cada escenario al menos un caso, y la matriz `2.2` relaciona HU, CA, RNF de la ficha, escenario, caso, script y datos sin filas sueltas. |
| 2 | Scripts reproducibles | Cada caso tiene un script con el mismo consecutivo; los datos son concretos y ficticios (`dsqa.test`) y el `.csv` de datos tiene el mismo número de columnas en todas sus filas. |
| 3 | Revisión ajena resuelta | Una persona ajena al autor (Grupo 5) revisó el banco, sus observaciones quedaron registradas en `2.7_Revision_por_pares.md` y corregidas o respondidas, y el revisor confirmó. |
| 4 | Archivos integrados en `main` | La rama de la HU se fusionó en `main` mediante PR. |
| 5 | Enlaces accesibles | Los enlaces relativos del banco llevan a archivos existentes. |

## Estado por HU · 03/12/2026

| HU | 1. Cobertura trazable | 2. Scripts reproducibles | 3. Revisión ajena resuelta | 4. En `main` | 5. Enlaces | Estado DoD |
|---|---|---|---|---|---|---|
| HU-001 | Cumple (7 CA · 21 escenarios · 21 casos) | Cumple (21 scripts) | Cumple: *Approve* de @andresfelipealvarezrr-ship-it (03/12/2026), sin observaciones; registrado en `2.7` | Cumple (PR #8) | Cumple | **Hecho** |
| HU-002 | Cumple (6 CA · 13 · 13) | Cumple (13 scripts) | Cumple: *Approve* de @andresfelipealvarezrr-ship-it (03/12/2026), sin observaciones; registrado en `2.7` | Cumple (PR #9) | Cumple | **Hecho** |
| HU-003 | Cumple (4 CA · 8 · 8) | Cumple (8 scripts) | Cumple: *Approve* de @miguel-montalvo1991 (03/12/2026), sin observaciones; registrado en `2.7` | Cumple (PR #10) | Cumple | **Hecho** |
| HU-004 | Por verificar al fusionar (6 CA · 10 escenarios · 10 casos en la PR #15) | Por verificar (10 scripts) | Pendiente: comentario de @andresfelipealvarezrr-ship-it sin *Approve* | No (PR #15 abierta) | Por verificar | No hecho |
| HU-005 | Cumple (4 CA · 8 · 8) | Pendiente: el `.csv` de datos une `D-008A` y `D-008B` en una celda | Pendiente: la PR #13 no tiene revisión del Grupo 5 | Cumple (PR #13) | Cumple | No hecho |
| HU-006 | Pendiente: la matriz detallada no tiene fila para CA-HU-006-03 y tiene una fila sin escenario (`D-001A`, `SCR-ACC-INV-001A`) | Pendiente: filas D-002 a D-005 del `.csv` con más de 7 columnas | Aprobada por @sebas-gonzalez21 (03/12/2026), sin observaciones; falta registrarla en `2.7` | Cumple (PR #11) | Pendiente: enlaces a `00_Flujo_metodológico.md` con tilde y rutas `../../` mal armadas | No hecho |
| HU-009 | Cumple con observación: `D-003B` y `D-005B` no aparecen en los datos de entrada de ACC-PNE-002 y 004 | Cumple (7 scripts) | Pendiente: la PR #12 no tiene revisión del Grupo 5 | Cumple (PR #12) | Cumple | No hecho |

Las observaciones de HU-005, HU-006 y HU-009 se encontraron en la revisión interna del 02/12/2026; no son observaciones del Grupo 5 y por eso no van en `2.7`. La aprobación del Grupo 5 a HU-006 no las resuelve: siguen pendientes y su corrección queda a cargo del responsable de cada HU.

**Resumen al 03/12/2026:** 3 de 7 HU en «Hecho» (HU-001, 002 y 003).

En los enlaces no se cuentan los de `_Plantilla_Caso.md` y `_Plantilla_Script.md`, que usan `NNN` como marcador a propósito.
