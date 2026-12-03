# SCR-ACC-PER-002 · Caducidad convertida a hora local UTC−05:00

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-002 · Caducidad convertida a hora local UTC−05:00 |
| Descripción | Pasos manuales para comprobar ACC-PER-002. |
| Caso asociado | ACC-PER-002 · CA-HU-004-02 |
| Preparación | Confirmar cuenta y estado D-002; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Configurar la zona local de cliente en UTC−05:00. | El entorno informa UTC−05:00. |
| 2 | Paso | Preparar en D-002 el vencimiento 2026-12-10T15:30:00Z. | El instante registrado coincide con D-002. |
| 3 | Paso | Abrir Perfil. | Se presenta el perfil. |
| 4 | Verificación | Comparar la fecha/hora mostrada con el equivalente local 10:30 del 10/12/2026. | Mismo instante en español y hora local UTC−05:00; no se presenta 15:30 UTC como local. |

**Estado final esperado:** El vencimiento corresponde al instante 2026-12-10T15:30:00Z, convertido a hora local UTC−05:00 (10:30 del 10/12/2026) y presentado en español; no se etiqueta ni presenta 15:30 UTC como hora local.
