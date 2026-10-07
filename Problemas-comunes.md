# Problemas comunes

Errores frecuentes al levantar y probar el proyecto, y cómo resolverlos. Para los pasos completos de instalación, ver el README del repositorio.

## Al levantar la base de datos

**`permission denied` al acceder a `/var/run/docker.sock`**
Tu usuario no tiene permiso para usar Docker. Puedes ejecutar el comando con `sudo` (`sudo docker compose up -d`) o agregar tu usuario al grupo `docker` (`sudo usermod -aG docker $USER`) y volver a iniciar sesión.

**El puerto `5432` ya está en uso**
Ya hay un PostgreSQL (o un contenedor `postgres`) usando ese puerto, así que `docker compose` no puede arrancar el suyo. No uses Docker Compose: reutiliza tu base y pasa tus credenciales con las variables `DB_URL`, `DB_USER` y `DB_PASSWORD` (README, sección 2.1).

**La aplicación no se conecta a la base de datos**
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

**Cambié `openapi.yml` y Swagger UI no lo refleja**
Swagger UI lee el archivo que Spring sirve desde los recursos compilados. Reinicia la aplicación (o recompila desde el IDE) después de editarlo.
