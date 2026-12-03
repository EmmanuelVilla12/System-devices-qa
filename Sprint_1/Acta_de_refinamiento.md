# Acta de refinamiento · Sprint 1

[Volver al README](../README.md) · [Sprint Backlog](Sprint_Backlog_QA.md)

| Campo | Valor |
|---|---|
| Proyecto | Device Systems · módulo `ACC` Acceso y sesión |
| Equipo | Grupo 1 · ficha 3229209 |
| Fecha de la sesión con el PO | Por confirmar (registro preparado el 02/12/2026) |
| Product Owner | Carlos Enrique Navia Torres |
| Asistentes | Por confirmar |
| HU refinadas | HU-001, 002, 003, 005, 006 y 009; HU-004 desde su `1.1` de la PR #15 (ver la nota final) |

## Objetivo de diseño acordado

Diseñar el banco de pruebas de cada HU sin inventar requisitos: lo que la ficha no define se registra aquí como pregunta al PO. Mientras el PO no responda, los casos usan la **interpretación provisional**, que **no es un requisito**; si la respuesta difiere, se ajustan los casos afectados.

## Identificación de las preguntas

Cada banco numera sus preguntas desde `PA-01` en su `1.1_Analisis_de_la_HU.md`. Para que no se repitan entre HU, en esta acta se nombran `PA-HU0NN-NN`: por ejemplo, `PA-01` de HU-003 es `PA-HU003-01`.

## Preguntas abiertas

### HU-001 Registrar una cuenta

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU001-01 | CA-HU-001-07 (y todo caso que envía el formulario) | ¿Las solicitudes rechazadas por datos inválidos cuentan dentro del límite de 3 por minuto? ¿El conteo es por navegador, por dirección de red o global? | Cuentan todas y el conteo es por origen; se esperan 65 s sin envíos antes de cada caso. | Pendiente |
| PA-HU001-02 | CA-HU-001-04, CA-HU-001-05 | «Sin el nombre de la persona»: ¿se compara el nombre completo o cada palabra? ¿Distingue mayúsculas y tildes? | Se prueba solo una palabra del nombre escrita igual. | Pendiente |
| PA-HU001-03 | CA-HU-001-02 | ¿La comparación de correo repetido distingue mayúsculas y minúsculas? | Solo se prueba la coincidencia exacta. | Pendiente |
| PA-HU001-04 | CA-HU-001-03 | ¿Qué formatos de correo acepta el sistema (subdominios, signo +, dominios sin punto)? | Solo formatos claramente válidos y claramente inválidos. | Pendiente |
| PA-HU001-05 | CA-HU-001-01, 02, 03, 05, 07 | ¿Con qué medio se comprueba que una cuenta se creó o no se creó? | Consulta de solo lectura a la base de ensayo; sin ella, esos pasos quedan Bloqueado. | Pendiente |
| PA-HU001-06 | CA-HU-001-01, CA-HU-001-03 | ¿El nombre se recorta antes de contar su longitud? ¿Se cuenta en caracteres? | Se cuenta en caracteres; los datos no tienen espacios extremos. | Pendiente |
| PA-HU001-07 | — (fuera de alcance) | ¿Qué ocurre si una persona con sesión iniciada abre Registro? | Fuera de alcance; la precondición exige no tener sesión. | Pendiente |

### HU-002 Iniciar sesión

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU002-01 | CA-HU-002-05 (y todo caso que envía) | ¿Las solicitudes rechazadas por credenciales cuentan dentro del límite de 5 por minuto? ¿El conteo es por cuenta, por navegador o global? | Cuentan todas y el conteo es por origen; 65 s entre casos y ACC-ING-007 aislado. | Pendiente |
| PA-HU002-02 | CA-HU-002-01 | ¿Qué pantalla se considera «inicio» después del ingreso? | La que la aplicación presente por defecto; se anota en la primera corrida. | Pendiente |
| PA-HU002-03 | CA-HU-002-04 | ¿Cómo se prepara una cuenta inactiva en ensayo? | El administrador del ambiente la carga como inactiva. | Pendiente |
| PA-HU002-04 | CA-HU-002-01 · RNF-002 | ¿Qué pantalla o función existente está restringida a un rol distinto de usuario? | Sin respuesta, ACC-ING-010 queda Bloqueado. | Pendiente |
| PA-HU002-05 | CA-HU-002-06 | ¿El equipo de pruebas tendrá lectura de la base y de los registros del servicio en ensayo? | Sí, solo lectura; si no, ACC-ING-009 queda Bloqueado. | Pendiente |
| PA-HU002-06 | — (no se prueba) | ¿La comparación del correo al ingresar distingue mayúsculas y minúsculas? | Se usa el correo exactamente como se registró. | Pendiente |

### HU-003 Conservar la sesión al recargar

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU003-01 | CA-HU-003-04 | ¿Cuánto dura una sesión y cómo se lleva a la caducidad en ensayo sin esperar su duración completa? | Se espera la caducidad que muestra Perfil; si es muy larga, se configura una vigencia corta solo en ensayo. | Pendiente |
| PA-HU003-02 | CA-HU-003-04 | ¿Qué mecanismo se usa en ensayo para que el servicio rechace una sesión como inválida? | Alterar la credencial de sesión guardada en el navegador, o el mecanismo que indique desarrollo. | Pendiente |
| PA-HU003-03 | — (no se prueba) | ¿La recarga de una pantalla pública con sesión caducada también cierra la sesión? | No se prueba: el CA habla solo de pantallas que exigen identificación. | Pendiente |
| PA-HU003-04 | CA-HU-003-02 | ¿Qué función existente está restringida a un rol distinto de usuario? | Sin respuesta, ACC-REC-003 queda Bloqueado. | Pendiente |

### HU-004 Consultar el perfil

Preguntas tomadas del `1.1_Analisis_de_la_HU.md` de la [PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15), aún sin fusionar. La columna de CA indica los casos afectados, como los lista ese análisis.

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU004-01 | ACC-PER-001, 004, 005, 008–010 | ¿Qué campos forman exactamente los «datos de la cuenta» del perfil? | Comprobar los campos efectivamente definidos para cuenta, sin exigir campos no enumerados. | Pendiente |
| PA-HU004-02 | ACC-PER-002, 003, 010 | ¿Cómo se determina la zona horaria local de la persona y qué control permite fijarla en ensayo? | Configurar UTC−05:00 y UTC+03:00 en el cliente y comparar el instante, no una etiqueta regional. | Pendiente |
| PA-HU004-03 | ACC-PER-002, 003, 010 | ¿Qué formato exacto debe usar la fecha y hora en español? | Verificar presentación en español y conversión del instante, sin exigir un patrón concreto. | Pendiente |
| PA-HU004-04 | ACC-PER-008 | ¿Qué texto o forma observable constituye «se comunica el error» ante un fallo de consulta? | Verificar que se informa un error visible, sin fijar texto, código ni pantalla. | Pendiente |
| PA-HU004-05 | ACC-PER-004, 008 | ¿Qué mecanismo de ensayo se autoriza para provocar un fallo de consulta y observar la respuesta? | Usar instrumentación de ensayo aprobada que falle solo la consulta; no asumir dirección ni código. | Pendiente |
| PA-HU004-06 | ACC-PER-009, 010 | ¿Qué referencias de legibilidad y accesibilidad concretan RNF-004 y RNF-005? | Lectura a simple vista en computador y teléfono, y uso con teclado, sin métricas no escritas. | Pendiente |
| PA-HU004-07 | Todos los identificadores | La issue #4 indica `ACC-FUN-004`, mientras la ficha y la convención del equipo usan `PER` (`ACC-PER-NNN`). ¿Se conserva `PER`? | Se mantiene `ACC-PER-NNN` hasta la confirmación. | Pendiente |

### HU-005 Cerrar la sesión

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU005-01 | CA-HU-005-01 a 04 | ¿Cuál es la dirección concreta de Perfil y de otra pantalla protegida de referencia? | Usar Perfil cuando el equipo proporcione su dirección; no inventar URL. | Pendiente |
| PA-HU005-02 | CA-HU-005-01 a 04 | ¿Qué señal observable confirma la sesión finalizada y la solicitud de nuevo ingreso? | Solicitud de ingreso y ausencia de contenido protegido, sin exigir un texto o pantalla concretos. | Pendiente |
| PA-HU005-03 | CA-HU-005-04 | ¿Qué permisos se comparan para verificar que el acceso lo determina la nueva sesión? | La misma pantalla y permisos preparados antes, sin presuponer roles. | Pendiente |
| PA-HU005-04 | CA-HU-005-03 | ¿«Volver a una dirección anterior» incluye la caché además de Atrás e historial? | Se cubren Atrás e historial o pegar la dirección; la caché no se añade sin acuerdo. | Pendiente |
| PA-HU005-05 | Todos | ¿Cómo se preparan cuentas activas, sesiones y credenciales de ensayo distintas? | El administrador prepara cuentas ficticias; no se prueba el registro. | Pendiente |
| PA-HU005-06 | RNF-004 | ¿Qué recorrido de teclado se espera? | Tab para el foco y Enter o Espacio cuando el control lo admita. | Pendiente |
| PA-HU005-07 | RNF-005 | ¿Qué dispositivos o tamaños representativos se usarán? | Un computador y un teléfono disponibles, sin fijar marca ni dimensión. | Pendiente |

### HU-006 Finalizar una sesión inválida

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU006-01 | CA-HU-006-01 (todos los casos) | ¿Qué determina que una sesión esté «caducada»: tiempo de vida expirado, marca de invalidación o inactividad? | El banco supone 20 minutos de inactividad. **Ese valor no está en la ficha**: debe confirmarlo el PO. | Pendiente |
| PA-HU006-02 | CA-HU-006-01, 02, 03 | ¿Qué operación protegida desencadena el cierre: cualquier consulta o solo ciertas rutas? | Cualquier operación protegida que requiera autorización. | Pendiente |
| PA-HU006-03 | CA-HU-006-02 | ¿La sesión rechazada como inválida conserva datos locales o se limpian? | El banco supone que no se conservan. **La ficha no lo dice**: debe confirmarlo el PO. | Pendiente |
| PA-HU006-04 | CA-HU-006-04 | Cuando el rol no tiene permiso, ¿se muestra Acceso denegado y la sesión se conserva? | Sí: Acceso denegado y la sesión sigue activa (coincide con la descripción de la ficha). | Pendiente |

### HU-009 Informar una página inexistente

| ID | CA afectado | Pregunta | Interpretación provisional (no es requisito) | Respuesta del PO |
|---|---|---|---|---|
| PA-HU009-01 | CA-HU-009-01, CA-HU-009-02 | ¿Cuál es el texto completo y definitivo que acompaña el mensaje «Página no encontrada»? | Se comprueba solo el mensaje que nombra la HU, sin exigir contenido adicional. | Pendiente |
| PA-HU009-02 | CA-HU-009-01 a 04 | ¿Qué direcciones concretas se usan para validar páginas existentes e inexistentes? | Direcciones de prueba ficticias, verificadas antes en el ambiente disponible. | Pendiente |

**Total:** 37 preguntas (HU-001: 7 · HU-002: 6 · HU-003: 4 · HU-004: 7 · HU-005: 7 · HU-006: 4 · HU-009: 2). Todas con respuesta del PO **Pendiente**.

## Preguntas repetidas entre HU

Se llevan al PO como una sola pregunta; la respuesta se aplica a todas las HU de la fila.

| Tema | Preguntas | HU que lo necesitan |
|---|---|---|
| Cómo forzar la caducidad de la sesión en ensayo | PA-HU003-01, PA-HU006-01 | HU-003, HU-006 y HU-004 |
| Cómo invalidar una sesión en ensayo | PA-HU003-02 | HU-003; también la necesitan ACC-INV-002 (HU-006) y HU-004 |
| Qué pantalla o función está restringida a un rol distinto de usuario | PA-HU002-04, PA-HU003-04 | HU-002, HU-003; también la usan ACC-INV-004 (HU-006) y ACC-PNE-004 (HU-009) |
| Acceso de solo lectura a la base y a los registros de ensayo | PA-HU001-05, PA-HU002-05 | HU-001, HU-002; también lo usan ACC-PNE-005 (HU-009), HU-006 (RNF-002) y HU-004 |
| Si las solicitudes rechazadas cuentan para los límites por minuto | PA-HU001-01, PA-HU002-01 | HU-001, HU-002 |
| Si el correo distingue mayúsculas y minúsculas | PA-HU001-03, PA-HU002-06 | HU-001, HU-002 |
| Direcciones y pantallas de referencia en ensayo («inicio», Perfil, páginas existentes e inexistentes) | PA-HU002-02, PA-HU005-01, PA-HU009-02 | HU-002, HU-005, HU-009 |

## Decisiones

| # | Decisión | Responsable |
|---|---|---|
| D-01 | Ninguna interpretación provisional se trata como requisito. Al llegar la respuesta del PO se actualizan el `1.1` y los casos afectados de cada HU. | Responsable de cada HU |
| D-02 | Los casos que dependen de una pregunta sin respuesta se ejecutarán como «Bloqueado» en el Tema 6, no como fallidos. | Equipo |
| D-03 | Las dependencias de otros grupos (HU-008 y HU-028) se citan como dependencia o precondición; no se diseñan sus casos. | Equipo |
| D-04 | Las interpretaciones de HU-006 que no salen de la ficha (20 minutos, datos locales) se confirman con el PO antes de ejecutar. | Emanuel Castaño |

## Nota sobre HU-004

HU-004 Consultar el perfil (responsable: Maicol Andrés Ospina) entregó su análisis el 03/12/2026 en la [PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15), que sigue abierta. Sus 7 preguntas quedan arriba como `PA-HU004-01` a `07`. Si la PR cambia antes de fusionarse, esta sección se actualiza con su versión final. Varias HU la usan como apoyo (Perfil como pantalla protegida y para leer la caducidad), así que las preguntas de caducidad, invalidación y lectura de la base también la afectan.
