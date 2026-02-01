# Curso Práctico de Jenkins: El Estándar de CI/CD

Este curso dominarás la herramienta de automatización más utilizada del mundo empresarial.

## 🏭 El Escenario: "LegacyFin"
Eres el nuevo Ingeniero DevOps de **"LegacyFin"**, una institución financiera que maneja transacciones críticas.
Actualmente, el despliegue del software es un caos:
*   Los desarrolladores lanzan builds desde sus propios portátiles.
*   Nadie sabe qué versión exacta está en producción.
*   Las auditorías de seguridad (Compliance) fallan porque no hay trazabilidad.

**Tu Misión:** Construir la "Tubería de Confianza" (Pipeline of Trust).
Implementarás un servidor Jenkins robusto, definirás Pipelines como Código (Jenkinsfiles) y asegurarás que cada commit sea probado, auditado y empaquetado automáticamente.

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y Arquitectura](./sections/01-introduction.md)**
    *   *Misión:* Levantar el servidor Jenkins y entender la arquitectura Controlador-Agente.
2.  **[Módulo 2: Pipelines Declarativas](./sections/02-declarative-pipelines.md)**
    *   *Misión:* Crear tu primer `Jenkinsfile` para automatizar pruebas (CI).
3.  **[Módulo 3: Docker Agents](./sections/03-docker-agents.md)**
    *   *Misión:* Ejecutar builds en contenedores aislados para no ensuciar el servidor.
4.  **[Módulo 4: Multibranch & CD](./sections/04-multibranch-deployment.md)**
    *   *Misión:* Gestionar Feature Branches y despliegues condicionales.

---

## 🏆 Proyecto Final (Capstone)
El equipo de seguridad exige que nada llegue a producción sin aprobación manual y scaneo de vulnerabilidades.
👉 **[Ver el Desafío Final: "The Golden Pipeline"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Docker Desktop** instalado y corriendo.
*   Conocimientos básicos de **Git**.
*   (Opcional) Java instalado localmente, aunque usaremos Docker para todo.

---

## 💡 Metodología (Project-Based Learning)
Construiremos el pipeline para la aplicación `legacyfin-core-api`.
*   Empezaremos ejecutando "Hello World".
*   Evolucionaremos a compilar código Java real.
*   Terminaremos desplegando artefactos simulados a un servidor de Calidad (QA).

¡Comencemos! Ve al [Módulo 1](./sections/01-introduction.md).
