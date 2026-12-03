# ACC-PER-007 · No mostrar perfil con sesión rechazada inválida

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-007.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-007 |
| Nombre | No mostrar perfil con sesión rechazada inválida |
| Descripción | Verificar sesión rechazada como inválida conforme a la ficha de HU-004. |
| Número de orden de ejecución | 007 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-05 |
| Escenario | ESC-ACC-PER-007 · Sesión rechazada como inválida · Excepción |
| Tipo de prueba y técnica | Funcional/seguridad · transición de sesión inválida |
| RNF relacionado | RNF-002 |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil07@dsqa.test preparada según D-007; credencial de sesión marcada inválida. |
| Datos de entrada | D-007: correo `persona.perfil07@dsqa.test`, nombre `Mara León`, contraseña de preparación `RíoClaro#158`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | No se muestran datos protegidos del perfil; la sesión queda cerrada y se solicita un nuevo ingreso. La preparación es rechazo inválido, distinto de caducidad. |
| Postcondición | Sesión cerrada; nuevo ingreso requerido. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
