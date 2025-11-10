Primero se creó el servidor EC2 en aws

Se instaló PuTTY para gestionar Jenkins

Se instaló en el docker npm y Node.js

## Pipeline de prueba conexión con slack:
```bash
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Ejecutando build de prueba...'
            }
        }
    }
    post {
        success {
            slackSend(channel: '#jenkins-updates', message: '✅ Jenkins conectado con Slack correctamente!')
        }
        failure {
            slackSend(channel: '#jenkins-updates', message: '❌ Build falló.')
        }
    }
}
```
<img width="779" height="218" alt="image" src="https://github.com/user-attachments/assets/35d8c7d5-4f98-405b-a4e2-9dd150ebf74f" />

## Pipeline de prueba instalar dependencias:
```bash
```

## Pipeline de test:
```bash
pipeline {
    agent any
    stages {
        stage('Clonar repositorio') {
            steps {
                git branch: 'main', url: 'https://github.com/TU_USUARIO/rescate-fresco.git'
            }
        }
        stage('Ejecutar tests Backend') {
            steps {
                dir('project/backend') {
                    sh 'npm test'
                }
            }
        }
        stage('Ejecutar tests Frontend') {
            steps {
                dir('project/frontend') {
                    sh 'npm test'
                }
            }
        }
    }
    post {
        success {
            slackSend(channel: '#jenkins-updates', message: '✅ Tests completados correctamente.')
        }
        failure {
            slackSend(channel: '#jenkins-updates', message: '❌ Error en los tests.')
        }
    }
}

```

## Pipeline de prueba instalar dependencias:
```bash
```
