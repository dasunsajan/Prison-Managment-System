pipeline {
    agent {
        label 'rootless-docker'
    }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    environment {
        APP_NAME = 'prison-management'
        BACKEND_IMAGE = 'prison-backend'
        FRONTEND_IMAGE = 'prison-frontend'
        DOCKER_REPO = 'hirushi2003/pmc-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/dasunsajan/Prison-Managment-System.git'
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    whoami
                    git --version
                    docker --version
                    docker context show
                    docker info | grep -i rootless
                '''
            }
        }

        stage('Prepare Build Context') {
            steps {
                sh '''
                    for folder in "prison-client (Frontend)" "prison-server (Backend)"
                    do
                        printf '\\n.env\\n.env.*\\nnode_modules\\n.git\\n' >> "$folder/.dockerignore"
                    done
                '''
            }
        }

        stage('Build Backend Image') {
            steps {
                dir('prison-server (Backend)') {
                    sh 'docker build -t ${BACKEND_IMAGE}:latest .'
                }
            }
        }

        stage('Build Frontend Image') {
            steps {
                dir('prison-client (Frontend)') {
                    sh 'docker build -t ${FRONTEND_IMAGE}:latest .'
                }
            }
        }

        stage('Verify Docker Images') {
            steps {
                sh '''
                    docker image inspect ${BACKEND_IMAGE}:latest > /dev/null
                    docker image inspect ${FRONTEND_IMAGE}:latest > /dev/null
                '''
            }
        }

        stage('Tag Docker Images') {
            steps {
                sh '''
                    docker tag ${BACKEND_IMAGE}:latest ${DOCKER_REPO}:backend
                    docker tag ${FRONTEND_IMAGE}:latest ${DOCKER_REPO}:frontend
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'DOCKER_HUB',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''

                        set +x
export DOCKER_HOST=$(docker context inspect rootless --format '{{.Endpoints.docker.Host}}')
unset DOCKER_CONTEXT
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_REPO}:backend
                        docker push ${DOCKER_REPO}:frontend

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Prison Management System: Build and Push Successful!'
        }

        failure {
            echo 'Prison Management System: Build or Push Failed!'
        }
    }
}