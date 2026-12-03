# ACC-PER-004 · Omitir contraseña de vista y respuesta

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-004.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-004 |
| Nombre | Omitir contraseña de vista y respuesta |
| Descripción | Verificar protección de contraseña conforme a la ficha de HU-004. |
| Número de orden de ejecución | 004 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-03 |
| Escenario | ESC-ACC-PER-004 · Protección de contraseña · Calidad |
| Tipo de prueba y técnica | Calidad/seguridad · inspección de salida visible y respuesta |
| RNF relacionado | RNF-001 |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil04@dsqa.test preparada según D-004; sesión vigente de cuenta 04. Herramienta de inspección autorizada habilitada; conservar la contraseña solo en preparación. |
| Datos de entrada | D-004: correo `persona.perfil04@dsqa.test`, nombre `Nicolás Gil`, contraseña de preparación `VientoAzul%862`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | La contraseña de preparación no aparece en el perfil mostrado ni en los datos de respuesta de la consulta. El perfil corresponde a persona.perfil04@dsqa.test. |
| Postcondición | No se modifica la cuenta; registrar estado observado solo en una corrida futura. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
