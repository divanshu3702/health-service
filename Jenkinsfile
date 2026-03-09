pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/USERNAME/health-service.git'
            }
        }

        stage('Build Project') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Run Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t health-service:v1.0 .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker rm -f health-service || true
                docker run -d -p 8080:8080 --name health-service health-service:v1.0
                '''
            }
        }

    }
}
