# Mapa de riesgos de producto · Módulo ACC

[Volver al README](../README.md)

Los riesgos salen solo de las fichas de las HU y de los bancos de `01_Acceso_y_sesion/`. Sirven para decidir qué casos se ejecutan primero cuando llegue el Tema 6. No describen fallas encontradas: **nada se ha ejecutado**.

## Escala

| Valor | Impacto: qué pasa si el riesgo ocurre | Probabilidad: qué tan posible es según la ficha |
|---|---|---|
| 3 · Alto | Expone datos o credenciales, o da acceso a quien no debe tenerlo | La regla es compleja, tiene varios estados o depende de otra HU |
| 2 · Medio | La función no cumple su CA, pero no expone datos ni da acceso indebido | La regla tiene condiciones o límites que se pueden aplicar mal |
| 1 · Bajo | Afecta la presentación o la comodidad de uso | La regla es simple y directa |

**Prioridad = impacto × probabilidad**: 6–9 Alta · 3–4 Media · 1–2 Baja.

## Riesgos

| ID | Riesgo | Origen en la ficha | Impacto | Probabilidad | Prioridad | HU afectadas | Casos que lo cubren |
|---|---|---|:---:|:---:|:---:|---|---|
| R-01 | La contraseña queda expuesta en la pantalla, en la respuesta del servicio o en registros legibles | RNF-001; CA-HU-002-06; «sus datos se muestran sin revelar la contraseña» (HU-001) | 3 | 2 | 6 · Alta | HU-001, HU-002, HU-004 | ACC-REG-001, 018 · ACC-ING-008, 009 · ACC-PER-004 (PR #15) |
| R-02 | Una sesión inválida o caducada se trata como válida y sigue dando acceso a funciones protegidas | RNF-002; CA-HU-003-04; CA-HU-006-01 a 03 | 3 | 3 | 9 · Alta | HU-003, HU-004, HU-006 | ACC-REC-005, 006 · ACC-INV-001 a 003 · ACC-PER-006, 007 (PR #15) |
| R-03 | Tras cerrar sesión, Atrás o una dirección del historial recuperan el contenido protegido | CA-HU-005-02 y 03; regla «una dirección protegida no recupera por sí sola la sesión finalizada» | 3 | 2 | 6 · Alta | HU-005 | ACC-CIE-002 a 004 |
| R-04 | La sesión no caduca o se prolonga al recargar o al consultar | HU-003 «la operación no prolonga la vigencia»; HU-004 «la consulta no amplía el tiempo de vigencia» | 3 | 2 | 6 · Alta | HU-003, HU-004 | ACC-REC-004 · ACC-PER-005 (PR #15) |
| R-05 | Se confunde una sesión inválida con un Acceso denegado por rol: se cierra una sesión válida o no se cierra una inválida | HU-006 «un error de permisos del rol no equivale a credenciales de sesión inválidas»; dependencia HU-008 | 3 | 2 | 6 · Alta | HU-006 (y HU-002, HU-003 en la función ajena al rol) | ACC-INV-004 · ACC-ING-010 · ACC-REC-003 |
| R-06 | El ingreso o la recarga otorgan funciones de un rol distinto al de la cuenta | RNF-002; HU-002 «un ingreso no otorga funciones ajenas al rol»; CA-HU-003-02 | 3 | 2 | 6 · Alta | HU-002, HU-003 | ACC-ING-010 · ACC-REC-002, 003 |
| R-07 | El mensaje de rechazo revela si falló el correo o la contraseña | CA-HU-002-03 «mismo mensaje de rechazo» | 3 | 2 | 6 · Alta | HU-002 | ACC-ING-004, 005 |
| R-08 | El límite de 3 registros o de 5 ingresos por minuto no se aplica, o se aplica en la solicitud equivocada | RNF-006; CA-HU-001-07; CA-HU-002-05 | 2 | 3 | 6 · Alta | HU-001, HU-002 | ACC-REG-016 · ACC-ING-007 |
| R-09 | Una solicitud de registro rechazada crea la cuenta de todos modos, o se acepta un correo repetido | HU-001 «una solicitud rechazada no debe crear una cuenta»; CA-HU-001-02 | 3 | 2 | 6 · Alta | HU-001 | ACC-REG-007 a 016 |
| R-10 | Una página inexistente se confunde con falta de permiso, o se muestra una pantalla en blanco | HU-009 descripción y reglas; dependencia HU-008 | 2 | 2 | 4 · Media | HU-009 | ACC-PNE-001 a 005 |
| R-11 | La hora de caducidad de la sesión se presenta en otra zona horaria, en otro idioma o con otro instante | RNF-007 (solo HU-004) | 2 | 2 | 4 · Media | HU-004 | ACC-PER-002, 003 (PR #15) |
| R-12 | Las pantallas no se pueden usar con teclado, los errores no son identificables o el contenido se corta en el teléfono | RNF-004 y RNF-005 (todas las HU) | 1 | 2 | 2 · Baja | Todas | Casos de teclado y de tamaños en cada banco (p. ej. ACC-REG-019 a 021, ACC-CIE-007 y 008, ACC-INV-005, ACC-PNE-006 y 007) |

## Riesgos del proceso de pruebas

| ID | Riesgo | Efecto | Respuesta |
|---|---|---|---|
| RP-01 | Preguntas al PO sin responder (cómo forzar la caducidad, cómo invalidar una sesión, qué función es de otro rol, lectura de la base) | Casos marcados como «Bloqueado» al ejecutar | Llevarlas al [Acta de refinamiento](../Sprint_1/Acta_de_refinamiento.md) y ajustar los casos con la respuesta |
| RP-02 | El banco de HU-004 está en la PR #15 sin fusionar y otras HU la usan como apoyo (Perfil como pantalla protegida y para leer la caducidad) | HU-002, 003 y 005 dependen de una pantalla cuyo banco aún no está en `main` | Conseguir la aprobación del Grupo 5 y fusionar la PR #15; mientras tanto, citar HU-004 como precondición |
| RP-03 | Dependencias de otros grupos (HU-008 Acceso denegado, HU-028 comunicación de errores) | Algunos resultados se observan pero no se diseñan aquí | Citarlas como dependencia o precondición |
| RP-04 | Los límites por minuto se cruzan entre casos que se ejecutan seguidos | Rechazos por exceso que no corresponden al caso | Esperar 65 s entre envíos, como indican los bancos de HU-001 y HU-002 |
