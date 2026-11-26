---
tipo: referencia
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - api
  - referencia
---

# API REST

> [!info] Contrato inicial
> Los endpoints pueden ajustarse en cada fase. La fuente definitiva será OpenAPI en la Fase 10. Todas las rutas llevan el prefijo `/api/v1`.
>
> **Multi-tenencia:** salvo login, refresh y selección, todas las peticiones van autenticadas y operan sobre la mancomunidad activa del token. El cliente **no** envía `mancomunidadId` para decidir permisos. Los recursos de otra mancomunidad responden `404`.

## 1. Convenciones

- Todas las rutas de la API se sirven bajo `/api/v1`. En las tablas de este documento se muestran sin el prefijo para no repetirlo.
- JSON en `camelCase`.
- Fechas `YYYY-MM-DD`; timestamps ISO 8601 en UTC.
- Autenticación: `Authorization: Bearer <accessToken>`.
- La mancomunidad activa se deduce del token; se muestra en la cabecera de la interfaz.
- Paginación: `?page=0&size=20&sort=nombre,asc`.
- Respuesta paginada:

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0
}
```

- Errores con `application/problem+json`:

```json
{
  "type": "https://api.mancomunidad.local/errors/validation",
  "title": "Datos inválidos",
  "status": 400,
  "detail": "El email ya está registrado",
  "instance": "/api/v1/usuarios",
  "errors": {
    "email": "Ya existe un usuario con este email"
  },
  "traceId": "..."
}
```

- `201 Created` con `Location` al crear.
- `204 No Content` al eliminar o al guardar una lista sin cuerpo de respuesta.
- `409 Conflict` para duplicados y solapamientos.
- `403` para permisos; `404` para recursos inexistentes **o de otra mancomunidad**.
- Los recursos compartidos por administración y profesor usan la misma ruta y ajustan el alcance por rol y propiedad; las vistas propias del profesor usan `/mis-...` o `/mios`.
- Swagger UI y el contrato OpenAPI solo se exponen en `dev`; en producción se desactivan.
- `GET /.well-known/jwks.json` publica las claves públicas de firma y queda fuera de `/api/v1` ([[ADR-029 - Claves JWT, rotación y secretos]]).
- Los recursos editables incluyen `version` en las respuestas; las actualizaciones lo envían y, si no coincide con el servidor, responden `409`.
- No se usan ETags HTTP en la v1: el control de concurrencia viaja en el cuerpo con `version`.
- Las escrituras sensibles aceptan o exigen **`Idempotency-Key`** (16–64 caracteres `[A-Za-z0-9_-]`). El reintento con la misma clave y cuerpo devuelve la respuesta guardada; otra ruta o cuerpo responde `409` ([[ADR-033 - Idempotencia de peticiones sensibles]]).
- Los extremos limitados responden `429` con `Retry-After` y, cuando se conoce, `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset` ([[ADR-032 - Rate limiting de extremos sensibles]]). El login añade su propio bloqueo por cuenta e IP con la misma forma de respuesta ([[ADR-014 - Bloqueo temporal de cuentas por intentos fallidos]]).
- Los errores de idempotencia usan los códigos `CLAVE_IDEMPOTENCIA_REUTILIZADA` y `OPERACION_EN_CURSO` en el campo `code` del Problem Details.

## 2. Autenticación

> [!info] Contrato de autenticación
> La API expondrá **`POST /auth/login`, `POST /auth/seleccionar-mancomunidad`, `POST /auth/cambiar-mancomunidad`, `POST /auth/refresh`, `POST /auth/logout`, `POST /auth/logout-all`, `GET /auth/sesiones`, `GET /auth/me`, `PATCH /auth/password`, `PATCH /auth/email`, `POST /auth/verificar-email`, `POST /auth/reenviar-verificacion`, `POST /auth/solicitar-recuperacion` y `POST /auth/restablecer-password`**, además del bloqueo de login por intentos fallidos. Los endpoints de soporte (Fase 9) y el desbloqueo explícito del `SUPERADMIN` (panel de plataforma, Fase 11) se prevén para esas fases.
>
> Detalle del contrato:
>
> - La firma es **RS256 con `kid`** y `GET /.well-known/jwks.json` publica solo las claves públicas. Se rechaza HS256 y cualquier `alg` distinto. El token incluye `iss`, `aud = mancomunidad-api`, `iat`, `nbf`, `exp`, `jti`, `tipo`, `tv` y `tvm`.
> - El login con varias pertenencias devuelve `seleccionRequerida = true`, `usuario`, `debeCambiarPassword`, `opciones` y un `selectionToken` de 5 minutos. Con una sola pertenencia devuelve además `tokenType` (`Bearer`) y `expiresIn` (segundos) y fija la cookie de refresh.
> - Si `debeCambiarPassword = true` y la temporal está vigente, el login devuelve **solo** `usuario`, `debeCambiarPassword` y `passwordChangeToken`; no hay access token, refresh, `opciones` ni `selectionToken`. La puerta se aplica antes de la selección de mancomunidad.
> - El `passwordChangeToken` es un JWT con `tipo = CAMBIO_PASSWORD`, solo usuario y `tokenVersion`, y 15 minutos de vida (`app.security.jwt.password-change-ttl`). Solo se acepta en `PATCH /auth/password`; en cualquier otra ruta responde `401`.
> - Una temporal sin fecha o caducada responde `403` con título `Contraseña temporal caducada`, tanto en el login como al usar el token de cambio.
> - `POST /auth/seleccionar-mancomunidad` recibe el `selectionToken` en `Authorization: Bearer` y valida la pertenencia en la base de datos. Una mancomunidad ajena o la opción Plataforma sin `admin_plataforma` responde `403` con título `Selección no válida`.
> - `POST /auth/cambiar-mancomunidad` exige sesión, emite la nueva sesión y revoca el refresh anterior con `ROTACION`; no pide contraseña. El access token anterior sigue válido hasta caducar.
> - `PATCH /auth/password` aplica siempre la política, revoca los refresh con motivo `CAMBIO_PASSWORD` e incrementa `tokenVersion`. Con sesión normal exige la contraseña actual; con token de cambio, `passwordActual` es opcional y se ignora.
> - `POST /auth/refresh` devuelve el mismo cuerpo que el login con una sola pertenencia y fija una cookie nueva. Si el refresh no es válido, responde `401` Problem Details con título `Sesión no válida` y borra la cookie. Un token ya rotado cierra la familia con `REUTILIZACION`, incrementa `tokenVersion` y registra `REUTILIZACION_REFRESH`.
> - `POST /auth/logout` es público: revoca la familia del refresh recibido, borra la cookie y responde `204` aunque no haya cookie o el access token esté caducado.
> - `POST /auth/logout-all` recibe `{"passwordActual": "…"}`, revoca todas las familias, incrementa `tokenVersion`, registra `REVOCACION_MASIVA` y borra la cookie. Una contraseña incorrecta responde `400` con título `Contraseña actual incorrecta`.
> - `GET /auth/sesiones` devuelve `familiaId`, `creadaAt`, `ultimoUsoAt`, `ip`, `userAgent`, `actual`, `scope` y `mancomunidad` (omitida en plataforma). Nunca devuelve tokens ni hashes.
> - El límite es de **5 familias activas** (`APP_MAX_SESIONES`); la sexta desaloja la de último uso más antiguo con motivo `LIMITE_SESIONES`.
> - La revocación de access tokens compara `tv`/`tvm` con una caché de 60 segundos. Cambiar la contraseña, reutilizar un refresh o cerrar todas las sesiones invalida el access token en menos de 60 segundos.
> - **Rate limiting.** El refresh se limita por familia (120/hora) y por IP (600/hora); las escrituras autenticadas, por usuario (60/minuto y 1.000/hora). Recuperación, verificación y soporte tienen cubos definidos (3/hora por email, 10/hora por IP, 3/hora por usuario y 60/hora por actor). La respuesta es `429` Problem Details con `Retry-After` y `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset`, sin revelar si el email existe. El login aplica además el bloqueo por intentos de ADR-014.
> - **Bloqueo de login.** Cada intento se registra en `evento_acceso`. Tras 5 fallos de la misma cuenta o 20 de la misma IP en 15 minutos, el login responde `429` genérico durante 15 minutos con `Retry-After` y `X-RateLimit-*`; no revela si el email existe y no revoca las sesiones abiertas. Un login correcto limpia los fallos de la cuenta (no los de la IP) y el reset de contraseña del administrador escribe un `DESBLOQUEO` que también los limpia. El desbloqueo explícito del `SUPERADMIN` se prevé con el panel de plataforma (Fase 11).

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| POST | `/auth/login` | Público | Valida credenciales globales. Devuelve tokens directamente si hay una sola opción o un `selectionToken` con la lista si hay varias. Responde `429` genérico si la cuenta o la IP están bloqueadas por intentos fallidos. |
| POST | `/auth/seleccionar-mancomunidad` | Token de selección | Valida la pertenencia y devuelve access token, refresh y datos de la mancomunidad. |
| POST | `/auth/cambiar-mancomunidad` | Autenticado | Cambia la mancomunidad activa, valida la pertenencia y rota los tokens. |
| POST | `/auth/refresh` | Cookie | Valida el refresh, la cuenta, la pertenencia y el estado de la mancomunidad; rota el token dentro de su familia y responde `401` si está revocado o caducado. Un token ya rotado cierra toda la familia con `REUTILIZACION`. |
| POST | `/auth/logout` | Público con cookie | Revoca la familia de refresh actual y borra la cookie. Responde `204` aunque no haya cookie o el access token falte o esté caducado. |
| POST | `/auth/logout-all` | Autenticado | Exige la contraseña actual, revoca todas las familias, incrementa `tokenVersion` y borra la cookie. |
| GET | `/auth/sesiones` | Autenticado | Lista las familias activas con `familiaId`, creación, último uso, IP y `userAgent`; marca la actual. No devuelve tokens. |
| GET | `/auth/me` | Autenticado | Perfil, rol en la mancomunidad activa, scope, estado de verificación del email y lista de pertenencias. |
| PATCH | `/auth/password` | Autenticado o token de cambio | Cambia la contraseña; desactiva `debeCambiarPassword`, revoca todas las sesiones e incrementa `tokenVersion`. Con sesión normal exige la contraseña actual; con token de cambio no. |
| PATCH | `/auth/email` | Autenticado | Exige la contraseña actual y la dirección nueva; no la aplica hasta confirmar el enlace enviado a la dirección nueva. |
| POST | `/auth/verificar-email` | Público con token | Confirma el alta o el cambio de email; en un cambio revoca todas las sesiones. |
| POST | `/auth/reenviar-verificacion` | Autenticado | Reenvía el enlace de verificación; responde siempre `202` y está limitado a 3 por hora y usuario. |
| POST | `/auth/solicitar-recuperacion` | Público | Envía un enlace de un solo uso al email si la cuenta está activa y verificada. Responde siempre `202`, exista o no la cuenta. |
| POST | `/auth/restablecer-password` | Público con token | Valida el token, guarda la nueva contraseña y revoca todas las sesiones. |

Ejemplo de respuesta de login con varias pertenencias:

```json
{
  "seleccionRequerida": true,
  "selectionToken": "…",
  "usuario": { "id": 7, "nombre": "Ana", "apellidos": "Pérez", "email": "ana@example.com", "emailVerificado": true },
  "debeCambiarPassword": false,
  "opciones": [
    { "mancomunidadId": 1, "nombre": "Mancomunidad A", "codigo": "a", "rol": "PROFESOR" },
    { "mancomunidadId": 2, "nombre": "Mancomunidad B", "codigo": "b", "rol": "ADMINISTRADOR" },
    { "nombre": "Plataforma", "rol": "SUPERADMIN" }
  ]
}
```

Ejemplo de canje del token de selección:

```http
POST /api/v1/auth/seleccionar-mancomunidad
Authorization: Bearer <selectionToken>
Content-Type: application/json

{ "mancomunidadId": 2 }
```

```json
{
  "seleccionRequerida": false,
  "accessToken": "…",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "usuario": { "id": 7, "nombre": "Ana", "apellidos": "Pérez", "email": "ana@example.com", "emailVerificado": true },
  "mancomunidad": { "id": 2, "nombre": "Mancomunidad B", "codigo": "b" },
  "rol": "ADMINISTRADOR",
  "scope": "TENANT",
  "debeCambiarPassword": false
}
```

Para la opción Plataforma se envía `{}` o `{"mancomunidadId": null}`. El canje responde `401` si el token de selección falta, está caducado o ya no es válido, y `403` con título `Selección no válida` si la pertenencia no está activa o la cuenta no es `SUPERADMIN`.

Ejemplo de cambio de mancomunidad con una sesión ya autenticada:

```http
POST /api/v1/auth/cambiar-mancomunidad
Authorization: Bearer <accessToken>
Cookie: refresh_token=…
Content-Type: application/json

{ "mancomunidadId": 1 }
```

Devuelve el mismo contrato que el canje, fija una cookie de refresh nueva y revoca la anterior con motivo `ROTACION`.

Ejemplo de respuesta con una sola pertenencia:

```json
{
  "seleccionRequerida": false,
  "accessToken": "…",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "usuario": { "id": 7, "nombre": "Ana", "apellidos": "Pérez", "email": "ana@example.com", "emailVerificado": true },
  "mancomunidad": { "id": 1, "nombre": "Mancomunidad A", "codigo": "a" },
  "rol": "PROFESOR",
  "scope": "TENANT",
  "debeCambiarPassword": false
}
```

`POST /auth/refresh` devuelve el mismo cuerpo que el login con una sola pertenencia y una cookie nueva con `Path=/api/v1/auth`, `HttpOnly` y `SameSite=Strict`; el refresh anterior queda revocado con motivo `ROTACION`. Si se reutiliza un refresh ya rotado, se revoca la familia completa, se incrementa `tokenVersion` y el access token anterior deja de valer en menos de 60 segundos.

Ejemplo de listado de sesiones activas:

```http
GET /api/v1/auth/sesiones
Authorization: Bearer <accessToken>
Cookie: refresh_token=…
```

```json
[
  {
    "familiaId": "8d5f…",
    "creadaAt": "2026-11-16T09:12:33",
    "ultimoUsoAt": "2026-11-16T10:02:10",
    "ip": "192.168.1.20",
    "userAgent": "Mozilla/5.0 …",
    "actual": true,
    "scope": "TENANT",
    "mancomunidad": { "id": 1, "nombre": "Mancomunidad A", "codigo": "a" }
  }
]
```

Cierre global de sesiones:

```http
POST /api/v1/auth/logout-all
Authorization: Bearer <accessToken>
Content-Type: application/json

{ "passwordActual": "Profesor1234!" }
```

Responde `204`, borra la cookie y revoca todas las familias. La contraseña incorrecta responde `400` con título `Contraseña actual incorrecta`.

Si la cuenta tiene una contraseña temporal vigente o fue reseteada, el login no emite tokens de negocio: devuelve solo el usuario, el flag y un token limitado para cambiar la contraseña, sin cookie de refresh:

```json
{
  "debeCambiarPassword": true,
  "passwordChangeToken": "…",
  "usuario": { "id": 7, "nombre": "Ana", "email": "ana@example.com" }
}
```

Ejemplo del cambio obligatorio, sin contraseña anterior:

```http
PATCH /api/v1/auth/password
Authorization: Bearer <passwordChangeToken>
Content-Type: application/json

{ "passwordNueva": "NuevaPassword123!" }
```

Responde `204` y deja la cuenta lista para un login normal. Si la temporal caducó, el login y este `PATCH` responden `403` con título `Contraseña temporal caducada`. Reutilizar el token después del cambio responde `401` porque `tokenVersion` ya cambió.

### Recuperación autoservicio

La solicitud es pública y uniforme. El mismo cuerpo y el mismo `202` se devuelven exista o no la cuenta, esté activa o no y tenga el email verificado o no:

```http
POST /api/v1/auth/solicitar-recuperacion
Content-Type: application/json

{ "email": "ana@example.com" }
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{ "mensaje": "Si la cuenta existe y su email está verificado, recibirás un enlace en unos minutos." }
```

El correo solo se envía si la cuenta está activa y el email verificado ([[ADR-028 - Verificación y cambio de email]]). El enlace se construye con la URL pública configurada (`APP_PUBLIC_URL`), nunca con la cabecera `Host`, y apunta a la pantalla de restablecimiento con el token en la query:

```text
https://app.example.com/restablecer-password?token=<token en claro>
```

El token es aleatorio, se guarda como SHA-256 en `token_recuperacion_password`, caduca a los 60 minutos y es de un solo uso. Pedir otro enlace invalida el anterior. En desarrollo el correo se entrega por Mailpit (SMTP `1025`, bandeja `http://localhost:8025`); si el envío falla, la petición sigue respondiendo `202` y el fallo queda en el log.

El restablecimiento es público y recibe el token del enlace y la contraseña nueva:

```http
POST /api/v1/auth/restablecer-password
Content-Type: application/json

{ "token": "…", "passwordNueva": "NuevaPassword123!" }
```

```http
HTTP/1.1 204 No Content
```

Un token inexistente, caducado, ya usado o de una cuenta inactiva responde `400` con un mensaje genérico:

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

El restablecimiento aplica la política de contraseñas, marca el token como usado, invalida cualquier otro enlace pendiente de la cuenta, revoca todos los refresh tokens con motivo `RECUPERACION`, incrementa `usuario.token_version`, desactiva `debeCambiarPassword` y registra el evento de seguridad y la auditoría sin guardar la contraseña ni el token. Después del cambio, la cuenta entra por el login normal con la contraseña nueva.

### Verificación y cambio de email

El alta de una cuenta crea una verificación pendiente y envía un enlace a la dirección indicada. El enlace caduca a las **24 horas**, es de un solo uso y se guarda como SHA-256 en `verificacion_email` ([[ADR-028 - Verificación y cambio de email]]). La cuenta puede iniciar sesión y operar, pero la recuperación autoservicio sigue respondiendo `202` sin enviar correo hasta que el email esté verificado.

La confirmación es pública y recibe el token del enlace en el cuerpo:

```http
POST /api/v1/auth/verificar-email
Content-Type: application/json

{ "token": "…" }
```

```json
{
  "email": "ana@example.com",
  "emailVerificado": true,
  "cambioAplicado": false
}
```

- Verificar el **alta** solo marca `email_verificado = true` y registra `email_verificado_at`; no cambia la dirección ni revoca sesiones. Devuelve `cambioAplicado = false`.
- Confirmar un **cambio** actualiza `usuario.email`, marca el email como verificado, revoca todas las sesiones con motivo `CAMBIO_EMAIL`, incrementa `token_version`, escribe el evento `CAMBIO_EMAIL` y avisa a la dirección anterior si estaba verificada. Devuelve `cambioAplicado = true`.
- Un token inexistente, usado, caducado o de una cuenta inactiva responde `400` con título `Enlace de verificación no válido` y un mensaje genérico.
- Si la dirección nueva ha sido registrada por otra cuenta mientras el enlace estaba pendiente, responde `409` sin aplicarla.

El cambio de dirección lo inicia el propio titular con su contraseña actual:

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

- Hasta confirmar el enlace, el email anterior sigue siendo el de login y el de recuperación. La dirección nueva se normaliza a minúsculas.
- Solo hay una verificación pendiente por usuario: pedir otra invalida la anterior.
- Una dirección que ya pertenece a otra cuenta o está pendiente en otra cuenta responde `409` con un mensaje que no revela datos de la otra cuenta.
- Una contraseña actual incorrecta responde `400` con título `Contraseña actual incorrecta`. Enviar la misma dirección actual responde `422`.

El reenvío está disponible con sesión iniciada y responde siempre `202`:

```http
POST /api/v1/auth/reenviar-verificacion
Authorization: Bearer <accessToken>
```

```json
{ "mensaje": "Si tu cuenta necesita verificar una dirección, recibirás un enlace en unos minutos." }
```

- Si hay una verificación pendiente, se invalida y se envía un enlace nuevo a `email_nuevo`; si no la hay y el email no está verificado, se envía a la dirección actual. Si ya está verificado y no hay cambio pendiente, no envía nada.
- Está limitado a **3 peticiones por hora y usuario**; al superarlo responde `429` con `Retry-After` y `X-RateLimit-*`.
- El administrador de mancomunidad no puede cambiar emails: `PUT /usuarios/{id}` sigue limitado a nombre y apellidos ([[ADR-028 - Verificación y cambio de email]]).

Reglas del contrato:

- `POST /auth/solicitar-recuperacion` responde `202` con el mismo cuerpo siempre; no revela si el email existe. Solo envía correo si la cuenta está activa y el email verificado ([[ADR-028 - Verificación y cambio de email]]).
- El enlace de recuperación caduca en 60 minutos, es de un solo uso y se invalida al pedir otro.
- La solicitud consume los cubos de recuperación por email (3/hora, con el email hasheado) y por IP (10/hora); al superarlos responde `429` con `Retry-After` y un mensaje genérico que no revela si la cuenta existe ([[ADR-032 - Rate limiting de extremos sensibles]]).
- El restablecimiento no emite tokens ni fija cookie: obliga a volver al login con la contraseña nueva.
- `PATCH /auth/password` con un token de cambio no exige la contraseña anterior, pero sí aplica la política; con una sesión normal sí la exige.
- Una contraseña temporal sin fecha o caducada bloquea el login y el cambio con `403`; el token de cambio solo vale en `PATCH /auth/password` y deja de valer al cambiar la contraseña.
- Todo cambio o restablecimiento revoca todas las sesiones e incrementa `tokenVersion`.
- Un login bloqueado por intentos fallidos responde `429` con un mensaje genérico, sin revelar si el email existe.
- `PATCH /auth/email` deja la dirección nueva como pendiente; hasta confirmarla, el login y la recuperación siguen usando la anterior. Exige la contraseña actual, invalida la verificación anterior y responde `409` si la dirección no está disponible.
- `POST /auth/verificar-email` de un cambio confirmado revoca todas las sesiones; la verificación de alta solo marca el email como verificado y no las revoca.
- `POST /auth/reenviar-verificacion` responde siempre `202` y consume el cubo de verificación (3/hora por usuario); no revela si hay una verificación pendiente.
- Los enlaces de verificación caducan en 24 horas, son de un solo uso y se purgan a los 7 días. El token en claro solo viaja en el correo.
- El administrador de mancomunidad no puede cambiar el email de un usuario de su tenant; solo el titular o el soporte pueden iniciar el cambio.
- El máximo de familias activas es 5 (`APP_MAX_SESIONES`); al superarlo se desaloja la más antigua por `ultimoUsoAt` y la desalojada recibe `401` en su siguiente refresh.
- `GET /auth/sesiones` y `POST /auth/logout-all` son personales: ningún rol puede listar ni cerrar las sesiones de otro usuario.

## 2.1 Configuración de la mancomunidad

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/configuracion` | Autenticado | Configuración de la mancomunidad activa: tipo, duración máxima de franja y módulos disponibles. |

Ejemplo de respuesta:

```json
{
  "tipoMancomunidad": "MUSICA",
  "duracionMaximaFranjaMin": 120,
  "modulos": {
    "instrumentos": true
  }
}
```

Reglas del contrato:

- `modulos.instrumentos` es `true` si existe al menos una asignatura activa con `requiereInstrumento = true`; en caso contrario, el frontend oculta el módulo y la API rechaza sus operaciones con `422`.
- El frontend carga la configuración al iniciar sesión y la refresca cuando se crea, edita, activa o desactiva una asignatura.
- `tipoMancomunidad` es informativo y no limita las asignaturas ([[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]]).

## 3. Usuarios

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/usuarios` | Admin | Usuarios con pertenencia en la mancomunidad activa; filtros `q`, `rol`, `activo` y paginación. |
| POST | `/usuarios` | Admin | Crea el usuario global si no existe y le asigna una pertenencia con rol en la mancomunidad. |
| GET | `/usuarios/{id}` | Admin | Detalle, solo si tiene pertenencia en la mancomunidad activa. |
| PUT | `/usuarios/{id}` | Admin | Edita nombre y apellidos; el email no se cambia desde la administración de la mancomunidad. |
| PATCH | `/usuarios/{id}/estado` | Admin | Activa/desactiva la **pertenencia** en la mancomunidad activa. |
| PATCH | `/usuarios/{id}/rol` | Admin | Cambia el rol de la pertenencia en la mancomunidad activa. |
| POST | `/usuarios/{id}/reset-password` | Admin | Genera contraseña temporal para un usuario de la mancomunidad. |

Parámetros del listado:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `q` | texto | — | Busca en nombre, apellidos y email, sin distinguir mayúsculas. |
| `rol` | `PROFESOR`, `ADMINISTRADOR` | — | Filtra por el rol de la pertenencia. |
| `activo` | `true`, `false` | — | Filtra por el estado de la pertenencia, no por la cuenta global. |
| `page` | entero ≥ 0 | `0` | Página solicitada. |
| `size` | 1–100 | `20` | Tamaño de página; fuera de rango se ajusta. |
| `sort` | `campo,asc\|desc` | `apellidos,asc` | Campos: `nombre`, `apellidos`, `email`, `rol`, `activo`. |

Respuesta de usuario:

```json
{
  "id": 12,
  "nombre": "Ana",
  "apellidos": "Pérez",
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

Reglas del contrato:

- `version` es la versión global de la identidad y se envía al editar nombre y apellidos. `pertenencia.version` se envía al cambiar rol o estado. Una versión antigua responde `409`.
- `POST /usuarios` normaliza el email a minúsculas. Si la identidad ya existe y no pertenece a la mancomunidad, añade la pertenencia **sin** modificar nombre, apellidos ni contraseña; si ya pertenece, responde `409`.
- El alta de una identidad nueva genera una contraseña temporal **en el servidor**, activa `debeCambiarPassword`, fija una caducidad de 24 horas y no devuelve la contraseña. El titular puede restablecerla por la recuperación autoservicio si su email está verificado; el alta envía el enlace de verificación y el cambio de dirección exige doble confirmación. Mientras no esté verificado, el administrador la facilita fuera de banda.
- Una cuenta global desactivada no se puede añadir a otra mancomunidad: responde `422`. La administración de la mancomunidad no activa ni desactiva la cuenta global.
- `PUT /usuarios/{id}` solo cambia `nombre` y `apellidos`. El email queda fuera del alcance del administrador de tenant ([[ADR-028 - Verificación y cambio de email]]).
- `PATCH /usuarios/{id}/estado` y `PATCH /usuarios/{id}/rol` revocan los refresh de esa mancomunidad, incrementan `usuario_mancomunidad.token_version` e invalidan la caché de versiones: los access tokens en curso dejan de valer.
- Un administrador no puede desactivar su propia pertenencia ni dejar la mancomunidad sin al menos un administrador activo: responde `422` ([[Roles y permisos|AUT-07]]).
- `POST /usuarios/{id}/reset-password` exige `motivo` de 10–500 caracteres, no permite el autoreset, revoca todas las sesiones, incrementa `usuario.token_version`, activa el cambio obligatorio y deja traza en `auditoria_plataforma` con `RESET_PASSWORD`. Responde `204` sin cuerpo y nunca devuelve la contraseña.
- Los cambios de rol y de estado también se auditan (`CAMBIO_ROL`, `ACTIVACION_PERTENENCIA`, `DESACTIVACION_PERTENENCIA`).
- `Idempotency-Key` es opcional en estas rutas; es obligatoria en las acciones de cierre y reapertura de curso ([[ADR-033 - Idempotencia de peticiones sensibles]]).

> [!note] Un usuario puede existir en varias mancomunidades
> `POST /usuarios` reutiliza la identidad global si el email ya existe, pero **no** revela datos de otras mancomunidades. Solo añade la pertenencia de la mancomunidad activa.
>
> El administrador de mancomunidad no puede cambiar el email de un usuario de su tenant. La respuesta incluye `emailVerificado`; si es `false`, el administrador puede resetear la contraseña, pero la recuperación autoservicio no se habilita hasta que el titular confirme la dirección ([[ADR-028 - Verificación y cambio de email]]).

## 3.1 Plataforma

Solo accesible con `scope = PLATFORM` y `admin_plataforma = true`. No expone datos académicos de las mancomunidades.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/plataforma/mancomunidades` | Superadmin | Lista con `q`, `activo` y métricas bajo demanda (centros, usuarios y alumnos activos), sin tiempo real. |
| POST | `/plataforma/mancomunidades` | Superadmin | Crea nombre, código, tipo y primer administrador; siembra curso inicial. |
| GET | `/plataforma/mancomunidades/{id}` | Superadmin | Detalle y métricas. |
| PATCH | `/plataforma/mancomunidades/{id}` | Superadmin | Cambia nombre, tipo o duración máxima de franja, con motivo y auditoría. |
| PATCH | `/plataforma/mancomunidades/{id}/estado` | Superadmin | Suspende o reactiva. |
| POST | `/plataforma/mancomunidades/{id}/administradores` | Superadmin | Añade un administrador adicional. |

Reglas del contrato:

- Crear una mancomunidad es una transacción: mancomunidad + curso inicial + primer administrador + pertenencia.
- El código es único, se fija al crear la mancomunidad y no se modifica ni se reutiliza.
- El código es una etiqueta legible: no decide el tenant, no aparece en URLs ni en subdominios y no sirve para autorizar.
- El `PATCH /plataforma/mancomunidades/{id}` exige motivo de 10–500 caracteres y deja traza en la auditoría de plataforma; el `codigo` no se puede cambiar.
- Cambiar el tipo no altera las asignaturas existentes. Si la nueva `duracionMaximaFranjaMin` es menor que una franja ya existente, responde `422`.
- Suspender una mancomunidad impide login y refresh de sus pertenencias, pero no borra datos.
- Un administrador de mancomunidad no puede llamar a estas rutas aunque conozca la URL.
- El panel no permite leer alumnos, horarios ni asistencias.
- Las métricas se calculan al consultar el listado o el detalle; no hay panel en tiempo real en la v1.

## 3.2 Soporte de cuentas

Solo accesible con `scope = PLATFORM` y `admin_plataforma = true`. Administra cuentas de cualquier mancomunidad, nunca datos académicos ([[ADR-012 - Soporte de cuentas del superadministrador]]).

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/plataforma/usuarios` | Superadmin | Búsqueda global por `q`, `activo`, `rol`, `mancomunidadId`; devuelve pertenencias y estado. |
| GET | `/plataforma/usuarios/{id}` | Superadmin | Detalle global y pertenencias, sin datos académicos. |
| POST | `/plataforma/usuarios/{id}/reset-password` | Superadmin | Genera una contraseña temporal con cambio obligatorio; exige motivo y no devuelve la contraseña. |
| POST | `/plataforma/usuarios/{id}/desbloquear` | Superadmin | Levanta el bloqueo por intentos fallidos; exige motivo y queda auditado. |
| PATCH | `/plataforma/usuarios/{id}/estado` | Superadmin | Activa o desactiva la cuenta global; exige motivo y revoca sesiones. |
| PATCH | `/plataforma/usuarios/{id}/email` | Superadmin | Inicia la corrección del email con motivo; la dirección nueva queda pendiente hasta confirmar el enlace y no se aplica de inmediato. |
| PATCH | `/plataforma/usuarios/{id}/pertenencias/{mancomunidadId}` | Superadmin | Activa o desactiva una pertenencia; exige motivo. |
| PATCH | `/plataforma/usuarios/{id}/pertenencias/{mancomunidadId}/rol` | Superadmin | Cambia el rol entre `PROFESOR` y `ADMINISTRADOR`; exige motivo. |
| GET | `/plataforma/auditoria` | Superadmin | Filtros por actor, afectado, mancomunidad, acción y fechas. |

Reglas del contrato:

- Ninguna ruta de soporte devuelve alumnos, horarios, asistencias, observaciones, preparaciones ni matrículas.
- Toda acción sensible exige `motivo` de 10–500 caracteres y escribe en `auditoria_plataforma`.
- El desbloqueo de una cuenta también exige motivo y auditoría; el reset de contraseña limpia el bloqueo.
- No se puede conceder ni retirar `admin_plataforma` desde estas rutas.
- No se puede desactivar al último superadministrador activo.
- Cambiar el rol o desactivar una pertenencia revoca los refresh tokens del afectado e incrementa `tokenVersion`; el access token deja de valer en menos de 60 segundos.
- El reset no devuelve la contraseña temporal; la genera el servidor y se entrega al titular fuera de banda. El soporte no puede elegirla ni usarla para entrar como el afectado.
- El soporte puede **iniciar** un cambio de email con motivo, pero no confirmarlo: el enlace va a la dirección nueva y la anterior sigue vigente hasta entonces ([[ADR-028 - Verificación y cambio de email]]).
- El soporte no puede listar ni cerrar sesiones de otro usuario; su reset, desactivación o cambio de rol ya revoca las sesiones del afectado.
- Las acciones de soporte están limitadas a 60 por hora y actor ([[ADR-032 - Rate limiting de extremos sensibles]]).
- La impersonación no existe en la v1.

## 3.3 Bootstrap de plataforma

No hay endpoint HTTP. El primer `SUPERADMIN` se crea con el comando `--bootstrap-superadmin` y `APP_BOOTSTRAP_ENABLED=true`; la contraseña se lee de un fichero secreto o de la consola y nunca viaja en la API ([[ADR-034 - Bootstrap del primer superadministrador]]). El comando es idempotente si ya existe un superadministrador activo.

## 3.4 Derechos del interesado (preproducción)

No hay endpoints dedicados en la v1. Se resuelven con las rutas existentes y el soporte:

- **Acceso y rectificación:** usuarios y alumnos se consultan y editan con las rutas de las secciones 3 y 6; el soporte corrige cuentas con motivo.
- **Supresión:** se respeta la retención legal (asistencia, jornada, auditoría); si el dato no se puede borrar, se responde con el motivo y el plazo.
- **Portabilidad:** se cubre con el script de exportación lógica por mancomunidad ([[Copias de seguridad y exportación]] §5), filtrado por `mancomunidad_id`.
- **Limitación y oposición:** se tramitan por la mancomunidad responsable y se registran en la auditoría cuando interviene el soporte.

Los plazos legales (1 mes, prorrogable 2) y el procedimiento están en [[Privacidad y tratamiento de datos]] y [[Copias de seguridad y exportación]] §9.

## 4. Municipios

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/municipios` | Admin | Lista con `q` y `activo`, ordenada por nombre. |
| POST | `/municipios` | Admin | Crea con nombre y color opcional; si falta, asigna el primero libre de la paleta. |
| GET | `/municipios/{id}` | Admin | Detalle con sus centros. |
| PUT | `/municipios/{id}` | Admin | Edita nombre o color con `version`. |
| PATCH | `/municipios/{id}/estado` | Admin | Activa/desactiva con validación de centros activos. |

Parámetros del listado:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `q` | texto | — | Busca en el nombre sin distinguir mayúsculas. |
| `activo` | `true`, `false` | — | Filtra por el estado del municipio. |

Respuesta de municipio:

```json
{
  "id": 5,
  "nombre": "Alcalá de Henares",
  "color": "#2E7D32",
  "activo": true,
  "version": 0
}
```

El detalle añade los centros del municipio:

```json
{
  "id": 5,
  "nombre": "Alcalá de Henares",
  "color": "#2E7D32",
  "activo": true,
  "version": 0,
  "centros": [
    { "id": 12, "nombre": "Centro A", "activo": true, "version": 0 }
  ]
}
```

Reglas del contrato:

- `nombre` y `color` son únicos dentro de la mancomunidad. Un nombre repetido responde `409` con título `Conflicto`; un color repetido responde `409` con título `Color ya utilizado` y el nombre del municipio que ya lo usa.
- `color` es `#RRGGBB` y se normaliza a mayúsculas. Si no se envía al crear, el servidor asigna el primero libre de la paleta de 16 colores accesibles; si la paleta se agota, responde `422` y exige un color libre.
- `PUT /municipios/{id}` exige `version`; una versión antigua responde `409` con título `Conflicto de versión`.
- No se puede desactivar un municipio con centros activos; responde `409` con título `Municipio con centros activos` y el número de centros que lo impiden.
- Un municipio inactivo no se ofrece para centros nuevos, pero los centros existentes lo conservan.
- El color es del municipio y no del centro: cambiar el color afecta a todos sus centros y el horario lo recalcula al leer ([[ADR-040 - Municipio y color único por municipio]]).
- El municipio no dispara la carga de festivos ni valida tiempos de desplazamiento.

## 4.1 Centros

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/centros` | Admin | Lista con `q`, `municipioId` y `activo`, ordenada por nombre. |
| POST | `/centros` | Admin | Crea con `municipioId` obligatorio. |
| GET | `/centros/{id}` | Admin | Detalle con su municipio. |
| PUT | `/centros/{id}` | Admin | Edita, incluido el cambio de municipio, con `version`. |
| PATCH | `/centros/{id}/estado` | Admin | Activa/desactiva con validación de dependencias. |

Parámetros del listado:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `q` | texto | — | Busca en nombre y dirección sin distinguir mayúsculas. |
| `municipioId` | entero | — | Filtra por municipio de la mancomunidad activa. |
| `activo` | `true`, `false` | — | Filtra por el estado del centro. |

Respuesta de centro:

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

Reglas del contrato:

- `municipioId` es obligatorio y debe pertenecer a la mancomunidad activa; si no, responde `404`.
- Un municipio inactivo no se acepta para un centro nuevo ni para reasignar uno existente; responde `422`.
- `nombre` es único dentro de la mancomunidad; un duplicado responde `409`.
- El centro ya no tiene `localidad` ni `color`. La respuesta incluye `municipio: { id, nombre, color }` para que la interfaz pinte el color sin una segunda llamada.
- Cambiar de municipio no reescribe el histórico: las asignaturas y el horario muestran el municipio actual al leer.
- No se puede desactivar un centro con asignaturas activas asociadas en `asignatura_centro`, alumnos activos o profesores asignados a esas asignaturas; responde `409` con título `Centro con dependencias activas` y el detalle de las dependencias.
- Un centro inactivo conserva su municipio y su histórico.

## 4.2 Cursos escolares

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/cursos-escolares` | Admin | Lista paginada con filtro `estado`. |
| GET | `/cursos-escolares/activo` | Autenticado | Curso activo de la mancomunidad. |
| POST | `/cursos-escolares` | Admin | Crea un curso en `PLANIFICACION`. |
| PUT | `/cursos-escolares/{id}` | Admin | Edita código o fechas mientras esté en `PLANIFICACION`; exige `version`. |
| POST | `/cursos-escolares/{id}/activar` | Admin | Activa el curso y cierra el anterior en la misma transacción. |
| POST | `/cursos-escolares/{id}/cerrar` | Admin | Cierra con preflight y exige `Idempotency-Key`. |
| POST | `/cursos-escolares/{id}/reabrir` | Admin | Reapertura excepcional con `motivo` y `Idempotency-Key`. |

Parámetros del listado:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `estado` | `PLANIFICACION`, `ACTIVO`, `CERRADO` | — | Filtra por estado. |
| `page` | entero ≥ 0 | `0` | Página solicitada. |
| `size` | 1–100 | `20` | Tamaño de página; fuera de rango se ajusta. |
| `sort` | `campo,asc\|desc` | `fechaInicio,desc` | Campos: `codigo`, `fechaInicio`, `fechaFin`, `estado`. |

Alta:

```json
{
  "codigo": "2027-2028",
  "fechaInicio": "2027-09-01",
  "fechaFin": "2028-06-30"
}
```

`fechaInicio` y `fechaFin` son opcionales: si no se envían, se calculan como el 1 de septiembre del primer año y el 31 de agosto del segundo. Si se envía solo una, responde `422`.

Respuesta de curso:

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

`POST /cursos-escolares/{id}/activar` y `POST /cursos-escolares/{id}/reabrir` devuelven el curso resultante y, si cerraron otro, su preflight:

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

`cursoCerrado` es `null` si no había otro curso activo.

`POST /cursos-escolares/{id}/cerrar` devuelve:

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

Reglas del contrato:

- `codigo` cumple `YYYY-YYYY` con años consecutivos y es único dentro de la mancomunidad; un duplicado responde `409`.
- El alta crea siempre en `PLANIFICACION`. `PUT` solo se admite en `PLANIFICACION`; en otro estado responde `422`. Una `version` antigua responde `409` con título `Conflicto de versión`.
- `GET /cursos-escolares/activo` devuelve `404` si no hay ninguno activo; el frontend muestra un error de configuración.
- Activar un curso en `PLANIFICACION` cierra el anterior en la misma transacción con el mismo preflight y deja exactamente un `ACTIVO`. Si el curso ya está `ACTIVO`, responde `200` sin cambios y `cursoCerrado: null`. Un curso `CERRADO` debe reabrirse antes de activarse; si no, `409`.
- `cerrar` solo acepta un curso `ACTIVO`; en `PLANIFICACION` o `CERRADO` responde `409`. No borra nada: cancela las sesiones `PROGRAMADA` **sin asistencia** con motivo «Cierre del curso» y el actor que cierra, congela horarios y matrículas y devuelve `sesionesCanceladas` y `horariosCongelados`. Las sesiones `ABIERTA` o `CERRADA` no se tocan ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- `reabrir` solo acepta un curso `CERRADO`, exige `motivo` de 10–500 caracteres y, si hay otro curso `ACTIVO`, lo cierra con el mismo preflight en la misma transacción. No reactiva las sesiones canceladas ni genera sesiones retroactivas.
- `cerrar` y `reabrir` exigen `Idempotency-Key` (16–64 caracteres `[A-Za-z0-9_-]`); sin ella o con formato inválido responden `400`. Un reintento con la misma clave, ruta y cuerpo devuelve la respuesta guardada con `Idempotent-Replay: true`; la misma clave con otro cuerpo o ruta responde `409` con `code: CLAVE_IDEMPOTENCIA_REUTILIZADA`; una operación todavía `EN_CURSO` responde `409` con `code: OPERACION_EN_CURSO` y `Retry-After: 1` ([[ADR-033 - Idempotencia de peticiones sensibles]]).
- El cierre, la reapertura y la activación se auditan como `CIERRE_CURSO`, `REAPERTURA_CURSO` y `ACTIVACION_CURSO`, con actor, mancomunidad y recuentos.
- Las operaciones de matrícula, horario y preparación validan que el curso esté `ACTIVO`.

## 4.3 Días no lectivos

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/dias-no-lectivos` | Admin | Lista con `cursoEscolarId`, `centroId`, `tipo`, `desde`, `hasta`. |
| POST | `/dias-no-lectivos` | Admin | Crea uno o varios días globales (`centroId` nulo) o de un centro, con `tipo`, y cancela las sesiones `PROGRAMADA` sin asistencia de su ámbito. |
| DELETE | `/dias-no-lectivos/{id}` | Admin | Elimina un día si el curso no está `CERRADO`; no reactiva las sesiones ya canceladas. |
| DELETE | `/dias-no-lectivos` | Admin | Elimina un rango completo con `cursoEscolarId`, `centroId`, `desde` y `hasta`; devuelve `diasEliminados` y no reactiva sesiones. |

Reglas del contrato:

- `POST` acepta `fechaInicio` y `fechaFin` (iguales para un solo día), `tipo` obligatorio (`FESTIVO`, `VACACIONES`, `HUELGA`, `OTRO`) y `nombre`. Crea una fila por cada fecha natural del rango en una sola transacción ([[ADR-036 - Calendario con rangos, tipos y origen manual]]).
- `fechaInicio` y `fechaFin` deben pertenecer al curso, `fechaInicio <= fechaFin` y el rango no puede superar 366 días. Es todo o nada: si alguna fecha ya existe para el mismo ámbito, no se crea ninguna y se responde `409` con `fechasDuplicadas`.
- Un día global afecta a todos los centros; uno con `centroId` solo a las franjas y sesiones de ese centro, aunque la asignatura esté asociada a varios centros. Un día global y uno de centro para la misma fecha son redundantes y responden `409`.
- La creación devuelve `201` con `diasCreados`, `sesionesCanceladas` y la lista `dias`.
- El generador de sesiones omite las franjas cuya fecha y centro estén cubiertos, tanto por un día global como por un día de ese centro ([[ADR-042 - Asignatura en varios centros y centro por franja]]).
- La baja por rango usa los mismos filtros de ámbito y curso; el borrado no reactiva sesiones y el generador volverá a crear las `PROGRAMADA` futuras en la siguiente ejecución.
- El calendario de un curso `CERRADO` es de solo lectura.
- Solo la administración gestiona el calendario; un profesor recibe `403`. No se importan calendarios oficiales en la v1.

## 5. Asignaturas

> [!info] Alcance del contrato
> El módulo cubre el CRUD, los filtros, la escala numérica y las opciones alfanuméricas, la regla de instrumento, la desactivación con matrículas, `GET /configuracion`, la asignación y retirada de profesores y `GET /mis-asignaturas`. Las asignaturas se crean a nivel de mancomunidad y se asocian a uno o varios centros con `centroIds` ([[ADR-042 - Asignatura en varios centros y centro por franja]]); las sustituciones se detallan en §7.1.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/asignaturas` | Admin | Lista con `q`, `centroId`, `profesorId`, `tipo`, `requiereInstrumento`, `activo`; `centroId` filtra por centros asociados. |
| POST | `/asignaturas` | Admin | Crea con `centroIds` no vacío, `tipo` obligatorio, `requiereInstrumento` opcional y `escalaCalificacion` (`NUMERICA` por defecto). |
| GET | `/asignaturas/{id}` | Admin | Detalle con centros, escala, opciones de calificación y profesores asignados. |
| PUT | `/asignaturas/{id}` | Admin | Edita `centroIds`, `tipo`, `requiereInstrumento` y la configuración numérica; rechaza con `422` si el indicador no es válido para el tipo o si se intenta cambiar la escala con calificaciones. |
| PATCH | `/asignaturas/{id}/estado` | Admin | Activa/desactiva. |
| PUT | `/asignaturas/{id}/opciones-calificacion` | Admin | Reemplaza la lista ordenada de opciones de una asignatura alfanumérica. |
| POST | `/asignaturas/{id}/profesores` | Admin | Asigna un profesor con `profesorId` y devuelve la asignatura actualizada. |
| DELETE | `/asignaturas/{id}/profesores/{profesorId}` | Admin | Retira al profesor y responde `204`. |
| GET | `/mis-asignaturas` | Profesor | Asignaturas que imparte el usuario autenticado. |

Reglas del contrato:

- `tipo` es obligatorio y pertenece a la lista cerrada `MUSICA`, `DANZA`, `ARTES_ESCENICAS`, `IDIOMAS`, `DEPORTES` u `OTRO`; no depende del tipo de la mancomunidad.
- `centroIds` es obligatorio en `POST /asignaturas` y `PUT /asignaturas/{id}`: array no vacío de IDs de centros activos de la mancomunidad activa, guardado en `asignatura_centro`. Un centro de otra mancomunidad responde `404`; uno inactivo o una lista vacía, `422`.
- La combinación `mancomunidad + nombre + curso + grupo` es única sin que intervenga el centro: un duplicado responde `409`.
- Quitar un centro de `centroIds` que tenga franjas en él o matrículas `ACTIVAS` de alumnos de ese centro responde `409`.
- Toda respuesta de asignatura incluye `centros: [{ id, nombre, municipio: { id, nombre, color } }]`, ordenados por nombre; el color siempre va acompañado del nombre.
- `requiereInstrumento` solo puede ser `true` cuando `tipo = MUSICA`; si no, responde `422`.
- `escalaCalificacion` es `NUMERICA` o `ALFANUMERICA`. En la numérica se aceptan `notaMinima`, `notaMaxima`, `notaAprobado` y `decimales`; en la alfanumérica se ignoran y se envían `opcionesCalificacion`.
- Una asignatura alfanumérica debe tener entre 2 y 20 opciones, con etiqueta y orden únicos y al menos una aprobada. No se borra una opción con calificaciones: se desactiva.
- No se puede cambiar la escala de una asignatura que ya tiene calificaciones; responde `422`.
- El alta, la edición y el cambio de estado de una asignatura pueden alterar `modulos.instrumentos`; el frontend debe volver a pedir `GET /configuracion`.
- La respuesta de `GET /asignaturas`, `GET /asignaturas/{id}` y `GET /mis-asignaturas` incluye `centros` y `profesores` con `{ id, nombre, apellidos, email }`, ordenados estos últimos por apellidos y nombre.
- `POST /asignaturas/{id}/profesores` recibe `{"profesorId": N}`. La asignación es por asignatura, no por centro. El usuario debe tener una pertenencia **activa** con rol `PROFESOR` y cuenta activa en la mancomunidad del token; si la pertenencia está inactiva, el rol no es `PROFESOR` o la cuenta está desactivada, responde `422`. Un usuario de otra mancomunidad responde `404`.
- Asignar dos veces al mismo profesor a la misma asignatura responde `409` con título `Profesor ya asignado`. Retirar una asignación inexistente responde `404`.
- `DELETE /asignaturas/{id}/profesores/{profesorId}` responde `204` y no altera la versión de la asignatura, porque la asignación vive en `asignatura_profesor`.
- `GET /mis-asignaturas` solo está disponible para `PROFESOR` y usa la identidad del token: nunca recibe un `profesorId`. Devuelve las asignaturas asignadas en la mancomunidad activa, incluidas las inactivas con su flag `activo` y con sus `centros`, ordenadas por curso, grupo y nombre.
- El aislamiento se aplica también a la asignación: una asignatura o un profesor de otra mancomunidad responde `404`.

## 6. Alumnos, instrumentos y matrículas

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/alumnos` | Admin | Lista con `q`, `centroId`, `instrumentoId` y `activo`. |
| POST | `/alumnos` | Admin | Crea el alumno con su centro y los datos del tutor. |
| GET | `/alumnos/{id}` | Admin | Ficha con datos, matrículas e instrumentos condicionales. |
| PUT | `/alumnos/{id}` | Admin | Edita con `version`. |
| PATCH | `/alumnos/{id}/estado` | Admin | Activa o desactiva. |
| GET | `/alumnos/{id}/instrumentos` | Admin | Instrumentos del alumno. |
| PUT | `/alumnos/{id}/instrumentos` | Admin | Reemplaza la lista de instrumentos por nombres. |
| GET | `/alumnos/{id}/matriculas` | Admin | Matrículas del alumno, con filtros por curso y estado. |
| POST | `/alumnos/{id}/matriculas` | Admin | Matricula en una asignatura activa impartida en el centro del alumno. |
| PATCH | `/matriculas/{id}/baja` | Admin | Da de baja conservando el histórico. |
| PATCH | `/matriculas/{id}/reactivar` | Admin | Reactiva la matrícula y limpia `bajaAt`, `purgaAt` y `purgadaAt`. |
| GET | `/mis-alumnos` | Profesor | Alumnos con matrícula activa en sus asignaturas. |
| GET | `/instrumentos` | Autenticado | Catálogo con `q` y `activo`; incluye el número de alumnos activos. |
| POST | `/instrumentos` | Admin | Crea manualmente. |
| PATCH | `/instrumentos/{id}` | Admin | Renombra; si el nombre ya existe, fusiona. |
| POST | `/instrumentos/{id}/fusionar` | Admin | Fusiona con otro instrumento. |
| PATCH | `/instrumentos/{id}/estado` | Admin | Activa o desactiva. |

Reglas generales:

- Si `modulos.instrumentos` es `false`, todas las rutas de instrumentos, el filtro `instrumentoId` del listado de alumnos y las rutas de instrumentos del alumno responden `422`; los datos existentes no se borran ([[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]]).
- El módulo depende de las asignaturas activas, no del tipo de la mancomunidad.
- El catálogo de instrumentos no usa `version`: el nombre normalizado es la clave dentro de la mancomunidad y las operaciones de estado son idempotentes. La fusión es la única operación que elimina una fila, después de reasignar sus asociaciones.
- La baja de matrícula no borra asistencias ni historial; excluye al alumno de las listas que se abran desde `bajaAt` y la reactivación lo devuelve a las listas futuras ([[ADR-026 - Baja de alumno a mitad de curso]]).
- Solo se matricula en asignaturas activas impartidas en el centro del alumno (el centro del alumno entre los `centroIds` de la asignatura) y en el curso escolar `ACTIVO`. La matrícula no incorpora `centroId`. La matrícula duplicada `ACTIVA` responde `409`; si existe una `BAJA`, el alta la reactiva y responde `200`.
- La ficha devuelve `instrumentos: null` cuando el módulo está inactivo; los datos guardados se conservan y vuelven a mostrarse al reactivarlo.
- No se puede desactivar un alumno con matrículas `ACTIVA`; responde `409` y exige dar de baja primero.
- El alumno es local a la mancomunidad: no hay búsqueda global de menores ni deduplicación entre tenants.

### 6.1 Alumnos y tutores

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/alumnos` | Admin | Lista con `q`, `centroId`, `instrumentoId` y `activo`, ordenada por apellidos y nombre. |
| POST | `/alumnos` | Admin | Crea el alumno; responde `201` con `Location`. |
| GET | `/alumnos/{id}` | Admin | Ficha del alumno con su centro. |
| PUT | `/alumnos/{id}` | Admin | Edita los datos personales, el centro y el tutor con `version`. |
| PATCH | `/alumnos/{id}/estado` | Admin | Activa o desactiva con `version`. |

Parámetros del listado:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `q` | texto | — | Busca sin distinguir mayúsculas en `nombre`, `apellidos` o `tutorNombre`. |
| `centroId` | entero | — | Centro de la mancomunidad activa; uno ajeno no devuelve resultados. |
| `instrumentoId` | entero | — | Alumnos asociados al instrumento. Exige el módulo activo y responde `422` si no lo está. |
| `activo` | `true`, `false` | — | Filtra por el estado del alumno. |

Petición de alta o edición:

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

La edición añade `version`; el alta no lo envía. `centroId` es obligatorio en ambas.

Respuesta:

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

Reglas del contrato:

- `nombre` tiene entre 2 y 100 caracteres y `apellidos` entre 2 y 150; se limpian los espacios sobrantes.
- `fechaNacimiento` es opcional y no puede ser futura.
- Los datos del tutor son opcionales. Si se informa `tutorEmail`, debe tener formato válido; `tutorNombre` admite hasta 150 caracteres y `tutorTelefono` hasta 30.
- El centro debe estar activo y pertenecer a la mancomunidad activa al crear o al cambiar de centro. Un centro de otra mancomunidad responde `404`; uno inactivo, `422`.
- No se puede cambiar de centro mientras el alumno tenga matrículas `ACTIVA`; responde `409` con título `Alumno con matrículas activas`.
- No se puede desactivar un alumno con matrículas `ACTIVA`; responde `409` con el mismo título y exige dar de baja primero.
- Un alumno de otra mancomunidad responde `404` en el detalle, la edición y el cambio de estado.
- Una `version` desactualizada responde `409` con título `Conflicto de versión`.
- No hay borrado físico: la baja es `activo = false` y conserva matrículas, observaciones y asistencias.
- Un alumno sin tutor es válido; la aplicación no envía comunicaciones a las familias en la v1.

### 6.2 Instrumentos

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/instrumentos` | Autenticado | Catálogo con `q` y `activo`, ordenado por nombre. |
| POST | `/instrumentos` | Admin | Crea un instrumento manualmente. |
| PATCH | `/instrumentos/{id}` | Admin | Renombra; si el nombre ya existe, fusiona. |
| POST | `/instrumentos/{id}/fusionar` | Admin | Fusiona el instrumento de la ruta con otro. |
| PATCH | `/instrumentos/{id}/estado` | Admin | Activa o desactiva. |
| GET | `/alumnos/{id}/instrumentos` | Admin | Instrumentos asociados al alumno. |
| PUT | `/alumnos/{id}/instrumentos` | Admin | Reemplaza la lista de instrumentos del alumno. |

Parámetros del catálogo:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `q` | texto | — | Busca sin distinguir mayúsculas en `nombre`. |
| `activo` | `true`, `false` | — | Filtra por el estado del instrumento. |

Respuesta del catálogo:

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

`alumnosActivos` cuenta los alumnos con `activo = true` asociados al instrumento. Es el número que bloquea la desactivación.

Petición de alta o renombrado:

```json
{
  "nombre": "Piano de cola"
}
```

Reglas del catálogo:

- El nombre se normaliza: se recortan los espacios, se colapsan los internos y se guarda con la primera letra en mayúscula y el resto en minúsculas.
- La comparación de nombres no distingue mayúsculas ni acentos. Un nombre duplicado activo responde `409` con título `Instrumento duplicado`.
- Si el nombre ya existe pero está inactivo, el alta lo reactiva y responde `200` en lugar de `201`; el renombrado lo reutiliza y responde `200`.
- Un nombre de instrumento tiene entre 1 y 80 caracteres.
- `PATCH /instrumentos/{id}` con un nombre que ya pertenece a otro instrumento **fusiona** el instrumento de la ruta en el existente: mueve las asociaciones sin duplicarlas, reactiva el destino y elimina la fila origen. La respuesta es el instrumento destino.
- `POST /instrumentos/{id}/fusionar` recibe `{"instrumentoId": 9}` y aplica la misma fusión; el instrumento de la ruta desaparece y el destino queda activo. Fusionar consigo mismo responde `422`.
- La desactivación exige que no haya alumnos activos asociados; si los hay, responde `409` con título `Instrumento con alumnos activos` y el número en el detalle. Los alumnos inactivos no bloquean.
- El catálogo es propio de la mancomunidad activa. Un instrumento de otra mancomunidad responde `404`.
- El catálogo solo lo modifican los administradores; el profesorado puede consultarlo.

Asignación al alumno:

```json
{
  "instrumentos": ["Piano de cola", "Violín"]
}
```

Respuesta de `GET` y `PUT`:

```json
[
  { "id": 3, "nombre": "Piano de cola", "activo": true },
  { "id": 5, "nombre": "Violín", "activo": true }
]
```

- `PUT` reemplaza la lista completa: un nombre que no existe se crea, uno existente se reutiliza y uno inactivo se reactiva. Una lista vacía deja al alumno sin instrumentos.
- Se admiten entre 0 y 10 instrumentos. Un nombre en blanco o una lista con el mismo instrumento repetido responde `400` o `422` según el caso.
- Los nombres se normalizan igual que en el catálogo y la respuesta se ordena por nombre.
- La asignación no usa `version`: la última petición válida sustituye la lista anterior.
- Un alumno de otra mancomunidad responde `404`. El profesor no asigna instrumentos.

## 6.3 Matrículas y ficha

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/alumnos/{id}` | Admin | Ficha con datos personales, matrículas e instrumentos condicionales. |
| GET | `/alumnos/{id}/matriculas` | Admin | Matrículas del alumno; admite `cursoEscolarId` y `estado`. |
| POST | `/alumnos/{id}/matriculas` | Admin | Matricula en una asignatura; responde `201` o `200` si reactiva una baja. |
| PATCH | `/matriculas/{id}/baja` | Admin | Da de baja con `bajaAt` opcional y calcula `purgaAt`. |
| PATCH | `/matriculas/{id}/reactivar` | Admin | Reactiva y limpia las fechas de baja y purga. |
| GET | `/mis-alumnos` | Profesor | Alumnos con matrícula `ACTIVA` en sus asignaturas. |

La ficha de `GET /alumnos/{id}` mantiene los campos de datos personales y añade las matrículas y los instrumentos:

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

- `matriculas` incluye las `ACTIVA` y las `BAJA` como histórico, ordenadas por curso descendente y después por asignatura. El listado admite `cursoEscolarId` y `estado=ACTIVA|BAJA`.
- `instrumentos` es `null` cuando `modulos.instrumentos` es `false`; la lista se conserva en la base y vuelve a aparecer al reactivar el módulo ([[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]]).

Petición de matrícula:

```json
{
  "asignaturaId": 8,
  "cursoEscolarId": 3
}
```

`cursoEscolarId` es opcional: si se omite, se usa el curso `ACTIVO` de la mancomunidad. Reglas del alta:

- El alumno debe estar activo. Un alumno inactivo responde `422` y hay que activarlo antes de matricularlo.
- La asignatura debe estar activa, pertenecer a la mancomunidad e impartirse en el centro del alumno, es decir, tener el `centroId` del alumno entre sus `centroIds`. Una asignatura de otra mancomunidad responde `404`; una inactiva o que no se imparte en el centro del alumno, `422`.
- El curso debe existir en la mancomunidad y estar `ACTIVO`; un curso en `PLANIFICACION` o `CERRADO` responde `422`.
- Una matrícula `ACTIVA` para la misma asignatura y curso responde `409` con título `Matrícula duplicada`. Si ya existe una `BAJA`, el alta la reactiva, limpia las fechas y responde `200` sin crear otra fila.
- La matrícula no genera conflictos de alumno contra horarios; la comprobación contra horarios `FINALIZADO` se prevé junto con los horarios ([[ADR-021 - Validación de conflictos de alumno]]).

Baja y reactivación:

- `PATCH /matriculas/{id}/baja` acepta un cuerpo opcional `{"bajaAt": "2026-11-04T10:00:00"}`. Sin `bajaAt`, se usa la hora UTC del servidor. La respuesta incluye `estado: "BAJA"`, `bajaAt`, `purgaAt = bajaAt + 2 años`, `purgadaAt: null` y la `version` incrementada.
- Repetir la baja de una matrícula ya `BAJA` es idempotente: devuelve el estado actual sin cambiar las fechas.
- `PATCH /matriculas/{id}/reactivar` devuelve la matrícula a `ACTIVA`, limpia `bajaAt`, `purgaAt` y `purgadaAt` y es idempotente si ya estaba activa.
- La baja no borra asistencias, calificaciones ni historial; solo excluye al alumno de las listas que se abran a partir de `bajaAt`. La reactivación no añade filas a sesiones ya abiertas ([[ADR-026 - Baja de alumno a mitad de curso]]).
- Ninguna de las dos operaciones exige `version`: la última petición válida gana y la columna `version` se devuelve para trazabilidad.

`GET /mis-alumnos`:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `q` | texto | — | Busca sin distinguir mayúsculas en `nombre`, `apellidos` o `tutorNombre`. |
| `centroId` | entero | — | Centro de la mancomunidad activa. |
| `asignaturaId` | entero | — | Limita a una asignatura que imparta el profesor; si no la imparte, responde `404`. |
| `cursoEscolarId` | entero | Curso `ACTIVO` | Curso escolar de las matrículas. Si no hay curso activo, no filtra por curso. |

- Solo devuelve alumnos con matrícula `ACTIVA` en alguna asignatura asignada al profesor autenticado, sin duplicados y ordenados por apellidos y nombre.
- La identidad del profesor sale del token; la ruta no acepta un `profesorId`.
- Un administrador recibe `403`: su vista global es `GET /alumnos`.

## 6.4 Calificaciones y evaluaciones

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/evaluaciones` | Ambos | Lista por `cursoEscolarId`, con filtro opcional `activa`. |
| POST | `/evaluaciones` | Admin | Crea una evaluación del curso. |
| PUT | `/evaluaciones/{id}` | Admin | Edita nombre, orden y fechas. |
| PATCH | `/evaluaciones/{id}/estado` | Admin | Activa/desactiva. |
| GET | `/calificaciones` | Ambos | Filtros `asignaturaId`, `evaluacionId`, `matriculaId` y `cursoEscolarId`; el profesor solo ve sus asignaturas. |
| GET | `/calificaciones/cuaderno` | Ambos | Filas del cuaderno: matrícula, alumno y nota de una asignatura y evaluación. |
| POST | `/calificaciones` | Profesor | Crea una calificación. |
| PUT | `/calificaciones/{id}` | Profesor | Corrige una calificación propia. |
| DELETE | `/calificaciones/{id}` | Profesor | Elimina una calificación propia mientras el curso no esté cerrado. |
| PUT | `/calificaciones/lote` | Profesor | Guarda o corrige varias calificaciones de una asignatura y evaluación. |
| GET | `/alumnos/{id}/calificaciones` | Ambos | Histórico por curso, asignatura y evaluación; el profesor solo ve sus asignaturas. |

### Evaluaciones

- `GET /evaluaciones` sin `cursoEscolarId` usa el curso `ACTIVO` de la mancomunidad. Si no hay curso activo, responde `422`. Se ordena por `orden` ascendente y devuelve tanto las activas como las inactivas; `?activa=false` permite consultar solo las desactivadas.
- `POST /evaluaciones` recibe `cursoEscolarId` opcional (por defecto el curso activo), `nombre` (1–80), `orden` (1–99), `fechaInicio`, `fechaFin` y `activa` opcional (`true` por defecto). Devuelve `201` y `Location: /api/v1/evaluaciones/{id}`.
- El nombre se recorta y es único dentro del curso sin distinguir mayúsculas ni acentos; el orden también es único. Un duplicado responde `409` con título `Evaluación duplicada`.
- `fechaFin` debe ser igual o posterior a `fechaInicio` y ambas deben caer dentro del rango del curso escolar. Si no, responde `422`.
- `PUT /evaluaciones/{id}` recibe `nombre`, `orden`, `fechaInicio`, `fechaFin` y `version`. No cambia de curso. Una versión desactualizada responde `409` con título `Conflicto de versión`.
- `PATCH /evaluaciones/{id}/estado` recibe `{"activa": false, "version": 2}`. Desactivar una evaluación no borra sus calificaciones; una evaluación inactiva no se ofrece para notas nuevas. No existe borrado físico.
- En un curso `CERRADO` no se crean ni editan evaluaciones ni se cambia su estado; solo se consultan. Un curso o una evaluación de otra mancomunidad responde `404`.
- Las evaluaciones son del curso escolar, no de una asignatura: todas las asignaturas comparten el mismo calendario.

### Calificaciones

- Una calificación se guarda por `matriculaId` y `evaluacionId`. En la escala numérica se envía `valorNumerico`; en la alfanumérica, `opcionCalificacionId`. Exactamente uno de los dos, nunca ambos; si faltan los dos o llegan ambos, responde `422`.
- El valor numérico debe estar entre `notaMinima` y `notaMaxima` y no superar los `decimales` configurados en la asignatura; si no, responde `422`.
- La opción debe pertenecer a la misma asignatura y estar activa; si no, responde `422`. Una asignatura numérica no admite opciones y una alfanumérica no admite `valorNumerico`.
- La evaluación debe pertenecer al mismo curso escolar que la matrícula y estar activa para una nota nueva. Corregir o eliminar una nota existente sigue permitido aunque la evaluación se haya desactivado, salvo que el curso esté `CERRADO`.
- Solo puede existir una calificación por matrícula y evaluación; el duplicado responde `409` con título `Calificación duplicada`.
- El profesor solo califica asignaturas que imparte y alumnos con matrícula `ACTIVA`; la administración solo consulta y recibe `403` en las rutas de escritura. Una asignatura o matrícula que el profesor no puede gestionar responde `404`.
- En un curso `CERRADO` no se crean, editan ni eliminan calificaciones; solo se consultan. La baja de matrícula conserva las calificaciones como histórico y bloquea nuevas altas, correcciones y borrados ([[ADR-026 - Baja de alumno a mitad de curso]]).
- `POST /calificaciones` devuelve `201` y `Location: /api/v1/calificaciones/{id}`. El `profesorId` se toma del token y no se envía en el cuerpo.
- `PUT /calificaciones/{id}` exige `version` y solo lo puede usar el profesor que creó la nota; otro profesor de la misma asignatura recibe `404`. `DELETE /calificaciones/{id}` responde `204` y aplica la misma restricción.
- `PUT /calificaciones/lote` recibe `asignaturaId`, `evaluacionId` e `items` con `matriculaId`, el valor y `comentario` opcional. Crea las notas que faltan y corrige las existentes en una sola transacción; no exige `version` por fila y, si un ítem falla, no se guarda ninguno. Admite entre 1 y 200 ítems y no permite repetir `matriculaId`.
- `GET /calificaciones/cuaderno?asignaturaId=8&evaluacionId=4` devuelve una fila por matrícula `ACTIVA` de la asignatura en el curso de la evaluación, ordenadas por apellidos y nombre. Cada fila lleva `calificacionId`, `matriculaId`, `alumno`, `valorNumerico`, `opcionCalificacion`, `comentario` y `version`; los campos de la nota, el identificador y la versión son `null` si el alumno aún no tiene calificación. El profesor solo obtiene las asignaturas que imparte y otra asignatura responde `404`; la administración también puede consultarlo.
- `GET /calificaciones` devuelve las notas ordenadas por curso descendente, asignatura, orden de evaluación y apellidos y nombre del alumno. Todos los filtros son opcionales, pero el profesor solo obtiene las de sus asignaturas; si envía `asignaturaId` de una asignatura que no imparte, responde `404`.
- `GET /alumnos/{id}/calificaciones` mantiene el histórico de matrículas `BAJA` y admite `cursoEscolarId`, `asignaturaId` y `evaluacionId`. La ficha administrativa `GET /alumnos/{id}` incluye la misma lista en `calificaciones`.
- La respuesta incluye `id`, `matriculaId`, `alumno`, `asignatura`, `cursoEscolar`, `evaluacion`, `valorNumerico`, `opcionCalificacion`, `comentario`, `profesor`, `createdAt`, `updatedAt` y `version`.
- No se calculan medias, boletines ni expedientes en la v1 ([[ADR-039 - Calificaciones por asignatura y escala configurable]]).

## 7. Horarios

El horario se organiza en torno a [[Horario del profesor]]: un registro por profesor y curso con estado `BORRADOR` o `FINALIZADO`. Las franjas se crean dentro de ese horario.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/horarios` | Admin | Lista con `curso`, `centroId`, `profesorId`, `dia`, `estado`. |
| GET | `/horarios/semana` | Admin | Rejilla semanal por profesor (`profesorId`) o por grupo (`centroId` + `curso` + `grupo`). |
| GET | `/horarios/mios/semana` | Profesor | Rejilla semanal propia del curso indicado. |
| GET | `/horarios/grupos/semana` | Admin y profesor | Rejilla semanal de un grupo (`centroId` + `curso` + `grupo`) con las asignaturas asociadas a ese centro; el profesor solo si imparte alguna. |
| GET | `/horarios/{id}` | Admin | Detalle del horario de un profesor con estado, franjas y autores. |
| POST | `/horarios` | Admin | Crea el horario `BORRADOR` de un profesor (`profesorId` + `cursoEscolarId`); si ya existe, lo devuelve. |
| POST | `/horarios/{id}/franjas` | Admin | Crea una franja en el horario en `BORRADOR`, con `centroId` obligatorio. |
| PUT | `/horarios/{id}/franjas/{franjaId}` | Admin | Edita una franja en `BORRADOR`. |
| DELETE | `/horarios/{id}/franjas/{franjaId}` | Admin | Elimina una franja en `BORRADOR`. |
| POST | `/horarios/{id}/finalizar` | Admin | Valida y pasa el horario a `FINALIZADO`; registra la transición con el autor. |
| GET | `/horarios/mios` | Profesor | Horario propio del curso indicado, con estado y franjas. |
| POST | `/horarios/mios/franjas` | Profesor | Crea una franja en el horario en `BORRADOR`, con `centroId` obligatorio. |
| PUT | `/horarios/mios/franjas/{franjaId}` | Profesor | Edita una franja en `BORRADOR`. |
| DELETE | `/horarios/mios/franjas/{franjaId}` | Profesor | Elimina una franja en `BORRADOR`. |
| POST | `/horarios/mios/finalizar` | Profesor | Valida y pasa el horario a `FINALIZADO`; registra la transición en el historial. |
| POST | `/horarios/{id}/reabrir` | Admin | Reabre un horario `FINALIZADO`; exige `motivo`, registra la traza y cancela las solicitudes pendientes. |
| GET | `/horarios/{id}/copia` | Admin y profesor titular | Previsualiza la copia al curso destino (`cursoEscolarDestinoId`) con `franjasCopiables` y `franjasOmitidas`; no escribe nada. |
| POST | `/horarios/{id}/copiar` | Admin y profesor titular | Crea un horario `BORRADOR` en el curso destino con las franjas válidas y devuelve `franjasOmitidas`. |
| GET | `/horarios/{id}/historial` | Admin | Traza de creación, finalización, reapertura y copia, con autor, fecha y motivo. |

Reglas del contrato:

- Crear la primera franja crea el horario en `BORRADOR` si no existe.
- El profesor titular y cualquier administrador de la mancomunidad pueden crear, editar, eliminar y finalizar franjas mientras el horario está en `BORRADOR`.
- Las operaciones de escritura devuelven `409` si el horario está `FINALIZADO`.
- `finalizar` devuelve `422` con el detalle de los conflictos si la validación falla.
- La consulta del horario incluye `estado`, `finalizadoAt`, `creadoPor` y `actualizadoPor` para que el frontend decida qué acciones mostrar.
- Las respuestas de horario y franja exponen `creadoPor` y `actualizadoPor`; la edición normal del administrador no exige `motivo`.
- `POST /horarios/{id}/reabrir` solo acepta horarios `FINALIZADO`; en otro estado devuelve `409`. El cuerpo exige `motivo` de 10–500 caracteres.
- La reapertura no modifica franjas, devuelve el horario a `BORRADOR`, registra la transición en el historial y cancela las solicitudes `PENDIENTE` en la misma transacción.
- El historial del horario solo lo consulta la administración; el profesor ve el estado y el motivo de la última reapertura.
- El profesor no puede llamar a `reabrir` ni a `historial` aunque conozca el ID.
- El administrador escribe franjas solo a través de `/horarios/{id}/franjas` y solo si el horario está en `BORRADOR`; no usa las rutas `/horarios/mios/**`.
- Un horario de otra mancomunidad responde `404` en lectura y escritura, también para el administrador.
- La rejilla cubre **lunes a domingo** y devuelve las franjas ordenadas por día y hora de inicio; los días vacíos también forman parte de la vista.
- Cada franja y cada celda de la rejilla incluyen `centro: { id, nombre, municipio: { id, nombre, color } }`, elegido entre los centros de la asignatura. El color siempre va acompañado del nombre y no se guarda en la franja: si cambia el municipio o su color, la siguiente lectura lo refleja ([[ADR-040 - Municipio y color único por municipio]]).
- La vista por profesor muestra solo sus franjas; la vista por grupo sigue usando `centroId + curso + grupo` y muestra las asignaturas asociadas a ese centro, con el profesor de cada franja.
- El profesor solo puede consultar la rejilla de un grupo donde imparte alguna asignatura; si no, responde `404`.
- La vista por grupo es siempre de solo lectura, también para el profesor.
- `cursoEscolarId` es opcional: si se omite, se usa el curso activo de la mancomunidad.
- Si se envían `centroId`, `curso` y `grupo`, deben llegar los tres; si falta alguno, responde `400`.
- Crear o editar una franja que comparta al menos un alumno `ACTIVA` con otra franja solapada del mismo curso responde `422` con `conflictos`. La misma validación se repite al finalizar ([[ADR-021 - Validación de conflictos de alumno]]).
- Los conflictos de profesor se validan solo dentro de la mancomunidad activa. Un mismo profesor global puede tener horarios en otra mancomunidad y el sistema no comprueba esos solapamientos ([[ADR-022 - Conflictos de profesor entre mancomunidades]]).
- Al borrar una franja, las sesiones `PROGRAMADA` sin asistencia se eliminan y las que tienen lista se conservan con `franjaId` nulo ([[ADR-020 - Borrado de franjas y conservación de sesiones]]).
- `POST /horarios/{id}/copiar` solo copia franjas cuya asignatura siga activa, cuyo profesor siga asignado, cuyo centro siga entre los `centroIds` de la asignatura y que pertenezcan a la misma mancomunidad; cada franja copiada conserva su `centroId`. Si el curso destino ya tiene horario para ese profesor, responde `409`; si no queda ninguna franja válida, `422`. No copia sesiones, solicitudes ni historial y registra `COPIA` con `origenHorarioId` ([[ADR-023 - Copia de horario al curso siguiente]]).
- La copia solo se permite si el curso destino está en `PLANIFICACION` o `ACTIVO`; un curso `CERRADO` responde `409`.
- Un horario de un curso `CERRADO` queda congelado: se consulta, pero no se editan franjas ni se finaliza hasta reabrir el curso ([[ADR-024 - Cierre y reapertura de curso escolar]]).

Ejemplo de reapertura:

```json
{
  "motivo": "Corregir el aula de dos franjas antes de publicar el horario"
}
```

### Horario propio del profesor

> [!info] Alcance del contrato
> La rejilla semanal propia, la consulta del horario propio y el CRUD de franjas propias en `BORRADOR` forman parte del contrato. La finalización y la validación de solapamientos, el horario administrado, las solicitudes, la reapertura, la vista por grupo y la copia se detallan en las secciones siguientes.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/horarios/mios/semana` | Profesor | Rejilla de lunes a domingo del curso indicado, con los siete días. |
| GET | `/horarios/mios` | Profesor | Horario propio del curso indicado con la lista plana de franjas. |
| POST | `/horarios/mios/franjas` | Profesor | Crea una franja; si no hay horario, lo crea en `BORRADOR`. |
| PUT | `/horarios/mios/franjas/{franjaId}` | Profesor | Edita una franja propia con `version` y `centroId` obligatorio. |
| DELETE | `/horarios/mios/franjas/{franjaId}` | Profesor | Elimina una franja propia; responde `204`. |

Parámetros:

| Parámetro | Valores | Por defecto | Reglas |
| --- | --- | --- | --- |
| `cursoEscolarId` | entero | Curso `ACTIVO` | Solo en las consultas. Un curso de otra mancomunidad responde `404`; sin curso `ACTIVO` y sin parámetro, `422`. |
| `cursoEscolarId` | entero | Curso del horario o `ACTIVO` | Opcional en el alta. Si se omite, se usa el curso `ACTIVO`; cada curso tiene su propio horario. |

Respuesta de la rejilla:

```json
{
  "horarioId": 21,
  "estado": "BORRADOR",
  "finalizadoAt": null,
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "profesor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "totalFranjas": 3,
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
    { "diaSemana": "MARTES", "franjas": [] },
    { "diaSemana": "MIÉRCOLES", "franjas": [] },
    { "diaSemana": "JUEVES", "franjas": [] },
    { "diaSemana": "VIERNES", "franjas": [] },
    { "diaSemana": "SÁBADO", "franjas": [] },
    { "diaSemana": "DOMINGO", "franjas": [] }
  ]
}
```

Reglas del contrato:

- La identidad del profesor sale del token: las rutas `/horarios/mios/**` no aceptan `profesorId`. Un usuario con rol distinto recibe `403`.
- Si el profesor aún no tiene horario en el curso, la rejilla responde `200` con `horarioId: null`, `estado: null`, `finalizadoAt: null`, `totalFranjas: 0` y los siete días vacíos. El frontend trata ese caso como editable.
- La rejilla devuelve siempre los siete días, de lunes a domingo, aunque estén vacíos. Las franjas se ordenan por día y hora de inicio.
- Cada franja incluye `centro: { id, nombre, municipio: { id, nombre, color } }`, resuelto por `Franja → Centro → Municipio` al leer. El color no se guarda en la franja y siempre va acompañado del nombre ([[ADR-040 - Municipio y color único por municipio]]).
- La primera franja crea el horario en `BORRADOR` con el profesor del token y el curso indicado o el `ACTIVO`. El horario guarda `creadoPor` y `actualizadoPor`.
- Las escrituras solo se permiten mientras el horario está en `BORRADOR`. Un horario `FINALIZADO` responde `409`; un curso `CERRADO` responde `409` ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- La franja debe pertenecer al horario del profesor autenticado. Una franja de otro profesor o de otra mancomunidad responde `404`.
- `diaSemana` admite `LUNES`, `MARTES`, `MIÉRCOLES`, `JUEVES`, `VIERNES`, `SÁBADO` y `DOMINGO`; también se acepta la forma sin tilde (`MIERCOLES`, `SABADO`).
- `horaInicio` y `horaFin` usan `HH:mm` y `horaFin` debe ser posterior a `horaInicio`. Si la mancomunidad define `duracionMaximaFranjaMin`, la franja no puede superarla; sin máximo, no hay límite superior ([[Franja horaria]]).
- La asignatura debe estar activa, pertenecer a la mancomunidad activa y estar asignada al profesor en `asignatura_profesor`. Una asignatura ajena responde `404`; una inactiva o no asignada, `422`. `centroId` es obligatorio al crear o editar la franja y debe ser uno de los centros de la asignatura (`centroIds`); en otro caso responde `422`. La franja queda definida por asignatura + centro + día + horas + aula.
- `aula` es texto libre de hasta 100 caracteres y puede omitirse.
- `PUT` exige `version`; una versión desactualizada responde `409` con título `Conflicto de versión`.
- `DELETE` no exige `version` y responde `204`. El borrado con conservación de sesiones de [[ADR-020 - Borrado de franjas y conservación de sesiones]] se aplica cuando existan sesiones.
- Crear o editar una franja valida solapamientos de profesor, de grupo (`centroId + curso + grupo` de la franja) y de alumno (solo entre franjas del centro del alumno) y responde `422` con `conflictos`; la misma validación se repite al finalizar. Los extremos que se tocan no cuentan como solape: se compara `[horaInicio, horaFin)` ([[ADR-021 - Validación de conflictos de alumno]]).
- `GET /horarios/mios` devuelve la lista plana de franjas ordenada por día y hora de inicio, con `horarioId: null` y `franjas: []` si aún no hay horario.
- Un curso o un horario de otra mancomunidad responde `404` en lectura y escritura.

### Horario administrado

> [!info] Alcance del contrato
> El alta idempotente del horario de un profesor, el detalle y el CRUD de franjas por la administración, con la autoría del administrador, forman parte del contrato. La finalización y la validación de solapamientos se detallan en su sección; la vista global, la reapertura, la vista por grupo y la copia completan el contrato de horarios.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| POST | `/horarios` | Admin | Crea el horario `BORRADOR` de un profesor; si ya existe, lo devuelve. |
| GET | `/horarios/{id}` | Admin | Detalle del horario con estado, franjas y autores. |
| POST | `/horarios/{id}/franjas` | Admin | Crea una franja en el horario en `BORRADOR`, con `centroId` obligatorio. |
| PUT | `/horarios/{id}/franjas/{franjaId}` | Admin | Edita una franja con `version` y `centroId` obligatorio. |
| DELETE | `/horarios/{id}/franjas/{franjaId}` | Admin | Elimina una franja del horario; responde `204`. |

Alta del horario:

```json
{
  "profesorId": 7,
  "cursoEscolarId": 4
}
```

Reglas del contrato:

- `cursoEscolarId` es opcional; si se omite, se usa el curso `ACTIVO` de la mancomunidad y, sin curso activo, responde `422`.
- El profesor debe tener una pertenencia activa con rol `PROFESOR` en la mancomunidad activa. Un usuario de otra mancomunidad responde `404`; un usuario de la mancomunidad que no es profesor activo responde `422`.
- Si el horario no existe, se crea en `BORRADOR` con el profesor indicado y el administrador del token como `creadoPor` y `actualizadoPor`; responde `201` con `Location: /api/v1/horarios/{id}`.
- Si el horario ya existe, se devuelve tal cual con `200`, sin crear un duplicado y sin cambiar su estado. Un horario `FINALIZADO` también se devuelve, para que la administración pueda consultarlo; las escrituras siguen bloqueadas.
- Crear un horario nuevo en un curso `CERRADO` responde `409` con título `Curso cerrado`.
- Las franjas se crean, editan y borran igual que en el horario propio del profesor: `horaFin` posterior a `horaInicio`, duración máxima de la mancomunidad, asignatura activa y asignada al profesor del horario, y `PUT` con `version`. La asignatura no se toma del token: se valida contra el profesor del horario.
- El profesor de la franja es siempre el del horario; no se envía `profesorId` en el cuerpo. `creadoPor` y `actualizadoPor` de la franja son el administrador que la escribe, y el horario actualiza su `actualizadoPor`.
- Las escrituras exigen horario `BORRADOR` y curso no `CERRADO`; en otro caso responden `409`.
- Una franja que no pertenece al horario indicado responde `404`, igual que un horario o una franja de otra mancomunidad.
- El administrador no usa las rutas `/horarios/mios/**`; recibe `403`. El profesor recibe `403` en `/horarios/**` y `/horarios/{id}`.
- La edición administrativa no exige `motivo`: la autoría y la fecha quedan en la franja y en el horario ([[ADR-016 - Horario editable por profesor y administrador]]).
- La validación de solapamientos y la finalización se aplican también a las franjas administradas.

### Finalización y solapamientos

> [!info] Alcance del contrato
> La validación de solapamientos de profesor, grupo y alumno al crear o editar franjas y al finalizar, la finalización por el profesor titular o por la administración, el bloqueo posterior y la traza `FINALIZACION` forman parte del contrato. La reapertura, la consulta del historial y las solicitudes se detallan en las secciones correspondientes.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| POST | `/horarios/mios/finalizar` | Profesor | Finaliza el horario propio; cuerpo opcional `{ "cursoEscolarId": 4 }`. |
| POST | `/horarios/{id}/finalizar` | Admin | Finaliza el horario indicado; no usa cuerpo. |

Cuerpo del profesor:

```json
{
  "cursoEscolarId": 4
}
```

Reglas del contrato:

- `POST /horarios/mios/finalizar` usa la identidad del token y no acepta `profesorId`; un usuario que no sea `PROFESOR` recibe `403`. `POST /horarios/{id}/finalizar` es solo para la administración y responde `404` si el horario es de otra mancomunidad.
- `cursoEscolarId` es opcional: si se omite, se usa el curso `ACTIVO`; sin curso activo, `422`. Un curso de otra mancomunidad responde `404`; si el profesor no tiene horario en ese curso, `404`.
- La finalización exige al menos una franja. Un horario vacío responde `422` con `detail` «El horario no tiene franjas; añade al menos una antes de finalizarlo».
- El curso no puede estar `CERRADO`: responde `409` con título `Curso cerrado` ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- El horario debe estar en `BORRADOR`: si ya está `FINALIZADO`, responde `409` con título `Horario finalizado`.
- Todas las franjas deben tener una asignatura activa y asignada al profesor del horario; si no, `422`.
- Se validan solapamientos de profesor, de grupo y de alumno comparando intervalos `[horaInicio, horaFin)`: tocar los extremos no es solape.
  - **Profesor:** otra franja del mismo profesor y curso escolar en la mancomunidad activa. No se comprueban horarios del mismo profesor en otra mancomunidad ([[ADR-022 - Conflictos de profesor entre mancomunidades]]).
  - **Grupo:** otra franja del mismo `centroId + curso + grupo` (el `centroId` es el de la franja) y curso escolar, aunque sea de otro profesor.
  - **Alumno:** otra franja de una asignatura distinta del mismo curso escolar que comparte al menos una matrícula `ACTIVA` con la asignatura de la franja. Solo se compara con franjas del centro del alumno, aunque la asignatura se imparta en otros centros, y se aplica aunque los grupos sean distintos ([[ADR-021 - Validación de conflictos de alumno]]).
- La misma validación se ejecuta al crear o editar una franja. En ese caso el `detail` es «La franja se solapa con otra existente» y la franja no se guarda.
- Si hay conflictos, responde `422` con `detail` «El horario tiene solapamientos; corrígelos antes de finalizarlo» y un array `conflictos`. Cada elemento informa de `tipo` (`PROFESOR`, `GRUPO` o `ALUMNO`), `asignaturaId`, `asignaturaNombre`, `diaSemana`, `horaInicio`, `horaFin`, `horarioId`, `franjaId` y `detalle`; el tipo `ALUMNO` añade `alumnoId` y `alumno`. Los campos que no aplican se omiten.
- Al finalizar correctamente, el horario pasa a `FINALIZADO`, guarda `finalizadoAt` y `actualizadoPor` con el actor, y escribe una fila `FINALIZACION` en `historial_horario` (`BORRADOR` → `FINALIZADO`, sin motivo, con `realizadoPor` y `realizadoAt`). La respuesta es el `HorarioResponse` completo.
- Desde ese momento, tanto el profesor como la administración reciben `409` al crear, editar o borrar franjas; la lectura sigue disponible. La reapertura con motivo se prevé en el contrato de horarios.
- Un horario con solape no cambia de estado ni escribe historial: la operación es atómica.

Ejemplo de conflicto de alumno:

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
      "tipo": "ALUMNO",
      "alumnoId": 15,
      "alumno": "Marta Ruiz",
      "asignaturaId": 12,
      "asignaturaNombre": "Coro",
      "diaSemana": "LUNES",
      "horaInicio": "16:00",
      "horaFin": "17:00",
      "horarioId": 22,
      "franjaId": 80,
      "detalle": "El alumno ya tiene clase de «Coro» en ese horario"
    }
  ]
}
```

## 7.1 Sustituciones

> [!info] Alcance del contrato
> El alta, la edición, la anulación, los filtros, `GET /mis-sustituciones` y la reasignación de sesiones `PROGRAMADA` sin lista forman parte del contrato. Las sesiones y los horarios completos se tratan en sus secciones; el contrato de sustituciones solo los consulta y actualiza para aplicar la sustitución.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/sustituciones` | Admin | Lista con `asignaturaId`, `cursoEscolarId`, `profesorTitularId`, `profesorSustitutoId`, `estado`, `desde` y `hasta`. |
| GET | `/sustituciones/{id}` | Admin | Detalle con periodo, motivo, estado y sesiones afectadas. |
| POST | `/sustituciones` | Admin | Crea una sustitución `ACTIVA` y reasigna las sesiones `PROGRAMADA` sin lista del periodo. Devuelve `201`. |
| PUT | `/sustituciones/{id}` | Admin | Edita `desde`, `hasta` o `motivo` mientras esté `ACTIVA`; exige `version`. |
| POST | `/sustituciones/{id}/anular` | Admin | Anula con `motivo` de 10–500 caracteres y `version`; revierte las sesiones `PROGRAMADA` futuras. |
| GET | `/mis-sustituciones` | Profesor | Sustituciones donde el usuario autenticado es titular o sustituto. |

Reglas del contrato:

- Solo la administración crea, edita y anula; el profesor recibe `403` en las rutas de escritura y el administrador `403` en `/mis-sustituciones`.
- El alta recibe `asignaturaId`, `cursoEscolarId`, `profesorTitularId`, `profesorSustitutoId`, `desde`, `hasta` y `motivo`. La edición solo admite `desde`, `hasta`, `motivo` y `version`: la asignatura, el curso, el titular y el sustituto no cambian.
- Las fechas son inclusivas, `desde <= hasta` y ambas deben caer dentro del curso escolar. Un curso `CERRADO` no admite altas ni ediciones; la anulación sí se permite para corregir una sustitución vigente.
- La asignatura debe estar activa y el titular debe impartirla. El titular y el sustituto deben tener una pertenencia **activa** `PROFESOR` y cuenta activa en la mancomunidad del token; el sustituto no puede ser el titular. Un usuario de otra mancomunidad responde `404`; un rol distinto, una pertenencia inactiva o una cuenta desactivada responden `422`.
- No puede haber dos sustituciones `ACTIVA` solapadas para la misma asignatura y curso, ni dos sustituciones `ACTIVA` solapadas del mismo sustituto. El sustituto tampoco puede tener una franja de un horario `FINALIZADO` que se pise con las franjas del titular para esa asignatura. Estos solapes responden `422` con `conflictos` ([[ADR-025 - Sustituciones y cambio de titular]]). Cada conflicto informa de `tipo` (`SUSTITUCION_ASIGNATURA_SOLAPADA`, `SUSTITUCION_SUSTITUTO_SOLAPADA`, `HORARIO_SUSTITUTO_SOLAPADO` o `SESION_SUSTITUTO_SOLAPADA`) y `detalle`; según el tipo añade `sustitucionId`, `diaSemana`, `horaInicio`, `horaFin`, `horarioId`, `asignaturaId`, `fecha` o `profesorId`.
- La respuesta incluye `asignatura`, `cursoEscolar`, `profesorTitular`, `profesorSustituto`, `desde`, `hasta`, `motivo`, `estado`, `anuladaAt`, `anuladaPor`, `motivoAnulacion`, `sesionesReasignadas`, `sesiones` y `version`. El detalle incluye la lista de `sesiones`; los listados la devuelven vacía y solo informan del contador.
- La sustitución no cambia el horario del titular ni crea franjas; solo reasigna las sesiones del periodo. Al crear o ampliar el periodo, las sesiones `PROGRAMADA` sin lista del titular pasan al sustituto y guardan `sustitucionId`; las `ABIERTA` y `CERRADA` no se tocan.
- Al anular o acortar el periodo, las sesiones `PROGRAMADA` desde la fecha de la operación que siguen sin lista vuelven al titular y limpian `sustitucionId`; las ya abiertas o cerradas se conservan.
- La anulación exige `motivo` de 10–500 caracteres, guarda `anuladaAt`, `anuladaPor` y `motivoAnulacion`, no borra la fila y no se puede repetir: una sustitución ya anulada responde `409`.
- `GET /sustituciones` filtra por solape de periodo: `desde` y `hasta` acotan las sustituciones cuyo intervalo intersecta el rango pedido. Se ordena por `desde` descendente.
- `GET /mis-sustituciones` usa la identidad del token, devuelve las sustituciones `ACTIVA` y `ANULADA` donde el usuario es titular o sustituto y se ordena por `desde` descendente.
- Un conflicto de versión responde `409` con título `Conflicto de versión`; una sustitución, asignatura o curso de otra mancomunidad responde `404`.

## 8. Solicitudes de horario

> [!info] Alcance del contrato
> La creación por el profesor titular, el listado propio y administrativo, la aprobación o rechazo con aplicación atómica, la cancelación y el resumen de avisos del panel forman parte del contrato. La reapertura y la cancelación automática de solicitudes pendientes se detallan en el contrato de horarios.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/solicitudes-horario` | Admin | Lista con `estado`, `profesorId`, `desde` y `hasta`. |
| GET | `/solicitudes-horario/mias` | Profesor | Solicitudes propias con `estado`, `desde` y `hasta`. |
| GET | `/solicitudes-horario/mias/resumen` | Profesor | Contador de pendientes y resueltas recientes para el panel (SOL-07). |
| POST | `/solicitudes-horario` | Profesor | Crea una solicitud sobre un horario `FINALIZADO`. |
| POST | `/solicitudes-horario/{id}/resolver` | Admin | Aprueba o rechaza con respuesta. |
| POST | `/solicitudes-horario/{id}/cancelar` | Profesor | Cancela una solicitud propia mientras está `PENDIENTE`. |

### Alta de la solicitud

Cuerpo de `POST /solicitudes-horario`:

```json
{
  "tipo": "MODIFICAR",
  "cursoEscolarId": 4,
  "franjaId": 80,
  "asignaturaId": 12,
  "diaSemana": "MARTES",
  "horaInicio": "17:00",
  "horaFin": "18:00",
  "aula": "Aula 2",
  "motivo": "Cambio de aula por obras en el aula 3"
}
```

| Campo | Obligatorio | Reglas |
| --- | --- | --- |
| `tipo` | Sí | `CREAR`, `MODIFICAR` o `ELIMINAR`. |
| `cursoEscolarId` | No | Solo en `CREAR`; si se omite, se usa el curso `ACTIVO`. En `MODIFICAR` y `ELIMINAR` se ignora: el horario se deduce de la franja. |
| `franjaId` | Según el tipo | Obligatorio en `MODIFICAR` y `ELIMINAR`; debe pertenecer al horario del profesor autenticado. Prohibido en `CREAR`. |
| `asignaturaId` | Sí | En `CREAR`, asignatura activa y asignada al profesor. En `MODIFICAR` y `ELIMINAR`, debe coincidir con la asignatura de la franja. |
| `centroId` | Según el tipo | Obligatorio en `CREAR`: debe ser uno de los centros de la asignatura (`centroIds`). En `MODIFICAR` y `ELIMINAR` se deduce de la franja y no se envía. |
| `diaSemana`, `horaInicio`, `horaFin` | Según el tipo | Obligatorios en `CREAR` y `MODIFICAR`; no se envían en `ELIMINAR`. `horaFin` posterior a `horaInicio` y sin superar la duración máxima de la mancomunidad. |
| `aula` | No | Texto de hasta 100 caracteres. En `MODIFICAR`, si se omite se conserva el aula actual; en `CREAR`, queda vacía. |
| `motivo` | Sí | Entre 10 y 500 caracteres. |

Reglas del contrato:

- La identidad del profesor sale del token: no se envía `profesorId`. El administrador no crea solicitudes; si necesita cambiar un horario finalizado, lo reabre con motivo ([[ADR-016 - Horario editable por profesor y administrador]]).
- Solo se crean solicitudes sobre un horario `FINALIZADO` del profesor autenticado. Un horario `BORRADOR` responde `409` con título `Horario en borrador`; un curso `CERRADO`, `409` con título `Curso cerrado` ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- Una franja, un horario, una asignatura o un curso de otra mancomunidad responde `404`. Una franja de otro profesor responde `404`.
- Solo puede existir una solicitud `PENDIENTE` por franja. Para `CREAR`, solo puede existir una solicitud pendiente con el mismo horario, día y hora de inicio. Un duplicado responde `409` con título `Solicitud pendiente`.
- La creación valida los solapamientos de profesor, grupo y alumno con los datos propuestos. En `MODIFICAR` se excluye la propia franja. Si hay conflicto, responde `422` con `detail` «La franja se solapa con otra existente» y el array `conflictos` con el mismo formato de la sección de finalización y solapamientos.
- La respuesta es `201` con `Location: /api/v1/solicitudes-horario/{id}` y el objeto de la solicitud.

### Resolución

Cuerpo de `POST /solicitudes-horario/{id}/resolver`:

```json
{
  "decision": "APROBAR",
  "respuestaAdmin": "Aprobado; el aula 2 queda libre"
}
```

- `decision` admite `APROBAR` o `RECHAZAR`; `respuestaAdmin` es opcional y de hasta 500 caracteres.
- Solo se resuelve una solicitud `PENDIENTE`. En otro estado responde `409` con título `Solicitud resuelta`.
- `RECHAZAR` cambia la solicitud a `RECHAZADA`, guarda la respuesta, el administrador y la fecha, y **no toca el horario**.
- `APROBAR` revalida el curso, el estado del horario, la asignatura y los solapamientos y, si todo es correcto, aplica el cambio y marca la solicitud como `APROBADA` en la misma transacción:
  - `CREAR` añade una franja al horario con el administrador como autor.
  - `MODIFICAR` actualiza día, horas y aula de la franja; la asignatura no cambia.
  - `ELIMINAR` borra la franja.
- Si la revalidación falla, la solicitud **sigue `PENDIENTE`** y la respuesta es `422` con el motivo o con `conflictos`; el administrador puede corregir el horario, rechazar la solicitud o pedir al profesor que la cancele. No se aplica ningún cambio parcial.
- Un horario que ya no está `FINALIZADO` (por ejemplo, tras una reapertura) responde `409` con título `Horario en borrador`. Una franja que ya no existe responde `422` con el aviso de que la solicitud no se puede aplicar.
- La respuesta es el objeto de la solicitud con `estado`, `respuestaAdmin`, `resueltaPor` y `resueltaAt`.

### Cancelación

`POST /solicitudes-horario/{id}/cancelar` no lleva cuerpo.

- Solo el profesor titular puede cancelar su solicitud y solo mientras está `PENDIENTE`; otra solicitud o un estado ya resuelto responde `404` o `409` con título `Solicitud resuelta`.
- La solicitud pasa a `CANCELADA`, guarda `respuestaAdmin` «Cancelada por el profesor», `resueltaPor` con el profesor y `resueltaAt`.
- La cancelación no toca el horario.

### Respuesta de la solicitud

```json
{
  "id": 9,
  "tipo": "MODIFICAR",
  "estado": "PENDIENTE",
  "profesor": { "id": 3, "nombre": "Ana", "apellidos": "Ruiz" },
  "horarioId": 21,
  "cursoEscolar": { "id": 4, "codigo": "2026-2027", "estado": "ACTIVO" },
  "franjaId": 80,
  "franjaActual": {
    "id": 80,
    "centro": {
      "id": 12,
      "nombre": "Centro Alcalá",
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
        "nombre": "Centro Alcalá",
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

- `franjaActual` es nulo en `CREAR` y cuando la franja ya no existe; en `ELIMINAR` permite ver qué se va a borrar.
- `diaSemanaPropuesto`, las horas y el aula propuestos son nulos en `ELIMINAR`.
- Los listados se ordenan por fecha de creación descendente. `desde` y `hasta` filtran por fecha de creación inclusiva.
- Un administrador ve todas las solicitudes de su mancomunidad; un profesor solo las suyas. Una solicitud de otra mancomunidad responde `404`.

### Aviso del panel del profesor

`GET /solicitudes-horario/mias/resumen` responde:

```json
{
  "pendientes": 2,
  "resueltasRecientes": 1,
  "diasVentana": 7
}
```

- `resueltasRecientes` cuenta las solicitudes `APROBADA`, `RECHAZADA` o `CANCELADA` resueltas en los últimos siete días.
- No hay correo ni push en la v1: el panel del profesor muestra un contador con enlace a sus solicitudes y el profesor consulta el detalle en `/solicitudes-horario/mias` (SOL-07).

## 9. Observaciones

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/observaciones` | Ambos | Filtros `alumnoId`, `asignaturaId`, `cursoEscolarId`, `tipo`, `desde`, `hasta`. |
| POST | `/observaciones` | Profesor | Crea sobre un alumno propio; `cursoEscolarId` es opcional y se infiere de `fecha`. |
| PUT | `/observaciones/{id}` | Profesor | Edita la propia. |
| DELETE | `/observaciones/{id}` | Profesor | Elimina la propia. |

Reglas del contrato:

- La `fecha` debe caer dentro del curso; si `cursoEscolarId` no llega y no hay un curso único que la contenga, responde `422` ([[ADR-018 - Curso escolar en las observaciones]]).
- La respuesta incluye `cursoEscolarId` y el listado se puede filtrar por él.
- Los cursos `CERRADO` se consultan, pero no admiten observaciones nuevas salvo importación histórica.

## 10. Sesiones y asistencia

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/sesiones` | Profesor/Admin | Sesiones propias del profesor con filtros `asignaturaId`, `cursoEscolarId`, `fecha`, `estado` y `centroId`. El admin puede filtrar además por `profesorId`. |
| POST | `/sesiones` | Profesor | Abre una sesión puntual y carga alumnos; exige `centroId`, `cursoEscolarId` es opcional y por defecto se usa el activo. |
| GET | `/sesiones/{id}` | Profesor/Admin | Detalle con asistencias y datos de cancelación si aplica. |
| PUT | `/sesiones/{id}` | Profesor | Edita hora, estado u observaciones; no admite una sesión `CANCELADA`. |
| POST | `/sesiones/{id}/cancelar` | Profesor/Admin | Cancela una sesión `PROGRAMADA` con `motivo`; `409` si ya está `ABIERTA`, `CERRADA` o `CANCELADA`. |
| POST | `/sesiones/{id}/asistencias` | Profesor | Guarda la lista completa; registra el historial; `409` si la sesión está `CANCELADA`. |
| PATCH | `/sesiones/{id}/asistencias/{asistenciaId}` | Profesor | Corrige una asistencia en cualquier momento; registra el historial; `409` si la sesión está `CANCELADA`. |
| GET | `/asistencias` | Ambos | Filtros `alumnoId`, `asignaturaId`, `cursoEscolarId`, `desde`, `hasta`. |
| GET | `/asistencias/resumen` | Ambos | Contadores por alumno, asignatura y curso; `historico=true` incluye los del [[Resumen de asistencia]] ya purgado. |
| GET | `/asistencias/{id}/historial` | Admin | Historial de cambios de una asistencia. |
| GET | `/asistencias/historial` | Admin | Historial filtrado por `alumnoId`, `sesionId`, `profesorId`, `desde`, `hasta`. |

Reglas del contrato:

- `POST /sesiones` acepta `centroId`, obligatorio en las sesiones puntuales y heredado de la franja en las generadas. Debe ser uno de los centros de la asignatura; en otro caso responde `422`. Toda respuesta de sesión incluye `centro: { id, nombre, municipio: { id, nombre, color } }`.
- `GET /sesiones` admite filtro por `centroId`, además de los filtros por asignatura, curso, fecha y estado.
- `POST /sesiones/{id}/cancelar` exige `motivo` de 10–500 caracteres; guarda `canceladaPor` y `canceladaAt`. El profesor solo cancela sus propias sesiones; el administrador puede cancelar cualquier sesión `PROGRAMADA` de su mancomunidad y la acción queda auditada.
- Una sesión `CANCELADA` no admite guardar ni corregir asistencias: responde `409`. Tampoco aparece en la bandeja de pendientes ni cuenta en los contadores.
- Si se intenta cancelar una sesión `ABIERTA` o `CERRADA`, responde `409`; la incidencia se resuelve cerrando la sesión y anotándola en `observaciones` ([[ADR-017 - Cancelación de sesiones y días no lectivos]]).
- Las sesiones generadas se filtran por `cursoEscolarId` y por `estado`; los listados del profesor nunca incluyen sesiones de otro profesor.
- Si la sesión cae dentro de una sustitución `ACTIVA`, su `profesorId` es el del sustituto y devuelve `sustitucionId`; el titular puede consultarla, pero no abrirla ni pasar lista ([[ADR-025 - Sustituciones y cambio de titular]]).
- Al abrir una sesión solo se cargan alumnos con matrícula `ACTIVA` en esa fecha. Los alumnos con baja anterior no aparecen en la lista; las sesiones ya abiertas conservan sus filas ([[ADR-026 - Baja de alumno a mitad de curso]]).
- En un curso `CERRADO` no se crean ni abren sesiones nuevas; la corrección de asistencias de sesiones existentes sigue permitida ([[ADR-024 - Cierre y reapertura de curso escolar]]).
- `GET /asistencias/resumen` calcula los contadores en vivo desde `asistencia`. Con `historico=true` añade los agregados anonimizados de [[Resumen de asistencia]] y devuelve `historico: true` cuando el alumno solicitado ya fue purgado ([[ADR-019 - Resumen de asistencia y purga anonimizada]]).
- El resumen no guarda `alumnoId`; el servicio calcula el `alumnoHash` del alumno solicitado para localizarlo.

Ejemplo de guardado masivo:

```json
{
  "asistencias": [
    { "alumnoId": 1, "estado": "PRESENTE" },
    { "alumnoId": 2, "estado": "AUSENTE", "motivo": "Enfermedad" },
    { "alumnoId": 3, "estado": "RETRASO", "minutosRetraso": 10 },
    { "alumnoId": 4, "estado": "AUSENCIA_JUSTIFICADA", "motivo": "Cita médica" }
  ]
}
```

Ejemplo de entrada del historial:

```json
{
  "id": 91,
  "asistenciaId": 12,
  "estadoAnterior": "AUSENTE",
  "estadoNuevo": "AUSENCIA_JUSTIFICADA",
  "minutosRetrasoAnterior": null,
  "minutosRetrasoNuevo": null,
  "motivoAnterior": null,
  "motivoNuevo": "Justificante entregado",
  "cambiadoPor": { "id": 3, "nombre": "Ana" },
  "cambiadoAt": "2026-10-27T18:42:00Z",
  "origen": "CORRECCION"
}
```

> [!warning] Visibilidad
> El historial solo se expone a `ADMINISTRADOR`. Un `PROFESOR` recibe `403` aunque sea el autor del cambio. La administración no dispone de endpoints de escritura sobre asistencias, salvo la cancelación de una sesión `PROGRAMADA`, que queda auditada.
>
> La purga por retención (matrícula + 2 años) no se expone en la API: la ejecuta un proceso programado por mancomunidad y conserva los contadores anonimizados de [[Resumen de asistencia]].

## 10.1 Ausencias del profesor

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/ausencias` | Profesor/Admin | El profesor ve las suyas; la administración todas, con filtros `profesorId`, `cursoEscolarId`, `tipo`, `estado`, `desde`, `hasta`. |
| GET | `/ausencias/{id}` | Profesor/Admin | Detalle con traza de solicitud y resolución; `404` si es de otro profesor o de otra mancomunidad. |
| POST | `/ausencias` | Profesor/Admin | El profesor crea una ausencia propia; la administración, una de cualquier profesor. Nace `PENDIENTE`. |
| POST | `/ausencias/{id}/aprobar` | Admin | Aprueba con `respuestaAdmin` opcional; devuelve `sesionesAfectadas`. |
| POST | `/ausencias/{id}/rechazar` | Admin | Rechaza con `respuestaAdmin` de 10–500 caracteres. |
| POST | `/ausencias/{id}/cancelar` | Profesor/Admin | El profesor cancela su propia ausencia `PENDIENTE`; la administración cancela una `PENDIENTE` o `APROBADA` futura con `motivo`. |

Reglas del contrato:

- `tipo` pertenece a `ASUNTOS_PROPIOS`, `PERMISO_OFICIAL`, `FORMACION`, `HUELGA` u `OTRO`; `fechaInicio` y `fechaFin` deben estar dentro del curso, `fechaInicio <= fechaFin` y el rango no supera 366 días.
- No puede haber dos ausencias `PENDIENTE` o `APROBADA` solapadas para el mismo profesor: responde `409`.
- El profesor solo opera sobre sus propias ausencias y solo puede cancelar las `PENDIENTE`. La administración resuelve y cancela las de cualquier profesor de su mancomunidad.
- Aprobar una ausencia **no** cancela ni reasigna sesiones: devuelve `sesionesAfectadas` y la administración decide después entre una [[Sustitución]] o la cancelación de las sesiones `PROGRAMADA` ([[ADR-037 - Ausencias del profesor y huelgas]]).
- Una huelga total se registra como día no lectivo de tipo `HUELGA`; una parcial, como ausencia de tipo `HUELGA` creada por la administración.
- En un curso `CERRADO` no se crean ausencias nuevas; las existentes se consultan.
- `respuestaAdmin` y `motivoCancelacion` se guardan con autor y fecha; no se admiten diagnósticos ni datos de salud en `motivo`.

## 11. Preparaciones

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| GET | `/preparaciones` | Ambos | Filtros `asignaturaId`, `estado`, `desde`, `hasta`. |
| POST | `/preparaciones` | Profesor | Crea la cabecera, con bloques opcionales. |
| GET | `/preparaciones/{id}` | Ambos | Detalle con la cabecera y los bloques ordenados. |
| PUT | `/preparaciones/{id}` | Profesor | Guardado completo de cabecera y bloques en una transacción. |
| DELETE | `/preparaciones/{id}` | Profesor | Solo en `BORRADOR`; elimina también sus bloques. |
| POST | `/preparaciones/{id}/bloques` | Profesor | Crea y autoguarda un bloque. |
| PUT | `/preparaciones/{id}/bloques/{bloqueId}` | Profesor | Autoguarda un bloque. |
| DELETE | `/preparaciones/{id}/bloques/{bloqueId}` | Profesor | Elimina un bloque y compacta el orden. |
| PUT | `/preparaciones/{id}/bloques/orden` | Profesor | Reordena la lista completa de bloques. |

Reglas del contrato:

- La preparación es la cabecera y ya no tiene `contenido`. El contenido vive en bloques ordenados de `1` a `N`, sin huecos ni duplicados; una preparación admite como máximo **100 bloques** ([[ADR-041 - Bloques de preparación y guardado incremental]]).
- Cada bloque tiene `titulo` y `contenido` obligatorios, y `fechaInicio` y `fechaFin` opcionales. Si ambas fechas vienen, `fechaFin >= fechaInicio` y deben caer dentro del curso de la preparación.
- `POST` y `PUT` de un bloque son el **autoguardado**: actualizan solo ese bloque y su `version`. Editar un bloque no reenvía la preparación completa.
- `PUT /preparaciones/{id}` es el **guardado completo**: escribe cabecera y bloques en una transacción, con la `version` de la preparación, y devuelve el recurso completo. Es la red de seguridad antes de salir o recargar.
- Añadir, borrar o reordenar bloques incrementa la `version` de la preparación. Reordenar exige la lista completa de `bloqueIds` y la `version` de la preparación.
- Un desajuste de `version` de la preparación o de un bloque responde `409`; el autoguardado devuelve las versiones actuales para que la interfaz resuelva el conflicto sin sobrescribir.
- `contenido` es HTML enriquecido saneado. Se admiten párrafos, negrita, cursiva, encabezados, listas, enlaces, citas, código y tablas; no imágenes, iframes, scripts ni estilos libres.
- El servidor sanea con lista blanca antes de guardar y vuelve a sanear al devolver el recurso. Una etiqueta no permitida se elimina; si el resultado queda vacío, responde `422`.
- El límite es de **256 KB de HTML por bloque**; superarlo responde `422`.
- `objetivos`, `recursos` y `observaciones` son texto plano.
- Una preparación `IMPARTIDA` se consulta, pero no admite cambios en sus bloques.

## 12. Catálogo de errores

| Código | Uso |
| --- | --- |
| 400 | Validación o petición mal formada. |
| 401 | Sin token, token inválido, credenciales incorrectas, refresh revocado o reutilizado. |
| 403 | Autenticado sin permiso. |
| 404 | Recurso inexistente o no visible. |
| 409 | Duplicado, solapamiento, estado incompatible, `version` desactualizada, clave de idempotencia reutilizada u operación en curso. |
| 422 | Regla de negocio incumplida. |
| 429 | Demasiadas peticiones, login bloqueado por intentos fallidos o cubo de rate limiting agotado; incluye `Retry-After`. |
| 500 | Error no controlado. |

## 13. Ejemplos

Los pares de petición y respuesta por módulo, el aislamiento entre mancomunidades y el conflicto de `version` están en [[Ejemplos de API]]. Los ejemplos de autenticación, configuración, asistencia y reapertura viven en las secciones anteriores de esta nota.

## Relacionado

[[Arquitectura general]] · [[Multi-tenencia]] · [[Seguridad y autenticación]] · [[Requisitos funcionales]] · [[Convenciones]] · [[Modelo de datos]] · [[Ejemplos de API]] · [[Día no lectivo]] · [[Ausencia del profesor]] · [[Asignatura]] · [[Opción de calificación]] · [[Evaluación]] · [[Calificación]] · [[Resumen de asistencia]] · [[Sustitución]] · [[ADR-003 - JWT con refresh token]] · [[ADR-009 - Multi-tenant con mancomunidad e identidad global]] · [[ADR-011 - Recuperación de contraseña y correo transaccional]] · [[ADR-012 - Soporte de cuentas del superadministrador]] · [[ADR-014 - Bloqueo temporal de cuentas por intentos fallidos]] · [[ADR-015 - Tipos de enseñanza y módulo de instrumentos opcional]] · [[ADR-017 - Cancelación de sesiones y días no lectivos]] · [[ADR-018 - Curso escolar en las observaciones]] · [[ADR-019 - Resumen de asistencia y purga anonimizada]] · [[ADR-020 - Borrado de franjas y conservación de sesiones]] · [[ADR-021 - Validación de conflictos de alumno]] · [[ADR-022 - Conflictos de profesor entre mancomunidades]] · [[ADR-023 - Copia de horario al curso siguiente]] · [[ADR-024 - Cierre y reapertura de curso escolar]] · [[ADR-025 - Sustituciones y cambio de titular]] · [[ADR-026 - Baja de alumno a mitad de curso]] · [[ADR-027 - MFA y riesgo aceptado del superadministrador]] · [[ADR-028 - Verificación y cambio de email]] · [[ADR-029 - Claves JWT, rotación y secretos]] · [[ADR-030 - Detección de reutilización de refresh tokens]] · [[ADR-031 - Límite de sesiones concurrentes y cierre global]] · [[ADR-032 - Rate limiting de extremos sensibles]] · [[ADR-033 - Idempotencia de peticiones sensibles]] · [[ADR-034 - Bootstrap del primer superadministrador]] · [[ADR-036 - Calendario con rangos, tipos y origen manual]] · [[ADR-037 - Ausencias del profesor y huelgas]] · [[ADR-038 - Contenido enriquecido en preparaciones de clase]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]
