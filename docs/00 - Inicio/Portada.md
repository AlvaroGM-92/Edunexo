---
tipo: moc
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - moc
  - proyecto
---

# Gestión de Mancomunidad · Edunexo · Spring Boot + Angular

> [!info] Documentación viva
> Esta carpeta es la fuente de verdad del proyecto. Los requisitos, las decisiones y el progreso viven en notas enlazadas. El código se escribirá **después** de definir cada fase.

**Estado actual:** Fase 0 cerrada ✅ (2026-11-10) · **Fase 1 pendiente de inicio ⬜**; el resto del roadmap está pendiente. Todavía no existe código ni entorno desplegado.

## Ruta de lectura

1. [[Cómo usar esta documentación]] — normas del vault y flujo de trabajo.
2. [[Visión y alcance]] — qué construimos y qué queda fuera.
3. [[Roles y permisos]] — quién puede hacer qué.
4. [[Requisitos funcionales]] — el contrato de la v1.
5. [[Roadmap]] — el orden de construcción.

## Mapa del proyecto

| Área | Notas |
| --- | --- |
| **Definición** | [[Visión y alcance]] · [[Roles y permisos]] · [[Requisitos funcionales]] · [[Requisitos no funcionales]] · [[Privacidad y tratamiento de datos]] · [[Pendientes]] |
| **Producto** | [[Mapa de pantallas]] · [[Manual de usuario]] · [[Plan de pruebas manuales y datos de demo]] |
| **Dominio** | [[Modelo de dominio]] · [[Mancomunidad]] · [[Municipio]] · [[Usuario]] · [[UsuarioMancomunidad]] · [[Centro]] · [[Asignatura]] · [[Alumno]] · [[Instrumento]] · [[Matrícula]] · [[Horario del profesor]] · [[Historial de horario]] · [[Franja horaria]] · [[Sustitución]] · [[Sesión de clase]] · [[Asistencia]] · [[Historial de asistencia]] · [[Resumen de asistencia]] · [[Día no lectivo]] · [[Ausencia del profesor]] · [[Observación]] · [[Preparación de clase]] · [[Bloque de preparación]] · [[Solicitud de cambio de horario]] · [[Curso escolar]] |
| **Arquitectura** | [[Stack tecnológico]] · [[Arquitectura general]] · [[Multi-tenencia]] · [[Seguridad y autenticación]] · [[Control horario]] |
| **Decisiones** | Los 43 ADR: [[ADR-001 - Stack tecnológico]] · [[ADR-002 - Base de datos MySQL y Flyway]] · [[ADR-003 - JWT con refresh token]] · [[ADR-004 - Horario gestionado por el profesor]] · [[ADR-005 - Asistencia por sesión y lista masiva]] · [[ADR-006 - Documentación en Obsidian]] · [[ADR-007 - Historial de cambios de asistencia]] · [[ADR-008 - Curso escolar como entidad]] · [[ADR-009 - Multi-tenant con mancomunidad e identidad global]] · [[ADR-010 - Control horario diferido y PWA]] · [[ADR-011 - Recuperación de contraseña y correo transaccional]] · [[ADR-012 - Soporte de cuentas del superadministrador]] · [[ADR-013 - Generación automática de sesiones desde el horario]] · [[ADR-014 - Bloqueo temporal de cuentas por intentos fallidos]] · [[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]] · [[ADR-016 - Horario editable por profesor y administrador]] · [[ADR-017 - Cancelación de sesiones y días no lectivos]] · [[ADR-018 - Curso escolar en las observaciones]] · [[ADR-019 - Resumen de asistencia y purga anonimizada]] · [[ADR-020 - Borrado de franjas y conservación de sesiones]] · [[ADR-021 - Validación de conflictos de alumno]] · [[ADR-022 - Conflictos de profesor entre mancomunidades]] · [[ADR-023 - Copia de horario al curso siguiente]] · [[ADR-024 - Cierre y reapertura de curso escolar]] · [[ADR-025 - Sustituciones y cambio de titular]] · [[ADR-026 - Baja de alumno a mitad de curso]] · [[ADR-027 - MFA y riesgo aceptado del superadministrador]] · [[ADR-028 - Verificación y cambio de email]] · [[ADR-029 - Claves JWT, rotación y secretos]] · [[ADR-030 - Detección de reutilización de refresh tokens]] · [[ADR-031 - Límite de sesiones concurrentes y cierre global]] · [[ADR-032 - Rate limiting de extremos sensibles]] · [[ADR-033 - Idempotencia de peticiones sensibles]] · [[ADR-034 - Bootstrap del primer superadministrador]] · [[ADR-035 - Gestión de la clave de cifrado de copias]] · [[ADR-036 - Calendario con rangos, tipos y origen manual]] · [[ADR-037 - Ausencias del profesor y huelgas]] · [[ADR-038 - Contenido enriquecido en preparaciones de clase]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-040 - Municipio y color único por municipio]] · [[ADR-041 - Bloques de preparación y guardado incremental]] · [[ADR-042 - Asignatura en varios centros y centro por franja]] · [[ADR-043 - Tres niveles de planificación]] |
| **Planificación** | [[Roadmap]] · [[Fase 0 - Definición y documentación]] · [[Lienzos de fases]] |
| **Referencia** | [[Trazabilidad]] · [[Enumeraciones]] · [[Modelo de datos]] · [[API REST]] · [[Ejemplos de API]] · [[Convenciones]] · [[Copias de seguridad y exportación]] |
| **Seguimiento** | [[Diario de cambios]] · [[Pendientes]] |
| **Plantillas** | [[Plantilla - Fase]] · [[Plantilla - Entidad]] · [[Plantilla - ADR]] |

## Estado de las fases

| Fase                                       | Estado          |
| ------------------------------------------ | --------------- |
| 0 — Definición y documentación             | ✅ Cerrada (2026-11-10) |
| 1 — Entorno y esqueleto                    | ⬜ Pendiente     |
| 2 — Autenticación y seguridad base         | ⬜ Pendiente     |
| 3 — Usuarios, municipios y centros         | ⬜ Pendiente     |
| 4 — Asignaturas y profesorado              | ⬜ Pendiente     |
| 5 — Alumnos, instrumentos y matrículas     | ⬜ Pendiente     |
| 6 — Horarios y solicitudes                 | ⬜ Pendiente     |
| 7 — Panel del profesor                     | ⬜ Pendiente     |
| 8 — Observaciones, asistencia y calendario | ⬜ Pendiente     |
| 9 — Preparación de clases                  | ⬜ Pendiente     |
| 10 — Calidad, pruebas y despliegue         | ⬜ Pendiente     |
| 11 — Panel de plataforma                   | ⬜ Pendiente     |
| 12 — Control horario                       | ⬜ Pendiente     |
| 13 — PWA y modo sin conexión               | ⬜ Pendiente     |

## Decisiones clave ya tomadas

- **Proyecto nuevo desde cero.** No se reutiliza el código ni los datos del proyecto PHP anterior.
- **Backend:** Java 21 + Spring Boot 4.1 + Maven.
- **Frontend:** Angular 22 + Angular Material.
- **Base de datos:** MySQL 8.4 LTS + Flyway.
- **Autenticación:** JWT de acceso + refresh token rotatorio; recuperación de contraseña por enlace de un solo uso, cambio obligatorio tras una contraseña temporal y bloqueo temporal tras 5 fallos por cuenta o 20 por IP.
- **Seguridad de sesión:** access tokens RS256 con `kid` y JWKS, rotación de clave, familias de refresh con detección de reutilización, `tokenVersion` para revocación rápida, máximo de 5 sesiones, cierre global y rate limiting con `429` y `Retry-After` (`limite_peticion` en MySQL); la idempotencia de las acciones sensibles se aplicará en las rutas críticas previstas en el roadmap. La MFA queda fuera de la v1 como riesgo aceptado con revisión antes de producción ([[ADR-027 - MFA y riesgo aceptado del superadministrador]] · [[ADR-029 - Claves JWT, rotación y secretos]] · [[ADR-030 - Detección de reutilización de refresh tokens]] · [[ADR-031 - Límite de sesiones concurrentes y cierre global]] · [[ADR-032 - Rate limiting de extremos sensibles]] · [[ADR-033 - Idempotencia de peticiones sensibles]]).
- **Cuentas y email:** la recuperación exige email verificado; el alta envía una verificación de 24 horas y el cambio de dirección exige confirmar la nueva. El administrador de mancomunidad no puede cambiar emails; solo el titular o el soporte, con doble confirmación ([[ADR-028 - Verificación y cambio de email]]). El primer superadministrador se crea por comando de bootstrap, sin contraseña sembrada ([[ADR-034 - Bootstrap del primer superadministrador]]).
- **Horario:** el profesor titular y el administrador pueden construir y finalizar el horario de un profesor mientras está en `BORRADOR`, para cubrir las dos formas de trabajar de las mancomunidades. Tras finalizarlo, los cambios se solicitan o se abren con motivo y auditoría; nadie edita franjas finalizadas. Hay rejilla por profesor (editable en borrador) y por grupo (solo lectura, con todas las franjas del grupo). Se valida el conflicto de alumno entre grupos solo en el centro del alumno; los solapamientos de profesor entre mancomunidades no se comprueban en la v1 ([[ADR-021 - Validación de conflictos de alumno]] · [[ADR-022 - Conflictos de profesor entre mancomunidades]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]).
- **Asistencia:** lista masiva por sesión de clase, editable siempre, con historial inmutable visible solo para administración; las sesiones del día se generan desde el horario y quedan pendientes si no se pasa lista. Una clase no impartida se cancela con motivo y autor, y los festivos se registran como días no lectivos. Se conserva mientras la matrícula está activa y 2 años desde la baja; después solo quedan contadores anonimizados ([[ADR-017 - Cancelación de sesiones y días no lectivos]] · [[ADR-019 - Resumen de asistencia y purga anonimizada]]).
- **Calendario y ausencias:** los días no lectivos tienen tipo (`FESTIVO`, `VACACIONES`, `HUELGA`, `OTRO`) y se dan de alta o baja por fecha o rango; se registran a mano, sin importar calendarios oficiales, y el municipio del centro es informativo ([[ADR-036 - Calendario con rangos, tipos y origen manual]]). El profesor solicita asuntos propios y otras ausencias; la administración las resuelve con respuesta y las sesiones afectadas se cubren con sustitución o cancelación. La huelga total es un día no lectivo de tipo `HUELGA` y la parcial una ausencia de tipo `HUELGA` ([[ADR-037 - Ausencias del profesor y huelgas]]).
- **Municipios y color:** el municipio es una entidad propia con nombre y color únicos dentro de la mancomunidad; el centro se adscribe a un municipio y el color se resuelve por franja (`Franja → Centro → Municipio`) y se muestra siempre junto al nombre, para visualizar los desplazamientos del profesorado. No se validan tiempos de viaje ([[ADR-040 - Municipio y color único por municipio]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]).
- **Asignaturas y centros:** la asignatura se crea en la mancomunidad y se asocia a uno o varios centros activos (`centroIds`); el alta exige al menos uno y no se retira un centro con franjas o matrículas activas de ese centro. Cada franja y cada sesión guardan el `centroId` de impartición y la matrícula usa el centro del alumno sin columna nueva ([[ADR-042 - Asignatura en varios centros y centro por franja]]).
- **Preparaciones:** la preparación es una cabecera y el contenido vive en bloques ordenados de `1` a `N`; cada bloque se autoguarda y el guardado completo es la red de seguridad, con `version` en cabecera y bloque ([[ADR-041 - Bloques de preparación y guardado incremental]]).
- **Franja:** sin duración mínima; máximo opcional por mancomunidad, nulo = sin máximo.
- **Curso escolar:** entidad ligera con un único curso activo **por mancomunidad**. Al cerrar no se borra nada: se cancelan las sesiones `PROGRAMADA` sin asistencia, se congelan horarios y matrículas y solo se puede corregir la asistencia existente; la reapertura es administrativa, con motivo, y no resucita sesiones canceladas ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- **Copia y sustituciones:** el horario se puede copiar explícitamente al curso siguiente a `BORRADOR`, omitiendo franjas no válidas y sin arrastrar sesiones ([[ADR-023 - Copia de horario al curso siguiente]]). Un cambio de titular se modela como sustitución por asignatura y periodo; no cambia el horario y solo reasigna las sesiones del periodo ([[ADR-025 - Sustituciones y cambio de titular]]).
- **Baja de alumno:** la matrícula pasa a `BAJA` sin borrar asistencias ni historial; el alumno sale de las listas futuras y la reactivación lo devuelve a ellas ([[ADR-026 - Baja de alumno a mitad de curso]]).
- **Multi-tenencia:** base de datos compartida con `mancomunidad_id`, identidad global de usuario y selector de mancomunidad al iniciar sesión. El código de la mancomunidad es inmutable, no se reutiliza y no decide el tenant.
- **Áreas de enseñanza:** mancomunidad y asignatura tienen un tipo de una lista cerrada e informativa; la mancomunidad puede mezclar áreas y solo las asignaturas musicales instrumentales activan el módulo de instrumentos, que se oculta sin borrar datos si no se usa ([[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]]).
- **Aislamiento:** FKs simples y validación de la misma mancomunidad en el servicio, que se cubrirá con tests de dos tenants.
- **Concurrencia:** `version` en las entidades editables; una versión desactualizada devuelve `409`.
- **Copias:** `mysqldump` diario cifrado, 30 días + 12 mensuales, sin binlogs; restauración trimestral en staging y exportación por script filtrado por tenant.
- **Plataforma:** rol `SUPERADMIN` para crear, suspender y reactivar mancomunidades y para dar soporte a cuentas de cualquier mancomunidad, sin acceso a datos académicos.
- **Administración:** lectura global sobre observaciones, asistencias y preparaciones **dentro de su mancomunidad**; construye el horario de cualquier profesor en `BORRADOR` y lo reabre con motivo, pero no edita un horario finalizado.
- **Aula:** texto libre en la franja, no catálogo.
- **Control horario:** fichaje con hora del servidor, auditoría y distribución como PWA, en Fases 12–13.
- **Idioma del dominio:** español en código, base de datos y API; sufijos técnicos en inglés.
- **Planificación:** fase → sub-fase → sub-sub-fase (`N`, `N.M`, `N.M.K`), con una única tabla por fase; el tercer nivel no se renumera y el roadmap ya lo aplica a todas las sub-fases ([[ADR-043 - Tres niveles de planificación]]).

## Principios de trabajo

> [!tip] Cómo avanzamos
> - Una fase = una porción vertical y desplegable.
> - Primero se documenta el qué y el porqué; después se implementa.
> - Cada decisión relevante se registra como ADR.
> - Al terminar cada sesión se crea una entrada y se actualiza el índice [[Diario de cambios]].
> - No se duplica información: se enlaza la nota que ya la contiene.
