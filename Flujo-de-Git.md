# Flujo de Git del equipo
 
Guía rápida del flujo que seguimos en este proyecto: nunca se
trabaja directo sobre `main`, todo pasa por rama y Pull Request.
 
---
 
## Flujo completo, paso a paso
 
```bash
# 1. Parte siempre de un main actualizado
git checkout main
git pull
 
# 2. Crea una rama para tu cambio
git checkout -b nombre-descriptivo-de-tu-cambio
 
# 3. Haz tus cambios, luego agrega y commitea
git add archivo1 archivo2
git commit -m "tipo: mensaje corto en imperativo" -m "Descripcion mas larga de que y por que."
 
# 4. Sube tu rama
git push -u origin nombre-descriptivo-de-tu-cambio
 
# 5. Ve a GitHub y abre el Pull Request
#    (base: main <- compare: tu-rama)
```
 
---
 
## Prefijos de commit (Conventional Commits)
 
| Prefijo | Cuándo usarlo |
|---|---|
| `feat:` | Código nuevo, una funcionalidad |
| `fix:` | Corrección de un bug |
| `docs:` | Documentación (README, ADRs, Wiki, etc.) |
| `chore:` | Tareas de infraestructura, configuración |
| `refactor:` | Cambios internos sin cambiar el comportamiento |
| `test:` | Agregar o modificar pruebas |
 
---
 
## Reglas del equipo
 
- Nunca hacer `git push` directo a `main` — siempre por rama y PR
  (está bloqueado por protección de rama, pero por si acaso)
- Un commit, una tarea — no mezclar cambios sin relación en un
  mismo commit
- Cerrar issues automáticamente poniendo `Closes #NUMERO` en la
  descripción del PR
- Mergear con **Squash and merge**, no con merge commit normal
- Borrar la rama después de mergear (GitHub lo hace solo)
---
 
## Errores comunes
 
**"fatal: Need to specify how to reconcile divergent branches"**
```bash
git fetch origin
git checkout main
git reset --hard origin/main
```
(Solo hazlo estando en `main` — nunca en una rama con trabajo tuyo
sin subir.)
 
**Comillas mal cerradas en la terminal (aparece `dquote>`)**
 
Escribe una comilla `"` y dale Enter para cerrar el string, o
`Ctrl + C` para cancelar y reescribir el comando completo.
 
**Se me pegaron dos comandos en una sola línea sin querer**
 
Sepáralos y corre cada uno con su propio Enter — no encadenes
comandos con espacio simple, cada uno va en su propia línea.