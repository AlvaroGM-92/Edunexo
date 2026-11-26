---
tipo: adr
estado: aceptada
fecha: 2026-11-26
actualizado: 2026-11-26
tags:
  - adr
  - documentacion
  - planificacion
  - fases
---

# ADR-043 — Tres niveles de planificación: fases, sub-fases y sub-sub-fases

## Contexto

[[Convenciones]] limitaba la planificación a dos niveles: fases `N` y sub-fases `N.M`, con la regla literal «Dos niveles como máximo. No existe `6.1.1`: si hace falta, la sub-fase está mal cortada». El usuario ha pedido expresamente un tercer nivel para poder avanzar con cambios más pequeños y controlables, aunque la convención lo desaconsejara.

La alternativa de partir cada sub-fase en más sub-fases `N.M` rompería el criterio de que una sub-fase es un entregable demostrable y obligaría a renumerar todo el [[Roadmap]]. El tercer nivel permite conservar los `N.M` ya previstos y añadir granularidad solo donde haga falta.

## Decisión

- Se admiten **tres niveles** de planificación: fase `N`, sub-fase `N.M` y sub-sub-fase `N.M.K` (`6.3.1`, `6.3.2`). El número `K` se reinicia dentro de cada sub-fase.
- El tercer nivel es **opcional**: solo se abre cuando una sub-fase tiene varios entregables pequeños que conviene verificar por separado. Una sub-fase con un solo entregable no se divide.
- **Nunca se renumera**. El trabajo nuevo entra con el siguiente número libre: `K` dentro de su sub-fase, `M` dentro de su fase.
- Los tres niveles viven en **una sola tabla** de la nota de la fase —o del [[Roadmap]] mientras la fase no tenga nota propia— con tres columnas: `Sub-fase / sub-sub-fase`, contenido y **criterio de aceptación de una línea**. Las filas `N.M.K` se escriben inmediatamente debajo de su `N.M`.
- Se crea nota propia (`Fase N.M - Título.md` o `Fase N.M.K - Título.md`, a partir de [[Plantilla - Fase]]) solo cuando esa sub-fase o sub-sub-fase arranca y va a durar más de una sesión. Si cabe en una sesión, basta la fila de la tabla.
- Cerrar todas las sub-sub-fases **no cierra la sub-fase**, y cerrar todas las sub-fases **no cierra la fase**: en cada nivel manda su propio criterio de aceptación.
- La vista general del [[Roadmap]] sigue con una fila por fase; los dos niveles inferiores solo aparecen en el detalle.
- Esta decisión **sustituye el límite de dos niveles** de [[Convenciones]] §11. El resto de esa regla —cuándo dividir, no renumerar y dónde vive la tabla— sigue vigente con el tercer nivel añadido. El desglose real se creó el 2026-11-26 para **todas** las 54 sub-fases existentes del roadmap (125 filas `N.M.K`); las sub-sub-fases que aparezcan en el futuro se añadirán con el siguiente número libre.

## Consecuencias

### Positivas

- Los entregables pueden cortarse en pasos verificables de una sesión sin inflar el número de sub-fases.
- Los identificadores `N.M` ya previstos en el roadmap se conservan: el cambio es aditivo.
- La tabla única mantiene la jerarquía visible y evita notas huérfanas para pasos de una sola sesión.

### Negativas / compromisos

- Hay un nivel más que mantener en convenciones, plantilla y roadmap.
- Un exceso de `N.M.K` puede convertir la tabla en una lista de tareas; por eso el nivel es opcional y cada fila exige un criterio de una línea.
- Las notas propias de sub-sub-fase pueden proliferar si se crean sin el filtro de «más de una sesión».

## Alternativas consideradas

| Alternativa | Motivo de descarte |
| --- | --- |
| Mantener dos niveles y partir las sub-fases en más `N.M` | Obliga a renumerar el roadmap y pierde el significado de sub-fase como entregable demostrable. |
| Numeración `N.M` con letra (`6.3.a`) | Rompe el patrón numérico existente y complica la ordenación. |
| Crear una nota propia para cada sub-sub-fase | Genera demasiadas notas para pasos que se resuelven en una sesión. |
| Una tabla distinta por cada sub-fase | Rompe la regla de una única tabla por fase y dispersa los criterios de aceptación. |

## Relacionado

[[Convenciones]] · [[Roadmap]] · [[Plantilla - Fase]] · [[Fase 0 - Definición y documentación]] · [[ADR-006 - Documentación en Obsidian]]
