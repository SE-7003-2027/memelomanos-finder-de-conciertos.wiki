# Flujo de trabajo

Guía práctica para llevar un cambio desde un issue hasta `main`. Las reglas oficiales (ramas, formato de commits, PRs, merge y revisión de código) están en [CONTRIBUTING.md](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/CONTRIBUTING.md); esta página no las repite, solo muestra cómo aplicarlas.

## Paso a paso

1. Parte siempre de un `main` actualizado y crea una rama para tu issue (nombre corto, en minúsculas, con guiones y de preferencia con el número del issue; evita acentos). Créala desde la terminal y no con el botón de editar de GitHub, que la llama `usuario-patch-1`:

   ```bash
   git checkout main
   git pull
   git checkout -b 51-cliente-http
   ```

2. Haz tus cambios y pruébalos (`./mvnw test`, `npm run dev`...).
3. Agrega y haz commit:

   ```bash
   git add archivo1 archivo2
   git commit -m "feat(frontend): cliente HTTP compartido" -m "Descripción de qué cambia y por qué."
   ```

4. Sube tu rama:

   ```bash
   git push -u origin 51-cliente-http
   ```

5. En GitHub, abre el Pull Request (base: `main` ← compare: tu rama) y llena la plantilla. En la descripción pon `Closes #51` para que el issue se cierre solo al hacer merge.
6. Pide revisión según la rotación del CONTRIBUTING y atiende los comentarios con commits nuevos en la misma rama. Cuando termines, vuelve a pedir revisión con las flechas junto al nombre de quien revisó.
7. Antes de mergear, la rama debe estar al día con `main` (ver abajo) y los jobs `Tests` y `Frontend` en verde.
8. Cuando esté aprobado, se mergea con **Squash and merge** y se borra la rama. El título del PR queda como el commit en `main`, así que revisa que siga el formato (por ejemplo, `feat: agregar ...`).

### Aprobaciones

- Si alguien marcó **Request changes**, su review bloquea el merge hasta que esa misma persona apruebe (o descarte su review). No basta con que apruebe otra persona.
- GitHub exige la aprobación de alguien distinto a quien hizo el último push. Si actualizas la rama (rebase, botón *Update branch* o un commit nuevo), necesitas que alguien más vuelva a aprobar.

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
4. Agregar o actualizar las pruebas en `src/test`. Corre `./mvnw test`: además de las pruebas, verifica que la cobertura no baje del mínimo de JaCoCo.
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

**Mi rama se quedó atrás de `main` ("This branch is out-of-date")**

Usa rebase, no el botón *Update branch* de GitHub: ese botón crea un merge commit en tu rama.

```bash
git fetch origin
git checkout tu-rama
git rebase origin/main
git push --force-with-lease
```

Si el rebase se detiene por un conflicto, arregla los archivos que marca `git status`, y luego `git add <archivo>` y `git rebase --continue`. Para cancelar todo y regresar como estabas: `git rebase --abort`.

**Mi rama se construyó sobre otro PR que ya se mergeó, y ahora tiene conflictos**

Pasa cuando tu rama incluye los commits de otro PR (por ejemplo, #117 sobre #114) y ese PR entró a `main` con *Squash and merge*: en `main` quedó como un commit nuevo, Git no lo reconoce como los mismos cambios e intenta aplicarlos dos veces. Los archivos en conflicto suelen ser justo los del otro PR.

La solución es rebasar **solo tus commits**, dejando fuera los del otro PR. Busca con `git log --oneline` el último commit que **no** es tuyo (el último del otro PR) y úsalo así:

```bash
git fetch origin
git checkout tu-rama
git rebase --onto origin/main <ultimo-commit-del-otro-PR>
git log --oneline -5
git push --force-with-lease
```

En el `log` deben quedar solo tus commits encima de `main`. Avisa a quien comparta la rama antes del `--force-with-lease`.

**`fatal: '#' does not appear to be a git repository` o `fatal: ambiguous argument '#'`**

En zsh (la terminal de macOS), `#` no es comentario cuando pegas comandos, así que Git lo recibe como argumento. Quita los comentarios (`# ...`) antes de pegar, o actívalos una vez con:

```bash
echo 'setopt interactivecomments' >> ~/.zshrc
```

y abre una terminal nueva.

**Comillas mal cerradas en la terminal (aparece `dquote>`)**

Escribe una comilla `"` y presiona Enter para cerrar el texto, o `Ctrl + C` para cancelar y reescribir el comando.

**Se me pegaron dos comandos en una sola línea**

Sepáralos y corre cada uno con su propio Enter.
