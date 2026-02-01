# Curso Práctico de Ansible: Automatización TI sin Agentes

En este curso aprenderás a gestionar 100 servidores con la misma facilidad que gestionas uno.

## 🤖 El Escenario: "MegaHost"
Eres el Ingeniero de Operaciones (SysAdmin) de **"MegaHost"**, una empresa de hosting que aloja miles de webs corporativas.
*   Hasta hoy, configuramos los servidores nuevos entrando por SSH y pegando comandos. (¡Error humano garantizado!)
*   Ayer, un becario reinició la base de datos de producción porque confundió la IP.

**Tu Misión:** Estandarizar toda la infraestructura.
Crearás una automatización completa para desplegar Stacks LAMP (Linux, Apache, MySQL, PHP) en segundos, asegurando que todos los servidores sean idénticos ("Idempotencia").

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y Comandos Ad-Hoc](./sections/01-introduction.md)**
    *   *Misión:* Entender la arquitectura sin agentes y "pingear" tu flota de servidores.
2.  **[Módulo 2: Playbooks (La Receta)](./sections/02-playbooks.md)**
    *   *Misión:* Escribir tu primer script YAML para instalar Apache de forma reproducible.
3.  **[Módulo 3: Roles y Modularidad](./sections/03-roles.md)**
    *   *Misión:* Organizar tu código "espagueti" en componentes reutilizables (Roles) compartibles en Ansible Galaxy.
4.  **[Módulo 4: Variables y Plantillas (Jinja2)](./sections/04-variables-templates.md)**
    *   *Misión:* Personalizar configuraciones dinámicamente para entornos de DEV y PROD.

---

## 🏆 Proyecto Final (Capstone)
El CTO quiere un botón mágico: "Desplegar Wordpress".
Debes crear una automatización que despliegue Base de Datos y Web Server en máquinas separadas.
👉 **[Ver el Desafío Final: "Full Stack LAMP Deployment"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Docker** (Usaremos contenedores para simular servidores remotos, así no necesitas VMs reales).
*   Una terminal Linux/Mac o **WSL2** en Windows (Ansible Controller no corre nativamente en Windows CMD).
*   Conocimientos básicos de SSH.

---

## 💡 Metodología (Project-Based Learning)
*   En el Módulo 1, conectamos con los servidores.
*   En el Módulo 2, instalamos el Servidor Web.
*   En el Módulo 3, lo refactorizamos para venderlo como servicio.
*   En el Capstone, unimos Web + Base de Datos + Balanceador.

¡A automatizar! Ve al [Módulo 1](./sections/01-introduction.md).
