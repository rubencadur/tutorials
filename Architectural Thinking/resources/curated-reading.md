# Recursos y Lecturas Curadas

Este documento es una lista viva de recursos de alto valor para profundizar en tu viaje como arquitecto.

## 📚 Libros Imprescindibles (La Biblioteca del Arquitecto)

1.  **"Fundamentals of Software Architecture"** por Mark Richards & Neal Ford.
    *   *Por qué leerlo:* Es el manual de campo moderno. Define qué es la arquitectura, cómo medir trade-offs y cataloga los estilos arquitectónicos (Microkernels, Pipelines, Event-driven, etc.).

2.  **"Designing Data-Intensive Applications"** por Martin Kleppmann.
    *   *Por qué leerlo:* La biblia de los sistemas distribuidos. Explica qué pasa realmente dentro de una base de datos, qué es la consistencia eventual y los problemas de relojes en sistemas distribuidos.

3.  **"Domain-Driven Design: Tackling Complexity in the Heart of Software"** por Eric Evans.
    *   *Por qué leerlo:* El libro azul original. Denso, pero fundamental para entender el Diseño Estratégico y cómo modelar problemas complejos.

4.  **"Building Microservices"** por Sam Newman.
    *   *Por qué leerlo:* Una guía pragmática sobre cómo dividir sistemas, gestionar la comunicación entre servicios y evitar el "Monolito Distribuido".

## 🛠️ Herramientas de Diagramación

Como arquitecto, tu herramienta principal es la comunicación visual.

*   **[Excalidraw](https://excalidraw.com/):**
    *   *Uso:* Pizarras blancas virtuales estilo "dibujado a mano".
    *   *Ideal para:* Sesiones de brainstorming, diagramas de alto nivel y explicar conceptos abstractos rápidamente.

*   **[PlantUML](https://plantuml.com/):**
    *   *Uso:* Diagramas como código (Text-to-Diagram).
    *   *Ideal para:* Diagramas de secuencia complejos y diagramas de componentes (C4) que se pueden versionar en Git.

*   **[Mermaid.js](https://mermaid.js.org/):**
    *   *Uso:* Diagramas integrados directamente en archivos Markdown (como este repo).
    *   *Ideal para:* Documentación viva dentro de GitHub/GitLab.

*   **[Structurizr](https://structurizr.com/):**
    *   *Uso:* Herramienta especializada para el Modelo C4.
    *   *Ideal para:* Mantener un modelo arquitectónico consistente y generar múltiples vistas automáticas.

## 🔬 Casos de Estudio (Ingeniería del Mundo Real)

Aprende de los errores y aciertos de los gigantes.

1.  **Netflix Tech Blog**
    *   *Tema Clave:* El origen del "Chaos Engineering" y cómo operan microservicios a escala masiva.
    *   *Lectura recomendada:* "Netflix’s adoption of microservices".

2.  **Uber Engineering**
    *   *Tema Clave:* Manejo de datos geoespaciales y alta transaccionalidad.
    *   *Lectura recomendada:* "Why Uber switched from Postgres to MySQL" (un clásico sobre trade-offs de bases de datos).

3.  **Airbnb Engineering**
    *   *Tema Clave:* Migración de monolito a servicios (SOA).
    *   *Lectura recomendada:* "Designing for reliability in a distributed world".

4.  **Stack Overflow**
    *   *Tema Clave:* Cómo escalar con un Monolito (¡Sorpresa!).
    *   *Lectura recomendada:* "The Architecture of Stack Overflow". Demuestra que no siempre necesitas microservicios para tener éxito masivo.
