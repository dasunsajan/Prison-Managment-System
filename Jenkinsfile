
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Frontend Build') {
            steps {
                dir('prison-client (Frontend)') {
                    sh 'npm ci'
                    sh 'npm run build'
                }
            }
        }

        stage('Backend Check') {
            steps {
                dir('prison-server (Backend)') {
                    sh 'npm ci'
                    sh 'node --check server.js'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
