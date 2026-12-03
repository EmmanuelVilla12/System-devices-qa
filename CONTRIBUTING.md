# Guía de contribución · Grupo 1

1. Crear una rama por HU desde `main`: `qa/hu-NNN`. Si se tienen dos HU, dos ramas y dos PR.
2. Trabajar solo dentro de la carpeta de la HU, con la estructura de la plantilla.
3. Tres commits: `preparacion`, `implementacion` y `ejecucion y evaluacion en estado no ejecutado`.
4. Abrir la PR hacia `main` enlazando la issue, la carpeta y la matriz `2.2`; indicar los CA cubiertos y pedir revisión a la persona designada por el Grupo 5. Mover la tarea a «En revisión».
5. Fusionar solo después del *Approve* del grupo revisor. Las observaciones se registran en `2.7` y se corrigen en `qa/hu-NNN-revision`.
6. Después de fusionar, enlazar en la issue la carpeta en `main` y la PR; pasar a «Hecho» solo lo que cumple la [DoD](00_Organizacion/DoD.md).

## Reglas del contenido

- No inventar URL, códigos de respuesta, textos de error ni pantallas: lo que la ficha no define va como pregunta `PA-NN`.
- Conservar los identificadores HU, RF, RN, RNF y CA; usar solo los RNF de la ficha.
- Datos ficticios con el dominio `dsqa.test`; nunca datos reales ni del ejemplo.
- Casos sin prefijo «CP»; scripts con «SCR» y el mismo consecutivo del caso.
- Nada ejecutado en `03_Ejecucion` y `04_Evaluacion` sin una corrida real.

## Criterio de cobertura

Cada CA tiene al menos un escenario, cada escenario al menos un caso y cada caso un script.
