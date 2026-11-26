# AGENTS.md

> Instrucciones permanentes para cualquier agente que trabaje en este repositorio.
> Se cargan al abrir el proyecto. Las reglas específicas de la documentación están
> en [`docs/AGENTS.md`](docs/AGENTS.md).

## Qué es este proyecto

Aplicación de gestión de **mancomunidades de centros de enseñanza de cualquier
área** (música, danza, artes escénicas, idiomas, deportes u otras): centros,
profesorado, asignaturas, alumnos, instrumentos cuando el área los usa, horarios,
observaciones, asistencia y preparación de clases. Preparada para alojar varias
mancomunidades con identidad global de usuario y aislamiento por
`mancomunidad_id`.

Stack previsto: Java 21 + Spring Boot 4.1, Angular 22 + Angular Material,
MySQL 8.4 LTS, Flyway, JWT con refresh token y Docker Compose.

## Estado actual

- **Fase 0 cerrada el 2026-11-10.** Alcance, roles, requisitos, modelo de
  dominio, arquitectura, los 43 ADR y el sistema documental están definidos en
  `docs/`.
- **Fase 1 — Entorno y esqueleto — pendiente de inicio.** El resto del roadmap
  también está pendiente; consulta `docs/04 - Fases/Roadmap.md`.
- Todavía **no existe código**: no hay `backend/`, `frontend/`, `compose.yaml`,
  migraciones ni flujos de GitHub Actions. No des por ejecutados los comandos ni
  por creados los ficheros que la Fase 1 debe producir.
- No adelantes trabajo de fases futuras sin que se pida.

## La documentación es la fuente de verdad

El vault de Obsidian vive en `docs/`. Antes de tocar nada, lee en este orden:

1. `docs/00 - Inicio/Portada.md` — mapa del proyecto y decisiones clave.
2. `docs/04 - Fases/Roadmap.md` — orden de construcción y criterios de aceptación.
3. `docs/05 - Referencia/Convenciones.md` — nombres, estilo y estructura.
4. `docs/AGENTS.md` — cómo se edita el vault.

Si el código y la documentación discrepan, manda la documentación hasta que se
decida lo contrario; entonces se actualizan las dos en el mismo cambio.

## Comandos

No hay comandos de aplicación disponibles: las órdenes de arranque, tests,
migraciones y despliegue se documentarán en `README.md` cuando la Fase 1 cree
los proyectos. No inventes comandos ni crees proyectos que la fase no pida.

## CI/CD

El pipeline de integración y despliegue está previsto para la Fase 1: build y
tests de backend, validación de migraciones Flyway, formato, lint, tests y build
de frontend, construcción de imágenes Docker y publicación en GHCR por etiqueta
`v*`. Todavía no hay workflows versionados. Los secretos de aplicación y de
despliegue nunca se guardan en el repositorio.

## Reglas de trabajo

- Una fase es una porción vertical y desplegable. No adelantes trabajo de fases futuras.
- Primero se documenta el qué y el porqué; después se implementa.
- Cada decisión relevante se registra como ADR en `docs/03 - Arquitectura/Decisiones/`.
- No dupliques información: enlaza la nota que ya la contiene.
- Al terminar una sesión con cambios, crea la entrada con `docs/99 - Plantillas/Plantilla - Entrada de diario.md` en `docs/06 - Diario/Entradas/` y añade la fila en `docs/06 - Diario/Diario de cambios.md`.
- Idioma: dominio y documentación en español; sufijos técnicos en inglés.
- Toda consulta de negocio se filtrará por la mancomunidad activa. Un recurso de
  otra mancomunidad responderá `404`.
- La asignatura se crea en la mancomunidad y se asocia a uno o varios centros
  (`centroIds`); cada franja y cada sesión guardan su `centroId` de impartición,
  y la matrícula usa el centro del alumno sin columna nueva.
- Nada de secretos en el repositorio: `.env` está ignorado; usa `.env.example`.
- No reescribas historia de git, no hagas `push` ni crees repos remotos por tu cuenta.

## Qué no tocar

- `docs/.obsidian/`: configuración del vault. Se edita desde Obsidian, no a mano.
- `docs/.obsidian/workspace*.json` y `graph.json`: estado local, ignorados por git.
- `.gitignore`, `.gitattributes`: solo se cambian con motivo y explicándolo.

## Antes de dar algo por terminado

- Enlaces `[[...]]` resueltos y tablas Markdown bien formadas.
- Campo `actualizado` al día en cada nota tocada.
- `git status` limpio o solo con los cambios previstos.
- Si hay código: compila, tests en verde y migraciones Flyway válidas.

## Dónde mirar según la tarea

| Tarea | Carpeta |
| --- | --- |
| Alcance, roles y requisitos | `docs/01 - Proyecto/` |
| Entidades y reglas de dominio | `docs/02 - Dominio/` |
| Arquitectura, seguridad y ADRs | `docs/03 - Arquitectura/` |
| Fases, roadmap y criterios | `docs/04 - Fases/` |
| API, modelo de datos y convenciones | `docs/05 - Referencia/` |
| Historial de sesiones | `docs/06 - Diario/` |
