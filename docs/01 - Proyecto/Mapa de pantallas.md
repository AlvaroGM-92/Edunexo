---
tipo: documento
estado: borrador
fase: 1
actualizado: 2026-11-26
tags:
  - proyecto
  - ux
  - pantallas
---

# Mapa de pantallas

> [!info] Alcance
> Inventario de las pantallas principales por rol. Los wireframes detallados se añadirán en la Fase 1. Las rutas son orientativas y se ajustarán al implementar.

## 1. Sin autenticar

| Pantalla | Ruta | Descripción |
| --- | --- | --- |
| Login | `/login` | Email y contraseña; enlace a recuperación. |
| Recuperación | `/recuperar` | Solicitud con email; siempre responde igual. |
| Restablecer contraseña | `/restablecer` | Token en la URL, nueva contraseña. |
| Verificar email | `/verificar-email` | Confirma alta o cambio de dirección. |

## 2. Selector de mancomunidad

| Pantalla | Ruta | Descripción |
| --- | --- | --- |
| Selector | `/seleccionar-mancomunidad` | Lista de pertenencias y opción Plataforma; token de selección. |

## 3. Plataforma (solo `SUPERADMIN`)

| Pantalla | Ruta | Descripción |
| --- | --- | --- |
| Mancomunidades | `/plataforma/mancomunidades` | Listado con métricas bajo demanda, alta y edición. |
| Detalle de mancomunidad | `/plataforma/mancomunidades/:id` | Detalle, suspensión/reactivación. |
| Cuentas | `/plataforma/usuarios` | Búsqueda global y soporte de cuentas. |
| Detalle de cuenta | `/plataforma/usuarios/:id` | Pertenencias, reset, desbloqueo, cambio de rol. |
| Auditoría | `/plataforma/auditoria` | Filtros por actor, afectado, acción y fechas. |
| Bootstrap | (comando, sin pantalla) | Alta del primer superadministrador. |

## 4. Profesor

| Pantalla | Ruta | Descripción |
| --- | --- | --- |
| Inicio | `/profesor` | Resumen: mis asignaturas, próximas sesiones, solicitudes pendientes. |
| Mis asignaturas | `/profesor/asignaturas` | Listado con enlace a la ficha. |
| Mis alumnos | `/profesor/alumnos` | Alumnos con matrícula activa en sus asignaturas, con filtros por texto y asignatura. |
| Mis sustituciones | `/profesor/sustituciones` | Sustituciones propias como titular o sustituto, con estado y motivo. |
| Horario (rejilla) | `/profesor/horario` | Rejilla editable en `BORRADOR`, solo lectura en `FINALIZADO`; cada franja elige su centro entre los centros de la asignatura. |
| Sesión de clase | `/profesor/sesiones/:id` | Lista de asistencia editable. |
| Observaciones | `/profesor/observaciones` | Registro y consulta propias. |
| Cuaderno de notas | `/profesor/cuaderno` | Notas por asignatura y evaluación, numéricas o alfanuméricas, con guardado por lote. |
| Preparación | `/profesor/preparaciones` | Planificación de clases por bloques ordenados, con autoguardado y guardado completo. |
| Solicitudes | `/profesor/solicitudes` | Crear y consultar el estado (con contador de resueltas). |
| Mis ausencias | `/profesor/ausencias` | Solicitar asuntos propios u otras ausencias y consultar su estado. |
| Mi historial de asistencia | (no visible) | El profesor no consulta el historial de asistencia. |

## 5. Administrador

| Pantalla | Ruta | Descripción |
| --- | --- | --- |
| Inicio | `/admin` | Resumen de la mancomunidad. |
| Usuarios | `/admin/usuarios` | CRUD de usuarios y pertenencias. |
| Municipios | `/admin/municipios` | CRUD de municipios con nombre y color único, y desactivación con centros activos. |
| Centros | `/admin/centros` | CRUD de centros y adscripción a un municipio. |
| Cursos escolares | `/admin/cursos` | Crear, activar, cerrar y reabrir. |
| Asignaturas | `/admin/asignaturas` | CRUD con uno o varios centros (`centroIds`), asignación de profesores y sustituciones por periodo. |
| Sustituciones | `/admin/sustituciones` | Alta y anulación por asignatura y periodo. |
| Alumnos | `/admin/alumnos` | CRUD, ficha, matrículas en asignaturas que incluyan el centro del alumno y calificaciones en solo lectura. |
| Evaluaciones | `/admin/evaluaciones` | Definir evaluaciones del curso con nombre, orden y fechas; solo consulta en curso cerrado. |
| Calificaciones | `/admin/alumnos` | Consulta de notas en la ficha del alumno; la administración no las edita. |
| Instrumentos | `/admin/instrumentos` | Catálogo y asignación (solo si el módulo está activo). |
| Horarios (global) | `/admin/horarios` | Vista global editable en `BORRADOR`; cada franja muestra su centro y el municipio de ese centro. |
| Solicitudes | `/admin/solicitudes` | Listado, aprobación y rechazo. |
| Días no lectivos | `/admin/dias-no-lectivos` | Alta y baja por fecha o rango, con tipo, por curso y centro. |
| Ausencias | `/admin/ausencias` | Listado, aprobación, rechazo y cancelación de ausencias del profesorado. |
| Consultas | `/admin/consultas` | Observaciones, asistencia e historial (solo lectura). |

## 6. Común

| Pantalla | Ruta | Descripción |
| --- | --- | --- |
| Perfil | `/perfil` | Datos propios, cambio de contraseña y de email. |
| Sesiones | `/sesiones` | Lista de familias activas con fechas, IP y origen, marcado de la sesión actual y cierre global con contraseña; máximo 5. |
| Configuración | `/configuracion` | Configuración de la mancomunidad activa. |
| Cambio obligatorio | `/cambiar-password` | Tras una contraseña temporal o un reset; única ruta permitida hasta cambiarla. |

## Relacionado

[[Roles y permisos]] · [[Requisitos funcionales]] · [[API REST]] · [[Roadmap]] · [[Convenciones]] · [[Calificación]] · [[Evaluación]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]