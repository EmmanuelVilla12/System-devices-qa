# ACC-PER-006 · No mostrar perfil con sesión caducada

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-006.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-006 |
| Nombre | No mostrar perfil con sesión caducada |
| Descripción | Verificar sesión caducada conforme a la ficha de HU-004. |
| Número de orden de ejecución | 006 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-05 |
| Escenario | ESC-ACC-PER-006 · Sesión caducada · Excepción |
| Tipo de prueba y técnica | Funcional/seguridad · transición de sesión caducada |
| RNF relacionado | RNF-002 |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil06@dsqa.test preparada según D-006; sesión expirada antes de consultar. |
| Datos de entrada | D-006: correo `persona.perfil06@dsqa.test`, nombre `Iván Rojas`, contraseña de preparación `BosqueNorte!693`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | No se muestran datos protegidos del perfil; la sesión queda cerrada y se solicita un nuevo ingreso. |
| Postcondición | Sesión cerrada; nuevo ingreso requerido. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
