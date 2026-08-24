pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building application dependencies...'
            }
        }
        stage('Test') {
            steps {
                echo 'Running unit tests...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application to target environment...'
            }
        }
    }
}
