pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Docker image') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }
        stage('Check') {
            steps {
                sh 'docker images'
            }
        }
    }
}