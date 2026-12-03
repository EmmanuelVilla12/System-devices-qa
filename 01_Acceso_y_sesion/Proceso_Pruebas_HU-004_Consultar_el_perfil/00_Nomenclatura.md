# Nomenclatura y codificación · HU-004

[Portada](README.md) · [Flujo](00_Flujo_metodologico.md)

La cadena identificable es historia → criterio → escenario → caso → script → resultado → incidencia. Los consecutivos tienen tres dígitos y empiezan en 001.

| Artefacto | Formato | Ejemplo |
|---|---|---|
| Escenario | `ESC-ACC-PER-NNN` | `ESC-ACC-PER-002` |
| Caso | `ACC-PER-NNN` | `ACC-PER-002` |
| Script | `SCR-ACC-PER-NNN` | `SCR-ACC-PER-002` |
| Dato | `D-NNN[A-D]` | `D-002` |
| Pregunta al PO | `PA-NN` | `PA-01` |
| Incidencia | `INC-ACC-PER-NNN` | Sin asignar hasta una corrida |

Los casos y sus scripts comparten consecutivo. Los códigos oficiales HU, RF, RN, RNF y CA se conservan exactamente.

| HU | Funcionalidad | Prefijo de caso | Carpeta |
|---|---|---|---|
| HU-001 Registrar una cuenta | REG | ACC-REG-NNN | Proceso_Pruebas_HU-001_Registrar_una_cuenta |
| HU-002 Iniciar sesión | ING | ACC-ING-NNN | Proceso_Pruebas_HU-002_Iniciar_sesion |
| HU-003 Conservar la sesión al recargar | REC | ACC-REC-NNN | Proceso_Pruebas_HU-003_Conservar_la_sesion_al_recargar |
| HU-004 Consultar el perfil | PER | ACC-PER-NNN | Proceso_Pruebas_HU-004_Consultar_el_perfil |
| HU-005 Cerrar la sesión | CIE | ACC-CIE-NNN | Proceso_Pruebas_HU-005_Cerrar_la_sesion |
| HU-006 Finalizar una sesión inválida | INV | ACC-INV-NNN | Proceso_Pruebas_HU-006_Finalizar_una_sesion_invalida |
| HU-009 Informar una página inexistente | PNE | ACC-PNE-NNN | Proceso_Pruebas_HU-009_Informar_una_pagina_inexistente |

## Códigos oficiales aplicados

| Código | Significado |
|---|---|
| HU-004 | Consultar el perfil |
| RF-004 | Requisito funcional relacionado |
| CA-HU-004-01 … CA-HU-004-06 | Criterios de aceptación de la ficha |
| RNF-001, RNF-002, RNF-004, RNF-005, RNF-007 | Únicos RNF autorizados por la ficha |

## Estados

El artefacto está en borrador para revisión por pares. Todos los casos están **No ejecutado**; el informe queda **Sin corrida registrada**. Las incidencias no se crean antes de observar una divergencia real.
