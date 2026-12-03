# ACC-PER-009 · Recorrer perfil con teclado

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-009.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-009 |
| Nombre | Recorrer perfil con teclado |
| Descripción | Verificar acceso por teclado conforme a la ficha de HU-004. |
| Número de orden de ejecución | 009 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · RNF-005 · CA-HU-004-01 |
| Escenario | ESC-ACC-PER-009 · Acceso por teclado · Calidad |
| Tipo de prueba y técnica | Calidad · recorrido de teclado |
| RNF relacionado | RNF-005 |
| Prioridad | Media |
| Precondición | Cuenta persona.perfil09@dsqa.test preparada según D-009; sesión vigente; teclado disponible. |
| Datos de entrada | D-009: correo `persona.perfil09@dsqa.test`, nombre `Julia Sol`, contraseña de preparación `TrébolLima%245`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | Los controles disponibles para abrir y consultar el perfil se alcanzan y operan mediante teclado; el perfil queda legible y no se activa una función de edición. |
| Postcondición | No se modifica la cuenta; registrar estado observado solo en una corrida futura. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
