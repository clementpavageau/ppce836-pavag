pipeline {
    agent any

    environment {
        APP_NAME = 'ppce836-pavag'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker') {
            steps {
                bat 'docker build -t ppce836-pavag .'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'docker run --rm ppce836-pavag npm ci'
            }
        }

        stage('Build NextJS') {
            steps {
                bat 'docker run --rm -e NEXT_PUBLIC_BASE_PATH=/%APP_NAME% ppce836-pavag npm run build'
            }
        }

        stage('Deploy') {
            steps {
                bat 'echo Deploy stage OK'
            }
        }
    }

    post {
        success {
            echo 'Pipeline exécutée avec succès'
        }

        failure {
            echo 'Erreur pipeline'
        }
    }
}