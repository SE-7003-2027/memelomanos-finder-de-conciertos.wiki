# Cómo empezar

Guía detallada para dejar el proyecto corriendo en tu máquina. El
README tiene la versión resumida; aquí va el detalle completo,
sobre todo para configurar PostgreSQL.

---

## 1. Requisitos previos

- Java 21 (JDK)
- Maven (o usar el wrapper `./mvnw` incluido en el proyecto, no
  necesitas instalar Maven aparte)
- PostgreSQL instalado localmente, o corriendo en Docker
- Git

---

## 2. Clonar el repositorio

```bash
git clone https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos.git
cd memelomanos-finder-de-conciertos
```

---

## 3. Configurar PostgreSQL

### Opción A: PostgreSQL instalado localmente

1. Crea la base de datos:
   ```bash
   psql -U postgres -c "CREATE DATABASE finder_conciertos;"
   ```
2. Anota el usuario y contraseña que vayas a usar para conectarte.

### Opción B: PostgreSQL con Docker (más rápido, no ensucia tu máquina)

```bash
docker run --name finder-postgres \
  -e POSTGRES_DB=finder_conciertos \
  -e POSTGRES_USER=finder_user \
  -e POSTGRES_PASSWORD=finder_pass \
  -p 5432:5432 \
  -d postgres:16
```

---

## 4. Configurar el proyecto

1. Copia el archivo de ejemplo:
   ```bash
   cp src/main/resources/application.properties.example src/main/resources/application.properties
   ```
2. Abre `application.properties` y llena con tus datos reales de
   conexión (usuario, contraseña, y el puerto/host si cambiaste algo).

Este archivo **no se sube al repo** (está en el `.gitignore`), cada
quien lo configura con sus propios datos locales.

---

## 5. Compilar y correr

```bash
./mvnw clean install
./mvnw spring-boot:run
```

Si todo va bien, el backend debería levantar sin errores. Como
todavía no hay endpoints (ver ADR-003 y el issue de arquitectura),
por ahora solo confirma que arranca sin tronar.

---

## Problemas comunes

- **"Connection refused" al conectar a PostgreSQL**: revisa que el
  servicio esté corriendo (`pg_isready` o `docker ps` si usaste
  Docker) y que el puerto en `application.properties` sea el correcto.
- **Error de versión de Java**: confirma con `java -version` que
  tienes Java 21, no una versión anterior.