---
tipo: diario
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - diario
  - seguimiento
---

# Diario de cambios

Registro cronológico de las sesiones de trabajo. Esta nota es el **índice matriz**: cada fila apunta a la entrada que guarda el detalle. El diario no sustituye a los ADRs ni a las notas de fase: sirve para saber **qué se hizo y cuándo**.

## Entradas

| Fecha | Fase | Entrada |
| --- | --- | --- |
| 2026-11-10 | 0 | [[Cierre de la Fase 0 e inicio de la Fase 1\|Cierre de la Fase 0]] |
| 2026-11-26 | 0 | [[Tres niveles de planificación]] |

## Cómo añadir una entrada

1. Crea una nota en `06 - Diario/Entradas/` a partir de [[Plantilla - Entrada de diario]].
2. Rellena la fecha, la fase, el resultado, la verificación y los enlaces.
3. Añade una fila al final de la tabla con la fecha, la fase y el enlace a la entrada.
4. No dupliques el detalle en el índice: el índice solo enlaza.

## Reglas

- Una entrada por sesión de trabajo, no por commit.
- La entrada guarda el detalle; el índice solo la fecha, la fase y el enlace.
- Las decisiones importantes se enlazan al ADR correspondiente.
- Los problemas resueltos se describen con la solución, no solo con el síntoma.
- Si una sesión no produjo cambios, no se registra.

## Relacionado

[[Portada]] · [[Roadmap]] · [[Cómo usar esta documentación]] · [[Pendientes]] · [[Plantilla - Entrada de diario]]
