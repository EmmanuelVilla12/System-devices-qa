# Capacidad QA · Sprint 1

[Volver al Sprint Backlog](Sprint_Backlog_QA.md)

## Fórmula

```text
Horas netas = Horas disponibles − Compromisos − Reserva de revisión
```

- **Horas disponibles:** cada integrante dispuso de **5 horas adicionales a la clase** para el diseño de pruebas del Sprint 1. El tiempo de las sesiones de clase no se cuantifica aquí.
- **Compromisos:** horas de esas 5 que ya estaban ocupadas en otra cosa. No se informaron otros compromisos dentro de esas horas: 0 h.
- **Reserva de revisión:** 0,5 h por integrante para hacer al menos una revisión propia a una PR del Grupo 2, como pide la guía (6 PR × 0,5 h = 3 h para el equipo).

## Capacidad por integrante

| Integrante | Horas disponibles | Compromisos | Reserva de revisión | Horas netas |
|---|---:|---:|---:|---:|
| Emmanuel Villa Valencia | 5 | 0 | 0,5 | 4,5 |
| Maicol Andrés Ospina | 5 | 0 | 0,5 | 4,5 |
| Jhon Fredy Cardona | 5 | 0 | 0,5 | 4,5 |
| Emanuel Castaño Espinosa | 5 | 0 | 0,5 | 4,5 |
| Sneider Jiménez | 5 | 0 | 0,5 | 4,5 |
| **Total** | **25** | **0** | **2,5** | **22,5** |

La reserva suma 2,5 h y la revisión de las 6 PR del Grupo 2 necesita 3 h: la 6.ª PR (0,5 h) se asigna a quien termine primero sus tareas.

## Carga estimada frente a capacidad

| Integrante | Trabajo asignado | Estimación (h) | Horas netas | Diferencia |
|---|---|---:|---:|---:|
| Emmanuel Villa Valencia | HU-001 (8,25) + HU-002 (6,25) + HU-003 (5) + organización y Sprint 1 (2) | 21,5 | 4,5 | −17 |
| Maicol Andrés Ospina | HU-004 (5,5) | 5,5 | 4,5 | −1 |
| Jhon Fredy Cardona | HU-005 (5) | 5 | 4,5 | −0,5 |
| Emanuel Castaño Espinosa | HU-006 (3,75) | 3,75 | 4,5 | +0,75 |
| Sneider Jiménez | HU-009 (4,5) | 4,5 | 4,5 | 0 |
| **Total** | | **40,25** | **22,5** | **−17,75** |

Las estimaciones por HU están en `Estimacion_QA_HU-NNN.md` ([001](Estimacion_QA_HU-001.md) · [002](Estimacion_QA_HU-002.md) · [003](Estimacion_QA_HU-003.md) · [004](Estimacion_QA_HU-004.md) · [005](Estimacion_QA_HU-005.md) · [006](Estimacion_QA_HU-006.md) · [009](Estimacion_QA_HU-009.md)).

## Lectura

- La carga estimada (40,25 h) supera la capacidad neta (22,5 h). Según la regla de carga de la guía, lo que no se termina dentro de la capacidad queda en el Product Backlog para otra iteración: **HU-004** queda ahí, porque no se diseñó.
- Emmanuel tenía asignadas tres HU y la organización del repositorio. Sus bancos están terminados y fusionados en `main`, así que ese trabajo pasó de sus 5 horas fuera de clase. Para la siguiente iteración: asignar una HU por integrante y repartir la organización.
- El Grupo 5 revisó el 03/12/2026 sin dejar observaciones: las correcciones T8 de HU-001, 002 y 003 (1,75 h) no se necesitaron. HU-005 y HU-009 siguen sin revisión del Grupo 5 en su PR.
- La reserva de revisión al Grupo 2 se usó: las 6 PR se revisaron, pero no de forma pareja (Emmanuel hizo 3, Maicol ninguna).
- HU-004 se entregó el 03/12/2026 en la PR #15, fuera de la capacidad del Sprint 1: 10 escenarios y 10 casos frente a los 12 supuestos en su estimación.
