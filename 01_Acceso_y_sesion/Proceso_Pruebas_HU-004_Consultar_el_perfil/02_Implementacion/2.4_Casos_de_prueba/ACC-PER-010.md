# ACC-PER-010 · Consultar perfil en computador y teléfono

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-010.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-010 |
| Nombre | Consultar perfil en computador y teléfono |
| Descripción | Verificar legibilidad en dispositivos conforme a la ficha de HU-004. |
| Número de orden de ejecución | 010 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · RNF-004 · CA-HU-004-01 |
| Escenario | ESC-ACC-PER-010 · Legibilidad en dispositivos · Calidad |
| Tipo de prueba y técnica | Calidad · inspección visual multidispositivo |
| RNF relacionado | RNF-004 |
| Prioridad | Media |
| Precondición | Cuenta persona.perfil10@dsqa.test preparada según D-010; sesión vigente; viewport computador y teléfono. |
| Datos de entrada | D-010: correo `persona.perfil10@dsqa.test`, nombre `Pablo Neri`, contraseña de preparación `FuegoMenta&582`, zona UTC+03:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | Los datos visibles y el vencimiento siguen siendo legibles en computador y teléfono. El vencimiento conserva el mismo instante y se adapta a la zona UTC+03:00 en español. |
| Postcondición | No se modifica la cuenta; registrar estado observado solo en una corrida futura. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
