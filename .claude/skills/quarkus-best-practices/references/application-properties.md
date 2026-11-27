# Plantilla de application.properties

Sustituye `{artifactId}` y los textos. Los prefijos `%dev.`, `%test.` y `%prod.` aplican la propiedad solo en ese perfil.

```properties
# =========================================================
#  Aplicacion
# =========================================================
quarkus.application.name={artifactId}

# =========================================================
#  Base de datos: PostgreSQL + Hibernate ORM con Panache
# =========================================================
quarkus.datasource.db-kind=postgresql

# En dev y test no se define la URL: Dev Services levanta un PostgreSQL
# en un contenedor (necesita Docker Desktop o Podman en marcha).
%dev.quarkus.datasource.devservices.enabled=true
%test.quarkus.datasource.devservices.enabled=true

# En produccion la conexion llega por variables de entorno
%prod.quarkus.datasource.username=${DB_USERNAME}
%prod.quarkus.datasource.password=${DB_PASSWORD}
%prod.quarkus.datasource.jdbc.url=${DB_URL:jdbc:postgresql://localhost:5432/{artifactId}}

# Esquema: se recrea en dev/test y solo se valida en prod
%dev.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
%test.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
%prod.quarkus.hibernate-orm.schema-management.strategy=validate
# Muestra el SQL en consola durante el desarrollo
%dev.quarkus.hibernate-orm.log.sql=true

# =========================================================
#  OpenAPI / Swagger
# =========================================================
# Documento OpenAPI:  http://localhost:8080/q/openapi
# Swagger UI:         http://localhost:8080/q/swagger-ui
quarkus.smallrye-openapi.info-title={artifactId} API
quarkus.smallrye-openapi.info-version=1.0.0
quarkus.smallrye-openapi.info-description=API del curso de Quarkus
# Por defecto Swagger UI solo existe en dev/test; con esto tambien queda en el jar final
quarkus.swagger-ui.always-include=true

# =========================================================
#  Dev Mode (./mvnw quarkus:dev)
# =========================================================
# Live coding y hot reload vienen activos por defecto en dev mode.
# Dev UI: http://localhost:8080/q/dev-ui
quarkus.http.port=8080
```

Notas:

- En versiones de Quarkus anteriores a la 3.22 la propiedad del esquema se llamaba `quarkus.hibernate-orm.database.generation`. Con 3.40+ usa `schema-management.strategy`.
- Si el usuario tiene su propio PostgreSQL local y no quiere Docker, pon en `%dev.` la `jdbc.url`, `username` y `password`; Dev Services se desactiva solo al haber URL.
- Para datos de ejemplo en dev, crea `src/main/resources/import.sql`; Hibernate lo carga con `drop-and-create`.
