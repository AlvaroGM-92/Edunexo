---
tipo: documento
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - fases
  - lienzo
  - planificacion
---

# Lienzos de fases

> [!info] Para qué sirve
> Índice de los lienzos (`.canvas`) de las 13 fases. Cada lienzo muestra la fase, su contenido, su criterio de aceptación y las sub-fases y sub-sub-fases `N.M.K` conectadas. Las 13 fases figuran como pendientes: el estado se sigue en el [[Roadmap]], no en el lienzo. Se abren desde Obsidian haciendo clic en el enlace.

## Lienzos

| Fase | Lienzo |
| --- | --- |
| 1 — Entorno y esqueleto | [Fase 1 - Entorno y esqueleto](Lienzos/Fase%201%20-%20Entorno%20y%20esqueleto.canvas) |
| 2 — Autenticación y seguridad base | [Fase 2 - Autenticacion y seguridad base](Lienzos/Fase%202%20-%20Autenticacion%20y%20seguridad%20base.canvas) |
| 3 — Usuarios, municipios y centros | [Fase 3 - Usuarios y centros](Lienzos/Fase%203%20-%20Usuarios%20y%20centros.canvas) |
| 4 — Asignaturas y profesorado | [Fase 4 - Asignaturas y profesorado](Lienzos/Fase%204%20-%20Asignaturas%20y%20profesorado.canvas) |
| 5 — Alumnos, instrumentos y matrículas | [Fase 5 - Alumnos, instrumentos y matriculas](Lienzos/Fase%205%20-%20Alumnos,%20instrumentos%20y%20matriculas.canvas) |
| 6 — Horarios y solicitudes | [Fase 6 - Horarios y solicitudes](Lienzos/Fase%206%20-%20Horarios%20y%20solicitudes.canvas) |
| 7 — Panel del profesor | [Fase 7 - Panel del profesor](Lienzos/Fase%207%20-%20Panel%20del%20profesor.canvas) |
| 8 — Observaciones, asistencia y calendario | [Fase 8 - Observaciones, asistencia y calendario](Lienzos/Fase%208%20-%20Observaciones,%20asistencia%20y%20calendario.canvas) |
| 9 — Preparación de clases | [Fase 9 - Preparacion de clases](Lienzos/Fase%209%20-%20Preparacion%20de%20clases.canvas) |
| 10 — Calidad, pruebas y despliegue | [Fase 10 - Calidad, pruebas y despliegue](Lienzos/Fase%2010%20-%20Calidad,%20pruebas%20y%20despliegue.canvas) |
| 11 — Panel de plataforma | [Fase 11 - Panel de plataforma](Lienzos/Fase%2011%20-%20Panel%20de%20plataforma.canvas) |
| 12 — Control horario | [Fase 12 - Control horario](Lienzos/Fase%2012%20-%20Control%20horario.canvas) |
| 13 — PWA y modo sin conexión | [Fase 13 - PWA y modo sin conexion](Lienzos/Fase%2013%20-%20PWA%20y%20modo%20sin%20conexion.canvas) |

## Cómo se usan

- Cada lienzo es independiente y se puede abrir, mover y editar en Obsidian.
- Las aristas conectan la fase con su contenido y su criterio, y cada sub-fase con sus sub-sub-fases; el contenido, el criterio y la numeración salen del [[Roadmap]].
- Las 54 sub-fases tienen sub-sub-fases `N.M.K` (125 en total), según [[ADR-043 - Tres niveles de planificación]].
- Si cambia una sub-fase o una sub-sub-fase, se actualizan el lienzo correspondiente y el [[Roadmap]].

## Relacionado

[[Roadmap]] · [[Fase 0 - Definición y documentación]] · [[Convenciones]] · [[ADR-043 - Tres niveles de planificación]]
