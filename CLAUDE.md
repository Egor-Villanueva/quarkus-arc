# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`02-quarkus-arc` es la leccion 02 del curso de Quarkus. Todavia no hay codigo: el proyecto se genera con el skill `quarkus-best-practices`. Los comentarios de codigo y de configuracion se escriben en espanol.

## Available skills

- `quarkus-best-practices` (`.claude/skills/quarkus-best-practices/`): crea el proyecto Quarkus con code.quarkus.io (Java 25, Maven + wrapper, packaging jar, Quarkus 3.40 LTS o superior, `application.properties`) y genera entity, repository, service, controller, DTO (record) y mapper siguiendo la arquitectura por capas, con Hibernate ORM Panache y PostgreSQL.

## Skill trigger rules

- Usa `quarkus-best-practices` cuando el usuario pida crear una API basica o un proyecto Quarkus.
- Usa `quarkus-best-practices` cuando el usuario pida crear, agregar o modificar un entity, repository, service, controller, DTO o mapper de Quarkus.
- Para arrancar la aplicacion en local usa siempre `./mvnw quarkus:dev` (en Windows `mvnw.cmd quarkus:dev`).

## Commands

- Dev mode con live coding, hot reload y Dev UI (http://localhost:8080/q/dev-ui): `./mvnw quarkus:dev`
- Tests: `./mvnw test`
- Empaquetar (jar en `target/quarkus-app/`): `./mvnw package`

Con PostgreSQL, dev mode y los tests usan Dev Services, asi que Docker Desktop tiene que estar en marcha.

## Architecture

- groupId `com.andres.course.claude.quarkus`, artifactId `02-quarkus-arc`
- Paquete base `com.andres.course.claude.quarkus.quarkusarc.app` con `controllers`, `services`, `repositories`, `models` (entidades), `models/dto` (records) y `mappers`.
