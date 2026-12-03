# Decisiones de arquitectura

Las decisiones importantes de diseño se documentan como ADR (Architecture Decision Record) en la carpeta `docs/adr/` del repositorio. Cada ADR explica el contexto, la decisión tomada y sus consecuencias, para que quien llegue después entienda por qué el proyecto es como es.

## Índice

| ADR | Decisión | Estado |
| --- | -------- | ------ |
| [ADR-001](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/001-eleccion-de-stack-backend.md) | Java 21 + Spring Boot, gestionado con Maven, como stack de backend | Aceptada |
| [ADR-002](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/002-eleccion-de-interfaz-grafica.md) | Aplicación web desacoplada (SPA con Vue 3 + Vite) como interfaz gráfica; se descartaron Java Swing y Thymeleaf | Aceptada |
| [ADR-003](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/003-eleccion-de-base-de-datos.md) | PostgreSQL como base de datos | Aceptada |
| [ADR-004](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/004-estrategia-de-autenticacion.md) | Login con correo y contraseña, tokens JWT guardados en memoria y roles `USER` y `ADMIN` | Propuesta |
| [ADR-005](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/005-integracion-con-soundcloud.md) | SoundCloud (en lugar de Spotify) para escuchar al artista: API con Client Credentials si hay credenciales, oEmbed público si no | Propuesta |
| [ADR-006](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/006-integraciones-externas.md) | Arquitectura base para integraciones de conciertos: patrón Adaptador con la interfaz `ProveedorConciertos`, persistencia idempotente por `(fuente, idExterno)`, API keys en variables de entorno y aislamiento de fallas por proveedor | Propuesta |

### En revisión

| ADR | Qué propone | PR |
| --- | ----------- | -- |
| ADR-007 | Sincronización del catálogo cada 6 horas, deduplicación por artista + fecha + ciudad, y cuándo marcar un concierto como no disponible sin perder favoritos | [#121](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/pull/121) |
| ADR-005 (actualización) | Plan C de SoundCloud (URLs probables verificadas con oEmbed) y el nuevo orden: URL manual → Plan A → Plan C | [#126](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/pull/126) |

## Cómo escribir un ADR nuevo

1. Copia `docs/adr/template.md` con el siguiente número y un nombre descriptivo, por ejemplo `004-autenticacion-con-jwt.md`.
2. Llena las secciones: Status, Contexto, Decisión y Consecuencias (con sus pros y contras). Si hubo alternativas, descríbelas y explica por qué se descartaron.
3. Empieza con el Status `Propuesta` y ábrelo en un PR para que el equipo lo revise.
4. Cuando el equipo esté de acuerdo, cambia el Status a `Aceptada`.
5. Si una decisión posterior la reemplaza, no borres el ADR original: cambia su Status a `Reemplazada por ADR-XXX`.

## Decisiones pendientes

Estos temas ya aparecen en el proyecto y probablemente necesiten su propio ADR:

- **Credenciales de SoundCloud.** Registrar la app requiere una cuenta con Artist Pro. Mientras nadie del equipo la tenga, el reproductor funciona con oEmbed y la `soundcloudUrl` capturada a mano; el Plan C (#126, #127) intenta encontrar al artista sin credenciales. Cuando se decida, hay que pasar ADR-005 a `Aceptada`.
- **Caché y token en memoria.** La caché de SoundCloud y su token viven en memoria; si algún día hay varias instancias del backend, habrá que moverlos a un almacenamiento compartido. Lo mismo pasa con el bloqueo `synchronized` de la sincronización, que solo evita carreras dentro de una instancia.
- **Migraciones de base de datos.** Hoy el esquema se ajusta solo con `ddl-auto: update`. Hay una propuesta con Flyway en #124; si entra antes que otros cambios de entidades, cada PR tendrá que traer su migración (por ejemplo, la tabla `opcion_compra`).
- **Roles y administración.** ADR-004 define los roles `USER` y `ADMIN`, pero todavía no se aplican: cualquier JWT puede administrar conciertos y sincronizar. Se está trabajando en #107.
- **Clave de deduplicación.** Artista + fecha + ciudad puede juntar dos funciones del mismo día. Si pasa, habrá que decidir si se agrega el recinto o la hora (ADR-007).
- **Pruebas del frontend.** El backend tiene JUnit 5, Mockito y MockMvc con cobertura mínima en JaCoCo. Para la interfaz hay una propuesta con Vitest en #130.
- **Despliegue.** Con dos aplicaciones (backend e interfaz), hay que decidir si se despliegan por separado o si Spring Boot sirve los archivos compilados del frontend. Si se despliegan por separado, el CORS de `WebConfig` (#66) tendrá que permitir el dominio real de la interfaz.

## Decisiones ya resueltas

- **Origen de los datos de conciertos.** Se integró la Discovery API de Ticketmaster como fuente del catálogo (#97, #98), con una sincronización programada y un agregador que permite sumar más proveedores (ADR-006, #117). Superboletos y Viagogo ofrecen por ahora enlaces de búsqueda.
