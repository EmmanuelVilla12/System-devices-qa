# SCR-ACC-PER-007 · No mostrar perfil con sesión rechazada inválida

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-007 · No mostrar perfil con sesión rechazada inválida |
| Descripción | Pasos manuales para comprobar ACC-PER-007. |
| Caso asociado | ACC-PER-007 · CA-HU-004-05 |
| Preparación | Confirmar cuenta y estado D-007; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Preparar D-007 con sesión rechazada como inválida, aún no caducada. | Estado inicial: rechazo inválido. |
| 2 | Paso | Intentar abrir Perfil. | La consulta no expone el perfil. |
| 3 | Verificación | Revisar el estado de autenticación y el flujo visible. | Sesión cerrada y se solicita un nuevo ingreso. |
| 4 | Verificación | Comprobar que no se mostraron datos protegidos. | No hay datos de perfil expuestos. |

**Estado final esperado:** No se muestran datos protegidos del perfil; la sesión queda cerrada y se solicita un nuevo ingreso. La preparación es rechazo inválido, distinto de caducidad.
