# Soluciones de Laboratorios: Jenkins

Aquí tienes el código de referencia para los ejercicios de cada módulo.

---

## Módulo 2: Primer Jenkinsfile (`Jenkinsfile`)

```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Simulando Checkout...'
            }
        }
        
        stage('Build') {
            steps {
                echo 'Compilando...'
                sh 'sleep 2' // Simular tiempo de carga
            }
        }
        
        stage('Test') {
            steps {
                echo 'Corriendo Tests...'
            }
        }
    }
    
    post {
        always {
            echo 'Limpieza final...'
        }
    }
}
```

---

## Módulo 3: Docker Agents (`Jenkinsfile`)

```groovy
pipeline {
    agent none 
    
    stages {
        stage('Build Java') {
            agent {
                docker { image 'maven:3.8.6-openjdk-11' }
            }
            steps {
                sh 'mvn --version'
                sh 'echo "Compilando dentro de contenedor..."'
            }
        }
        
        stage('Frontend Build') {
            agent {
                docker { image 'node:16-alpine' }
            }
            steps {
                sh 'node --version'
                sh 'console.log("Compilando JS...")' 
                // Nota: sh no ejecuta JS directo, esto es solo ejemplo visual.
                // Lo correcto sería: sh 'node -e "console.log(1)"'
            }
        }
    }
}
```

---

## Módulo 4: Multibranch Conditionals (`Jenkinsfile`)

```groovy
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps { echo 'Building...' }
        }
        
        stage('Deploy Staging') {
            when { branch 'develop' }
            steps { echo 'Deploying to Staging...' }
        }
        
        stage('Deploy Prod') {
            when { branch 'main' }
            steps {
                input 'Desplegar a PROD?'
                echo 'Deploying to Prod...'
            }
        }
    }
}
```
