# Arquitectura

Esta página complementa `docs/arquitectura.md` del repositorio con el detalle de cómo viaja una petición y cómo se manejan los errores.

## Visión general

La interfaz web (SPA con Vue, ver ADR-002) y el backend se comunican por HTTP/JSON. El backend es una aplicación Spring Boot en capas que guarda sus datos en PostgreSQL.

```mermaid
flowchart LR
    UI["Interfaz web<br/>(SPA con Vue)"] -- "HTTP/JSON<br/>/api/v1" --> API["Backend<br/>(Spring Boot)"]
    API --> DB[("PostgreSQL")]
```

## Capas del backend

| Capa | Paquete | Responsabilidad |
| ---- | ------- | --------------- |
| Controller | `controller` | Recibe la petición HTTP, valida el cuerpo y llama al Service. No tiene lógica de negocio |
| Service | `service` | Reglas de negocio (por ejemplo, correo único, favoritos sin duplicados) |
| Repository | `repository` | Acceso a datos con Spring Data JPA |
| Model | `model` | Entidades (`Concierto`, `Usuario`) y cuerpos de petición |
| Exception | `exception` | Excepciones del dominio y manejador global de errores |
| Config | `config` | Prefijo `/api/v1` y datos de prueba |

## Flujo de una petición

Ejemplo: marcar un concierto como favorito (`POST /api/v1/usuarios/favoritos`).

```mermaid
sequenceDiagram
    participant C as Cliente
    participant Ctl as UsuarioController
    participant Svc as UsuarioService
    participant Repo as Repositories
    participant DB as PostgreSQL
    participant Err as ManejadorGlobalDeExcepciones

    C->>Ctl: POST /usuarios/favoritos {usuarioId, conciertoId}
    Ctl->>Ctl: @Valid FavoritoRequest
    Ctl->>Svc: agregarFavorito(usuarioId, conciertoId)
    Svc->>Repo: buscar usuario y concierto por id
    Repo->>DB: SELECT
    DB-->>Repo: filas
    alt existen los dos
        Svc->>Repo: guardar usuario con el nuevo favorito
        Repo->>DB: INSERT en la tabla de favoritos
        Svc-->>Ctl: Usuario actualizado
        Ctl-->>C: 200 OK + Usuario
    else no existe alguno
        Svc--xErr: lanza NoEncontradoException
        Err-->>C: 404 + ErrorRespuesta
    end
```

## Manejo de errores

`ManejadorGlobalDeExcepciones` traduce las excepciones a respuestas HTTP con un formato común (`ErrorRespuesta`: `status`, `error`, `mensaje`, `timestamp`). Sin él, cualquier excepción llegaría al cliente como un `500` genérico.

| Excepción | Respuesta |
| --------- | --------- |
| `UsuarioNoEncontradoException`, `ConciertoNoEncontradoException` | `404 Not Found` |
| `CorreoDuplicadoException` | `409 Conflict` |
| `MethodArgumentNotValidException` (falla `@Valid`) | `400 Bad Request` |
| `MissingServletRequestParameterException` (falta un parámetro) | `400 Bad Request` |
| `HttpMessageNotReadableException` (JSON mal formado o de tipo incorrecto) | `400 Bad Request` |

Para agregar un caso nuevo: crear la excepción en `exception/` y añadir un `@ExceptionHandler` en el manejador.

## Prefijo `/api/v1`

Los controllers no repiten `/api/v1` en sus rutas: `WebConfig` lo agrega a todos los controllers del paquete `controller`. Se limita a ese paquete a propósito, porque aplicarlo a todos los `@RestController` movería también los endpoints internos de springdoc y Swagger UI dejaría de funcionar. Esto también facilita publicar una `/api/v2` sin romper la v1.

## Contrato OpenAPI y código generado

El contrato vive en `src/main/resources/static/openapi.yml`; Swagger UI lo lee de ahí (configurado en `application.yml`).

Además, el `pom.xml` configura `openapi-generator-maven-plugin` para generar interfaces y modelos en `target/generated-sources` (paquetes `com.memelomanos.conciertos.api` y `com.memelomanos.conciertos.model`). Sin embargo, los controllers del proyecto están escritos a mano y **no implementan** esas interfaces, y las entidades reales son las del paquete `com.memelomanos.finderconciertos.model`. En la práctica, el contrato y el código se mantienen sincronizados a mano: al cambiar un endpoint hay que actualizar ambos.

## Interfaz

La SPA vivirá en una carpeta `frontend/` del mismo repositorio y solo consume la API por HTTP; no accede a la base de datos ni a las clases del backend. Mientras la API y la interfaz se desarrollen en orígenes distintos (el backend en el puerto 8080 y Vite en su propio puerto), habrá que usar el proxy de Vite en desarrollo o configurar CORS en el backend. Ver ADR-002.
