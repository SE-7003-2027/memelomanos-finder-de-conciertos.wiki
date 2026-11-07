# Estado del proyecto

Última revisión: 7 de noviembre de 2026.

## Funcionalidades

| Funcionalidad | API | Interfaz | Notas |
| ------------- | --- | -------- | ----- |
| Lista de conciertos | Listo | Listo | `GET /conciertos`; en la interfaz, página principal con tarjetas |
| Detalle de un concierto | Listo | Listo | `GET /conciertos/{id}`; en la interfaz, `/conciertos/:id` (#68) |
| Búsqueda por artista y ciudad | Listo | Listo | `GET /conciertos?artista=&ciudad=`; coincidencias parciales, se pueden combinar (#68) |
| Búsqueda por rango de fechas | Listo | Pendiente | `GET /conciertos?fechaDesde=&fechaHasta=` (#70); la barra de búsqueda todavía no tiene campos de fecha |
| Alta, edición y baja de conciertos | Listo | — | `POST /conciertos`, `PUT` y `DELETE /conciertos/{id}`; requieren token. Aceptan `soundcloudUrl` opcional |
| Registro e inicio de sesión | Listo | Listo | `POST /usuarios/registro` con contraseña y `POST /usuarios/login`, que devuelve un token JWT (#72, #76) |
| Perfil de usuario (consultar, editar, eliminar) | Listo | Listo | `/usuarios/perfil` y `/usuarios/{id}`; requieren token (#76) |
| Conciertos favoritos | Listo, versión temporal | Listo | Requieren token pero siguen recibiendo el `usuarioId`. Falta implementar `/usuarios/me/favoritos`, que solo existe en el contrato |
| Escuchar al artista en SoundCloud | En revisión | En revisión | `GET /artistas/{nombre}/soundcloud` (#81) y reproductor en el detalle del concierto (#82). Sin credenciales funciona con oEmbed y la `soundcloudUrl` de los conciertos (ADR-005) |
| Artistas más escuchados y conciertos recomendados | Pendiente | — | `/usuarios/me/artistas-top` y `/usuarios/me/conciertos-recomendados`, solo en el contrato. Se pensaron para Spotify; hay que revisarlos ahora que se usa SoundCloud |
| Protección de rutas con JWT | Listo | — | Públicos: registro, login, consulta de conciertos y de SoundCloud, y Swagger. Todo lo demás requiere `Authorization: Bearer <token>` (#72, ADR-004) |
| Configuración de CORS | Listo | — | `WebConfig` permite el servidor de Vite (`localhost:5173`) (#66) |
| Pruebas automatizadas del backend | Listo | — | Controladores, servicios, seguridad y SoundCloud (con respuestas de ejemplo) en `src/test` (JUnit 5, Mockito, MockMvc y MockRestServiceServer) |
| Pruebas automatizadas del frontend | Pendiente | Pendiente | La interfaz todavía no tiene herramienta de pruebas |
| Integración continua | Listo | — | GitHub Actions corre `./mvnw test` en cada PR (#74) |

## Problemas conocidos

1. **No sabemos si tendremos credenciales de SoundCloud.** Registrar la app requiere una cuenta con Artist Pro. Mientras no haya, el reproductor solo funciona para artistas con `soundcloudUrl` capturada a mano, y no muestra la lista de pistas más escuchadas (ADR-005).
2. **Nombres de artista con `/`.** Un nombre como `AC/DC` llega codificado como `%2F` y el servidor lo rechaza con `400`, así que el reproductor muestra el estado de error para ese artista. El resto del detalle funciona.
3. **El contrato OpenAPI y los controllers se mantienen por separado.** El plugin de Maven genera interfaces y modelos a partir de `openapi.yml`, pero los controllers escritos a mano no los implementan (ver [Arquitectura](Arquitectura)). Si se cambia uno, hay que acordarse de cambiar el otro.
4. **`docs/pruebas-api.md` está atrasada con el login.** Varios ejemplos de `curl` todavía registran sin contraseña y no mandan el token.

## Pendientes de documentación

- Pasar ADR-004 y ADR-005 a `Aceptada` cuando el equipo los apruebe.
- Actualizar los ejemplos de `docs/pruebas-api.md` y la colección de Postman con el login y el token.
- Confirmar con el equipo si se utilizará una API externa de conciertos y documentar la decisión en un ADR y en el PRD.

## Siguientes pasos sugeridos

1. Decidir en #81 si alguien del equipo puede registrar la app de SoundCloud (Artist Pro).
2. Implementar `/usuarios/me/favoritos` y cambiar la interfaz para usarlo en lugar de mandar el `usuarioId`.
3. Agregar los campos de fecha a la barra de búsqueda de la interfaz.
4. Permitir capturar la `soundcloudUrl` desde la interfaz cuando exista la pantalla de administración de conciertos.
5. Decidir si se integra una API externa de conciertos.
