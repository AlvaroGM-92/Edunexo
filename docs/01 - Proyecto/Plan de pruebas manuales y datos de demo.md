---
tipo: documento
estado: borrador
fase: 1
actualizado: 2026-11-26
tags:
  - proyecto
  - pruebas
  - datos-demo
---

# Plan de pruebas manuales y datos de demo

> [!info] Alcance
> Seed estable para desarrollo y pruebas manuales. Se implementa en la Fase 1 junto con la migración inicial.

> [!info] Límites previstos
> Los cubos se prevén en `limite_peticion` con ventanas fijas: recuperación 3/hora por email y 10/hora por IP, verificación 3/hora, refresh 120/hora por familia y 600/hora por IP, escrituras 60/minuto y 1.000/hora, y soporte 60/hora. Al superar uno, la API responderá `429` Problem Details con `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset`; el mensaje será genérico y no revelará si el email existe. El login, el refresh, el logout y la selección de mancomunidad no consumirán el cubo de escrituras. Los cubos de recuperación y verificación se probarán contra `POST /auth/solicitar-recuperacion` y `POST /auth/reenviar-verificacion`; el de soporte se probará con sus endpoints en la Fase 9.

## 1. Datos de demo

Seed con **dos mancomunidades** para poder probar el aislamiento:

| Mancomunidad | Código | Tipo | Centros | Cursos |
| --- | --- | --- | --- | --- |
| Mancomunidad A | `demo-a` | `MUSICA` | 2 | `2026-2027` activo |
| Mancomunidad B | `demo-b` | `IDIOMAS` | 1 | `2026-2027` activo |

Por mancomunidad:

- 1 administrador de prueba (con `admin_plataforma = true` solo en `dev`).
- Varios municipios con colores distintos y únicos dentro de la mancomunidad, con al menos un municipio con dos centros.
- 3 profesores, uno compartido entre A y B para probar el aislamiento de conflictos.
- 5 asignaturas por mancomunidad (al menos una musical instrumental en A y una de idiomas en B).
- 20 alumnos en A y 10 en B, con tutores informados.
- Instrumentos solo en A.
- Horarios en `BORRADOR` y `FINALIZADO`, con franjas solapadas y no solapadas.
- Sesiones `PROGRAMADA`, `ABIERTA` y `CANCELADA`, y al menos un día no lectivo.
- Matrículas activas y alguna en `BAJA` para probar la purga.

## 2. Casos de prueba manual mínimos

- Login con 0, 1 y varias pertenencias.
- La home muestra el estado del backend: con el backend arriba aparece «Operativo» y la base de datos `UP`; al pararlo y reintentar, aparece el aviso de conexión.
- Cambio de mancomunidad sin volver a introducir la contraseña.
- Contraseña temporal y cambio obligatorio (activando el flag y una caducidad futura en la cuenta): el login no emitirá tokens de negocio, el token de cambio solo valdrá en `PATCH /auth/password`, el cambio no pedirá la anterior, la temporal caducará en 24 horas con `403` y el token no se podrá reutilizar.
- Reutilización de refresh, límite de 5 sesiones, `logout-all` y revocación de access tokens en menos de 60 segundos.
- Rate limiting con límites rebajados (`APP_RATE_ESCRITURAS_MINUTO=2`, `APP_RATE_REFRESH_FAMILIA=2`): la tercera escritura autenticada y el tercer refresh responden `429` con `Retry-After` y `X-RateLimit-*`; el login posterior responde `200`. Comprobar en `limite_peticion` que las claves son por usuario, familia e IP y que no hay emails en claro:

  ```sql
  SELECT clave, ventana_inicio, contador FROM limite_peticion ORDER BY id DESC LIMIT 10;
  ```
- JWKS público sin componentes privados y rechazo de tokens HS256.
- Recuperación por email (3.4) y bloqueo por intentos fallidos (3.6).
- Alta y edición de usuarios, municipios, centros, asignaturas, alumnos e instrumentos.
- Color único por mancomunidad: repetir un color responde `409` y el horario muestra color y nombre del municipio.
- Preparación por bloques: autoguardar un bloque, reordenar, recargar y recuperar todo con el guardado completo.
- Matrícula, baja y reactivación.
- Montaje, finalización, solicitud, aprobación/rechazo y reapertura de un horario.
- Conflicto de alumno entre grupos distintos.
- Copia de horario al curso siguiente.
- Sustitución de un profesor y reasignación de sesiones.
- Cancelación de una clase y gestión de días no lectivos.
- Cierre y reapertura de curso.
- Purga de historial tras 2 años de baja.
- Exportación lógica por mancomunidad.
- Aislamiento: un usuario de A no ve datos de B cambiando IDs.
- CI: abrir un PR a `main` y comprobar que pasan los cuatro jobs (backend, migraciones Flyway, frontend e imágenes Docker); el merge queda bloqueado si alguno falla.
- CD: crear una etiqueta `v*` y comprobar que `cd.yml` publica las imágenes `backend` y `frontend` en GHCR; con `DEPLOY_ENABLED=true` y los secretos `DEPLOY_*`, el servidor actualiza el stack y `/actuator/health` responde `UP`.

### Usuarios y pertenencias (sub-fase 3.1)

Entra con `admin-b@mancomunidad.local` y usa el access token de `demo-b` en todas las llamadas:

```bash
TOKEN=$(curl -s -H 'Content-Type: application/json' \
  -d '{"email":"admin-b@mancomunidad.local","password":"Admin1234!"}' \
  http://localhost:8080/api/v1/auth/login | jq -r '.accessToken')
```

- **Listado y filtros.** `GET /api/v1/usuarios?q=profesor&rol=PROFESOR&activo=true` devuelve solo las pertenencias de `demo-b`; `profesor@mancomunidad.local` (de `demo-a`) no aparece. En la pantalla `/admin/usuarios` los filtros, la paginación y el aviso de contraseña temporal coinciden con la API.
- **Alta.** `POST /api/v1/usuarios` con `{"nombre":"Nueva","apellidos":"Profesora","email":"nueva@test.local","rol":"PROFESOR"}` responde `201` con `Location`, `debeCambiarPassword: true`, `emailVerificado: false` y sin campo de contraseña. En MySQL, `password_temporal_expira_at` deberá estar 24 horas por delante y `usuario_mancomunidad` deberá tener una fila en `demo-b`.
- **Email duplicado.** Repetir el alta con `profesor-b@mancomunidad.local` responde `409` (`Conflicto`).
- **Reutilización de identidad.** Dar de alta `profesor@mancomunidad.local` desde `demo-b` responde `201`, reutiliza el `id` existente y **no** cambia su nombre, apellidos ni contraseña; solo añade la pertenencia a `demo-b`.
- **Edición y versión.** `PUT /api/v1/usuarios/{id}` con `{"nombre":"...","apellidos":"...","version":N}` cambia los datos; repetir con la versión anterior responde `409` con título `Conflicto de versión`.
- **Cambio de rol.** `PATCH /api/v1/usuarios/{id}/rol` con `{"rol":"ADMINISTRADOR","version":N}` responde `200`, incrementa `usuario_mancomunidad.token_version` y revoca los refresh de esa mancomunidad. El access token anterior del afectado deja de valer en menos de 60 segundos (`401` en `/auth/me`).
- **Último administrador.** Con una sola administradora activa en `demo-b`, intentar `PATCH .../rol` a `PROFESOR` o `PATCH .../estado` con `activo: false` sobre ella responde `422` (`Operación no permitida`). La autodesactivación se rechaza siempre.
- **Activación.** Desactivar y reactivar una pertenencia responde `200` y alterna `pertenencia.activo`; en ambos casos se revocan las sesiones de la pertenencia.
- **Reset.** `POST /api/v1/usuarios/{id}/reset-password` con `{"motivo":"El usuario ha olvidado su contraseña"}` responde `204`, deja `debe_cambiar_password = true`, caducidad de 24 h y revoca todas las sesiones. Un motivo de menos de 10 caracteres responde `400`; resetear la propia cuenta responde `422`.
- **Auditoría.**

  ```sql
  SELECT actor_id, usuario_afectado_id, mancomunidad_id, accion, motivo
  FROM auditoria_plataforma
  ORDER BY id DESC LIMIT 10;
  ```

  Deben aparecer `RESET_PASSWORD`, `CAMBIO_ROL`, `ACTIVACION_PERTENENCIA` y `DESACTIVACION_PERTENENCIA` con el actor y el tenant correctos, sin contraseñas ni tokens.
- **Aislamiento y rol.** `GET /api/v1/usuarios/{id_de_demo_a}` desde `demo-b` responde `404` (`Recurso no encontrado`). El mismo listado con el token de `profesor-b@mancomunidad.local` responde `403`.
- **Zona horaria.** Tras el alta o el reset, comparar `password_temporal_expira_at` con `UTC_TIMESTAMP(6)`:

  ```sql
  SELECT TIMESTAMPDIFF(HOUR, UTC_TIMESTAMP(6), password_temporal_expira_at) AS horas
  FROM usuario WHERE email = 'nueva@test.local';
  ```

  Debe devolver `23` o `24`, no `22`.

### Municipios y centros (sub-fase 3.2)

Usa el mismo token de `admin-b@mancomunidad.local` sobre `demo-b`:

```bash
TOKEN=$(curl -s -H 'Content-Type: application/json' \
  -d '{"email":"admin-b@mancomunidad.local","password":"Admin1234!"}' \
  http://localhost:8080/api/v1/auth/login | jq -r '.accessToken')
```

- **Listado y detalle.** `GET /api/v1/municipios` devuelve solo los municipios de `demo-b` ordenados por nombre. `GET /api/v1/municipios/{id}` incluye `centros`; el de `demo-a` responde `404` desde el token de `demo-b`. `GET /api/v1/centros` incluye el municipio con su color.
- **Alta sin color.** `POST /api/v1/municipios` con `{"nombre":"Alcalá de Henares"}` responde `201` y asigna el primer color libre de la paleta (`#B71C1C` si solo está ocupado `#1565C0`). En la pantalla `/admin/municipios` el color aparece junto al nombre.
- **Normalización.** Un alta con `{"nombre":"Parla","color":"#2e7d32"}` responde `201` con `color: "#2E7D32"`.
- **Duplicados.** Repetir un nombre de la mancomunidad responde `409` (`Conflicto`). Repetir un color responde `409` con título `Color ya utilizado` y el nombre del municipio que lo usa.
- **Edición y versión.** `PUT /api/v1/municipios/{id}` con `{"nombre":"...","color":"#RRGGBB","version":N}` responde `200`; repetir con la versión anterior responde `409` (`Conflicto de versión`).
- **Desactivación con centros.** `PATCH /api/v1/municipios/{id}/estado` con `{"activo":false,"version":N}` sobre el municipio que tiene centros activos responde `409` con título `Municipio con centros activos` y el recuento en `detail`.
- **Paleta agotada.** Crear municipios hasta ocupar los 16 colores de la paleta y volver a crear sin color responde `422` (`Operación no permitida`).
- **Alta de centro.** `POST /api/v1/centros` con `municipioId` de `demo-b` responde `201`; con un `municipioId` de `demo-a` responde `404`. Un municipio inactivo responde `422`.
- **Reasignación.** `PUT /api/v1/centros/{id}` con otro `municipioId` y `version` responde `200` y cambia `municipio` sin tocar el histórico. Si el centro conserva un municipio que acaba de quedar inactivo, la edición sigue permitida.
- **Dependencias de centro.** Con una asignatura activa asociada, un alumno activo y un profesor vinculado por `asignatura_profesor`, `PATCH /api/v1/centros/{id}/estado` con `activo: false` responde `409` con título `Centro con dependencias activas` y el detalle de los recuentos.
- **Aislamiento y rol.** Un municipio o centro de `demo-a` responde `404` desde `demo-b`. Con el token de `profesor-b@mancomunidad.local`, `GET /api/v1/municipios` y `GET /api/v1/centros` responden `403`.

### Cursos escolares (sub-fase 3.3)

Usa el token de `admin-b@mancomunidad.local` sobre `demo-b`. El seed debe crear el curso `2026-2027` en estado `ACTIVO`.

- **Listado y activo.** `GET /api/v1/cursos-escolares` devuelve el curso de `demo-b` y admite `estado`, `page`, `size` y `sort`. `GET /api/v1/cursos-escolares/activo` devuelve `2026-2027`; con el token de `profesor-b@mancomunidad.local` responde `200`, pero el listado y el alta responden `403`.
- **Alta.** `POST /api/v1/cursos-escolares` con `{"codigo":"2027-2028"}` responde `201` en `PLANIFICACION` con fechas `2027-09-01` y `2028-08-31`. Un código duplicado responde `409`; enviar solo `fechaInicio` responde `422`.
- **Edición.** `PUT /api/v1/cursos-escolares/{id}` con código o fechas y `version` responde `200`; una versión antigua responde `409`. Editar un curso `ACTIVO` o `CERRADO` responde `422`.
- **Activación.** `POST /api/v1/cursos-escolares/{id}/activar` sobre el curso planificado responde `200`, deja `2027-2028` como único `ACTIVO` y devuelve `cursoCerrado` con el preflight de `2026-2027`. Repetir la activación responde `200` con `cursoCerrado: null`.
- **Cierre.** `POST /api/v1/cursos-escolares/{id}/cerrar` con `Idempotency-Key` responde `200` con `sesionesCanceladas` y `horariosCongelados`. Sin cabecera responde `400`. Cerrar un curso en `PLANIFICACION` o ya `CERRADO` responde `409`.
- **Preflight.** Con una sesión `PROGRAMADA` sin asistencia, el cierre la deja `CANCELADA` con motivo «Cierre del curso»; una sesión `PROGRAMADA` con asistencia y una `ABIERTA`/`CERRADA` no se tocan.
- **Idempotencia.** Repetir el cierre con la misma clave, ruta y cuerpo devuelve la misma respuesta con `Idempotent-Replay: true`. La misma clave con otro cuerpo responde `409` (`CLAVE_IDEMPOTENCIA_REUTILIZADA`).
- **Reapertura.** `POST /api/v1/cursos-escolares/{id}/reabrir` con `{"motivo":"Corrección del acta final"}` y `Idempotency-Key` devuelve el curso `ACTIVO`; si había otro activo, lo cierra en la misma transacción. Las sesiones canceladas siguen canceladas. Un motivo de menos de 10 caracteres responde `422`.
- **Auditoría.** Tras activar, cerrar y reabrir, `SELECT accion, actor_id, mancomunidad_id FROM auditoria_plataforma ORDER BY id DESC LIMIT 3` muestra `ACTIVACION_CURSO`, `CIERRE_CURSO` y `REAPERTURA_CURSO`.
- **Aislamiento.** Un curso de `demo-a` responde `404` desde el token de `demo-b`.

### Recuperación de contraseña (sub-fase 3.4)

Requiere backend y Mailpit levantados (`docker compose up -d`), el frontend en `http://localhost:4200` y la bandeja de Mailpit en `http://localhost:8025`.

- **Solicitud uniforme.** `POST /api/v1/auth/solicitar-recuperacion` con `admin@mancomunidad.local` y con un email inexistente devuelve el mismo `202` y el mismo cuerpo. En Mailpit solo aparece el correo de la cuenta existente y verificada.
- **Solo email verificado.** Las cuentas del seed nacerán con `email_verificado = TRUE`. Para probar el caso contrario, da de alta una cuenta nueva desde la administración (nacerá sin verificar): la solicitud responderá `202` pero no enviará correo hasta confirmar la verificación.
- **Enlace de un solo uso.** Abrir el enlace del correo, elegir `NuevaPassword123!` y confirmar. Responde `204`, la pantalla vuelve al login y la contraseña nueva entra. Reabrir el mismo enlace responde `400` con título `Enlace de recuperación no válido`.
- **Invalidación al pedir otro.** Solicitar dos enlaces seguidos; el primero deja de valer y solo el segundo restablece.
- **Caducidad.** `UPDATE token_recuperacion_password SET expires_at = UTC_TIMESTAMP(6) - INTERVAL 1 MINUTE WHERE usado = FALSE;` y usar el enlace: `400`.
- **Revocación de sesiones.** Con una sesión abierta de la cuenta, restablecer la contraseña; `POST /auth/refresh` con la cookie anterior responde `401` y el access token deja de valer.
- **Rate limiting.** Cuatro solicitudes seguidas para el mismo email en la misma hora: la cuarta responde `429` con `Retry-After` y un mensaje genérico. Para repetir, esperar la ventana o limpiar `limite_peticion`.
- **Auditoría.** `SELECT tipo FROM evento_seguridad WHERE usuario_id = … ORDER BY id DESC` muestra `RECUPERACION_SOLICITADA` y `RESTABLECIMIENTO_PASSWORD`; `SELECT accion, motivo FROM auditoria_plataforma …` muestra `RESTABLECIMIENTO_PASSWORD`. No hay token ni contraseña en `detalle`, `datos_anteriores` ni `datos_nuevos`.
- **Interfaz.** En `/login`, el enlace «¿Olvidaste tu contraseña?» abre la solicitud y la confirmación es genérica. La pantalla `/restablecer-password?token=…` valida la política y, al terminar, enlaza al login. Sin token muestra un aviso y no permite enviar.

### Verificación y cambio de email (sub-fase 3.5)

Requiere backend y Mailpit levantados y una cuenta nueva creada desde `/admin/usuarios`.

- **Alta con verificación pendiente.** `POST /api/v1/usuarios` con `{"nombre":"Verifica","apellidos":"Demo","email":"verifica@test.local","rol":"PROFESOR"}` responde `201` con `emailVerificado: false`. En MySQL, `SELECT email_nuevo, expira_at > UTC_TIMESTAMP(6) FROM verificacion_email WHERE usuario_id = …` muestra la dirección pendiente y una vigencia cercana a 24 horas. En Mailpit aparece el correo de verificación.
- **Token hasheado.** El enlace del correo lleva el token en claro; en `verificacion_email.token_hash` solo hay 64 caracteres hexadecimales. Abrir el enlace en `/verificar-email?token=…` confirma el alta con `cambioAplicado: false`, deja `usuario.email_verificado = TRUE` y `email_verificado_at` informado, y **no** revoca las sesiones abiertas.
- **Un solo uso y caducidad.** Reabrir el mismo enlace responde `400` con título `Enlace de verificación no válido`. Para probar la caducidad: `UPDATE verificacion_email SET expira_at = UTC_TIMESTAMP(6) - INTERVAL 1 MINUTE WHERE usado = FALSE;` y usar el enlace.
- **Recuperación deshabilitada hasta verificar.** Antes de confirmar, `POST /auth/solicitar-recuperacion` con la dirección nueva responde `202` pero no envía correo. Después de confirmar, envía el enlace de recuperación.
- **Cambio pendiente.** Con sesión de `admin@mancomunidad.local`, `PATCH /api/v1/auth/email` con `{"password":"Admin1234!","emailNuevo":"admin.nuevo@test.local"}` responde `202` con `emailActual`, `emailPendiente`, `expiraAt` y `mensaje`. El login y la recuperación siguen usando la dirección anterior; en Mailpit aparece el enlace dirigido a la nueva.
- **Doble confirmación.** Abrir el enlace de la dirección nueva: `POST /auth/verificar-email` responde `200` con `cambioAplicado: true`, `usuario.email` pasa a la dirección nueva, `email_verificado = TRUE`, se revocan todos los refresh con motivo `CAMBIO_EMAIL` y el access token anterior deja de valer. Se escribe `CAMBIO_EMAIL` en `evento_seguridad` y, si la dirección anterior estaba verificada, llega un aviso a la bandeja anterior.
- **Dirección ocupada.** Repetir `PATCH /auth/email` con `profesor@mancomunidad.local` responde `409` sin revelar datos de la otra cuenta. Enviar la misma dirección actual responde `422`; una contraseña incorrecta responde `400` con título `Contraseña actual incorrecta`.
- **Invalidación.** Pedir dos cambios seguidos: el primer enlace deja de valer y solo el segundo confirma.
- **Reenvío limitado.** `POST /api/v1/auth/reenviar-verificacion` responde siempre `202`; cuatro peticiones seguidas en la misma hora hacen que la cuarta responda `429` con `Retry-After`. Para repetir, esperar la ventana o limpiar `limite_peticion`.
- **Administrador sin acceso al email.** `PUT /api/v1/usuarios/{id}` solo cambia nombre y apellidos; no existe campo de email en el alta ni en la edición del administrador.
- **Purga.** `verificacion_email` elimina los tokens usados o caducados con más de 7 días de antigüedad en la tarea diaria.

### Bloqueo de login por intentos fallidos (sub-fase 3.6)

Requiere backend y MySQL levantados. Cada prueba debe ejecutarse con una cuenta y, si se repite, limpiar `evento_acceso` o esperar 15 minutos.

- **Bloqueo de cuenta.** Con `profesor@mancomunidad.local`, cinco `POST /api/v1/auth/login` con contraseña incorrecta responden `401`; el sexto, incluso con `Profesor1234!`, responde `429` con título `Demasiadas peticiones`, `Retry-After`, `X-RateLimit-Limit: 5` y un detalle genérico. En MySQL, `SELECT tipo, COUNT(*) FROM evento_acceso WHERE email = 'profesor@mancomunidad.local' GROUP BY tipo` muestra cinco `FALLIDO` y ningún `EXITOSO` nuevo.
- **Email inexistente.** Repetir con `no-existe@test.local`: el sexto intento responde el mismo `429`; el mensaje no distingue si la cuenta existe.
- **Sesiones intactas.** Antes de los fallos, iniciar sesión y guardar el access token. Tras el bloqueo, `GET /api/v1/auth/me` con ese token sigue respondiendo `200`; el bloqueo solo impide nuevos logins.
- **Limpieza por login correcto.** Tras cuatro fallos, un login correcto entra; otros cuatro fallos no bloquean (el éxito limpió los anteriores). El quinto fallo posterior vuelve a bloquear.
- **Bloqueo por IP.** Con `X-Forwarded-For: 198.51.100.10`, veinte fallos con emails distintos responden `401`; el intento veintiuno, con otro email y también desde esa IP, responde `429` con `X-RateLimit-Limit: 20`. Un login correcto desde esa IP no limpia el bloqueo.
- **Caducidad.** Tras bloquear una cuenta, `UPDATE evento_acceso SET ocurrido_at = ocurrido_at - INTERVAL 16 MINUTE WHERE email = 'profesor@mancomunidad.local' AND tipo = 'FALLIDO';` y el siguiente login correcto responde `200`.
- **Reset del administrador.** Con `admin-b@mancomunidad.local`, `POST /api/v1/usuarios/{id}/reset-password` de `profesor-b@mancomunidad.local` responde `204`; el login con la contraseña anterior responde `401` (credenciales), no `429`. En `evento_acceso` aparece un `DESBLOQUEO` con el `usuario_id` y la IP del administrador.
- **Purga.** Los eventos con más de 30 días se eliminan en la tarea diaria `EventoAccesoCleanup`; los recientes se conservan.
- **Interfaz.** El login muestra el `detail` genérico del `429`; no hay una pantalla específica de bloqueo ni un botón de desbloqueo para el administrador de mancomunidad.

### Asignaturas (sub-fase 4.1)

Requiere backend y MySQL levantados y al menos dos centros activos en `demo-a`. Las cuentas demo entran directamente.

- **Alta numérica.** `POST /api/v1/asignaturas` con `{"centroIds":[<centro A de demo-a>,<centro B de demo-a>],"nombre":"Lenguaje musical","curso":"1º","grupo":"A","tipo":"MUSICA","requiereInstrumento":false}` responde `201` con `centros` (cada uno con su `municipio` de `id`, `nombre` y `color`), `escalaCalificacion: "NUMERICA"`, `notaMinima: 0`, `notaMaxima: 10`, `notaAprobado: 5`, `decimales: 2`, `activo: true` y `version: 0`. El `Location` apunta a `/api/v1/asignaturas/{id}`.
- **Duplicado.** Repetir `nombre + curso + grupo` con cualquier `centroIds` responde `409` con título `Asignatura duplicada`. Cambiar solo el grupo o el curso sí se admite.
- **Centros obligatorios.** Un `POST` sin `centroIds`, con un centro inactivo o con un centro de otra mancomunidad responde `422` o `404` y no crea la asignatura. En MySQL, `asignatura_centro` tiene una fila por centro asociado; la asignatura no guarda un centro propio.
- **Retirada de centros.** `PUT /api/v1/asignaturas/{id}` que retire un centro con franjas o matrículas `ACTIVAS` de ese centro responde `409` con título `Centro con dependencias activas`. Retirar un centro sin dependencias responde `200` y actualiza `centros`.
- **Regla de instrumento.** Enviar `tipo: "DANZA"` con `requiereInstrumento: true` responde `422` con el detalle «Solo las asignaturas de música pueden requerir instrumento». Una asignatura `MUSICA` con `requiereInstrumento: true` responde `201` y `GET /api/v1/configuracion` pasa a devolver `modulos.instrumentos: true`; al desactivarla, vuelve a `false` si no queda otra activa.
- **Escala numérica inválida.** `notaMinima: 8`, `notaMaxima: 5` responde `422`; `notaAprobado` fuera del rango o `decimales: 3` también.
- **Alta alfanumérica.** `POST` con `escalaCalificacion: "ALFANUMERICA"` y cuatro opciones (`Insuficiente` no aprobada; `Suficiente`, `Notable` y `Sobresaliente` aprobadas) responde `201` con las opciones ordenadas. Con una sola opción, con etiquetas u órdenes repetidos o sin ninguna aprobada responde `422`.
- **Reemplazo de opciones.** `PUT /api/v1/asignaturas/{id}/opciones-calificacion` con una lista nueva reemplaza la anterior y conserva el orden. Una asignatura numérica responde `422`.
- **Bloqueo de escala.** Insertar una matrícula y una calificación en MySQL y probar `PUT /api/v1/asignaturas/{id}` cambiando `escalaCalificacion`: responde `422` y la escala no cambia.
- **Desactivación.** Con una matrícula `ACTIVA`, `PATCH /api/v1/asignaturas/{id}/estado` con `{"activo":false,"version":0}` responde `409` con título `Asignatura con matrículas activas`. Sin matrículas, desactiva y deja de admitir nuevas matrículas.
- **Filtros y aislamiento.** `GET /api/v1/asignaturas?centroId=…&tipo=MUSICA&activo=true&q=len` devuelve solo las asignaturas asociadas a ese centro que coinciden. Con `admin-b`, el detalle de una asignatura de `demo-a` responde `404` y el listado no la incluye.
- **Permisos.** `profesor@mancomunidad.local` recibe `403` en todo `/api/v1/asignaturas`; `GET /api/v1/configuracion` responde `200` para cualquier usuario autenticado.
- **Interfaz.** En `/admin/asignaturas`, crear una asignatura numérica y otra alfanumérica seleccionando uno o varios centros con el editor de opciones, filtrar por centro, tipo y estado, editar los centros asociados y desactivarla. El formulario oculta los campos numéricos al elegir la escala alfanumérica.

### Profesorado (sub-fase 4.2)

Requiere backend y MySQL levantados, una asignatura de `demo-b` y las cuentas `admin-b@mancomunidad.local` y `profesor-b@mancomunidad.local`.

- **Asignación.** `POST /api/v1/asignaturas/{id}/profesores` con `{"profesorId":<id de profesor-b>}` responde `200` con `profesores` y el profesor ordenado por apellidos. El detalle y `GET /api/v1/asignaturas?profesorId=<id>` lo reflejan.
- **Vista del profesor.** Con el token de `profesor-b`, `GET /api/v1/mis-asignaturas` responde `200` con la asignatura asignada, sus centros, escala y profesorado. Al retirarlo, la lista vuelve a `[]`.
- **Duplicado.** Repetir la asignación responde `409` con título `Profesor ya asignado`.
- **Pertenencia y rol.** Asignar a `admin-b` responde `422` con «El usuario no tiene el rol PROFESOR en la mancomunidad». Desactivar la pertenencia de `profesor-b` en `usuario_mancomunidad` y volver a intentarlo responde `422` con «El profesor no tiene una pertenencia activa en la mancomunidad».
- **Aislamiento.** Con el token de `admin-b`, asignar `profesor@mancomunidad.local` (solo en `demo-a`) responde `404`; una asignatura de `demo-a` también responde `404`.
- **Retirada.** `DELETE /api/v1/asignaturas/{id}/profesores/{profesorId}` responde `204`; repetir la retirada responde `404`.
- **Estado de la asignatura.** Si la asignatura se desactiva, sigue apareciendo en `/mis-asignaturas` con `activo: false` para distinguir una baja temporal de una retirada.
- **Permisos.** `profesor-b` recibe `403` en `GET/POST/DELETE` de `/api/v1/asignaturas`; `admin-b` recibe `403` en `/api/v1/mis-asignaturas`.
- **Interfaz.** En `/admin/asignaturas`, filtrar por profesor, abrir la ficha de una asignatura, asignar un profesor, verlo en la columna de profesorado y retirarlo. Con `profesor-b`, entrar en «Mis asignaturas» desde el menú y comprobar que la lista cambia al asignar o retirar.

### Sustituciones (sub-fase 4.3)

Requiere backend y MySQL levantados, una asignatura activa de `demo-b` con `profesor-b` asignado como titular y un segundo profesor de `demo-b` como sustituto (`compartido@mancomunidad.local`). El curso `2026-2027` va del `2026-09-01` al `2027-06-30`; usa periodos como `2026-11-20`–`2026-11-30`.

- **Alta.** `POST /api/v1/sustituciones` con `{"asignaturaId":<id>,"cursoEscolarId":<curso de demo-b>,"profesorTitularId":<profesor-b>,"profesorSustitutoId":<compartido>,"desde":"2026-11-20","hasta":"2026-11-30","motivo":"Baja médica del titular"}` responde `201` con `estado: "ACTIVA"`, `version: 0` y el bloque `asignatura`, `cursoEscolar` y ambos profesores. El `Location` apunta a `/api/v1/sustituciones/{id}`.
- **Reasignación.** Para probar sesiones, inserta un horario `FINALIZADO` del titular con una franja de la asignatura y tres sesiones `PROGRAMADA` dentro del periodo, una `ABIERTA` y una `CERRADA` con `asistencia`. El alta reasigna solo las `PROGRAMADA` sin lista: `sesionesReasignadas` cuenta esas filas y `GET /api/v1/sustituciones/{id}` las devuelve con `profesorId` del sustituto; la `ABIERTA` y la `CERRADA` conservan al titular.
- **Solape de la misma asignatura.** Crear otra sustitución `ACTIVA` para la misma asignatura y curso con fechas solapadas responde `422` con `conflictos[0].tipo: "SUSTITUCION_ASIGNATURA_SOLAPADA"`.
- **Solape del sustituto.** Usar como sustituto a un profesor que ya tiene otra sustitución `ACTIVA` solapada en otra asignatura responde `422` con `conflictos[0].tipo: "SUSTITUCION_SUSTITUTO_SOLAPADA"`.
- **Disponibilidad.** Inserta un horario `FINALIZADO` del sustituto con una franja que se pise en día y hora con la franja del titular y vuelve a crear la sustitución: responde `422` con `conflictos[0].tipo: "HORARIO_SUSTITUTO_SOLAPADO"`. Si la franja del sustituto está en `BORRADOR`, no bloquea.
- **Pertenencia y rol.** Un sustituto con pertenencia inactiva, rol distinto de `PROFESOR` o cuenta desactivada responde `422`. El propio titular como sustituto responde `422`. Un titular que no imparte la asignatura responde `422`. Un usuario o una asignatura de otra mancomunidad responde `404`.
- **Fechas y curso.** `desde > hasta` o una fecha fuera del curso responde `422`. Un curso `CERRADO` responde `422` en el alta y en la edición; la anulación sigue permitida.
- **Edición.** `PUT /api/v1/sustituciones/{id}` con una `version` desactualizada responde `409`. Ampliar `hasta` reasigna las sesiones nuevas; acortar `hasta` devuelve al titular las `PROGRAMADA` que quedan fuera del nuevo periodo. La asignatura, el curso, el titular y el sustituto no se pueden cambiar.
- **Anulación.** `POST /api/v1/sustituciones/{id}/anular` con `motivo` de 10–500 caracteres y `version` responde `200` con `estado: "ANULADA"`, `anuladaAt`, `anuladaPor` y `motivoAnulacion`. Las sesiones `PROGRAMADA` desde hoy vuelven al titular y limpian `sustitucionId`; las `ABIERTA` y `CERRADA` se conservan. Repetir la anulación responde `409`. Un motivo de menos de 10 caracteres responde `400`.
- **Filtros y vista del profesor.** `GET /api/v1/sustituciones?asignaturaId=…&estado=ACTIVA&desde=2026-11-01&hasta=2026-11-30` devuelve solo las que solapan el rango. Con el token de `profesor-b`, `GET /api/v1/mis-sustituciones` devuelve las suyas como titular o sustituto, incluidas las anuladas, ordenadas por `desde` descendente.
- **Permisos.** `profesor-b` recibe `403` en `GET/POST/PUT` de `/api/v1/sustituciones` y en `anular`; `admin-b` recibe `403` en `/api/v1/mis-sustituciones`.
- **Interfaz.** En `/admin/asignaturas`, abrir la ficha de una asignatura, crear una sustitución con curso, titular, sustituto, periodo y motivo, verla en el bloque de sustituciones y anularla. Los conflictos `422` muestran el detalle y los tipos devueltos en `conflictos`.

### Alumnos y tutores (sub-fase 5.1)

Requiere backend y MySQL levantados y el token de `admin-b@mancomunidad.local` sobre `demo-b`. El seed no incluirá alumnos: créalos desde la API o desde `/admin/alumnos`.

- **Alta.** `POST /api/v1/alumnos` con `{"nombre":"Lucía","apellidos":"Gómez","fechaNacimiento":"2014-05-12","centroId":<centro de demo-b>,"tutorNombre":"Marta Gómez","tutorEmail":"marta@example.com","tutorTelefono":"600000000"}` responde `201`, `Location`, `activo: true`, `version: 0` y el bloque `centro` con `id` y `nombre`. En MySQL, `alumno` tiene una fila en `demo-b` con `tutor_email` limpio.
- **Sin tutor.** El alta solo con `nombre`, `apellidos` y `centroId` responde `201` y devuelve los tres campos del tutor a `null`.
- **Validación.** Un `nombre` de un carácter, unos `apellidos` de 151 caracteres, un `tutorEmail` sin formato o una `fechaNacimiento` futura responden `400` con `errors` por campo. Un `centroId` inexistente responde `404`; un centro inactivo, `422`.
- **Listado y filtros.** `GET /api/v1/alumnos?q=gómez&centroId=<id>&activo=true` busca sin distinguir mayúsculas en nombre, apellidos y tutor, y devuelve solo alumnos de `demo-b` ordenados por apellidos y nombre. Un `centroId` de `demo-a` no devuelve resultados.
- **Edición.** `PUT /api/v1/alumnos/{id}` con los datos y la `version` actual responde `200`; repetir con la versión anterior responde `409` con título `Conflicto de versión`.
- **Cambio de centro con matrícula activa.** Inserta una matrícula `ACTIVA` del alumno y prueba a cambiar `centroId`: responde `409` con título `Alumno con matrículas activas`. Con la matrícula en `BAJA`, el cambio se acepta.
- **Desactivación.** `PATCH /api/v1/alumnos/{id}/estado` con `{"activo":false,"version":N}` responde `409` con título `Alumno con matrículas activas` mientras exista una matrícula `ACTIVA`. Sin matrículas activas responde `200` y el alumno desaparece del listado con `activo=true` sin borrar sus datos; reactivarlo responde `200`.
- **Aislamiento.** Con el token de `admin-b`, `GET`, `PUT` y `PATCH` sobre un alumno de `demo-a` responden `404`. Con el token de `profesor-b`, todas las rutas de `/api/v1/alumnos` responden `403`.
- **Interfaz.** En `/admin/alumnos`, crear un alumno con centro y tutor, verlo en la tabla con centro y estado, filtrar por centro y estado, editarlo desde la fila y desactivarlo o reactivarlo. Los errores de validación y los `409` se muestran en el aviso de la pantalla.

### Instrumentos (sub-fase 5.2)

Requiere backend y MySQL levantados y el token de `admin-b@mancomunidad.local` sobre `demo-b`. El seed no incluirá asignaturas instrumentales ni instrumentos: crea primero una asignatura `MUSICA` con `requiereInstrumento: true` para activar el módulo.

- **Módulo inactivo.** Sin asignaturas instrumentales activas, `GET /api/v1/configuracion` devuelve `modulos.instrumentos: false`, `GET /api/v1/instrumentos` responde `422` con detalle «El módulo de instrumentos no está activo» y `GET /api/v1/alumnos` sigue funcionando sin el filtro de instrumento. En la interfaz no aparecen el menú, el panel ni el catálogo de instrumentos.
- **Activar el módulo.** `POST /api/v1/asignaturas` con `{"centroIds":[<centro de demo-b>],"nombre":"Piano","curso":"1º","grupo":"A","tipo":"MUSICA","requiereInstrumento":true}` responde `201`; `GET /api/v1/configuracion` pasa a `modulos.instrumentos: true` y aparece `/admin/instrumentos`.
- **Alta normalizada.** `POST /api/v1/instrumentos` con `{"nombre":"  piano   DE   cola "}` responde `201`, `Location`, `nombre: "Piano de cola"`, `activo: true` y `alumnosActivos: 0`. Repetir con `"PIANO DE COLA"` responde `409` con título `Instrumento duplicado`.
- **Reactivación al alta.** Desactiva un instrumento sin alumnos y vuelve a crear su nombre: responde `200` con el mismo `id` y `activo: true`.
- **Renombrado y fusión.** Crea `Piano de cola` y `Violín`; asigna ambos a un alumno y `Piano de cola` a otro. `PATCH /api/v1/instrumentos/{idViolin}` con `{"nombre":"Piano de cola"}` responde `200` con el instrumento destino, el origen pasa a `404`, las asociaciones quedan sin duplicados y `alumnosActivos` suma los alumnos distintos. Repite la prueba con `POST /api/v1/instrumentos/{origen}/fusionar` y `{"instrumentoId":<destino>}`; fusionar consigo mismo responde `422`.
- **Desactivación.** Con un alumno activo asociado, `PATCH /api/v1/instrumentos/{id}/estado` con `{"activo":false}` responde `409` con título `Instrumento con alumnos activos` y el número en el detalle. Desactiva antes al alumno (sin matrículas activas) y repite: responde `200` y el instrumento puede reactivarse.
- **Asignación al alumno.** `PUT /api/v1/alumnos/{id}/instrumentos` con `{"instrumentos":["Piano de cola","Violín"]}` devuelve dos instrumentos ordenados por nombre y crea los que falten. Repetir con `{"instrumentos":["Violín"]}` elimina la asociación anterior; `GET /api/v1/alumnos/{id}/instrumentos` devuelve solo `Violín`. Una lista con 11 nombres responde `400`; el mismo nombre repetido responde `422`.
- **Filtro por instrumento.** `GET /api/v1/alumnos?instrumentoId=<id>` devuelve solo los alumnos asociados de `demo-b`. Un instrumento de otra mancomunidad no devuelve resultados; con el módulo inactivo responde `422`.
- **Aislamiento.** Con el token de `admin-b`, `PATCH`, fusión y estado sobre un instrumento de `demo-a` responden `404`; `GET /instrumentos` solo muestra el catálogo de `demo-b`.
- **Permisos.** Con el token de `profesor-b`, `GET /api/v1/instrumentos` responde `200` si el módulo está activo; `POST`, `PATCH`, la fusión y `PUT /alumnos/{id}/instrumentos` responden `403`.
- **Interfaz.** En `/admin/instrumentos`, crear, renombrar, fusionar y activar o desactivar instrumentos, con filtros por texto y estado y el número de alumnos activos. En `/admin/alumnos`, filtrar por instrumento y abrir la asignación de un alumno: sugerencias del catálogo, alta por texto, límite de 10 y guardado. Al desactivar la última asignatura instrumental, el menú y el catálogo desaparecen y los datos siguen en MySQL.

### Matrículas y ficha (sub-fase 5.3)

Requiere backend y MySQL levantados, un curso `ACTIVO`, un alumno activo de `demo-b` y una asignatura activa que incluya el centro del alumno. Usa el token de `admin-b@mancomunidad.local` para la administración y el de `profesor-b@mancomunidad.local` para la vista del profesorado.

- **Alta.** `POST /api/v1/alumnos/{id}/matriculas` con `{"asignaturaId":<id>}` responde `201`, `Location: /api/v1/matriculas/{id}`, `estado: "ACTIVA"`, `bajaAt`, `purgaAt` y `purgadaAt` a `null` y la `version` inicial. Sin `cursoEscolarId` se usa el curso `ACTIVO`. Repetir el alta responde `409` con título `Matrícula duplicada`.
- **Validaciones.** Un alumno inactivo, una asignatura inactiva, una asignatura que no incluya el centro del alumno y un curso en `PLANIFICACION` o `CERRADO` responden `422`. Una asignatura o un curso de otra mancomunidad responden `404`; un `asignaturaId` inexistente responde `400` por validación.
- **Baja.** `PATCH /api/v1/matriculas/{id}/baja` con `{"bajaAt":"2026-11-04T10:00:00"}` devuelve `estado: "BAJA"`, `purgaAt: "2028-11-04T10:00:00"` y la `version` incrementada. Sin cuerpo usa la hora UTC del servidor. Repetir la baja devuelve el mismo estado y las mismas fechas.
- **Reactivación.** `PATCH /api/v1/matriculas/{id}/reactivar` devuelve `estado: "ACTIVA"` y limpia `bajaAt`, `purgaAt` y `purgadaAt`. Repetirla es idempotente. Después del alta de una matrícula `BAJA`, el `POST` de alta la reactiva con `200` y el mismo `id`, sin crear otra fila.
- **Histórico.** `GET /api/v1/alumnos/{id}/matriculas` incluye las `ACTIVA` y las `BAJA`, ordenadas por curso descendente y después por asignatura. `?estado=ACTIVA` y `?cursoEscolarId=<id>` filtran la lista. Una matrícula de otra mancomunidad responde `404`.
- **Ficha.** `GET /api/v1/alumnos/{id}` devuelve los datos de la 5.1 más `matriculas` e `instrumentos`. Con el módulo inactivo, `instrumentos` es `null`; al activar una asignatura instrumental y asignar instrumentos, la lista aparece sin perder los datos anteriores.
- **Mis alumnos.** Con el token de `profesor-b`, `GET /api/v1/mis-alumnos` devuelve solo alumnos con matrícula `ACTIVA` en sus asignaturas, sin duplicados y ordenados por apellidos y nombre. `?q=gómez` y `?asignaturaId=<id>` filtran; una asignatura que no imparte responde `404`. Tras dar de baja una matrícula, el alumno desaparece de la lista. El token de administración recibe `403` y sin token, `401`.
- **Permisos.** Con el token de `profesor-b`, `POST /alumnos/{id}/matriculas` y los `PATCH` de baja y reactivación responden `403`. Las rutas de matrículas de `demo-a` responden `404` con el token de `admin-b`.
- **Interfaz.** En `/admin/alumnos`, pulsar `Ficha` en una fila: se muestran los datos, el histórico de matrículas, el alta con asignaturas que incluyen el centro del alumno y el curso activo, y los botones de baja y reactivación. Los instrumentos solo aparecen con el módulo activo. En `/profesor/alumnos`, el profesorado consulta sus alumnos y filtra por texto y asignatura.

### Evaluaciones y calificaciones (sub-fase 5.4)

Requiere backend y MySQL levantados, un curso `ACTIVO`, un alumno matriculado y una asignatura numérica y otra alfanumérica que incluyan el centro del alumno y estén asignadas a `profesor-b`. Usa el token de `admin-b@mancomunidad.local` para evaluaciones y consulta, y el de `profesor-b@mancomunidad.local` para el cuaderno.

- **Alta de evaluación.** `POST /api/v1/evaluaciones` con `{"nombre":"Primera evaluación","orden":1,"fechaInicio":"2026-09-01","fechaFin":"2026-12-22"}` responde `201`, `Location` y `activa: true`. Sin `cursoEscolarId` se usa el curso `ACTIVO`. Repetir el nombre o el orden responde `409` con título `Evaluación duplicada`; probar con mayúsculas o acentos distintos también debe responder `409`.
- **Validaciones de evaluación.** `fechaFin` anterior a `fechaInicio` o fechas fuera del curso responden `422`. `PUT /api/v1/evaluaciones/{id}` exige `version`; una versión antigua responde `409` con título `Conflicto de versión`. `PATCH /api/v1/evaluaciones/{id}/estado` con `{"activa":false,"version":N}` la desactiva sin borrar sus notas.
- **Consulta de evaluaciones.** `GET /api/v1/evaluaciones?cursoEscolarId=<id>` devuelve activas e inactivas ordenadas por `orden`; `?activa=false` filtra las desactivadas. Sin curso activo, la llamada sin `cursoEscolarId` responde `422`. Una evaluación de `demo-a` consultada con el token de `admin-b` responde `404`.
- **Curso cerrado.** Con el curso en `CERRADO`, `POST`, `PUT` y `PATCH /estado` de evaluaciones responden `409` o `422` y la consulta sigue disponible. En la interfaz, `/admin/evaluaciones` oculta las acciones de alta, edición y estado y muestra el aviso de curso cerrado.
- **Alta de calificación numérica.** `POST /api/v1/calificaciones` con `{"matriculaId":<id>,"evaluacionId":<id>,"valorNumerico":7.5}` responde `201`, `Location`, el `profesor` tomado del token y `version: 0`. Repetir la misma matrícula y evaluación responde `409` con título `Calificación duplicada`.
- **Alta alfanumérica.** En una asignatura con opciones, `POST` con `{"matriculaId":<id>,"evaluacionId":<id>,"opcionCalificacionId":<id>}` responde `201`. Enviar `valorNumerico` y `opcionCalificacionId` a la vez, ninguno de los dos, una opción de otra asignatura o una opción inactiva responde `422`. En una asignatura numérica, una opción responde `422`, y en una alfanumérica, un valor numérico también.
- **Rango y decimales.** Un valor fuera de `notaMinima`/`notaMaxima` o con más decimales de los configurados responde `422`. Corregir con `PUT /api/v1/calificaciones/{id}` exige `version`; una versión antigua responde `409`.
- **Permisos del profesor.** Con `profesor-b`, calificar una asignatura que no imparte responde `404`; una matrícula `BAJA` responde `404` o `422` y nunca crea la nota. Otro profesor de la misma asignatura no puede corregir ni borrar una nota ajena (`404`). La administración recibe `403` en `POST`, `PUT`, `DELETE` y `/lote`.
- **Evaluación inactiva y curso cerrado.** Con la evaluación inactiva, una nota nueva responde `422`, pero corregir o eliminar una nota existente sigue permitido. Con el curso `CERRADO`, `POST`, `PUT`, `DELETE` y `/lote` responden `409` o `422`; solo se consulta.
- **Lote.** `PUT /api/v1/calificaciones/lote` con `asignaturaId`, `evaluacionId` e `items` de 1 a 200 crea las notas que faltan y corrige las existentes sin exigir `version`. Un `matriculaId` repetido responde `400` o `422`; si un ítem incumple una regla, no se guarda ninguno. Comprobar que un fallo a mitad no deja notas parciales.
- **Cuaderno.** `GET /api/v1/calificaciones/cuaderno?asignaturaId=<id>&evaluacionId=<id>` devuelve una fila por matrícula `ACTIVA` ordenada por apellidos y nombre, con `calificacionId`, `valorNumerico`, `opcionCalificacion`, `comentario` y `version` nulos si no hay nota. El profesor solo obtiene sus asignaturas; otra asignatura responde `404`. La administración también puede consultarlo.
- **Histórico y ficha.** `GET /api/v1/alumnos/{id}/calificaciones` devuelve las notas del alumno, incluidas las de matrículas `BAJA`, y admite `cursoEscolarId`, `asignaturaId` y `evaluacionId`. `GET /api/v1/alumnos/{id}` incluye la misma lista en `calificaciones`. Con el token de `admin-b`, un alumno de `demo-a` responde `404`.
- **Interfaz.** En `/admin/evaluaciones`, seleccionar curso, crear, editar, activar o desactivar evaluaciones y comprobar el bloqueo en un curso cerrado. En `/profesor/cuaderno`, elegir asignatura y evaluación, escribir notas numéricas o elegir una opción, añadir comentarios, guardar el lote y vaciar una nota para eliminarla. En la ficha de `/admin/alumnos`, la tabla de calificaciones es de solo lectura.

### Horario propio del profesor (sub-fase 6.1)

Requiere backend y MySQL levantados, un curso `ACTIVO`, y `profesor-b@mancomunidad.local` con al menos dos asignaturas activas asignadas en `demo-b` y centros asociados donde impartirlas. Usa el token de `profesor-b` para todas las llamadas salvo donde se indique.

- **Rejilla vacía.** `GET /api/v1/horarios/mios/semana` responde `200` con `horarioId: null`, `estado: null`, `totalFranjas: 0` y siete entradas en `dias`, de `LUNES` a `DOMINGO`, todas con `franjas: []`.
- **Primera franja.** `POST /api/v1/horarios/mios/franjas` con `{"centroId":<centro de demo-b>,"asignaturaId":<id>,"diaSemana":"LUNES","horaInicio":"16:00","horaFin":"17:00","aula":"Aula 3"}` responde `201`, `Location: /api/v1/horarios/mios/franjas/{id}`, `estado: "BORRADOR"`, `centro` con `id` y `nombre`, y `municipio` con `id`, `nombre` y `color`. Sin `cursoEscolarId` se usa el curso `ACTIVO`.
- **Guardado parcial.** Crear tres franjas en días y horas distintas, recargar y comprobar que `GET /horarios/mios/semana` devuelve las tres ordenadas por día y hora, con los siete días presentes aunque varios estén vacíos. Cerrar sesión y volver a entrar: el horario sigue en `BORRADOR` y con las mismas franjas.
- **Validaciones de la franja.** `horaFin` anterior o igual a `horaInicio`, un `diaSemana` inexistente, un aula de más de 100 caracteres o una duración superior a `duracionMaximaFranjaMin` responden `400` o `422`. Una asignatura inactiva o no asignada al profesor, o un `centroId` que no esté entre los centros de la asignatura, responde `422`; una asignatura, un centro o un curso de otra mancomunidad, `404`.
- **Propiedad.** Con el token de `profesor-b`, `PUT` y `DELETE` sobre una franja de otro profesor responden `404`. `GET /horarios/mios/semana?cursoEscolarId=<curso de demo-a>` responde `404`. El token de administración recibe `403` en `/horarios/mios/**`.
- **Versión.** `PUT /horarios/mios/franjas/{id}` con una `version` antigua responde `409` con título `Conflicto de versión`; con la versión correcta actualiza día, horas, aula o asignatura e incrementa `version`.
- **Borrado.** `DELETE /horarios/mios/franjas/{id}` responde `204` y la franja desaparece de la rejilla; repetir el borrado responde `404`.
- **Horario finalizado.** Cambiar el estado a `FINALIZADO` por SQL y comprobar que la rejilla sigue en `200` pero `POST`, `PUT` y `DELETE` responden `409`. Con el curso en `CERRADO`, ocurre lo mismo ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- **Interfaz.** En `/profesor/horario`, la rejilla muestra lunes a domingo con el centro y el color y el nombre de su municipio en cada franja, permite crear, editar y borrar franjas mientras está en borrador, y conserva todo tras recargar o volver a iniciar sesión. En el selector de asignatura, una asignatura con centros en municipios distintos se distingue porque se elige el centro de la franja y el municipio aparece antes que el centro.

### Horario administrado (sub-fase 6.2)

Requiere backend y MySQL levantados, un curso `ACTIVO` y `profesor-b@mancomunidad.local` con asignaturas activas asignadas en `demo-b`. Usa el token de `admin-b@mancomunidad.local` salvo donde se indique.

- **Abrir el horario.** `POST /api/v1/horarios` con `{"profesorId":<profesor-b>,"cursoEscolarId":<curso de demo-b>}` responde `201`, `Location: /api/v1/horarios/{id}`, estado `BORRADOR`, el profesor indicado y `creadoPor`/`actualizadoPor` del administrador. Repetir la llamada responde `200` con el mismo `horarioId` y no duplica el horario.
- **Profesor y curso.** Con el token de `admin-b`, un `profesorId` de `demo-a` o un curso de `demo-a` responde `404`; un usuario de `demo-b` que no sea `PROFESOR` activo responde `422`. Con el token de `profesor-b`, `POST /horarios` responde `403`.
- **Franjas.** `POST /horarios/{id}/franjas` crea la franja con su `centroId`, devuelve el centro de la franja, el municipio de ese centro y la autoría del administrador; `PUT /horarios/{id}/franjas/{franjaId}` exige `version`; `DELETE` responde `204`. `GET /horarios/{id}` devuelve las franjas ordenadas y los autores del horario.
- **Validaciones de la franja.** Una asignatura inactiva o no asignada al profesor del horario, o un `centroId` que no esté entre los centros de la asignatura, responde `422`; una asignatura, un centro o un curso de otra mancomunidad, `404`; `horaFin` anterior o igual a `horaInicio`, `422`; una `version` antigua, `409` con título `Conflicto de versión`; una franja que no pertenece al horario indicado, `404`.
- **Estados.** Un horario `FINALIZADO` se abre y se consulta con `200`, pero las escrituras de franjas responden `409`. Un curso `CERRADO` impide crear horarios nuevos (`409`) y editar franjas (`409`).
- **Aislamiento.** Con `admin-b`, `GET /horarios/{id}` de un horario de `demo-a` responde `404`; el administrador no puede usar `/horarios/mios/**` (`403`).
- **Interfaz.** En `/admin/horarios`, elegir curso y profesor, abrir el horario y montar la semana con las mismas comprobaciones de horas y asignatura; la rejilla muestra el municipio y la autoría, y el formulario solo aparece en `BORRADOR`.

### Finalización y solapamientos (sub-fase 6.3)

Requiere backend y MySQL levantados, un curso `ACTIVO` y `profesor-b@mancomunidad.local` con asignaturas activas asignadas en `demo-b`. Usa el token de `profesor-b` para el horario propio y el de `admin-b@mancomunidad.local` para el administrado.

- **Horario válido.** Montar dos franjas que no se pisen y `POST /api/v1/horarios/mios/finalizar` con `{"cursoEscolarId":<curso de demo-b>}` responde `200` con `estado: "FINALIZADO"`, `finalizadoAt` y `actualizadoPor` del profesor. En `historial_horario` queda una fila `FINALIZACION` con `estado_anterior: "BORRADOR"`, `estado_nuevo: "FINALIZADO"`, `motivo` nulo y `realizado_por` del profesor. Repetir la llamada responde `409` con título `Horario finalizado`.
- **Bloqueo de ambos roles.** Con el horario ya finalizado, `POST`, `PUT` y `DELETE` de franjas por el profesor y por la administración responden `409`; las consultas siguen respondiendo `200`.
- **Solape de profesor.** Dos asignaturas del mismo profesor con franjas `LUNES 16:00–17:00` y `LUNES 16:30–17:30`: crear o editar la segunda responde `422` con `detail` «La franja se solapa con otra existente» y `conflictos[0].tipo: "PROFESOR"`, con la franja que se pisa en `franjaId`, `horaInicio` y `horaFin`. Si se fuerza el solape por SQL y se finaliza, responde `422` con `detail` «El horario tiene solapamientos; corrígelos antes de finalizarlo», el horario sigue en `BORRADOR` y no se escribe historial.
- **Extremos.** `LUNES 16:00–17:00` y `LUNES 17:00–18:00` no se consideran solape: se compara `[inicio, fin)`.
- **Solape de grupo.** Dos profesores distintos con franjas que comparten `centroId` de la franja + curso + grupo y se solapan: la segunda responde `422` con `conflictos[0].tipo: "GRUPO"` y la asignatura que se pisa en `asignaturaId` y `asignaturaNombre`.
- **Conflicto de alumno.** Un alumno con matrícula `ACTIVA` en dos asignaturas de grupos distintos y franjas solapadas en su centro responde `422` con `conflictos[0].tipo: "ALUMNO"`, `alumnoId`, `alumno`, `asignaturaId`, `diaSemana`, horas y `detalle`. Si las franjas solapadas están en otro centro, no hay conflicto; sin solape, la franja se guarda. Una matrícula `BAJA` no genera el conflicto.
- **Finalización administrativa.** `POST /api/v1/horarios/{id}/finalizar` sin cuerpo responde `200`, deja `actualizadoPor` y `realizado_por` del historial en el administrador, y bloquea las escrituras de ambos roles. Un horario de otra mancomunidad responde `404`.
- **Curso y estado.** Un curso `CERRADO` responde `409` con título `Curso cerrado`. Sin curso `ACTIVO` y sin `cursoEscolarId`, `422`; un curso de otra mancomunidad, `404`.
- **Sin franjas y asignaturas inactivas.** Un horario vacío responde `422` con el aviso de añadir al menos una franja. Una asignatura inactiva o no asignada al profesor responde `422`.
- **Aislamiento.** Con `admin-b`, finalizar un horario de `demo-a` responde `404`; con `profesor-b`, finalizar un curso de `demo-a` en `/horarios/mios/finalizar` también responde `404`.
- **Interfaz.** En `/profesor/horario` y `/admin/horarios`, el botón «Finalizar horario» pide confirmación en dos pasos. Si hay conflictos, muestra la lista con día, horas, centro, asignatura, detalle y, en los de alumno, el nombre del alumno; si no los hay, muestra el aviso de horario finalizado y desaparecen las acciones de edición para ambos roles.

## 3. Reglas del seed

- El seed solo existirá en los perfiles `dev` y `test`.
- Los datos serán deterministas y reproducibles: mismos IDs y mismos correos en cada ejecución.
- No se usarán datos personales reales; los nombres serán ficticios.
- La restauración de una copia de staging debe dejar el seed intacto.
- La mancomunidad activa se tomará del access token. No existirá cabecera de tenant: sin token no habrá tenant y las consultas de negocio fallarán.
- El seed de `demo-b` incluye una asignatura asociada a dos centros y franjas con `centroId` explícito para comprobar el color por franja y el conflicto de alumno solo en el centro del alumno.

**Credenciales de demo previstas** (sin caducidad: entran directamente con la contraseña indicada):

| Cuenta | Contraseña | Pertenencia |
| --- | --- | --- |
| `admin@mancomunidad.local` | `Admin1234!` | Plataforma + `demo-a`, `ADMINISTRADOR` (pide selección) |
| `profesor@mancomunidad.local` | `Profesor1234!` | `demo-a`, `PROFESOR` |
| `admin-b@mancomunidad.local` | `Admin1234!` | `demo-b`, `ADMINISTRADOR` |
| `profesor-b@mancomunidad.local` | `Profesor1234!` | `demo-b`, `PROFESOR` |
| `compartido@mancomunidad.local` | `Profesor1234!` | `demo-a` y `demo-b`, `PROFESOR` |

## Relacionado

[[Roadmap]] · [[Copias de seguridad y exportación]] · [[Modelo de datos]] · [[Requisitos funcionales]] · [[Mapa de pantallas]] · [[Municipio]] · [[Bloque de preparación]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]