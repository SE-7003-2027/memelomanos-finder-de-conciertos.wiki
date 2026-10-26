# Estado del proyecto

Última revisión: 25 de octubre de 2026.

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
| Pruebas automatizadas | Parcialmente listo | Existen pruebas de controladores, servicios y seguridad en `src/test`; falta verificar su cobertura y ejecución completa |
| Integración continua | Pendiente | Se configurará GitHub Actions para ejecutar `mvn test` en cada Pull Request |
| Configuración de CORS | Pendiente | Se debe permitir la comunicación entre el frontend y el backend |

"Listo (API)" significa que el endpoint existe y está documentado en el contrato; todavía no hay interfaz que lo consuma.

## Pendientes de documentación

- Confirmar con el equipo si se utilizará una API externa de conciertos y documentar la decisión en el PRD.
- Cuando se cree el frontend, agregar sus requisitos y pasos de ejecución al README.

## Problemas conocidos

Estos puntos salen de leer el código; ninguno bloquea el desarrollo, pero conviene resolverlos.

1. **El contrato OpenAPI y los controllers se mantienen por separado.** El plugin de Maven genera interfaces y modelos a partir de `openapi.yml`, pero los controllers escritos a mano no los implementan (ver Arquitectura). Si se cambia uno, hay que acordarse de cambiar el otro.
2. **`GET /usuarios/perfil` no valida el formato del correo.** El contrato declara `format: email`, pero el código solo exige que el parámetro exista; un correo mal escrito responde `404`, no `400`.

## Siguientes pasos sugeridos

1. Crear el frontend (`frontend/` con Vue 3 + Vite) según el ADR-002.
2. Implementar la búsqueda por rango de fechas.
3. Configurar la integración continua para ejecutar `mvn test` en cada Pull Request.
4. Completar la autenticación y definir su estrategia según las decisiones pendientes en Decisiones de arquitectura.
5. Configurar CORS para permitir la comunicación entre el frontend y el backend.
6. Confirmar con el equipo si se integrará una API externa de conciertos.