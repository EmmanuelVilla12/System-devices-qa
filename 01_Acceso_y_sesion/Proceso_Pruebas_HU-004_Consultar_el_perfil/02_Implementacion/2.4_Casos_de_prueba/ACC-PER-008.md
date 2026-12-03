# ACC-PER-008 · Informar fallo de consulta con sesión vigente

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-008.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-008 |
| Nombre | Informar fallo de consulta con sesión vigente |
| Descripción | Verificar fallo de consulta conforme a la ficha de HU-004. |
| Número de orden de ejecución | 008 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-06 |
| Escenario | ESC-ACC-PER-008 · Fallo de consulta · Excepción |
| Tipo de prueba y técnica | Funcional/seguridad · fallo controlado de consulta |
| RNF relacionado | RNF-001, RNF-002 |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil08@dsqa.test preparada según D-008; sesión vigente; consulta de perfil no disponible. El mecanismo controlado afecta solo a la consulta del perfil. |
| Datos de entrada | D-008: correo `persona.perfil08@dsqa.test`, nombre `Diego Vega`, contraseña de preparación `CieloGris$936`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | Se comunica que ocurrió un error sin mostrar perfil de otra cuenta ni contraseña; la sesión continúa vigente. El literal y el canal exactos están pendientes de PA-04. |
| Postcondición | Sesión vigente; sin perfil de sustitución. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
