# Pensamiento Arquitectónico: De Desarrollador a Arquitecto de Soluciones

> **"La arquitectura es el arte de hacer concesiones (trade-offs)."**

Bienvenido al curso práctico de **Pensamiento Arquitectónico**. Este repositorio está diseñado para guiar a desarrolladores senior y aspirantes a arquitectos a través del cambio mental necesario para pasar de escribir código a diseñar sistemas complejos.

## 🚀 Comenzando

Para configurar tu entorno y entender la filosofía "Docs-as-Code":
👉 **[Lee la Guía de Inicio Rápido (GETTING_STARTED.md)](./GETTING_STARTED.md)**

---

## 🧠 Descripción del Curso

### El Cambio: Del "Cómo" al "Por Qué"
Como desarrollador, tu principal preocupación suele ser la *implementación*. Como Arquitecto de Soluciones, tu enfoque debe cambiar hacia la *implicación*:

-   **Análisis de Compromisos (Trade-offs):** No hay respuestas "correctas", solo elecciones con consecuencias.
-   **Pensamiento Sistémico:** Entender cómo una decisión local afecta al sistema global.
-   **Comunicación:** Vender tus decisiones y liderar equipos técnicos.

## 📚 Temario del Curso

El curso se divide en módulos secuenciales, desde la gobernanza básica hasta las habilidades políticas.

### [Módulo 0: Gobernanza y Estándares](./modules/epoca-0-gobernanza/00-gobernanza.md)
*La base del trabajo.*
-   Documentación como Código (Docs-as-Code).
-   El Modelo C4 para diagramas.
-   Checklist del Arquitecto.

### [Módulo 1: Descomposición y Drivers](./modules/epoca-1-descomposicion/01-drivers-architectonicos.md)
*Entendiendo los bloques de construcción.*
-   Drivers Arquitectónicos (Atributos de Calidad).
-   Mapeo de Requisitos de Negocio a Tecnología.
-   **Lab 1:** Matriz de Priorización de Stakeholders.

### [Módulo 2: Diseño Estratégico (DDD)](./modules/epoca-2-ddd/02-patrones-ddd.md)
*Alineando el software con el negocio.*
-   Bounded Contexts y Lenguaje Ubicuo.
-   Mapas de Contexto (Context Mapping).
-   Síncrono (REST) vs Asíncrono (Eventos).
-   **Lab 2:** Mapeo de Dominios para un E-commerce.

### [Módulo 3: Infraestructura y Resiliencia](./modules/epoca-3-infraestructura/03-infraestructura-resiliente.md)
*Diseñando para el fallo.*
-   Alta Disponibilidad (HA) y Disaster Recovery (DR).
-   Multi-Zona vs Multi-Región.
-   **Lab 3:** Rediseño ante una caída global de DNS.

### [Módulo 4: Katas de Arquitectura](./modules/epoca-4-katas/04-katas-arquitectura.md)
*Entrenamiento práctico.*
-   Restricciones del Caos (Presupuesto, Legal, Legado).
-   La Defensa de Arquitectura.

### [Módulo 5: Comunicación e Influencia](./modules/epoca-5-comunicacion/05-comunicacion-influencia.md)
*El "Soft-Skill" más hard.*
-   Gestión de Stakeholders (CTO vs CFO vs PM).
-   Negociación y el "Sí Condicional".
-   Presentaciones Ejecutivas (Método BLUF).
-   **Lab 4:** Vendiendo un Refactor.

---

## 🏆 Proyecto Final (Capstone)

Todo lo aprendido converge aquí. Diseñarás **"MediLink Global"**, un sistema de salud transfronterizo.
👉 **[Ver Instrucciones del Proyecto](./projects/capstone-project.md)**

---

## 📂 Estructura del Repositorio

```text
/
├── GETTING_STARTED.md    # Configuración del entorno
├── evaluation-rubric.md  # Rúbrica de evaluación de madurez
├── modules/              # Contenido teórico del curso
│   ├── epoca-0-gobernanza/
│   ├── ...
│   └── epoca-5-comunicacion/
│
├── labs/                 # Guías de laboratorios prácticos
│   ├── lab-1-stakeholder-analysis.md
│   ├── lab-2-domain-mapping.md
│   └── lab-3-resilience-design.md
│
├── projects/             # Proyecto Final
│   └── capstone-project.md
│
├── templates/            # Plantillas reutilizables (ADR)
├── examples/             # Ejemplos de referencia (Modernización, Gateway)
├── instructor/           # (SOLO INSTRUCTORES) Soluciones y Guías
└── options/              # Lecturas recomendadas
    └── curated-reading.md (en resources/)
```

## 🔗 Recursos Adicionales

*   **[Lista de Lectura Curada](./resources/curated-reading.md):** Libros, blogs y herramientas recomendadas.
*   **[Rúbrica de Evaluación](./evaluation-rubric.md):** Cómo medir tu progreso de "Junior" a "Arquitecto".
