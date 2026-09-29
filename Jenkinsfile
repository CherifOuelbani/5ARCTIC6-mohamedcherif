pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/CherifOuelbani/5ARCTIC6-mohamedcherif.git'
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
