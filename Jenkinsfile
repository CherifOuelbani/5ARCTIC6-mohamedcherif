pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Alaa-Rami/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Build & Deploy') {
            steps {
                sh '''
                    docker-compose down
                    docker-compose up -d --build
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    docker-compose ps
                    docker ps
                '''
            }
        }
    }
}
