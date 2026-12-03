# SCR-ACC-PER-010 · Consultar perfil en computador y teléfono

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-010 · Consultar perfil en computador y teléfono |
| Descripción | Pasos manuales para comprobar ACC-PER-010. |
| Caso asociado | ACC-PER-010 · RNF-004 · CA-HU-004-01 |
| Preparación | Confirmar cuenta y estado D-010; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Configurar el cliente de computador en UTC+03:00 y abrir Perfil para D-010. | Perfil consultado en computador. |
| 2 | Verificación | Revisar legibilidad de los datos y vencimiento en computador. | El contenido es legible. |
| 3 | Paso | Cambiar al teléfono de ensayo y abrir Perfil con D-010. | Perfil consultado en teléfono. |
| 4 | Verificación | Revisar legibilidad y conversión local del vencimiento. | Contenido legible; mismo instante expresado en español y UTC+03:00. |

**Estado final esperado:** Los datos visibles y el vencimiento siguen siendo legibles en computador y teléfono. El vencimiento conserva el mismo instante y se adapta a la zona UTC+03:00 en español.
