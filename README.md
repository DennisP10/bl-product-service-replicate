# bl-product-service-replicate

Servicio de negocio **réplica** del catálogo de productos. CRUD de productos sobre su propia base H2 en modo archivo.

Parte del sistema de tres servicios:

| Servicio | Puerto | Rol |
|---|---|---|
| `bff-product-service` | 8080 | Única entrada del cliente. Escribe en los dos, lee del principal con fallback a la réplica. |
| `bl-product-service` | 8081 | Principal. |
| `bl-product-service-replicate` | 8082 | Réplica. |

El orden de arranque de los tres está en el README de `bff-product-service`.

## Requisitos

- JDK 25.
- Gradle con wrapper incluido (`./gradlew`). Gradle debe ser 9.1 o superior para compilar con Java 25 **(verificar al crear el proyecto)**.
- Spring Boot 3.5.x en una versión que soporte Java 25 (3.5.6 o superior **(verificar en start.spring.io)**). El enunciado pide Java 17+ con **Spring Boot 3**: **no usar Spring Boot 4.x**, que se sale de lo pedido y cambia las dependencias.

## Levantar

```
./gradlew bootRun
```

O desde IntelliJ, ejecutando la clase `...Application`.

- API: `http://localhost:8082/products`
- Consola H2: `http://localhost:8082/h2-console`
  - JDBC URL: `jdbc:h2:file:./data/products-replica`
  - Usuario: `sa`, sin contraseña **(propuesta; debe coincidir con `application.yml`)**.

La base vive en la carpeta `data/` del proyecto y **sobrevive a los reinicios**. Esa carpeta está en `.gitignore`.

## Simular lentitud (`app.delay-ms`)

Cada respuesta se demora `app.delay-ms` milisegundos (por defecto 0). Sirve para probar el timeout del BFF (escenario E8).

```
./gradlew bootRun --args='--app.delay-ms=3000'
```

En IntelliJ: *Run Configuration → Program arguments* `--app.delay-ms=3000`, o variable de entorno `APP_DELAY_MS=3000`.

## Endpoints

| Método y ruta | Códigos |
|---|---|
| `POST /products` (el cuerpo trae el `id`) | 201 · 200 · 409 · 400 |
| `GET /products` | 200 |
| `GET /products/{id}` | 200 · 404 |
| `PUT /products/{id}` | 200 · 400 · 404 |
| `DELETE /products/{id}` | 204 · 404 |

Detalle en `docs/contrato.md` y `docs/creacion-idempotente.md`.

## Tests

```
./gradlew test
```

## Documentación

- `AGENTS.md`: guía para asistentes de IA.
- `docs/contrato.md`, `docs/dominio-producto.md`, `docs/creacion-idempotente.md`, `docs/excepciones.md`.
- `docs/git-flow.md`, `docs/reparto-equipo.md`.

Integrantes: Dennis Perez y Juan Santacruz.
