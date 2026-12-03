# Recorrido guiado · HU-001 Registrar una cuenta

[Volver a Sprint Review](README.md) · [Guion](Guion_Sprint_Review.md)

Cadena que se muestra en la Sprint Review, como pide la guía (Fase 6): del tablero al resultado esperado. Es el mismo recorrido de la presentación del equipo. Nada de esto se ha ejecutado.

## Cadena de navegación

1. [Project del Grupo 1](https://github.com/users/EmmanuelVilla12/projects/4) → tarjeta de HU-001.
2. [Issue #1](https://github.com/EmmanuelVilla12/System-devices-qa/issues/1) → [PR #8](https://github.com/EmmanuelVilla12/System-devices-qa/pull/8) (aprobada por @andresfelipealvarezrr-ship-it).
3. [Carpeta del banco](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/) → [1.2 Criterios](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/01_Preparacion/1.2_Criterios_de_aceptacion.md) → [2.2 Matriz](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.2_Matriz_de_trazabilidad.md).
4. Caso → dato en [2.3 Datos](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.3_Datos_de_prueba.md) → script → resultado esperado.

## Caso habitual · ACC-REG-001 (CA-HU-001-01 Registro válido)

[Caso](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.4_Casos_de_prueba/ACC-REG-001.md) · [Script](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.5_Scripts_de_prueba/SCR-ACC-REG-001.md) · Dato D-001 · Técnica: partición de equivalencia (todas las clases válidas) · Riesgo R-01

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir **Registro** sin sesión iniciada. | Se muestra el formulario con Nombre, Correo electrónico, Contraseña y Rol. |
| 2 | Paso | Escribir `Valentina Arango` en Nombre. | El campo muestra el valor escrito. |
| 3 | Paso | Escribir `valentina.arango@dsqa.test` en Correo electrónico. | El campo muestra el valor escrito. |
| 4 | Paso | Escribir `Girasol47` en Contraseña. | El campo oculta los caracteres. |
| 5 | Paso | Seleccionar `Usuario` en Rol. | El rol queda seleccionado. |
| 6 | Paso | Enviar el formulario. | El sistema procesa la solicitud. |
| 7 | Verificación | Revisar la respuesta en pantalla. | Se muestran nombre, correo y rol usuario; no aparece `Girasol47` ni un campo de contraseña. |
| 8 | Verificación | Buscar `valentina.arango@dsqa.test` mediante consulta de solo lectura a la base de ensayo (ver PA-05). | Existe una cuenta con estado activo y rol usuario. |

**Estado final esperado:** Existe una cuenta activa `valentina.arango@dsqa.test` con rol usuario.

## Excepción · ACC-REG-007 (CA-HU-001-02 Correo repetido)

[Caso](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.4_Casos_de_prueba/ACC-REG-007.md) · [Script](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/02_Implementacion/2.5_Scripts_de_prueba/SCR-ACC-REG-007.md) · Dato D-007 · Técnica: partición de equivalencia (clase inválida «correo registrado») · Riesgo R-09

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Buscar `existente.g1@dsqa.test` mediante consulta de solo lectura a la base de ensayo (ver PA-05). | Una cuenta: `Mariela Bustos`, rol usuario. |
| 2 | Paso | Abrir **Registro** sin sesión iniciada. | Se muestra el formulario con Nombre, Correo electrónico, Contraseña y Rol. |
| 3 | Paso | Escribir `Mateo Salgado` en Nombre. | El campo muestra el valor escrito. |
| 4 | Paso | Escribir `existente.g1@dsqa.test` en Correo electrónico. | El campo muestra el valor escrito. |
| 5 | Paso | Escribir `Bosque52` en Contraseña. | El campo oculta los caracteres. |
| 6 | Paso | Seleccionar `Soporte` en Rol. | El rol queda seleccionado. |
| 7 | Paso | Enviar el formulario. | El sistema procesa la solicitud. |
| 8 | Verificación | Revisar el aviso. | Aparece junto al campo Correo electrónico; no hay confirmación de registro. |
| 9 | Verificación | Repetir la consulta del paso 1. | Sigue habiendo una sola cuenta, con nombre `Mariela Bustos` y rol usuario. |

**Estado final esperado:** Sigue existiendo una sola cuenta con `existente.g1@dsqa.test`, sin cambios.

## Condiciones de calidad

| RNF | Relación con el recorrido |
|---|---|
| RNF-001 | La contraseña no aparece en la confirmación del registro (ACC-REG-001). |
| RNF-006 | Límite de 3 registros por minuto: se esperan 65 s entre envíos (CA-HU-001-07). |

## Cambio surgido de la revisión

El Grupo 5 aprobó HU-001 sin observaciones ([PR #8](https://github.com/EmmanuelVilla12/System-devices-qa/pull/8)), así que este banco no tiene un cambio surgido de su revisión. Cambio real que se puede mostrar: el que hizo el Grupo 2 en HU-008 ([PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24)) después de que Emmanuel pidió cambios en SCR-INT-ACC-011, como recoge la presentación del equipo.

## Preguntas al cliente

- PA-HU001-01: ¿las solicitudes rechazadas cuentan para el límite de 3 por minuto?
- PA-HU001-05: ¿habrá consulta de solo lectura a la base de ensayo? Sin ella, los pasos de consulta quedan «Bloqueado».

Las respuestas se anotan en el [Acta de refinamiento](../Sprint_1/Acta_de_refinamiento.md).
