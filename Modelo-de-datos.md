# Modelo de datos

El sistema guarda tres entidades en PostgreSQL: **Concierto**, **OpcionCompra** y **Usuario**. Un usuario puede marcar varios conciertos como favoritos, y un concierto puede ser favorito de varios usuarios (relación muchos a muchos). Cada concierto puede tener varias opciones de compra, una por proveedor y enlace (relación uno a muchos).

```mermaid
erDiagram
    USUARIO }o--o{ CONCIERTO : favoritos
    CONCIERTO ||--o{ OPCION_COMPRA : opcionesCompra
    USUARIO {
        bigint id PK
        string nombre
        string correo UK
        string password
    }
    CONCIERTO {
        bigint id PK
        string artista
        date fecha
        string ciudad
        string lugar
        string soundcloudUrl
        boolean disponible
        string fuente
        string id_externo
        decimal latitud
        decimal longitud
        string urlCompra
        string imagenUrl
        decimal precioMinimo
    }
    OPCION_COMPRA {
        bigint id PK
        bigint concierto_id FK
        string fuente
        string url
        decimal precioMinimo
        boolean esReventa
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
| `disponible` | `boolean` | `true` por defecto. Pasa a `false` si el proveedor cancela el evento o deja de aparecer en una descarga completa de su fuente; la búsqueda lo oculta, pero el registro se conserva (#122) |
| `fuente` | `String` | Proveedor del que se importó, por ejemplo `TICKETMASTER`. `null` en conciertos capturados a mano |
| `idExterno` | `String` | ID del evento en el proveedor (columna `id_externo`) |
| `latitud`, `longitud` | `BigDecimal` | Coordenadas del recinto, si el proveedor las manda |
| `urlCompra` | `String` | Enlace de compra principal (hasta 2048 caracteres) |
| `imagenUrl` | `String` | Imagen del evento que se muestra en las tarjetas (hasta 2048 caracteres) |
| `precioMinimo` | `BigDecimal` | El menor precio reportado entre los proveedores |
| `opcionesCompra` | `List<OpcionCompra>` | Opciones de compra de cada proveedor; se cargan junto con el concierto |

Restricciones y reglas:

- La pareja `(fuente, id_externo)` es única. Al sincronizar, un evento que ya existe se actualiza en el mismo registro y conserva su `id`, así que los favoritos siguen apuntando al concierto correcto.
- Si un evento no se encuentra por `(fuente, id_externo)`, la sincronización busca un concierto con el mismo artista, fecha y ciudad (sin distinguir mayúsculas, acentos ni espacios) y lo reutiliza. Así un mismo concierto que llega de dos proveedores queda en un solo registro.
- Dos conciertos se consideran iguales cuando tienen el mismo `id` (así funciona, por ejemplo, la comprobación de si un concierto ya es favorito).

## OpcionCompra

Clase: `com.memelomanos.finderconciertos.model.OpcionCompra` · tabla `opcion_compra`

| Campo | Tipo | Descripción |
| ----- | ---- | ----------- |
| `id` | `Long` | Identificador autogenerado |
| `fuente` | `String` | Proveedor que ofrece los boletos. Obligatorio |
| `url` | `String` | Enlace directo de compra (hasta 2048 caracteres) |
| `precioMinimo` | `BigDecimal` | Precio mínimo en ese proveedor |
| `esReventa` | `boolean` | `true` si el proveedor es de reventa (Viagogo, StubHub) |
| `concierto` | `Concierto` | Concierto al que pertenece (columna `concierto_id`). No se incluye en el JSON |

`Concierto` es dueño del ciclo de vida de sus opciones: al guardar o borrar un concierto se guardan o borran sus opciones, y en cada sincronización se reemplazan por las que llegaron.

## Usuario

Clase: `com.memelomanos.finderconciertos.model.Usuario`

| Campo | Tipo | Descripción |
| ----- | ---- | ----------- |
| `id` | `Long` | Identificador autogenerado |
| `nombre` | `String` | Nombre del usuario |
| `correo` | `String` | Correo electrónico, único |
| `password` | `String` | Contraseña cifrada con BCrypt. Nunca se incluye en las respuestas JSON |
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

Hibernate crea y ajusta las tablas al arrancar (`spring.jpa.hibernate.ddl-auto: update`). No hay scripts de migración, así que un cambio en las entidades se refleja directamente en la base. Esto es cómodo en desarrollo, pero se queda corto cuando haya datos reales. Hay una propuesta para usar Flyway en #124 (ver [Decisiones de arquitectura](Decisiones-de-arquitectura)).

## Limitaciones conocidas

- El correo es único en la base de datos (`@Column(unique = true)`) y además se valida en `UsuarioService`, que responde `409` si ya existe.
- La URL de SoundCloud se guarda por concierto y no por artista, así que se repite si un artista tiene varios conciertos. Los conciertos importados de Ticketmaster no la traen.
- La deduplicación por artista + fecha + ciudad puede juntar dos funciones del mismo artista el mismo día.
