# Decisiones de arquitectura

Las decisiones importantes de diseño se documentan como ADR (Architecture Decision Record) en la carpeta `docs/adr/` del repositorio. Cada ADR explica el contexto, la decisión tomada y sus consecuencias, para que quien llegue después entienda por qué el proyecto es como es.

## Índice

| ADR | Decisión | Estado |
| --- | -------- | ------ |
| [ADR-001](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/001-eleccion-de-stack-backend.md) | Java 21 + Spring Boot, gestionado con Maven, como stack de backend | Aceptada |
| [ADR-002](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/002-eleccion-de-interfaz-grafica.md) | Aplicación web desacoplada (SPA con Vue 3 + Vite) como interfaz gráfica; se descartaron Java Swing y Thymeleaf | Aceptada |
| [ADR-003](https://github.com/SE-7003-2027/memelomanos-finder-de-conciertos/blob/main/docs/adr/003-eleccion-de-base-de-datos.md) | PostgreSQL como base de datos | Aceptada |

## Cómo escribir un ADR nuevo

1. Copia `docs/adr/template.md` con el siguiente número y un nombre descriptivo, por ejemplo `004-autenticacion-con-jwt.md`.
2. Llena las secciones: Status, Contexto, Decisión y Consecuencias (con sus pros y contras). Si hubo alternativas, descríbelas y explica por qué se descartaron.
3. Empieza con el Status `Propuesta` y ábrelo en un PR para que el equipo lo revise.
4. Cuando el equipo esté de acuerdo, cambia el Status a `Aceptada`.
5. Si una decisión posterior la reemplaza, no borres el ADR original: cambia su Status a `Reemplazada por ADR-XXX`.

## Decisiones pendientes

Estos temas ya aparecen en el proyecto y probablemente necesiten su propio ADR:

- **Autenticación.** El contrato define endpoints con token Bearer (JWT), pero el sistema todavía no tiene login, contraseñas ni emisión de tokens. Se está decidiendo en el ADR-004 (#56) y se implementará en #57.
- **Dónde guarda el navegador el token.** Cuando haya login, la interfaz tendrá que conservar el token (memoria, `localStorage` o cookie); cada opción tiene implicaciones de seguridad distintas. Forma parte del ADR-004.
- **Migraciones de base de datos.** Hoy el esquema se ajusta solo con `ddl-auto: update`. Antes de tener datos reales conviene adoptar una herramienta de migraciones (por ejemplo Flyway o Liquibase).
- **Origen de los datos de conciertos.** Por ahora los conciertos se cargan a mano con la API. El PRD menciona la posibilidad de integrar una API externa de conciertos (como Ticketmaster o Songkick).
- **Pruebas del frontend.** El backend ya tiene pruebas con JUnit 5, Mockito y MockMvc (`src/test`), y la integración continua se agrega en #58. La interfaz todavía no tiene herramienta de pruebas (por ejemplo Vitest).
- **Despliegue.** Con dos aplicaciones (backend e interfaz), hay que decidir si se despliegan por separado o si Spring Boot sirve los archivos compilados del frontend. Si se despliegan por separado, hará falta CORS (#55).
