# Módulo 4: Multibranch & CD

LegacyFin trabaja con "Feature Branches". Cada desarrollador tiene su rama. Queremos que Jenkins detecte automáticamente las ramas y cree pipelines para ellas.

## 4.1 Conceptos (Concepts)

### Multibranch Pipeline
Es un tipo de "Súper Job". Tú le das la URL de un repositorio Git. Jenkins lo escanea:
*   ¿Tiene la rama `main` un `Jenkinsfile`? -> Creo el Job "main".
*   ¿Tiene la rama `feat/login` un `Jenkinsfile`? -> Creo el Job "feat/login".
*   Si borras la rama en Git, Jenkins borra el Job.

### Jenkins Shared Libraries
Para no copiar-pegar el mismo `Jenkinsfile` en 50 microservicios, creamos una librería compartida con funciones comunes como `deployApp()`. (Concepto avanzado, veremos la base).

## 4.2 Laboratorio: Despliegue Condicional

Vamos a simular un despliegue (CD). Solo queremos desplegar si estamos en la rama `main`.

### El Jenkinsfile Lógico

```groovy
pipeline {
    agent any
    
    environment {
        APP_VERSION = "1.0.${BUILD_NUMBER}"
    }
    
    stages {
        stage('Build & Test') {
            steps {
                echo "Construyendo versión ${APP_VERSION}"
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'develop' // Solo ejecuta si la rama es 'develop'
            }
            steps {
                echo "Desplegando a Staging..."
                sh './deploy.sh staging'
            }
        }
        
        stage('Deploy to Prod') {
            when {
                branch 'main' // Solo ejecuta si la rama es 'main'
            }
            steps {
                echo "⚠️ Esperando aprobación manual..."
                input message: '¿Aprobar despliegue a PROD?', ok: 'Desplegar'
                
                echo "🚀 Desplegando a PRODUCCIÓN..."
                sh './deploy.sh prod'
            }
        }
    }
}
```

### Paso a Paso
1.  **When:** La directiva clave para lógica condicional.
2.  **Input:** Pausa el pipeline hasta que un humano hace clic en "Proceed" en la interfaz.

## 🏗️ Gestión en Producción (Production Management)

1.  **Webhooks:**
    *   No configures Jenkins para escanear Git cada minuto (Polling). Configura un **Webhook** en GitHub/GitLab para que avise a Jenkins (`push event`) instantáneamente. Ahorra CPU y es más rápido.
2.  **Credential Binding:**
    *   Nunca hardcodees contraseñas en el script `deploy.sh`. Usa `withCredentials([usernamePassword(...)])` en el Jenkinsfile para inyectarlas como variables de entorno seguras solo durante ese paso.

## 🚫 Errores Comunes (Common Errors)

1.  **Pipeline huérfano**
    *   Creas una rama nueva y Jenkins no la ve.
    *   **Solución:** Ve al Multibranch Job y dale a "Scan Repository Now" si no tienes webhooks configurados.
    
2.  **Input timeout**
    *   Dejas un despliegue esperando aprobación manual el viernes y te vas. El agente se queda ocupado todo el fin de semana.
    *   **Solución:** Ponle timeout al input: `timeout(time:1, unit:'HOURS') { input ... }`.
