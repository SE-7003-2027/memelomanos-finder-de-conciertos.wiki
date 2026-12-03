# Referencia de la API

URL base: `http://localhost:8080/api/v1`

El contrato completo está en `src/main/resources/static/openapi.yml` y se puede explorar en Swagger UI: `http://localhost:8080/swagger-ui/index.html`. Para ejemplos de cómo probar cada endpoint, ver `docs/pruebas-api.md` en el repositorio.

## Conciertos

| Método | Ruta | Qué hace | Entrada | Éxito | Errores |
| ------ | ---- | -------- | ------- | ----- | ------- |
| GET | `/conciertos` | Lista los conciertos, con filtros opcionales | Query: `artista`, `ciudad`, `fechaDesde`, `fechaHasta` | `200` | `400` |
| POST | `/conciertos` | Crea un concierto | Body: `ConciertoRequest` | `201` | `400` |
| GET | `/conciertos/{id}` | Consulta un concierto | — | `200` | `404` |
| PUT | `/conciertos/{id}` | Reemplaza los datos de un concierto | Body: `ConciertoRequest` | `200` | `400`, `404` |
| DELETE | `/conciertos/{id}` | Elimina un concierto | — | `204` | `404` |
| GET | `/conciertos/{id}/superboletos` | URL de búsqueda del artista en Superboletos | — | `200` | `404` |
| GET | `/conciertos/{id}/viagogo` | URL de búsqueda del artista en Viagogo | — | `200` | `404` |

Reglas a tener en cuenta:

- **Solo conciertos vigentes:** si no se manda `fechaDesde`, la búsqueda empieza en el día de hoy (hora de la Ciudad de México). Además, `GET /conciertos` solo regresa conciertos con `disponible = true`; los cancelados o retirados por el proveedor se ocultan, pero siguen visibles en los favoritos y en `GET /conciertos/{id}` (#122).
- **Búsqueda:** `artista` y `ciudad` encuentran coincidencias parciales e ignoran mayúsculas. Si se envían los dos, se aplican ambos. Un filtro vacío o de solo espacios se ignora.
- **Fechas:** `fechaDesde` y `fechaHasta` usan `YYYY-MM-DD` y son inclusivas. Una fecha inválida o `fechaDesde` posterior a `fechaHasta` responde `400`. Los resultados se ordenan por fecha.
- **Cuerpo estricto:** `ConciertoRequest` exige `artista`, `fecha`, `ciudad` y `lugar` (sin vacíos) y rechaza cualquier campo extra, incluido `id`. `soundcloudUrl` es opcional; si se manda, debe ser una URL `https://soundcloud.com/...`.
- **Token:** `POST`, `PUT` y `DELETE` de conciertos requieren `Authorization: Bearer <token>` y sin él responden `401`; todos los `GET` son públicos. Todavía no se comprueba el rol `ADMIN` (#107).
- **Superboletos y Viagogo:** responden `{"urlBusqueda": "https://..."}` con una búsqueda por el nombre del artista. No consultan ninguna API; son el Plan B mientras no tengamos acceso (#94, #113).
- **Eliminar un concierto** lo quita primero de los favoritos de todos los usuarios que lo tenían y después lo borra, todo en una misma transacción.

## Artistas

| Método | Ruta | Qué hace | Entrada | Éxito | Errores |
| ------ | ---- | -------- | ------- | ----- | ------- |
| GET | `/artistas/{nombre}/soundcloud` | Perfil del artista en SoundCloud: URL, avatar, reproductor embebible y pistas más escuchadas | Path: `nombre` (codificado, por ejemplo `Bad%20Bunny`) | `200` | `400`, `404` |

Reglas a tener en cuenta (ver [ADR-005](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/005-integracion-con-soundcloud.md)):

- **Público:** no requiere token.
- **Dos planes:** si el backend tiene `SOUNDCLOUD_CLIENT_ID` y `SOUNDCLOUD_CLIENT_SECRET`, busca al artista en la API y regresa hasta 5 pistas (`"fuente": "api"`). Si no, usa oEmbed con la `soundcloudUrl` guardada en algún concierto del artista y `pistas` viene vacía (`"fuente": "oembed"`).
- **`404`, nunca `500`:** si el artista no tiene perfil o SoundCloud falla, responde `404` con el formato de error común.
- **Caché:** cada respuesta exitosa se guarda 24 horas por artista (sin distinguir mayúsculas).

## Administración

| Método | Ruta | Qué hace | Entrada | Éxito | Errores |
| ------ | ---- | -------- | ------- | ----- | ------- |
| POST | `/admin/sincronizar` | Ejecuta la sincronización del catálogo en ese momento | — | `200` | `401` |

Reglas a tener en cuenta:

- **Solo en el perfil `dev`.** En otros perfiles el endpoint no existe. Pide token, pero todavía no comprueba un rol de administrador.
- **Respuesta:** `{"procesados": 120}`, el número de conciertos guardados o actualizados.
- **Cómo sincroniza:** consulta en paralelo a todos los proveedores habilitados (hoy, Ticketmaster), con un tiempo límite por proveedor (`AGREGADOR_TIMEOUT`, 10 s por defecto). Si uno falla o se tarda, se omite y se guardan los demás. Los conciertos repetidos entre proveedores se agrupan por artista + fecha + ciudad, y sus enlaces quedan en `opcionesCompra` (#117).
- **Disponibilidad:** un evento cancelado por el proveedor, o que ya no aparece en una descarga completa y no vacía de su fuente, se marca `disponible = false`. Nunca se borra, para no perder favoritos (#122).
- **Programada:** además del endpoint, corre sola cada 6 horas; el horario se cambia con `TICKETMASTER_SINCRONIZACION_CRON`. En las pruebas automatizadas (perfil `test`) el cron está desactivado.

## Usuarios

| Método | Ruta | Qué hace | Entrada | Éxito | Errores |
| ------ | ---- | -------- | ------- | ----- | ------- |
| POST | `/usuarios/registro` | Registra un usuario | Body: `nombre`, `correo`, `password` (mínimo 8) | `201` | `400`, `409` |
| POST | `/usuarios/login` | Inicia sesión y devuelve un token JWT | Body: `correo`, `password` | `200` | `400`, `401` |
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
- **Token:** todo lo de usuarios, salvo registro y login, requiere `Authorization: Bearer <token>`; sin token responde `401` (ADR-004).
- **`/usuarios/favoritos` es temporal:** requiere token pero todavía recibe el `usuarioId` en el body. Se reemplazará por `/usuarios/me/favoritos`.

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
  "lugar": "Auditorio Nacional",
  "soundcloudUrl": null,
  "disponible": true,
  "fuente": "TICKETMASTER",
  "idExterno": "Z7r9jZ1A7...",
  "latitud": 19.424800000,
  "longitud": -99.194700000,
  "urlCompra": "https://www.ticketmaster.com.mx/...",
  "imagenUrl": "https://s1.ticketm.net/dam/...jpg",
  "precioMinimo": 850.00,
  "opcionesCompra": [
    {
      "id": 11,
      "fuente": "TICKETMASTER",
      "url": "https://www.ticketmaster.com.mx/...",
      "precioMinimo": 850.00,
      "esReventa": false
    }
  ]
}
```

La `fecha` usa el formato `YYYY-MM-DD`. Los conciertos capturados a mano tienen `fuente`, `idExterno`, coordenadas, enlaces, precio y `opcionesCompra` vacíos o `null`; esos campos los llena la sincronización. `disponible` es de solo lectura.

En `ConciertoRequest` (cuerpo de POST y PUT) solo se envían `artista`, `fecha`, `ciudad`, `lugar` y, opcionalmente, `soundcloudUrl`. Cualquier otro campo responde `400`.

**OpcionCompra** (dentro de `opcionesCompra`)

| Campo | Qué es |
| ----- | ------ |
| `fuente` | Proveedor que vende los boletos, por ejemplo `TICKETMASTER` |
| `url` | Enlace directo de compra; puede ser `null` |
| `precioMinimo` | Precio mínimo que reportó el proveedor; puede ser `null` |
| `esReventa` | `true` si es un mercado de reventa (por ejemplo, Viagogo o StubHub) |

**ArtistaSoundCloud** (respuesta de `/artistas/{nombre}/soundcloud`)

```json
{
  "artista": "Queen",
  "perfilUrl": "https://soundcloud.com/ejemplo-artista",
  "avatarUrl": "https://i1.sndcdn.com/avatars-...-large.jpg",
  "widgetUrl": "https://w.soundcloud.com/player/?url=https%3A%2F%2Fsoundcloud.com%2Fejemplo-artista&show_comments=false&visual=false",
  "pistas": [
    { "titulo": "Ejemplo de pista", "url": "https://soundcloud.com/ejemplo-artista/ejemplo-de-pista", "duracionMs": 354000 }
  ],
  "fuente": "api"
}
```

`widgetUrl` es la URL que se pone en el `src` de un `iframe`. `avatarUrl` puede ser `null`.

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
| `401 Unauthorized` | Falta el token, es inválido o expiró (en cualquier ruta protegida, incluidas la administración de conciertos y `/admin/sincronizar`), o el correo y la contraseña del login no coinciden |
| `404 Not Found` | El usuario o el concierto no existen (también en `/superboletos` y `/viagogo`), el favorito no pertenece al usuario, o el artista no tiene perfil en SoundCloud |
| `409 Conflict` | El correo ya está registrado por otro usuario |

El texto de `mensaje` en los errores de validación depende del idioma de la JVM, así que conviene que los clientes se apoyen en `status` y no en el texto.
