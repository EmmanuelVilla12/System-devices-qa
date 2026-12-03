# ACC-PER-001 · Perfil propio con sesión vigente

[Índice de casos](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-ACC-PER-001.md)

**Estado del artefacto:** borrador · **Estado de ejecución:** No ejecutado.

| Elemento | Contenido |
|---|---|
| Identificador | ACC-PER-001 |
| Nombre | Perfil propio con sesión vigente |
| Descripción | Verificar perfil propio conforme a la ficha de HU-004. |
| Número de orden de ejecución | 001 (propuesto; ver 3.1) |
| Requerimiento asociado | RF-004 · CA-HU-004-01 |
| Escenario | ESC-ACC-PER-001 · Perfil propio · Básico |
| Tipo de prueba y técnica | Funcional · caja negra · comparación de identidad |
| RNF relacionado | RNF-002 |
| Prioridad | Alta |
| Precondición | Cuenta persona.perfil01@dsqa.test preparada según D-001; sesión vigente de cuenta 01. Mantener disponible una segunda cuenta ficticia distinta como control de identidad. |
| Datos de entrada | D-001: correo `persona.perfil01@dsqa.test`, nombre `Lina Marín`, contraseña de preparación `ClaveFaro!731`, zona UTC-05:00; ver [datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado observable | El perfil identifica exclusivamente a Lina Marín / persona.perfil01@dsqa.test, asociada a la sesión vigente. No se muestran datos identificados con la cuenta control. |
| Postcondición | No se modifica la cuenta; registrar estado observado solo en una corrida futura. |
| Evidencia requerida | En corrida futura: evidencia redactada de pantalla/estado; para ACC-PER-004, observación de respuesta sin conservar ni exponer la contraseña. |
