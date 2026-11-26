---
tipo: documento
estado: activo
fase: 0
actualizado: 2026-11-26
tags:
  - arquitectura
---

# Arquitectura general

## 1. Estilo

**Monolito modular** con API REST y SPA:

- Un único backend Spring Boot, organizado por funcionalidades.
- Un único frontend Angular, con rutas lazy y componentes standalone.
- Una base de datos MySQL compartida por todas las mancomunidades, con aislamiento lógico por `mancomunidad_id`.
- Sin microservicios, colas ni caché distribuida en la v1.

> [!tip] Por qué
> El dominio es pequeño y cohesionado. Un monolito modular es más sencillo de desarrollar, probar y desplegar, y permite extraer módulos más adelante si hiciera falta.

## 2. Vista de contenedores

```mermaid
flowchart LR
    U[Usuario<br/>navegador] -->|HTTPS| NG[Nginx<br/>Angular + /api]
    NG -->|proxy /api| SB[Spring Boot 4.1<br/>API REST + TenantContext]
    SB -->|JPA / Flyway| DB[(MySQL 8.4<br/>datos de todas las mancomunidades)]
    SB -->|SMTP| MAIL[Correo transaccional<br/>Mailpit en desarrollo]
    SB -->|OpenAPI| DOC[Swagger UI<br/>solo dev]
```

En desarrollo, Angular correrá en `http://localhost:4200` y Spring Boot en `http://localhost:8080`; el proxy de Angular evitará CORS. La mancomunidad no cambia la instancia ni la base de datos: es una frontera lógica que viaja en el token y se aplica en cada consulta.

## 3. Estructura del repositorio

Estructura prevista, a crear en la Fase 1:

```text
SpringbootAngular/
├── docs/                    # vault de Obsidian
├── backend/                 # Spring Boot
│   ├── pom.xml
│   ├── mvnw
│   └── src/
├── frontend/                # Angular
│   ├── package.json
│   └── src/
├── compose.yaml             # MySQL 8.4
├── .env.example
├── .gitignore
└── README.md
```

## 4. Backend: paquetes por funcionalidad

```text
com.mancomunidad
├── MancomunidadApplication.java
├── config/                  # seguridad, CORS, OpenAPI, auditoría
├── common/                  # errores, paginación, utilidades
│   ├── error/
│   ├── pagination/
│   └── security/
├── tenant/                  # TenantContext, filtro y resolución de mancomunidad
├── auth/                    # login, selección, refresh, tokens y recuperación
├── correo/                  # plantillas y envío SMTP
├── plataforma/              # panel SUPERADMIN y soporte de cuentas
├── mancomunidad/            # entidad y administración de tenants
├── usuario/                 # identidad global y pertenencias
├── centro/
├── asignatura/
├── alumno/
├── instrumento/
├── matricula/
├── horario/
├── solicitud/
├── docencia/
│   ├── sesion/
│   ├── asistencia/
│   ├── observacion/
│   └── preparacion/
└── shared/                  # value objects y excepciones de dominio
```

Cada módulo contiene:

```text
usuario/
├── UsuarioController.java
├── UsuarioService.java
├── UsuarioRepository.java
├── Usuario.java
├── dto/
│   ├── UsuarioRequest.java
│   └── UsuarioResponse.java
└── mapper/
    └── UsuarioMapper.java
```

Reglas:

- Los controllers no contienen lógica de negocio.
- Los services concentran reglas y transacciones.
- Los repositories solo acceden a datos.
- Las entidades JPA no se exponen en la API; se usan DTOs.
- Las validaciones de entrada van en los DTOs con Bean Validation.

## 5. Frontend: estructura

```text
src/app/
├── core/
│   ├── auth/                # AuthService, token storage, mancomunidad activa
│   ├── http/                # interceptores
│   ├── guards/              # authGuard, roleGuard, tenantGuard
│   └── models/              # interfaces compartidas
├── shared/
│   ├── components/          # tabla, diálogo, paginador…
│   ├── directives/
│   └── pipes/
├── layout/                  # shell, sidebar, header con selector de mancomunidad
├── features/
│   ├── auth/                # login, selección, recuperación y cambio de contraseña
│   ├── plataforma/          # solo SUPERADMIN: mancomunidades y cuentas
│   ├── admin/
│   │   ├── usuarios/
│   │   ├── centros/
│   │   ├── asignaturas/
│   │   ├── alumnos/
│   │   ├── instrumentos/
│   │   ├── horarios/
│   │   ├── solicitudes/
│   │   └── consultas/
│   └── profesor/
│       ├── horario/
│       ├── asignaturas/
│       ├── alumnos/
│       ├── observaciones/
│       ├── asistencia/
│       ├── preparaciones/
│       └── solicitudes/
├── app.routes.ts
└── app.config.ts
```

- Componentes **standalone**.
- Estado local con **signals**; servicios con `HttpClient`.
- Formularios reactivos y tipados.
- `ChangeDetectionStrategy.OnPush` por defecto.
- Guards para autenticación y rol.
- Interceptor para añadir el access token y refrescar en `401` (una sola vez).

## 6. Flujo de una petición

```mermaid
sequenceDiagram
    participant C as Componente Angular
    participant S as Servicio Angular
    participant I as Interceptor
    participant A as API Spring Boot
    participant D as MySQL
    C->>S: acción de usuario
    S->>I: HttpClient
    I->>A: Authorization: Bearer <token>
    A->>A: valida JWT, scope y TenantContext
    A->>A: comprueba rol, mancomunidad y propiedad
    A->>D: consulta / transacción filtrada por mancomunidad_id
    D-->>A: datos
    A-->>I: 200 JSON
    I-->>S: respuesta
    S-->>C: signal actualizado
```

## 7. Entornos

| Entorno | Frontend | Backend | Base de datos | Correo |
| --- | --- | --- | --- | --- |
| Desarrollo | `localhost:4200` | `localhost:8080` | MySQL en Docker, `localhost:3306` | Mailpit, `localhost:8025` |
| Staging | Nginx (contenedor) | Spring Boot en contenedor | MySQL en contenedor con volumen | SMTP real del proveedor (dominio de pruebas) |
| Producción | Nginx | Spring Boot en contenedor | MySQL gestionado o contenedor con volumen | SMTP del proveedor |

### 7.1 Staging

- **Permanente**, no efímero: se prevé un único entorno de staging que viva de forma continua y se redepliegue en cada merge a `main`. Los entornos efímeros por PR se descartan por coste y por la necesidad de datos realistas.
- **Datos:** semilla estable con dos mancomunidades de prueba (una de tipo `MUSICA` y otra de tipo `IDIOMAS`), cursos escolares, centros, profesores, alumnos e instrumentos, más un conjunto de datos anonimizados importados desde producción cuando se necesite reproducir un incidente. Nunca se usan datos personales reales sin anonimizar.
- **Aislamiento:** staging no comparte base de datos ni secretos con producción. Su KEK de copias es propia.
- **Acceso:** solo el equipo de desarrollo y operación. No se entregará a clientes ni a mancomunidades. El login de staging usará cuentas de prueba documentadas en el repositorio privado de operación.
- **Despliegue:** automático desde `main` tras CI verde; las migraciones Flyway se aplicarán antes de arrancar.
- **Pruebas:** la prueba trimestral de restauración y el smoke test de asistencia se ejecutarán aquí.

### 7.2 Accesos y secretos

- Los accesos a cada entorno se gestionan por roles del proveedor de infraestructura; no se comparten credenciales entre entornos.
- Las claves JWT, la clave de copias y las credenciales SMTP son distintas en `dev`, `staging` y `prod`.
- Un administrador de mancomunidad nunca tiene acceso a la infraestructura ni a las copias; solo a su panel.

### 7.3 Acceso local paso a paso

> [!warning] Comandos previstos para la Fase 1
> Todavía no existe `backend/` ni `frontend/`, así que ninguno de estos comandos se ha ejecutado. Se confirmarán al crear el esqueleto y se documentarán en `README.md`; se recogen aquí como plan para que el entorno sea reproducible desde el primer día.

**Requisitos:** Docker con Compose, JDK 21, Node.js 26.12.1 y npm, y Git.

1. **Configurar variables.** Copiar `.env.example` a `.env` y rellenar las credenciales locales de MySQL y las claves de desarrollo. `.env` nunca se versionará.
2. **Levantar dependencias.** `docker compose up -d` arrancará MySQL 8.4 en `localhost:3306` con volumen persistente y Mailpit, cuya bandeja web quedará en `localhost:8025`.
3. **Arrancar el backend.** `cd backend && ./mvnw spring-boot:run` con el perfil `dev`. Flyway aplicará las migraciones y sembrará los datos de demo. La API responderá en `http://localhost:8080/api/v1`, el health en `http://localhost:8080/actuator/health` y Swagger UI en `http://localhost:8080/swagger-ui/index.html` (solo en `dev`).
4. **Arrancar el frontend.** `cd frontend && npm install && npm start`. Angular servirá en `http://localhost:4200` y su proxy hacia `/api` evitará CORS.
5. **Entrar.** Usar las cuentas previstas en [[Plan de pruebas manuales y datos de demo]]. Serán credenciales de desarrollo, nunca reales.

**Cómo se accede a los datos**

| Qué | Cómo | Nota |
| --- | --- | --- |
| MySQL por consola | `docker compose exec mysql mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"` | Los valores salen de `.env`; no se escriben en la documentación. |
| MySQL con cliente gráfico | `localhost:3306` con las mismas credenciales | Solo desarrollo; nunca producción. |
| Correo | `http://localhost:8025` | Mailpit capturará los envíos y no mandará correo real. |
| Logs | `docker compose logs -f mysql` y la consola del backend | El frontend registra en la consola del navegador. |
| Reiniciar los datos | `docker compose down -v && docker compose up -d` | Destructivo: borra el volumen y vuelve al seed. |
| Tests de integración | `./mvnw verify` | Testcontainers levantará su propio MySQL efímero; no dependerá del `compose.yaml`. |

**Staging y producción**

- **Staging:** la URL y las cuentas de prueba vivirán en el repositorio privado de operación. No se accederá a su base de datos desde el puesto de trabajo; los diagnósticos se harán con logs y consultas de solo lectura canalizadas por operación.
- **Producción:** el equipo de desarrollo no tendrá acceso directo a la base de datos ni a los contenedores. Solo operación, con credenciales propias y auditoría; las consultas se harán por la API o por las herramientas de observabilidad.
- Las copias se restaurarán **en staging**, nunca encima de producción.

## 8. Manejo de errores

- Backend: `@RestControllerAdvice` que devuelve `application/problem+json` (RFC 7807).
- Frontend: interceptor que transforma errores en mensajes claros y muestra `MatSnackBar`.
- Errores de validación: mapa `campo → mensaje`.
- Nunca se devuelven trazas internas al cliente.

## 9. Estrategia de pruebas

| Nivel | Backend | Frontend |
| --- | --- | --- |
| Unitario | Servicios y reglas de negocio con JUnit + Mockito. | Servicios y pipes con Vitest/Jasmine. |
| Integración | `@SpringBootTest` + Testcontainers MySQL, con dos mancomunidades. | Componentes con `HttpTestingController`. |
| E2E | Opcional en Fase 10 (Playwright). | Opcional. |

> [!important] Pruebas de aislamiento
> Cada módulo de negocio debe demostrar que un usuario de la mancomunidad A no puede leer ni escribir datos de B, incluso cambiando IDs en la URL. Es un criterio de aceptación, no un extra.

## 10. Decisiones abiertas

- ~~¿Se usa `@Version` para bloqueo optimista en franjas y alumnos?~~ **Resuelto: sí, en toda entidad mutable con `updated_at`; la API envía `version` y responde `409` si no coincide.**
- ¿Se separa el frontend en un repositorio? No: monorepo.
- ¿Se añade un módulo de notificaciones internas? Fuera de la v1.
- ~~¿Se refuerzan todas las FKs con `(mancomunidad_id, id)` o solo las relaciones más expuestas?~~ **Resuelto: no; FKs simples y validación de la misma mancomunidad en el servicio, con tests de aislamiento.**
- ¿Se permite impersonación de soporte desde plataforma? No en la v1: el soporte administra cuentas, no datos académicos.

## 11. Integración continua y despliegue

> [!warning] Previsto, no ejecutado
> Todavía no hay workflows versionados ni proyectos `backend/` o `frontend/`. Esta sección describe el contrato del pipeline que se creará en la Fase 1 y se completará en la Fase 10.

El repositorio será un monorepo (`backend/`, `frontend/`, `docs/`, `compose.yaml`). El flujo de trabajo y el despliegue se automatizarán con **GitHub Actions** sobre la rama `main` y las etiquetas `v*`.

### 11.1 Pipeline de integración (`ci.yml`)

Está previsto que `.github/workflows/ci.yml` se dispare en cada `push` y `pull request` a `main` y ejecute cuatro jobs en paralelo; todos deberán pasar para que el PR sea fusionable.

1. **Backend** — `./mvnw -B verify` con Java 21: compilación, tests unitarios y de integración con **Testcontainers MySQL** (incluidas las pruebas de aislamiento con dos mancomunidades) y **Checkstyle** ligado a la fase `verify`. El perfil `test` desactivará el indicador de salud de correo (`management.health.mail.enabled=false`): CI no levantará SMTP y, sin él, `/actuator/health` respondería `503`.
2. **Migraciones Flyway** — servicio `mysql:8.4` efímero y `./mvnw flyway:migrate flyway:validate` sobre una base limpia. No se validará contra la base de desarrollo, que tendrá aplicado el seed.
3. **Frontend** — `npm ci`, `npm run format:check` (Prettier), `npm run lint` (ESLint + `angular-eslint`), `npm test -- --watch=false` (Vitest) y `npm run build`.
4. **Imágenes Docker** — construirá `backend/Dockerfile` y `frontend/Dockerfile` sin publicarlas, para validar que el despliegue compila.

El pipeline no publicará artefactos salvo los informes de tests; su objetivo es bloquear regresiones. Tiempo objetivo: menos de 10 minutos.

### 11.2 Pipeline de despliegue (`cd.yml`)

Está previsto que `.github/workflows/cd.yml` se dispare al crear una etiqueta `vX.Y.Z` o manualmente (`workflow_dispatch`). Construirá y publicará las imágenes en GHCR y, si el despliegue está habilitado, actualizará el servidor con Docker Compose.

- Publicará `ghcr.io/<owner>/<repo>-backend` y `ghcr.io/<owner>/<repo>-frontend` con la etiqueta de versión y `latest` (solo en etiquetas), autenticándose con `GITHUB_TOKEN`.
- `compose.prod.yaml` arrancará MySQL, backend y frontend: MySQL y backend no expondrán puerto y el frontend (nginx) publicará el 80 y hará de proxy de `/api` y `/actuator`.
- Las migraciones Flyway se aplicarán al arrancar el backend con el perfil `prod`; no se cargará el seed.
- El despliegue será **opcional**: se activará con la variable `DEPLOY_ENABLED=true` y los secretos `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` y `DEPLOY_PATH`. Tras `docker compose pull` y `up -d`, se comprobará `/actuator/health`.
- El **rollback** será un redeploy de la imagen anterior. Por eso las migraciones deberán ser retrocompatibles; si una no lo es, se añadirá una migración de reversión en el mismo cambio.

### 11.3 Ramas, etiquetas y entornos

| Elemento | Regla |
| --- | --- |
| `main` | Se configurará como protegida: solo se fusionará con PR y con los cuatro checks del CI en verde. La protección se configura en GitHub, no en el repositorio. |
| Ramas de trabajo | `feat/…`, `fix/…`, `docs/…`, con vida corta. |
| Etiquetas | `vX.Y.Z` para releases; dispararán el despliegue a producción. |
| `dev` | Entorno local previsto: MySQL en Docker, Mailpit, Swagger UI activo. |
| `staging` | Previsto para la Fase 10; datos de prueba y SMTP real. |
| `prod` | Solo por etiqueta o acción manual, con `DEPLOY_ENABLED=true`; sin Swagger UI ni datos de demo. |

### 11.4 Secretos y artefactos

- Las credenciales SMTP, las claves JWT (`APP_JWT_PRIVATE_KEY_PATH`, `APP_JWT_PUBLIC_KEY_PATH`), `APP_PURGE_SECRET` y la clave de copia vivirán en **GitHub Secrets** y en el gestor de secretos del servidor. Nunca en el repositorio, en la imagen ni en los logs.
- El pipeline **no imprimirá** secretos: se inyectarán como variables de entorno o ficheros montados en el paso de despliegue.
- Artefactos previstos: JAR del backend, bundle del frontend e imágenes Docker versionadas por commit y etiqueta.
- Las copias de seguridad y el script de exportación por mancomunidad se ejecutarán en el servidor, no en el pipeline.

### 11.5 Reglas de compatibilidad

- Una migración nueva debe aplicarse sobre una base que ya tenga la versión anterior; no se reescribe historia de Flyway.
- El backend nuevo debe funcionar con el esquema anterior durante el despliegue, para no romper el rollback.
- Si un cambio requiere datos de inicialización, se hace en una migración versionada, no en un script suelto.

## 12. Presupuesto de rendimiento

Valores de referencia para dimensionar y probar (detalle en [[Requisitos no funcionales]] REN-06 a REN-10):

- **50 usuarios concurrentes por mancomunidad**, 500 en toda la plataforma.
- **Latencia p95 < 500 ms** en lecturas y **< 1 s** en escrituras, medida desde el navegador.
- **Página por defecto de 20, máximo 100**; sin consultas sin paginar salvo catálogos pequeños.
- **Volumen típico:** 500 alumnos, 50 profesores y 100 asignaturas por mancomunidad; el diseño no debe degradarse hasta 5.000 alumnos y 500 profesores.
- **Bundle inicial del frontend < 500 kB** comprimidos, con carga por ruta.
- Las pruebas de carga se ejecutarán en staging antes de cada release mayor.

[[Stack tecnológico]] · [[Multi-tenencia]] · [[Seguridad y autenticación]] · [[API REST]] · [[Convenciones]] · [[Requisitos no funcionales]] · [[Copias de seguridad y exportación]] · [[Roadmap]] · [[ADR-001 - Stack tecnológico]] · [[ADR-009 - Multi-tenant con mancomunidad e identidad global]] · [[ADR-011 - Recuperación de contraseña y correo transaccional]] · [[ADR-012 - Soporte de cuentas del superadministrador]]
