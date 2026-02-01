# Curso Práctico de Docker: Contenerización Profesional

Este curso transforma tu forma de desarrollar y desplegar software, eliminando el famoso "en mi máquina funciona".

## 📦 El Escenario: "ShopStream"
Eres el Ingeniero DevOps de **"ShopStream"**, una plataforma emergente de venta de video en vivo (Live Shopping).
El equipo de desarrollo tiene un problema grave:
*   El Backend es Python (Django).
*   El Frontend es React.
*   La Base de Datos es PostgreSQL.
*   Nadie logra poner a andar todo el entorno en menos de 2 días.

**Tu Misión:** Dockerizar todo.
Crearás un entorno de desarrollo portátil que se levante con un solo comando, y prepararás imágenes optimizadas para producción.

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y Primer Contenedor](./sections/01-introduction.md)**
    *   *Misión:* Entender la diferencia entre VM y Contenedor, y ejecutar tu primer Nginx.
2.  **[Módulo 2: Imágenes y Dockerfiles](./sections/02-dockerfiles.md)**
    *   *Misión:* Empaquetar la API de ShopStream (Python) en una imagen personalizada.
3.  **[Módulo 3: Persistencia y Redes](./sections/03-storage-networking.md)**
    *   *Misión:* Conectar la API a una Base de Datos PostgreSQL y asegurar que los datos no se pierdan.
4.  **[Módulo 4: Orquestación con Docker Compose](./sections/04-compose.md)**
    *   *Misión:* Levantar el stack completo (Front + Back + DB) con un solo comando.

---

## 🏆 Proyecto Final (Capstone)
El CTO quiere desplegar una versión "Lite" de ShopStream para un cliente VIP.
Debes crear un `docker-compose.yml` optimizado para producción, con healthchecks y redes seguras.
👉 **[Ver el Desafío Final: "Production-Ready Stack"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Docker Desktop** (Windows/Mac) o **Docker Engine** (Linux) instalado.
*   **VS Code** con la extensión de Docker.
*   Terminal (PowerShell/Bash).

---

## 💡 Metodología (Project-Based Learning)
*   En el Módulo 1, jugamos con piezas sueltas (imágenes públicas).
*   En el Módulo 2, creamos nuestras propias piezas (Backend API).
*   En el Módulo 3, conectamos las piezas (API + DB).
*   En el Módulo 4, ensamblamos todo el robot (Full Stack).

¡A contenerizar! Ve al [Módulo 1](./sections/01-introduction.md).
