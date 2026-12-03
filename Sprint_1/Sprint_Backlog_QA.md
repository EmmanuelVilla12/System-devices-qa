# Sprint Backlog QA · Sprint 1

[Volver al README](../README.md) · [Capacidad](Capacidad_QA.md) · [Acta de refinamiento](Acta_de_refinamiento.md) · [DoD](../00_Organizacion/DoD.md)

## Objetivo del Sprint

Diseñar y dejar revisado por un grupo ajeno el banco de pruebas de las HU del módulo `ACC` asignadas al Grupo 1, con cada criterio de aceptación trazado hasta sus casos y scripts, sin ejecutar pruebas.

## Estados del tablero

| Estado | Significado |
|---|---|
| Pendiente | No ha empezado. |
| En curso | Alguien trabaja en ella. |
| En revisión | Entregada por PR; espera la revisión ajena del Grupo 5 o los ajustes de la DoD. |
| Hecho | Cumple la [DoD](../00_Organizacion/DoD.md). Al 03/12/2026 están aquí las tareas de HU-001, 002 y 003, la organización y la revisión al Grupo 2. |
| No requerida | La tarea dependía de observaciones que no llegaron; no consume horas. |

## Tareas

Las estimaciones vienen de `Estimacion_QA_HU-NNN.md`. «Diseño» agrupa las tareas T1 a T6 de cada estimación.

| ID | HU | Tarea | Responsable | Estimación (h) | Estado | Issue |
|---|---|---|---|---:|---|---|
| SB-01 | HU-001 | Diseño del banco (T1–T6) | Emmanuel Villa | 7 | Hecho (PR #8; *Approve* del Grupo 5) | [#1](https://github.com/EmmanuelVilla12/System-devices-qa/issues/1) |
| SB-02 | HU-001 | Atender la revisión del Grupo 5 (T7) | Emmanuel Villa | 0,5 | Hecho (sin observaciones; registrado en `2.7`) | [#1](https://github.com/EmmanuelVilla12/System-devices-qa/issues/1) |
| SB-03 | HU-001 | Corrección en `qa/hu-001-revision` (T8) | Emmanuel Villa | 0,75 | No requerida (sin observaciones) | [#1](https://github.com/EmmanuelVilla12/System-devices-qa/issues/1) |
| SB-04 | HU-002 | Diseño del banco (T1–T6) | Emmanuel Villa | 5,25 | Hecho (PR #9; *Approve* del Grupo 5) | [#2](https://github.com/EmmanuelVilla12/System-devices-qa/issues/2) |
| SB-05 | HU-002 | Atender la revisión del Grupo 5 (T7) | Emmanuel Villa | 0,5 | Hecho (sin observaciones; registrado en `2.7`) | [#2](https://github.com/EmmanuelVilla12/System-devices-qa/issues/2) |
| SB-06 | HU-002 | Corrección en `qa/hu-002-revision` (T8) | Emmanuel Villa | 0,5 | No requerida (sin observaciones) | [#2](https://github.com/EmmanuelVilla12/System-devices-qa/issues/2) |
| SB-07 | HU-003 | Diseño del banco (T1–T6) | Emmanuel Villa | 4 | Hecho (PR #10; *Approve* del Grupo 5) | [#3](https://github.com/EmmanuelVilla12/System-devices-qa/issues/3) |
| SB-08 | HU-003 | Atender la revisión del Grupo 5 (T7) | Emmanuel Villa | 0,5 | Hecho (sin observaciones; registrado en `2.7`) | [#3](https://github.com/EmmanuelVilla12/System-devices-qa/issues/3) |
| SB-09 | HU-003 | Corrección en `qa/hu-003-revision` (T8) | Emmanuel Villa | 0,5 | No requerida (sin observaciones) | [#3](https://github.com/EmmanuelVilla12/System-devices-qa/issues/3) |
| SB-10 | HU-005 | Diseño del banco (T1–T6) | Jhon Fredy Cardona | 4 | En revisión (PR #13 sin revisión del Grupo 5) | [#5](https://github.com/EmmanuelVilla12/System-devices-qa/issues/5) |
| SB-11 | HU-005 | Atender la revisión del Grupo 5 (T7) | Jhon Fredy Cardona | 0,5 | Pendiente: el Grupo 5 no revisó la PR #13 | [#5](https://github.com/EmmanuelVilla12/System-devices-qa/issues/5) |
| SB-12 | HU-005 | Corrección en `qa/hu-005-revision` (T8) | Jhon Fredy Cardona | 0,5 | Pendiente: corregir el `.csv` (DoD) | [#5](https://github.com/EmmanuelVilla12/System-devices-qa/issues/5) |
| SB-13 | HU-006 | Diseño del banco (T1–T6) | Emanuel Castaño | 3 | En revisión (PR #11 aprobada; faltan ajustes de la DoD) | [#6](https://github.com/EmmanuelVilla12/System-devices-qa/issues/6) |
| SB-14 | HU-006 | Atender la revisión del Grupo 5 (T7) | Emanuel Castaño | 0,5 | Pendiente: registrar en `2.7` el *Approve* sin observaciones | [#6](https://github.com/EmmanuelVilla12/System-devices-qa/issues/6) |
| SB-15 | HU-006 | Corrección en `qa/hu-006-revision` (T8) | Emanuel Castaño | 0,25 | Pendiente: ajustes internos de matriz, `.csv` y enlaces (DoD) | [#6](https://github.com/EmmanuelVilla12/System-devices-qa/issues/6) |
| SB-16 | HU-009 | Diseño del banco (T1–T6) | Sneider Jiménez | 3,5 | En revisión (PR #12 sin revisión del Grupo 5) | [#7](https://github.com/EmmanuelVilla12/System-devices-qa/issues/7) |
| SB-17 | HU-009 | Atender la revisión del Grupo 5 (T7) | Sneider Jiménez | 0,5 | Pendiente: el Grupo 5 no revisó la PR #12 | [#7](https://github.com/EmmanuelVilla12/System-devices-qa/issues/7) |
| SB-18 | HU-009 | Corrección en `qa/hu-009-revision` (T8) | Sneider Jiménez | 0,5 | Pendiente: completar datos de entrada de ACC-PNE-002 y 004 | [#7](https://github.com/EmmanuelVilla12/System-devices-qa/issues/7) |
| SB-19 | Equipo | Organización (`00_Organizacion/`), Sprint 1 (`Sprint_1/`) y README raíz | Emmanuel Villa | 2 | Hecho ([PR #14](https://github.com/EmmanuelVilla12/System-devices-qa/pull/14), aprobada por @jhoncardona-dev y fusionada) | Sin issue propia |
| SB-20 | Grupo 2 | Revisar las 6 PR del Grupo 2 (HU-007, 008, 025, 026, 027, 029), al menos una por integrante | Los 5 integrantes | 3 | Hecho: 6 de 6 con *Approve* (Emmanuel #14, #24, #19 · Jhon Fredy #15 · Sneider #25 · Emanuel Castaño #20). Maicol no registró revisión | Sin issue propia |
| | | **Total del Sprint** | | **37,75** | | |

Las tareas de cada HU todavía no tienen issue propia; se enlazan a la issue de su HU.

## Product Backlog (no entra en el Sprint 1)

| ID | HU | Tarea | Responsable | Estimación (h) | Estado | Issue | Causa |
|---|---|---|---|---:|---|---|---|
| PB-01 | HU-004 | Diseño del banco (T1–T6) | Maicol Andrés Ospina | 4,5 | En revisión ([PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15) abierta) | [#4](https://github.com/EmmanuelVilla12/System-devices-qa/issues/4) | Entregado el 03/12/2026, después de la planificación: 6 CA · 10 escenarios · 10 casos · 10 scripts |
| PB-02 | HU-004 | Atender revisión y corregir (T7–T8) | Maicol Andrés Ospina | 1 | Pendiente: el Grupo 5 comentó «Todo melo» sin *Approve*; falta aprobación y fusión | [#4](https://github.com/EmmanuelVilla12/System-devices-qa/issues/4) | Depende de PB-01 |

## Carga frente a capacidad

| Concepto | Horas |
|---|---:|
| Capacidad neta del equipo ([Capacidad QA](Capacidad_QA.md)) | 22,5 |
| Reserva de revisión ya descontada | 2,5 |
| Estimación de las tareas del Sprint (SB-01 a SB-20) | 37,75 |
| Estimación que vuelve al Product Backlog (HU-004) | 5,5 |

El Sprint supera la capacidad neta por la concentración de tres HU en un integrante (ver [Capacidad QA](Capacidad_QA.md)). Por la regla de carga, HU-004, que no se terminó dentro del Sprint, queda en el Product Backlog y no se marca como hecha; su banco ya está en la PR #15 para la siguiente iteración.

## Avance al 03/12/2026

| Estado | Tareas | Horas estimadas |
|---|---|---:|
| Hecho | SB-01, 02, 04, 05, 07, 08, 19, 20 | 22,75 |
| No requerida | SB-03, 06, 09 | 1,75 |
| En revisión o pendiente | SB-10 a SB-18 | 13,25 |
| **Total del Sprint** | | **37,75** |
