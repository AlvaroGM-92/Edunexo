# Gestión de Mancomunidad · Spring Boot + Angular

Aplicación web prevista para gestionar mancomunidades de centros de enseñanza de
cualquier área —música, danza, artes escénicas, idiomas, deportes u otras—:
centros, profesorado, asignaturas, alumnos, instrumentos cuando el área los usa,
horarios, observaciones, asistencia y preparación de clases. Preparada para
alojar varias mancomunidades con identidad global de usuario y aislamiento por
`mancomunidad_id`.

> [!note] Estado
> **Fase 0 cerrada el 2026-11-10.** Alcance, roles, requisitos, modelo de
> dominio, arquitectura y decisiones están definidos en `docs/`. **Fase 1 —
> Entorno y esqueleto — pendiente de inicio**; el resto del roadmap también está
> pendiente. Todavía no hay código ni entorno desplegado.
>
> El modelo previsto crea la asignatura en la mancomunidad y la asocia a uno o
> varios centros (`centroIds`); cada franja y sesión guardan el centro donde se
> imparte (`centroId`), sin columna de centro en la asignatura. La decisión está
> en [ADR-042](docs/03%20-%20Arquitectura/Decisiones/ADR-042%20-%20Asignatura%20en%20varios%20centros%20y%20centro%20por%20franja.md).

## Documentación

Toda la documentación está en el vault de Obsidian:

```text
docs/
├── 00 - Inicio/          Portada, guía y glosario
├── 01 - Proyecto/        Visión, roles, requisitos
├── 02 - Dominio/         Modelo y entidades
├── 03 - Arquitectura/    Stack, arquitectura, seguridad y ADRs
├── 04 - Fases/           Roadmap, notas de fase y lienzos
├── 05 - Referencia/      Modelo de datos, API y convenciones
├── 06 - Diario/          Registro de sesiones
├── 99 - Adjuntos/        Imágenes y ficheros incrustados
└── 99 - Plantillas/      Patrones de documentación
```

Abre `docs/` como vault de Obsidian o empieza por
[`docs/00 - Inicio/Portada.md`](docs/00%20-%20Inicio/Portada.md). El orden de
construcción y los criterios de aceptación están en
[`docs/04 - Fases/Roadmap.md`](docs/04%20-%20Fases/Roadmap.md).

> [!tip] El vault es `docs/`, no la raíz
> Así Obsidian no indexará el código ni `node_modules`, y la configuración del
> vault (`.obsidian`) viajará junto a la documentación.

## Stack decidido

| Capa | Tecnología |
| --- | --- |
| Backend | Java 21 + Spring Boot 4.1 + Maven |
| Frontend | Angular 22 + Angular Material + SCSS |
| Base de datos | MySQL 8.4 LTS + Flyway |
| Autenticación | JWT de acceso + refresh token rotatorio; identidad global y selector de mancomunidad; recuperación por enlace de un solo uso y cambio obligatorio tras una contraseña temporal |
| Multi-tenencia | Base compartida con `mancomunidad_id`; roles por mancomunidad y plataforma `SUPERADMIN` con soporte de cuentas; tipo de mancomunidad informativo y módulo de instrumentos opcional por asignatura |
| Correo | SMTP con Spring Mail; Mailpit en desarrollo y proveedor con SPF/DKIM en producción |
| Entorno | Docker Compose |
| CI/CD | GitHub Actions; imágenes Docker en GHCR por etiqueta `v*` |

Las decisiones y su motivación están en `docs/03 - Arquitectura/Decisiones/` (43 ADR).

## Estructura prevista

```text
SpringbootAngular/
├── .github/workflows/  CI y CD
├── AGENTS.md           Instrucciones para agentes de código
├── docs/               Vault de Obsidian (abrir esta carpeta como vault)
├── .env.example        Plantilla de variables locales (`.env` no se versiona)
├── backend/            API Spring Boot (Fase 1)
├── frontend/           SPA Angular 22 (Fase 1)
├── compose.yaml        MySQL 8.4 y Mailpit de desarrollo (Fase 1)
├── compose.prod.yaml   MySQL, backend y frontend de producción (Fase 10)
└── README.md
```

Los directorios `backend/` y `frontend/`, los ficheros Compose y los workflows
se crearán en las fases indicadas. No los des por existentes.

## Arranque y pruebas

Pendiente de la Fase 1. Cuando esté terminada, el entorno local constará de MySQL
8.4 y Mailpit en Docker, la API Spring Boot con Flyway y la SPA Angular con proxy
hacia `/api` y `/actuator`; el arranque y las credenciales de demo se documentarán
aquí junto con los comandos reales. Hoy no hay comandos de aplicación que ejecutar.

## Calidad y CI

Previsto para la Fase 1: un pipeline de GitHub Actions con build y tests de
backend, validación de migraciones Flyway sobre MySQL efímero, formato, lint,
tests y build de frontend, y construcción de las imágenes Docker sin publicar.
La publicación en GHCR y el despliegue llegarán con el pipeline de CD. La rama
`main` se protegerá con PR obligatorio y los checks del pipeline como requeridos.

## Producción

Previsto para la Fase 10: imágenes publicadas en GHCR por etiqueta `v*`, stack de
producción con MySQL, backend y nginx como proxy, sin seed de demo, con copias
cifradas y proceso de purga por retención. El despliegue automático será opcional
y se activará con `DEPLOY_ENABLED=true` y sus secretos, nunca versionados.

## Siguiente paso

**Fase 1 — Entorno y esqueleto.** Cinco sub-fases previstas, cada una desglosada en sub-sub-fases `1.M.K`: esqueleto de backend
con perfiles `dev` y `test` y health check; `compose.yaml` con MySQL y esquema
inicial; `TenantContext` y aislamiento base; Angular 22 con proxy y home de
estado; y pipeline de GitHub Actions. El detalle y los criterios de aceptación
están en el [roadmap](docs/04%20-%20Fases/Roadmap.md).

Las decisiones y el progreso se registran en el
[diario](docs/06%20-%20Diario/Diario%20de%20cambios.md).
