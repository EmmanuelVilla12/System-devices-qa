# Ficha del equipo QA · Grupo 1

[Volver al README](../README.md)

| Campo | Valor |
|---|---|
| Proyecto | Device Systems |
| Evidencia | GA-220501096-05-EV05 · Diseño de pruebas por historia de usuario con Scrum |
| Equipo | Grupo 1 · ficha 3229209 · SENA ADSO |
| Competencia | Pruebas de Software y SCRUM |
| Instructor y Product Owner | Carlos Enrique Navia Torres |
| Módulo asignado | `ACC` · Acceso y sesión (HU-001, 002, 003, 004, 005, 006 y 009) |
| Grupo que nos revisa | Grupo 5 · en GitHub revisaron @andresfelipealvarezrr-ship-it, @miguel-montalvo1991 y @sebas-gonzalez21 (nombres completos por confirmar) |
| Grupo que revisamos | Grupo 2 · [device-systems-ev05-grupo2](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2) |

## Integrantes

| Integrante | GitHub | Papel en el diseño | Papel en la revisión |
|---|---|---|---|
| Emmanuel Villa Valencia | [@EmmanuelVilla12](https://github.com/EmmanuelVilla12) | Responsable de HU-001, HU-002 y HU-003. Dueño del repositorio: integra ramas, organiza el tablero y mantiene `00_Organizacion/` y `Sprint_1/`. | Revisó HU-007, HU-008 y HU-025 del Grupo 2 (*Request changes* y luego *Approve*). Registra en `2.7` la revisión del Grupo 5 a HU-001, 002 y 003. |
| Maicol Andrés Ospina | [@MaicolIR33](https://github.com/MaicolIR33) | Responsable de HU-004 (banco entregado el 03/12/2026 en la [PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15), sin fusionar). | No registró revisión en las PR del Grupo 2. |
| Jhon Fredy Cardona | [@jhoncardona-dev](https://github.com/jhoncardona-dev) | Responsable de HU-005. | Revisó HU-026 del Grupo 2 (*Approve*). Aprobó la PR #14 de organización. Pide al Grupo 5 la revisión de HU-005. |
| Emanuel Castaño Espinosa | [@emanuelcastanoespinoza-creator](https://github.com/emanuelcastanoespinoza-creator) | Responsable de HU-006. | Revisó HU-029 del Grupo 2 (*Request changes* y luego *Approve*). Registra en `2.7` la aprobación del Grupo 5 a HU-006. |
| Sneider Jiménez | [@esneiderj159-ai](https://github.com/esneiderj159-ai) | Responsable de HU-009. | Revisó HU-027 del Grupo 2 (comentario y luego *Approve*). Pide al Grupo 5 la revisión de HU-009. |

La asignación de cada HU con su revisor está en la [Matriz de asignación](Matriz_asignacion_HU.md).

## Revisión cruzada

| Dirección | Grupo | HU | Dónde se hace |
|---|---|---|---|
| Nos revisan | Grupo 5 | HU-001, 002, 003, 005, 006, 009 y 004 | Revisión en la PR de cada HU (#8 a #13 y #15). Hecha el 03/12/2026 en #8, #9, #10, #11 (*Approve*) y #15 (comentario); falta en #12 y #13 |
| Revisamos | Grupo 2 | HU-007 (PR #14), HU-008 (PR #24), HU-025 (PR #19), HU-026 (PR #15), HU-027 (PR #25), HU-029 (PR #20) | Hecha: 6 de 6 con *Approve* (tres con *Request changes* previo); las fusionó el Grupo 2 |

## Enlaces del equipo

| Recurso | Enlace |
|---|---|
| Repositorio | [EmmanuelVilla12/System-devices-qa](https://github.com/EmmanuelVilla12/System-devices-qa) |
| Issues | [Issues #1 a #7](https://github.com/EmmanuelVilla12/System-devices-qa/issues) (una por HU) |
| GitHub Project | [Project del Grupo 1](https://github.com/users/EmmanuelVilla12/projects/4) |
| Pull requests | [Pull requests](https://github.com/EmmanuelVilla12/System-devices-qa/pulls) |

## Acuerdos de trabajo

1. Cada HU se diseña en su rama `qa/hu-NNN`, creada desde `main`, y solo dentro de su carpeta `01_Acceso_y_sesion/Proceso_Pruebas_HU-NNN_<Nombre>/`.
2. Tres commits por HU: `preparacion`, `implementacion` y `ejecucion y evaluacion en estado no ejecutado`.
3. Cada rama sube con una pull request hacia `main`, enlazada a la issue de su HU.
4. Una HU pasa a «Hecho» solo cuando una persona ajena al autor (Grupo 5) la revisó y sus observaciones quedaron resueltas, según la [DoD](DoD.md).
5. El resultado de la revisión del Grupo 5 se registra en `2.7_Revision_por_pares.md`; si deja observaciones, se corrigen en la rama `qa/hu-NNN-revision`, con su propia PR.
6. No se inventan requisitos: lo que la ficha no define se registra como pregunta en el [Acta de refinamiento](../Sprint_1/Acta_de_refinamiento.md).
7. Datos de prueba ficticios con el dominio `dsqa.test`; nada ejecutado en `03_Ejecucion` ni en `04_Evaluacion`.
