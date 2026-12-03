# ACC-PER-005 · Mantener la cuenta sin cambios tras consultar

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-005.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-005 |
| Nombre | Mantener la cuenta sin cambios tras consultar |
| Descripción | Verificar consulta de solo lectura conforme a la ficha de HU-004. |
| Número de orden de ejecución | 005 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-04 |
| Escenario | ESC-ACC-PER-005 · Consulta de solo lectura · Básico |
| Tipo de prueba y técnica | Funcional · comparación antes/después |
| RNF relacionado | — |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil05@dsqa.test preparada según D-005; sesión vigente; instantánea inicial. Instantánea inicial de los datos de cuenta registrada en el entorno de ensayo. |
| Datos de entrada | D-005: correo `persona.perfil05@dsqa.test`, nombre `Elena Mora`, contraseña de preparación `PiedraLuz&407`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | Los campos de la cuenta comparados antes y después de consultar coinciden exactamente; la consulta no modifica la cuenta. |
| Postcondición | Cuenta coincide con la instantánea inicial. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
