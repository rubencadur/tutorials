# Curso Práctico de Terraform: Infraestructura como Código (IaC)

En este curso aprenderás a dominar la nube sin hacer clic en ninguna consola web.

## 🌩️ El Escenario: "Streamify"
Eres el Ingeniero de Plataforma Principal de **"Streamify"**, una nueva startup de streaming de música que compite con los gigantes.
El CEO ha prohibido terminantemente usar la consola de AWS/Azure manualmente ("ClickOps").
*   Queremos poder recrear toda la infraestructura de la empresa en una región nueva de China en menos de 15 minutos.
*   Necesitamos entornos idénticos (Dev, Staging, Prod).

**Tu Misión:** Construir el imperio de Streamify desde cero usando **Terraform**.
Empezarás creando un simple archivo de texto y terminarás gestionando una arquitectura multi-entorno modular.

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y Primer Recurso](./sections/01-introduction.md)**
    *   *Misión:* Entender IaC y crear tu primer recurso (local) para perder el miedo.
2.  **[Módulo 2: Providers y Estado](./sections/02-providers-state.md)**
    *   *Misión:* Conectar con AWS (simulado o real) y entender el archivo sagrado `terraform.tfstate`.
3.  **[Módulo 3: Módulos y Reusabilidad](./sections/03-modules.md)**
    *   *Misión:* Empaquetar tu código para no repetir la misma configuración de servidores 50 veces.
4.  **[Módulo 4: Variables y Locals](./sections/04-variables-locals.md)**
    *   *Misión:* Hacer tu código dinámico para soportar diferentes configuraciones por entorno.

---

## 🏆 Proyecto Final (Capstone)
"Streamify" se hace global. Necesitamos desplegar infraestructura en **EE.UU. (Prod)** y **Europa (Dev)** usando el mismo código base pero diferentes tamaños de servidores.
👉 **[Ver el Desafío Final: "Multi-Environment Architecture"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Terraform CLI** instalado (v1.5+).
*   **VS Code** con la extensión oficial de HashiCorp Terraform.
*   Una cuenta de **AWS** (Capa Gratuita) O **LocalStack** si prefieres simular en local.

---

## 💡 Metodología (Project-Based Learning)
No haremos ejemplos aislados.
*   En el Módulo 1, creamos la empresa (simbólicamente).
*   En el Módulo 2, construimos la Red (VPC).
*   En el Módulo 3, estandarizamos los servidores Web.
*   En el Capstone, unimos todo.

¡A construir! Ve al [Módulo 1](./sections/01-introduction.md).
