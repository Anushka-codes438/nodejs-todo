 pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t todo-app:v1 .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f todo || true'
                sh 'docker run -d --name todo --restart unless-stopped -p 3000:3000 todo-app:v1'
            }
        }
    }
}