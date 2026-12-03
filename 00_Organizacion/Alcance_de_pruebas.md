# Alcance de pruebas · Sprint 1

[Volver al README](../README.md)

## Objetivo de diseño del Sprint 1

Diseñar, para cada HU del módulo `ACC` asignada al Grupo 1, un banco de pruebas trazable a sus criterios de aceptación (análisis, escenarios, plan, matriz, datos, casos y scripts) y dejarlo revisado por un grupo ajeno antes de ejecutarlo.

## HU dentro del alcance

| HU | Responsable | Banco | Estado |
|---|---|---|---|
| HU-001 Registrar una cuenta | Emmanuel Villa Valencia | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-001_Registrar_una_cuenta/) | Diseñada y revisada por el Grupo 5 (*Approve*, sin observaciones). Hecho |
| HU-002 Iniciar sesión | Emmanuel Villa Valencia | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-002_Iniciar_sesion/) | Diseñada y revisada por el Grupo 5 (*Approve*, sin observaciones). Hecho |
| HU-003 Conservar la sesión al recargar | Emmanuel Villa Valencia | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-003_Conservar_la_sesion_al_recargar/) | Diseñada y revisada por el Grupo 5 (*Approve*, sin observaciones). Hecho |
| HU-005 Cerrar la sesión | Jhon Fredy Cardona | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-005_Cerrar_la_sesion/) | Diseñada; sin revisión del Grupo 5 en la PR #13 |
| HU-006 Finalizar una sesión inválida | Emanuel Castaño Espinosa | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-006_Finalizar_una_sesion_invalida/) | Diseñada y revisada por el Grupo 5 (*Approve*); faltan ajustes internos de la [DoD](DoD.md) |
| HU-009 Informar una página inexistente | Sneider Jiménez | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-009_Informar_una_pagina_inexistente/) | Diseñada; sin revisión del Grupo 5 en la PR #12 |

## HU fuera del alcance de este Sprint

| HU | Responsable | Decisión | Causa |
|---|---|---|---|
| HU-004 Consultar el perfil | Maicol Andrés Ospina | Sigue en el Product Backlog del Sprint 1. No se marca como hecha. | El banco no estaba al cierre de la planificación. Se entregó el 03/12/2026 en la [PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15) (6 CA · 10 escenarios · 10 casos · 10 scripts), que sigue abierta: tiene un comentario del Grupo 5 sin aprobación y no está en `main`. Se mantiene su issue [#4](https://github.com/EmmanuelVilla12/System-devices-qa/issues/4) y su [estimación](../Sprint_1/Estimacion_QA_HU-004.md). |

Las HU de los otros grupos no son parte de este alcance.

## Entregables

| Entregable | Ubicación |
|---|---|
| Organización del equipo (ficha, asignación, riesgos, tipos de prueba, alcance, DoR, DoD) | [`00_Organizacion/`](./) |
| Refinamiento, estimaciones, capacidad y Sprint Backlog | [`Sprint_1/`](../Sprint_1/) |
| Banco de pruebas por HU: preparación, implementación, y ejecución y evaluación en «No ejecutado» | [`01_Acceso_y_sesion/`](../01_Acceso_y_sesion/) |
| Revisión por pares recibida | `2.7_Revision_por_pares.md` de cada HU y revisiones en las PR #8 a #13 y #15 |
| Revisión por pares hecha al Grupo 2 | Revisiones en las PR #14, #15, #19, #20, #24 y #25 del [repositorio del Grupo 2](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2) (6 de 6 aprobadas) |
| Tablero | [GitHub Project](https://github.com/users/EmmanuelVilla12/projects/4) e issues #1 a #7 |

## Lo que no se hace en esta evidencia

- No se ejecutan los casos: `03_Ejecucion` y `04_Evaluacion` quedan en «No ejecutado» / «Sin corrida registrada» para el Tema 6.
- No se reportan defectos ni incidencias, porque no hay corridas.
- No se registran resultados («Pasó», «Falló»), capturas ni evidencias de ejecución.
- No se inventan requisitos: lo que la ficha no define queda como pregunta en el [Acta de refinamiento](../Sprint_1/Acta_de_refinamiento.md).
- No se hacen pruebas de rendimiento, carga, caja blanca ni automatizadas ([Matriz de tipos de prueba](Matriz_tipos_de_prueba.md)).

## Dependencias con otros grupos

| HU | Grupo | Qué aporta | Cómo se usa aquí |
|---|---|---|---|
| HU-008 | Otro grupo | Tratamiento de Acceso denegado por falta de permiso del rol | Precondición o resultado observado en ACC-ING-010, ACC-REC-003, HU-005, HU-006 y HU-009. No se diseñan sus casos. |
| HU-028 | Otro grupo | Comunicación de errores | Dependencia citada en HU-001, HU-002 y HU-006. Los casos solo exigen lo que dice el CA de cada HU. |

## Dependencias dentro del Grupo 1

| HU | Depende de | Para qué |
|---|---|---|
| HU-001 | HU-002 | Comprobar que la cuenta creada inicia sesión (ACC-REG-017) |
| HU-002 | HU-004, HU-005 | Leer identidad y rol en Perfil; cerrar sesión entre ingresos |
| HU-003 | HU-002, HU-004, HU-006 | Iniciar sesión, leer la caducidad en Perfil, observar el cierre |
| HU-005 | HU-002, HU-004 | Iniciar sesión; Perfil como pantalla protegida de referencia |
| HU-006 | HU-002 | Sesión previa |
