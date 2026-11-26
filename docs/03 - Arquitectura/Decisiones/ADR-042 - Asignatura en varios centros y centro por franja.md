---
tipo: adr
estado: aceptada
fecha: 2026-11-26
actualizado: 2026-11-26
tags:
  - adr
  - dominio
  - asignaturas
  - centros
  - horarios
  - multi-tenant
---

# ADR-042 — Asignatura en varios centros y centro por franja

## Contexto

El modelo inicial hacía colgar [[Asignatura]] de un único [[Centro]] mediante `asignatura.centro_id`. Eso obligaba a crear una asignatura distinta por centro para impartir la misma materia, y hacía que el centro fuera una propiedad de la asignatura. El usuario ha indicado que la relación estaba al revés: la asignatura es una materia de la mancomunidad y **puede darse en varios centros**.

Ese `centro_id` sostenía además cuatro reglas que dependían de un centro único: el color del municipio (`Asignatura → Centro → Municipio`, [[ADR-040 - Municipio y color único por municipio]]), el solape del grupo, el ámbito de los [[Día no lectivo|días no lectivos]] y la validación de la matrícula del alumno. Si una asignatura tiene varios centros, el centro concreto debe vivir en la clase que se imparte: la [[Franja horaria]] y la [[Sesión de clase]].

## Decisión

- `Asignatura` **pierde `centro_id`**. Se crea a nivel de mancomunidad y se asocia a uno o varios centros activos de esa mancomunidad mediante la tabla N:M `asignatura_centro` (`mancomunidad_id`, `asignatura_id`, `centro_id`, `created_at`). El alta exige al menos un centro.
- La unicidad de la asignatura pasa a ser `UNIQUE (mancomunidad_id, nombre, curso, grupo)`: ya no se admiten asignaturas repetidas por centro, porque los centros son una propiedad de una única asignatura.
- No se puede retirar un centro de una asignatura si existen franjas en ese centro o matrículas `ACTIVAS` de alumnos de ese centro; la operación responde `409`. Conservar el centro es obligatorio mientras haya clase o matrícula que dependa de él.
- `franja_horaria` gana `centro_id` obligatorio: es el centro donde se imparte esa franja y debe estar entre los centros de la asignatura. `sesion_clase` gana `centro_id` obligatorio: se hereda de la franja en las sesiones generadas y se indica expresamente en las puntuales.
- El `centro_id` de la sesión forma parte de la instantánea de la clase junto a curso, asignatura, profesor, fecha y horas ([[ADR-020 - Borrado de franjas y conservación de sesiones]]): no cambia aunque se borre la franja o se retiren centros de la asignatura.
- El color del municipio se obtiene por **`Franja → Centro → Municipio`** en horarios y sesiones; en los listados de asignaturas cada centro devuelto incluye su municipio `{ id, nombre, color }`. El color sigue sin copiarse en la franja ni en la asignatura y siempre va acompañado del nombre ([[ADR-040 - Municipio y color único por municipio]]).
- El conflicto de grupo se calcula con `centro_id` de la franja + curso escolar + curso + grupo. El conflicto de alumno ([[ADR-021 - Validación de conflictos de alumno]]) solo se evalúa entre franjas del centro del alumno (`alumno.centro_id = franja.centro_id`) con matrícula `ACTIVA` en la asignatura.
- El generador omite las franjas cuya fecha y centro estén cubiertos por un día no lectivo global o de ese centro, sin necesidad de inferir el centro desde la asignatura ([[ADR-017 - Cancelación de sesiones y días no lectivos]]).
- Una [[Matrícula]] no gana columna de centro: se matricula al alumno en una asignatura activa cuyos centros incluyen el suyo. La unicidad de matrícula sigue siendo alumno + asignatura + curso.
- La API sustituye `centroId` por `centroIds` en el alta y edición de asignaturas; las respuestas incluyen `centros`, y las peticiones de franjas y sesiones llevan `centroId`.

## Consecuencias

### Positivas

- Una misma materia se oferta en varios centros sin duplicar su configuración de escala, opciones, tipo o profesorado.
- El horario y las sesiones saben dónde se imparte cada clase, con independencia de cuántos centros tenga la asignatura.
- Los conflictos de grupo, los días no lectivos locales y el color del municipio se resuelven con el centro de la franja, sin ambigüedad.
- Quitar un centro de una asignatura no altera el histórico de las sesiones ya generadas.

### Negativas / compromisos

- Hay una tabla de asociación más, una columna nueva en franja y otra en sesión, y el alta de asignatura exige elegir centros.
- La edición de centros debe comprobar franjas y matrículas antes de retirar uno; no es una operación puramente decorativa.
- La rejilla por grupo y el selector de asignaturas necesitan el centro para distinguir grupos con el mismo nombre en centros distintos.
- Sustituye parcialmente a ADR-040 en lo referido a la relación asignatura–centro; el resto de esa decisión sigue vigente.

## Alternativas consideradas

| Alternativa | Motivo de descarte |
| --- | --- |
| Mantener `asignatura.centro_id` y crear una asignatura por centro | Es precisamente el modelo que se corrige: duplica configuración y profesorado para una misma materia. |
| Centro principal en `asignatura` más centros secundarios | Mantiene una relación asimétrica y obliga a tratar el centro principal de forma distinta en cada consulta. |
| Inferir el centro solo del filtro de la consulta | Una asignatura en dos centros no se puede distinguir en el horario, las sesiones ni los días no lectivos. |
| Guardar el municipio o su color en la franja | Rompe ADR-040: el color se recalcula al leer y nunca se copia. |

## Relacionado

[[Asignatura]] · [[Centro]] · [[Franja horaria]] · [[Sesión de clase]] · [[Matrícula]] · [[Municipio]] · [[Modelo de dominio]] · [[Modelo de datos]] · [[API REST]] · [[ADR-017 - Cancelación de sesiones y días no lectivos]] · [[ADR-020 - Borrado de franjas y conservación de sesiones]] · [[ADR-021 - Validación de conflictos de alumno]] · [[ADR-040 - Municipio y color único por municipio]]
