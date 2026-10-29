# Estado del proyecto
 
Última revisión: 28 de octubre de 2026.
 
## Funcionalidades
 
| Funcionalidad | API | Interfaz | Notas |
| ------------- | --- | -------- | ----- |
| Lista de conciertos | Listo | Listo | `GET /conciertos`; en la interfaz, página principal con tarjetas |
| Detalle de un concierto | Listo | Listo | `GET /conciertos/{id}`; en la interfaz, `/conciertos/:id` (#68) |
| Búsqueda por artista y ciudad | Listo | Listo | `GET /conciertos?artista=&ciudad=`; coincidencias parciales, se pueden combinar (#68) |
| Búsqueda por rango de fechas | Listo | Pendiente | `GET /conciertos?fechaDesde=&fechaHasta=` (#70); la barra de búsqueda todavía no tiene campos de fecha |
| Alta, edición y baja de conciertos | Listo | — | `POST /conciertos`, `PUT` y `DELETE /conciertos/{id}`; requieren token |
| Registro e inicio de sesión | Listo | No funciona | `POST /usuarios/registro` pide contraseña y `POST /usuarios/login` devuelve un token JWT (#72). La interfaz todavía registra sin contraseña y entra solo con el correo (ver Problemas conocidos) |
| Perfil de usuario (consultar, editar, eliminar) | Listo | No funciona | `/usuarios/perfil` y `/usuarios/{id}`; ahora requieren token y la interfaz todavía no lo envía |
| Conciertos favoritos | Listo, versión temporal | No funciona | Requieren token; siguen recibiendo el `usuarioId` en la petición. Falta implementar `/usuarios/me/favoritos`, que solo existe en el contrato |
| Artistas más escuchados y conciertos recomendados | Pendiente | — | `/usuarios/me/artistas-top` y `/usuarios/me/conciertos-recomendados`, solo en el contrato |
| Protección de rutas con JWT | Listo | — | Públicos: registro, login, consulta de conciertos y Swagger. Todo lo demás requiere `Authorization: Bearer <token>` (#72, ADR-004) |
| Configuración de CORS | Listo, con detalle | — | Configurado en `WebConfig` (#66), pero permite el origen `localhost:4200` (Angular) en lugar de `localhost:5173` (Vite). En desarrollo no afecta porque se usa el proxy de Vite |
| Pruebas automatizadas del backend | Listo | — | Pruebas de controladores, servicios y seguridad en `src/test` (JUnit 5, Mockito y MockMvc) |
| Pruebas automatizadas del frontend | Pendiente | Pendiente | La interfaz todavía no tiene herramienta de pruebas |
| Integración continua | En revisión | — | Workflow de GitHub Actions que corre `./mvnw test` en cada PR, en el PR #74 |
 
## Problemas conocidos
 
1. **La interfaz no está conectada al login.** Desde el #72 el backend pide contraseña al registrarse y un token JWT para el perfil y los favoritos, pero la interfaz sigue funcionando como antes del login: registra solo con nombre y correo, "entra" buscando el perfil por correo y no envía el token. Por eso, en `main`, el registro, el perfil y los favoritos de la interfaz responden con error. Para resolverlo hay que agregar el campo de contraseña al registro, cambiar "Entrar" para que use `POST /usuarios/login`, guardar el token y enviarlo desde `frontend/src/api/cliente.js` (ya hay un `TODO` marcado en ese archivo).
2. **CORS apunta al puerto de Angular.** `WebConfig` permite `http://localhost:4200`, pero la interfaz es Vue con Vite (`http://localhost:5173`). No afecta en desarrollo por el proxy de Vite, pero hay que corregirlo antes de desplegar la interfaz por separado.
3. **El contrato OpenAPI y los controllers se mantienen por separado.** El plugin de Maven genera interfaces y modelos a partir de `openapi.yml`, pero los controllers escritos a mano no los implementan (ver [Arquitectura](Arquitectura)). Si se cambia uno, hay que acordarse de cambiar el otro.
## Pendientes de documentación
 
- Confirmar con el equipo si se utilizará una API externa de conciertos y documentar la decisión en un ADR y en el PRD.
- Actualizar la [Referencia de la API](Referencia-de-la-API) con el endpoint de login, los filtros por fecha y qué endpoints requieren token.
## Siguientes pasos sugeridos
 
1. Conectar la interfaz al login: contraseña en el registro, pantalla de inicio de sesión con `POST /usuarios/login` y envío del token en cada petición.
2. Implementar `/usuarios/me/favoritos` y cambiar la interfaz para usarlo en lugar de mandar el `usuarioId`.
3. Mergear la integración continua (#74).
4. Corregir el origen permitido de CORS a `http://localhost:5173`.
5. Agregar los campos de fecha a la barra de búsqueda de la interfaz.
6. Decidir si se integra una API externa de conciertos.
 