# Referencia de la API

URL base: `http://localhost:8080/api/v1`

El contrato completo está en `src/main/resources/static/openapi.yml` y se puede explorar en Swagger UI: `http://localhost:8080/swagger-ui/index.html`. Para ejemplos de cómo probar cada endpoint, ver `docs/pruebas-api.md` en el repositorio.

## Conciertos

| Método | Ruta | Qué hace | Entrada | Éxito | Errores |
| ------ | ---- | -------- | ------- | ----- | ------- |
| GET | `/conciertos` | Lista los conciertos, con filtros opcionales | Query: `artista`, `ciudad` | `200` | — |
| POST | `/conciertos` | Crea un concierto | Body: `ConciertoRequest` | `201` | `400` |
| GET | `/conciertos/{id}` | Consulta un concierto | — | `200` | `404` |
| PUT | `/conciertos/{id}` | Reemplaza los datos de un concierto | Body: `ConciertoRequest` | `200` | `400`, `404` |
| DELETE | `/conciertos/{id}` | Elimina un concierto | — | `204` | `404` |

Reglas a tener en cuenta:

- **Búsqueda:** `artista` y `ciudad` encuentran coincidencias parciales e ignoran mayúsculas. Si se envían los dos, se aplican ambos. Un filtro vacío o de solo espacios se ignora.
- **Cuerpo estricto:** `ConciertoRequest` exige los cuatro campos (sin vacíos) y rechaza cualquier campo extra, incluido `id`.
- **Eliminar un concierto** lo quita primero de los favoritos de todos los usuarios que lo tenían y después lo borra, todo en una misma transacción.

## Usuarios

| Método | Ruta | Qué hace | Entrada | Éxito | Errores |
| ------ | ---- | -------- | ------- | ----- | ------- |
| POST | `/usuarios/registro` | Registra un usuario | Body: `nombre`, `correo` | `201` | `400`, `409` |
| GET | `/usuarios/perfil` | Consulta un usuario por correo | Query: `correo` (obligatorio) | `200` | `400`, `404` |
| POST | `/usuarios/favoritos` | Marca un concierto como favorito | Body: `usuarioId`, `conciertoId` | `200` | `400`, `404` |
| GET | `/usuarios/{id}` | Consulta un usuario por ID | — | `200` | `404` |
| PUT | `/usuarios/{id}` | Actualiza nombre y correo | Body: `nombre`, `correo` | `200` | `400`, `404`, `409` |
| DELETE | `/usuarios/{id}` | Elimina un usuario | — | `204` | `404` |
| GET | `/usuarios/{id}/favoritos` | Lista los conciertos favoritos | — | `200` | `404` |
| DELETE | `/usuarios/{id}/favoritos/{conciertoId}` | Quita un concierto de favoritos | — | `204` | `404` |

Reglas a tener en cuenta:

- **Correo único:** al registrar o actualizar, si el correo ya pertenece a otro usuario se responde `409`.
- **Favoritos sin duplicados:** marcar como favorito un concierto que ya lo es responde `200` y no lo repite.
- **`404` en favoritos:** al quitar un favorito, se responde `404` si el usuario o el concierto no existen, o si el concierto no estaba entre los favoritos del usuario.
- **`/usuarios/favoritos` es temporal:** recibe el `usuarioId` en el body porque todavía no hay autenticación. Cuando exista login, se reemplazará por `/usuarios/me/favoritos`.

## Endpoints planeados (solo en el contrato)

Requieren autenticación con token Bearer (JWT) y todavía no están implementados:

| Método | Ruta | Qué hará |
| ------ | ---- | -------- |
| POST | `/usuarios/me/favoritos` | Agregar un favorito al usuario autenticado |
| DELETE | `/usuarios/me/favoritos/{conciertoId}` | Quitar un favorito del usuario autenticado |
| GET | `/usuarios/me/artistas-top` | Artistas más escuchados (parámetro `limit`, por defecto 10) |
| GET | `/usuarios/me/conciertos-recomendados` | Conciertos recomendados según los artistas favoritos (filtro opcional `ciudad`) |

## Formatos de datos

**Concierto** (respuesta)

```json
{
  "id": 4,
  "artista": "Queen",
  "fecha": "2027-02-20",
  "ciudad": "CDMX",
  "lugar": "Auditorio Nacional"
}
```

La `fecha` usa el formato `YYYY-MM-DD`. En `ConciertoRequest` (cuerpo de POST y PUT) se envían los mismos campos, menos `id`.

**Usuario** (respuesta)

```json
{
  "id": 3,
  "nombre": "Usuario de Prueba",
  "correo": "usuario.prueba@example.com",
  "favoritos": []
}
```

`favoritos` es una lista de conciertos con el formato anterior.

## Errores

Todos los errores tienen el mismo formato:

```json
{
  "status": 404,
  "error": "Not Found",
  "mensaje": "Usuario no encontrado",
  "timestamp": "2026-10-01T12:00:00"
}
```

| Código | Cuándo ocurre |
| ------ | ------------- |
| `400 Bad Request` | Faltan datos, el formato es incorrecto, hay campos que no pertenecen al contrato, el JSON está mal formado o falta un parámetro obligatorio |
| `404 Not Found` | El usuario o el concierto no existen, o el favorito no pertenece al usuario |
| `409 Conflict` | El correo ya está registrado por otro usuario |

El texto de `mensaje` en los errores de validación depende del idioma de la JVM, así que conviene que los clientes se apoyen en `status` y no en el texto.
