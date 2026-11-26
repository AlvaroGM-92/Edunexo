---
tipo: entidad
estado: activo
fase: 1
actualizado: 2026-11-26
tags:
  - dominio
  - entidad
  - curso
  - multi-tenant
---

# Curso escolar

## Propósito

Identifica el periodo lectivo al que pertenecen matrículas, horarios y preparaciones. Es la dimensión temporal del histórico académico y permite saber qué curso está activo, cuáles están planificados y cuáles se han cerrado.

## Decisión de modelado

> [!success] Entidad ligera confirmada
> Se modela como **entidad** (tabla `curso_escolar`), no como valor textual repetido en cada tabla. Las matrículas, los horarios y las preparaciones referencian el curso mediante FK. Decisión registrada en [[ADR-008 - Curso escolar como entidad]].

## Campos

| Campo | Tipo | Obligatorio | Reglas |
| --- | --- | --- | --- |
| `id` | BIGINT | Sí | Clave primaria. |
| `mancomunidad_id` | BIGINT | Sí | FK a [[Mancomunidad]]; cada mancomunidad tiene sus propios cursos. |
| `codigo` | VARCHAR(9) | Sí | Único dentro de la mancomunidad; formato `YYYY-YYYY` (por ejemplo, `2026-2027`). |
| `fecha_inicio` | DATE | Sí | Inicio real del curso; por defecto el 1 de septiembre. |
| `fecha_fin` | DATE | Sí | Fin real del curso; por defecto el 31 de agosto del año siguiente. |
| `estado` | VARCHAR(20) | Sí | `PLANIFICACION`, `ACTIVO` o `CERRADO`. |
| `created_at` | DATETIME | Sí | Auditoría. |
| `updated_at` | DATETIME | Sí | Auditoría. |

## Relaciones

- **N:1 con [[Mancomunidad]]**.
- **1:N con [[Matrícula]]**.
- **1:N con [[Evaluación]]**.
- **1:N con [[Horario del profesor]]**.
- **1:N con [[Preparación de clase]]**.
- **1:N con [[Día no lectivo]]**.
- **1:N con [[Observación]]**.
- **1:N con [[Resumen de asistencia]]**.
- **1:N con [[Sesión de clase]]**.
- **1:N con [[Sustitución]]**.

## Reglas

- El código se compone de dos años consecutivos separados por guion: `2026-2027`.
- El curso empieza el **1 de septiembre** y termina el **31 de agosto** del año siguiente, salvo fechas excepcionales definidas por la administración.
- **Solo puede existir un curso `ACTIVO` por mancomunidad.** Se refuerza en base de datos con una columna generada que combina `mancomunidad_id` y `estado`, además de la validación en el servicio.
- Las matrículas, horarios, preparaciones, observaciones y días no lectivos solo pueden referenciar cursos de su misma mancomunidad.
- Transiciones permitidas: `PLANIFICACION` → `ACTIVO` → `CERRADO`. La reapertura de un curso cerrado es una acción administrativa excepcional.
- Los cursos `CERRADOS` bloquean las altas y ediciones de matrículas, horarios, franjas, preparaciones, observaciones, días no lectivos y sustituciones; la única escritura permitida es la corrección de asistencias de sesiones existentes ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- **Al cerrar un curso no se borra nada.** Las sesiones `PROGRAMADA` sin asistencia pasan a `CANCELADA` con motivo «Cierre del curso»; los horarios y las matrículas conservan su estado pero quedan congelados; las sesiones `ABIERTA` o `CERRADA` no se tocan. La única escritura permitida después es la corrección de asistencias de sesiones existentes ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- **La reapertura** solo la hace un administrador sobre un curso `CERRADO`, con motivo de 10–500 caracteres. Si hay otro curso `ACTIVO`, se cierra en la misma transacción. No reactiva las sesiones canceladas ni genera sesiones retroactivas.
- Activar un curso distinto cierra el anterior en la misma transacción con el mismo preflight.
- La copia de horarios al curso siguiente es una acción explícita y separada del cierre ([[ADR-023 - Copia de horario al curso siguiente]]).
- Las sustituciones pertenecen a un curso y no pueden salir de su rango de fechas ([[ADR-025 - Sustituciones y cambio de titular]]).
- No se borra físicamente un curso con datos asociados; se cierra.
- El curso activo se obtiene de la tabla, no se calcula en cada petición.
- Si no hay ningún curso activo, la aplicación muestra un error de configuración y la administración debe activar uno.
- El calendario de días no lectivos se define por curso y, opcionalmente, por centro; el generador de sesiones lo consulta antes de crear clases ([[ADR-017 - Cancelación de sesiones y días no lectivos]]).
- Crear un curso **no** carga festivos ni vacaciones: el calendario se registra después, a mano y por rango, con tipo `FESTIVO`, `VACACIONES`, `HUELGA` u `OTRO` ([[ADR-036 - Calendario con rangos, tipos y origen manual]]).
- Las observaciones y el resumen de asistencia se agrupan por curso; una observación debe tener una fecha dentro del curso ([[ADR-018 - Curso escolar en las observaciones]]).
- Las [[Evaluación|evaluaciones]] se definen por curso y la administración las configura con nombre, orden y fechas; todos los alumnos y asignaturas del curso comparten ese calendario ([[ADR-039 - Calificaciones por asignatura y escala configurable]]).
- En un curso `CERRADO` no se crean ni editan evaluaciones ni calificaciones; las existentes se conservan y solo se consultan.
- La zona horaria de referencia es `Europe/Madrid`.

## Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> PLANIFICACION: alta
    PLANIFICACION --> ACTIVO: activar
    ACTIVO --> CERRADO: cerrar con preflight
    CERRADO --> ACTIVO: reapertura excepcional (admin, con motivo)
    ACTIVO --> CERRADO: activar otro curso
```

## Impacto técnico

- Nueva tabla `curso_escolar` con `mancomunidad_id`.
- FKs `curso_escolar_id` en `matricula`, `horario_profesor`, `preparacion_clase`, `sesion_clase`, `observacion`, `dia_no_lectivo`, `evaluacion` y `resumen_asistencia`.
- Restricción de unicidad del curso activo **por mancomunidad** mediante columna generada.
- Migración inicial con la mancomunidad de ejemplo y el curso `2026-2027` en estado `ACTIVO` para poder arrancar.
- Pantalla de administración prevista para crear, activar y cerrar cursos.

### Contrato previsto

- El contrato de API previsto define `GET /cursos-escolares` (paginado con filtro `estado`), `GET /cursos-escolares/activo`, `POST /cursos-escolares`, `PUT /cursos-escolares/{id}`, `POST /cursos-escolares/{id}/activar`, `POST /cursos-escolares/{id}/cerrar` y `POST /cursos-escolares/{id}/reabrir` ([[API REST]] §4.2).
- El alta debe derivar `fechaInicio` y `fechaFin` del código cuando no se envían; `PUT` solo se admite en `PLANIFICACION` y exige `version`.
- Activar, cerrar y reabrir deben bloquear la fila de `mancomunidad` y la del curso para serializar las transiciones y garantizar un único `ACTIVO`.
- El preflight del cierre debe cancelar en la misma transacción las sesiones `PROGRAMADA` sin fila en `asistencia`, con motivo «Cierre del curso» y el actor que cierra; debe contar `sesionesCanceladas` y `horariosCongelados` (todos los `horario_profesor` del curso). No borra horarios, matrículas ni asistencias.
- La reapertura debe cerrar el curso que estuviera `ACTIVO` con el mismo preflight y no reactivar las sesiones canceladas.
- `cerrar` y `reabrir` deben exigir `Idempotency-Key`; la fila de `idempotencia` debe escribirse en la misma transacción y purgarse a las 24 horas ([[ADR-033 - Idempotencia de peticiones sensibles]]).
- Las tres transiciones deben auditarse en `auditoria_plataforma` como `ACTIVACION_CURSO`, `CIERRE_CURSO` y `REAPERTURA_CURSO`, con actor, mancomunidad, motivo y recuentos.

## Dudas

- ¿Se permite más de un curso en `PLANIFICACION`? Sí, para preparar el siguiente.
- ¿Se puede reabrir un curso cerrado? Solo la administración y de forma excepcional; queda registrado en la auditoría básica.
- ~~¿Qué ocurre con las matrículas al cerrar un curso?~~ **Resuelto: se conservan como histórico, quedan congeladas y dejan de ser editables; la asistencia de sesiones existentes sí se puede corregir.** Véase [[ADR-024 - Cierre y reapertura de curso escolar]].
- ~~¿Cómo se representan los festivos y vacaciones?~~ **Resuelto: con [[Día no lectivo]] por curso y centro opcional; el generador no crea sesiones y cancela las `PROGRAMADA` sin asistencia.** Véase [[ADR-017 - Cancelación de sesiones y días no lectivos]].
- ~~¿Qué pasa con las sesiones `PROGRAMADA` al cerrar?~~ **Resuelto: se cancelan con motivo «Cierre del curso»; no se reactivan al reabrir.** Véase [[ADR-024 - Cierre y reapertura de curso escolar]].
- ~~¿Se piden festivos y vacaciones al crear el curso?~~ **Resuelto: no; el curso solo define fechas y estado, y el calendario se registra aparte por rango y tipo.** Véase [[ADR-036 - Calendario con rangos, tipos y origen manual]].

## Relacionado

[[Mancomunidad]] · [[Multi-tenencia]] · [[Modelo de datos]] · [[Matrícula]] · [[Evaluación]] · [[Calificación]] · [[Horario del profesor]] · [[Preparación de clase]] · [[Sesión de clase]] · [[Día no lectivo]] · [[Ausencia del profesor]] · [[Observación]] · [[Resumen de asistencia]] · [[Sustitución]] · [[ADR-008 - Curso escolar como entidad]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-017 - Cancelación de sesiones y días no lectivos]] · [[ADR-036 - Calendario con rangos, tipos y origen manual]] · [[ADR-018 - Curso escolar en las observaciones]] · [[ADR-019 - Resumen de asistencia y purga anonimizada]] · [[ADR-023 - Copia de horario al curso siguiente]] · [[ADR-024 - Cierre y reapertura de curso escolar]] · [[Convenciones]]
