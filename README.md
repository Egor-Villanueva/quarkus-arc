# 02-quarkus-arc

Lección 02 del curso de Quarkus: una API REST en Java con arquitectura por capas (controllers, services, repositories y models), persistencia con Hibernate ORM Panache y PostgreSQL, y un skill de Claude Code que genera el proyecto y sus recursos siguiendo estas convenciones.

## Stack

| | |
|---|---|
| Lenguaje | Java 25 |
| Framework | [Quarkus](https://quarkus.io) 3.40 LTS |
| Build | Maven con Maven Wrapper (`mvnw`, `mvnw.cmd`) |
| Packaging | `jar` |
| Configuración | `src/main/resources/application.properties` |
| Persistencia | Hibernate ORM con Panache + PostgreSQL |
| Documentación API | SmallRye OpenAPI + Swagger UI |

Extensiones: `quarkus-rest-jackson`, `quarkus-arc`, `quarkus-hibernate-validator`, `quarkus-smallrye-openapi`, `quarkus-hibernate-orm-panache`, `quarkus-jdbc-postgresql`.

## Requisitos

- JDK 25 o superior
- Docker Desktop o Podman en marcha: en modo dev y en los tests, Quarkus levanta PostgreSQL automáticamente con Dev Services
- No hace falta instalar Maven, porque el proyecto trae el wrapper

## Arrancar en local

```bash
./mvnw quarkus:dev        # Linux / macOS
mvnw.cmd quarkus:dev      # Windows
```

El modo dev incluye live coding y hot reload: los cambios se aplican al guardar y hacer la siguiente petición.

| URL | Qué es |
|---|---|
| http://localhost:8080/q/dev-ui | Dev UI |
| http://localhost:8080/q/swagger-ui | Swagger UI |
| http://localhost:8080/q/openapi | Documento OpenAPI |

En la consola del modo dev: `r` relanza los tests, `s` reinicia y `h` muestra la ayuda.

## Otros comandos

```bash
./mvnw test               # tests
./mvnw package            # jar en target/quarkus-app/
java -jar target/quarkus-app/quarkus-run.jar
```

En producción, la conexión a la base de datos se configura con las variables de entorno `DB_URL`, `DB_USERNAME` y `DB_PASSWORD`.

## Arquitectura

- **groupId:** `com.andres.course.claude.quarkus`
- **artifactId:** `02-quarkus-arc`
- **Paquete base:** `com.andres.course.claude.quarkus.quarkusarc.app`

```
src/main/java/com/andres/course/claude/quarkus/quarkusarc/app/
├── controllers/    # endpoints REST: validan la entrada, delegan al service y devuelven DTO
├── services/       # lógica de negocio y transacciones; convierten entidad <-> DTO
├── repositories/   # acceso a datos con PanacheRepository
├── models/         # entidades JPA
│   └── dto/        # DTOs como record (el mismo para request y response)
└── mappers/        # conversión explícita entidad -> DTO y DTO -> entidad
```

Reglas principales:

- Los controllers nunca exponen entidades: siempre devuelven DTOs.
- Los DTOs son `record` y no incluyen campos sensibles ni de auditoría (`password`, `createdAt`, `updatedAt`).
- Solo los services usan los repositorios y los mappers.

## Skill de Claude Code

El proyecto incluye el skill [`quarkus-best-practices`](.claude/skills/quarkus-best-practices/SKILL.md). Claude Code lo usa cuando pides crear una API básica de Quarkus, o cuando pides crear o modificar un entity, repository, service, controller, DTO o mapper. Ejemplos:

> Crea una API básica de Quarkus para gestionar productos

> Agrega el campo `stock` a la entidad Producto

Las reglas de activación están en [`CLAUDE.md`](CLAUDE.md).
