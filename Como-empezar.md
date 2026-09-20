# Cómo empezar
 
Guía rápida para dejar el proyecto corriendo en tu máquina. El README
tiene el detalle completo paso a paso (IntelliJ, terminal, Docker,
caso especial si ya tienes un contenedor de Postgres de otra
materia) — aquí va el resumen y los problemas comunes.
 
---
 
## 1. Requisitos previos
 
- Java 21 (JDK)
- Maven (o el wrapper `./mvnw` incluido, no necesitas instalarlo aparte)
- PostgreSQL 16+ (local o en Docker)
- Git
---
 
## 2. Clonar el repositorio
 
```bash
git clone https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos.git
cd memelomanos-finder-de-conciertos
```
 
---
 
## 3. Configurar la conexión a la base de datos
 
El proyecto usa **variables de entorno**, no un archivo con
credenciales escritas a mano. Las variables son:
 
| Variable | Qué es |
|---|---|
| `DB_URL` | URL de conexión a PostgreSQL |
| `DB_USER` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña del usuario |
 
Si no las defines, `application.yml` trae valores por default para
desarrollo local. Dos formas de definirlas:
 
**Desde terminal (Maven):**
```bash
DB_URL=jdbc:postgresql://localhost:5432/finder_conciertos DB_USER=tu_usuario DB_PASSWORD=tu_password ./mvnw spring-boot:run
```
 
**Desde IntelliJ:** Run → Edit Configurations → selecciona la app →
en "Environment variables" pega:
```
DB_URL=jdbc:postgresql://localhost:5432/finder_conciertos;DB_USER=tu_usuario;DB_PASSWORD=tu_password
```
 
Ver el README para el detalle completo, incluyendo qué hacer si ya
tienes un contenedor de PostgreSQL de otra materia (no uses el
`docker compose` del proyecto en ese caso, para no chocar puertos).
 
---
 
## 4. Levantar PostgreSQL (si no tienes uno ya)
 
Con el `compose.yaml` del proyecto:
```bash
docker compose up -d
```
Esto usa las credenciales por default ya configuradas, no necesitas
poner variables de entorno en este caso.
 
---
 
## 5. Correr el proyecto
 
```bash
./mvnw spring-boot:run
```
 
Actualmente no hay endpoints en la raíz, así que entrar a
`http://localhost:8080/` puede dar `404` — eso es esperado. Prueba
en su lugar un endpoint real, como `http://localhost:8080/conciertos?artista=queen`.
 
---
 
## Problemas comunes
 
- **"Connection refused"**: revisa que PostgreSQL esté corriendo
  (`docker ps` si usas Docker) y que el puerto coincida con `DB_URL`
- **Choque de puertos con otro Postgres**: si ya tienes un
  contenedor de Postgres de otra materia usando el puerto 5432, no
  levantes el `compose.yaml` del proyecto — reutiliza tu contenedor
  existente (ver sección del README para alumnos de Bases de Datos)
- **Error de versión de Java**: confirma con `java -version` que
  tienes Java 21