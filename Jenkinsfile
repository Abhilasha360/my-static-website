pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub')
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Abhilasha360/my-static-website.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    bat "docker build -t ${DOCKERHUB_CREDENTIALS_USR}/my-static-website:latest ."
                }
            }
        }

        stage('Login to Docker Hub') {
            steps {
                script {
                    bat """
                    docker login -u ${DOCKERHUB_CREDENTIALS_USR} -p ${DOCKERHUB_CREDENTIALS_PSW}
                    """
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    bat "docker push ${DOCKERHUB_CREDENTIALS_USR}/my-static-website:latest"
                }
            }
        }
    }
}
