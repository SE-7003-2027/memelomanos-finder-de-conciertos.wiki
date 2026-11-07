# Cómo empezar

Resumen para dejar el proyecto corriendo en tu máquina. El paso a paso completo, con todas las opciones de base de datos y cómo configurar IntelliJ, está en el [README](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos#cómo-ejecutar-el-proyecto-desde-cero).

## 1. Requisitos

- Java 21 (`java -version`)
- Node.js 20 o más reciente (`node -v`)
- Git
- Docker (Docker Desktop, Colima u OrbStack) o PostgreSQL 16+ instalado

No necesitas instalar Maven: usa el wrapper `./mvnw` que viene en el proyecto.

## 2. Clonar

```bash
git clone https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos.git
cd memelomanos-finder-de-conciertos
```

## 3. Base de datos

El caso más común, con Docker y el `compose.yml` del proyecto:

```bash
colima start          # solo si usas Colima; con Docker Desktop, ábrelo
docker compose up -d
```

Con esta opción **no configures variables de entorno**: el backend ya usa el usuario y la contraseña de ese contenedor.

Si ya tienes un contenedor `postgres` de otra materia o un PostgreSQL instalado, no uses `docker compose`. Sigue la opción B o C del README y pasa tus datos con `DB_URL`, `DB_USER` y `DB_PASSWORD`.

## 4. Backend

```bash
./mvnw spring-boot:run
```

Está listo cuando aparece `Started FinderDeConciertosApplication`. Pruébalo en http://localhost:8080/api/v1/conciertos o en Swagger UI: http://localhost:8080/swagger-ui/index.html

### SoundCloud (opcional)

El reproductor del artista funciona sin configurar nada: usa oEmbed con la `soundcloudUrl` de los conciertos. Si el equipo tiene credenciales de la API de SoundCloud, pásalas como variables de entorno antes de arrancar:

```bash
SOUNDCLOUD_CLIENT_ID=tu_client_id SOUNDCLOUD_CLIENT_SECRET=tu_secret ./mvnw spring-boot:run
```

Todas las variables que acepta el backend están en [`.env.example`](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/.env.example). Nunca subas tus valores reales al repo.

## 5. Interfaz

En otra terminal:

```bash
cd frontend
npm install
npm run dev
```

Abre http://localhost:5173.

## ¿Algo falló?

Revisa [Problemas comunes](Problemas-comunes). Ahí están los errores que más nos han salido, con su solución.
