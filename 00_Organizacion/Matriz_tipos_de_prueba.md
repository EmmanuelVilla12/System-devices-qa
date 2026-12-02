# Matriz de tipos de prueba · Módulo ACC

[Volver al README](../README.md)

Qué tipos de prueba aplican a cada HU según su ficha y su `1.3_Tipos_y_tecnicas_de_prueba.md`. Solo se marcan los RNF que lista la ficha de cada HU. Todos los casos son de **caja negra**: se derivan de la ficha y de sus criterios, sin ver el código.

## Pantallas, servicios y consultas por HU

| HU | Pantalla o servicio que se prueba | Acceso según la ficha | Actor |
|---|---|---|---|
| HU-001 | Pantalla Registro y servicio de registro de cuentas | Pública: la precondición exige no tener sesión | Visitante o persona sin sesión |
| HU-002 | Pantalla Iniciar sesión y servicio de ingreso | Pública; después del ingreso lleva al inicio o a la pantalla protegida solicitada | Visitante o persona sin sesión |
| HU-003 | Recarga de una pantalla permitida y comprobación de vigencia de la sesión | Restringida: exige sesión vigente | Persona autenticada |
| HU-004 | Consulta Perfil (datos de la cuenta y caducidad de la sesión) | Restringida y de solo lectura | Persona autenticada |
| HU-005 | Acción Cerrar sesión y solicitud posterior de pantallas protegidas | Restringida: exige sesión iniciada | Persona autenticada |
| HU-006 | Consultas u operaciones protegidas que reciben rechazo de sesión o de rol | Restringida | Persona con sesión caducada, inválida o con rol insuficiente |
| HU-009 | Respuesta a una dirección inexistente frente a una pantalla existente protegida | Pública para la dirección inexistente (visitante o autenticado); restringida para la pantalla existente (reglas de HU-008) | Visitante o persona autenticada |

## Tipos de prueba por HU

| HU | Funcional (caja negra) | Técnicas de diseño (de su `1.3`) | Seguridad RNF-001 (contraseña) | Seguridad RNF-002 (sesión y rol) | Accesibilidad RNF-004 | Adaptación RNF-005 | Límites RNF-006 | Formato RNF-007 |
|---|---|---|---|---|---|---|---|---|
| HU-001 | Sí | Partición de equivalencia · valores límite · transición de estados · inspección de respuesta y almacenamiento | Sí | — | Sí | Sí | Sí (3 por minuto) | — |
| HU-002 | Sí | Partición de equivalencia · transición de estados · comparación de salidas · valores límite · inspección de respuestas y registros | Sí | Sí | Sí | Sí | Sí (5 por minuto) | — |
| HU-003 | Sí | Transición de estados · comparación antes y después · partición de equivalencia (caducada / inválida) | — | Sí | Sí | Sí | — | — |
| HU-004 | Sí (sin diseñar) | Por definir al diseñar el banco | Sí | Sí | Sí | Sí | — | Sí |
| HU-005 | Sí | Transición de estados · partición de equivalencia · recorrido de autorización | — | Sí | Sí | Sí | — | — |
| HU-006 | Sí | Partición de equivalencia · inspección de respuesta y conservación de datos | — | Sí | Sí | Sí | — | — |
| HU-009 | Sí | Partición de equivalencia · tabla de decisión · pruebas de interfaz | — | — | Sí | Sí | — | — |

«—» indica que la ficha de la HU no lista ese RNF; no se diseña.

## Niveles de prueba

| Nivel | Aplicación |
|---|---|
| Unitario | No se aplica: corresponde al equipo de desarrollo (caja blanca). |
| Integración | Sí, donde una HU usa otra: HU-001 → HU-002 (la cuenta creada inicia sesión); HU-002, 003 y 005 usan Perfil (HU-004) y Cerrar sesión (HU-005); HU-003 observa el cierre de HU-006. |
| Sistema | Sí: todos los casos recorren la aplicación como la persona usuaria. |
| Aceptación | Sí: cada caso se traza a un criterio de aceptación de la ficha. |

## Fuera de esta evidencia

| Tipo | Motivo |
|---|---|
| Rendimiento y carga | Ninguna ficha del módulo los pide. Los límites de RNF-006 se prueban como regla funcional (la solicitud 4.ª o 6.ª se rechaza), no como carga. |
| Caja blanca y pruebas unitarias | Corresponden al equipo de desarrollo; el equipo QA no ve el código. |
| Pruebas automatizadas | Los scripts son guiones manuales paso a paso; no se escribe código de automatización. |
| Ejecución real | Es del Tema 6: `03_Ejecucion` y `04_Evaluacion` quedan en «No ejecutado». |
| RNF que la ficha no lista | P. ej. RNF-003 o RNF-008 no se aplican a ninguna HU del módulo. |
| HU de otros grupos | HU-008 (Acceso denegado) y HU-028 (comunicación de errores) se citan como dependencia; no se diseñan sus casos. |
