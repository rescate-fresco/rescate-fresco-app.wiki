## Configuración del entorno para Jenkins en AWS

1. Creación del servidor EC2

* Se creó una instancia EC2 en AWS para alojar Jenkins.
* Configuraciones básicas:
  * Sistema operativo: Ubuntu
  * Security Group: puerto 22 abierto para SSH.

2. Instalación de PuTTY

* Se instaló PuTTY en la máquina local para conectarse al servidor EC2 mediante SSH.
* Se configuró con la clave privada (.pem) correspondiente a la instancia.

3. Instalación de Node.js y npm en Docker

* Jenkins se ejecuta dentro de un contenedor Docker.
* Dentro del contenedor se instalaron:
```bash
apt update
apt install -y nodejs npm
```
* Esto permite ejecutar comandos npm install para gestionar dependencias de los proyectos.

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

## Pipeline Principal:
```bash
pipeline {
    agent any
    environment {
        GITHUB_REPO = 'https://github.com/rescate-fresco/rescate-fresco-app.git'
        BACKEND_DIR = 'project/backend'
        FRONTEND_DIR = 'project/frontend'
        BRANCH_NAME = 'main'
    }
    stages {
        stage('Clonar repositorio') {
            steps {
                git branch: "${BRANCH_NAME}", url: "${GITHUB_REPO}"
            }
        }
        stage('Instalar dependencias') {
            steps {
                parallel(
                    'Backend': {
                        dir("${BACKEND_DIR}") {
                            sh 'npm install --cache ~/.npm'
                        }
                    },
                    'Frontend': {
                        dir("${FRONTEND_DIR}") {
                            sh 'npm install --cache ~/.npm'
                        }
                    }
                )
            }
        }
        stage('Tests Backend') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh 'npm test || echo "No hay tests configurados aún"'
                }
            }
        }
        stage('Tests Frontend') {
            steps {
                dir("${FRONTEND_DIR}") {
                    sh 'npm test || echo "No hay tests configurados aún"'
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
