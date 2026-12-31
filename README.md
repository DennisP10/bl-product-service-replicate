# bl-product-service-replicate

Servicio de negocio **réplica** del catálogo de productos. Tiene el mismo CRUD y el mismo contrato que el principal, sobre su propia base H2 en modo archivo.

| Servicio | Puerto | Rol |
|---|---|---|
| `bff-product-service` | 8080 | Única entrada del cliente. Escribe en los dos servicios y lee del principal. |
| `bl-product-service` | 8081 | Principal. |
| `bl-product-service-replicate` | 8082 | Réplica. Recibe todas las escrituras y solo se lee cuando falla el principal. |

El orden de arranque de los tres está en el README de `bff-product-service`.

## Requisitos

- JDK 25
- Spring Boot 4.2.0 y Gradle, que ya vienen configurados en el proyecto (se usa `./gradlew`, no hace falta instalar Gradle)

## Levantar

```
./gradlew bootRun
```

En Windows: `gradlew.bat bootRun`. También se puede ejecutar desde IntelliJ la clase que termina en `Application`.

La API queda en `http://localhost:8082/products`.

## Consola H2

Con el servicio prendido, abrir `http://localhost:8082/h2-console`:

- **JDBC URL:** `jdbc:h2:file:./data/products-replica;AUTO_SERVER=TRUE`
- **User Name:** `sa`
- **Password:** vacío

Los productos están en la tabla `PRODUCTS`. La base se guarda en la carpeta `data/`, así que los datos se conservan al reiniciar el servicio.

## Endpoints

| Método y ruta | Qué hace | Códigos |
|---|---|---|
| `POST /products` | Crea un producto. El cuerpo trae el `id`, que lo genera el BFF. | 201 · 200 · 409 · 400 |
| `GET /products` | Lista todos | 200 |
| `GET /products/{id}` | Obtiene uno | 200 · 404 |
| `PUT /products/{id}` | Actualiza | 200 · 400 · 404 |
| `DELETE /products/{id}` | Elimina | 204 · 404 |

En `POST`: 201 si el id es nuevo, 200 si ya existía con los mismos datos y 409 si ya existía con datos distintos.

Ejemplo de producto:

```json
{
  "id": "3f6c2a8e-6d1b-4c2e-9a77-1b2c3d4e5f60",
  "nombre": "Mouse",
  "descripcion": "Mouse inalámbrico",
  "precio": 10.00,
  "stock": 5
}
```

## Simular lentitud (`app.delay-ms`)

Demora cada respuesta de `/products` los milisegundos indicados. Por defecto es 0. Sirve para probar el timeout del BFF.

```
./gradlew bootRun --args='--app.delay-ms=3000'
```

En IntelliJ: *Run → Edit Configurations → Program arguments*, y poner `--app.delay-ms=3000`.

## Tests

```
./gradlew test
```

## Documentación

- `docs/contrato.md`: respuestas de los tres servicios
- `docs/dominio-producto.md`: reglas del producto
- `docs/creacion-idempotente.md`: creación sin duplicar
- `docs/excepciones.md`: manejo de errores

Integrantes: Dennis Perez y Juan Santacruz.
