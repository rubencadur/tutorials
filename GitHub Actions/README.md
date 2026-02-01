# Curso Práctico de GitHub Actions: CI/CD desde Cero

Este curso te guiará desde los scripts básicos hasta flujos de trabajo de nivel empresarial.

## 🏢 El Escenario: "Globex Games"
Eres el nuevo Ingeniero DevOps de **"Globex Games"**, una empresa de videojuegos indie que acaba de tener un éxito viral.
El equipo de desarrollo está desbordado. Suben código a producción manualmente vía FTP (¡Horror!), los tests se ejecutan "a veces" en el portátil de alguien, y ayer tumbaron el servidor por subir un error de sintaxis.

**Tu Misión:** Automátizar todo.
Construirás la tubería de **CI/CD (Continuous Integration / Continuous Deployment)** para el backend del juego, asegurando que ningún código roto llegue a los jugadores.

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y Primer Workflow](./sections/01-introduction.md)**
    *   *Misión:* Crear tu primer "Hello World" y entender la estructura YAML.
2.  **[Módulo 2: Integración Continua (CI)](./sections/02-ci-pipeline.md)**
    *   *Misión:* Automatizar Linting y Tests Unitarios. "Si rompe, no pasa".
3.  **[Módulo 3: Artefactos y Docker](./sections/03-artifacts-and-docker.md)**
    *   *Misión:* Construir una Imagen Docker y publicarla en GitHub Container Registry (GHCR).
4.  **[Módulo 4: Despliegue Continuo (CD)](./sections/04-cd-deployment.md)**
    *   *Misión:* Desplegar automáticamente a un entorno de "Staging".

---

## 🏆 Proyecto Final (Capstone)
¿Listo para el nivel experto?
👉 **[Ver el Desafío Final: Matrix Builds y Reusabilidad](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   Una cuenta de **GitHub**.
*   **Git** instalado localmente.
*   Un editor de código (**VS Code** recomendado con la extensión "GitHub Actions").
*   Conocimientos básicos de cómo hacer `git push`.

---

## 💡 Metodología (Project-Based Learning)
No haremos scripts aislados. Cada módulo mejora el repositorio de "Globex Games".
*   En el Módulo 1, creas el repo.
*   En el Módulo 2, proteges ese mismo repo con tests.
*   En el Módulo 3, empaquetas ese mismo código.

¡Manos a la obra! Ve al [Módulo 1](./sections/01-introduction.md).
