# SCR-ACC-PER-001 · Perfil propio con sesión vigente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-001 · Perfil propio con sesión vigente |
| Descripción | Pasos manuales para comprobar ACC-PER-001. |
| Caso asociado | ACC-PER-001 · CA-HU-004-01 |
| Preparación | Confirmar cuenta y estado D-001; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Restablecer la sesión vigente de D-001. | La sesión pertenece a persona.perfil01@dsqa.test. |
| 2 | Paso | Abrir la opción Perfil. | Se completa la consulta del perfil. |
| 3 | Verificación | Comparar la identidad presentada con la sesión actual y la cuenta control. | El perfil corresponde solo a la cuenta actual. |
| 4 | Verificación | Revisar que no se incluyan datos de la cuenta control. | No aparecen datos de otra identidad. |

**Estado final esperado:** El perfil identifica exclusivamente a Lina Marín / persona.perfil01@dsqa.test, asociada a la sesión vigente. No se muestran datos identificados con la cuenta control.
