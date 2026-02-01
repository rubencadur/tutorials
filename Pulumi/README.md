# Curso Práctico de Pulumi: Infraestructura como Software

Aquí dejamos atrás los archivos de configuración estáticos y empezamos a programar la nube.

## 🌤️ El Escenario: "CloudMart"
Eres el Arquitecto de Software de **"CloudMart"**, una startup de comercio electrónico.
Tu equipo está lleno de desarrolladores **TypeScript** brillantes, pero odian aprender lenguajes específicos de dominio (DSL) como HCL o YAML.
*   Quieren usar bucles `for`, sentencias `if`, y funciones reales para crear servidores.
*   Quieren testear su infraestructura con Jest.

**Tu Misión:** Construir la plataforma de CloudMart usando **Pulumi con TypeScript**.
Demostrarás que la infraestructura puede ser tratada exactamente igual que el código de la aplicación.

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y "Hello Bucket"](./sections/01-introduction.md)**
    *   *Misión:* Entender la diferencia entre IaC (Terraform) e IaS (Pulumi) y crear tu primer recurso.
2.  **[Módulo 2: Stacks y Configuración](./sections/02-stacks-config.md)**
    *   *Misión:* Gestionar entornos paralelos (Dev/Prod) sin duplicar código.
3.  **[Módulo 3: Component Resources (Abstracciones)](./sections/03-components.md)**
    *   *Misión:* Crear tus propios bloques reutilizables (Clases) para encapsular complejidad.

---

## 🏆 Proyecto Final (Capstone)
El equipo de Frontend necesita un backend Serverless completo (API + Base de Datos).
Debes crear una arquitectura "Serverless E-Commerce" usando tus propios componentes reutilizables.
👉 **[Ver el Desafío Final: "The Serverless Shop"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Pulumi CLI** instalado.
*   **Node.js** y **NPM** instalados.
*   Cuenta de **AWS** configurada (AWS CLI con credenciales).
*   Deseo de escribir código de verdad, no YAML.

---

## 💡 Metodología (Project-Based Learning)
*   En el Módulo 1, creamos el almacenamiento de estáticos (S3).
*   En el Módulo 2, parametrizamos ese almacenamiento para múltiples entornos.
*   En el Módulo 3, creamos una "Clase" para generar sitios web estáticos en serie.
*   En el Capstone, añadimos la lógica de negocio (Lambda).

¡A programar la nube! Ve al [Módulo 1](./sections/01-introduction.md).
