# NexaLearn — AI Learning Platform

Plataforma móvil de formación en Inteligencia Artificial, orientada a facilitar el aprendizaje y promover el uso efectivo de herramientas de IA en empresas y organizaciones.

> **Importante:** NexaLearn es una plataforma para aprender sobre Inteligencia Artificial. La aplicación no incorpora ni ejecuta modelos de IA como parte de sus funcionalidades actuales.

Este repositorio contiene el MVP académico de NexaLearn: una aplicación Android conectada a un backend REST desarrollado con Spring Boot y una base de datos PostgreSQL.

---

## Tabla de contenido

- [Descripción](#descripción)
- [Objetivo del proyecto](#objetivo-del-proyecto)
- [Estado del MVP](#estado-del-mvp)
- [Funcionalidades implementadas](#funcionalidades-implementadas)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Configuración del entorno](#configuración-del-entorno)
- [Ejecución local](#ejecución-local)
- [Configuración Android–Backend](#configuración-androidbackend)
- [Pruebas](#pruebas)
- [Seguridad y autorización](#seguridad-y-autorización)
- [Alcance y consideraciones](#alcance-y-consideraciones)

---

## Descripción

NexaLearn es una aplicación móvil educativa cuyo propósito es ofrecer un entorno para consultar cursos y contenidos de formación relacionados con Inteligencia Artificial, realizar actividades académicas y hacer seguimiento del aprendizaje.

La solución está organizada en tres componentes principales:

1. **Aplicación móvil Android:** interfaz desde la que los usuarios interactúan con la plataforma.
2. **Backend REST:** concentra las reglas de negocio, expone los endpoints y coordina la persistencia.
3. **Base de datos PostgreSQL:** almacena usuarios, cursos, módulos, actividades y demás información de la plataforma.

## Objetivo del proyecto

Facilitar procesos de formación en Inteligencia Artificial y apoyar la optimización del uso de herramientas de IA en empresas y organizaciones mediante una plataforma de aprendizaje.

El enfoque del MVP es la gestión de la experiencia educativa: usuarios, cursos, contenidos, actividades, calificaciones, progreso y recursos. **No se debe interpretar como un producto que genere respuestas mediante IA o que entrene/ejecute modelos de Machine Learning.**

---

## Estado del proyecto

El proyecto presenta una solución cliente-servidor con:

- Aplicación Android desarrollada en Java.
- Backend REST con Java 21 y Spring Boot.
- Persistencia relacional mediante PostgreSQL, Spring Data JPA e Hibernate.
- Comunicación Android–Backend mediante Retrofit y OkHttp.
- Autenticación de usuarios y gestión de roles y permisos.
- Módulos académicos para cursos, contenidos, actividades, entregas, calificaciones y progreso.
- Funcionalidades complementarias como notificaciones, foros, certificados, reclamos, recursos y espacios educativos.

El repositorio contiene la implementación de los módulos descritos. Su comportamiento debe validarse en el entorno de ejecución con una base de datos y usuarios de prueba.

## Funcionalidades implementadas en el código

### Usuarios y acceso
- Registro de usuarios.
- Inicio de sesión.
- Solicitud y restablecimiento de contraseña.
- Consulta y búsqueda de usuarios.
- Cambio de rol.
- Gestión de permisos adicionales y consulta de permisos efectivos.

### Formación y cursos
- Consulta, búsqueda y gestión de cursos.
- Asignación de docentes.
- Gestión de módulos.
- Consulta de contenidos asociados a usuarios y cursos.
- Inscripción y cancelación de inscripción.

### Actividades y evaluación
- Creación, consulta, actualización y eliminación de actividades.
- Registro y consulta de entregas.
- Registro y consulta de calificaciones.
- Consulta de estudiantes asociados a cursos.

### Seguimiento del aprendizaje
- Registro de progreso por módulo.
- Consulta del progreso por curso.
- Resumen de cursos y progreso del usuario.

### Funcionalidades complementarias
- Foros por curso.
- Notificaciones y marcado de notificaciones como leídas.
- Emisión, consulta y verificación de certificados.
- Gestión de recursos y descarga de recursos.
- Reclamos y respuestas.
- Reportes de resumen.
- Consulta de espacios educativos y funcionalidades relacionadas con geolocalización.

---

## Arquitectura

La solución utiliza una arquitectura cliente-servidor. Android consume la API REST; el backend organiza las responsabilidades por capas y accede a PostgreSQL mediante JPA/Hibernate.

```text
┌────────────────────────────────────────────┐
│              ANDROID MOBILE APP            │
│                                            │
│          Java · Android SDK                │
│                                            │
│       Activities · DTOs · Adapters          │
│                    │                       │
│             Retrofit / OkHttp              │
└────────────────────┬───────────────────────┘
                     │ HTTP / JSON
                     ▼
┌────────────────────────────────────────────┐
│                BACKEND REST                │
│                                            │
│                 Spring Boot                │
│                                            │
│  Controllers → Services → Repositories     │
│                    │                       │
│          Autorización y reglas             │
└────────────────────┬───────────────────────┘
                     │ JPA / Hibernate
                     ▼
┌────────────────────────────────────────────┐
│                 PostgreSQL                 │
│                                            │
│ Usuarios · Cursos · Módulos · Actividades  │
│ Calificaciones · Progreso · Recursos       │
└────────────────────────────────────────────┘
```

### Backend por capas

| Capa | Responsabilidad |
|---|---|
| `controller` | Recibir solicitudes HTTP y devolver respuestas. |
| `service` | Ejecutar reglas de negocio, validaciones y coordinación de operaciones. |
| `repository` | Acceder a los datos mediante Spring Data JPA. |
| `model` | Representar las entidades del dominio. |
| `dto` | Definir los datos de entrada y salida de la API. |
| `config` | Contener configuración transversal, como el codificador de contraseñas. |
| `exception` | Gestionar excepciones y respuestas de error. |

### Android

La aplicación móvil está organizada alrededor de Activities, DTOs, adaptadores y componentes de red. Retrofit define la comunicación con la API y OkHttp gestiona las solicitudes HTTP.

### Nginx en el entorno de pruebas

Durante el desarrollo también se realizaron pruebas de arquitectura y comunicación con Nginx junto al backend Spring Boot, incluyendo escenarios de alternancia/hibernación de puertos. La configuración de Nginx utilizada en esas pruebas no está incluida en este paquete; por tanto, el diagrama anterior representa los componentes de aplicación que sí están presentes en el repositorio y no una configuración de despliegue reproducible de Nginx.

---

## Tecnologías

### Aplicación móvil

| Tecnología | Uso |
|---|---|
| Java | Desarrollo de la aplicación Android. |
| Android SDK | Componentes y ejecución móvil. |
| Retrofit | Consumo de la API REST. |
| Gson | Conversión de JSON. |
| OkHttp | Comunicación HTTP y logging. |
| Material Components | Componentes de interfaz. |
| Google Play Services Location | Funcionalidades de ubicación. |

### Backend

| Tecnología | Uso |
|---|---|
| Java 21 | Lenguaje del backend. |
| Spring Boot 4.1.1 | Framework de aplicación. |
| Spring WebMVC | Endpoints REST. |
| Spring Data JPA | Persistencia y repositorios. |
| Hibernate | Mapeo objeto-relacional. |
| Jakarta Validation | Validación de datos de entrada. |
| BCrypt (Spring Security Crypto) | Hash y verificación de contraseñas. |
| ZXing | Generación/lectura de códigos relacionados con certificados. |
| Apache PDFBox | Generación o manipulación de documentos PDF. |

### Persistencia y herramientas

- PostgreSQL.
- Maven Wrapper.
- Gradle.
- Android Studio.
- IntelliJ IDEA.
- Postman.
- Git y GitHub.
- Nginx (utilizado en pruebas de arquitectura; su configuración no está incluida en esta versión del proyecto).

---

## Estructura del repositorio

```text
AI-Learning-Platfform-DESARROLLO/
│
├── backend-api/
│   └── ai-learning-api/
│       ├── src/main/java/co/edu/unipiloto/ailearning/api/
│       │   ├── config/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── exception/
│       │   ├── model/
│       │   ├── repository/
│       │   └── service/
│       ├── src/main/resources/
│       │   └── application.properties
│       ├── .env.example
│       ├── mvnw
│       └── pom.xml
│
├── mobile-app/
│   └── AILearningMobile/
│       ├── app/
│       │   └── src/main/
│       │       ├── java/co/edu/unipiloto/ailearningmobile/
│       │       └── res/
│       ├── gradle/
│       └── build.gradle.kts
│
├── database/
│   └── schema.sql
│
└── README.md
```

---

## Configuración del entorno

### Requisitos

- JDK 21 para el backend.
- Maven Wrapper incluido en el proyecto.
- PostgreSQL.
- Android Studio y Android SDK para la aplicación móvil.
- Gradle Wrapper incluido en el proyecto Android.
- Un emulador Android o dispositivo físico.

### 1. Base de datos

Crear una base de datos PostgreSQL llamada:

```sql
CREATE DATABASE ai_learning;
```

El archivo `database/schema.sql` contiene consultas y sentencias SQL de apoyo del proyecto. El backend tiene configurado Hibernate con `ddl-auto=update`, por lo que el esquema también se actualiza desde las entidades al iniciar la aplicación.

### 2. Variables de entorno del backend

El archivo `application.properties` utiliza la variable `DB_PASSWORD`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/ai_learning
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8080
spring.config.import=optional:file:.env[.properties]
```

En la carpeta `backend-api/ai-learning-api`, crear un archivo `.env` a partir de `.env.example`:

```properties
DB_PASSWORD=tu_password_local
```

No subir el archivo `.env` ni credenciales reales al repositorio.

### 3. Ejecutar el backend

Desde la carpeta `backend-api/ai-learning-api`:

**Windows:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

El backend utiliza el puerto `8080`:

```text
http://localhost:8080
```

---

## Configuración Android–Backend

La URL base de la API se configura mediante `API_BASE_URL` en el archivo `local.properties` del proyecto Android.

En `mobile-app/AILearningMobile`, crear o editar:

```properties
API_BASE_URL=http://10.0.2.2:8080/
```

`10.0.2.2` permite que el emulador Android acceda al `localhost` de la máquina anfitriona.

Para un dispositivo físico, utilizar la dirección IP local del equipo que ejecuta el backend, siempre que ambos estén en la misma red y el firewall permita la conexión.

Si el entorno de pruebas utiliza `adb reverse`, se puede redirigir el puerto:

```bash
adb reverse tcp:8080 tcp:8080
```

En ese escenario, la URL correspondiente puede configurarse como:

```properties
API_BASE_URL=http://127.0.0.1:8080/
```

La URL debe terminar en `/` para mantener la composición esperada de las rutas de Retrofit.

### Ejecutar Android

1. Abrir `mobile-app/AILearningMobile` en Android Studio.
2. Esperar la sincronización de Gradle.
3. Configurar `API_BASE_URL` en `local.properties`.
4. Iniciar el backend y verificar la conexión con PostgreSQL.
5. Iniciar un emulador o conectar un dispositivo.
6. Ejecutar la configuración `app`.

---

## API REST

Los controladores del backend exponen endpoints agrupados por recurso. Entre los grupos presentes en el código se encuentran:

| Recurso | Ruta base | Operaciones representativas |
|---|---|---|
| Autenticación | `/api/auth` | Registro, login y recuperación de contraseña. |
| Usuarios | `/api/usuarios` | Consulta, búsqueda, cambio de rol y eliminación. |
| Permisos | `/api/usuarios` | Concesión, consulta y revocación de permisos adicionales. |
| Cursos | `/api/cursos` | Consulta, búsqueda, creación, actualización y eliminación. |
| Módulos | `/api/modulos` | Consulta y gestión de módulos. |
| Actividades | `/api/actividades` | Creación, consulta, actualización y eliminación. |
| Entregas | `/api/entregas` | Registro y consulta de entregas. |
| Calificaciones | `/api/calificaciones` | Registro y consulta de calificaciones. |
| Inscripciones | `/api/inscripciones` | Inscripción, consulta y cancelación. |
| Progreso | `/api/progreso` | Registro y consulta de progreso académico. |
| Contenidos | `/api/contenidos` | Consulta de contenidos por usuario y curso. |
| Recursos | `/api/recursos` | Consulta, gestión y descarga de recursos. |
| Certificados | `/api/certificados` | Emisión, consulta y verificación. |
| Foros | `/api/foros` | Creación y consulta de mensajes por curso. |
| Notificaciones | `/api/notificaciones` | Consulta y marcado como leído. |
| Reclamos | `/api/reclamos` | Registro, consulta y respuesta. |
| Reportes | `/api/reportes` | Consulta de resumen. |
| Espacios educativos | `/api/espacios-educativos` | Consulta de espacios y espacios cercanos. |
| Geolocalización | `/api/geolocalizacion` | Consulta de información de ubicación. |

Los métodos y parámetros específicos se encuentran en las clases del paquete `controller`. Para validar el comportamiento de cada endpoint, se recomienda utilizar Postman con una base de datos preparada para pruebas.

### Ejemplos de endpoints

Registro:

```http
POST /api/auth/register
```

Inicio de sesión:

```http
POST /api/auth/login
```

Consultar cursos:

```http
GET /api/cursos
```

Consultar actividades de un curso:

```http
GET /api/actividades/curso/{cursoId}
```

Crear una actividad:

```http
POST /api/actividades/curso/{cursoId}?actorId={actorId}
```

---

## Pruebas

Durante el desarrollo se utilizaron Postman para validar endpoints y flujos del backend, y pruebas de carga para observar el comportamiento del sistema bajo solicitudes concurrentes. También se realizaron pruebas de integración y ejecución desde el emulador Android.

Durante la validación funcional se revisaron flujos de autorización, administración de usuarios y gestión de actividades, incluyendo respuestas de acceso permitido y denegado.

**Nota:** los resultados de pruebas de carga no se cuantifican en este README porque este paquete no incluye métricas, scripts ni un reporte de resultados de rendimiento. No se deben interpretar como benchmarks reproducibles.

---

## Seguridad y autorización

### Contraseñas

El backend utiliza BCrypt para generar y verificar hashes de contraseñas. Las contraseñas no deben almacenarse como texto plano.

### Roles y permisos

La arquitectura separa roles y permisos:

- `Rol` define perfiles como `ESTUDIANTE`, `DOCENTE`, `ADMIN` y `SUPERADMIN`.
- `Permiso` representa acciones que el sistema puede autorizar.
- `UsuarioPermiso` almacena permisos adicionales asignados a usuarios.
- `RolPermisosService` define los permisos base por rol.
- `AutorizacionService` calcula los permisos efectivos y comprueba el acceso.
- `AccesoDenegadoException` y `GlobalExceptionHandler` permiten responder con `403 Forbidden` ante accesos denegados.

Los permisos efectivos combinan los permisos base del rol con los permisos adicionales del usuario. El rol `SUPERADMIN` tiene acceso completo según la lógica implementada.

### Configuración sensible

- Mantener las credenciales en variables de entorno o archivos locales ignorados por Git.
- No publicar `.env`, contraseñas ni datos personales de prueba.
- Revisar `application.properties` antes de publicar cambios.

---

## Alcance y consideraciones

- NexaLearn es una plataforma educativa sobre Inteligencia Artificial; no incorpora modelos de IA en el MVP descrito.
- El repositorio contiene el código de funcionalidades de distintos módulos. Su estado operativo debe verificarse ejecutando la aplicación y sus pruebas.
- La configuración de Nginx utilizada durante pruebas externas no está incluida en este paquete.
- `database/schema.sql` contiene consultas y datos de apoyo de desarrollo; revisar el archivo antes de ejecutarlo en una base de datos distinta a la de pruebas.
- La configuración actual de Hibernate utiliza `ddl-auto=update`, adecuada para el entorno de desarrollo descrito, pero debe revisarse antes de un despliegue productivo.

---

## Equipo y contexto

Proyecto académico desarrollado en el contexto de Ingeniería de Sistemas en la **Universidad Piloto de Colombia**.
