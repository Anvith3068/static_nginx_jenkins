pipeline {
    agent any

    environment {
        DOCKER_USER = "anvith3068"
        IMAGE_NAME  = "static_nginx_site"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $DOCKER_USER/$IMAGE_NAME:latest .'
            }
        }

        stage('Login DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                }
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $DOCKER_USER/$IMAGE_NAME:latest'
            }
        }

        stage('Deploy Locally') {
            steps {
                sh '''
                docker stop website || true
                docker rm website || true
                docker run -d -p 80:80 --name website $DOCKER_USER/$IMAGE_NAME:latest
                '''
            }
        }
    }
}

