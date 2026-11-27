---
name: quarkus-best-practices
description: Genera y mantiene proyectos Quarkus con arquitectura por capas (controllers, services, repositories, models, DTO record y Mapper) usando code.quarkus.io, Java 25, Maven, Panache y PostgreSQL. Usalo siempre que el usuario pida crear una API basica o un proyecto Quarkus, o crear, agregar o modificar un entity, repository, service, controller, DTO o mapper en un proyecto Quarkus, aunque no mencione este skill.
---

# Quarkus best practices

Este skill tiene dos modos:

- **A. Crear proyecto nuevo**: cuando el usuario pide una API basica o un proyecto Quarkus desde cero.
- **B. Agregar o modificar un recurso**: cuando el proyecto ya existe (hay `pom.xml` con `quarkus-maven-plugin`) y el usuario pide un entity, repository, service, controller, DTO o mapper.

Comenta el codigo y la configuracion en espanol, igual que el resto del curso.

## Convenciones fijas

| Parametro | Valor |
|---|---|
| Herramienta de generacion | code.quarkus.io (oficial) |
| Build tool | Maven, con Maven Wrapper (`.mvn/`, `mvnw`, `mvnw.cmd`) |
| Java | 25 (`maven.compiler.release=25`) |
| Quarkus | 3.40.1 LTS o la LTS mas reciente superior (ver paso A1) |
| Packaging | `jar` |
| Configuracion | `src/main/resources/application.properties` (no YAML) |
| groupId | `com.andres.course.claude.quarkus` |
| artifactId | el nombre de la carpeta del workspace, tal cual |
| Paquete base | `com.andres.course.claude.quarkus.{artifactId}.app` (normalizado, ver abajo) |
| Arranque local | `./mvnw quarkus:dev` (en Windows `mvnw.cmd quarkus:dev`) |

**Normalizar `{artifactId}` para el paquete Java.** Un paquete Java no admite guiones ni puede empezar por un digito, y las carpetas del curso suelen llamarse `02-quarkus-arc`. Para el paquete: pasa a minusculas, quita todo lo que no sea letra o digito y elimina los digitos iniciales. Ejemplo: `02-quarkus-arc` -> `com.andres.course.claude.quarkus.quarkusarc.app`. El artifactId del `pom.xml` sigue siendo `02-quarkus-arc`. Si el resultado queda vacio o es ambiguo, pregunta al usuario.

**Extensiones base** (siempre):

- `quarkus-rest-jackson` (Quarkus REST Jackson; trae `quarkus-rest`)
- `quarkus-arc` (CDI)
- `quarkus-hibernate-validator`
- `quarkus-smallrye-openapi` (OpenAPI + Swagger UI)
- `quarkus-hibernate-orm-panache`
- `quarkus-jdbc-postgresql`

Tests: `quarkus-junit` y `rest-assured` en scope `test` (code.quarkus.io los anade solo).

## A. Crear un proyecto nuevo

### A1. Elegir la version de Quarkus

Consulta `https://code.quarkus.io/api/streams` (o la documentacion de quarkus.io). Elige el stream **LTS** mas reciente cuya version sea >= 3.40.1 y que soporte Java 25. A noviembre de 2026 es `io.quarkus.platform:3.40` (3.40.1.2). Si existe un stream mas nuevo que no es LTS (por ejemplo 4.x), no lo uses sin preguntar: el curso pide LTS. Si no hay red, usa `3.40` y dilo.

### A2. Descargar el proyecto desde code.quarkus.io

Construye la URL de descarga (sin codigo de ejemplo, `nc=true`):

```
https://code.quarkus.io/d?S=io.quarkus.platform:3.40&g=com.andres.course.claude.quarkus&a={artifactId}&v=1.0.0-SNAPSHOT&b=MAVEN&j=25&nc=true&e=rest-jackson&e=arc&e=hibernate-validator&e=smallrye-openapi&e=hibernate-orm-panache&e=jdbc-postgresql
```

Descargalo con `curl -L -o proyecto.zip "<url>"` en una carpeta temporal, descomprimelo y **mueve el contenido de la subcarpeta `{artifactId}/` a la raiz del workspace** (incluidos los ocultos `.mvn/`, `.gitignore`, `.dockerignore`). El workspace suele existir ya y estar vacio; si tiene archivos, no sobrescribas nada sin preguntar.

Si code.quarkus.io no responde, usa como alternativa el plugin oficial con los mismos parametros:

```
mvn io.quarkus.platform:quarkus-maven-plugin:<version>:create -DprojectGroupId=com.andres.course.claude.quarkus -DprojectArtifactId={artifactId} -DjavaVersion=25 -DnoCode -Dextensions="rest-jackson,arc,hibernate-validator,smallrye-openapi,hibernate-orm-panache,jdbc-postgresql"
```

### A3. Ajustar el pom.xml

Revisa y corrige:

1. `<maven.compiler.release>25</maven.compiler.release>`.
2. `<packaging>jar</packaging>`. Las versiones recientes del generador ponen `<packaging>quarkus</packaging>`; al cambiarlo a `jar`, el `quarkus-maven-plugin` necesita sus goals explicitos para seguir construyendo la app:
   ```xml
   <plugin>
       <groupId>${quarkus.platform.group-id}</groupId>
       <artifactId>quarkus-maven-plugin</artifactId>
       <version>${quarkus.platform.version}</version>
       <extensions>true</extensions>
       <executions>
           <execution>
               <goals>
                   <goal>build</goal>
                   <goal>generate-code</goal>
                   <goal>generate-code-tests</goal>
                   <goal>native-image-agent</goal>
               </goals>
           </execution>
       </executions>
   </plugin>
   ```
3. Las seis extensiones base estan como dependencias (sin version, las gestiona el BOM).
4. Existe el Maven Wrapper: `.mvn/wrapper/maven-wrapper.properties`, `mvnw` y `mvnw.cmd`. Si falta, generalo con `mvn wrapper:wrapper`. En Linux/macOS asegurate de que `mvnw` es ejecutable (`chmod +x mvnw`).

### A4. Crear la estructura de paquetes

Bajo `src/main/java/<paquete-base-como-ruta>/`:

```
controllers/    -> recursos REST (JAX-RS)
services/       -> logica de negocio
repositories/   -> acceso a datos con Panache
models/         -> entidades JPA
models/dto/     -> DTOs (record)
mappers/        -> conversion explicita entidad <-> DTO
```

Cada paquete lleva un `package-info.java` con una linea que explica su rol, por ejemplo:

```java
/**
 * Services: logica de negocio. Orquestan repositorios y convierten entre entidades y DTO.
 */
package com.andres.course.claude.quarkus.quarkusarc.app.services;
```

Si el usuario pidio una API concreta (ej. "productos"), crea el recurso completo siguiendo la seccion B. Si no pidio ninguna, deja solo los paquetes y no inventes un CRUD.

### A5. application.properties

Usa `references/application-properties.md` como plantilla. Cubre: nombre de la app, datasource PostgreSQL (Dev Services en dev/test, variables de entorno en prod), estrategia de esquema por perfil, OpenAPI/Swagger y Dev UI.

Avisa al usuario de esto: con PostgreSQL y sin `quarkus.datasource.jdbc.url`, Quarkus arranca un contenedor con Dev Services, asi que `./mvnw quarkus:dev` y `@QuarkusTest` necesitan **Docker Desktop (o Podman) en marcha**.

### A6. Dev Mode (live coding, hot reload, Dev UI)

Viene activado por defecto con `quarkus:dev`; no hace falta ninguna dependencia extra. Lo que si debes hacer es documentarlo y usarlo como comando de arranque por defecto:

- `./mvnw quarkus:dev` (Windows: `mvnw.cmd quarkus:dev`): recarga en caliente al guardar y al hacer la siguiente peticion HTTP.
- Dev UI: http://localhost:8080/q/dev-ui
- Swagger UI: http://localhost:8080/q/swagger-ui
- En la consola de dev: `r` relanza tests, `s` reinicia, `h` ayuda.

No uses `java -jar` ni `mvn package` para probar en local salvo que el usuario lo pida.

### A7. CLAUDE.md

Crea `CLAUDE.md` en la raiz si no existe, o anade las secciones si ya existe (sin borrar lo que haya). Debe incluir como minimo:

```markdown
## Available skills

- `quarkus-best-practices` (`.claude/skills/quarkus-best-practices/`): crea el proyecto Quarkus con code.quarkus.io y genera entity, repository, service, controller, DTO y mapper siguiendo la arquitectura por capas.

## Skill trigger rules

- Usa `quarkus-best-practices` cuando el usuario pida crear una API basica o un proyecto Quarkus.
- Usa `quarkus-best-practices` cuando el usuario pida crear, agregar o modificar un entity, repository, service, controller, DTO o mapper.
- Para arrancar la app en local usa siempre `./mvnw quarkus:dev` (Windows: `mvnw.cmd quarkus:dev`).
```

Anade tambien una seccion corta de comandos (dev, test, package) y de arquitectura con el paquete base real.

### A8. Verificar

1. `./mvnw -q compile` debe compilar. Si falla con `release version 25 not supported`, el JDK es antiguo: dilo, no bajes la version de Java sin preguntar.
2. Resume al usuario: version de Quarkus elegida, paquete base, extensiones, como arrancar y las URLs de A6.

## B. Agregar o modificar un recurso (entity, repository, service, controller)

Antes de escribir, lee el `pom.xml` para sacar el paquete base y mira los recursos existentes para seguir su estilo. Las plantillas completas estan en `references/plantillas-capas.md`; leelas cuando generes una capa.

Para un recurso nuevo `Xxx` crea, en este orden:

1. **Entity** `models/Xxx.java`: `@Entity`, extiende `PanacheEntityBase` con `@Id @GeneratedValue(strategy = GenerationType.IDENTITY) public Long id;` (o `PanacheEntity` si el usuario no tiene preferencia). Campos de auditoria `createdAt`/`updatedAt` con `@CreationTimestamp`/`@UpdateTimestamp`. Nombre de tabla en plural y snake_case.
2. **Repository** `repositories/XxxRepository.java`: implementa `PanacheRepository<Xxx>`. Ver nota abajo.
3. **DTO** `models/dto/XxxDto.java`: un `record`, el mismo para request y response.
4. **Mapper** `mappers/XxxMapper.java`: bean `@ApplicationScoped` con `toDto(entity)`, `toEntity(dto)` y `updateEntity(entity, dto)`.
5. **Service** `services/XxxService.java`: `@ApplicationScoped`, inyecta repository y mapper, metodos `@Transactional` para escribir, devuelve siempre DTOs.
6. **Controller** `controllers/XxxController.java`: `@Path("/api/xxxs")`, solo endpoints REST, `@Valid` en el body, delega al service y devuelve DTOs.

Al modificar un recurso existente, cambia todas las capas afectadas a la vez: un campo nuevo en la entidad normalmente implica tocar el DTO, el mapper y quiza las validaciones.

### Reglas por capa (y por que)

- **Controller**: solo HTTP. Valida la entrada (`@Valid`, `@NotNull`, `@Positive` en path params), llama al service y devuelve DTO o `RestResponse<Dto>`. No inyecta repositorios ni toca entidades: asi la API no expone el modelo de base de datos y la logica se puede probar sin HTTP. Devuelve `201 Created` al crear, `204` al borrar, y deja que un `NotFoundException` lanzado por el service se convierta en 404.
- **Service**: toda la logica de negocio y las transacciones (`@Transactional`). Es el unico que orquesta repositorios y el unico que llama al mapper. Lanza `jakarta.ws.rs.NotFoundException` cuando no existe el recurso.
- **Repository**: solo acceso a datos. Consultas propias como metodos por defecto (`find("email", email).firstResultOptional()`). Sin logica de negocio.
- **DTO como record**: inmutable y sin boilerplate. **Excluye campos sensibles o de servidor**: `password`, `created_at`/`createdAt`, `updated_at`/`updatedAt`, `create_at`, `update_at` y similares. El mismo record sirve de request y de response; el `id` va incluido y es `null` al crear. Las anotaciones de Hibernate Validator van en los componentes del record.
- **Mapper**: conversion explicita y legible, escrita a mano (sin MapStruct salvo que el usuario lo pida). `toEntity` nunca copia `id`, `password` ni fechas de auditoria desde el DTO: el id lo genera la BD, la password se gestiona aparte y las fechas las pone Hibernate.

### Nota sobre los repositorios Panache

El curso pide "repositorios como interfaces que extienden PanacheRepository". En Hibernate ORM con Panache, `PanacheRepository<T>` ya es una interfaz, pero Quarkus no genera implementaciones de interfaces: para que CDI pueda inyectarlo hace falta una clase. Por eso el repository es:

```java
@ApplicationScoped
public class ProductoRepository implements PanacheRepository<Producto> {
}
```

Asi se cumple la idea (el contrato y todos los metodos vienen de la interfaz `PanacheRepository`) y la app arranca. Si el usuario insiste en una interfaz pura, explicale que fallaria la inyeccion con `UnsatisfiedResolutionException`.

## Que no hacer

- No uses `application.yaml` ni anadas `quarkus-config-yaml`.
- No cambies a Gradle ni a otra version de Java.
- No pongas logica de negocio en controllers ni devuelvas entidades desde la API.
- No anadas extensiones fuera de la lista base sin decirlo.
