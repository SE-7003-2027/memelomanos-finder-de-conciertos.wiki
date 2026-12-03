# Arquitectura

La referencia completa de arquitectura vive en el repositorio, junto al código, para que se actualice en el mismo PR que cambia el sistema:

**→ [docs/arquitectura.md](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/arquitectura.md)**

Ahí encuentras:

- La visión general: interfaz en Vue, backend en Spring Boot y PostgreSQL.
- Las capas del backend y qué hace cada paquete.
- El flujo de una petición, con un diagrama de secuencia.
- El manejo de errores y la tabla de excepciones con su código HTTP.
- El prefijo `/api/v1` y la relación entre el contrato OpenAPI y el código.
- La estructura del frontend y cómo habla con la API.

Para las integraciones externas, ver también los ADRs en [Decisiones de arquitectura](Decisiones-de-arquitectura): SoundCloud (ADR-005), la base común de proveedores de conciertos (ADR-006) y la sincronización del catálogo (ADR-007, en revisión en #121).

Páginas relacionadas en esta wiki: [Modelo de datos](Modelo-de-datos), [Referencia de la API](Referencia-de-la-API) y [Decisiones de arquitectura](Decisiones-de-arquitectura).
