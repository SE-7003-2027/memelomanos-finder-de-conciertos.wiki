# Cómo empezar

Guía detallada para dejar el proyecto corriendo en tu máquina. El
README tiene la versión resumida; aquí va el detalle completo,
sobre todo para configurar PostgreSQL.

---

## 1. Requisitos previos

- Java 21 (JDK)
- Maven 3.9+
- PostgreSQL 16+ instalado localmente, o corriendo en Docker
- Git

Actualmente el repositorio no incluye Maven Wrapper (`mvnw`),
por lo que es necesario tener Maven instalado localmente.

---

## 2. Clonar el repositorio

```bash
git clone https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos.git
cd memelomanos-finder-de-conciertos
```

---

## 3. Configurar PostgreSQL

### Opción A: PostgreSQL instalado localmente

1. Verifica que PostgreSQL esté sirviendo.

   Puedes comprobarlo con:
   ```bash
   pg_isready
   ```
2. Crea la base de datos:
   ```bash
   psql -U postgres -c "CREATE DATABASE finder_conciertos;"
   ```
3. Anota el usuario y contraseña que vayas a usar para conectarte.

### Fedora / WSL2 con Fedora.

En Fedora puede ser necesario inicializar PostgreSQL después de instalarlo:

```bash
sudo postgresql-setup --initdb
```

Después, inicia el servicio:

```bash
sudo systemctl enable --now postgresql
```

Puedes comprobar que esté funcionando con:

```bash
systemctl status postgresql
```

#### Error de autenticación con `ident`

En algunas instalaciones de Fedora, PostgreSQL puede usar `ident`
para las conexiones TCP locales.

Si al intentar conectarte aparece un error como:

```text
FATAL: Ident authentication failed for user "usuario"
```

revisa el archivo:

```text
/var/lib/pgsql/data/pg_hba.conf
```

Las reglas para localhost pueden aparecer así:

```text
host    all    all    127.0.0.1/32    ident
host    all    all    ::1/128         ident
```

Para permitir autenticación con contraseña, cambia únicamente esas
reglas a:

```text
host    all    all    127.0.0.1/32    scram-sha-256
host    all    all    ::1/128         scram-sha-256
```

Después de guardar el archivo, y reinicia PostgreSQL:

```bash
sudo systemctl reload postgresql
```

Para comprobar la conexión:

```bash
psql -h localhost -U tu_usuario -d finder_conciertos
```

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

   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/finder_conciertos
   spring.datasource.username=tu_usuario
   spring.datasource.password=tu_password
   ```

Este archivo **no se sube al repo** (está en el `.gitignore`), cada
quien lo configura con sus propios datos locales.

---

## 5. Compilar y correr

```bash
mvn clean install
```

La compilación debería finalizar con:

```text
BUILD SUCCESS
```

Después levanta el backend:

```bash
mvn spring-boot:run
```

Si todo sale bien, Spring Boot debería iniciar en el puerto `8080` y
establecer correctamente la conexión con PostgreSQL.

---

## Problemas comunes

- **"Connection refused" al conectar a PostgreSQL**: revisa que el
  servicio esté corriendo (`pg_isready` o `docker ps` si usaste
  Docker) y que el puerto en `application.properties` sea el correcto.

- **Error de versión de Java**: confirma con `java -version` que
  tienes Java 21, no una versión anterior.

- **"Ident authentication failed"**:
  revisa las reglas de localhost en `pg_hba.conf`. En Fedora puede ser
  necesario cambiar `ident` por `scram-sha-256`.

- **`./mvnw: No such file or directory`**:
  actualmente el repositorio no incluye Maven Wrapper. Utiliza Maven
  instalado localmente con los comandos `mvn`.
