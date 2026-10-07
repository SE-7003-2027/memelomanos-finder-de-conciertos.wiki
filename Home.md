# Finder de Conciertos

**Team 8 memelomanos** · Ingeniería en Software, UNAM

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-blue)
![Frontend](https://img.shields.io/badge/UI-Vue%203%20%2B%20Vite-green)

Aplicación para buscar, descubrir y dar seguimiento a conciertos y eventos musicales. Esta wiki reúne la documentación técnica del proyecto, guías de desarrollo, flujo de trabajo y la referencia de la API.

---

## Páginas de la Wiki

| Página | Qué contiene |
| --- | --- |
| [Cómo empezar](Como-empezar) | Configurar PostgreSQL y correr el proyecto localmente |
| [Estado del proyecto](Estado-del-proyecto) | Qué funciona hoy, qué falta y problemas conocidos |
| [Referencia de la API](Referencia-de-la-API) | Todos los endpoints con sus cuerpos y códigos de respuesta |
| [Modelo de datos](Modelo-de-datos) | Entidades (Usuario, Concierto) y sus relaciones |
| [Arquitectura](Arquitectura) | Capas, flujo de una petición y manejo de errores |
| [Decisiones de arquitectura](Decisiones-de-arquitectura) | Índice de ADRs y decisiones tomadas |
| [Guía de estilo](Guia-de-estilo) | Convenciones de código en Java |
| [Flujo de trabajo](Flujo-de-trabajo) | Issues, ramas, commits, PRs y revisiones |
| [Investigación - Apps similares](Investigacion-Apps-similares) | Análisis de Songkick, Bandsintown, JamBase y otras |
| [Problemas comunes](Problemas-comunes) | Errores frecuentes al levantar el proyecto y resoluciones |

---

## Resumen técnico

| Componente | Tecnología / Valor |
| --- | --- |
| **Backend** | Java 21 + Spring Boot 3.3 (API REST), Maven |
| **Base de datos** | PostgreSQL 16 (Docker Compose) |
| **Contrato API** | OpenAPI 3.0.3 (`src/main/resources/static/openapi.yml`) y Swagger UI |
| **Interfaz** | Web SPA con Vue 3 + Vite (Decisión ADR-002) |
| **URL Base API** | `http://localhost:8080/api/v1` |

---

## Enlaces rápidos

- [Repositorio principal](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos)
- [README.md](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/README.md)
- [Documentación técnica (docs/)](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/tree/main/docs)

---

> Esta wiki se actualiza conforme el proyecto avanza. Si algo aquí ya no aplica, por favor actualízalo.