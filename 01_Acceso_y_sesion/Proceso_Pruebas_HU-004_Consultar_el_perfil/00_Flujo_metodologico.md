# Flujo metodológico · HU-004 Consultar el perfil

[Portada](README.md) · [Nomenclatura](00_Nomenclatura.md)

El banco transforma los requisitos de HU-004 en criterios verificables, escenarios, casos y scripts. Las fases de ejecución y evaluación quedan preparadas y sin corrida.

```mermaid
flowchart LR
 A["1. Preparación<br/>análisis · criterios · técnicas · escenarios"] --> B["2. Implementación<br/>plan · matriz · datos · casos · scripts · ambiente · revisión"]
 B --> C["3. Ejecución<br/>No ejecutado"] --> D["4. Evaluación<br/>Sin corrida registrada"]
 D -. mejora .-> A
```

## Cadena de trazabilidad

```text
HU-004 / RF-004
  ↓ CA-HU-004-01 … CA-HU-004-06 + RNF-001, RNF-002, RNF-004, RNF-005, RNF-007
ESC-ACC-PER-001 … ESC-ACC-PER-010
  ↓
ACC-PER-001 … ACC-PER-010 → SCR-ACC-PER-001 … SCR-ACC-PER-010
  ↓
Ejecución → incidencia → informe → mejora (pendiente; sin corrida)
```

## Fases y artefactos

| Fase | Actividad | Salidas |
|---|---|---|
| 1. Preparación | Analizar ficha; expresar criterios; justificar técnicas; registrar escenarios y PA | [Análisis](01_Preparacion/1.1_Analisis_de_la_HU.md) · [Criterios](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [Técnicas](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [Escenarios](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| 2. Implementación | Planificar, trazar, preparar datos, casos, scripts, ambiente y revisión | [Plan](02_Implementacion/2.1_Plan_de_pruebas.md) · [Matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [Datos](02_Implementacion/2.3_Datos_de_prueba.md) · [Casos](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Scripts](02_Implementacion/2.5_Scripts_de_prueba/) · [Ambiente](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [Revisión](02_Implementacion/2.7_Revision_por_pares.md) |
| 3. Ejecución | Confirmar producto, ambiente y datos; ejecutar y registrar | [Preparación](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [Registro](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| 4. Evaluación | Gestionar incidencias y consolidar resultados y mejoras | [Incidencias](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [Informe](04_Evaluacion/4.2_Informe_de_resultados.md) · [Mejora](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control

| Transición | Control | Si falta |
|---|---|---|
| Preparación → Implementación | Cada CA tiene escenario y las dudas están registradas | Llevar PA al refinamiento con el PO |
| Implementación → Ejecución | Cada escenario tiene caso, script y datos reproducibles; revisión por pares completada | Completar los artefactos antes de solicitar corrida |
| Ejecución → Evaluación | Cada caso tiene resultado y evidencia de una corrida | Completar o registrar bloqueo en la corrida |

## Ubicación en Scrum

| Evento | Uso de HU-004 |
|---|---|
| Refinamiento del Product Backlog | Revisar CA y llevar PA-01 a PA-06 al PO; aceptar interpretaciones provisionales antes de fijar resultados ambiguos. |
| Sprint Planning / Sprint | Incluir diseño y revisión por pares en el Sprint Backlog QA. |
| Revisión por pares | El Grupo 5 revisa la lista vacía preparada en [2.7](02_Implementacion/2.7_Revision_por_pares.md). |
| Sprint Review | Presentar el diseño; no reportar resultados sin corrida. |
| Retrospectiva | Proponer mejoras en [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md). |
