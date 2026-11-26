---
tipo: documento
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - planificacion
  - roadmap
---

# Roadmap

## 1. Principios

- Cada fase es una **porción vertical**: backend, frontend, base de datos y documentación.
- Al terminar una fase, la aplicación debe compilar, pasar los tests y ser utilizable.
- No se empieza una fase sin tener claros sus requisitos y su modelo de datos.
- Las fases pueden ajustarse, pero los cambios se registran en el [[Diario de cambios]] y, si afectan a una decisión, en un ADR.
- Cada fase tendrá su propia nota cuando empiece, usando [[Plantilla - Fase]].
- Las fases con varios entregables demostrables se dividen en sub-fases `N.M`, con criterio de aceptación propio; cada sub-fase puede dividirse en sub-sub-fases `N.M.K`. En el roadmap actual **todas** las sub-fases están desglosadas y los tres niveles comparten una única tabla ([[ADR-043 - Tres niveles de planificación]]). La regla de numeración está en [[Convenciones]].

## 2. Vista general

| Fase | Nombre                                 | Objetivo                                                                                       | Sub-fases | Estado          |
| ---- | -------------------------------------- | ---------------------------------------------------------------------------------------------- | --------- | --------------- |
| 0    | Definición y documentación             | Cerrar alcance, roles, dominio, arquitectura y sistema documental.                             | —         | ✅ Cerrada (2026-11-10) |
| 1    | Entorno y esqueleto                    | Repositorio, Spring Boot, Angular, MySQL, Flyway, health check y pipeline de CI.               | 5         | ⬜ Pendiente     |
| 2    | Autenticación y seguridad base         | Login JWT, refresh, guards, layout y errores.                                                  | 6         | ⬜ Pendiente     |
| 3    | Usuarios, municipios y centros         | CRUD administrativo de usuarios, municipios y centros.                                         | 6         | ⬜ Pendiente     |
| 4    | Asignaturas y profesorado              | CRUD de asignaturas y asignación de profesores.                                                | 3         | ⬜ Pendiente     |
| 5    | Alumnos, matrículas y calificaciones   | Ficha de alumno, catálogo de instrumentos, matrículas, evaluaciones y cuaderno de notas.       | 4         | ⬜ Pendiente     |
| 6    | Horarios y solicitudes                 | Rejilla semanal, validación de conflictos, copia al curso siguiente y flujo de solicitudes.    | 6         | ⬜ Pendiente     |
| 7    | Panel del profesor                     | Dashboard, mis asignaturas, mis alumnos y mi horario.                                          | 3         | ⬜ Pendiente     |
| 8    | Observaciones, asistencia y calendario | Seguimiento del alumno, lista masiva por sesión y días no lectivos.                            | 5         | ⬜ Pendiente     |
| 9    | Preparación de clases                  | Planificación docente con estados y consulta admin.                                            | 3         | ⬜ Pendiente     |
| 10   | Calidad, pruebas y despliegue          | Seguridad, tests, accesibilidad, documentación y Docker.                                       | 3         | ⬜ Pendiente     |
| 11   | Panel de plataforma                    | Crear, suspender y reactivar mancomunidades; métricas básicas, auditoría y soporte de cuentas. | 4         | ⬜ Pendiente     |
| 12   | Control horario                        | Fichaje de entrada y salida, panel de administración y correcciones auditadas.                 | 3         | ⬜ Pendiente     |
| 13   | PWA y modo sin conexión                | Instalación desde enlace, cacheado y cola local de fichajes.                                   | 3         | ⬜ Pendiente     |

> [!info] Cobertura del tercer nivel
> Las 54 sub-fases del roadmap tienen sub-sub-fases `N.M.K` con contenido y criterio de aceptación propios. El detalle está en §4.

```mermaid
flowchart LR
    F0[0. Definición] --> F1[1. Entorno]
    F1 --> F2[2. Autenticación]
    F2 --> F3[3. Usuarios, municipios y centros]
    F3 --> F4[4. Asignaturas]
    F4 --> F5[5. Alumnos]
    F5 --> F6[6. Horarios]
    F6 --> F7[7. Panel profesor]
    F7 --> F8[8. Observaciones y asistencia]
    F8 --> F9[9. Preparaciones]
    F9 --> F10[10. Calidad y despliegue]
    F10 --> F11[11. Panel de plataforma]
    F11 --> F12[12. Control horario]
    F12 --> F13[13. PWA y offline]
```

## 3. Hitos de uso

> [!info] Para qué sirve
> Indica en qué punto el producto deja de ser una demostración técnica y pasa a aportar valor real. No cambia el orden de construcción: cada fase sigue entregando una porción vertical desplegable y demostrable.

| Fase | Qué se podrá hacer | ¿Uso real previsto? |
| --- | --- | --- |
| 1 | Arrancar el entorno, ver la home y el health check. | No; solo verificación técnica. |
| 2 | Entrar con login, cambiar de mancomunidad y ver el layout por rol. | No; solo pruebas internas. |
| 3 | Dar de alta usuarios, municipios, centros y cursos escolares. | Permitirá empezar la carga de datos reales de administración. |
| 4 | Crear asignaturas y asignar profesorado. | El profesor verá «mis asignaturas». |
| 5 | Alumnos, instrumentos, matrículas, evaluaciones y calificaciones. | La administración completará el censo y el profesorado podrá calificar. |
| 6 | Horarios, conflicto de alumno, solicitudes y copia al curso siguiente. | Primer uso útil real previsto: sustituir la hoja de cálculo del horario. |
| 7 | Panel del profesor: dashboard, mi horario y mis alumnos. | El profesor trabajará con su información. |
| 8 | Observaciones, asistencia, calendario, ausencias y sustituciones. | Uso diario completo previsto: sustituir el papel y el registro manual. |
| 9 | Preparación de clases. | Complemento de planificación docente. |
| 10 | Seguridad, tests, Docker de producción, copias y purga. | Permitirá pasar a producción. |
| 11 | Panel de plataforma: alta y suspensión de mancomunidades. | Creación de nuevos tenants sin tocar la base de datos. |
| 12–13 | Control horario y PWA. | Fuera de la v1. |

**Lectura práctica**

- **Primer piloto con una mancomunidad:** a partir de la **Fase 6**, cargando antes los datos con las fases 3–5. Se podrán montar y validar horarios y registrar las primeras notas.
- **Uso diario real de profesorado y administración:** a partir de la **Fase 8**, con asistencia, calendario y ausencias.
- **Producción seria:** **Fase 10**, con tests, copias, Docker y revisión de seguridad.
- **Varias mancomunidades reales:** **Fase 11**, porque hasta entonces el alta de tenants se hará con seed u operación.
- Antes de la Fase 10 se podrá pilotar, pero con datos controlados y sin prometer disponibilidad ni copias de producción.

### 3.1. Cómo se comprueba cada hito

Cada hito es una **puerta de salida** de su fase: no se declara alcanzado por haber terminado el código, sino por haber pasado una comprobación repetible sobre el seed de dos mancomunidades de [[Plan de pruebas manuales y datos de demo]].

| Hito | Cómo se comprueba | Evidencia |
| --- | --- | --- |
| Datos de administración (Fase 3) | Con la interfaz, el administrador crea un municipio, un centro adscrito a él, un profesor y un curso; después entra como usuario de la mancomunidad A e intenta leer un recurso de B cambiando el ID. | Checklist manual firmada y test de integración de aislamiento. |
| Calificaciones (Fase 5) | Un alumno se matricula en una asignatura numérica y otra alfanumérica; el profesor registra una nota en cada una y la administración las ve en la ficha sin poder editarlas; otro profesor intenta calificar una asignatura que no imparte y recibe `403` o `404`; una nota duplicada responde `409`. | Checklist del cuaderno de notas y tests de escalas, opciones, evaluaciones y aislamiento. |
| Horarios (Fase 6) | Un profesor monta la semana por partes, cierra sesión y la retoma; finaliza sin solapamientos; el administrador monta y finaliza el horario de otro profesor; una solicitud aprobada actualiza el horario y la copia al curso siguiente crea un borrador sin sesiones. | Checklist del flujo completo, `./mvnw verify` y `npm test`. |
| Uso diario (Fase 8) | Se pasa lista de 20 alumnos cronometrando menos de 2 minutos; una corrección aparece en el historial solo para administración; un rango de vacaciones no genera sesiones y cancela las pendientes; una ausencia se aprueba y muestra `sesionesAfectadas`; una sustitución reasigna las sesiones del periodo. | Checklist cronometrada, tests de sesiones/asistencia y acta en la nota de fase. |
| Producción (Fase 10) | Se levanta el entorno desde cero con `docker compose up -d`; se restaura una copia en staging; se recorre la aplicación solo con teclado y en móvil; se revisan permisos, dependencias y migraciones Flyway. | Pipeline de CI, registro de restauración y checklist de accesibilidad y seguridad. |
| Varias mancomunidades (Fase 11) | El `SUPERADMIN` crea una mancomunidad nueva, su primer administrador entra y opera; se suspende esa mancomunidad y se comprueba que el login y el refresh fallan solo en ella. | Checklist del panel de plataforma y tests de aislamiento y suspensión. |

**Método común**

1. **Partir del seed determinista** de dos mancomunidades, con datos de A y B, incluido un profesor compartido.
2. **Derivar el checklist del criterio de aceptación** de la fase y de los casos de [[Plan de pruebas manuales y datos de demo]]; no se inventan casos nuevos sin añadirlos allí.
3. **Automatizar lo repetible:** unitarios y integración con Testcontainers, `./mvnw verify`, `npm test`, `npm run lint` y `npm run build`; las pruebas E2E con Playwright son opcionales y se valoran en la Fase 10.
4. **Probar siempre el aislamiento:** un usuario de A no lee ni escribe datos de B cambiando un ID, también en los hitos de administración y de plataforma.
5. **Repetir los hitos anteriores** después de cada fase para detectar regresiones; el checklist crece, no se reemplaza.
6. **Registrar el resultado** en la nota de la fase y en el [[Diario de cambios]]: qué se probó, con qué datos, qué falló y qué quedó pendiente.

El arranque local, los puertos, las cuentas de demo y el acceso a MySQL, Mailpit, Swagger y los logs se documentarán en [[Arquitectura general]] §7.3 cuando se implementen. En staging y producción no se accederá directamente a la base de datos: los diagnósticos se canalizarán por operación y observabilidad.

> [!warning] Regla de corte
> Un hito no se da por alcanzado si falla el checklist, el pipeline no está en verde o no se ha probado el aislamiento entre mancomunidades. Un piloto con datos reales exige además la Fase 10 completada.

## 4. Detalle de fases

### Fase 0 — Definición y documentación ✅

- Visión, alcance y fuera de alcance.
- Roles, requisitos funcionales y no funcionales.
- Modelo de dominio y notas de entidad.
- Stack, arquitectura, seguridad y ADRs.
- Roadmap, convenciones y sistema documental.
- Ajuste del 2026-11-26: la asignatura se crea en la mancomunidad y se asocia a varios centros; el centro de la clase vive en la franja y la sesión ([[ADR-042 - Asignatura en varios centros y centro por franja]]).

**Entregable:** [[Fase 0 - Definición y documentación]].

### Fase 1 — Entorno y esqueleto

> [!info] Pendiente
> Se avanzará sub-fase a sub-fase; el detalle está en este roadmap. La nota de la fase se creará cuando empiece, según [[Convenciones]]. Todas las sub-fases tienen ya sub-sub-fases `1.M.K` en la misma tabla ([[ADR-043 - Tres niveles de planificación]]).

- Crear `backend/` con Spring Initializr (Maven, Java 21, Web, JPA, Security, Validation, Flyway, MySQL, Actuator).
- Crear `frontend/` con Angular 22 (SCSS, routing, standalone).
- `compose.yaml` con MySQL 8.4 y volumen persistente.
- Configurar perfiles `dev` y `test`; `.env.example`.
- Flyway con la migración inicial: `mancomunidad`, `usuario`, `usuario_mancomunidad`, `refresh_token`, `verificacion_email`, `evento_seguridad`, `limite_peticion`, `idempotencia`, `curso_escolar` y el resto del esquema base, con `version` en las tablas editables.
- Sembrar una mancomunidad de desarrollo de tipo `MUSICA`, su curso `2026-2027` activo y un administrador de prueba.
- `TenantContext` y filtro base de aislamiento, aunque el login completo llegue en la Fase 2.
- Endpoint `/actuator/health` y pantalla inicial de Angular.
- Proxy de Angular hacia `/api`, que incluye la API bajo `/api/v1`.
- README con arranque en tres comandos.
- Sin importación de datos existentes en la v1; si un centro llega con datos, se carga con el script de operación filtrado por `mancomunidad_id`.
- Pipeline de GitHub Actions con build, tests, lint y validación de migraciones para `main` y publicación de imágenes por etiqueta.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 1.1 | Esqueleto de backend con Spring Initializr (Web, Actuator), perfiles `dev` y `test` y `/actuator/health`. | `./mvnw spring-boot:run` arranca y `/actuator/health` devuelve `UP` sin base de datos. |
| 1.1.1 | Proyecto Maven con Java 21, dependencias Web y Actuator, perfiles `dev` y `test` y `.gitignore`. | `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev` arranca y el log no muestra errores de beans ni de properties. |
| 1.1.2 | Test de arranque del contexto con perfil `test` y endpoint `/actuator/health`. | El test `contextLoads` pasa con `@ActiveProfiles("test")` sin Docker ni MySQL levantados. |
| 1.2 | `compose.yaml` con MySQL 8.4, Flyway, esquema base y seed de mancomunidad de tipo `MUSICA`, curso `2026-2027` y administrador. | `docker compose up -d` levanta MySQL y Flyway aplica las migraciones sin errores. |
| 1.2.1 | `compose.yaml` con MySQL 8.4, volumen persistente, perfiles y `.env.example`. | `docker compose ps` muestra MySQL `healthy` y el backend lee `SPRING_DATASOURCE_*` del entorno. |
| 1.2.2 | Migración inicial de `mancomunidad`, `usuario`, `usuario_mancomunidad`, `refresh_token`, `verificacion_email`, `evento_seguridad`, `limite_peticion`, `idempotencia` y `curso_escolar`, con `version` en las tablas editables. | `flyway_schema_history` queda con `V1` aplicada y todas las tablas editables tienen la columna `version`. |
| 1.2.3 | Seed de `demo-a`: mancomunidad de tipo `MUSICA`, curso `2026-2027` activo y administrador de prueba. | Tras el arranque existe esa mancomunidad con su curso activo y un administrador sembrado. |
| 1.3 | `TenantContext`, resolución de la mancomunidad activa, filtro base de aislamiento y seed de `demo-b` con un profesor compartido. | Con dos mancomunidades sembradas, una consulta sin tenant activo no devuelve datos. |
| 1.3.1 | `TenantContext` y resolución de la mancomunidad activa. | Una llamada a `/api/v1` sin mancomunidad activa no devuelve filas y deja constancia en el log. |
| 1.3.2 | Filtro base de aislamiento y seed de `demo-b` con un profesor compartido. | El seed crea un profesor con pertenencia en `demo-a` y `demo-b`; sin tenant activo la consulta devuelve cero filas. |
| 1.4 | Angular 22 con proxy a `/api` y `/actuator`, home que consume el health y README de arranque. | `npm start` sirve la home, muestra el estado del backend y el README arranca en tres comandos. |
| 1.4.1 | Proyecto Angular 22 con SCSS, routing y standalone, y proxy hacia `/api` y `/actuator`. | `npm start` sirve la aplicación y las rutas `/api/v1` y `/actuator` llegan al backend. |
| 1.4.2 | Home que consume el health y README con arranque en tres comandos. | Con el backend parado la home muestra `DOWN`; al levantarlo pasa a `UP` sin recargar a mano. |
| 1.5 | Pipeline de GitHub Actions: build y tests de backend y frontend, lint, validación de migraciones Flyway y publicación de imágenes Docker. | Un PR a `main` ejecuta el pipeline en verde y bloquea el merge si falla. |
| 1.5.1 | Jobs de build y tests de backend y validación de migraciones Flyway. | Un PR con un test de backend que falla bloquea el job; con la suite en verde, Flyway valida la migración sin errores. |
| 1.5.2 | Jobs de lint, tests y build de frontend y construcción de imágenes Docker sin publicar. | Un `console.log` nuevo hace fallar el job de lint y las imágenes se construyen sin aparecer en GHCR. |

> [!note] Tercer nivel
> Todas las sub-fases tienen sub-sub-fases `1.M.K` con contenido y criterio propios. Cerrarlas no cierra la sub-fase: manda el criterio de esta última.

**Criterio de aceptación:** `docker compose up -d`, `./mvnw spring-boot:run` y `npm start` funcionan; la home carga, el health devuelve `UP` y existe una mancomunidad sembrada.

### Fase 2 — Autenticación y seguridad base

> [!info] Pendiente
> Se avanzará sub-fase a sub-fase; el detalle está en este roadmap. La nota de la fase se creará cuando empiece, según [[Convenciones]].

- Entidades `Usuario`, `UsuarioMancomunidad`, `Mancomunidad` y `RefreshToken`.
- Login global, detección de pertenencias, token de selección, selección y cambio de mancomunidad.
- Refresh, logout, `/auth/me` y cambio de contraseña.
- Spring Security, filtro JWT, `TenantContext`, BCrypt, CORS y manejo de errores.
- Pantalla de login, pantalla de selección de mancomunidad, `AuthService` con signals, interceptor y guards.
- Layout con menú según rol, mancomunidad activa visible y ruta raíz redirigida.
- Cambio obligatorio de contraseña cuando sea temporal o haya sido reseteada.
- JWT RS256 con `kid` y JWKS, rotación de clave y `token_version` para revocar access tokens.
- Familias de refresh con detección de reutilización, máximo de 5 sesiones y `logout-all`.
- Rate limiting en recuperación, verificación, refresh, escrituras y soporte.
- Tests de login correcto/incorrecto, 0/1/varias pertenencias, token caducado, cambio obligatorio y acceso por rol.
- Tests de aislamiento: un usuario de A no obtiene datos de B cambiando un ID.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 2.1 | Login global, detección de pertenencias, `/auth/me` y cambio de contraseña. | Un usuario con una sola pertenencia entra directamente y `/auth/me` devuelve su rol y su mancomunidad. |
| 2.1.1 | Entidades `Usuario`, `UsuarioMancomunidad`, `Mancomunidad` y `RefreshToken`, con Spring Security y BCrypt. | La migración crea las cuatro tablas; guardar `password=abc` deja un hash `$2a$` y nunca el texto plano. |
| 2.1.2 | Login global, detección de pertenencias y `/auth/me`. | Con dos pertenencias `/auth/me` devuelve ambas; con una sola entra directamente sin pasar por el selector. |
| 2.1.3 | Cambio de contraseña y tests de login correcto/incorrecto y de 0/1/varias pertenencias. | Los casos pasan y un usuario sin pertenencias no obtiene acceso. |
| 2.2 | Refresh rotatorio, logout, filtro JWT, guards, interceptor y layout con menú por rol. | Recargar la página mantiene la sesión, el token caducado se renueva y cada rol solo ve sus rutas. |
| 2.2.1 | Refresh rotatorio, logout y filtro JWT en backend. | Caducado el access token, la siguiente petición obtiene uno nuevo sin relogin; tras `logout`, el refresh responde `401`. |
| 2.2.2 | `AuthService` con signals, interceptor y guards. | Recargar con sesión válida no pide login; al borrar el token, la ruta protegida redirige a `/login`. |
| 2.2.3 | Layout con menú por rol, mancomunidad activa visible y ruta raíz redirigida. | Profesor y administrador ven solo sus rutas y la raíz abre el panel correcto. |
| 2.3 | Pantalla de selección y cambio de mancomunidad con token de selección. | Un usuario con dos pertenencias elige sin repetir la contraseña y no obtiene datos de la otra cambiando un ID. |
| 2.3.1 | Token de selección y endpoint de cambio de mancomunidad. | El token de selección caduca y no sirve para llamar a la API. |
| 2.3.2 | Pantalla de selección y cambio sin repetir contraseña. | Tras elegir mancomunidad, el selector permite cambiar a la otra y `/auth/me` refleja la nueva sin pedir contraseña. |
| 2.3.3 | Test de aislamiento modificando el ID de mancomunidad. | Un usuario de A cambia en la URL el ID de un recurso de B y recibe `404`, sin datos ni pista de existencia. |
| 2.4 | Flag `debe_cambiar_password`, contraseña temporal con caducidad y puerta de cambio obligatorio en el login. | Quien entra con una contraseña temporal no puede operar hasta cambiarla y la temporal caduca en 24 horas. |
| 2.4.1 | Flag `debe_cambiar_password` y contraseña temporal con caducidad de 24 horas. | Tras el alta con contraseña temporal, `debe_cambiar_password` es `true` y `password_temporal_expira_at` queda 24 horas después. |
| 2.4.2 | Puerta de cambio obligatorio en el flujo de login. | Un usuario con el flag activo recibe `403` al intentar operar y solo puede continuar después de guardar la contraseña nueva. |
| 2.4.3 | Test del flujo completo: caducidad, cambio y operación posterior. | El test falla si se elimina la puerta de cambio o si el usuario sigue bloqueado tras guardar la contraseña. |
| 2.5 | Claves RS256 con `kid`, JWKS, rotación, `token_version`, familias de refresh, detección de reutilización, límite de sesiones y `logout-all`. | Un refresh reutilizado cierra la familia, el access token revocado deja de valer en menos de 60 segundos y la sexta sesión desaloja la más antigua. |
| 2.5.1 | Claves RS256 con `kid`, JWKS y rotación. | El JWKS expone solo la clave vigente; un token firmado con la clave retirada se rechaza con `401` en menos de 60 segundos. |
| 2.5.2 | `token_version`, familias de refresh y detección de reutilización. | Reutilizar un refresh ya usado cierra la familia y responde `401`; un access token con `token_version` antiguo se rechaza. |
| 2.5.3 | Límite de 5 sesiones concurrentes y `logout-all`. | La sexta sesión desaloja la más antigua y `logout-all` cierra todas. |
| 2.6 | Rate limiting de recuperación, verificación, refresh, escrituras y soporte, con `429` y `Retry-After`. | Superar el cubo de recuperación responde `429` sin revelar si el email existe y el login correcto sigue funcionando. |
| 2.6.1 | Cubos de recuperación, verificación y refresh con `429` y `Retry-After`. | El cuerpo del `429` es idéntico para `alice@demo-a` y para `nadie@demo-a`, y `Retry-After` es un entero ≥ 1. |
| 2.6.2 | Cubos de escrituras y soporte, y comprobación de login correcto tras el bloqueo. | Con el cubo de recuperación agotado un login correcto devuelve `200`; al superar el cubo de escrituras la respuesta es `429`. |

**Criterio de aceptación:** un profesor y un administrador entran, recargan la página sin volver a autenticarse, no pueden acceder a rutas del otro rol, un usuario con dos pertenencias elige mancomunidad sin escribir de nuevo la contraseña y quien tiene una contraseña temporal debe cambiarla antes de operar; además, un refresh reutilizado cierra la familia y la sexta sesión desaloja la más antigua.

### Fase 3 — Usuarios, municipios y centros

> [!info] Pendiente
> El detalle está en este roadmap. La nota de la fase se creará cuando empiece, según [[Convenciones]].

- CRUD de usuarios con búsqueda, filtros y activación de la pertenencia.
- Asignación de rol por mancomunidad y protección del último administrador.
- Reset de contraseña por administrador.
- Recuperación autoservicio desde el login con enlace de un solo uso y correo transaccional (Mailpit en desarrollo).
- Verificación de email al alta y cambio de dirección con doble confirmación; recuperación solo sobre email verificado.
- Bloqueo de login por intentos fallidos con umbral por cuenta e IP ([[ADR-014 - Bloqueo temporal de cuentas por intentos fallidos]]).
- `Idempotency-Key` en las altas y acciones sensibles que introduce la fase; las fases posteriores la reutilizan en sus propios `POST` críticos.
- CRUD de municipios con nombre y color `#RRGGBB` únicos por mancomunidad, asignación de color libre de la paleta y desactivación con centros activos ([[ADR-040 - Municipio y color único por municipio]]).
- CRUD de centros con municipio obligatorio de la misma mancomunidad y reglas de desactivación, con nombre único por mancomunidad.
- Gestión de cursos escolares: crear, activar y cerrar con preflight, con un único activo por mancomunidad.
- Reapertura excepcional de un curso cerrado con motivo, cerrando el curso activo en la misma transacción.
- Tabla reutilizable, paginación y diálogos de confirmación.
- Tests de email único global, último admin, dependencias, cierre/reapertura y aislamiento entre mancomunidades.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 3.1 | Usuarios y pertenencias: alta, edición, activación, rol por mancomunidad, último administrador y reset de contraseña. | El administrador crea un profesor, le cambia el rol y no puede dejar su mancomunidad sin administrador. |
| 3.1.1 | CRUD de usuarios con búsqueda, filtros y activación de la pertenencia. | El alta de un profesor con rol `PROFESOR` aparece al buscar por nombre y por rol, y su pertenencia se puede desactivar. |
| 3.1.2 | Rol por mancomunidad y protección del último administrador. | Quitar el rol al último administrador responde `422` y la pertenencia conserva `ADMIN`. |
| 3.1.3 | Reset de contraseña por administrador con cambio obligatorio. | El reset genera contraseña temporal y el usuario debe cambiarla al entrar. |
| 3.2 | Municipios y centros: CRUD de municipios con color único por mancomunidad, alta de centros con municipio obligatorio, reasignación y desactivación con dependencias. | Un municipio se crea con color libre y no admite un color repetido; un centro se crea en ese municipio, se reasigna a otro y se desactiva sin afectar a los de otra mancomunidad. |
| 3.2.1 | CRUD de municipios con nombre y color `#RRGGBB` únicos por mancomunidad. | Dos municipios con el mismo color en `demo-a` responden `409`; el tercero con `#336699` se guarda con ese valor. |
| 3.2.2 | CRUD de centros con municipio obligatorio de la misma mancomunidad y nombre único. | `POST /centros` con un `municipioId` de `demo-b` desde `demo-a` responde `422`; con el de `demo-a` devuelve `201`. |
| 3.2.3 | Desactivación con dependencias y tabla reutilizable con paginación y confirmación. | No se desactiva un municipio con centros activos y la tabla pagina y pide confirmación. |
| 3.3 | Cursos escolares: crear, activar, cerrar con preflight y reabrir con motivo, con un único activo por mancomunidad. | Al activar un curso el anterior queda cerrado, solo uno figura como `ACTIVO`, el cierre cancela las sesiones `PROGRAMADA` sin lista y la reapertura no las resucita. |
| 3.3.1 | Crear y activar curso, con un único activo por mancomunidad. | Tras activar `2026-2027`, el curso anterior pasa a `CERRADO` y la consulta de cursos activos devuelve una sola fila. |
| 3.3.2 | Cerrar con preflight y cancelar las sesiones `PROGRAMADA` sin lista. | El cierre cancela esas sesiones y responde `409` si queda trabajo pendiente. |
| 3.3.3 | Reapertura excepcional con motivo en la misma transacción. | Reabrir cierra el curso activo y no resucita las sesiones canceladas. |
| 3.4 | Recuperación de contraseña desde el login: solicitud uniforme, correo transaccional y enlace de un solo uso. | Un usuario que olvida su contraseña la restablece desde el email sin intervención del administrador y el enlace solo sirve una vez. |
| 3.4.1 | Solicitud uniforme desde el login y correo transaccional con Mailpit en desarrollo. | La respuesta no revela si el email existe y el mensaje llega a Mailpit. |
| 3.4.2 | Enlace de un solo uso con caducidad. | El enlace deja de servir tras usarse y un segundo intento responde `409`. |
| 3.5 | Verificación de email al alta y cambio de dirección con doble confirmación; el administrador no puede cambiar emails. | Una cuenta sin verificar no recibe enlaces de recuperación, y un cambio de email no se aplica hasta confirmar la dirección nueva. |
| 3.5.1 | Verificación de email al alta y doble confirmación al cambiar de dirección. | `email_verificado` pasa de `false` a `true` solo al confirmar; el primer clic al enlace funciona y el segundo responde `409`. |
| 3.5.2 | Restricciones de recuperación y de edición por parte del administrador. | Una cuenta sin verificar recibe `422` al pedir recuperación y el administrador recibe `403` al intentar cambiar un email. |
| 3.6 | Bloqueo de login por intentos fallidos: 5 fallos de cuenta o 20 de IP en 15 minutos, `429` genérico y limpieza con un login correcto o un reset. | Tras 5 fallos la cuenta no puede entrar durante 15 minutos, el mensaje no revela si el email existe y un login correcto o el reset del administrador limpian el bloqueo. |
| 3.6.1 | Umbrales de 5 fallos por cuenta y 20 por IP en 15 minutos, con `429` genérico. | Tras 5 fallos de la cuenta en 15 minutos el login responde `429` con texto genérico; el umbral de IP salta en el fallo 20. |
| 3.6.2 | Limpieza del bloqueo con un login correcto o un reset del administrador. | Un login correcto o el reset permite entrar de nuevo antes de que pasen los 15 minutos. |
| 3.6.3 | Tests de bloqueo con dos mancomunidades. | Un usuario bloqueado en `demo-a` entra con normalidad en `demo-b` y sus contadores de fallos son independientes. |

**Criterio de aceptación:** la administración puede dar de alta un municipio, un centro adscrito a él y un profesor en su mancomunidad, editarlos y desactivarlos sin tocar la base de datos, sin ver datos de otra mancomunidad; además, un usuario recupera su contraseña por correo solo si su email está verificado y el administrador puede resetearla.

### Fase 4 — Asignaturas y profesorado

> [!info] Pendiente
> El detalle está en este roadmap. La nota de la fase se creará cuando empiece, según [[Convenciones]].

- CRUD de asignaturas con uno o varios centros (`centroIds`), curso, grupo, tipo, uso de instrumento y escala de calificación (`NUMERICA` o `ALFANUMERICA`); el alta exige al menos un centro activo y la retirada se bloquea si hay franjas o matrículas activas de ese centro.
- Opciones alfanuméricas por asignatura, ordenadas y con marca de aprobado.
- Asignación y retirada de profesores.
- Tipo de asignatura de la lista cerrada, independiente del tipo de la mancomunidad.
- Regla `requiereInstrumento` solo para asignaturas de música.
- Filtros por centro asociado, profesor, tipo y estado.
- Vista de «mis asignaturas» para el profesor.
- Sustituciones por asignatura y periodo: alta administrativa, validación de disponibilidad y reasignación de sesiones `PROGRAMADA` sin lista.
- Tests de duplicados, tipos, regla de instrumento, escala y opciones, sustituciones solapadas y de desactivación con matrículas.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 4.1 | Asignaturas: CRUD con `centroIds`, curso, grupo, tipo, escala numérica y opciones alfanuméricas, regla de instrumento, filtros, estado y `GET /configuracion`. | Una asignatura numérica se crea con sus valores por defecto y una alfanumérica con sus opciones; no se admiten duplicados de nombre + curso + grupo en la mancomunidad ni `requiereInstrumento` fuera de música; la desactivación se bloquea con matrículas activas y no se puede retirar un centro con franjas o matrículas activas. |
| 4.1.1 | Alta y edición con `centroIds`, curso, grupo, tipo y regla de instrumento. | El alta exige un centro activo, `requiereInstrumento` solo vale en música y el duplicado responde `409`. |
| 4.1.2 | Escala numérica con valores por defecto y opciones alfanuméricas, con `GET /configuracion`. | La numérica se crea con sus valores y la alfanumérica con opciones ordenadas y marca de aprobado. |
| 4.1.3 | Filtros por centro, profesor, tipo y estado; desactivación y retirada de centros. | `GET /asignaturas?centroId=...` devuelve solo las asignaturas de ese centro; retirar un centro con franjas o matrículas activas responde `409`. |
| 4.2 | Profesorado: asignación y retirada con pertenencia activa, filtro por profesor y `GET /mis-asignaturas`. | El administrador asigna un profesor a la asignatura y esta aparece en su panel; al retirarlo deja de aparecer. |
| 4.2.1 | Asignación y retirada de profesores con pertenencia activa. | Asignar un profesor de otra mancomunidad responde `404`; al retirarlo, `GET /mis-asignaturas` deja de listar esa asignatura. |
| 4.2.2 | `GET /mis-asignaturas` con los centros de cada asignatura, ordenado por curso, grupo y nombre. | El profesor ve solo sus asignaturas con el municipio y color de cada centro. |
| 4.3 | Sustituciones: alta administrativa por asignatura y periodo, validación de solapes y disponibilidad, anulación con motivo y reasignación de sesiones `PROGRAMADA` sin lista. | Un sustituto con solape en su horario `FINALIZADO` recibe `422`; una sustitución válida reasigna solo las sesiones programadas sin lista y no cambia la titularidad. |
| 4.3.1 | Alta por asignatura y periodo con validación de disponibilidad y solapes. | Crear una sustitución con solape en un horario `FINALIZADO` responde `422` y no se crea el periodo. |
| 4.3.2 | Reasignación de sesiones `PROGRAMADA` sin lista y anulación con motivo. | Solo se reasignan esas sesiones y la titularidad de la asignatura no cambia. |

**Criterio de aceptación:** una asignatura se crea con su escala de calificación, se asigna a un profesor y aparece en su panel.

### Fase 5 — Alumnos, matrículas y calificaciones

> [!info] Pendiente
> El detalle está en este roadmap. La nota de la fase se creará cuando empiece, según [[Convenciones]].

- CRUD de alumnos y tutores.
- Catálogo de instrumentos con sugerencias, creación, renombrado, fusión y desactivación, visible solo si el módulo está activo.
- Cálculo de `modulos.instrumentos` a partir de las asignaturas activas y rechazo con `422` cuando esté inactivo.
- Matriculación y baja con histórico por curso; el centro del alumno debe estar entre los centros de la asignatura, sin columna nueva en la matrícula; la baja excluye de listas futuras sin borrar asistencias y la reactivación reincorpora.
- Evaluaciones configurables por curso escolar, con nombre, orden y fechas.
- Cuaderno de notas por asignatura y evaluación: valor numérico u opción alfanumérica según la escala.
- Ficha del alumno con asignaturas, instrumentos condicionales y calificaciones.
- Filtros por centro, instrumento y estado.
- Tests de normalización, límites, matrículas duplicadas, baja/reactivación, módulo inactivo, escalas, opciones, evaluaciones y aislamiento de calificaciones.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 5.1 | Alumnos y tutores: CRUD, búsqueda y filtros por centro y estado. | Un alumno se crea con sus tutores y se edita después desde su ficha. |
| 5.1.1 | CRUD de alumnos y tutores con centro obligatorio. | El alta guarda el `centroId` del alumno y sus tutores; la ficha refleja los datos editados después de guardar. |
| 5.1.2 | Búsqueda y filtros por centro, instrumento y estado. | La lista filtra por los tres criterios sin mezclar mancomunidades. |
| 5.2 | Catálogo de instrumentos: sugerencias, creación, renombrado, fusión y desactivación, solo con el módulo activo. | Fusionar dos instrumentos mueve sus asociaciones y no deja duplicados; con el módulo inactivo, la API responde `422` y no borra datos. |
| 5.2.1 | Catálogo con sugerencias y alta solo con el módulo activo. | Con `modulos.instrumentos = false`, `GET /configuracion` omite la sección y el alta responde `422` sin crear filas. |
| 5.2.2 | Fusión de instrumentos, renombrado y desactivación. | Tras fusionar `Violín` en `Violonchelo`, las matrículas migran y `GET /instrumentos` devuelve una sola fila con ese nombre. |
| 5.3 | Matrículas y ficha: alta, baja, reactivación, histórico por curso y vista con asignaturas e instrumentos condicionales. | Un alumno con dos instrumentos y dos matrículas muestra todo en su ficha; cada asignatura incluye el centro del alumno; al darlo de baja sale de las listas futuras sin perder su asistencia y al reactivarlo vuelve; sin módulo activo, la sección de instrumentos no aparece. |
| 5.3.1 | Alta, baja y reactivación con histórico por curso. | El centro del alumno debe estar entre los centros de la asignatura; la baja excluye de listas futuras sin borrar asistencia. |
| 5.3.2 | Ficha con asignaturas, instrumentos condicionales y validaciones de matrícula. | La ficha de un alumno con dos matrículas muestra sus asignaturas e instrumentos; una segunda matrícula en la misma asignatura responde `409`. |
| 5.4 | Evaluaciones y calificaciones: evaluaciones por curso, cuaderno numérico y alfanumérico, ficha del alumno y consulta administrativa. | Un profesor registra una nota numérica y otra alfanumérica en dos asignaturas del mismo alumno; la administración las ve en la ficha y el profesor no puede calificar una asignatura que no imparte. |
| 5.4.1 | Evaluaciones configurables por curso escolar con nombre, orden y fechas. | Crear dos evaluaciones con el mismo nombre en un curso responde `409` y una con fechas invertidas responde `422`. |
| 5.4.2 | Cuaderno numérico y alfanumérico por asignatura y evaluación. | Cada nota respeta la escala de su asignatura y una nota duplicada responde `409`. |
| 5.4.3 | Ficha del alumno y consulta administrativa sin edición. | La ficha muestra las notas de ambas escalas; un profesor sin asignación en la asignatura recibe `403` al intentar calificar. |

**Criterio de aceptación:** en una mancomunidad con el módulo activo, un alumno se crea con dos instrumentos, se matricula en dos asignaturas, el profesor registra sus notas con la escala de cada asignatura y su ficha muestra todo; la administración consulta las notas sin poder editarlas.

### Fase 6 — Horarios y solicitudes

> [!info] Pendiente
> El detalle está en este roadmap. La nota de la fase se creará cuando empiece, según [[Convenciones]]. Se prevén seis sub-fases: 6.1 (rejilla semanal propia y CRUD de franjas en `BORRADOR`), 6.2 (horario administrado), 6.3 (finalización y solapamientos), 6.4 (solicitudes), 6.5 (reapertura y vista global) y 6.6 (copia al curso siguiente), cada una con sus sub-sub-fases `6.M.K`.

- Rejilla semanal de lunes a domingo.
- Color del municipio en cada celda, resuelto por `Franja → Centro → Municipio` y siempre acompañado del nombre del municipio, para visualizar los desplazamientos del profesor entre pueblos ([[ADR-040 - Municipio y color único por municipio]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]).
- Cada franja lleva un `centroId` obligatorio entre los centros de la asignatura; cada sesión hereda ese centro o lo recibe en la creación puntual.
- Rejilla por profesor (editable en `BORRADOR`) y rejilla por grupo (solo lectura, con todas las franjas del mismo centro, curso y grupo).
- `Horario del profesor` con estado `BORRADOR` / `FINALIZADO`.
- CRUD de franjas propias y guardado parcial en borrador.
- El administrador puede crear el horario de cualquier profesor de su mancomunidad y editar, eliminar y finalizar sus franjas mientras esté en `BORRADOR`.
- Acción de finalizar con validación de solapamientos y conflictos, disponible para el profesor titular y el administrador.
- Validación del **conflicto de alumno** entre asignaturas de grupos distintos solo cuando la franja es del centro del alumno, al crear o editar franjas, al finalizar y al matricular o reactivar.
- Los solapamientos de profesor se validan solo dentro de la mancomunidad activa; un profesor compartido entre tenants no se comprueba entre ellos (limitación aceptada).
- Vista global de horarios para administración, editable en `BORRADOR` y de solo lectura en `FINALIZADO` salvo la reapertura auditada.
- Autoría en horario y franja (`creadoPor` / `actualizadoPor`) y traza de estados en el historial.
- Flujo de solicitudes: crear, listar, aprobar/rechazar y aplicar sobre un horario finalizado.
- Aviso interno (badge/contador) en el panel del profesor cuando una de sus solicitudes cambia de estado; sin correo ni push en la v1.
- Reapertura administrativa con motivo obligatorio, historial de estados y cancelación de solicitudes pendientes.
- Selector de curso escolar y filtros.
- Copia explícita de un horario al curso siguiente con previsualización de franjas válidas y omitidas, sin arrastrar sesiones ni solicitudes.
- Tests de conflictos, propiedad, autoría por rol, bloqueo tras finalizar, reapertura, copia y transacción de aprobación.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 6.1 | Rejilla semanal del profesor con color y nombre del municipio de cada franja, y CRUD de franjas propias en `BORRADOR`, con guardado parcial. | El profesor elige el centro de cada franja entre los de la asignatura, monta media semana, ve el pueblo por color y nombre, cierra sesión y al volver sigue en borrador. |
| 6.1.1 | Rejilla semanal de lunes a domingo con color y nombre del municipio en cada franja. | Cada celda muestra el color y el nombre resueltos por `Franja → Centro → Municipio`. |
| 6.1.2 | CRUD de franjas propias en `BORRADOR` con `centroId` obligatorio y guardado parcial. | Elegir un centro que no esté en `centroIds` de la asignatura responde `422`; media semana guardada sigue en `BORRADOR` tras recargar. |
| 6.2 | Creación y edición del horario por el administrador: alta del horario, CRUD de franjas y autoría. | El administrador monta el horario de un profesor de su mancomunidad y no puede tocar el de otra. |
| 6.2.1 | Alta del horario de un profesor por el administrador. | El desplegable de profesores del administrador lista solo pertenencias activas de su mancomunidad. |
| 6.2.2 | CRUD de franjas y autoría `creadoPor` y `actualizadoPor`. | Editar una franja de otra mancomunidad responde `404`; cada `PUT` actualiza `actualizadoPor` con el usuario autenticado. |
| 6.3 | Finalización del horario con validación de solapamientos de profesor, grupo (`centroId` de la franja + curso + grupo) y alumno en su centro, por el profesor titular o un administrador. | Un horario con solape no se finaliza y uno correcto queda bloqueado para edición de ambos roles. |
| 6.3.1 | Validación de solapamientos de profesor y de grupo por `centroId` + curso + grupo. | Un solape impide finalizar y se identifica el grupo y el centro implicados. |
| 6.3.2 | Validación de conflicto de alumno solo entre franjas del centro del alumno. | Dos franjas solapadas en centros distintos no bloquean; las del centro del alumno sí. |
| 6.3.3 | Transición a `FINALIZADO` y bloqueo de edición para profesor y administrador. | Tras finalizar, un `PUT` de franja responde `409` para ambos roles y el historial registra `BORRADOR → FINALIZADO`. |
| 6.4 | Solicitudes: crear, listar, aprobar o rechazar y aplicar sobre un horario finalizado. | Una solicitud aprobada actualiza el horario en una sola transacción y una rechazada no lo toca. |
| 6.4.1 | Crear y listar solicitudes sobre un horario finalizado, con aviso interno de estado. | El profesor ve el estado y el contador de sus solicitudes sin correos ni push. |
| 6.4.2 | Aprobar, rechazar y aplicar la solicitud en una sola transacción. | Aprobar aplica el cambio y cierra la solicitud en la misma transacción; rechazarla deja el horario intacto y registra la respuesta. |
| 6.5 | Reapertura administrativa con motivo, historial de estados, vista global de horarios y rejilla por grupo de solo lectura. | Reabrir con motivo devuelve el horario a borrador, cancela las solicitudes pendientes y queda en el historial; el administrador consulta cualquier grupo y el profesor solo los suyos. |
| 6.5.1 | Reapertura con motivo, historial de estados y cancelación de solicitudes pendientes. | El historial registra `FINALIZADO → BORRADOR` con autor, fecha y motivo; las solicitudes `PENDIENTE` pasan a `CANCELADA`. |
| 6.5.2 | Vista global de administración y rejilla por grupo de solo lectura. | La rejilla de grupo muestra solo las franjas de ese centro, curso y grupo. |
| 6.6 | Copia de horario al curso siguiente con previsualización, omisión de franjas no válidas y registro `COPIA`. | La copia crea un borrador en el curso destino sin sesiones ni solicitudes, informa de las franjas omitidas y no duplica el horario si ya existe. |
| 6.6.1 | Previsualización de franjas válidas y omitidas al copiar al curso siguiente. | La previsualización enumera las omitidas y explica el motivo de cada una. |
| 6.6.2 | Creación del borrador destino sin sesiones ni solicitudes y registro `COPIA`. | El destino tiene `estado=BORRADOR` y `curso_id=2027-2028`, con cero `sesion_clase` y cero solicitudes; repetir responde `409`. |

**Criterio de aceptación:** un profesor monta su semana por partes, la finaliza sin solapamientos y, si necesita un cambio, lo solicita; una solicitud aprobada actualiza el horario y una rechazada no lo toca. El administrador puede montar y finalizar el horario de cualquier profesor de su mancomunidad. Si reabre el horario, el profesor vuelve a editarlo, las solicitudes pendientes quedan canceladas y la reapertura aparece con su motivo en el historial.

### Fase 7 — Panel del profesor

- Dashboard con resumen de asignaturas, alumnos y franjas.
- «Mi horario» en rejilla y «mis asignaturas».
- Rejilla de solo lectura de los grupos donde imparte.
- «Mis alumnos» con búsqueda y filtros.
- Navegación desde el horario a la asignatura y al alumno.
- Tests de aislamiento entre profesores.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 7.1 | Dashboard del profesor: resumen de asignaturas, alumnos y franjas, y accesos directos a «mis asignaturas», «mi horario» y «mis alumnos». | El profesor entra y ve solo su resumen, sin datos de otro profesor. |
| 7.1.1 | Resumen de asignaturas, alumnos y franjas del profesor. | `GET /dashboard` devuelve solo las asignaturas del profesor autenticado; forzar otro ID en la query no cambia el resultado. |
| 7.1.2 | Accesos directos a «mis asignaturas», «mi horario» y «mis alumnos». | Cada acceso abre su vista con el filtro de profesor aplicado; forzar el ID de otro profesor en la URL devuelve `404`. |
| 7.2 | «Mi horario» y «mis asignaturas»: rejilla semanal propia, lista de asignaturas que imparte y rejilla de solo lectura de los grupos donde imparte. | El profesor consulta su horario y sus asignaturas, y la rejilla de sus grupos es de solo lectura. |
| 7.2.1 | «Mi horario» en rejilla semanal propia. | La rejilla muestra solo las franjas del profesor con su centro y municipio. |
| 7.2.2 | «Mis asignaturas» con sus centros y rejilla de grupos en solo lectura. | Una asignatura impartida en dos centros aparece una sola vez con sus dos centros y la rejilla de grupo no ofrece edición. |
| 7.3 | «Mis alumnos» y navegación cruzada: listado con búsqueda y filtros, ficha del alumno y navegación desde el horario a la asignatura y al alumno. | El profesor encuentra un alumno con búsqueda o filtros y llega a su ficha desde el horario en dos clics, sin ver alumnos de asignaturas que no imparte. |
| 7.3.1 | «Mis alumnos» con búsqueda y filtros. | La lista incluye solo alumnos de asignaturas que imparte el profesor. |
| 7.3.2 | Navegación cruzada desde el horario a la asignatura y al alumno. | Desde una franja se abre la ficha del alumno en dos clics; un alumno de otra asignatura no aparece en la búsqueda. |

**Criterio de aceptación:** un profesor ve solo su actividad y llega a un alumno en dos clics.

### Fase 8 — Observaciones, asistencia y calendario

- CRUD de observaciones propias, siempre asociadas a un curso escolar.
- Sesiones de clase y lista masiva de asistencia.
- Generación automática de las sesiones del día desde el horario, con bandeja de pendientes.
- Cancelación de sesiones `PROGRAMADA` con motivo y autor, sin lista de asistencia.
- Calendario de días no lectivos por mancomunidad o centro, con tipo (`FESTIVO`, `VACACIONES`, `HUELGA`, `OTRO`) y alta o baja por fecha o rango, integrado con la generación.
- El calendario y los listados muestran el color y el nombre del municipio del centro de cada franja o sesión, con el mismo criterio del horario ([[ADR-040 - Municipio y color único por municipio]] · [[ADR-042 - Asignatura en varios centros y centro por franja]]).
- Ausencias del profesor: asuntos propios y otros permisos con solicitud, aprobación o rechazo y cancelación; la aprobación no cancela sesiones.
- Huelga total como día no lectivo de tipo `HUELGA` y huelga parcial como ausencia de tipo `HUELGA` registrada por la administración.
- Edición de asistencia en cualquier momento.
- Historial inmutable de cambios de asistencia, visible solo para administración.
- Contadores de faltas, retrasos y justificadas, con consulta del resumen histórico anonimizado.
- Consulta administrativa de observaciones, asistencias e historial, sin escritura salvo la cancelación auditada.
- Asignación del sustituto en las sesiones del periodo y lista de clase limitada a matrículas `ACTIVA` en la fecha.
- Tests de propiedad, duplicados, guardado masivo, cancelación, sustitución, baja de alumno y registro del historial.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 8.1 | Observaciones propias: CRUD con control de propiedad y curso escolar obligatorio inferido o indicado. | El profesor crea y edita solo sus observaciones, cada una queda en su curso y la administración las consulta sin editarlas. |
| 8.1.1 | CRUD de observaciones propias con curso escolar inferido o indicado. | Crear una observación sin curso escolar responde `422`; editar una observación de otro profesor responde `404`. |
| 8.1.2 | Consulta administrativa sin escritura. | La administración lee observaciones de su mancomunidad sin editarlas. |
| 8.2 | Sesiones de clase generadas desde el horario, bandeja de pendientes, lista masiva de asistencia por sesión y exclusión de matrículas `BAJA` en la fecha. | Pasar lista de 20 alumnos se hace en una pantalla, se guarda en una sola operación, una sesión sin lista aparece como pendiente y un alumno dado de baja no se carga en la siguiente. |
| 8.2.1 | Generación de sesiones desde el horario con el centro heredado de la franja y bandeja de pendientes. | Una sesión generada desde una franja del centro B guarda `centro_id = B`; sin lista, aparece en la bandeja de pendientes. |
| 8.2.2 | Lista masiva en una pantalla con guardado en una sola operación. | La lista de 20 alumnos cabe en una pantalla y un único `POST` persiste las 20 filas de asistencia. |
| 8.2.3 | Exclusión de matrículas `BAJA` en la fecha de la sesión. | La sesión posterior a la baja lista 19 alumnos en vez de 20 y no incluye la matrícula con estado `BAJA`. |
| 8.3 | Cancelación de sesiones y calendario de días no lectivos por fecha o rango, con tipo, motivo, autor, omisión en la generación y cancelación de las `PROGRAMADA` sin asistencia. | Un festivo o unas vacaciones no generan sesiones y cancelan las pendientes; una sesión cancelada no admite lista y la clase impartida se registra como sesión puntual. |
| 8.3.1 | Días no lectivos por fecha o rango, con tipo, motivo y autor, globales o de un centro. | Un festivo de un centro omite solo las franjas de ese centro. |
| 8.3.2 | Omisión en la generación y cancelación de sesiones `PROGRAMADA` sin asistencia. | Un día no lectivo de tipo `VACACIONES` no crea sesiones ese día y cancela solo las `PROGRAMADA` sin asistencia. |
| 8.3.3 | Sesión puntual para una clase impartida finalmente. | La clase se registra como puntual con su `centroId` y la sesión cancelada sigue sin lista. |
| 8.4 | Historial inmutable, contadores de faltas, retrasos y justificadas, resumen histórico y consulta administrativa. | Una corrección queda en el historial visible solo para administración, el resumen refleja las faltas y una matrícula purgada muestra sus contadores anonimizados. |
| 8.4.1 | Edición de asistencia e historial inmutable con autor y fecha. | Corregir una falta crea una fila de historial con autor y fecha; un profesor que consulte el historial recibe `403`. |
| 8.4.2 | Contadores de faltas, retrasos y justificadas y resumen histórico anonimizado. | El resumen muestra 2 faltas tras dos sesiones sin asistencia; tras purgar la matrícula solo quedan los contadores anonimizados. |
| 8.5 | Ausencias del profesor: solicitud de asuntos propios y otros permisos, aprobación o rechazo con respuesta, cancelación, solapamientos y aviso de sesiones afectadas; huelga total y parcial. | Un profesor pide un día de asuntos propios, la administración lo aprueba y ve las sesiones afectadas; una ausencia solapada se rechaza y la huelga total o parcial queda reflejada sin cancelar sesiones por sorpresa. |
| 8.5.1 | Solicitud de asuntos propios y otros permisos, con aprobación o rechazo y respuesta registrada. | La respuesta queda guardada y el profesor ve el estado de su solicitud. |
| 8.5.2 | Control de solapes, sesiones afectadas y cancelación. | Una ausencia solapada se rechaza y la aprobada muestra `sesionesAfectadas` sin cancelarlas por sorpresa. |
| 8.5.3 | Huelga total como día no lectivo y huelga parcial como ausencia. | La total se registra en el calendario y la parcial en ausencias, sin cancelar sesiones automáticamente. |

**Criterio de aceptación:** pasar lista de 20 alumnos se hace en una pantalla; una corrección posterior queda registrada en el historial que consulta la administración; el resumen del alumno refleja las faltas; una sesión sin lista aparece como pendiente y puede abrirse otro día; un día no lectivo o un rango de vacaciones no genera clases y cancela las pendientes sin tocar las que ya tienen lista; un profesor pide asuntos propios, la administración los resuelve y las sesiones afectadas se cubren con sustitución o cancelación.

### Fase 9 — Preparación de clases

- CRUD de preparaciones con estados; la preparación es la cabecera y el contenido vive en bloques ordenados ([[ADR-041 - Bloques de preparación y guardado incremental]]).
- Bloques con título, fechas opcionales y contenido enriquecido saneado con formato básico y tablas, sin imágenes ni scripts; límite de 256 KB por bloque.
- Autoguardado por bloque y guardado completo de cabecera y bloques en una transacción.
- Orden compacto de `1` a `N`, máximo 100 bloques, reordenación explícita y borrado en cascada.
- Concurrencia optimista con `version` en cabecera y bloque; un desajuste responde `409` sin sobrescribir.
- Vínculo opcional con sesión.
- Filtros por asignatura, estado y fechas.
- Consulta administrativa en solo lectura, incluidos borradores.
- Tests de borrado solo en borrador, saneado de HTML, autoguardado, orden, conflictos de versión y aislamiento.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 9.1 | Preparaciones y cabecera: CRUD con estados, filtros por asignatura, estado y fechas, vínculo opcional con sesión y borrado solo en borrador. | El profesor crea una preparación en borrador, la filtra por asignatura, estado y fechas, y la administración la consulta sin editarla. |
| 9.1.1 | Cabecera de la preparación con estados, filtros y vínculo opcional con sesión. | `?estado=BORRADOR&asignaturaId=...` devuelve solo las del profesor; la administración no recibe botones de guardado ni admite `PUT`. |
| 9.1.2 | Borrado solo en borrador. | Una preparación publicada no se borra y el intento responde `409`. |
| 9.2 | Bloques y contenido: bloques ordenados con título, fechas opcionales y HTML saneado, límite de 256 KB por bloque, orden compacto, reordenación explícita y borrado en cascada. | Un bloque admite formato básico y tablas, el orden queda compacto de 1 a N y el HTML peligroso se sanea. |
| 9.2.1 | Bloques ordenados con título, fechas opcionales y HTML enriquecido saneado. | Un bloque con negrita y una tabla conserva el formato; un `<script>` se elimina al guardar el HTML saneado. |
| 9.2.2 | Límite de 256 KB por bloque, orden compacto, reordenación explícita y borrado en cascada. | El orden queda de 1 a N sin huecos y borrar la cabecera borra sus bloques. |
| 9.3 | Autoguardado, concurrencia y consulta administrativa: autoguardado por bloque, guardado completo transaccional, versiones y `409`, consulta de solo lectura y tests. | El profesor autoguarda un bloque sin perder el resto, recarga y recupera todo; un desajuste de versión responde `409` y la administración solo lee. |
| 9.3.1 | Autoguardado por bloque y guardado completo de cabecera y bloques en una transacción. | Autoguardar el bloque 2 deja intactos los bloques 1 y 3; tras recargar, los tres recuperan su contenido. |
| 9.3.2 | `version` en cabecera y bloque con `409` y consulta administrativa de solo lectura. | Guardar con una `version` desactualizada responde `409` sin sobrescribir; la administración recibe `403` al intentar guardar. |

**Criterio de aceptación:** el profesor planifica una clase futura en varios bloques con formato básico y tablas, autoguarda un bloque sin perder el resto, recarga la página y recupera todo, y la administración la consulta sin poder editarla.

### Fase 10 — Calidad, pruebas y despliegue

- Revisión de seguridad y validaciones.
- Tests de integración con Testcontainers.
- Accesibilidad y responsive.
- OpenAPI y README definitivos.
- Dockerfiles, Compose de producción, copia diaria cifrada con retención y prueba de restauración trimestral.
- Proceso programado de purga por retención (matrícula + 2 años), por mancomunidad, con `purga_at`/`purgada_at` y contadores anonimizados en `resumen_asistencia`.
- Revisión de rendimiento (índices con `EXPLAIN`), concurrencia (`version`/`409`) y dependencias.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 10.1 | Revisión de seguridad y validaciones, tests de integración con Testcontainers y cobertura de permisos y aislamiento. | La suite completa pasa en verde y cada flujo crítico se prueba con dos mancomunidades. |
| 10.1.1 | Revisión de validaciones, permisos y aislamiento con dos mancomunidades. | Cada flujo crítico tiene un test que demuestra que A no lee datos de B. |
| 10.1.2 | Tests de integración con Testcontainers MySQL y cobertura de ramas de negocio. | La suite incluye un test que lee un recurso de A con un usuario de B y falla si se elimina el filtro de tenant. |
| 10.2 | Dockerfiles, Compose de producción, copia diaria cifrada (30 días + 12 mensuales), restauración trimestral, script de exportación por mancomunidad y proceso de purga por retención. | El entorno se levanta desde cero con Docker Compose, una copia se restaura en staging y la purga deja solo contadores agregados. |
| 10.2.1 | Dockerfiles y Compose de producción, sin seed de demo. | `docker compose up -d` sobre un volumen vacío levanta MySQL y la API sin sembrar `demo-a` ni `demo-b`. |
| 10.2.2 | Copia cifrada diaria, retención, restauración en staging y exportación por tenant. | La copia se restaura en staging y la exportación de `demo-a` no contiene ningún registro de `demo-b`. |
| 10.2.3 | Proceso programado de purga por retención con contadores anonimizados. | La purga elimina las matrículas con más de 2 años y deja solo contadores agregados. |
| 10.3 | OpenAPI, README definitivo, accesibilidad, responsive y revisión de dependencias. | La documentación está al día y la aplicación se usa con teclado y en móvil y escritorio. |
| 10.3.1 | OpenAPI y README definitivos con los comandos reales. | El README contiene los comandos ejecutados en la Fase 1 y el OpenAPI lista todas las rutas del contrato sin `TODO`. |
| 10.3.2 | Accesibilidad WCAG 2.2 AA, responsive y revisión de dependencias. | El recorrido login → lista → ficha → guardado se hace sin ratón a 390 px y 1440 px, y Lighthouse Accessibilidad supera 90. |

**Criterio de aceptación:** la aplicación se levanta desde cero con Docker Compose, pasa los tests y la documentación está al día.

### Fase 11 — Panel de plataforma

- Rol `SUPERADMIN` y acceso separado del panel.
- Listado de mancomunidades con estado, tipo y métricas bajo demanda (centros, usuarios y alumnos activos).
- Alta de mancomunidad con tipo, primer administrador y curso inicial en una transacción.
- Edición de nombre, tipo y duración máxima de franja con motivo y auditoría; el código no se modifica.
- Suspensión y reactivación con bloqueo de login y refresh.
- Soporte de cuentas: búsqueda global, reset con cambio obligatorio, activación o desactivación y cambio de rol, con motivo.
- Cambio de email iniciado por soporte con motivo y doble confirmación; el soporte no puede confirmar la dirección.
- Bootstrap del primer `SUPERADMIN` por comando auditado, sin credencial sembrada y sin endpoint HTTP.
- Auditoría de altas, ediciones, suspensiones, reactivaciones y acciones de soporte.
- Tests de que un administrador de mancomunidad no accede al panel y de que el panel no lee datos académicos.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 11.1 | Rol `SUPERADMIN`, acceso separado, alta con tipo, primer administrador y curso inicial, suspensión y reactivación. | Un `SUPERADMIN` crea una mancomunidad, su administrador entra y la suspensión bloquea login y refresh solo en ella. |
| 11.1.1 | Rol `SUPERADMIN`, acceso separado y alta transaccional con tipo, primer administrador y curso inicial. | El administrador creado entra y puede operar en su mancomunidad. |
| 11.1.2 | Suspensión y reactivación con bloqueo de login y refresh. | La suspensión bloquea solo esa mancomunidad y la reactivación la restaura. |
| 11.2 | Métricas bajo demanda, edición de tipo y duración máxima con motivo, y auditoría de altas, cambios, suspensiones y reactivaciones. | El panel muestra centros, usuarios y alumnos activos sin leer datos académicos y cada acción queda auditada. |
| 11.2.1 | Métricas bajo demanda de centros, usuarios y alumnos activos. | Las métricas salen de consultas agregadas y el panel no expone ningún endpoint de datos académicos. |
| 11.2.2 | Edición de tipo y duración máxima con motivo, y auditoría de acciones. | Editar la duración máxima con motivo actualiza el valor y escribe una fila de auditoría; cambiar el código responde `422`. |
| 11.3 | Soporte de cuentas de cualquier mancomunidad: búsqueda, reset, activación, desactivación y cambio de rol, con motivo y auditoría. | El `SUPERADMIN` resuelve una cuenta bloqueada de un administrador sin ver ni tocar sus datos académicos. |
| 11.3.1 | Búsqueda global de cuentas y reset con cambio obligatorio. | El soporte localiza una cuenta de `demo-a`, resetea su contraseña y la cuenta queda con cambio obligatorio sin mostrar sus notas. |
| 11.3.2 | Activación, desactivación y cambio de rol con motivo y auditoría. | Cada cambio queda registrado con el motivo que lo justifica. |
| 11.4 | Comando `--bootstrap-superadmin`, cambio de email iniciado por soporte y auditoría `ALTA_SUPERADMIN`. | El primer superadministrador se crea sin contraseña sembrada, el comando es idempotente y el cambio de email no se aplica hasta confirmar la dirección nueva. |
| 11.4.1 | Comando `--bootstrap-superadmin` idempotente, sin contraseña sembrada ni endpoint HTTP. | El comando crea el primer `SUPERADMIN` y repetirlo no duplica la cuenta. |
| 11.4.2 | Cambio de email iniciado por soporte con doble confirmación. | El cambio de email queda pendiente hasta que el titular confirma la dirección nueva; el soporte no recibe ese enlace. |

**Criterio de aceptación:** un `SUPERADMIN` se crea por el comando de bootstrap, crea una mancomunidad nueva, comprueba que su administrador puede entrar en ella y la suspende sin afectar a las demás; además, desde el soporte resuelve una cuenta bloqueada sin acceder a sus datos académicos.

### Fase 12 — Control horario

- Entidad `fichaje` append-only con hora del servidor y centro.
- Pantalla de entrada, salida e historial propio.
- Panel de administración con resumen mensual, incidencias y exportación CSV.
- Corrección y anulación con motivo y auditoría.
- Retención de 4 años y consulta del trabajador.
- Tests de jornada abierta, doble entrada, corrección y aislamiento entre mancomunidades.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 12.1 | Entidad `fichaje` append-only, pantalla de entrada y salida e historial propio. | Un profesor ficha con la hora del servidor y ve su jornada abierta y su historial. |
| 12.1.1 | Entidad `fichaje` append-only con hora del servidor y centro. | Cada fichaje guarda `centro_id` y `hora_servidor`; intentar sobrescribir una fila existente no la modifica. |
| 12.1.2 | Pantalla de entrada, salida e historial propio. | Al fichar salida se cierra la jornada abierta y el historial muestra entrada y salida con la hora del servidor. |
| 12.2 | Panel de administración, detección de incidencias y correcciones con motivo y auditoría. | La administración corrige una salida olvidada con motivo y el fichaje original sigue visible. |
| 12.2.1 | Detección de jornada abierta y doble entrada. | Fichar entrada dos veces seguidas crea una segunda fila con `tipo=INCIDENCIA` en lugar de cerrar la jornada. |
| 12.2.2 | Corrección y anulación con motivo y auditoría. | Tras corregir, `fichaje` tiene dos filas: la original intacta con su hora y la nueva con `tipo=CORRECCION` y el motivo. |
| 12.3 | Resumen mensual, exportación CSV y retención de 4 años. | El total mensual cuadra con los fichajes y la exportación respeta el filtro por mancomunidad. |
| 12.3.1 | Resumen mensual y exportación CSV. | El total de horas del mes coincide con la suma de jornadas y el CSV filtrado a `demo-a` no incluye fichajes de `demo-b`. |
| 12.3.2 | Retención de 4 años y consulta del trabajador. | Los fichajes antiguos se purgan según retención y el trabajador consulta los suyos. |

**Criterio de aceptación:** un profesor ficha entrada y salida desde el navegador del centro; la administración ve el total mensual, corrige una salida olvidada con motivo y la corrección queda registrada sin borrar el fichaje original.

### Fase 13 — PWA y modo sin conexión

- Instalación desde enlace en Android e iOS, sin tiendas.
- Cacheado de la aplicación y actualización automática al abrir.
- Cola local de fichajes en IndexedDB con idempotencia por UUID.
- Sincronización al recuperar cobertura y marca visible de pendiente.
- Pruebas en dispositivos reales, incluida la instalación desde Safari.

**Sub-fases**

| Sub-fase / sub-sub-fase | Contenido | Criterio de aceptación |
| --- | --- | --- |
| 13.1 | Manifiesto, service worker, instalación desde enlace y actualización al abrir. | La app se instala en Android y desde Safari en iOS, y al abrir toma la versión nueva. |
| 13.1.1 | Manifiesto y service worker con cacheado de la aplicación. | Los recursos se sirven desde caché después de la primera visita. |
| 13.1.2 | Instalación desde enlace en Android y desde Safari en iOS, sin tiendas. | El icono aparece en el launcher de Android y en la pantalla de inicio de iOS sin tienda; al publicar v2 se carga v2 sin reinstalar. |
| 13.2 | Cola offline en IndexedDB con idempotencia por UUID y sincronización al recuperar cobertura. | En modo avión se ficha, queda marcado como pendiente y al volver la conexión sube una sola vez. |
| 13.2.1 | Cola local en IndexedDB con idempotencia por UUID. | Con el móvil en modo avión, el fichaje se guarda en IndexedDB con un UUID y aparece marcado como pendiente. |
| 13.2.2 | Sincronización al recuperar cobertura y marca visible de pendiente. | Al volver la cobertura, la cola envía el fichaje una sola vez: los pendientes bajan a 0 y el servidor no crea duplicado. |
| 13.3 | Pruebas en dispositivos reales y visualización del origen del fichaje en el panel. | El ciclo completo en un móvil real no genera duplicados y el panel distingue los fichajes offline. |
| 13.3.1 | Pruebas en dispositivos reales con el ciclo completo. | En el móvil real, entrada + salida + sincronización generan 2 filas en `fichaje`; repetir la sincronización no añade filas. |
| 13.3.2 | Origen del fichaje visible en el panel de administración. | El panel muestra el origen `OFFLINE` en el fichaje sincronizado y `ONLINE` en el realizado con cobertura. |

**Criterio de aceptación:** con el móvil en modo avión, el profesor abre la app instalada, ficha la entrada y ve el aviso de pendiente; al recuperar cobertura el fichaje sube una sola vez y aparece en el panel con su origen.

## 5. Backlog posterior (no comprometido)

- Notificaciones: solo avisos internos de solicitudes resueltas; correo y push siguen fuera de la v1.
- Exportación a CSV/Excel.
- Importación automática de calendarios oficiales de festivos: la v1 los registra a mano.
- Catálogo de aulas.
- Adjuntos en preparaciones.
- Panel de auditoría avanzado más allá del historial de asistencia y las solicitudes.
- Facturación o autoservicio de mancomunidades.
- Impersonación de soporte auditada.
- Aplicaciones nativas para iOS y Android: la vía prevista es la PWA de la Fase 13; solo se valorarían si hiciera falta presencia en tiendas o APIs nativas.
- QR rotatorio en los centros como prueba de presencia para el fichaje.

## Relacionado

[[Visión y alcance]] · [[Requisitos funcionales]] · [[Fase 0 - Definición y documentación]] · [[Multi-tenencia]] · [[Municipio]] · [[Preparación de clase]] · [[Bloque de preparación]] · [[Control horario]] · [[Historial de horario]] · [[Historial de asistencia]] · [[Calificación]] · [[ADR-010 - Control horario diferido y PWA]] · [[ADR-011 - Recuperación de contraseña y correo transaccional]] · [[ADR-012 - Soporte de cuentas del superadministrador]] · [[ADR-013 - Generación automática de sesiones desde el horario]] · [[ADR-014 - Bloqueo temporal de cuentas por intentos fallidos]] · [[ADR-027 - MFA y riesgo aceptado del superadministrador]] · [[ADR-028 - Verificación y cambio de email]] · [[ADR-029 - Claves JWT, rotación y secretos]] · [[ADR-030 - Detección de reutilización de refresh tokens]] · [[ADR-031 - Límite de sesiones concurrentes y cierre global]] · [[ADR-032 - Rate limiting de extremos sensibles]] · [[ADR-033 - Idempotencia de peticiones sensibles]] · [[ADR-034 - Bootstrap del primer superadministrador]] · [[ADR-036 - Calendario con rangos, tipos y origen manual]] · [[ADR-037 - Ausencias del profesor y huelgas]] · [[ADR-039 - Calificaciones por asignatura y escala configurable]] · [[ADR-040 - Municipio y color único por municipio]] · [[ADR-041 - Bloques de preparación y guardado incremental]] · [[ADR-042 - Asignatura en varios centros y centro por franja]] · [[Plantilla - Fase]]
