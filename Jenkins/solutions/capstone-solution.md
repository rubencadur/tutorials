# Solución Proyecto Final: The Golden Pipeline

Este Jenkinsfile implementa todas las mejores prácticas solicitadas por el equipo de seguridad de LegacyFin.

```groovy
pipeline {
    agent none // No usar el master para nada
    
    stages {
        // Stage 1: Build & Test en Paralelo
        stage('Validation') {
            parallel {
                stage('Unit Tests') {
                    agent { docker { image 'maven:3-alpine' } }
                    steps {
                        echo "Corriendo tests unitarios..."
                        sh 'mvn --version' 
                        // sh 'mvn test'
                    }
                }
                
                stage('Static Analysis') {
                    agent { docker { image 'maven:3-alpine' } }
                    steps {
                        echo "Analizando código (SonarQube)..."
                        sh 'sleep 5' // Simular proceso lento
                    }
                }
            }
        }

        // Stage 2: Empaquetado (Solo si validación pasa)
        stage('Package') {
            agent { docker { image 'maven:3-alpine' } }
            steps {
                echo "Empaquetando JAR..."
                sh 'echo "Código Binario Falso" > app.jar'
                sh 'sha256sum app.jar > checksum.txt'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'app.jar, checksum.txt', fingerprint: true
                }
            }
        }

        // Stage 3: Despliegue a Producción (Solo Main)
        stage('Deploy to Prod') {
            when { 
                branch 'main' 
            }
            agent any // Para el input no necesitamos contenedor pesado, el agente ligero vale
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    input message: '⚠️ ¿Aprobar paso a Producción?', ok: '¡Lanzar!'
                }
                echo "🚀 Conectando a servidores productivos..."
                echo "Despliegue completado."
            }
        }
    }

    post {
        success {
            echo "✅ Golden Pipeline completado exitosamente."
        }
        failure {
            echo "❌ Alerta: El pipeline falló. Revisa los logs."
        }
    }
}
```

### Puntos Clave de la Solución:
1.  **`agent none` al inicio:** Fuerza a definir agentes específicos por stage, evitando uso accidental del controlador.
2.  **`parallel`:** Ahorra tiempo ejecutando tests y análisis a la vez.
3.  **`archiveArtifacts`:** Guarda los ficheros generados para que puedan ser auditados o descargados desde la web de Jenkins.
4.  **`timeout` en el input:** Seguridad operacional para no dejar procesos zombis esperando aprobación eterna.
