pipeline {
    agent any

    parameters {
        string(name: 'IMAGE_NAME', defaultValue: 'java-app', description: 'Docker Image')
        string(name: 'IMAGE_TAG', defaultValue: 'v1', description: 'Tag')
        string(name: 'PORT', defaultValue: '8080', description: 'Port')
    }

    environment {
        CONTAINER = "java-app-container"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/RohanBokefode/java-app.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Remove Old Container') {
            steps {
                bat 'docker rm -f %CONTAINER% || exit 0'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p %PORT%:8080 --name %CONTAINER% %IMAGE_NAME%:%IMAGE_TAG%'
            }
        }

        stage('Logs') {
            steps {
                bat 'docker logs %CONTAINER%'
            }
        }
    }
}