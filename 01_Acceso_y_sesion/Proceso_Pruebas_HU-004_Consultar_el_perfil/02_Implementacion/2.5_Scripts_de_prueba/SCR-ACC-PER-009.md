# SCR-ACC-PER-009 · Recorrer perfil con teclado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/ACC-PER-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador.

| Elemento | Contenido |
|---|---|
| Nombre | SCR-ACC-PER-009 · Recorrer perfil con teclado |
| Descripción | Pasos manuales para comprobar ACC-PER-009. |
| Caso asociado | ACC-PER-009 · RNF-005 · CA-HU-004-01 |
| Preparación | Confirmar cuenta y estado D-009; revisar precondiciones del caso; usar ambiente de ensayo. No ejecutar hasta autorización de corrida. |

| N.º | Tipo Paso/Verificación | Paso | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Enfocar el navegador y usar teclado para recorrer los controles de navegación disponibles. | El foco puede moverse entre controles. |
| 2 | Paso | Activar Perfil con el control de teclado disponible. | Se abre Perfil. |
| 3 | Verificación | Recorrer los controles de la vista usando teclado. | Los controles disponibles se alcanzan y operan. |
| 4 | Verificación | Leer los datos y la caducidad presentados. | El contenido resulta legible; no se afirma comportamiento fuera de la ficha. |

**Estado final esperado:** Los controles disponibles para abrir y consultar el perfil se alcanzan y operan mediante teclado; el perfil queda legible y no se activa una función de edición.
