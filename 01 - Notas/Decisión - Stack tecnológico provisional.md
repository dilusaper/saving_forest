---
project: Saving Forest
part: technical-development
status: active
type: decision
tags: [adr, hardware, software]
---
# Decisión - Stack tecnológico provisional

## Contexto
Proyecto en fase de idea. Se necesita una base tecnológica para definir el planteamiento.

## Opciones consideradas
- ESP32-C6 + Thread + ESP-IDF v5.5.6 (provisional)
- Otras opciones a evaluar en etapas posteriores

## Decisión
Usar ESP32-C6 con Thread y ESP-IDF v5.5.6 (o la versión más reciente) como base provisional para la definición del proyecto.

## Consecuencias
- Decisión provisional; el asesor recomienda centrarse en la semántica antes que en la tecnología.
- Puede cambiar en etapas posteriores.
- Afecta a [[MOC - Captura de Parámetros]], [[MOC - Red de Transmisión]] y [[MOC - Desarrollo Técnico]].

## Relacionado
- [[Actor - Asesor]]
- [[Pregunta - Arquitectura de la red de transmisión]]