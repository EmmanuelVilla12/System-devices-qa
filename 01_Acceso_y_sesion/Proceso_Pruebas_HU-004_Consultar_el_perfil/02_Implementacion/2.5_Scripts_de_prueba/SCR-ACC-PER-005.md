# SCR-ACC-PER-005 · Mantener la cuenta sin cambios tras consultar

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-005 · Mantener la cuenta sin cambios tras consultar |
| Descripción | Pasos manuales para comprobar ACC-PER-005. |
| Caso asociado | ACC-PER-005 · CA-HU-004-04 |
| Preparación | Confirmar cuenta y estado D-005; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Capturar una instantánea de los datos de cuenta de D-005 antes de consultar. | La instantánea inicial queda disponible. |
| 2 | Paso | Abrir Perfil. | Se presenta el perfil propio. |
| 3 | Paso | Capturar una nueva instantánea de los mismos datos. | La instantánea final queda disponible. |
| 4 | Verificación | Comparar los datos de cuenta iniciales y finales. | Los datos permanecen sin modificaciones. |

**Estado final esperado:** Los campos de la cuenta comparados antes y después de consultar coinciden exactamente; la consulta no modifica la cuenta.
