# Problemas comunes

Errores frecuentes al levantar y probar el proyecto, y cómo resolverlos. Para los pasos completos de instalación, ver el README del repositorio.

## Al levantar la base de datos

**`Cannot connect to the Docker daemon` o `docker: command not found`**
Docker no está corriendo. Si usas Colima, ejecuta `colima start` (hay que hacerlo cada vez que reinicias la computadora). Si usas Docker Desktop u OrbStack, abre la aplicación y espera a que diga que está lista.

**`permission denied` al acceder a `/var/run/docker.sock`**
Tu usuario no tiene permiso para usar Docker. Puedes ejecutar el comando con `sudo` (`sudo docker compose up -d`) o agregar tu usuario al grupo `docker` (`sudo usermod -aG docker $USER`) y volver a iniciar sesión.

**El puerto `5432` ya está en uso**
Ya hay un PostgreSQL (o un contenedor `postgres`) usando ese puerto, así que `docker compose` no puede arrancar el suyo. No uses Docker Compose: reutiliza tu base y pasa tus credenciales con las variables `DB_URL`, `DB_USER` y `DB_PASSWORD` (README, opciones B y C).

**`Connection to localhost:5432 refused` al arrancar el backend**
La base de datos no está encendida. Con el contenedor del proyecto: `docker compose up -d` (y antes `colima start` si usas Colima). Con el contenedor de otra materia: `docker start postgres`. Comprueba con `docker ps` que aparezca y diga `Up`.

**`password authentication failed for user "..."`**
El usuario o la contraseña que recibe el backend no existen en esa base. El caso más común: levantaste el contenedor del proyecto (`postgres_conciertos`) pero corriste el backend con variables de entorno de otra base. Con el contenedor del proyecto corre solo `./mvnw spring-boot:run`, sin `DB_URL`, `DB_USER` ni `DB_PASSWORD`. Revisa también que no las tengas guardadas en la configuración de IntelliJ.

**`database "finder_conciertos" does not exist`**
Tu PostgreSQL está encendido pero no tiene la base del proyecto. Créala (README, opciones B y C) y vuelve a arrancar el backend.

**La aplicación no se conecta a la base de datos por otra razón**
Revisa lo siguiente:

- Si usas Docker Compose, no necesitas variables de entorno: la aplicación usa por defecto `jdbc:postgresql://localhost:5432/finder_conciertos`, usuario `usuario` y contraseña `password`, que coinciden con `compose.yml`.
- Si usas un PostgreSQL propio, la base `finder_conciertos` debe existir y las variables `DB_URL`, `DB_USER` y `DB_PASSWORD` deben apuntar a ella.
- Confirma que el contenedor o servicio está corriendo (`docker ps`).

## Al arrancar la aplicación

**`invalid target release: 21` o `release version 21 not supported`**
Estás usando un JDK anterior a 21. Revisa con `java -version` e instala Java 21.

**`./mvnw: Permission denied`**
El script perdió el permiso de ejecución (suele pasar al descomprimir un zip). Ejecuta `chmod +x mvnw`. En Windows usa `mvnw.cmd`.

**El puerto `8080` ya está en uso**
Arranca la aplicación en otro puerto, por ejemplo `SERVER_PORT=8081 ./mvnw spring-boot:run`, y usa ese puerto en las URLs de prueba.

**`404 Not Found` al abrir `http://localhost:8080/`**
Es normal: no hay ningún endpoint en la raíz. Prueba `http://localhost:8080/api/v1/conciertos` o Swagger UI en `http://localhost:8080/swagger-ui/index.html`.

## Al levantar la interfaz

**`npm: command not found`**
No tienes Node.js instalado o la terminal no lo encuentra. Instala Node 20 o más reciente desde [nodejs.org](https://nodejs.org) (o con `brew install node`) y abre una terminal nueva.

**Avisos de npm al instalar (`allow-scripts`, `New major version of npm available`)**
Son avisos, no errores. Si al final `npm run dev` muestra `VITE ... ready` y la dirección `http://localhost:5173/`, todo está bien.

**La página dice "No se pudo conectar con el servidor"**
La interfaz está corriendo pero el backend no. Levántalo en otra terminal con `./mvnw spring-boot:run` y recarga la página. Vite reenvía `/api` a `http://localhost:8080`, así que el backend tiene que estar en ese puerto.

**Vite abre en `5174` en lugar de `5173`**
Ya tenías otra copia de la interfaz corriendo en `5173`. Cierra esa terminal o usa la dirección que muestra Vite.

## Al probar la API

**Aparecen conciertos o usuarios repetidos**
Los datos de prueba solo se insertan si no existen, así que en una base nueva no deberían repetirse. Si ves repetidos, es probable que vengan de una versión anterior de la aplicación que los insertaba en cada arranque. Para empezar desde cero con la base de Docker:

```bash
docker compose down -v
docker compose up -d
```

Con un PostgreSQL propio, elimina y vuelve a crear la base `finder_conciertos`.

**`GET /usuarios/perfil` responde `500` con un correo de prueba**
Probablemente tu base tiene usuarios repetidos con ese correo, creados por una versión anterior (ver el problema anterior): la consulta espera un solo resultado. Reinicia la base como se indicó arriba.

**El usuario que registré no tiene el `id` 1**
Es lo esperado: los IDs `1` y `2` los ocupan los usuarios de prueba. Usa el `id` que devuelve el registro. Evita actualizar o eliminar al usuario `1` sin querer.

**Un concierto que creé no aparece en la lista**
`GET /conciertos` solo muestra conciertos de hoy en adelante y con `disponible = true` (#122). Si le pusiste una fecha pasada, no aparece en la búsqueda, aunque sí lo puedes abrir con `GET /conciertos/{id}`. Usa una fecha futura o manda `fechaDesde` en la búsqueda.

**`./mvnw test` pasa las pruebas pero termina en `BUILD FAILURE` por cobertura**
JaCoCo exige al menos 78 % de cobertura de líneas (y 80 % en `AgregadorConciertosService`). Busca en la salida `Coverage checks have not been met`, abre `target/site/jacoco/index.html` para ver qué clases bajaron y agrega pruebas para el código nuevo.

**Cambié `openapi.yml` y Swagger UI no lo refleja**
Swagger UI lee el archivo que Spring sirve desde los recursos compilados. Reinicia la aplicación (o recompila desde el IDE) después de editarlo.

## Ticketmaster y sincronización

**No aparecen conciertos de Ticketmaster, solo los de prueba**
Revisa, en orden:

- Que `TICKETMASTER_API_KEY` esté cargada en la **misma** terminal donde corres `./mvnw spring-boot:run` (`echo ${#TICKETMASTER_API_KEY}` debe mostrar un número mayor que 0) y que `TICKETMASTER_HABILITADO` no sea `false`.
- Que ya haya corrido una sincronización. La programada corre cada 6 horas; para no esperar, llama a `POST /api/v1/admin/sincronizar` con tu token (solo en el perfil `dev`).
- El log del backend: si aparece `Ticketmaster rechazó la consulta con HTTP 401`, la clave está mal; con `HTTP 429`, se alcanzó el límite de la API y hay que esperar.

**`read: -p: no coprocess` al cargar la clave en macOS**
El comando `read -rsp` del README es de Bash, y la terminal de macOS usa zsh. En zsh usa `read -rs "TICKETMASTER_API_KEY?Clave de Ticketmaster: "` y luego `export TICKETMASTER_API_KEY` (ver [Cómo empezar](Como-empezar)).

**`POST /admin/sincronizar` responde `404`**
El endpoint solo existe en el perfil `dev`. Revisa que no tengas `SPRING_PROFILES_ACTIVE` con otro valor.

**`POST /admin/sincronizar` responde `401`**
Falta el token. Inicia sesión con `POST /usuarios/login` y manda `Authorization: Bearer <token>`.

**En el log aparece `El proveedor '...' excedió el tiempo límite`**
Ese proveedor tardó más que `AGREGADOR_TIMEOUT` (10 s por defecto) y se omitió en esa sincronización; los demás sí se guardan. Si pasa siempre, sube el valor, por ejemplo `AGREGADOR_TIMEOUT=30s`.

**Un concierto desapareció de la búsqueda después de sincronizar**
El proveedor lo canceló o ya no venía en una descarga completa, así que se marcó como no disponible. No se borra: si era favorito de alguien, sigue en su perfil.

## SoundCloud

**El reproductor dice "Este artista no tiene perfil en SoundCloud"**
El endpoint `/artistas/{nombre}/soundcloud` respondió `404`. Sin credenciales de la API, solo funciona para artistas con `soundcloudUrl` en algún concierto; ni los datos de prueba ni los conciertos de Ticketmaster la traen. Agrégala con `PUT /conciertos/{id}` (ver `docs/pruebas-api.md`, sección 3.14). Con credenciales, revisa en el log del backend si aparece `La API de SoundCloud fallo al buscar`.

**Cambié la `soundcloudUrl` y sigue saliendo lo mismo**
La respuesta se guarda en caché 24 horas por artista. Reinicia el backend.

**En el log aparece `401` o `429` de SoundCloud**
`401`: el `SOUNDCLOUD_CLIENT_ID` o el `SOUNDCLOUD_CLIENT_SECRET` están mal. `429`: se alcanzó el límite de SoundCloud (50 tokens cada 12 horas por app); suele pasar si se reinicia el backend muchas veces. En los dos casos el backend usa oEmbed mientras tanto, así que la interfaz no se rompe.

**El widget se queda en blanco**
Algunas redes o bloqueadores de anuncios bloquean `w.soundcloud.com`. Prueba en otra red o desactiva el bloqueador para `localhost`.

