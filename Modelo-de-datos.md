# Modelo de datos

El sistema guarda dos entidades en PostgreSQL: **Concierto** y **Usuario**. Un usuario puede marcar varios conciertos como favoritos, y un concierto puede ser favorito de varios usuarios (relación muchos a muchos).

```mermaid
erDiagram
    USUARIO }o--o{ CONCIERTO : favoritos
    USUARIO {
        bigint id PK
        string nombre
        string correo
    }
    CONCIERTO {
        bigint id PK
        string artista
        date fecha
        string ciudad
        string lugar
        string soundcloudUrl
    }
```

## Concierto

Clase: `com.memelomanos.finderconciertos.model.Concierto`

| Campo | Tipo | Descripción |
| ----- | ---- | ----------- |
| `id` | `Long` | Identificador autogenerado |
| `artista` | `String` | Nombre del artista o banda |
| `fecha` | `LocalDate` | Fecha del evento |
| `ciudad` | `String` | Ciudad donde se realiza |
| `lugar` | `String` | Recinto o lugar del evento |
| `soundcloudUrl` | `String` | Opcional. Perfil del artista en SoundCloud; se usa para el reproductor cuando no hay credenciales de la API (ADR-005) |

Dos conciertos se consideran iguales cuando tienen el mismo `id` (así funciona, por ejemplo, la comprobación de si un concierto ya es favorito).

## Usuario

Clase: `com.memelomanos.finderconciertos.model.Usuario`

| Campo | Tipo | Descripción |
| ----- | ---- | ----------- |
| `id` | `Long` | Identificador autogenerado |
| `nombre` | `String` | Nombre del usuario |
| `correo` | `String` | Correo electrónico |
| `favoritos` | `List<Concierto>` | Conciertos que el usuario marcó como favoritos |

`Usuario` es el lado propietario de la relación: la tabla intermedia de favoritos la crea Hibernate automáticamente (su nombre se puede ver con `\dt` en `psql` o en pgAdmin). Al eliminar un usuario se borran también sus filas en esa tabla. Para eliminar un concierto, `ConciertoService` primero lo quita de los favoritos de todos los usuarios.

## Cuerpos de petición

No son entidades de base de datos; solo definen y validan lo que llega por HTTP.

| Clase | Se usa en | Validaciones |
| ----- | --------- | ------------ |
| `RegistroRequest` | Registrar y actualizar usuario | `nombre` no vacío; `correo` no vacío y con formato de correo |
| `FavoritoRequest` | Marcar un favorito | `usuarioId` y `conciertoId` obligatorios |
| `ConciertoRequest` | Crear y actualizar concierto | `artista`, `ciudad` y `lugar` no vacíos; `fecha` obligatoria; `soundcloudUrl` opcional, con formato `https://soundcloud.com/...`; rechaza campos extra |

## Datos que no se guardan en la base

La respuesta de SoundCloud (`ArtistaSoundCloud`: perfil, avatar, reproductor y pistas) no es una entidad: se pide a SoundCloud y se guarda solo en memoria durante 24 horas. Si la URL de SoundCloud de un artista está en varios conciertos, se usa la del primero que la tenga.

## Cómo se crea el esquema

Hibernate crea y ajusta las tablas al arrancar (`spring.jpa.hibernate.ddl-auto: update`). No hay scripts de migración, así que un cambio en las entidades se refleja directamente en la base. Esto es cómodo en desarrollo, pero se queda corto cuando haya datos reales (ver [Decisiones de arquitectura](Decisiones-de-arquitectura)).

## Limitaciones conocidas

- El correo es único en la base de datos (`@Column(unique = true)`) y además se valida en `UsuarioService`, que responde `409` si ya existe.
- La URL de SoundCloud se guarda por concierto y no por artista, así que se repite si un artista tiene varios conciertos.
