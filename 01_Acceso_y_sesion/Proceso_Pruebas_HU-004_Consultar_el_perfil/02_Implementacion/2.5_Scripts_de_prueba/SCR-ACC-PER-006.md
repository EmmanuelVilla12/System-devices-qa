# SCR-ACC-PER-006 · No mostrar perfil con sesión caducada

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-006 · No mostrar perfil con sesión caducada |
| Descripción | Pasos manuales para comprobar ACC-PER-006. |
| Caso asociado | ACC-PER-006 · CA-HU-004-05 |
| Preparación | Confirmar cuenta y estado D-006; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Preparar la sesión D-006 como caducada antes de consultar. | Estado inicial: sesión caducada. |
| 2 | Paso | Intentar abrir Perfil. | La consulta no expone el perfil. |
| 3 | Verificación | Revisar el estado de autenticación y el flujo visible. | Sesión cerrada y se solicita un nuevo ingreso. |
| 4 | Verificación | Comprobar que no se mostraron datos protegidos. | No hay datos de perfil expuestos. |

**Estado final esperado:** No se muestran datos protegidos del perfil; la sesión queda cerrada y se solicita un nuevo ingreso.
