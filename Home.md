# Finder de Conciertos

**Team 8 memelomanos** · Ingeniería en Software, UNAM

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue)
![Frontend](https://img.shields.io/badge/UI-Vue%203%20%2B%20Vite-green)

Aplicación web para buscar, descubrir y dar seguimiento a conciertos y eventos musicales. Esta wiki reúne guías para empezar, la referencia de la API, el flujo de trabajo del equipo y el estado del proyecto. Los documentos que cambian junto con el código (arquitectura, ADRs y guía de estilo) viven en la carpeta [`docs/`](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/tree/main/docs) del repositorio, y esta wiki enlaza a ellos.

---

## Páginas de la Wiki

| Página | Qué contiene |
| --- | --- |
| [Cómo empezar](Como-empezar) | Levantar la base de datos, el backend y la interfaz en tu máquina |
| [Estado del proyecto](Estado-del-proyecto) | Qué funciona hoy, qué falta y problemas conocidos |
| [Referencia de la API](Referencia-de-la-API) | Todos los endpoints con sus cuerpos y códigos de respuesta |
| [Modelo de datos](Modelo-de-datos) | Entidades (Usuario, Concierto) y sus relaciones |
| [Arquitectura](Arquitectura) | Enlace a `docs/arquitectura.md`: capas, flujo de una petición, errores y frontend |
| [Decisiones de arquitectura](Decisiones-de-arquitectura) | Índice de ADRs y decisiones tomadas |
| [Guía de estilo](Guia-de-estilo) | Enlace a `docs/guia-de-estilo.md`: convenciones en Java y Vue |
| [Flujo de trabajo](Flujo-de-trabajo) | Paso a paso con Git, checklist de endpoints y errores comunes |
| [Investigación - Apps similares](Investigacion-Apps-similares) | Análisis de Songkick, Bandsintown, JamBase y otras |
| [Problemas comunes](Problemas-comunes) | Errores frecuentes al levantar el proyecto y resoluciones |

---

## Resumen técnico

| Componente | Tecnología / Valor |
| --- | --- |
| **Backend** | Java 21 + Spring Boot 3.3 (API REST), Maven |
| **Base de datos** | PostgreSQL 16 (Docker Compose) |
| **Contrato API** | OpenAPI 3.0.3 (`src/main/resources/static/openapi.yml`) y Swagger UI |
| **Interfaz** | SPA con Vue 3 + Vite en `frontend/` (ADR-002) |
| **URL de la interfaz** | `http://localhost:5173` (con `npm run dev`) |
| **URL Base API** | `http://localhost:8080/api/v1` |

---

## Enlaces rápidos

- [Repositorio principal](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos)
- [README.md](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/README.md)
- [Documentación técnica (docs/)](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/tree/main/docs)
- [CONTRIBUTING.md](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/CONTRIBUTING.md)

---

> Esta wiki se actualiza conforme el proyecto avanza. Si algo aquí ya no aplica, por favor actualízalo.