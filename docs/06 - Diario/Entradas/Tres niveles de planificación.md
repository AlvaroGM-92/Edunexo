---
tipo: diario
estado: activo
fase: 0
fecha: 2026-11-26
actualizado: 2026-11-26
tags:
  - diario
  - documentacion
  - planificacion
---

# Tres niveles de planificación

> [!info] Sesión
> **Fecha:** 2026-11-26 · **Fase:** 0 — Definición y documentación
> **Resultado:** el vault permite fases, sub-fases y sub-sub-fases (`N`, `N.M`, `N.M.K`) sin renumerar las existentes.

## Qué se hizo

- El usuario pidió un tercer nivel de planificación para avanzar con cambios más pequeños y controlables, aunque [[Convenciones]] prohibía `6.1.1`.
- Se creó [[ADR-043 - Tres niveles de planificación]], que sustituye el límite de dos niveles y fija numeración `N.M.K`, tabla única por fase y nota propia solo si la sub-sub-fase dura más de una sesión.
- Se actualizaron [[Convenciones]] §11, [[Plantilla - Fase]], [[Roadmap]] y la Portada; el recuento de ADR pasa de 42 a 43 en la raíz y en la documentación.
- Se han creado 125 sub-sub-fases `N.M.K` cubriendo las 54 sub-fases del roadmap: ninguna sub-fase queda sin tercer nivel.
- Se han regenerado los 13 lienzos `.canvas` desde el roadmap con esos 125 nodos, estado `Pendiente` en todas las fases y contenido ya coherente con el modelo de asignatura en varios centros.
- Afinado de los 125 criterios: se han revisado todas las filas para que cada una nombre un observable concreto (código de estado, campo guardado, fila de historial, resultado de consulta), sin repetir el criterio de su sub-fase ni duplicarse entre hermanos. La regla quedó escrita en [[Convenciones]] §11.
- Roadmap y lienzos se han vuelto a sincronizar: los 125 nodos `.canvas` reproducen el contenido y el criterio afinados del roadmap.

## Verificación

- Wikilinks revisados: sin enlaces rotos nuevos; solo los placeholders de las plantillas y la guía.
- Tablas Markdown cuadradas y bloques de código cerrados.
- Sin código generado ni comandos de aplicación ejecutados: la Fase 1 sigue pendiente.

## Pendiente

- Ninguna: el tercer nivel ya cubre todas las sub-fases previstas; solo se añadirán filas nuevas si aparece trabajo no previsto.

## Relacionado

[[Diario de cambios]] · [[Roadmap]] · [[Convenciones]] · [[ADR-043 - Tres niveles de planificación]]
