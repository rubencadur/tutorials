# Módulo 2: Pipelines Declarativas (Jenkinsfiles)

Adiós a hacer clic en la UI. En LegacyFin, la infraestructura es código.

## 2.1 Conceptos (Concepts)

### Pipeline as Code
Antiguamente, configurabas los trabajos ("Jobs") rellenando formularios en la web de Jenkins (Freestyle Jobs). Eso es malo: no tiene versiones, no hay code review, y si se borra el servidor, se pierde.
Ahora usamos **Jenkinsfiles**.

### Declarative vs Scripted
*   **Declarative Pipeline:** Sintaxis moderna, estructurada, más fácil de leer (`pipeline { ... }`). **(Usaremos esta)**.
*   **Scripted Pipeline:** Groovy puro. Más potente pero más difícil (`node { ... }`).

> **Analogía: La Partitura**
> *   **Freestyle:** Es como tararear una canción de memoria. Si se te olvida una nota, la canción cambia.
> *   **Jenkinsfile:** Es la **Partitura** escrita. Cualquiera puede leerla y tocar la misma canción exactamente igual. Se guarda en la biblioteca (Git).

## 2.2 Laboratorio: El Primer Jenkinsfile

Vamos a crear un Pipeline para "LegacyFin Core".

### Paso 1: Crear el Repo y Archivo
Crea un repo git local o en GitHub.
Crea un archivo llamado `Jenkinsfile` (sin extensión):

```groovy
pipeline {
    agent any // Ejecutar en cualquier nodo disponible (por ahora el master)
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Bajando código...'
                // git url: 'https://github.com/tu-usuario/legacy-fin.git'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Compilando Backend...'
                sh 'echo "mvn clean package" > build-log.txt' // Simulamos Maven
            }
        }
        
        stage('Test') {
            steps {
                echo 'Corriendo Tests Unitarios...'
                sh 'echo "Tests pasados" '
            }
        }
    }
    
    post {
        always {
            echo 'Limpiando espacio de trabajo...'
            cleanWs()
        }
        success {
            echo '✅ Pipeline exitoso. Notificando a Slack...'
        }
        failure {
            echo '❌ Pipeline fallido. Enviando email...'
        }
    }
}
```

### Paso 2: Crear el Job en Jenkins
1.  En Jenkins: **New Item** -> Name: `legacy-fin-pipeline` -> **Pipeline** -> OK.
2.  Baja a la sección **Pipeline**.
3.  Definition: **Pipeline script**.
4.  Pega el contenido de arriba. (En producción usaríamos "Pipeline script from SCM" para leer de Git).
5.  Dale a **Build Now**.

### Paso 3: Visualizar (Blue Ocean)
Jenkins tiene una UI moderna llamada Blue Ocean.
1.  Busca el icono de "Open Blue Ocean" en el menú lateral.
2.  Observa la visualización gráfica de las etapas.

## 🏗️ Gestión en Producción (Production Management)

1.  **Linter Local:**
    *   No hagas commit de un Jenkinsfile roto. Usa la extensión de VS Code "Jenkins Pipeline Linter Connector" o valida contra el validador de sintaxis de tu servidor Jenkins (`/pipeline-model-converter/validate`).
2.  **Timeouts:**
    *   Siempre pon timeouts en tus stages. Si un proceso se cuelga, no quieres bloquear el agente por 24 horas.
    *   `options { timeout(time: 1, unit: 'HOURS') }` al inicio del pipeline.

## 🚫 Errores Comunes (Common Errors)

1.  **"Script not permitted to use method..."**
    *   **Causa:** La Sandbox de seguridad de Groovy bloquea ciertos comandos Java avanzados.
    *   **Solución:** Un administrador debe aprobar el script en *Manage Jenkins -> In-process Script Approval*, o mejor, usa métodos estándar de Pipeline.
    
2.  **Error de sintaxis Groovy**
    *   Olvidar cerrar llaves `}` es el error #1. La indentación no importa en Groovy, pero ayuda a verlo.
