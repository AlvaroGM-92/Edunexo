---
tipo: entidad
estado: activo
fase: 1
actualizado: 2026-11-26
tags:
  - dominio
  - entidad
  - multi-tenant
---

# Asignatura

## Propósito

Materia creada a nivel de mancomunidad, con un nivel y un grupo, que se imparte en uno o varios centros a través de `asignatura_centro`. Es la unidad a la que se matriculan los alumnos y a la que se asocian profesores y franjas horarias. Su tipo puede ser de música, danza, artes escénicas, idiomas, deportes u otro, con independencia del tipo de la mancomunidad.

## Campos

| Campo | Tipo | Obligatorio | Reglas |
| --- | --- | --- | --- |
| `id` | BIGINT | Sí | Clave primaria. |
| `mancomunidad_id` | BIGINT | Sí | FK a [[Mancomunidad]]; tenant de la asignatura. |
| `nombre` | VARCHAR(150) | Sí | Ej. «Lenguaje musical» o «Inglés B2». |
| `curso` | VARCHAR(50) | Sí | Nivel educativo. |
| `grupo` | VARCHAR(20) | Sí | Ej. «A», «B». |
| `tipo` | VARCHAR(30) | Sí | `MUSICA`, `DANZA`, `ARTES_ESCENICAS`, `IDIOMAS`, `DEPORTES` u `OTRO`; no depende del tipo de la mancomunidad. |
| `escala_calificacion` | VARCHAR(20) | Sí | `NUMERICA` o `ALFANUMERICA`; por defecto `NUMERICA`. |
| `nota_minima` | DECIMAL(4,2) | No | Solo numérica; por defecto `0`. |
| `nota_maxima` | DECIMAL(4,2) | No | Solo numérica; por defecto `10`; debe ser mayor que `nota_minima`. |
| `nota_aprobado` | DECIMAL(4,2) | No | Solo numérica; por defecto `5`; dentro del rango. |
| `decimales` | TINYINT | No | Solo numérica; `0`, `1` o `2`; por defecto `2`. |
| `requiere_instrumento` | BOOLEAN | Sí | Por defecto `false`; solo puede ser `true` si `tipo = MUSICA`. |
| `activo` | BOOLEAN | Sí | Por defecto `true`. |
| `created_at` | DATETIME | Sí | Auditoría. |
| `updated_at` | DATETIME | Sí | Auditoría. |

## Relaciones

- **N:1 con [[Mancomunidad]]**.
- **N:M con [[Centro]]** a través de `asignatura_centro`: los centros donde se imparte la asignatura.
- **N:M con [[Usuario]]** (profesores) a través de `asignatura_profesor`.
- **1:N con [[Matrícula]]**.
- **1:N con [[Opción de calificación]]**.
- **1:N con [[Calificación]]** (a través de sus matrículas).
- **1:N con [[Franja horaria]]**.
- **1:N con [[Preparación de clase]]**.
- **1:N con [[Sustitución]]**.

## Reglas

- El duplicado se valida por `mancomunidad + nombre + curso + grupo`, sin centro.
- El alta requiere al menos un centro; todos los centros asociados deben estar activos y pertenecer a la misma mancomunidad que la asignatura (`asignatura_centro`).
- No se puede retirar un centro de una asignatura si hay franjas en ese centro o matrículas `ACTIVAS` de alumnos de ese centro.
- En el listado de asignaturas, cada centro devuelto incluye su municipio `{id, nombre, color}`; el color se resuelve al leer y no se guarda en la asignatura.
- Solo los usuarios con una pertenencia activa `PROFESOR` en esa mancomunidad pueden asignarse a la asignatura.
- No se puede desactivar una asignatura con matrículas activas.
- Un profesor solo puede crear franjas y preparaciones de asignaturas que imparte.
- Una asignatura inactiva conserva su histórico y no se ofrece para nuevas matrículas.
- El `tipo` de la asignatura es obligatorio y se elige de la lista cerrada compartida con la mancomunidad.
- `requiere_instrumento` solo puede ser `true` cuando `tipo = MUSICA`; una asignatura musical no instrumental, como «Lenguaje musical» o «Coro», lo deja en `false`.
- El módulo de instrumentos de la mancomunidad se activa si existe al menos una asignatura activa con `requiere_instrumento = true`; si no, se oculta en la interfaz y la API rechaza operaciones de instrumentos con `422` ([[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]]).
- Activar o desactivar una asignatura instrumental puede cambiar la visibilidad del módulo; el frontend debe refrescar `GET /configuracion`.
- Una asignatura puede tener sustituciones puntuales de su profesor titular, con periodo y motivo; la sustitución no cambia la titularidad ni el horario ([[ADR-025 - Sustituciones y cambio de titular]]).
- No se puede crear una sustitución para una asignatura inactiva ni para un curso cerrado.
- `escala_calificacion` se elige al crear la asignatura y se puede editar mientras no tenga calificaciones; después queda bloqueada ([[ADR-039 - Calificaciones por asignatura y escala configurable]]).
- Si la escala es `NUMERICA`, `nota_minima`, `nota_maxima`, `nota_aprobado` y `decimales` deben ser coherentes; el servicio valida el rango y los decimales.
- Si la escala es `ALFANUMERICA`, la asignatura debe tener entre 2 y 20 [[Opción de calificación]] activas y al menos una marcada como aprobada.
- Las opciones alfanuméricas no se comparten entre asignaturas: se definen o copian al crear cada una.

## Dudas

- ~~¿Un profesor puede impartir una asignatura en varios centros?~~ **Resuelto: sí; una misma asignatura puede asociarse a varios centros mediante `asignatura_centro` y el profesor la imparte en los centros donde tiene franjas.** Véase [[ADR-042 - Asignatura en varios centros y centro por franja]].
- ¿El «curso» es el nivel (1º, 2º) o el curso escolar? Aquí es el **nivel**; el curso escolar se referencia desde matrículas, horarios y preparaciones.
- ~~¿El tipo de la mancomunidad condiciona el de la asignatura?~~ **Resuelto: no; cada asignatura elige el suyo y la mancomunidad puede mezclar áreas.**
- ~~¿La escala de calificación es por alumno o por asignatura?~~ **Resuelto: por asignatura; todos los alumnos del grupo comparten escala y opciones.** Véase [[ADR-039 - Calificaciones por asignatura y escala configurable]].

## Relacionado

[[Mancomunidad]] · [[Multi-tenencia]] · [[Centro]] · [[Usuario]] · [[Matrícula]] · [[Opción de calificación]] · [[Calificación]] · [[Franja horaria]] · [[Instrumento]] · [[Sustitución]] · [[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]] · [[ADR-025 - Sustituciones y cambio de titular]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-042 - Asignatura en varios centros y centro por franja]] · [[Modelo de datos]]
