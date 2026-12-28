  pipeline {
    agent any
    environment {
        SCANNER_HOME = tool 'SonarScanner'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('SonarCloud') {
            sh '''
                 $SCANNER_HOME/bin/sonar-scanner \
                -Dsonar.projectKey=Anushka-codes438_nodejs-todo \
                -Dsonar.organization=anushka-codes438 \
                -Dsonar.projectName=nodejs-todo \
                -Dsonar.sources=.
                -Dsonar.nodejs.executable=/var/lib/jenkins/.sonar/js/node-runtime/linux-x64/node
            '''
        }
    }
}

        stage('Docker Build') {
            steps {
                sh 'docker build -t todo-app:v1 .'
            }
        }
        stage('Trivy Scan') {
         steps {
        sh 'trivy image todo-app:v1'
           }
        }
        stage('Docker Push'){
            steps{
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh " docker login -u ${env.DOCKER_USERNAME} -p ${env.DOCKER_PASSWORD} "
                    sh "docker tag todo-app:v1  ${env.DOCKER_USERNAME}/todo-app:v1"
                    sh "docker push ${env.DOCKER_USERNAME}/todo-app:v1"
                }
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
