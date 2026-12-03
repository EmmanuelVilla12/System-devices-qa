# SCR-ACC-PER-008 · Informar fallo de consulta con sesión vigente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-008 · Informar fallo de consulta con sesión vigente |
| Descripción | Pasos manuales para comprobar ACC-PER-008. |
| Caso asociado | ACC-PER-008 · CA-HU-004-06 |
| Preparación | Confirmar cuenta y estado D-008; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Restablecer la sesión vigente de D-008. | La sesión está vigente. |
| 2 | Paso | Activar el fallo controlado solo para la consulta de perfil. | La consulta no puede obtener el perfil. |
| 3 | Paso | Intentar abrir Perfil. | Se comunica una condición de error. |
| 4 | Verificación | Revisar la cuenta o identidad que se muestra y la respuesta disponible. | No aparece perfil ajeno ni contraseña. |
| 5 | Verificación | Confirmar que la sesión sigue vigente. | La sesión no se cerró por el fallo de consulta. |

**Estado final esperado:** Se comunica que ocurrió un error sin mostrar perfil de otra cuenta ni contraseña; la sesión continúa vigente. El literal y el canal exactos están pendientes de PA-04.
