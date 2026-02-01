# Módulo 1: Introducción y Arquitectura

## 1.1 Conceptos (Concepts)

Jenkins es un **Servidor de Automatización**. Aunque se usa principalmente para CI/CD, es básicamente un "cron con esteroides".

### Arquitectura Maestro-Esclavo (Controller-Agent)
Jenkins no debería trabajar solo.
1.  **Controller (Maestro):** Es el cerebro. Gestiona usuarios, programa trabajos y sirve la interfaz web (UI). **NO** debe compilar código pesado aquí.
2.  **Agents (Nodos/Esclavos):** Son los músculos. Máquinas (Linux, Windows, Docker) que reciben órdenes del Controller para compilar, testear y desplegar.

> **Analogía: El Chef y los Pinches**
> *   **Jenkins Controller:** Es el **Chef Ejecutivo**. Lee las comandas (Git commits), grita las órdenes y coordina la cocina. No corta cebollas.
> *   **Agents:** Son los **Cocineros de Línea**. Cortan, fríen y emplatan. Si se queman (se rompe el entorno), traes a otro cocinero, pero el Chef sigue intacto.

## 1.2 Laboratorio: Levantando LegacyFin Jenkins

Vamos a instalar Jenkins usando Docker para tener un entorno limpio.

### Paso 1: Red y Volúmenes
Jenkins necesita persistencia. Si borras el contenedor, no quieres perder tus usuarios.
```bash
docker network create jenkins
docker volume create jenkins-docker-certs
docker volume create jenkins-data
```

### Paso 2: Ejecutar el Contenedor (Controller)
Usaremos la imagen oficial LTS (Long Term Support).
```bash
docker run -d --name jenkins-blueocean --restart=on-failure \
  --network jenkins \
  --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client \
  --env DOCKER_TLS_VERIFY=1 \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v jenkins-docker-certs:/certs/client:ro \
  jenkins/jenkins:lts-jdk17
```

### Paso 3: Desbloquear Jenkins
1.  Mira los logs para obtener la contraseña inicial:
    `docker logs jenkins-blueocean`
2.  Busca un código alfanumérico largo bajo "Please use the following password to proceed to installation".
3.  Ve a `http://localhost:8080`.
4.  Pega el password.
5.  Elige "Install suggested plugins".
6.  Crea tu usuario Admin (ej: `admin` / `admin`).

## 🏗️ Gestión en Producción (Production Management)

1.  **No ejecutar builds en el Master:**
    *   Regla de oro #1. Si ejecutas `mvn clean install` en el Master, puedes consumir toda la RAM y tumbar la interfaz web para todos los usuarios. Configura el Master con `# of executors = 0`.
2.  **Seguridad (RBAC):**
    *   No uses la base de datos de usuarios interna de Jenkins en una empresa grande. Conecta Jenkins a tu **LDAP / Active Directory** o usa autenticación GitHub/Google (OIDC).
3.  **Backup de `JENKINS_HOME`:**
    *   Toda la configuración vive en `/var/jenkins_home` (xml files). Haz backup diario de esa carpeta.

## 🚫 Errores Comunes (Common Errors)

1.  **"Jenkins is getting ready to work" (Eternamente)**
    *   **Causa:** Falta de recursos (RAM). Jenkins Java necesita memoria.
    *   **Solución:** Asegúrate que Docker tiene asignados al menos 2GB o 4GB de RAM.
    
2.  **Permisos de Volumen en Linux**
    *   **Mensaje:** `Permission denied /var/jenkins_home`
    *   **Solución:** El usuario `jenkins` dentro del contenedor tiene UID 1000. Asegúrate que la carpeta del volumen en el host tenga permisos para ese UID (`chown -R 1000:1000 ...`).
