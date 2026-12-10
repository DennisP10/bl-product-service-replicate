# Excepciones en bl-product-service-replicate: `throw`, `throws` y `try/catch`

> Cada mecanismo tiene un lugar. Si aparece fuera de ese lugar, es una señal de diseño equivocado.
> El mismo diseño se usa en `bl-product-service` y `bl-product-service-replicate`.

## 1. Las excepciones del dominio

| Excepción | Tipo | Significa | HTTP |
|---|---|---|---|
| `DatoDeProductoInvalidoException` | `RuntimeException` (unchecked) | Un valor rompe una regla del producto. Lleva el nombre del campo. | 400 |
| `ProductoNoEncontradoException` | checked | El id pedido no existe. | 404 |
| `ProductoEnConflictoException` | checked | POST con un id que ya existe con otros datos. | 409 |

Las dos checked heredan de una base común, por ejemplo `sealed abstract class ReglaDelCatalogoException extends Exception permits ProductoNoEncontradoException, ProductoEnConflictoException`.

**Por qué esta división:**

- **Checked** para los resultados de negocio esperados (no existe, conflicto). Quien llama al caso de uso tiene que tenerlos en cuenta, y el compilador se lo recuerda.
- **Unchecked** para un dato inválido: lo lanza el constructor de un Value Object, que puede construirse en muchos lugares. Hacerla checked obligaría a declarar `throws` en cada constructor y cada método que cree un VO, sin que ninguno de ellos pueda hacer nada útil con ella.

## 2. `throw`: donde se detecta la regla rota

| Dónde | Qué lanza |
|---|---|
| Constructor compacto de cada Value Object (`Nombre`, `Precio`, `Stock`, `Descripcion`, `ProductoId`) | `DatoDeProductoInvalidoException` con el campo y el mensaje de `dominio-producto.md` |
| Traductor DTO → dominio, cuando un campo obligatorio llega `null` | `DatoDeProductoInvalidoException` (por ejemplo `'precio' es obligatorio`) |
| Caso de uso consultar por id / actualizar / eliminar, cuando el repositorio devuelve `Optional.empty()` | `ProductoNoEncontradoException` |
| Caso de uso registrar, cuando el id existe con otros datos | `ProductoEnConflictoException` |

El `throw` va **en el dominio o en la aplicación**, nunca en el controlador. El controlador no decide reglas.

## 3. `throws`: donde un error esperado se deja pasar hacia arriba

| Firma | Declara |
|---|---|
| `ConsultarProductos.porId(ProductoId)` | `throws ProductoNoEncontradoException` |
| `ActualizarProducto.ejecutar(...)` | `throws ProductoNoEncontradoException` |
| `EliminarProducto.ejecutar(ProductoId)` | `throws ProductoNoEncontradoException` |
| `RegistrarProducto.ejecutar(Producto)` | `throws ProductoEnConflictoException` |
| Métodos del `ProductoController` que llaman a esos casos de uso | `throws` la excepción correspondiente, para que llegue al `@RestControllerAdvice` |
| Método del filtro de retardo (`doFilterInternal`) | `throws ServletException, IOException` (lo exige la firma de Spring) |

`throws` significa "yo no sé qué hacer con esto; lo decide quien me llamó". El controlador tampoco sabe, por eso lo declara y lo deja llegar al manejador global.

El puerto `CatalogoProductos` (repositorio) **no** declara excepciones de negocio: devuelve `Optional<Producto>` para "puede no existir". El caso de uso convierte el vacío en `ProductoNoEncontradoException`.

## 4. `try/catch`: solo donde se puede hacer algo útil

| Dónde | Qué atrapa | Qué hace |
|---|---|---|
| `ManejadorErrores` (`@RestControllerAdvice`) | Cada excepción de dominio con su `@ExceptionHandler`, más `HttpMessageNotReadableException` (JSON ilegible) y `MethodArgumentTypeMismatchException` | Arma el cuerpo de error del contrato con el código correcto. Es el `catch` global del servicio. |
| Controlador, al convertir el `{id}` del path a `ProductoId` | `IllegalArgumentException` de `UUID.fromString` | Lanza `ProductoNoEncontradoException` (un id que no es UUID no puede existir ⇒ 404, ver `contrato.md`) |
| Filtro de retardo, alrededor de `Thread.sleep` | `InterruptedException` | Restaura la bandera con `Thread.currentThread().interrupt()` y sigue. Nunca se traga en silencio. |
| (Opcional) Adaptador de persistencia, al guardar | `DataIntegrityViolationException` por id duplicado concurrente | Vuelve a leer y deja que el caso de uso responda 200 o 409 (ver `creacion-idempotente.md`) |

Mapa del `@RestControllerAdvice`:

| Excepción | HTTP |
|---|---|
| `DatoDeProductoInvalidoException` | 400 |
| `HttpMessageNotReadableException` | 400 (`El cuerpo de la petición no es un producto válido`) |
| `ProductoNoEncontradoException` | 404 |
| `ProductoEnConflictoException` | 409 |

**(Propuesta)** Un último `@ExceptionHandler` para errores no previstos que responde 500 con el formato del contrato y **registra el stack trace en el log**. No es `catch (Exception)` dentro del código de negocio; es la red de seguridad del borde.

## 5. Prohibido

- `catch (Exception e)` o `catch (Throwable t)` en dominio, aplicación o persistencia.
- `catch` vacío o que solo hace `printStackTrace()`.
- Usar excepciones para controlar el flujo normal (por ejemplo, "ya existía igual" no es una excepción: es el resultado `YA_EXISTIA_IGUAL`).
- Devolver `null` en vez de `Optional` o de lanzar la excepción.
- Que el controlador arme respuestas de error a mano en cada método.
