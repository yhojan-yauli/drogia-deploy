# DrogIA — Sistema de Gestión Integral con IA

README técnico del sistema, con énfasis en el **backend** y en los intentos de
despliegue en **Oracle Cloud** y **AWS** que finalmente se descartaron.

---

## 1. Descripción general

DrogIA es un sistema web de gestión para una empresa importadora/distribuidora.
Cubre el flujo completo: clientes, productos, cotizaciones, ventas, inventario,
compras, despachos y correos, con ingesta de correo por IMAP y clasificación
asistida por IA (Gemini).

El sistema se ejecuta **100% en local** con Docker Compose:

- **Frontend:** React 19 + Vite, servido por Nginx.
- **Backend:** Spring Boot 4.1.1 sobre Java 21.
- **Base de datos:** MySQL 8.4.

Solo se publica el puerto **80** (Nginx). El backend (`8080`) y MySQL (`3306`)
quedan en la red interna de Docker.

---

## 2. Arquitectura

Navegador
│  http://localhost  o  http://<IP-LAN>
▼
Nginx (drogia-frontend:80)
├── /            → archivos estáticos de React (SPA)
└── /api/...     → proxy a http://backend:8080
│
▼
Spring Boot (drogia-backend:8080)
│  JDBC
▼
MySQL 8.4 (drogia-mysql:3306)

### Componentes

| Componente | Imagen | Puerto interno | Publicado | Función |
|---|---|---|---|---|
| `drogia-frontend` | `drogia-frontend:local` | 80 | **Sí (`80:80`)** | Sirve React y hace proxy de `/api` |
| `drogia-backend` | `drogia-backend:local` | 8080 | No | API REST, lógica y seguridad |
| `drogia-mysql` | `mysql:8.4` | 3306 | No | Base de datos `drogia123` |

### Red y persistencia

- Red interna: `drogia_net` (bridge). Los servicios se resuelven por nombre
  (`mysql`, `backend`, `frontend`).
- Volúmenes: `mysql_data`, `backend_storage`, `backend_logs`.
- `docker compose down` conserva los datos; `docker compose down -v` los borra.

---

## 3. Backend

### 3.1 Stack técnico

| Tecnología | Versión / uso |
|---|---|
| Java | 21 (toolchain del proyecto) |
| Spring Boot | 4.1.1 |
| Gradle | 9.7.1 (wrapper) |
| Spring Web MVC | API REST |
| Spring Data JPA + Hibernate | Persistencia |
| Spring Security | Autenticación/autorización |
| OAuth2 JOSE (Nimbus) | JWT HS256 |
| Bean Validation | Validación de DTOs |
| Jackson | JSON y fechas (`jsr310`) |
| Lombok | Reducción de boilerplate |
| MySQL Connector/J | Driver JDBC |
| Spring Mail | IMAP de Gmail |
| H2 | Solo para tests |

### 3.2 Estructura por módulos

backend/src/main/java/com/drogia/
├── config/        SecurityConfig, DataSeeder
├── security/      JwtService, JwtAuthenticationFilter, UserDetailsService
├── shared/        enums, utilidades
└── modules/
├── auth/
├── usuarios/
├── clientes/
├── proveedores/
├── productos/
├── cotizaciones/
├── ventas/
├── inventario/
├── solicitudesCompra/
├── ordenesCompra/
├── pedidosAlmacen/
├── despachos/
├── correos/
└── casos/

Cada módulo sigue capas:

modulo/
├── controller/   endpoints REST
├── service/      lógica de negocio
├── repository/   Spring Data JPA
├── entity/       tablas
├── dto/          entrada/salida
└── policy/       permisos por rol

### 3.3 Módulos y responsabilidad

| Módulo | Prefijo API | Responsabilidad |
|---|---|---|
| auth | `/api/auth` | Login y emisión de JWT |
| usuarios | `/api/usuarios` | Gestión de usuarios y roles |
| clientes | `/api/clientes` | Cartera de clientes |
| proveedores | `/api/proveedores` | Proveedores |
| productos | `/api/productos` | Catálogo, precios y stock |
| cotizaciones | `/api/cotizaciones` | Propuestas y PDF |
| ventas | `/api/ventas` | Registro de ventas |
| inventario | `/api/inventario` | Stock y movimientos |
| solicitudes-compra | `/api/solicitudes-compra` | Solicitudes internas |
| ordenes-compra | `/api/ordenes-compra` | Órdenes a proveedores |
| pedidos-almacen | `/api/pedidos-almacen` | Pedidos de almacén |
| despachos | `/api/despachos` | Despachos y entregas |
| correos | `/api/correos` | Ingesta IMAP y adjuntos |
| casos | `/api/casos` | Casos generados desde correos |

### 3.4 Seguridad

- **JWT stateless** firmado con HS256. El secreto debe tener **≥ 32 bytes**.
- **BCrypt** para contraseñas.
- Roles internos: `ADMINISTRACION`, `VENTAS`, `COMPRAS`, `ALMACEN`.
- `JwtAuthenticationFilter` valida el token en cada petición y carga el rol.
- `SecurityConfig` aplica reglas por rol, distinguiendo lectura y escritura.
- Único endpoint público: `POST /api/auth/login`.
- Errores: **401** si no hay token válido, **403** si el rol no alcanza.
- CORS configurable con `APP_CORS_ALLOWED_ORIGINS` (`*` en local).

Matriz de permisos (resumen):

| Módulo | Admin | Vendedor | Comprador | Almacenero |
|---|:---:|:---:|:---:|:---:|
| Dashboard | ✅ | ✅ | ✅ | ✅ |
| Cotizaciones | ✅ | ✅ | — | — |
| Clientes | ✅ | ✅ | — | — |
| Usuarios | ✅ | — | — | — |
| Ventas | ✅ | ✅ | — | — |
| Ventas/Compras | ✅ | ✅ | ✅ | ✅ |
| Correos | ✅ | ✅ | ✅ | — |
| Productos | ✅ | — | — | — |
| Inventario | ✅ | — | — | ✅ |
| Proveedores | ✅ | — | ✅ | — |
| Órdenes de compra | ✅ | — | ✅ | ✅ |
| Despachos | ✅ | — | — | ✅ |

### 3.5 Configuración

El backend lee todo desde variables de entorno (`application.properties`):

| Variable | Función | Default |
|---|---|---|
| `SPRING_DATASOURCE_URL` | URL JDBC | `jdbc:mysql://mysql:3306/drogia123...` |
| `SPRING_DATASOURCE_USERNAME` | Usuario de app | `drogia` |
| `SPRING_DATASOURCE_PASSWORD` | Password de app | — (obligatoria) |
| `JWT_SECRET` | Firma JWT | — (obligatoria) |
| `JWT_EXPIRATION_MS` | Duración del token | `3600000` (1 h) |
| `APP_CORS_ALLOWED_ORIGINS` | Orígenes CORS | `*` |
| `APP_SEED_ENABLED` | Datos demo | `true` |
| `GMAIL_USER` / `GMAIL_APP_PASSWORD` | IMAP | vacío |
| `GMAIL_INGESTA_ENABLED` | Activa lectura | `false` |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | IA | vacío / `gemini-3.5-flash` |
| `STORAGE_BASE_PATH` | Adjuntos | `/app/storage` |
| `TZ` | Zona horaria | `America/Lima` |

`spring.jpa.hibernate.ddl-auto=update` crea/actualiza las tablas al arrancar.
`server.forward-headers-strategy=framework` respeta `X-Forwarded-*` de Nginx.

### 3.6 Datos iniciales (`DataSeeder`)

Se ejecuta si `APP_SEED_ENABLED=true` y es idempotente.

Usuarios:

| Usuario | Contraseña | Rol |
|---|---|---|
| `admin` | `123456` | ADMINISTRACION |
| `vendedor` | `123456` | VENTAS |
| `comprador` | `123456` | COMPRAS |
| `almacenero` | `123456` | ALMACEN |
| `admin_test` | `Admin2026` | ADMINISTRACION |
| `ventas_test` | `Ventas2026` | VENTAS |
| `compras_test` | `Compras2026` | COMPRAS |
| `almacen_test` | `Almacen2026` | ALMACEN |

También crea 3 clientes, 3 proveedores y 5 productos de ejemplo.

### 3.7 Build y ejecución del backend

Con Gradle (sin Docker):

```bash
cd backend
./gradlew bootRun        # Linux/macOS
gradlew.bat bootRun      # Windows
./gradlew clean bootJar  # genera build/libs/*.jar
Con Docker:
docker compose up -d --build backend
docker compose logs -f backend
El Dockerfile es multi-stage: compila con JDK 21 y ejecuta con JRE 21,
con usuario no root, JAVA_OPTS y healthcheck propio.
4. Despliegue local
cd C:\Users\USUARIO\Downloads\drogia-deploy
docker compose up -d --build
docker compose ps
Abrir http://localhost y entrar con admin / 123456.
Exposición en LAN:
ipconfig
# Regla de firewall (PowerShell admin)
New-NetFirewallRule -DisplayName "DrogIA HTTP 80" -Direction Inbound ^
  -Protocol TCP -LocalPort 80 -Action Allow -Profile Private
Desde el celular: http://<IP-LAN>.
5. Intentos de despliegue en la nube
El objetivo inicial era desplegar el stack fuera de la laptop para tener una URL
pública. Se intentaron dos proveedores y ambos se descartaron. No quedó
ningún recurso creado ni costo pendiente.
5.1 Oracle Cloud
Aspecto	Detalle
Objetivo	VM Always Free para ejecutar Docker Compose
Región	sa-santiago-1
Resultado	Sin capacidad de cómputo disponible
Error observado	Out of host capacity al intentar crear la instancia
Consecuencia	No se pudo obtener la VM; se abandonó Oracle
Qué significó: la cuenta y la región existían, pero no había hosts
disponibles para la instancia gratuita. Es un problema recurrente del free tier
en regiones con alta demanda. No era un problema de configuración del proyecto.
5.2 AWS
Aspecto	Detalle
Cuenta	954034576195 (cuenta de laboratorio temporal)
Rol	AccountFullAccessRole
Identidad	aws sts get-caller-identity funcionó
Bloqueo principal	SCP p-a8f7fq6l de la organización
Consecuencia	Servicios de cómputo denegados; no se creó nada
Diagnóstico realizado:
Comando	Resultado
aws sts get-caller-identity	OK
aws ec2 describe-instances	Denegado por SCP (ec2:Describe*)
aws lightsail get-instances	OK (solo lectura; no se creó nada)
aws apprunner list-services	Denegado
aws ecs list-clusters	Denegado
aws amplify list-apps	Denegado
aws s3 ls	OK
Qué significó: el rol tenía amplios permisos, pero la Service Control
Policy de la organización bloquea EC2 y los servicios de cómputo. Lightsail
solo permitía lectura; no se podía crear una instancia. S3 funcionaba, pero no
sirve para ejecutar un backend con MySQL y Docker.
5.3 Conclusión de los intentos en nube
1. Oracle: límite de capacidad del free tier, no del proyecto.
2. AWS: límite de la organización (SCP), no del rol ni del código.
3. No se creó ningún recurso en ninguno de los dos: no hay nada que borrar
ni cargos pendientes.
4. La cuenta AWS era de laboratorio temporal; no debe usarse para producción.
5. Decisión: mantener el despliegue local con Docker Compose como
entorno canónico y dejar la nube para una etapa posterior, con una cuenta
propia y permisos verificados antes de diseñar la arquitectura.
6. Lecciones aprendidas
1. Validar permisos antes de diseñar la nube. Un SCP puede anular incluso
un rol con permisos amplios.
2. El free tier no garantiza capacidad. Oracle puede no tener hosts
disponibles en la región elegida.
3. No confundir “la consola abre” con “puedo crear recursos”. Lightsail
permitía listar, pero no crear.
4. Docker Compose da portabilidad. El mismo stack corre en local y podría
correr en cualquier VM con Docker.
5. Los secretos van en .env. Nunca en la imagen ni en Git.
7. Estado actual
- Stack local funcional: MySQL + backend + frontend.
- Login verificado con admin / 123456.
- Solo el puerto 80 está publicado.
- Sin recursos en nube y sin costos pendientes.
- Credenciales de Gmail/Gemini/JWT deben rotarse antes de publicar.
8. Próximos pasos
1. Rotar credenciales expuestas.
2. Añadir HTTPS (Cloudflare Tunnel o reverse proxy con certificados).
3. Backups automáticos de mysql_data y backend_storage.
4. Migraciones formales (Flyway/Liquibase) en lugar de ddl-auto=update.
5. CI/CD para construir imágenes versionadas.
6. Reintentar la nube con una cuenta propia y permisos verificados.
9. Anexos
Variables de entorno (.env.example)
MYSQL_ROOT_PASSWORD=cambia_este_root_password
MYSQL_DATABASE=drogia123
MYSQL_USER=drogia
MYSQL_PASSWORD=cambia_este_password_de_app

JWT_SECRET=cambia_este_secreto_largo_y_aleatorio
JWT_EXPIRATION_MS=3600000
APP_CORS_ALLOWED_ORIGINS=*
APP_SEED_ENABLED=true

GMAIL_USER=
GMAIL_APP_PASSWORD=
GMAIL_INGESTA_ENABLED=false
GEMINI_API_KEY=
GEMINI_MODEL=gemini-3.5-flash

TZ=America/Lima
Comandos útiles
docker compose ps
docker compose logs -f backend
docker compose up -d --build backend
docker compose stop
docker compose down
Repositorio
https://github.com/yhojan-yauli/drogia-deploy

---
