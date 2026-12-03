# ACC-PER-003 · Caducidad convertida a hora local UTC+03:00

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-003.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-003 |
| Nombre | Caducidad convertida a hora local UTC+03:00 |
| Descripción | Verificar caducidad al este de utc conforme a la ficha de HU-004. |
| Número de orden de ejecución | 003 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-02 |
| Escenario | ESC-ACC-PER-003 · Caducidad al este de UTC · Calidad |
| Tipo de prueba y técnica | Calidad · conversión temporal con instante fijo |
| RNF relacionado | RNF-007 |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil03@dsqa.test preparada según D-003; vencimiento 2026-12-10T15:30:00Z. Reloj e instante de vencimiento registrados conforme a D-003. |
| Datos de entrada | D-003: correo `persona.perfil03@dsqa.test`, nombre `Sara Pardo`, contraseña de preparación `LagoCobre$519`, zona UTC+03:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | El mismo vencimiento corresponde a 2026-12-10T15:30:00Z, convertido a hora local UTC+03:00 (18:30 del 10/12/2026) y presentado en español; no se etiqueta ni presenta 15:30 UTC como hora local. |
| Postcondición | No se modifica la cuenta; registrar estado observado solo en una corrida futura. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
