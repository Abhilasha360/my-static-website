pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Abhilasha360/my-static-website.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("abhilasha360/my-static-website")
                }
            }
        }

        stage('Login to Docker Hub') {
            steps {
                script {
                    sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                }
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                script {
                    dockerImage.push("latest")
                }
            }
        }
    }

    environment {
        DOCKER_USERNAME = credentials('dockerhub')
        DOCKER_PASSWORD = credentials('dockerhub')
    }
}
