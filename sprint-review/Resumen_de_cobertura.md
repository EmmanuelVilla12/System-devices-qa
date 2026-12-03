# Resumen de cobertura · EV05 · Grupo 1

[Volver a Sprint Review](README.md) · [Matriz general](Matriz_general_de_trazabilidad.md)

Corte: 03/12/2026. Cobertura de **diseño**, medida por criterio de aceptación. Ningún caso se ha ejecutado.

| HU | Responsable | CA | CA con caso | Casos / scripts | Filas de datos (.csv) | Matriz | Revisión del Grupo 5 |
|---|---|---:|---:|---:|---:|---|---|
| HU-001 Registrar una cuenta | Emmanuel Villa Valencia | 7 | 7 | 21/21 | 37 | [2.2](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.2_Matriz_de_trazabilidad.md) | *Approve* 03/12/2026, sin observaciones |
| HU-002 Iniciar sesión | Emmanuel Villa Valencia | 6 | 6 | 13/13 | 22 | [2.2](../01_Acceso_y_sesion/Proceso_Pruebas_HU-002_Iniciar_sesion/02_Implementacion/2.2_Matriz_de_trazabilidad.md) | *Approve* 03/12/2026, sin observaciones |
| HU-003 Conservar la sesión al recargar | Emmanuel Villa Valencia | 4 | 4 | 8/8 | 9 | [2.2](../01_Acceso_y_sesion/Proceso_Pruebas_HU-003_Conservar_la_sesion_al_recargar/02_Implementacion/2.2_Matriz_de_trazabilidad.md) | *Approve* 03/12/2026, sin observaciones |
| HU-005 Cerrar la sesión | Jhon Fredy Cardona | 4 | 4 | 8/8 | 8 | [2.2](../01_Acceso_y_sesion/Proceso_Pruebas_HU-005_Cerrar_la_sesion/02_Implementacion/2.2_Matriz_de_trazabilidad.md) | Sin revisión del Grupo 5 en la PR |
| HU-006 Finalizar una sesión inválida | Emanuel Castaño Espinosa | 4 | 4 (1 parcial) | 5/5 | 5 | [2.2](../01_Acceso_y_sesion/Proceso_Pruebas_HU-006_Finalizar_una_sesion_invalida/02_Implementacion/2.2_Matriz_de_trazabilidad.md) | *Approve* 03/12/2026, sin observaciones |
| HU-009 Informar una página inexistente | Sneider Jiménez | 4 | 4 | 7/7 | 9 | [2.2](../01_Acceso_y_sesion/Proceso_Pruebas_HU-009_Informar_una_pagina_inexistente/02_Implementacion/2.2_Matriz_de_trazabilidad.md) | Sin revisión del Grupo 5 en la PR |
| **Total** | | **29** | **29** | **62/62** | **90** | | 4 aprobadas · 2 sin revisión |

## Lectura

- Las 6 HU del Sprint están en `main`: 29 CA, 62 casos y 62 scripts. HU-004 (6 CA) no se diseña en este Sprint: queda en el Product Backlog.
- CA-HU-006-03 tiene caso (ACC-INV-003), pero le falta su fila en la matriz detallada de HU-006: se cuenta como parcial.
- CA sin riesgo propio en el [Mapa de riesgos](../00_Organizacion/Mapa_de_riesgos.md): 8 (CA-HU-001-04, CA-HU-001-06, CA-HU-002-02, CA-HU-002-04, CA-HU-003-01, CA-HU-005-01, CA-HU-005-04, CA-HU-009-04). Conviene revisar si necesitan uno.
- Casos que solo cubren un RNF (no aparecen en la fila de un CA): HU-005: ACC-CIE-007, ACC-CIE-008; HU-006: ACC-INV-005; HU-009: ACC-PNE-006, ACC-PNE-007.
- Las cifras de esta tabla salen de las matrices `2.2` y de los `.csv` de cada banco; al cambiar un banco, se recalculan.
