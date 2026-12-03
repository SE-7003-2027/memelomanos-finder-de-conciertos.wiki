# Estado del proyecto

Última revisión: 3 de diciembre de 2026 (`main` en `8d89f3e`, después de #123).

## Funcionalidades

| Funcionalidad | API | Interfaz | Notas |
| ------------- | --- | -------- | ----- |
| Lista de conciertos | Listo | Listo | `GET /conciertos`; en la interfaz, página principal con tarjetas e imagen del evento (#120) |
| Ocultar conciertos pasados y no disponibles | Listo | Listo | Sin `fechaDesde`, la búsqueda empieza en el día de hoy y solo regresa conciertos con `disponible = true` (#122) |
| Detalle de un concierto | Listo | Listo | `GET /conciertos/{id}`; en la interfaz, `/conciertos/:id` (#68) |
| Búsqueda por artista y ciudad | Listo | Listo | `GET /conciertos?artista=&ciudad=`; coincidencias parciales, se pueden combinar (#68) |
| Búsqueda por rango de fechas | Listo | Listo | `GET /conciertos?fechaDesde=&fechaHasta=` (#70); la barra de búsqueda ya tiene los campos de fecha (#93) |
| Opciones de compra | Listo | Listo | `opcionesCompra` en el detalle del concierto, agrupadas por proveedor, con precio mínimo y si es reventa (#117, #123) |
| Enlaces de búsqueda en Superboletos y Viagogo | Listo | Listo | `GET /conciertos/{id}/superboletos` y `/viagogo` regresan una URL de búsqueda por artista; es el Plan B mientras no haya API (#94, #113) |
| Catálogo desde Ticketmaster | Listo | — | Sincronización programada cada 6 horas con la Discovery API (#97, #98). Sin `TICKETMASTER_API_KEY`, el proveedor se desactiva sin errores |
| Agregador de proveedores y deduplicación | Listo | — | `AgregadorConciertosService` consulta en paralelo los proveedores habilitados, con timeout por proveedor, y agrupa por artista + fecha + ciudad normalizados (#117) |
| Sincronización manual | Listo (solo `dev`) | — | `POST /admin/sincronizar`; pide JWT pero todavía no comprueba un rol de administrador |
| Alta, edición y baja de conciertos | Listo | — | `POST /conciertos`, `PUT` y `DELETE /conciertos/{id}`; requieren token. Aceptan `soundcloudUrl` opcional |
| Registro e inicio de sesión | Listo | Listo | `POST /usuarios/registro` con contraseña y `POST /usuarios/login`, que devuelve un token JWT (#72, #76) |
| Perfil de usuario (consultar, editar, eliminar) | Listo | Listo | `/usuarios/perfil` y `/usuarios/{id}`; requieren token (#76) |
| Conciertos favoritos | Listo, versión temporal | Listo | Requieren token pero siguen recibiendo el `usuarioId`. Falta implementar `/usuarios/me/favoritos`, que solo existe en el contrato |
| Escuchar al artista en SoundCloud | Listo | Listo | `GET /artistas/{nombre}/soundcloud` (#90, #92) y reproductor en el detalle (#91). Plan A: API con credenciales; Plan B: oEmbed con la `soundcloudUrl` de los conciertos (ADR-005) |
| SoundCloud sin credenciales (Plan C) | En revisión | — | Buscar URLs probables y verificarlas con oEmbed. ADR en #126 y código en #127 |
| Página de "no encontrado" | — | Listo | Cualquier ruta desconocida de la interfaz muestra `NoEncontradoView` (#116) |
| Roles de usuario (`ADMIN`) | En progreso | — | Rama `107-feature-roles-de-usuario...` (#107). Hoy cualquier JWT válido puede crear, editar y borrar conciertos |
| Artistas más escuchados y conciertos recomendados | Pendiente | — | `/usuarios/me/artistas-top` y `/usuarios/me/conciertos-recomendados`, solo en el contrato. Se pensaron para Spotify; hay que revisarlos ahora que se usa SoundCloud |
| Protección de rutas con JWT | Listo | — | Públicos: registro, login, `GET` de conciertos y artistas, y Swagger. Todo lo demás requiere `Authorization: Bearer <token>` (#72, ADR-004) |
| Configuración de CORS | Listo | — | `WebConfig` permite el servidor de Vite (`localhost:5173`) (#66) |
| Pruebas automatizadas del backend | Listo | — | JUnit 5, Mockito, MockMvc y MockRestServiceServer en `src/test`. JaCoCo exige al menos 78 % de líneas cubiertas, y 80 % en `AgregadorConciertosService` (#117, #119) |
| Pruebas automatizadas del frontend | En revisión | En revisión | Vitest con 85 pruebas y paso `npm test` en el CI (#130). Sube el CI a Node 22 |
| Integración continua | Listo | Listo | GitHub Actions: job `Tests` (`./mvnw test` + reporte de JaCoCo como artifact) y job `Frontend` (`npm ci` + `npm run build`). Acciones en `@v5` (#74, #96, #115, #119) |
| Actualización de dependencias | En revisión | En revisión | Dependabot para Maven, npm y GitHub Actions, con rotación semanal de revisión (#125) |
| Migraciones de base de datos | En revisión | — | Flyway (#124). Mientras tanto, Hibernate ajusta el esquema con `ddl-auto: update` |

## Problemas conocidos

1. **No sabemos si tendremos credenciales de SoundCloud.** Registrar la app requiere una cuenta con Artist Pro. Sin credenciales, el reproductor solo funciona para artistas con `soundcloudUrl` capturada a mano, y casi ningún concierto importado de Ticketmaster la tiene. El Plan C (#126, #127) busca resolverlo.
2. **Cualquier usuario con sesión puede administrar conciertos.** `POST`, `PUT` y `DELETE /conciertos` y `POST /admin/sincronizar` solo piden un JWT válido; los roles llegan con #107.
3. **Dos funciones del mismo artista el mismo día se agrupan en una.** La deduplicación usa artista + fecha + ciudad; si pasa, habrá que agregar el recinto o la hora a la clave (ADR-007, #121).
4. **Nombres de artista con `/`.** Un nombre como `AC/DC` llega codificado como `%2F` y el servidor lo rechaza con `400`, así que el reproductor muestra el estado de error para ese artista. El resto del detalle funciona.
5. **El contrato OpenAPI y los controllers se mantienen por separado.** El plugin de Maven genera interfaces y modelos a partir de `openapi.yml`, pero los controllers escritos a mano no los implementan (ver [Arquitectura](Arquitectura)). Si se cambia uno, hay que acordarse de cambiar el otro.
6. **`docs/pruebas-api.md` está atrasada.** Varios ejemplos de `curl` todavía registran sin contraseña y no mandan el token, y no cubre Superboletos, Viagogo ni `/admin/sincronizar`.
7. **La propiedad del cron se sigue llamando `sincronizacion.ticketmaster.cron`**, aunque desde #117 la sincronización consulta a todos los proveedores habilitados.

## Pendientes de documentación

- Pasar ADR-004, ADR-005 y ADR-006 a `Aceptada` cuando el equipo los apruebe.
- Mergear ADR-007 (#121) y, en otro PR, actualizar sus secciones de deduplicación y cancelaciones, que todavía dicen "se propone" aunque #117 y #122 ya están en `main`.
- Corregir la fila de `Config` en `docs/arquitectura.md`: desde #96 los datos de prueba viven en `datosdeprueba/`.
- Actualizar los ejemplos de `docs/pruebas-api.md` y la colección de Postman con el login, el token y los endpoints nuevos.
- Cuando entre #130, cambiar en el README y en [Cómo empezar](Como-empezar) el requisito de Node 20 a Node 22.22.2 o superior.

## Siguientes pasos sugeridos

1. Terminar los roles de usuario (#107) y proteger la administración de conciertos y `/admin/sincronizar`.
2. Revisar y mergear lo que está en revisión: #121, #124, #125, #126/#127 y #130.
3. Implementar `/usuarios/me/favoritos` y cambiar la interfaz para usarlo en lugar de mandar el `usuarioId`.
4. Permitir capturar la `soundcloudUrl` desde la interfaz cuando exista la pantalla de administración de conciertos.
5. Conseguir acceso a la API de Superboletos o Viagogo para que aporten catálogo al agregador y no solo enlaces de búsqueda.
