# Informe de calidad documental · EV05 · Grupo 1

[Volver a Gestión](README.md)

Control de los bancos al 03/12/2026. Es una revisión de documentos, no una ejecución.

| HU | CA | Casos | Scripts | Filas de datos | Rama de referencia |
|---|---:|---:|---:|---:|---|
| HU-001 | 7 | 21 | 21 | 37 | `main` |
| HU-002 | 6 | 13 | 13 | 22 | `main` |
| HU-003 | 4 | 8 | 8 | 9 | `main` |
| HU-004 | 6 | 10 | 10 | 10 | `qa/hu-004` (PR #15) |
| HU-005 | 4 | 8 | 8 | 8 | `main` |
| HU-006 | 4 | 5 | 5 | 5 | `main` |
| HU-009 | 4 | 7 | 7 | 9 | `main` |
| **Total** | **35** | **72** | **72** | **100** | |

## Comprobaciones

| Comprobación | Resultado |
|---|---|
| Archivos de la plantilla en cada banco | 7 de 7 completos |
| Un script por caso con el mismo consecutivo | 7 de 7 |
| Carpetas 03 y 04 en «No ejecutado» | Sí |
| Solo RNF de la ficha | Sí en las 6 HU de `main` |

## Hallazgos y seguimiento

| HU | Hallazgo | Responsable | Estado |
|---|---|---|---|
| HU-005 | El `.csv` une `D-008A` y `D-008B` en una celda | Jhon Fredy Cardona | Abierto |
| HU-006 | Falta la fila de CA-HU-006-03 en la matriz detallada y hay una fila sin escenario | Emanuel Castaño | Abierto |
| HU-006 | Filas D-002 a D-005 del `.csv` con más de 7 columnas | Emanuel Castaño | Abierto |
| HU-006 | Enlaces a `00_Flujo_metodológico.md` con tilde y rutas `../../` mal armadas | Emanuel Castaño | Abierto |
| HU-006 | Texto «Inicie sesión nuevamente» que la ficha no define | Emanuel Castaño | Abierto |
| HU-009 | `D-003B` y `D-005B` no aparecen en los datos de entrada de ACC-PNE-002 y 004 | Sneider Jiménez | Abierto |
| Todas | 10 CA sin riesgo propio en el mapa | Emmanuel Villa | Abierto |
