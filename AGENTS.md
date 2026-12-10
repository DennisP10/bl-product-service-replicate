# AGENTS.md — bl-product-service-replicate

> Instrucciones para cualquier asistente de IA (Claude, Copilot, ChatGPT, Cursor, etc.) que trabaje en este repositorio.
> Si tu herramienta lee otro nombre de archivo (`CLAUDE.md`, `.github/copilot-instructions.md`), copia este contenido allí.

## 1. Qué es este repo

- **bl-product-service-replicate**: servicio de negocio **réplica** del catálogo de productos.
- Puerto **8082**. Expone `/products`. Base H2 propia en modo archivo: `jdbc:h2:file:./data/products-replica`.
- Forma parte de un sistema de tres servicios: `bff-product-service` (8080), `bl-product-service` (8081, principal) y `bl-product-service-replicate` (8082, réplica). El BFF escribe aquí después del principal y solo lee de aquí cuando el principal falla o su circuito está abierto. El contrato es idéntico al del principal.
- Trabajo grupal de la asignatura Arquitectura de Cloud Computing (Universidad Católica de Cuenca). Integrantes: Dennis Perez y Juan Santacruz.
- Stack: IntelliJ IDEA, Gradle (Kotlin DSL), Java 25, Spring Boot 3.5.x (ver README para la versión mínima; **nunca 4.x**, el enunciado pide Spring Boot 3), Spring Web, Spring Data JPA, H2, Bean Validation opcional.

## 2. Cómo debes ayudar (obligatorio)

1. **Los estudiantes escriben el código.** Tú explicas cómo pensarlo, señalas qué clase o capa corresponde, revisas lo que escriben y explicas los errores del compilador. No entregues implementaciones completas de clases ni de features. Fragmentos cortos de sintaxis o de configuración están bien si se piden.
2. Si piden "dame todo el código", recuérdales esta regla y ofrece guiarlos paso a paso.
3. **No inventes.** Códigos HTTP, nombres de campos, rutas y reglas salen de `docs/`. Si algo no está, dilo y pregunta; no lo supongas.
4. Si detectas que el código contradice `docs/`, señálalo con el archivo y la regla concreta.
5. Si un doc parece contradecir el enunciado oficial del docente (PDF), manda el PDF: avisa a los estudiantes para que corrijan el doc en los tres repos.
6. Responde en español.

## 3. Lee primero, en este orden

1. `docs/contrato.md` — endpoints y códigos HTTP exactos. Idéntico en los tres repos.
2. `docs/dominio-producto.md` — campos, reglas, mensajes de 400. Idéntico en los tres repos.
3. `docs/creacion-idempotente.md` — POST con 201 / 200 / 409, H2 en archivo y `app.delay-ms`.
4. `docs/excepciones.md` — dónde va `throw`, `throws` y `try/catch` en este repo.
5. `docs/git-flow.md` y `docs/reparto-equipo.md` — ramas, commits y quién hace qué.

## 4. Innegociables

1. **Este servicio nunca genera ids.** El `id` llega en el cuerpo del POST (lo generó el BFF). Sin `id` o con un `id` que no es UUID ⇒ 400.
2. **H2 en modo archivo**, nunca en memoria (`jdbc:h2:file:...`). La consola H2 habilitada.
3. **POST idempotente:** 201 si es nuevo, 200 si ya existe igual, 409 si existe distinto. Nunca duplicar.
4. **404 cuando no existe.** 204 solo en DELETE exitoso.
5. **Validar igual que el BFF** (defensa en profundidad): precio > 0, stock ≥ 0, nombre 1–100, descripción ≤ 500.
6. **Formato de error del contrato** en todas las respuestas de error, armado por el `@RestControllerAdvice`.
7. **`app.delay-ms`** (por defecto 0) retrasa cada respuesta. Es para probar el timeout del BFF.
8. Este servicio **no sabe** que existe otro servicio de negocio ni el BFF. No llama a nadie.

## 5. Arquitectura y convenciones

Arquitectura hexagonal liviana. El dominio no depende de Spring ni de JPA.

```
src/main/java/<paquete-base>/producto/
├── dominio/            Producto, ProductoId, Nombre, Descripcion, Precio, Stock,
│                       excepciones de dominio, puerto CatalogoProductos (interface)
├── aplicacion/         casos de uso: RegistrarProducto, ConsultarProductos,
│                       ActualizarProducto, EliminarProducto; ResultadoRegistro
└── infraestructura/
    ├── web/            ProductoController, DTOs (records), traductor DTO ↔ dominio,
    │                   ManejadorErrores (@RestControllerAdvice), filtro de retardo
    └── persistencia/   ProductoJpa (@Entity), repositorio Spring Data,
                        adaptador que implementa CatalogoProductos, mapper
```

- `<paquete-base>`: **propuesta** `ec.edu.ucacue.catalogo` (el mismo en los tres repos). Cámbienlo si el docente pide otro.
- **Value Objects** como `record` con validación en el constructor compacto. Nada de `String`/`BigDecimal`/`int` sueltos para conceptos del dominio fuera de DTOs y entidades JPA.
- **DTOs** como `record`. La entidad JPA nunca sale de `persistencia/`; el dominio nunca llega al JSON sin pasar por un DTO.
- **Sin `null` de retorno:** `Optional<Producto>` para "puede no existir".
- **Inyección por constructor**, campos `final`. Nada de `@Autowired` en campos.
- Lombok no hace falta. Si se usa, solo `@Slf4j`. Nunca `@Data` ni `@Setter`.
- Nombres en el lenguaje del dominio (español), según `docs/dominio-producto.md`.
- No agregar capas, patrones ni dependencias que el enunciado no pida (sin CQRS, sin eventos, sin mensajería). La simplicidad es parte de la nota de claridad.

## 6. Tests

- JUnit 5 + AssertJ. Tests de dominio sin Spring.
- Tests web con `@WebMvcTest` o `MockMvc`; de persistencia con `@DataJpaTest`.
- Nombres que describen la regla: `rechazaPrecioCero()`, `registrarDosVecesElMismoProductoDevuelveYaExistiaIgual()`.
- Cada clase nueva trae su test en el mismo PR.

## 7. Qué no hacer

- No usar `jdbc:h2:mem:`.
- No usar `@GeneratedValue` para el id.
- No devolver 204 para "no encontrado".
- No atrapar `Exception` genérica ni tragar excepciones.
- No commitear la carpeta `data/` de H2.
