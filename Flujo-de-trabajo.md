# Flujo de trabajo

Cómo trabajamos en el repositorio. Esta página resume `CONTRIBUTING.md` y las convenciones que el equipo ya usa; si algo cambia, hay que actualizar los dos lugares.

## Issues

Antes de crear un issue, revisa que no exista uno parecido. Hay tres plantillas:

| Plantilla | Título | Etiqueta | Para qué |
| --------- | ------ | -------- | -------- |
| Bug report | `[BUG] ...` | `bug` | Algo que no funciona (con pasos para reproducirlo, comportamiento esperado y rama) |
| Feature request | `[FEATURE] ...` | `enhancement` | Una funcionalidad nueva o una mejora |
| Documentación | `[DOCS] ...` | `documentation` | Documentación desactualizada o faltante |

## Ramas

- Trabaja siempre en una rama propia, no directamente en `main`.
- Los nombres que usa el equipo son cortos, en minúsculas y con guiones, por ejemplo `fix-favoritos-endpoint`, `lista-de-conciertos` o `alinear-api-con-contrato`.
- Si creas la rama desde un issue, GitHub le pone el número al inicio (por ejemplo, `32-feature-...`), lo cual también es válido.

## Commits

Los commits recientes del equipo siguen el estilo de Conventional Commits: un prefijo que indica el tipo de cambio y una descripción corta.

| Prefijo | Se usa para |
| ------- | ----------- |
| `feat:` | Una funcionalidad nueva |
| `fix:` | Corregir un error |
| `docs:` | Cambios solo de documentación |

Ejemplos reales del historial: `feat: add /api/v1 prefix to all controllers`, `fix: return 201 Created on user registration`, `docs: add /api/v1 and Swagger UI to README`.

Esta convención no está escrita en `CONTRIBUTING.md`; si el equipo quiere adoptarla oficialmente, conviene agregarla ahí.

## Pull requests

Antes de abrir un PR:

- Deja la rama limpia: solo los commits necesarios, en un orden que ayude a entender los cambios.
- Rebasa tu rama con `main`.
- Verifica que las pruebas pasen y que la funcionalidad sea correcta; agrega pruebas que el revisor pueda replicar.
- Enfoca el PR a un solo bug o feature; los cambios extra van en su propio commit u otro PR.
- Llena la plantilla del PR (`.github/pull_request_template.md`): descripción, tipo de cambio, cambios realizados, cómo probar, checklist e issues relacionados (con `Closes #123` para cerrar el issue automáticamente).
- Actualiza el README u otra documentación si hace falta.

## Revisión de código

Como revisor:

- Verifica que el sistema funcione como lo describe quien abre el PR, que las pruebas existentes pasen y que la rama esté rebasada con `main`.
- Responde rápido a los cambios nuevos para no bloquear a quien abrió el PR.
- Si propones un cambio de algoritmo o diseño, incluye fuentes, pros y contras y un ejemplo.
- Deja comentarios claros y accionables.

Hay dos tipos de revisión:

- **Request changes:** el PR no se puede mergear hasta resolver los cambios (rompe pruebas, rompe el sistema o no está rebasado con `main`).
- **Comment:** el PR se puede mergear sin resolver lo propuesto (typos, estilo de código, documentación menor, ajustes mínimos de UI).

## Checklist al agregar o cambiar un endpoint

1. Actualizar el contrato `src/main/resources/static/openapi.yml`.
2. Implementar el cambio en las capas: cuerpo de petición en `model`, endpoint en `controller`, lógica en `service` y consulta en `repository`.
3. Si hay un error nuevo, crear su excepción y mapearla a un código HTTP en `ManejadorGlobalDeExcepciones`.
4. Actualizar la colección de Postman (`docs/postman/`) y la guía `docs/pruebas-api.md`, incluida la tabla de códigos de respuesta.
5. Actualizar la página [Referencia de la API](Referencia-de-la-API) de esta wiki.
6. Actualizar la lista de funcionalidades del README si corresponde.

## Decisiones de arquitectura

Los cambios importantes de diseño se documentan como ADR. Ver [Decisiones de arquitectura](Decisiones-de-arquitectura).

## Código

Las convenciones de código están en `docs/guia-de-estilo.md`.
