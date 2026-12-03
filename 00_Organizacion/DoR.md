# Definition of Ready (DoR) · Diseño de pruebas

[Volver al README](../README.md)

Una HU está **lista para diseñar sus pruebas** cuando cumple los cuatro puntos de la guía:

| # | Punto | Cómo se comprueba |
|---|---|---|
| 1 | Ficha disponible | La ficha de la HU tiene historia, requisito, reglas, dependencias, RNF y criterios de aceptación. |
| 2 | Criterios de aceptación comprensibles | Cada CA se puede escribir en Dado–Cuando–Entonces con un resultado observable. |
| 3 | Dependencias identificadas | Las HU y RNF de los que depende están nombrados, y se sabe si son del Grupo 1 o de otro grupo. |
| 4 | Dudas que afectan el diseño resueltas o delimitadas | Cada duda está registrada como pregunta `PA` con una interpretación provisional que no se convierte en requisito, y llevada al [Acta de refinamiento](../Sprint_1/Acta_de_refinamiento.md). |

## Aplicación por HU

| HU | 1. Ficha | 2. CA comprensibles | 3. Dependencias | 4. Dudas delimitadas | Resultado | Decisión necesaria |
|---|---|---|---|---|---|---|
| HU-001 | Cumple | Cumple (7 CA) | Cumple (RNF-001, RNF-006, HU-028, HU-002) | Cumple: PA-01 a PA-07 en `1.1` | Lista | Respuesta del PO a las 7 preguntas |
| HU-002 | Cumple | Cumple (6 CA) | Cumple (RNF-001, 002, 006, HU-028, HU-004, HU-005, HU-008) | Cumple: PA-01 a PA-06 en `1.1` | Lista | Respuesta del PO; PA-04 bloquea ACC-ING-010 |
| HU-003 | Cumple | Cumple (4 CA) | Cumple (HU-002, HU-006, RNF-002, HU-004, HU-008) | Cumple: PA-01 a PA-04 en `1.1` | Lista | Cómo forzar caducidad e invalidar la sesión en ensayo |
| HU-004 | Cumple | Cumple (6 CA según la ficha) | Cumple (HU-002, HU-006, RNF-001, 002, 007) | Cumple: PA-01 a PA-07 en `1.1` de la [PR #15](https://github.com/EmmanuelVilla12/System-devices-qa/pull/15), aún sin fusionar | Lista | Respuesta del PO a las 7 preguntas, sobre todo PA-07 (prefijo `PER`) |
| HU-005 | Cumple | Cumple (4 CA) | Cumple (HU-002, HU-008, RNF-002, HU-004) | Cumple: PA-01 a PA-07 en `1.1` | Lista | Respuesta del PO a las 7 preguntas |
| HU-006 | Cumple | Cumple (4 CA) | Cumple (HU-002, HU-008, HU-028, RNF-002) | Cumple con observación: PA-01 a PA-04 registradas, pero algunas interpretaciones provisionales (20 minutos de inactividad, datos locales que no se conservan) no salen de la ficha | Lista | Respuesta del PO, sobre todo a PA-01 y PA-03 |
| HU-009 | Cumple | Cumple (4 CA) | Cumple (HU-008) | Cumple: PA-01 y PA-02 en `1.1` | Lista | Direcciones de ensayo existentes e inexistentes |
