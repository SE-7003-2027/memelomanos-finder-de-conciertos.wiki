# Flujo de trabajo

Guía práctica para llevar un cambio desde un issue hasta `main`. Las reglas oficiales (ramas, formato de commits, PRs, merge y revisión de código) están en [CONTRIBUTING.md](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/CONTRIBUTING.md); esta página no las repite, solo muestra cómo aplicarlas.

## Paso a paso

```bash
# 1. Parte siempre de un main actualizado
git checkout main
git pull

# 2. Crea una rama para tu issue
git checkout -b 51-cliente-http

# 3. Haz tus cambios y pruébalos (./mvnw test, npm run dev...)

# 4. Agrega y haz commit
git add archivo1 archivo2
git commit -m "feat(frontend): cliente HTTP compartido" -m "Descripción de qué cambia y por qué."

# 5. Sube tu rama
git push -u origin 51-cliente-http
```

6. En GitHub, abre el Pull Request (base: `main` ← compare: tu rama) y llena la plantilla. En la descripción pon `Closes #51` para que el issue se cierre solo al hacer merge.
7. Pide revisión a alguien del equipo y atiende sus comentarios con commits nuevos en la misma rama.
8. Cuando esté aprobado, se mergea con **Squash and merge** y se borra la rama.

## Issues

Usa la plantilla que corresponda. GitHub les pone el prefijo y la etiqueta automáticamente.

| Plantilla | Título | Etiqueta | Para qué |
| --------- | ------ | -------- | -------- |
| Bug report | `[BUG] ...` | `bug` | Algo que no funciona, con pasos para reproducirlo |
| Feature request | `[FEATURE] ...` | `enhancement` | Una funcionalidad nueva o una mejora |
| Documentación | `[DOCS] ...` | `documentation` | Documentación desactualizada o faltante |

Asigna el issue a quien lo va a hacer y ponlo en su milestone.

## Checklist al agregar o cambiar un endpoint

1. Actualizar el contrato `src/main/resources/static/openapi.yml`.
2. Implementar el cambio en las capas: cuerpo de petición en `model`, endpoint en `controller`, lógica en `service` y consulta en `repository`.
3. Si hay un error nuevo, crear su excepción y mapearla a un código HTTP en `ManejadorGlobalDeExcepciones`.
4. Agregar o actualizar las pruebas en `src/test`.
5. Actualizar la colección de Postman (`docs/postman/`) y la guía `docs/pruebas-api.md`, incluida la tabla de códigos de respuesta.
6. Actualizar la página [Referencia de la API](Referencia-de-la-API) de esta wiki.
7. Si la interfaz usa el endpoint, agregar su función en `frontend/src/api/`.
8. Actualizar la tabla de funcionalidades del README si corresponde.

## Errores comunes de Git

**`fatal: Need to specify how to reconcile divergent branches`**

Tu `main` local y el de GitHub se separaron. Estando en `main` (nunca en una rama con trabajo tuyo sin subir):

```bash
git fetch origin
git checkout main
git reset --hard origin/main
```

**Mi rama se quedó atrás de `main`**

```bash
git checkout main && git pull
git checkout tu-rama
git rebase main
git push --force-with-lease
```

**Comillas mal cerradas en la terminal (aparece `dquote>`)**

Escribe una comilla `"` y presiona Enter para cerrar el texto, o `Ctrl + C` para cancelar y reescribir el comando.

**Se me pegaron dos comandos en una sola línea**

Sepáralos y corre cada uno con su propio Enter.
