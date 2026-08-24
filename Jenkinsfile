pipeline {
    agent any
    environment {
        // Updated with your actual Docker Hub username and repository name
        DOCKER_IMAGE = 'kousaki1017/my-app:latest'
    }
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }
        stage('Login & Push to Docker Hub') {
            steps {
                // 'docker-hub-credentials' is the ID you assign in Jenkins UI (see below)
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $DOCKER_IMAGE'
                }
            }
        }
    }
}
