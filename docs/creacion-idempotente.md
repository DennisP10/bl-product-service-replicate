# Creación idempotente, H2 en archivo y `app.delay-ms`

> Aplica a `bl-product-service` y `bl-product-service-replicate` (mismo contenido en los dos).
> Fuente: enunciado oficial, secciones 2, 3.4 y 3.5.

## 1. Por qué la creación debe ser idempotente

El BFF reintenta hasta 3 veces cuando una llamada termina por timeout, conexión rechazada o 5xx. Puede pasar que el primer intento **sí se guardó**, pero la respuesta no llegó a tiempo al BFF. El segundo intento trae el **mismo id y los mismos datos**. Si el servicio respondiera error o duplicara, el BFF creería que falló y desharía algo que estaba bien.

También el BFF usa POST para **deshacer un DELETE** (vuelve a crear el producto con el mismo id), así que ese POST también puede reintentarse.

## 2. Regla

`POST /products` con cuerpo que **trae** el `id`:

| Situación | Respuesta | Efecto en la base |
|---|---|---|
| El cuerpo es inválido (ver `dominio-producto.md`) | **400** | Ninguno |
| El `id` no existe | **201**, producto creado, `Location: /products/{id}` | Inserta |
| El `id` existe con **los mismos datos** | **200**, producto existente | Ninguno, no duplica |
| El `id` existe con **datos distintos** | **409**, error | Ninguno |

"Mismos datos" significa: `nombre`, `descripcion`, `precio` y `stock` iguales. Cuidado:

- `precio` es `BigDecimal`: `59.9` y `59.90` deben considerarse iguales. Normalizar la escala a 2 en el Value Object `Precio`, o comparar con `compareTo`.
- `descripcion` ausente y `descripcion` vacía se tratan igual (ver `dominio-producto.md`).

## 3. Dónde vive la regla

- La decisión 201 / 200 / 409 es **regla de negocio** y vive en el caso de uso de registro (`aplicacion/`), apoyado en el dominio (por ejemplo un método `Producto.tieneLosMismosDatosQue(otro)`).
- El caso de uso devuelve un resultado que dice qué pasó (por ejemplo `ResultadoRegistro.CREADO` / `YA_EXISTIA_IGUAL`) y lanza una excepción de conflicto para el 409 (ver `excepciones.md`).
- El controlador solo traduce: `CREADO` ⇒ 201 + `Location`, `YA_EXISTIA_IGUAL` ⇒ 200.
- El adaptador de persistencia no decide nada; solo busca y guarda.

**(Opcional, nota de robustez)** Si dos peticiones con el mismo id llegan al mismo tiempo, la segunda puede chocar con la clave primaria (`DataIntegrityViolationException`). El adaptador de persistencia puede atraparla y volver a leer para responder 200 o 409. En las pruebas del enunciado no ocurre; queda a criterio del equipo.

## 4. El id

- La columna `id` es la clave primaria y guarda el UUID que llegó en el cuerpo.
- **Prohibido** `@GeneratedValue`. Este servicio no genera ids.
- Tipo de columna: `UUID` de H2 o `VARCHAR(36)`. Cualquiera sirve si es el mismo en los dos servicios.

## 5. H2 en modo archivo

| Propiedad | Principal (8081) | Réplica (8082) |
|---|---|---|
| `spring.datasource.url` | `jdbc:h2:file:./data/products` | `jdbc:h2:file:./data/products-replica` |
| `spring.h2.console.enabled` | `true` | `true` |
| `spring.h2.console.path` | `/h2-console` | `/h2-console` |
| `spring.jpa.hibernate.ddl-auto` | `update` | `update` |

- Los nombres de archivo distintos son una **propuesta**: cada servicio corre desde su propia carpeta, así que no chocan, pero con nombres distintos las capturas de las consolas H2 se distinguen en el informe.
- Nunca `jdbc:h2:mem:`. En los escenarios se apagan y levantan servicios; una base en memoria se vaciaría y el fallback no tendría datos.
- `data/` va en `.gitignore`.

## 6. `app.delay-ms`

- Propiedad `app.delay-ms`, por defecto `0`. Leerla con `@Value("${app.delay-ms:0}")` o un `@ConfigurationProperties`.
- Si vale, por ejemplo, `3000`, **cada respuesta** de `/products` se demora 3 segundos.
- Va en `infraestructura/web/` como un filtro (`OncePerRequestFilter`) o un `HandlerInterceptor`, no en el dominio ni en los casos de uso: es una herramienta de prueba de infraestructura, no una regla del negocio.
- Aplicarlo solo a `/products`, no a `/h2-console` ni a `/actuator`, para poder seguir mostrando la consola durante la prueba **(propuesta)**.
- El `Thread.sleep` obliga a manejar `InterruptedException` (ver `excepciones.md`).
- Registrar en el log al arrancar el valor efectivo, por ejemplo `Retardo configurado: 3000 ms`, para que la evidencia de E8 muestre que estaba activo.
