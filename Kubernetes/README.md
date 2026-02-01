# Curso Práctico de Kubernetes: Orquestación a Escala

Si Docker es el ladrillo, Kubernetes es el arquitecto de la ciudad.

## 🛳️ El Escenario: "KubeShip"
Eres el Ingeniero de DevOps Principal de **"KubeShip"**, una empresa de logística global.
Hasta ahora usábamos Docker Compose en un servidor gigante, pero ayer el servidor explotó durante el Black Friday.
*   Necesitamos **Alta Disponibilidad** (si se cae un servidor, que no pare el negocio).
*   Necesitamos **Escalado Automático** (si hay muchos pedidos, poner más servidores).
*   Necesitamos **Zero-Downtime Deployments** (actualizar la app sin que el usuario se entere).

**Tu Misión:** Migrar la plataforma monolítica a un clúster de Kubernetes resiliente.
Empezarás desplegando un simple Pod y terminarás orquestando una arquitectura de microservicios compleja.

---

## 📋 Índice del Curso

1.  **[Módulo 1: Introducción y Pods](./sections/01-introduction.md)**
    *   *Misión:* Entender la arquitectura del clúster y lanzar tu primer "barco" (Pod).
2.  **[Módulo 2: Deployments y Servicios](./sections/02-deployments-services.md)**
    *   *Misión:* Crear un ejército de clones y exponerlos al mundo interno.
3.  **[Módulo 3: Configuración y Secretos](./sections/03-config-secrets.md)**
    *   *Misión:* Desacoplar la configuración del código para tener entornos flexibles.
4.  **[Módulo 4: Almacenamiento y Networking Avanzado](./sections/04-storage-ingress.md)**
    *   *Misión:* Guardar datos que sobrevivan a reinicios y exponer la web al mundo exterior (Ingress).

---

## 🏆 Proyecto Final (Capstone)
El CEO quiere lanzar la nueva API de Tracking.
Debes desplegar una arquitectura completa con Base de Datos persistente, API escalable automáticamente (HPA) y certificado SSL.
👉 **[Ver el Desafío Final: "The HA Logistics Platform"](./projects/capstone-project.md)**

---

## 🛠️ Prerrequisitos

*   **Minikube**, **Kind**, o **Docker Desktop** (con Kubernetes activado).
*   **kubectl** instalado en tu terminal.
*   Voluntad de aprender YAML.

---

## 💡 Metodología (Project-Based Learning)
*   En el Módulo 1, creamos la unidad básica.
*   En el Módulo 2, la escalamos y estabilizamos.
*   En el Módulo 3, la hacemos configurable.
*   En el Módulo 4, le damos memoria y voz.

¡A navegar! Ve al [Módulo 1](./sections/01-introduction.md).
