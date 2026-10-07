# Estado del proyecto

Última revisión: 6 de octubre de 2026.

## Funcionalidades

| Funcionalidad | Estado | Notas |
| ------------- | ------ | ----- |
| Búsqueda de conciertos por artista | Listo (API) | `GET /conciertos?artista=` |
| Búsqueda de conciertos por ciudad | Listo (API) | `GET /conciertos?ciudad=`; se puede combinar con artista |
| Búsqueda de conciertos por fecha | Pendiente | Es un objetivo del PRD, pero la API todavía no tiene filtro por fecha |
| Lista y detalle de conciertos | Listo (API) | `GET /conciertos` y `GET /conciertos/{id}` |
| Alta, edición y baja de conciertos | Listo (API) | `POST /conciertos`, `PUT` y `DELETE /conciertos/{id}` |
| Perfil de usuario (crear, consultar, editar, eliminar) | Listo (API) | `/usuarios/registro`, `/usuarios/perfil`, `/usuarios/{id}` |
| Conciertos favoritos | Listo (API), versión temporal | Recibe el `usuarioId` en la petición; cambiará a `/usuarios/me/favoritos` cuando haya autenticación |
| Autenticación con token Bearer | Pendiente | Solo existe en el contrato; no hay endpoint de login ni campo de contraseña |
| Artistas más escuchados y conciertos recomendados | Pendiente | `/usuarios/me/artistas-top` y `/usuarios/me/conciertos-recomendados`, solo en el contrato |
| Interfaz de usuario | Pendiente | Decidida en el ADR-002 (SPA con Vue); aún no se crea `frontend/` |
| Pruebas automatizadas | Pendiente | No hay carpeta `src/test`; hoy la API se prueba a mano (ver `docs/pruebas-api.md`) |

"Listo (API)" significa que el endpoint existe y está documentado en el contrato; todavía no hay interfaz que lo consuma.

## Pendientes de documentación

- El PRD tiene secciones marcadas para completar: la oportunidad de negocio, las métricas de éxito y las dependencias externas (por ejemplo, una API de conciertos como Ticketmaster o Songkick).
- Cuando se cree el frontend, agregar sus requisitos y pasos de ejecución al README.

## Problemas conocidos

Estos puntos salen de leer el código; ninguno bloquea el desarrollo, pero conviene resolverlos.

1. **Los datos de prueba se vuelven a insertar en cada arranque.** `DatosDePruebaConfig` y `UsuarioDatosDePruebaConfig` guardan registros siempre que la aplicación inicia, y la base conserva los datos entre reinicios (Hibernate usa `ddl-auto: update` y Docker Compose guarda un volumen). Resultado: conciertos y usuarios repetidos. Como ya existe `POST /conciertos`, una salida es borrar estas clases (el comentario de `DatosDePruebaConfig` ya lo sugiere); otra, insertar solo si la tabla está vacía.
2. **El correo del usuario no es único a nivel de base de datos.** La unicidad solo se valida en `UsuarioService`. Con correos repetidos (por el punto 1), `GET /usuarios/perfil` puede fallar con `500`, porque la consulta por correo espera un solo resultado. Agregar una restricción de unicidad en la columna y manejar la violación ayudaría.
3. **El contrato OpenAPI y los controllers se mantienen por separado.** El plugin de Maven genera interfaces y modelos a partir de `openapi.yml`, pero los controllers escritos a mano no los implementan (ver [Arquitectura](Arquitectura)). Si se cambia uno, hay que acordarse de cambiar el otro.
4. **`GET /usuarios/perfil` no valida el formato del correo.** El contrato declara `format: email`, pero el código solo exige que el parámetro exista; un correo mal escrito responde `404`, no `400`.

## Siguientes pasos sugeridos

1. Crear el frontend (`frontend/` con Vue 3 + Vite) según el ADR-002.
2. Resolver los problemas conocidos 1 y 2.
3. Agregar la búsqueda por fecha.
4. Escribir las primeras pruebas automatizadas. `spring-boot-starter-test` ya está en el `pom.xml`, así que se puede empezar con pruebas de los servicios y de los controllers.
5. Diseñar la autenticación (ver las decisiones pendientes en [Decisiones de arquitectura](Decisiones-de-arquitectura)).
6. Completar las secciones pendientes del PRD.
