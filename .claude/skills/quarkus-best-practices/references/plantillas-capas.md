# Plantillas por capa

Ejemplo con el recurso `Producto` y el paquete base `com.andres.course.claude.quarkus.quarkusarc.app`. Sustituye nombre, paquete y campos por los del recurso pedido. Si el recurso tiene `password` (ej. `Usuario`), la entidad la guarda pero el DTO y el mapper no.

## Entity: `models/Producto.java`

```java
package com.andres.course.claude.quarkus.quarkusarc.app.models;

import io.quarkus.hibernate.orm.panache.PanacheEntityBase;
import jakarta.persistence.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.math.BigDecimal;
import java.time.LocalDateTime;

/**
 * Entidad JPA que representa un producto en la tabla "productos".
 */
@Entity
@Table(name = "productos")
public class Producto extends PanacheEntityBase {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    public Long id;

    @Column(nullable = false, length = 120)
    public String nombre;

    @Column(length = 500)
    public String descripcion;

    @Column(nullable = false, precision = 12, scale = 2)
    public BigDecimal precio;

    /** Fecha de alta: la pone Hibernate, no viaja en el DTO. */
    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    public LocalDateTime createdAt;

    /** Fecha de ultima modificacion: la pone Hibernate, no viaja en el DTO. */
    @UpdateTimestamp
    @Column(name = "updated_at")
    public LocalDateTime updatedAt;
}
```

## Repository: `repositories/ProductoRepository.java`

```java
package com.andres.course.claude.quarkus.quarkusarc.app.repositories;

import com.andres.course.claude.quarkus.quarkusarc.app.models.Producto;
import io.quarkus.hibernate.orm.panache.PanacheRepository;
import jakarta.enterprise.context.ApplicationScoped;

import java.util.Optional;

/**
 * Acceso a datos de Producto. Los metodos CRUD (findById, listAll, persist, deleteById...)
 * vienen de la interfaz PanacheRepository.
 */
@ApplicationScoped
public class ProductoRepository implements PanacheRepository<Producto> {

    /** Ejemplo de consulta propia. */
    public Optional<Producto> buscarPorNombre(String nombre) {
        return find("nombre", nombre).firstResultOptional();
    }
}
```

## DTO: `models/dto/ProductoDto.java`

```java
package com.andres.course.claude.quarkus.quarkusarc.app.models.dto;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

import java.math.BigDecimal;

/**
 * DTO de Producto, el mismo para request y response.
 * No incluye campos de servidor (createdAt, updatedAt) ni datos sensibles.
 * El id es null al crear.
 */
public record ProductoDto(
        Long id,
        @NotBlank @Size(max = 120) String nombre,
        @Size(max = 500) String descripcion,
        @NotNull @DecimalMin(value = "0.0", inclusive = false) BigDecimal precio
) {
}
```

## Mapper: `mappers/ProductoMapper.java`

```java
package com.andres.course.claude.quarkus.quarkusarc.app.mappers;

import com.andres.course.claude.quarkus.quarkusarc.app.models.Producto;
import com.andres.course.claude.quarkus.quarkusarc.app.models.dto.ProductoDto;
import jakarta.enterprise.context.ApplicationScoped;

/**
 * Conversion explicita entre la entidad Producto y su DTO.
 */
@ApplicationScoped
public class ProductoMapper {

    /** entity -> dto */
    public ProductoDto toDto(Producto entity) {
        if (entity == null) {
            return null;
        }
        return new ProductoDto(entity.id, entity.nombre, entity.descripcion, entity.precio);
    }

    /** dto -> entity (nueva). No copia el id ni las fechas de auditoria. */
    public Producto toEntity(ProductoDto dto) {
        if (dto == null) {
            return null;
        }
        Producto entity = new Producto();
        updateEntity(entity, dto);
        return entity;
    }

    /** Copia los campos editables del dto sobre una entidad ya existente. */
    public void updateEntity(Producto entity, ProductoDto dto) {
        entity.nombre = dto.nombre();
        entity.descripcion = dto.descripcion();
        entity.precio = dto.precio();
    }
}
```

## Service: `services/ProductoService.java`

```java
package com.andres.course.claude.quarkus.quarkusarc.app.services;

import com.andres.course.claude.quarkus.quarkusarc.app.mappers.ProductoMapper;
import com.andres.course.claude.quarkus.quarkusarc.app.models.Producto;
import com.andres.course.claude.quarkus.quarkusarc.app.models.dto.ProductoDto;
import com.andres.course.claude.quarkus.quarkusarc.app.repositories.ProductoRepository;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;
import jakarta.ws.rs.NotFoundException;

import java.util.List;

/**
 * Logica de negocio de productos. Orquesta el repositorio y devuelve siempre DTOs.
 */
@ApplicationScoped
public class ProductoService {

    private final ProductoRepository repository;
    private final ProductoMapper mapper;

    public ProductoService(ProductoRepository repository, ProductoMapper mapper) {
        this.repository = repository;
        this.mapper = mapper;
    }

    public List<ProductoDto> listar() {
        return repository.listAll().stream().map(mapper::toDto).toList();
    }

    public ProductoDto buscarPorId(Long id) {
        return mapper.toDto(obtenerEntidad(id));
    }

    @Transactional
    public ProductoDto crear(ProductoDto dto) {
        Producto entity = mapper.toEntity(dto);
        repository.persist(entity);
        return mapper.toDto(entity);
    }

    @Transactional
    public ProductoDto actualizar(Long id, ProductoDto dto) {
        Producto entity = obtenerEntidad(id);
        mapper.updateEntity(entity, dto);
        return mapper.toDto(entity);
    }

    @Transactional
    public void eliminar(Long id) {
        if (!repository.deleteById(id)) {
            throw new NotFoundException("Producto " + id + " no encontrado");
        }
    }

    private Producto obtenerEntidad(Long id) {
        return repository.findByIdOptional(id)
                .orElseThrow(() -> new NotFoundException("Producto " + id + " no encontrado"));
    }
}
```

## Controller: `controllers/ProductoController.java`

```java
package com.andres.course.claude.quarkus.quarkusarc.app.controllers;

import com.andres.course.claude.quarkus.quarkusarc.app.models.dto.ProductoDto;
import com.andres.course.claude.quarkus.quarkusarc.app.services.ProductoService;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Positive;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.openapi.annotations.Operation;
import org.eclipse.microprofile.openapi.annotations.tags.Tag;
import org.jboss.resteasy.reactive.RestResponse;

import java.net.URI;
import java.util.List;

/**
 * Endpoints REST de productos. Solo valida la entrada y delega en ProductoService.
 */
@Path("/api/productos")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
@Tag(name = "Productos")
public class ProductoController {

    private final ProductoService service;

    public ProductoController(ProductoService service) {
        this.service = service;
    }

    @GET
    @Operation(summary = "Lista todos los productos")
    public List<ProductoDto> listar() {
        return service.listar();
    }

    @GET
    @Path("/{id}")
    @Operation(summary = "Obtiene un producto por id")
    public ProductoDto buscarPorId(@PathParam("id") @Positive Long id) {
        return service.buscarPorId(id);
    }

    @POST
    @Operation(summary = "Crea un producto")
    public RestResponse<ProductoDto> crear(@Valid ProductoDto dto) {
        ProductoDto creado = service.crear(dto);
        return RestResponse.created(URI.create("/api/productos/" + creado.id()));
    }

    @PUT
    @Path("/{id}")
    @Operation(summary = "Actualiza un producto")
    public ProductoDto actualizar(@PathParam("id") @Positive Long id, @Valid ProductoDto dto) {
        return service.actualizar(id, dto);
    }

    @DELETE
    @Path("/{id}")
    @Operation(summary = "Elimina un producto")
    public RestResponse<Void> eliminar(@PathParam("id") @Positive Long id) {
        service.eliminar(id);
        return RestResponse.noContent();
    }
}
```

Nota: `RestResponse.created(uri)` devuelve 201 sin cuerpo. Si se quiere devolver tambien el DTO creado, usa `RestResponse.ResponseBuilder.created(uri).entity(creado).build()`.
