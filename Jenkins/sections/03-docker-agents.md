# Módulo 3: Docker Agents (Builds Efímeros)

En LegacyFin, tenemos apps en Java 8, Java 17, Node 14 y Python. Instalar todo eso en el servidor Jenkins es "el infierno de las dependencias" (DLL Hell).

## 3.1 Conceptos (Concepts)

### Agentes Efímeros
En lugar de tener un servidor Jenkins con 50 herramientas instaladas, usamos Docker.
Cuando empieza un Job, Jenkins le pide a Docker: "Dame un contenedor con Maven 3.8". Docker lo crea, Jenkins compila dentro, y al acabar el contenedor se destruye.

> **Analogía: El Alquiler de Herramientas**
> *   En vez de comprar un taladro percutor industrial que usas una vez al año y ocupa espacio en tu garaje (Servidor Jenkins sucio).
> *   Alquilas la herramienta (Container) para la obra y la devuelves sucia. Tu garaje siempre está limpio.

## 3.2 Laboratorio: Compilando en Docker

Modificaremos nuestro `Jenkinsfile` para que **NO** use el sistema base, sino un contenedor Docker.

*Nota: Para que esto funcione en tu laboratorio local (Docker-in-Docker), necesitas haber configurado los volúmenes de sockets correctamente (hecho en Módulo 1), o tener un agente configurado. Si falla por complejidad de red, conceptualízalo.*

### El Jenkinsfile Dockerizado

```groovy
pipeline {
    agent none // No asignes nodo global todavía
    
    stages {
        stage('Build Java') {
            agent {
                docker { 
                    image 'maven:3.8.6-openjdk-11' 
                    args '-v /root/.m2:/root/.m2' // Caché de dependencias
                }
            }
            steps {
                sh 'mvn --version'
                sh 'echo "Compilando con Java 11..."'
                // sh 'mvn clean package'
            }
        }
        
        stage('Frontend Build') {
            agent {
                docker { image 'node:16-alpine' }
            }
            steps {
                sh 'node --version'
                sh 'echo "Compilando JS..."'
            }
        }
    }
}
```

### Explicación
1.  **Stage 1:** Descarga la imagen de Maven, monta el contenedor, ejecuta los comandos dentro, y lo mata.
2.  **Stage 2:** Descarga Node.js, ejecuta, y mata.
3.  ¡Nunca instalamos ni Java ni Node en el host!

## 🏗️ Gestión en Producción (Production Management)

1.  **Caché de Docker:**
    *   Si no mapeas volúmenes para `.m2` (Maven) o `node_modules`, Docker descargará Internet entero en cada build (lento y caro). Usa mapeos de volumen persistentes para las cachés.
2.  **Pod Templates (Kubernetes):**
    *   La evolución de esto es usar **Kubernetes Agents**. Jenkins crea un Pod en tu clúster K8s para cada build. Es el estándar industrial hoy en día.

## 🚫 Errores Comunes (Common Errors)

1.  **"Docker not found"**
    *   **Causa:** El usuario `jenkins` no tiene permisos para hablar con el socket de Docker (`/var/run/docker.sock`).
    *   **Solución:** Añadir usuario jenkins al grupo docker en el host, o montar el socket con permisos.
    
2.  **Workspace borrado**
    *   Al cambiar de agente (de Maven a Node), ¿se mantienen los archivos?
    *   **Ojo:** Si los stages corren en agentes *diferentes* (físicamente distintos), pierdes los archivos. Si es el mismo nodo físico pero diferente contenedor Docker montando el mismo workspace, los archivos se preservan. Jenkins gestiona esto montando el workspace automáticamente.
