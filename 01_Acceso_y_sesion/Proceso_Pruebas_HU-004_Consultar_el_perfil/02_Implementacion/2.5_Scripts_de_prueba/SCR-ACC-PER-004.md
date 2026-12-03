# SCR-ACC-PER-004 · Omitir contraseña de vista y respuesta

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-004 · Omitir contraseña de vista y respuesta |
| Descripción | Pasos manuales para comprobar ACC-PER-004. |
| Caso asociado | ACC-PER-004 · CA-HU-004-03 |
| Preparación | Confirmar cuenta y estado D-004; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Restablecer sesión vigente para D-004. | La sesión está vigente. |
| 2 | Paso | Abrir Perfil. | Se presenta el perfil propio. |
| 3 | Verificación | Inspeccionar los datos visibles del perfil. | La contraseña de preparación no aparece. |
| 4 | Verificación | Inspeccionar, con autorización, los datos de respuesta de la consulta. | La respuesta no contiene la contraseña. |

**Estado final esperado:** La contraseña de preparación no aparece en el perfil mostrado ni en los datos de respuesta de la consulta. El perfil corresponde a persona.perfil04@dsqa.test.
