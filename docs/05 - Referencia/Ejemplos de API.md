---
tipo: referencia
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - api
  - ejemplos
  - referencia
---

# Ejemplos de API

> [!info] Para qué sirve esta nota
> Pares de petición y respuesta completos para cada módulo, con el fin de fijar el contrato antes de implementarlo. Las convenciones generales, la autenticación, la configuración, la asistencia y la reapertura de horarios están en [[API REST]].

## 1. Convenciones de los ejemplos

- Todas las rutas se sirven bajo `/api/v1`; aquí se muestran sin el prefijo.
- Los `201 Created` incluyen la cabecera `Location` con la ruta del recurso creado.
- Los recursos editables devuelven `version`; las actualizaciones la envían y un desajuste responde `409`.
- Los ejemplos usan datos ficticios y IDs de una misma mancomunidad.
- Un recurso de otra mancomunidad responde `404`, nunca `403`, para no revelar su existencia.

## 2. Usuarios

`POST /usuarios` crea la identidad global si el email no existe y añade la pertenencia en la mancomunidad activa. Si la identidad ya existe en otra mancomunidad, se reutiliza sin modificar sus datos.

```json
{
  "nombre": "Ana",
  "apellidos": "Ruiz",
  "email": "ana@example.com",
  "rol": "PROFESOR"
}
```

```json
{
  "id": 7,
  "nombre": "Ana",
  "apellidos": "Ruiz",
  "email": "ana@example.com",
  "emailVerificado": false,
  "debeCambiarPassword": true,
  "cuentaActiva": true,
  "version": 0,
  "pertenencia": {
    "mancomunidadId": 1,
    "rol": "PROFESOR",
    "activo": true,
    "version": 0
  }
}
```

La contraseña temporal se genera en el servidor y no viaja en la respuesta. El alta deja la cuenta con `debeCambiarPassword = true` y una caducidad de 24 horas.

`PUT /usuarios/7` edita solo los datos personales; el email no se cambia desde la administración de la mancomunidad.

```json
{
  "nombre": "Ana",
  "apellidos": "Ruiz Gómez",
  "version": 0
}
```

`PATCH /usuarios/7/rol` cambia el rol de la pertenencia. Usa `pertenencia.version`, no la versión global.

```json
{
  "rol": "ADMINISTRADOR",
  "version": 0
}
```

`POST /usuarios/7/reset-password` exige un motivo de 10–500 caracteres y responde `204` sin cuerpo. Revoca las sesiones del afectado y no permite el autoreset.

```json
{
  "motivo": "El usuario ha olvidado su contraseña"
}
```

## 3. Municipios

`POST /municipios` sin color: el servidor asigna el primero libre de la paleta.

```json
{
  "nombre": "Alcalá de Henares"
}
```

```json
{
  "id": 5,
  "nombre": "Alcalá de Henares",
  "color": "#2E7D32",
  "activo": true,
  "version": 0
}
```

`POST /municipios` con un color ya usado en la mancomunidad responde `409` e indica quién lo tiene:

```json
{
  "nombre": "Torrejón de Ardoz",
  "color": "#2E7D32"
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Color ya utilizado",
  "status": 409,
  "detail": "El color #2E7D32 ya lo usa el municipio Alcalá de Henares",
  "instance": "/api/v1/municipios",
  "traceId": "..."
}
```

`PATCH /municipios/5/estado` con centros activos responde `409`:

```json
{
  "activo": false,
  "version": 0
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Municipio con centros activos",
  "status": 409,
  "detail": "No se puede desactivar: tiene 2 centros activos",
  "instance": "/api/v1/municipios/5/estado",
  "traceId": "..."
}
```

`POST /municipios` sin color cuando la paleta está agotada responde `422`:

```json
{
  "nombre": "Municipio sin color"
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/regla-negocio",
  "title": "Operación no permitida",
  "status": 422,
  "detail": "No quedan colores libres en la paleta; elige un color libre",
  "instance": "/api/v1/municipios",
  "traceId": "..."
}
```

## 4. Centros

`POST /centros` con `municipioId` obligatorio:

```json
{
  "municipioId": 5,
  "nombre": "Centro A",
  "direccion": "Calle Mayor 1",
  "telefono": "910000000",
  "email": "centro@example.com"
}
```

```json
{
  "id": 12,
  "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" },
  "nombre": "Centro A",
  "direccion": "Calle Mayor 1",
  "telefono": "910000000",
  "email": "centro@example.com",
  "activo": true,
  "version": 0
}
```

`PUT /centros/12` cambia el municipio del centro; el histórico no se reescribe y el horario recalcula el color al leer:

```json
{
  "municipioId": 6,
  "nombre": "Centro A",
  "version": 0
}
```

```json
{
  "id": 12,
  "municipio": { "id": 6, "nombre": "Torrejón de Ardoz", "color": "#1565C0" },
  "nombre": "Centro A",
  "activo": true,
  "version": 1
}
```

`PUT /centros/12` con una `version` desactualizada responde `409`:

```json
{
  "municipioId": 6,
  "nombre": "Centro A",
  "version": 0
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Conflicto de versión",
  "status": 409,
  "detail": "El recurso ha sido modificado por otra persona",
  "instance": "/api/v1/centros/12",
  "traceId": "..."
}
```

`PATCH /centros/12/estado` con dependencias activas responde `409`:

```json
{
  "activo": false,
  "version": 1
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Centro con dependencias activas",
  "status": 409,
  "detail": "No se puede desactivar: tiene 1 asignatura activa en asignatura_centro, 1 alumno activo, 1 profesor asignado a esa asignatura",
  "instance": "/api/v1/centros/12/estado",
  "traceId": "..."
}
```

`POST /centros` con un municipio inactivo responde `422`:

```json
{
  "municipioId": 7,
  "nombre": "Centro B"
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/regla-negocio",
  "title": "Operación no permitida",
  "status": 422,
  "detail": "El municipio está inactivo; elige un municipio activo",
  "instance": "/api/v1/centros",
  "traceId": "..."
}
```

## 4.2 Cursos escolares

`POST /cursos-escolares` con fechas explícitas:

```json
{
  "codigo": "2027-2028",
  "fechaInicio": "2027-09-01",
  "fechaFin": "2028-06-30"
}
```

```json
{
  "id": 3,
  "codigo": "2027-2028",
  "fechaInicio": "2027-09-01",
  "fechaFin": "2028-06-30",
  "estado": "PLANIFICACION",
  "version": 0
}
```

Si se omite `fechaInicio` y `fechaFin`, se derivan del código (`2027-09-01` y `2028-08-31`). Enviar solo una de las dos responde `422`.

`POST /cursos-escolares/3/activar` cierra el curso activo anterior en la misma transacción:

```json
{
  "curso": {
    "id": 3,
    "codigo": "2027-2028",
    "fechaInicio": "2027-09-01",
    "fechaFin": "2028-06-30",
    "estado": "ACTIVO",
    "version": 1
  },
  "cursoCerrado": {
    "curso": {
      "id": 2,
      "codigo": "2026-2027",
      "fechaInicio": "2026-09-01",
      "fechaFin": "2027-06-30",
      "estado": "CERRADO",
      "version": 1
    },
    "sesionesCanceladas": 12,
    "horariosCongelados": 4
  }
}
```

`cursoCerrado` es `null` cuando no había otro curso activo o cuando el curso ya estaba `ACTIVO`.

`POST /cursos-escolares/2/cerrar` exige `Idempotency-Key`:

```http
POST /api/v1/cursos-escolares/2/cerrar
Authorization: Bearer <accessToken>
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7
```

```json
{
  "curso": {
    "id": 2,
    "codigo": "2026-2027",
    "fechaInicio": "2026-09-01",
    "fechaFin": "2027-06-30",
    "estado": "CERRADO",
    "version": 1
  },
  "sesionesCanceladas": 12,
  "horariosCongelados": 4
}
```

El reintento con la misma clave, ruta y cuerpo devuelve la misma respuesta con `Idempotent-Replay: true`. La misma clave con otro cuerpo o ruta responde `409`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Clave de idempotencia reutilizada",
  "status": 409,
  "code": "CLAVE_IDEMPOTENCIA_REUTILIZADA",
  "detail": "La clave ya se usó con otra petición",
  "instance": "/api/v1/cursos-escolares/2/cerrar",
  "traceId": "..."
}
```

Mientras la primera petición sigue en curso, otra con la misma clave responde `409` con `code: OPERACION_EN_CURSO` y `Retry-After: 1`.

`POST /cursos-escolares/2/reabrir` exige un motivo de 10–500 caracteres:

```json
{
  "motivo": "Corrección del acta final de curso"
}
```

Responde como `activar`: el curso reabierto y, si había otro `ACTIVO`, el `cursoCerrado` con su preflight. No reactiva las sesiones canceladas.

Cerrar un curso en `PLANIFICACION` o ya `CERRADO` responde `409`; editar un curso fuera de `PLANIFICACION` responde `422`.

## 5. Asignaturas

`POST /asignaturas` con una combinación inválida de tipo e instrumento responde `422`.

```json
{
  "centroIds": [12],
  "nombre": "Coro",
  "curso": "1º",
  "grupo": "A",
  "tipo": "DANZA",
  "requiereInstrumento": true
}
```

```json
{
  "type": "https://api.mancomunidad.local/errors/regla-negocio",
  "title": "Regla de negocio incumplida",
  "status": 422,
  "detail": "Solo las asignaturas de música pueden requerir instrumento",
  "instance": "/api/v1/asignaturas",
  "traceId": "..."
}
```

`POST /asignaturas` con escala numérica:

```json
{
  "centroIds": [12],
  "nombre": "Lenguaje musical",
  "curso": "1º",
  "grupo": "A",
  "tipo": "MUSICA",
  "escalaCalificacion": "NUMERICA",
  "notaMinima": 0,
  "notaMaxima": 10,
  "notaAprobado": 5,
  "decimales": 2
}
```

`POST /asignaturas` con escala alfanumérica y opciones cerradas:

```json
{
  "centroIds": [12, 14],
  "nombre": "Coro",
  "curso": "1º",
  "grupo": "B",
  "tipo": "MUSICA",
  "escalaCalificacion": "ALFANUMERICA",
  "opcionesCalificacion": [
    { "etiqueta": "Insuficiente", "orden": 1, "aprobado": false },
    { "etiqueta": "Suficiente", "orden": 2, "aprobado": true },
    { "etiqueta": "Notable", "orden": 3, "aprobado": true },
    { "etiqueta": "Sobresaliente", "orden": 4, "aprobado": true }
  ]
}
```

```json
{
  "id": 21,
  "centros": [
    {
      "id": 12,
      "nombre": "Centro Demo",
      "municipio": { "id": 3, "nombre": "Valencia", "color": "#1E88E5" }
    },
    {
      "id": 14,
      "nombre": "Centro Norte",
      "municipio": { "id": 4, "nombre": "Castellón", "color": "#7B1FA2" }
    }
  ],
  "nombre": "Coro",
  "curso": "1º",
  "grupo": "B",
  "tipo": "MUSICA",
  "escalaCalificacion": "ALFANUMERICA",
  "notaMinima": null,
  "notaMaxima": null,
  "notaAprobado": null,
  "decimales": null,
  "requiereInstrumento": false,
  "activo": true,
  "version": 0,
  "opcionesCalificacion": [
    { "id": 41, "etiqueta": "Insuficiente", "orden": 1, "aprobado": false, "activo": true },
    { "id": 42, "etiqueta": "Suficiente", "orden": 2, "aprobado": true, "activo": true },
    { "id": 43, "etiqueta": "Notable", "orden": 3, "aprobado": true, "activo": true },
    { "id": 44, "etiqueta": "Sobresaliente", "orden": 4, "aprobado": true, "activo": true }
  ]
}
```

`centroIds` admite uno o varios centros activos de la mancomunidad y se guarda en `asignatura_centro`; la combinación `mancomunidad + nombre + curso + grupo` es única sin que intervenga el centro, y un duplicado responde `409`.

`PUT /asignaturas/21/opciones-calificacion` reemplaza la lista ordenada; las opciones que ya existen se envían con su `id` y las nuevas sin él:

```json
{
  "opciones": [
    { "id": 41, "etiqueta": "Insuficiente", "orden": 1, "aprobado": false, "activo": true },
    { "id": 42, "etiqueta": "Suficiente", "orden": 2, "aprobado": true, "activo": true },
    { "etiqueta": "Excelente", "orden": 3, "aprobado": true, "activo": true }
  ]
}
```

Una asignatura con matrículas `ACTIVA` no se desactiva: `PATCH /asignaturas/{id}/estado` responde `409` con título `Asignatura con matrículas activas`. Al editar `centroIds`, quitar un centro con franjas en él o con matrículas `ACTIVAS` de alumnos de ese centro responde `409`. Un cambio de escala con calificaciones responde `422` ([[ADR-039 - Calificaciones por asignatura y escala configurable]]).

`POST /asignaturas/21/profesores` asigna un profesor con pertenencia activa en la mancomunidad; la asignación es por asignatura, no por centro:

```json
{
  "profesorId": 7
}
```

```json
{
  "id": 21,
  "nombre": "Coro",
  "centros": [
    {
      "id": 12,
      "nombre": "Centro Demo",
      "municipio": { "id": 3, "nombre": "Valencia", "color": "#1E88E5" }
    }
  ],
  "activo": true,
  "version": 0,
  "opcionesCalificacion": [
    { "id": 41, "etiqueta": "Insuficiente", "orden": 1, "aprobado": false, "activo": true }
  ],
  "profesores": [
    {
      "id": 7,
      "nombre": "Ana",
      "apellidos": "Pérez",
      "email": "profesor@mancomunidad.local"
    }
  ]
}
```

Repetir la asignación responde `409` con título `Profesor ya asignado`; un usuario con rol `ADMINISTRADOR` o una pertenencia inactiva responde `422`; un profesor de otra mancomunidad responde `404`.

`DELETE /asignaturas/21/profesores/7` responde `204` y retira al profesor sin cambiar `version`. Si la asignación no existe, responde `404`.

`GET /mis-asignaturas` con el token de un profesor devuelve solo sus asignaturas, ordenadas por curso, grupo y nombre, e incluye las inactivas con su flag y sus `centros`:

```json
[
  {
    "id": 21,
    "nombre": "Coro",
    "curso": "1º",
    "grupo": "B",
    "tipo": "MUSICA",
    "escalaCalificacion": "ALFANUMERICA",
    "activo": true,
    "centros": [
      {
        "id": 12,
        "nombre": "Centro Demo",
        "municipio": { "id": 3, "nombre": "Valencia", "color": "#1E88E5" }
      }
    ],
    "profesores": [
      { "id": 7, "nombre": "Ana", "apellidos": "Pérez", "email": "profesor@mancomunidad.local" }
    ]
  }
]
```

El administrador recibe `403` en `/mis-asignaturas`; el profesor recibe `403` en `/asignaturas` y en la asignación o retirada de profesorado.

## 6. Alumnos y matrículas

### 6.1 Alumnos y tutores

`POST /alumnos` crea un alumno con su centro y los datos del tutor:

```json
{
  "nombre": "Lucía",
  "apellidos": "Gómez",
  "fechaNacimiento": "2014-05-12",
  "centroId": 12,
  "tutorNombre": "Marta Gómez",
  "tutorEmail": "marta@example.com",
  "tutorTelefono": "600000000"
}
```

```json
{
  "id": 40,
  "nombre": "Lucía",
  "apellidos": "Gómez",
  "fechaNacimiento": "2014-05-12",
  "centro": { "id": 12, "nombre": "Centro A" },
  "tutorNombre": "Marta Gómez",
  "tutorEmail": "marta@example.com",
  "tutorTelefono": "600000000",
  "activo": true,
  "version": 0
}
```

`GET /alumnos?q=gómez&centroId=12&activo=true` busca en nombre, apellidos y tutor, y devuelve la lista ordenada por apellidos y nombre:

```json
[
  {
    "id": 40,
    "nombre": "Lucía",
    "apellidos": "Gómez",
    "fechaNacimiento": "2014-05-12",
    "centro": { "id": 12, "nombre": "Centro A" },
    "tutorNombre": "Marta Gómez",
    "tutorEmail": "marta@example.com",
    "tutorTelefono": "600000000",
    "activo": true,
    "version": 0
  }
]
```

`PUT /alumnos/40` edita la ficha y exige la `version` actual:

```json
{
  "nombre": "Lucía",
  "apellidos": "Gómez Ruiz",
  "fechaNacimiento": "2014-05-12",
  "centroId": 12,
  "tutorNombre": "Marta Gómez",
  "tutorEmail": "marta@example.com",
  "tutorTelefono": "611111111",
  "version": 0
}
```

`PATCH /alumnos/40/estado` desactiva sin borrar el histórico:

```json
{
  "activo": false,
  "version": 1
}
```

Un alumno con matrículas `ACTIVA` no se puede desactivar ni cambiar de centro; responde `409`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Alumno con matrículas activas",
  "status": 409,
  "detail": "Da de baja las matrículas antes de desactivar al alumno",
  "instance": "/api/v1/alumnos/40/estado",
  "traceId": "..."
}
```

`GET /alumnos/40` devuelve la ficha con los datos personales, sus matrículas y los instrumentos cuando el módulo está activo. Las matrículas y su ciclo de vida se detallan en §6.3.

## 6.2 Instrumentos

`GET /instrumentos?q=piano&activo=true` devuelve el catálogo con el número de alumnos activos:

```json
[
  {
    "id": 3,
    "nombre": "Piano de cola",
    "activo": true,
    "alumnosActivos": 2
  }
]
```

`POST /instrumentos` normaliza el nombre y responde `201` con `Location`:

```json
{
  "nombre": "  piano   DE   cola "
}
```

```json
{
  "id": 3,
  "nombre": "Piano de cola",
  "activo": true,
  "alumnosActivos": 0
}
```

Repetir el alta con un nombre equivalente responde `409`; si el instrumento existente está inactivo, el alta lo reactiva y responde `200`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Instrumento duplicado",
  "status": 409,
  "detail": "Ya existe un instrumento con ese nombre",
  "instance": "/api/v1/instrumentos",
  "traceId": "..."
}
```

`PATCH /instrumentos/5` renombra; si el nombre ya pertenece a otro instrumento, fusiona el de la ruta en el existente:

```json
{
  "nombre": "Piano de cola"
}
```

```json
{
  "id": 3,
  "nombre": "Piano de cola",
  "activo": true,
  "alumnosActivos": 3
}
```

La fusión explícita usa `POST /instrumentos/{id}/fusionar` con el instrumento destino. Mueve las asociaciones sin duplicarlas, reactiva el destino y elimina el origen:

```json
{
  "instrumentoId": 3
}
```

`PATCH /instrumentos/3/estado` desactiva un instrumento sin alumnos activos:

```json
{
  "activo": false
}
```

Si conserva alumnos activos responde `409`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Instrumento con alumnos activos",
  "status": 409,
  "detail": "No se puede desactivar: tiene 2 alumnos activos",
  "instance": "/api/v1/instrumentos/3/estado",
  "traceId": "..."
}
```

`PUT /alumnos/40/instrumentos` reemplaza la lista por nombres; los nuevos se crean, los existentes se reutilizan y los inactivos se reactivan:

```json
{
  "instrumentos": ["Piano de cola", "Violín"]
}
```

```json
[
  { "id": 3, "nombre": "Piano de cola", "activo": true },
  { "id": 5, "nombre": "Violín", "activo": true }
]
```

`GET /alumnos/40/instrumentos` devuelve la misma lista. Con el módulo de instrumentos inactivo, todas estas rutas responden `422` y conservan los datos ([[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]]):

```json
{
  "type": "https://api.mancomunidad.local/errors/regla-negocio",
  "title": "Operación no permitida",
  "status": 422,
  "detail": "El módulo de instrumentos no está activo",
  "instance": "/api/v1/instrumentos",
  "traceId": "..."
}
```

## 6.3 Matrículas y ficha

`GET /alumnos/40` devuelve la ficha con las matrículas activas y de baja y los instrumentos del módulo:

```json
{
  "id": 40,
  "nombre": "Lucía",
  "apellidos": "Gómez",
  "fechaNacimiento": "2014-05-12",
  "centro": { "id": 12, "nombre": "Centro B" },
  "tutorNombre": "Marta Gómez",
  "tutorEmail": "marta@example.com",
  "tutorTelefono": "600000000",
  "activo": true,
  "version": 3,
  "matriculas": [
    {
      "id": 55,
      "alumnoId": 40,
      "asignatura": {
        "id": 8,
        "nombre": "Piano",
        "curso": "1º",
        "grupo": "A",
        "centros": [
          {
            "id": 12,
            "nombre": "Centro B",
            "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
          }
        ]
      },
      "cursoEscolar": { "id": 3, "codigo": "2026-2027", "estado": "ACTIVO" },
      "estado": "ACTIVA",
      "bajaAt": null,
      "purgaAt": null,
      "purgadaAt": null,
      "version": 0
    }
  ],
  "instrumentos": [
    { "id": 3, "nombre": "Piano de cola", "activo": true }
  ]
}
```

Sin asignaturas instrumentales activas, `instrumentos` llega a `null` y la sección no se pinta en la interfaz; las asociaciones guardadas no se borran.

`GET /alumnos/40/matriculas?cursoEscolarId=3&estado=ACTIVA` devuelve la misma lista de matrículas. Sin filtros incluye también las `BAJA` como histórico.

`POST /alumnos/40/matriculas` matricula en una asignatura activa impartida en el centro del alumno, es decir, con el `centroId` del alumno entre sus `centroIds`. La matrícula no incorpora `centroId`. `cursoEscolarId` es opcional y, si se omite, usa el curso `ACTIVO`:

```json
{
  "asignaturaId": 8,
  "cursoEscolarId": 3
}
```

```json
{
  "id": 55,
  "alumnoId": 40,
  "asignatura": {
    "id": 8,
    "nombre": "Piano",
    "curso": "1º",
    "grupo": "A",
    "centros": [
      {
        "id": 12,
        "nombre": "Centro B",
        "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
      }
    ]
  },
  "cursoEscolar": { "id": 3, "codigo": "2026-2027", "estado": "ACTIVO" },
  "estado": "ACTIVA",
  "bajaAt": null,
  "purgaAt": null,
  "purgadaAt": null,
  "version": 0
}
```

Repetir el alta con la matrícula `ACTIVA` responde `409`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Matrícula duplicada",
  "status": 409,
  "detail": "El alumno ya está matriculado en esa asignatura y curso",
  "instance": "/api/v1/alumnos/40/matriculas",
  "traceId": "..."
}
```

Si la matrícula estaba `BAJA`, el mismo `POST` la reactiva, limpia las fechas y responde `200` con el mismo `id`.

`PATCH /matriculas/55/baja` conserva el histórico y excluye al alumno de las listas futuras ([[ADR-026 - Baja de alumno a mitad de curso]]). El cuerpo es opcional; sin `bajaAt` se usa la hora UTC del servidor:

```json
{
  "bajaAt": "2026-11-04T10:00:00"
}
```

```json
{
  "id": 55,
  "alumnoId": 40,
  "asignatura": { "id": 8, "nombre": "Piano", "curso": "1º", "grupo": "A",
    "centros": [{ "id": 12, "nombre": "Centro B", "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" } }] },
  "cursoEscolar": { "id": 3, "codigo": "2026-2027", "estado": "ACTIVO" },
  "estado": "BAJA",
  "bajaAt": "2026-11-04T10:00:00",
  "purgaAt": "2028-11-04T10:00:00",
  "purgadaAt": null,
  "version": 1
}
```

`PATCH /matriculas/55/reactivar` limpia las fechas de baja y purga y devuelve el alumno a las listas futuras:

```json
{
  "estado": "ACTIVA",
  "bajaAt": null,
  "purgaAt": null,
  "purgadaAt": null,
  "version": 2
}
```

La baja y la reactivación son idempotentes: repetir la misma operación devuelve el estado actual sin cambiar las fechas.

`GET /mis-alumnos?q=gómez&centroId=12&cursoEscolarId=3` devuelve los alumnos con matrícula `ACTIVA` en las asignaturas del profesor autenticado, ordenados por apellidos y nombre:

```json
[
  {
    "id": 40,
    "nombre": "Lucía",
    "apellidos": "Gómez",
    "fechaNacimiento": "2014-05-12",
    "centro": { "id": 12, "nombre": "Centro B" },
    "tutorNombre": "Marta Gómez",
    "tutorEmail": "marta@example.com",
    "tutorTelefono": "600000000",
    "activo": true,
    "version": 3
  }
]
```

Si se envía `asignaturaId` de una asignatura que el profesor no imparte, responde `404`. La ruta no admite `profesorId`: la identidad sale del token.

## 6.4 Calificaciones y evaluaciones

`POST /evaluaciones` define una evaluación del curso. Sin `cursoEscolarId` se usa el curso `ACTIVO`:

```json
{
  "cursoEscolarId": 3,
  "nombre": "Primera evaluación",
  "orden": 1,
  "fechaInicio": "2026-09-01",
  "fechaFin": "2026-12-22"
}
```

```json
{
  "id": 4,
  "cursoEscolarId": 3,
  "nombre": "Primera evaluación",
  "orden": 1,
  "fechaInicio": "2026-09-01",
  "fechaFin": "2026-12-22",
  "activa": true,
  "version": 0
}
```

`PUT /evaluaciones/4` edita nombre, orden y fechas con `version`; `PATCH /evaluaciones/4/estado` la desactiva sin borrar sus notas:

```json
{
  "activa": false,
  "version": 1
}
```

`GET /evaluaciones?cursoEscolarId=3` devuelve el calendario ordenado por `orden`, incluidas las inactivas. Un nombre u orden duplicado responde `409`, y unas fechas fuera del curso o invertidas responden `422`.

`PUT /calificaciones/lote` guarda las notas numéricas de una asignatura y evaluación. Crea las que faltan y corrige las existentes en una transacción:

```json
{
  "asignaturaId": 8,
  "evaluacionId": 4,
  "items": [
    { "matriculaId": 55, "valorNumerico": 7.5 },
    { "matriculaId": 56, "valorNumerico": 4.25, "comentario": "Debe recuperar el segundo trimestre" }
  ]
}
```

```json
[
  {
    "id": 70,
    "matriculaId": 55,
    "alumno": { "id": 40, "nombre": "Lucía", "apellidos": "Gómez" },
    "asignatura": { "id": 8, "nombre": "Piano", "curso": "1º", "grupo": "A",
      "escalaCalificacion": "NUMERICA",
      "centros": [{ "id": 12, "nombre": "Centro B", "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" } }] },
    "cursoEscolar": { "id": 3, "codigo": "2026-2027", "estado": "ACTIVO" },
    "evaluacion": { "id": 4, "nombre": "Primera evaluación", "orden": 1 },
    "valorNumerico": 7.5,
    "opcionCalificacion": null,
    "comentario": null,
    "profesor": { "id": 7, "nombre": "Ana", "apellidos": "Pérez" },
    "createdAt": "2026-11-22T10:15:00Z",
    "updatedAt": "2026-11-22T10:15:00Z",
    "version": 0
  }
]
```

`GET /calificaciones/cuaderno?asignaturaId=8&evaluacionId=4` prepara la tabla del cuaderno con una fila por matrícula `ACTIVA`; las notas aún no guardadas llegan con los campos a `null`:

```json
[
  {
    "calificacionId": 70,
    "matriculaId": 55,
    "alumno": { "id": 40, "nombre": "Lucía", "apellidos": "Gómez" },
    "valorNumerico": 7.5,
    "opcionCalificacion": null,
    "comentario": null,
    "version": 0
  },
  {
    "calificacionId": null,
    "matriculaId": 56,
    "alumno": { "id": 41, "nombre": "Pablo", "apellidos": "Ruiz" },
    "valorNumerico": null,
    "opcionCalificacion": null,
    "comentario": null,
    "version": null
  }
]
```

`POST /calificaciones` guarda una nota alfanumérica con una opción de la asignatura:

```json
{
  "matriculaId": 57,
  "evaluacionId": 4,
  "opcionCalificacionId": 9,
  "comentario": "Ha participado en el montaje"
}
```

```json
{
  "id": 71,
  "matriculaId": 57,
  "evaluacionId": 4,
  "opcionCalificacionId": 9,
  "valorNumerico": null,
  "version": 0
}
```

La respuesta completa incluye el alumno, la asignatura, el curso, la evaluación, la opción resuelta y el profesor que registró la nota. Un valor fuera de rango, una opción de otra asignatura, una matrícula `BAJA` o un curso cerrado responden `422`; repetir la nota de la misma matrícula y evaluación responde `409` con título `Calificación duplicada`.

`GET /calificaciones?asignaturaId=8&evaluacionId=4` devuelve las notas ya guardadas; `GET /alumnos/40/calificaciones?cursoEscolarId=3` devuelve el histórico del alumno y también viaja en `calificaciones` dentro de `GET /alumnos/40`. El profesor solo obtiene las notas de sus asignaturas y la administración todas las de su mancomunidad, sin poder modificarlas ([[ADR-039 - Calificaciones por asignatura y escala configurable]]).

## 7. Horarios

### 7.1 Rejilla semanal y franjas propias del profesor

`GET /horarios/mios/semana?cursoEscolarId=4` devuelve la semana completa del profesor autenticado. Los días sin clase también aparecen:

```json
{
  "horarioId": 21,
  "estado": "BORRADOR",
  "finalizadoAt": null,
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "profesor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "totalFranjas": 2,
  "dias": [
    {
      "diaSemana": "LUNES",
      "franjas": [
        {
          "id": 77,
          "horarioId": 21,
          "asignatura": {
            "id": 8,
            "nombre": "Lenguaje musical",
            "curso": "1º",
            "grupo": "A"
          },
          "centro": {
            "id": 12,
            "nombre": "Centro Alcalá",
            "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
          },
          "diaSemana": "LUNES",
          "horaInicio": "16:00",
          "horaFin": "17:00",
          "aula": "Aula 3",
          "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
          "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
          "version": 0
        }
      ]
    },
    {
      "diaSemana": "MARTES",
      "franjas": [
        {
          "id": 78,
          "horarioId": 21,
          "asignatura": {
            "id": 12,
            "nombre": "Coro",
            "curso": "2º",
            "grupo": "B"
          },
          "centro": {
            "id": 14,
            "nombre": "Centro Torrejón",
            "municipio": { "id": 7, "nombre": "Torrejón de Ardoz", "color": "#1565C0" }
          },
          "diaSemana": "MARTES",
          "horaInicio": "09:00",
          "horaFin": "10:00",
          "aula": null,
          "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
          "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
          "version": 0
        }
      ]
    },
    { "diaSemana": "MIÉRCOLES", "franjas": [] },
    { "diaSemana": "JUEVES", "franjas": [] },
    { "diaSemana": "VIERNES", "franjas": [] },
    { "diaSemana": "SÁBADO", "franjas": [] },
    { "diaSemana": "DOMINGO", "franjas": [] }
  ]
}
```

Antes de la primera franja, la misma llamada responde `200` con `horarioId: null`, `estado: null`, `totalFranjas: 0` y los siete días vacíos.

`POST /horarios/mios/franjas` crea la franja y, si no existe, el horario `BORRADOR`. `centroId` es obligatorio y debe ser uno de los centros de la asignatura; `cursoEscolarId` es opcional:

```json
{
  "cursoEscolarId": 4,
  "asignaturaId": 8,
  "centroId": 12,
  "diaSemana": "LUNES",
  "horaInicio": "16:00",
  "horaFin": "17:00",
  "aula": "Aula 3"
}
```

```json
{
  "id": 77,
  "horarioId": 21,
  "asignatura": {
    "id": 8,
    "nombre": "Lenguaje musical",
    "curso": "1º",
    "grupo": "A"
  },
  "centro": {
    "id": 12,
    "nombre": "Centro Alcalá",
    "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
  },
  "diaSemana": "LUNES",
  "horaInicio": "16:00",
  "horaFin": "17:00",
  "aula": "Aula 3",
  "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "version": 0
}
```

La respuesta incluye `Location: /api/v1/horarios/mios/franjas/77`.

`PUT /horarios/mios/franjas/77` cambia la franja y exige `version` y `centroId`:

```json
{
  "asignaturaId": 8,
  "centroId": 12,
  "diaSemana": "MIÉRCOLES",
  "horaInicio": "17:00",
  "horaFin": "18:00",
  "aula": "Aula 5",
  "version": 0
}
```

`DELETE /horarios/mios/franjas/77` responde `204` sin cuerpo. Una franja de otro profesor responde `404`; un horario `FINALIZADO` o un curso `CERRADO`, `409`; un horario con `version` antigua, `409` con título `Conflicto de versión`.

### 7.2 Horario administrado y franjas

`POST /horarios` abre el horario de un profesor: lo crea en `BORRADOR` si no existe y devuelve el existente si ya lo está. Responde `201` con `Location` en el primer caso y `200` en el segundo.

```json
{
  "profesorId": 7,
  "cursoEscolarId": 4
}
```

```json
{
  "horarioId": 21,
  "estado": "BORRADOR",
  "finalizadoAt": null,
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "profesor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
  "franjas": [],
  "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "version": 0
}
```

`GET /horarios/21` devuelve el detalle con las franjas ordenadas por día y hora de inicio y la autoría de cada una:

```json
{
  "horarioId": 21,
  "estado": "BORRADOR",
  "finalizadoAt": null,
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "profesor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
  "franjas": [
    {
      "id": 77,
      "horarioId": 21,
      "asignatura": {
        "id": 8,
        "nombre": "Lenguaje musical",
        "curso": "1º",
        "grupo": "A"
      },
      "centro": {
        "id": 12,
        "nombre": "Centro Alcalá",
        "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
      },
      "diaSemana": "LUNES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "aula": "Aula 3",
      "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
      "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
      "version": 0
    }
  ],
  "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "version": 0
}
```

`POST /horarios/21/franjas` crea una franja dentro de un horario en `BORRADOR`; `centroId` es obligatorio y debe ser uno de los centros de la asignatura.

```json
{
  "asignaturaId": 8,
  "centroId": 12,
  "diaSemana": "LUNES",
  "horaInicio": "16:00",
  "horaFin": "17:00",
  "aula": "Aula 3"
}
```

```json
{
  "id": 77,
  "horarioId": 21,
  "asignatura": {
    "id": 8,
    "nombre": "Lenguaje musical",
    "curso": "1º",
    "grupo": "A"
  },
  "centro": {
    "id": 12,
    "nombre": "Centro Alcalá",
    "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
  },
  "diaSemana": "LUNES",
  "horaInicio": "16:00",
  "horaFin": "17:00",
  "aula": "Aula 3",
  "creadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "actualizadoPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "version": 0
}
```

El `centro` de la franja debe estar entre los centros de la asignatura (`centroIds`); su `municipio` se resuelve por `Franja → Centro → Municipio` al leer y no se guarda en la franja; el color siempre va con el nombre ([[ADR-040 - Municipio y color único por municipio]]). El `creadoPor` y el `actualizadoPor` de la franja y del horario son el administrador que la escribió; el `profesor` del horario no cambia y tampoco se acepta en el cuerpo de la franja. `PUT /horarios/21/franjas/77` exige `version` y `centroId`, y `DELETE /horarios/21/franjas/77` responde `204`.

`GET /horarios/21/copia?cursoEscolarDestinoId=4` previsualiza el arrastre al curso siguiente sin escribir nada ([[ADR-023 - Copia de horario al curso siguiente]]):

```json
{
  "horarioId": 21,
  "cursoEscolarDestinoId": 4,
  "destinoYaTieneHorario": false,
  "franjasCopiables": 6,
  "franjasOmitidas": [
    {
      "franjaId": 79,
      "asignaturaId": 12,
      "motivo": "La asignatura está inactiva"
    }
  ]
}
```

`POST /horarios/21/copiar` crea el horario nuevo en `BORRADOR`; si no queda ninguna franja válida, responde `422`, y si el destino ya tiene horario para ese profesor, `409`:

```json
{
  "cursoEscolarDestinoId": 4
}
```

```json
{
  "id": 34,
  "profesorId": 7,
  "cursoEscolarId": 4,
  "estado": "BORRADOR",
  "franjasCopiadas": 6,
  "franjasOmitidas": 1,
  "origenHorarioId": 21,
  "version": 0
}
```

### 7.3 Finalización y solapamientos

El profesor titular finaliza su horario del curso indicado. El cuerpo es opcional; si se omite, se usa el curso `ACTIVO`.

`POST /horarios/mios/finalizar`

```json
{
  "cursoEscolarId": 4
}
```

```json
{
  "horarioId": 21,
  "estado": "FINALIZADO",
  "finalizadoAt": "2026-11-26T10:15:00",
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "profesor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
  "franjas": [
    {
      "id": 77,
      "horarioId": 21,
      "asignatura": {
        "id": 8,
        "nombre": "Lenguaje musical",
        "curso": "1º",
        "grupo": "A"
      },
      "centro": {
        "id": 12,
        "nombre": "Centro Alcalá",
        "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
      },
      "diaSemana": "LUNES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "aula": "Aula 3",
      "creadoPor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
      "actualizadoPor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
      "version": 0
    }
  ],
  "creadoPor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
  "actualizadoPor": { "id": 7, "nombre": "Luis", "apellidos": "Gómez" },
  "version": 1
}
```

La administración finaliza el mismo horario con `POST /horarios/21/finalizar` y sin cuerpo. La respuesta es el mismo `HorarioResponse`, pero `actualizadoPor` y el `realizadoPor` del historial son el administrador del token.

Si hay solapamientos, responde `422` con el detalle y el array `conflictos`; el horario sigue en `BORRADOR` y no escribe historial:

```json
{
  "type": "about:blank",
  "title": "Operación no permitida",
  "status": 422,
  "detail": "El horario tiene solapamientos; corrígelos antes de finalizarlo",
  "instance": "/api/v1/horarios/21/finalizar",
  "traceId": "...",
  "conflictos": [
    {
      "tipo": "PROFESOR",
      "asignaturaId": 8,
      "asignaturaNombre": "Lenguaje musical",
      "diaSemana": "LUNES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "horarioId": 22,
      "franjaId": 80,
      "detalle": "El profesor ya tiene otra clase en ese horario"
    },
    {
      "tipo": "GRUPO",
      "centroId": 12,
      "asignaturaId": 8,
      "asignaturaNombre": "Lenguaje musical",
      "diaSemana": "LUNES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "horarioId": 22,
      "franjaId": 80,
      "detalle": "El grupo 1º A del centro 12 ya tiene clase en ese horario"
    },
    {
      "tipo": "ALUMNO",
      "alumnoId": 15,
      "alumno": "Marta Ruiz",
      "asignaturaId": 12,
      "asignaturaNombre": "Coro",
      "diaSemana": "LUNES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "horarioId": 22,
      "franjaId": 81,
      "detalle": "El alumno ya tiene clase de «Coro» en ese horario"
    }
  ]
}
```

El tipo `PROFESOR` y el tipo `GRUPO` describen la franja que se pisa y no llevan `alumnoId` ni `alumno`; el tipo `ALUMNO` añade esos dos campos. El conflicto `GRUPO` se calcula por `centroId + curso + grupo` de la franja, y el de `ALUMNO` solo entre franjas del centro del alumno. La misma estructura de `conflictos` se devuelve al crear o editar una franja que se solape, con `detail` «La franja se solapa con otra existente».

Otros errores de la finalización:

```json
{
  "type": "about:blank",
  "title": "Horario finalizado",
  "status": 409,
  "detail": "El horario ya está finalizado",
  "instance": "/api/v1/horarios/21/finalizar",
  "traceId": "..."
}
```

- Un horario vacío responde `422` con `detail` «El horario no tiene franjas; añade al menos una antes de finalizarlo».
- Un curso `CERRADO` responde `409` con título `Curso cerrado`.
- Un horario o un curso de otra mancomunidad responde `404`.

## 8. Solicitudes de horario

El profesor solicita cambios sobre su horario **finalizado**; la administración los aprueba o rechaza. La creación usa la identidad del token y no envía `profesorId`. En `CREAR`, `centroId` es obligatorio y debe ser uno de los centros de la asignatura; en `MODIFICAR` y `ELIMINAR` se deduce de la franja.

### 8.1 Crear una solicitud de modificación

`POST /solicitudes-horario` con el token de `profesor-b@mancomunidad.local`.

```json
{
  "tipo": "MODIFICAR",
  "franjaId": 80,
  "asignaturaId": 12,
  "diaSemana": "MARTES",
  "horaInicio": "17:00",
  "horaFin": "18:00",
  "aula": "Aula 2",
  "motivo": "Cambio de aula por obras en el aula 3"
}
```

```http
201 Created
Location: /api/v1/solicitudes-horario/9
```

```json
{
  "id": 9,
  "tipo": "MODIFICAR",
  "estado": "PENDIENTE",
  "profesor": { "id": 7, "nombre": "Luis", "apellidos": "Sanz" },
  "horarioId": 21,
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "franjaId": 80,
  "franjaActual": {
    "id": 80,
    "centro": {
      "id": 12,
      "nombre": "Centro Demo B",
      "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
    },
    "diaSemana": "LUNES",
    "horaInicio": "16:00",
    "horaFin": "17:00",
    "aula": "Aula 3"
  },
  "asignatura": {
    "id": 12,
    "nombre": "Coro",
    "curso": "1º",
    "grupo": "A",
    "centros": [
      {
        "id": 12,
        "nombre": "Centro Demo B",
        "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
      }
    ]
  },
  "diaSemanaPropuesto": "MARTES",
  "horaInicioPropuesta": "17:00",
  "horaFinPropuesta": "18:00",
  "aulaPropuesta": "Aula 2",
  "motivo": "Cambio de aula por obras en el aula 3",
  "respuestaAdmin": null,
  "resueltaPor": null,
  "resueltaAt": null,
  "createdAt": "2026-11-26T09:30:00Z",
  "updatedAt": "2026-11-26T09:30:00Z",
  "version": 0
}
```

### 8.2 Crear una solicitud de creación o eliminación

Para añadir una franja, `tipo: "CREAR"` y sin `franjaId`:

```json
{
  "tipo": "CREAR",
  "cursoEscolarId": 4,
  "asignaturaId": 12,
  "centroId": 12,
  "diaSemana": "MIÉRCOLES",
  "horaInicio": "18:00",
  "horaFin": "19:00",
  "motivo": "Grupo nuevo que necesita una hora más"
}
```

Para eliminar una franja, `tipo: "ELIMINAR"` y solo la franja y el motivo:

```json
{
  "tipo": "ELIMINAR",
  "franjaId": 80,
  "asignaturaId": 12,
  "motivo": "El grupo se traslada a otro centro"
}
```

### 8.3 Conflicto al crear la solicitud

Si los datos propuestos se solapan, responde `422` y la solicitud no se crea:

```json
{
  "type": "about:blank",
  "title": "Operación no permitida",
  "status": 422,
  "detail": "La franja se solapa con otra existente",
  "instance": "/api/v1/solicitudes-horario",
  "traceId": "...",
  "conflictos": [
    {
      "tipo": "PROFESOR",
      "asignaturaId": 12,
      "asignaturaNombre": "Coro",
      "diaSemana": "MARTES",
      "horaInicio": "17:00",
      "horaFin": "18:00",
      "horarioId": 21,
      "franjaId": 80,
      "detalle": "El profesor ya tiene otra clase en ese horario"
    }
  ]
}
```

### 8.4 Listar y filtrar

`GET /solicitudes-horario?estado=PENDIENTE&profesorId=7&desde=2026-11-01&hasta=2026-11-30` con el token de `admin-b@mancomunidad.local`.

```json
[
  {
    "id": 9,
    "tipo": "MODIFICAR",
    "estado": "PENDIENTE",
    "profesor": { "id": 7, "nombre": "Luis", "apellidos": "Sanz" },
    "horarioId": 21,
    "franjaId": 80,
    "asignatura": { "id": 12, "nombre": "Coro", "curso": "1º", "grupo": "A",
      "centros": [{ "id": 12, "nombre": "Centro Demo B", "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" } }] },
    "diaSemanaPropuesto": "MARTES",
    "horaInicioPropuesta": "17:00",
    "horaFinPropuesta": "18:00",
    "motivo": "Cambio de aula por obras en el aula 3",
    "createdAt": "2026-11-26T09:30:00Z",
    "version": 0
  }
]
```

`GET /solicitudes-horario/mias` devuelve las del profesor autenticado con los mismos filtros de estado y fechas.

### 8.5 Aprobar

`POST /solicitudes-horario/9/resolver` con el token de `admin-b@mancomunidad.local`.

```json
{
  "decision": "APROBAR",
  "respuestaAdmin": "Aprobado; el aula 2 queda libre"
}
```

```json
{
  "id": 9,
  "tipo": "MODIFICAR",
  "estado": "APROBADA",
  "profesor": { "id": 7, "nombre": "Luis", "apellidos": "Sanz" },
  "horarioId": 21,
  "franjaId": 80,
  "asignatura": { "id": 12, "nombre": "Coro", "curso": "1º", "grupo": "A",
    "centros": [{ "id": 12, "nombre": "Centro Demo B", "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" } }] },
  "diaSemanaPropuesto": "MARTES",
  "horaInicioPropuesta": "17:00",
  "horaFinPropuesta": "18:00",
  "aulaPropuesta": "Aula 2",
  "motivo": "Cambio de aula por obras en el aula 3",
  "respuestaAdmin": "Aprobado; el aula 2 queda libre",
  "resueltaPor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "resueltaAt": "2026-11-26T10:15:00Z",
  "version": 1
}
```

La franja 80 queda con `diaSemana: "MARTES"`, `horaInicio: "17:00"`, `horaFin: "18:00"` y `aula: "Aula 2"`, y `actualizadoPor` es el administrador. La operación es atómica: si la revalidación falla, responde `422`, la solicitud sigue `PENDIENTE` y el horario no cambia.

### 8.6 Rechazar y cancelar

Rechazo:

```json
{
  "decision": "RECHAZAR",
  "respuestaAdmin": "El aula 2 también está ocupada en esa hora"
}
```

La solicitud queda `RECHAZADA` con la respuesta y no toca el horario.

Cancelación por el profesor, sin cuerpo:

```http
POST /solicitudes-horario/9/cancelar
```

```json
{
  "id": 9,
  "estado": "CANCELADA",
  "respuestaAdmin": "Cancelada por el profesor",
  "resueltaPor": { "id": 7, "nombre": "Luis", "apellidos": "Sanz" },
  "resueltaAt": "2026-11-26T09:45:00Z"
}
```

### 8.7 Resumen del panel

`GET /solicitudes-horario/mias/resumen` con el token del profesor:

```json
{
  "pendientes": 2,
  "resueltasRecientes": 1,
  "diasVentana": 7
}
```

### 8.8 Errores habituales

- Crear sobre un horario en `BORRADOR`: `409` con título `Horario en borrador`.
- Curso `CERRADO`: `409` con título `Curso cerrado`.
- Duplicar una solicitud pendiente de la misma franja o de la misma creación: `409` con título `Solicitud pendiente`.
- Resolver o cancelar una solicitud ya resuelta: `409` con título `Solicitud resuelta`.
- Franja, horario, asignatura o solicitud de otra mancomunidad: `404`.
- El administrador intenta crear o cancelar: `403`; el profesor intenta listar todo o resolver: `403`.

## 9. Observaciones

`POST /observaciones`

```json
{
  "alumnoId": 40,
  "asignaturaId": 8,
  "tipo": "ACADEMICA",
  "texto": "Ha mejorado la lectura a primera vista.",
  "fecha": "2026-11-03"
}
```

```json
{
  "id": 120,
  "alumnoId": 40,
  "profesorId": 7,
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "tipo": "ACADEMICA",
  "texto": "Ha mejorado la lectura a primera vista.",
  "fecha": "2026-11-03",
  "version": 0
}
```

Si se omite `cursoEscolarId`, el servicio lo infiere de `fecha`. Cuando la fecha no cae en un único curso, responde `422` y exige indicarlo ([[ADR-018 - Curso escolar en las observaciones]]):

```json
{
  "type": "https://api.mancomunidad.local/errors/regla-negocio",
  "title": "Regla de negocio incumplida",
  "status": 422,
  "detail": "Indica cursoEscolarId: la fecha no pertenece a un único curso",
  "instance": "/api/v1/observaciones",
  "traceId": "..."
}
```

## 10. Preparaciones

`POST /preparaciones` crea la cabecera. El contenido ya no va aquí: se reparte en bloques ordenados ([[ADR-041 - Bloques de preparación y guardado incremental]]).

```json
{
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "fecha": "2026-11-10",
  "titulo": "Lectura rítmica",
  "objetivos": "Trabajar el compás de 6/8",
  "recursos": "Pizarra y partituras",
  "estado": "BORRADOR"
}
```

```json
{
  "id": 31,
  "profesorId": 7,
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "fecha": "2026-11-10",
  "titulo": "Lectura rítmica",
  "objetivos": "Trabajar el compás de 6/8",
  "recursos": "Pizarra y partituras",
  "estado": "BORRADOR",
  "version": 0,
  "bloques": []
}
```

`POST /preparaciones/31/bloques` autoguarda un bloque nuevo. El servidor asigna el siguiente `orden` y devuelve la `version` del bloque y la de la preparación:

```json
{
  "titulo": "Calentamiento",
  "fechaInicio": "2026-11-10",
  "fechaFin": "2026-11-10",
  "contenido": "<p>Calentamiento y <strong>lectura rítmica</strong>.</p><table><thead><tr><th>Ejercicio</th><th>Compás</th></tr></thead><tbody><tr><td>1</td><td>6/8</td></tr><tr><td>2</td><td>6/8</td></tr></tbody></table>"
}
```

```json
{
  "id": 90,
  "preparacionId": 31,
  "orden": 1,
  "titulo": "Calentamiento",
  "fechaInicio": "2026-11-10",
  "fechaFin": "2026-11-10",
  "contenido": "<p>Calentamiento y <strong>lectura rítmica</strong>.</p><table><thead><tr><th>Ejercicio</th><th>Compás</th></tr></thead><tbody><tr><td>1</td><td>6/8</td></tr><tr><td>2</td><td>6/8</td></tr></tbody></table>",
  "version": 0,
  "preparacionVersion": 1
}
```

`PUT /preparaciones/31/bloques/90` es el autoguardado de ese bloque. Solo incrementa la `version` del bloque:

```json
{
  "titulo": "Calentamiento y ritmo",
  "fechaInicio": "2026-11-10",
  "fechaFin": "2026-11-10",
  "contenido": "<p>Calentamiento, <strong>lectura rítmica</strong> y palmas.</p>",
  "version": 0
}
```

```json
{
  "id": 90,
  "preparacionId": 31,
  "orden": 1,
  "titulo": "Calentamiento y ritmo",
  "fechaInicio": "2026-11-10",
  "fechaFin": "2026-11-10",
  "contenido": "<p>Calentamiento, <strong>lectura rítmica</strong> y palmas.</p>",
  "version": 1,
  "preparacionVersion": 1
}
```

Un autoguardado con la `version` del bloque desactualizada responde `409` y devuelve las versiones actuales para que la interfaz resuelva el conflicto:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Conflicto de versión",
  "status": 409,
  "detail": "El bloque ha sido modificado en otra pestaña",
  "instance": "/api/v1/preparaciones/31/bloques/90",
  "traceId": "...",
  "versionesActuales": { "preparacion": 1, "bloque": 1 }
}
```

`PUT /preparaciones/31` es el **guardado completo**: cabecera y todos los bloques en una transacción, con la `version` de la preparación. Es la red de seguridad antes de salir o recargar.

```json
{
  "titulo": "Lectura rítmica",
  "objetivos": "Trabajar el compás de 6/8",
  "recursos": "Pizarra y partituras",
  "estado": "PREPARADA",
  "version": 1,
  "bloques": [
    {
      "id": 90,
      "orden": 1,
      "titulo": "Calentamiento y ritmo",
      "fechaInicio": "2026-11-10",
      "fechaFin": "2026-11-10",
      "contenido": "<p>Calentamiento, <strong>lectura rítmica</strong> y palmas.</p>",
      "version": 1
    },
    {
      "id": 91,
      "orden": 2,
      "titulo": "Actividad final",
      "fechaInicio": "2026-11-10",
      "fechaFin": "2026-11-10",
      "contenido": "<p>Interpretación en grupo.</p>",
      "version": 0
    }
  ]
}
```

```json
{
  "id": 31,
  "profesorId": 7,
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "fecha": "2026-11-10",
  "titulo": "Lectura rítmica",
  "objetivos": "Trabajar el compás de 6/8",
  "recursos": "Pizarra y partituras",
  "estado": "PREPARADA",
  "version": 2,
  "bloques": [
    { "id": 90, "orden": 1, "titulo": "Calentamiento y ritmo", "version": 1 },
    { "id": 91, "orden": 2, "titulo": "Actividad final", "version": 0 }
  ]
}
```

`PUT /preparaciones/31/bloques/orden` reordena la lista completa. Incrementa la `version` de la preparación y exige enviarla:

```json
{
  "version": 2,
  "bloqueIds": [91, 90]
}
```

```json
{
  "id": 31,
  "version": 3,
  "bloques": [
    { "id": 91, "orden": 1, "titulo": "Actividad final", "version": 0 },
    { "id": 90, "orden": 2, "titulo": "Calentamiento y ritmo", "version": 1 }
  ]
}
```

`DELETE /preparaciones/31/bloques/90` elimina el bloque, compacta el `orden` de los siguientes e incrementa la `version` de la preparación. Una preparación admite como máximo **100 bloques**; superarlo responde `422`.

## 11. Plataforma

`POST /plataforma/mancomunidades` crea la mancomunidad, su curso inicial y el primer administrador en una transacción.

```json
{
  "nombre": "Mancomunidad B",
  "codigo": "MB",
  "tipo": "IDIOMAS",
  "duracionMaximaFranjaMin": 90,
  "primerAdministrador": {
    "nombre": "Carlos",
    "apellidos": "Pérez",
    "email": "carlos@example.com"
  }
}
```

```json
{
  "id": 2,
  "nombre": "Mancomunidad B",
  "codigo": "MB",
  "tipo": "IDIOMAS",
  "duracionMaximaFranjaMin": 90,
  "estado": "ACTIVA",
  "cursoInicial": {
    "id": 4,
    "codigo": "2026-2027",
    "estado": "ACTIVO"
  },
  "administrador": {
    "usuarioId": 9,
    "rol": "ADMINISTRADOR"
  },
  "version": 0
}
```

## 12. Aislamiento entre mancomunidades

Con un token de la mancomunidad B, `GET /alumnos/40` —que pertenece a la mancomunidad A— responde `404` con el mismo cuerpo que un recurso inexistente:

```json
{
  "type": "https://api.mancomunidad.local/errors/no-encontrado",
  "title": "Recurso no encontrado",
  "status": 404,
  "detail": "El recurso no existe",
  "instance": "/api/v1/alumnos/40",
  "traceId": "..."
}
```

La respuesta no distingue entre «no existe» y «es de otra mancomunidad». Lo mismo aplica a escrituras, también para el administrador.

## 13. Días no lectivos

`POST /dias-no-lectivos` con `centroId` nulo marca el rango para toda la mancomunidad y cancela las sesiones `PROGRAMADA` sin asistencia de su ámbito ([[ADR-036 - Calendario con rangos, tipos y origen manual]]):

```json
{
  "cursoEscolarId": 3,
  "fechaInicio": "2026-12-21",
  "fechaFin": "2027-01-07",
  "centroId": null,
  "tipo": "VACACIONES",
  "nombre": "Vacaciones de Navidad"
}
```

```json
{
  "diasCreados": 18,
  "sesionesCanceladas": 42,
  "dias": [
    {
      "id": 14,
      "cursoEscolarId": 3,
      "fecha": "2026-12-21",
      "centroId": null,
      "tipo": "VACACIONES",
      "nombre": "Vacaciones de Navidad",
      "version": 0
    }
  ]
}
```

El generador de sesiones omite las franjas cuya fecha y centro estén cubiertos, tanto por un día global (`centroId: null`) como por un día de ese centro.

Un rango con alguna fecha duplicada para el mismo ámbito responde `409` y no crea ninguna fila:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Día no lectivo duplicado",
  "status": 409,
  "detail": "Ya existe un día no lectivo para una o más fechas del rango",
  "instance": "/api/v1/dias-no-lectivos",
  "fechasDuplicadas": ["2026-12-25", "2026-12-26"],
  "traceId": "..."
}
```

`DELETE /dias-no-lectivos?cursoEscolarId=3&centroId=&desde=2026-12-21&hasta=2027-01-07` elimina el rango completo y devuelve `200` con `diasEliminados`; no reactiva las sesiones ya canceladas.

## 13.1 Ausencias del profesor

`POST /ausencias` solicita unos asuntos propios ([[ADR-037 - Ausencias del profesor y huelgas]]):

```json
{
  "cursoEscolarId": 3,
  "tipo": "ASUNTOS_PROPIOS",
  "fechaInicio": "2026-11-16",
  "fechaFin": "2026-11-16",
  "motivo": "Asunto personal"
}
```

```json
{
  "id": 7,
  "cursoEscolarId": 3,
  "profesorId": 21,
  "tipo": "ASUNTOS_PROPIOS",
  "fechaInicio": "2026-11-16",
  "fechaFin": "2026-11-16",
  "motivo": "Asunto personal",
  "estado": "PENDIENTE",
  "solicitadaPor": 21,
  "sesionesAfectadas": 4,
  "version": 0
}
```

La administración la aprueba con `POST /ausencias/7/aprobar`:

```json
{
  "respuestaAdmin": "Aprobado; se asigna sustituto para las cuatro sesiones"
}
```

```json
{
  "id": 7,
  "estado": "APROBADA",
  "resueltaPor": 9,
  "resueltaAt": "2026-11-09T10:15:00Z",
  "sesionesAfectadas": 4,
  "version": 1
}
```

Una ausencia solapada con otra `PENDIENTE` o `APROBADA` del mismo profesor responde `409`. Aprobar no cancela sesiones: la administración crea después una [[Sustitución]] o cancela las sesiones `PROGRAMADA` afectadas.

`POST /cursos-escolares/3/cerrar` no borra datos: cancela las sesiones `PROGRAMADA` sin asistencia y congela horarios y matrículas ([[ADR-024 - Cierre y reapertura de curso escolar]]):

```json
{
  "sesionesCanceladas": 12,
  "horariosCongelados": 8,
  "estado": "CERRADO"
}
```

`POST /cursos-escolares/3/reabrir` exige motivo y, si hay otro curso activo, lo cierra en la misma transacción:

```json
{
  "motivo": "Se reabre para corregir el cierre anticipado del trimestre"
}
```

```json
{
  "id": 3,
  "estado": "ACTIVO",
  "cursoCerradoEnMismaTransaccion": 4,
  "version": 3
}
```

## 14. Sesiones y asistencia

`POST /sesiones` con una sesión puntual exige `centroId`, que debe ser uno de los centros de la asignatura; en las sesiones generadas se hereda de la franja. `GET /sesiones?centroId=12` filtra por centro:

```json
{
  "asignaturaId": 8,
  "centroId": 12,
  "cursoEscolarId": 3,
  "fecha": "2026-11-03",
  "horaInicio": "16:00",
  "horaFin": "17:00"
}
```

La respuesta incluye `centro` con su `municipio: { id, nombre, color }`:

```json
{
  "id": 301,
  "asignaturaId": 8,
  "centro": {
    "id": 12,
    "nombre": "Centro Alcalá",
    "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
  },
  "cursoEscolarId": 3,
  "fecha": "2026-11-03",
  "horaInicio": "16:00",
  "horaFin": "17:00",
  "estado": "PROGRAMADA",
  "version": 0
}
```

`POST /sesiones/301/cancelar` cancela una sesión `PROGRAMADA` y exige un motivo de 10–500 caracteres:

```json
{
  "motivo": "El profesor está de baja"
}
```

```json
{
  "id": 301,
  "estado": "CANCELADA",
  "centro": {
    "id": 12,
    "nombre": "Centro Alcalá",
    "municipio": { "id": 5, "nombre": "Alcalá de Henares", "color": "#2E7D32" }
  },
  "canceladaPor": { "id": 7, "nombre": "Ana" },
  "canceladaAt": "2026-11-03T09:00:00Z",
  "motivoCancelacion": "El profesor está de baja",
  "version": 1
}
```

Intentar guardar la lista en una sesión cancelada responde `409`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Estado incompatible",
  "status": 409,
  "detail": "Una sesión cancelada no admite asistencias",
  "instance": "/api/v1/sesiones/301/asistencias",
  "traceId": "..."
}
```

`GET /asistencias/resumen?alumnoId=40&asignaturaId=8&cursoEscolarId=3&historico=true` devuelve los contadores en vivo y, si la matrícula ya fue purgada, los anonimizados de [[Resumen de asistencia]]:

```json
{
  "alumnoId": 40,
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "sesiones": 28,
  "presentes": 24,
  "ausentes": 2,
  "ausenciasJustificadas": 1,
  "retrasos": 1,
  "minutosRetraso": 10,
  "historico": true
}
```

## 15. Sustituciones

`POST /sustituciones` crea una sustitución y reasigna las sesiones `PROGRAMADA` sin lista del periodo ([[ADR-025 - Sustituciones y cambio de titular]]):

```json
{
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "profesorTitularId": 7,
  "profesorSustitutoId": 15,
  "desde": "2026-11-10",
  "hasta": "2026-11-21",
  "motivo": "Baja médica del titular"
}
```

```json
{
  "id": 6,
  "asignatura": {
    "id": 8,
    "nombre": "Coro",
    "curso": "1º",
    "grupo": "B",
    "centros": [
      {
        "id": 12,
        "nombre": "Centro Demo",
        "municipio": { "id": 3, "nombre": "Valencia", "color": "#1E88E5" }
      }
    ]
  },
  "cursoEscolar": {
    "id": 3,
    "codigo": "2026-2027",
    "fechaInicio": "2026-09-01",
    "fechaFin": "2027-06-30",
    "estado": "ACTIVO",
    "version": 0
  },
  "profesorTitular": {
    "id": 7,
    "nombre": "Ana",
    "apellidos": "Pérez",
    "email": "profesor@mancomunidad.local"
  },
  "profesorSustituto": {
    "id": 15,
    "nombre": "Luis",
    "apellidos": "Gómez",
    "email": "sustituto@mancomunidad.local"
  },
  "desde": "2026-11-10",
  "hasta": "2026-11-21",
  "motivo": "Baja médica del titular",
  "estado": "ACTIVA",
  "anuladaAt": null,
  "anuladaPor": null,
  "motivoAnulacion": null,
  "sesionesReasignadas": 4,
  "sesiones": [],
  "version": 0
}
```

`GET /sustituciones/{id}` añade las sesiones afectadas:

```json
{
  "id": 6,
  "sesiones": [
    {
      "id": 91,
      "fecha": "2026-11-10",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "estado": "PROGRAMADA",
      "profesorId": 15
    }
  ]
}
```

Un sustituto con un solape en su horario `FINALIZADO` responde `422` con `conflictos`:

```json
{
  "type": "about:blank",
  "title": "Operación no permitida",
  "status": 422,
  "detail": "El sustituto no está disponible en todas las franjas",
  "instance": "/api/v1/sustituciones",
  "traceId": "...",
  "conflictos": [
    {
      "tipo": "HORARIO_SUSTITUTO_SOLAPADO",
      "diaSemana": "MARTES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "horarioId": 29,
      "asignaturaId": 8,
      "detalle": "El sustituto ya tiene una franja finalizada en ese horario"
    }
  ]
}
```

Los tipos de conflicto son `SUSTITUCION_ASIGNATURA_SOLAPADA`, `SUSTITUCION_SUSTITUTO_SOLAPADA`, `HORARIO_SUSTITUTO_SOLAPADO` y `SESION_SUSTITUTO_SOLAPADA`. Los dos primeros incluyen `sustitucionId`, `desde` y `hasta`; el de horario incluye `diaSemana`, `horaInicio`, `horaFin` y `horarioId`; el de sesión incluye `fecha`, `horaInicio`, `horaFin` y `profesorId`.

`PUT /sustituciones/6` edita el periodo o el motivo mientras siga `ACTIVA`:

```json
{
  "desde": "2026-11-10",
  "hasta": "2026-11-28",
  "motivo": "Baja médica del titular",
  "version": 0
}
```

Al ampliar el periodo se reasignan las sesiones nuevas; al acortarlo, las `PROGRAMADA` que quedan fuera vuelven al titular. La respuesta es la sustitución actualizada con `version` incrementada.

`POST /sustituciones/6/anular` revierte las sesiones `PROGRAMADA` desde la fecha de la operación y conserva las ya abiertas:

```json
{
  "motivo": "El titular se reincorpora antes de lo previsto",
  "version": 1
}
```

```json
{
  "id": 6,
  "estado": "ANULADA",
  "anuladaPor": {
    "id": 3,
    "nombre": "Ana",
    "apellidos": "Ruiz",
    "email": "admin-b@mancomunidad.local"
  },
  "anuladaAt": "2026-11-18T08:00:00",
  "motivoAnulacion": "El titular se reincorpora antes de lo previsto",
  "sesionesReasignadas": 0,
  "version": 2
}
```

`GET /sustituciones?asignaturaId=8&estado=ACTIVA&desde=2026-11-01&hasta=2026-11-30` devuelve las sustituciones que solapan el rango. `GET /mis-sustituciones`, con el token de un profesor, devuelve las suyas como titular o sustituto, incluidas las anuladas.

## 16. Seguridad y sesiones

`POST /auth/login` con una contraseña temporal vigente no emite tokens de negocio: devuelve el flag y un token limitado, sin cookie de refresh:

```json
{
  "debeCambiarPassword": true,
  "passwordChangeToken": "…",
  "usuario": { "id": 7, "nombre": "Ana", "apellidos": "Pérez", "email": "ana@example.com", "emailVerificado": true }
}
```

`PATCH /auth/password` con ese token no pide la contraseña anterior y responde `204`:

```http
PATCH /api/v1/auth/password
Authorization: Bearer <passwordChangeToken>
Content-Type: application/json

{ "passwordNueva": "NuevaPassword123!" }
```

Si la temporal ha caducado, tanto el login como el cambio responden `403`:

```json
{
  "type": "https://api.mancomunidad.local/errors/prohibido",
  "title": "Contraseña temporal caducada",
  "status": 403,
  "detail": "La contraseña temporal ha caducado. Solicita una nueva.",
  "instance": "/api/v1/auth/login",
  "traceId": "..."
}
```

Reutilizar el token de cambio después de cambiar la contraseña responde `401` porque `tokenVersion` ya cambió. El token tampoco sirve como Bearer en `/auth/me` ni en `/auth/cambiar-mancomunidad`.

`POST /auth/solicitar-recuperacion` responde siempre `202` con el mismo cuerpo, exista o no la cuenta y esté o no verificado el email:

```json
{
  "email": "ana@example.com"
}
```

```json
{
  "mensaje": "Si la cuenta existe y su email está verificado, recibirás un enlace en unos minutos."
}
```

El correo solo sale si la cuenta está activa y verificada. El enlace apunta a la pantalla pública con el token en la query; en desarrollo se lee en Mailpit (`http://localhost:8025`):

```text
http://localhost:4200/restablecer-password?token=…
```

`POST /auth/restablecer-password` canjea el token del enlace y responde `204`; después se entra por el login normal con la contraseña nueva:

```json
{
  "token": "…",
  "passwordNueva": "NuevaPassword123!"
}
```

Un token usado, caducado o inexistente responde `400` con un mensaje genérico:

```json
{
  "type": "https://api.mancomunidad.local/errors/solicitud-invalida",
  "title": "Enlace de recuperación no válido",
  "status": 400,
  "detail": "El enlace no es válido o ha caducado. Solicita uno nuevo.",
  "instance": "/api/v1/auth/restablecer-password",
  "traceId": "..."
}
```

`POST /auth/verificar-email` confirma la dirección del alta o del cambio. El token solo viaja en el correo y aquí se envía en el cuerpo:

```http
POST /api/v1/auth/verificar-email
Content-Type: application/json

{ "token": "v1_7f3c…" }
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "email": "ana@example.com",
  "emailVerificado": true,
  "cambioAplicado": false
}
```

`cambioAplicado = false` corresponde a la verificación del alta: solo se marca el email como verificado y no se revocan sesiones. Cuando el enlace confirma un cambio de dirección, la respuesta devuelve `cambioAplicado = true`, la dirección nueva en `email` y todas las sesiones quedan revocadas; hay que volver a iniciar sesión.

Un token inexistente, usado, caducado o de una cuenta inactiva responde `400` con un mensaje genérico:

```json
{
  "type": "https://api.mancomunidad.local/errors/solicitud-invalida",
  "title": "Enlace de verificación no válido",
  "status": 400,
  "detail": "El enlace no es válido o ha caducado. Solicita uno nuevo.",
  "instance": "/api/v1/auth/verificar-email",
  "traceId": "..."
}
```

`PATCH /auth/email` inicia un cambio de dirección; no lo aplica hasta confirmar el enlace enviado a la dirección nueva. Exige la contraseña actual:

```http
PATCH /api/v1/auth/email
Authorization: Bearer <accessToken>
Content-Type: application/json

{ "password": "ClaveActual1", "emailNuevo": "ana.ruiz@example.com" }
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "emailActual": "ana@example.com",
  "emailPendiente": "ana.ruiz@example.com",
  "expiraAt": "2026-11-18T10:00:00",
  "mensaje": "Confirma la dirección nueva desde el correo recibido"
}
```

Mientras el cambio está pendiente, el login y la recuperación siguen usando `ana@example.com`. Una dirección que ya pertenece a otra cuenta responde `409` sin revelar datos de esa cuenta; una contraseña incorrecta responde `400` con título `Contraseña actual incorrecta`; repetir la dirección actual responde `422`.

El reenvío de la verificación responde siempre `202`, exista o no una verificación pendiente:

```http
POST /api/v1/auth/reenviar-verificacion
Authorization: Bearer <accessToken>
```

```json
{ "mensaje": "Si tu cuenta necesita verificar una dirección, recibirás un enlace en unos minutos." }
```

La cuarta petición dentro de la misma hora responde `429` con `Retry-After` y `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset`.

Cinco fallos de la misma cuenta (o veinte de la misma IP) en quince minutos bloquean el login durante quince minutos ([[ADR-014 - Bloqueo temporal de cuentas por intentos fallidos]]). El quinto fallo todavía responde `401`; el siguiente intento responde `429` con un detalle genérico, exista o no el email:

```http
POST /api/v1/auth/login
Content-Type: application/json

{ "email": "ana@example.com", "password": "Incorrecta123!" }
```

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 899
X-RateLimit-Limit: 5
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1762333200
Content-Type: application/problem+json
```

```json
{
  "type": "https://api.mancomunidad.local/errors/demasiadas-peticiones",
  "title": "Demasiadas peticiones",
  "status": 429,
  "detail": "Has superado el límite de peticiones. Inténtalo más tarde.",
  "instance": "/api/v1/auth/login",
  "traceId": "..."
}
```

Un login correcto limpia los fallos de la cuenta pero no los de la IP; el reset del administrador (`POST /usuarios/{id}/reset-password`) deja un evento `DESBLOQUEO` y también limpia el bloqueo. Las sesiones ya abiertas siguen válidas.

Un refresh ya rotado se considera reutilización: se revoca la familia completa, se incrementa `tokenVersion`, se registra `REUTILIZACION_REFRESH` y se responde `401` genérico ([[ADR-030 - Detección de reutilización de refresh tokens]]). El access token anterior deja de valer en menos de 60 segundos.

```json
{
  "type": "https://api.mancomunidad.local/errors/no-autorizado",
  "title": "Sesión no válida",
  "status": 401,
  "detail": "Vuelve a iniciar sesión",
  "instance": "/api/v1/auth/refresh",
  "traceId": "..."
}
```

Un cubo de rate limiting agotado responde `429` con `Retry-After` y sin revelar si la cuenta existe ([[ADR-032 - Rate limiting de extremos sensibles]]):

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 900
X-RateLimit-Limit: 3
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1762333200
Content-Type: application/problem+json
```

```json
{
  "type": "https://api.mancomunidad.local/errors/demasiadas-peticiones",
  "title": "Demasiadas peticiones",
  "status": 429,
  "detail": "Espera antes de volver a intentarlo",
  "instance": "/api/v1/auth/solicitar-recuperacion",
  "traceId": "..."
}
```

`POST /alumnos/40/matriculas` con `Idempotency-Key: 8f14e45f-ea4b-4c1e-9d6f-2b7a1c0d9e11`. Si la respuesta se pierde y se reintenta con la misma clave y cuerpo, devuelve la respuesta guardada sin duplicar la matrícula ([[ADR-033 - Idempotencia de peticiones sensibles]]):

```http
HTTP/1.1 201 Created
Location: /api/v1/matriculas/55
Idempotent-Replay: true
Content-Type: application/json
```

```json
{
  "id": 55,
  "alumnoId": 40,
  "asignaturaId": 8,
  "cursoEscolarId": 3,
  "estado": "ACTIVA",
  "version": 0
}
```

Reutilizar la clave con otro cuerpo o en otra ruta responde `409`:

```json
{
  "type": "https://api.mancomunidad.local/errors/conflicto",
  "title": "Clave de idempotencia reutilizada",
  "status": 409,
  "code": "CLAVE_IDEMPOTENCIA_REUTILIZADA",
  "detail": "La clave ya se usó para otra operación",
  "instance": "/api/v1/alumnos/40/matriculas",
  "traceId": "..."
}
```

`GET /auth/sesiones` muestra las familias activas sin tokens. La sesión actual se marca con `actual: true` y la mancomunidad se omite en las sesiones de plataforma:

```json
[
  {
    "familiaId": "6c1f0f1e-6b0f-4a7e-9f2a-1d4f0b8c9e21",
    "creadaAt": "2026-11-04T08:30:00Z",
    "ultimoUsoAt": "2026-11-04T09:10:00Z",
    "ip": "192.0.2.10",
    "userAgent": "Mozilla/5.0 …",
    "actual": true,
    "scope": "TENANT",
    "mancomunidad": { "id": 1, "nombre": "Mancomunidad A", "codigo": "a" }
  },
  {
    "familiaId": "b2a9c7d4-2f6e-4c3a-8e51-7a0d9c1b4f33",
    "creadaAt": "2026-11-03T18:00:00Z",
    "ultimoUsoAt": "2026-11-03T19:45:00Z",
    "ip": "198.51.100.7",
    "userAgent": "Mozilla/5.0 …",
    "actual": false,
    "scope": "PLATFORM"
  }
]
```

`POST /auth/logout-all` exige la contraseña actual, revoca todas las familias e incrementa `tokenVersion`; responde `204`:

```json
{
  "passwordActual": "ClaveActual1"
}
```

El bootstrap del primer superadministrador no es un endpoint. Se ejecuta una vez desde el despliegue y la contraseña se lee de un fichero secreto o de la consola ([[ADR-034 - Bootstrap del primer superadministrador]]):

```bash
java -jar app.jar --bootstrap-superadmin
```

```text
Superadministrador creado: admin@example.com
Cambio de contraseña obligatorio en la primera entrada.
```

## Relacionado

[[API REST]] · [[Multi-tenencia]] · [[Seguridad y autenticación]] · [[Modelo de datos]] · [[Requisitos funcionales]] · [[Día no lectivo]] · [[Ausencia del profesor]] · [[Municipio]] · [[Centro]] · [[Preparación de clase]] · [[Bloque de preparación]] · [[Asignatura]] · [[Opción de calificación]] · [[Evaluación]] · [[Calificación]] · [[Resumen de asistencia]] · [[Sustitución]] · [[ADR-009 - Multi-tenant con mancomunidad e identidad global]] · [[ADR-012 - Soporte de cuentas del superadministrador]] · [[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]] · [[ADR-016 - Horario editable por profesor y administrador]] · [[ADR-017 - Cancelación de sesiones y días no lectivos]] · [[ADR-018 - Curso escolar en las observaciones]] · [[ADR-019 - Resumen de asistencia y purga anonimizada]] · [[ADR-020 - Borrado de franjas y conservación de sesiones]] · [[ADR-021 - Validación de conflictos de alumno]] · [[ADR-022 - Conflictos de profesor entre mancomunidades]] · [[ADR-023 - Copia de horario al curso siguiente]] · [[ADR-024 - Cierre y reapertura de curso escolar]] · [[ADR-025 - Sustituciones y cambio de titular]] · [[ADR-026 - Baja de alumno a mitad de curso]] · [[ADR-027 - MFA y riesgo aceptado del superadministrador]] · [[ADR-028 - Verificación y cambio de email]] · [[ADR-029 - Claves JWT, rotación y secretos]] · [[ADR-030 - Detección de reutilización de refresh tokens]] · [[ADR-031 - Límite de sesiones concurrentes y cierre global]] · [[ADR-032 - Rate limiting de extremos sensibles]] · [[ADR-033 - Idempotencia de peticiones sensibles]] · [[ADR-034 - Bootstrap del primer superadministrador]] · [[ADR-036 - Calendario con rangos, tipos y origen manual]] · [[ADR-037 - Ausencias del profesor y huelgas]] · [[ADR-038 - Contenido enriquecido en preparaciones de clase]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-040 - Municipio y color único por municipio]] · [[ADR-041 - Bloques de preparación y guardado incremental]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]
