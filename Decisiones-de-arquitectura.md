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
| [ADR-006](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/3d8b8f889303f6da02e5349f96371245881ddb5f/docs/adr/006-integracion-con-proveedores.md) | Sincronizar el catálogo de Ticketmaster y definir reglas para integrar proveedores, agrupar eventos repetidos y manejar cancelaciones | Propuesta |

## Cómo escribir un ADR nuevo

1. Copia `docs/adr/template.md` con el siguiente número y un nombre descriptivo, por ejemplo `004-autenticacion-con-jwt.md`.
2. Llena las secciones: Status, Contexto, Decisión y Consecuencias (con sus pros y contras). Si hubo alternativas, descríbelas y explica por qué se descartaron.
3. Empieza con el Status `Propuesta` y ábrelo en un PR para que el equipo lo revise.
4. Cuando el equipo esté de acuerdo, cambia el Status a `Aceptada`.
5. Si una decisión posterior la reemplaza, no borres el ADR original: cambia su Status a `Reemplazada por ADR-XXX`.

## Decisiones pendientes

Estos temas ya aparecen en el proyecto y probablemente necesiten su propio ADR:

- **Credenciales de SoundCloud.** Registrar la app requiere una cuenta con Artist Pro. Mientras nadie del equipo la tenga, el reproductor funciona con oEmbed y la `soundcloudUrl` capturada a mano (ADR-005, #81). Cuando se decida, hay que pasar ADR-005 a `Aceptada`.
- **Caché y token en memoria.** La caché de SoundCloud y su token viven en memoria; si algún día hay varias instancias del backend, habrá que moverlos a un almacenamiento compartido.
- **Migraciones de base de datos.** Hoy el esquema se ajusta solo con `ddl-auto: update`. Antes de tener datos reales conviene adoptar una herramienta de migraciones (por ejemplo Flyway o Liquibase).
- **Disponibilidad de los conciertos.** Ticketmaster ya alimenta el catálogo mediante sincronización programada. Queda pendiente implementar las reglas propuestas en el ADR-006 para manejar conciertos cancelados o retirados del proveedor (#103).
- **Pruebas del frontend.** El backend ya tiene pruebas con JUnit 5, Mockito y MockMvc (`src/test`), y la integración continua las corre en cada PR (#74). La interfaz todavía no tiene herramienta de pruebas (por ejemplo Vitest).
- **Despliegue.** Con dos aplicaciones (backend e interfaz), hay que decidir si se despliegan por separado o si Spring Boot sirve los archivos compilados del frontend. Si se despliegan por separado, el CORS de `WebConfig` (#66) tendrá que permitir el dominio real de la interfaz.

